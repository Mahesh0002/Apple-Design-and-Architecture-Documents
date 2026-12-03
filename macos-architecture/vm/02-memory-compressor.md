# Memory Compressor (vm_compressor) — Deep Dive

> **Source**: XNU `osfmk/vm/vm_compressor.c` (6,583 lines) · `osfmk/vm/vm_compressor_algorithms.c` · `osfmk/vm/vm_compressor_backing_store.c`

---

## 1. Why Compress Memory?

**Problem**: Physical RAM is limited. Swap to SSD/Flash is slow (latency, wear).

**Apple's Solution**: Compress inactive pages **in-memory** before swapping.
- **WKdm** — fast, good for compressible data (zeros, patterns)
- **LZ4** — fast, good for less compressible data
- **Hybrid adaptive** — chooses per-page

**Result**: 2-4x effective RAM increase, avoids swap I/O entirely for most workloads.

---

## 2. Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                    PAGEOUT DAEMON (vm_pageout_scan)                │
│                     Identifies inactive pages                       │
└────────────────────────────────┬────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    VM COMPRESSOR (vm_compressor.c)                 │
│  ┌──────────────┐  ┌──────────────┐  ┌────────────────────────┐   │
│  │ C_SEGMENT    │  │ COMPRESSION  │  │ BACKING STORE          │   │
│  │ (c_segment_t)│──▶│ ALGORITHMS   │──▶│ (vm_compressor_        │   │
│  │ 256KB/64KB   │  │ (WKdm/LZ4)   │  │  backing_store.c)      │   │
│  │ 16-64 pages  │  │ Adaptive     │  │  - Swap files          │   │
│  │ Slots array  │  │ Selection    │  │  - Encrypted (AES-XTS) │   │
│  └──────────────┘  └──────────────┘  └────────────────────────┘   │
└────────────────────────────────┬────────────────────────────────────┘
                                 │
              ┌──────────────────┼──────────────────┐
              ▼                  ▼                  ▼
      ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
      │ AGE QUEUES  │    │ SWAP QUEUES │    │ COMPACTION  │
      │ (LRU-like)  │    │ (swapout)   │    │ (defrag)    │
      └─────────────┘    └─────────────┘    └─────────────┘
```

---

## 3. Core Data Structures (from `vm_compressor.c`)

### 3.1 Compressed Segment (`c_segment_t`)

```c
// osfmk/vm/vm_compressor_internal.h (key fields)
struct c_segment {
    // Queue linkage for age/swap queues
    queue_chain_t       c_age_list;      // Age queue (LRU)
    queue_chain_t       c_list;          // Minor compact queue

    // Slot array: inline (fixed) + variable overflow
    c_slot_t            c_slots[C_SEG_FIXED_ARRAY_LEN];
    c_slot_t            *c_variable_slots; // For segments > fixed slots

    // Compressed data buffer
    struct c_store {
        uint8_t         *c_buffer;       // Compressed data
        uint32_t        c_size;          // Compressed size (bytes)
        uint32_t        c_pages;         // Number of pages in segment
    } c_store;

    // Generation ID for cache validation
    uint64_t            c_generation_id;

    // State
    uint32_t            c_refcnt;        // Reference count
    uint32_t            c_on_minorcompact:1;
    uint32_t            c_on_age_list:1;
    uint32_t            c_swapout:1;
    uint32_t            c_swapped_out:1;
    // ... flags
};
```

**Segment Sizes**:
```c
// From vm_compressor.c
#define C_SEG_BUFSIZE_DEFAULT (1024 * 256)  // 256KB (x86_64, macOS)
#define C_SEG_BUFSIZE_ARM_SWAP (1024 * 64)  // 64KB (ARM64 with swap)

// Max pages per segment
uint32_t c_seg_max_pages;  // = c_seg_bufsize / PAGE_SIZE
```

### 3.2 Slots (`c_slot_t`) — Per-Page Metadata

```c
struct c_slot {
    // Packed pointer to vm_page_t (or special values)
    vm_offset_t         c_packed_ptr;

    // Compressed size (packed)
    uint16_t            c_size;  // PAGE_SIZE-1 = full page (incompressible)

    // Codec used
    uint8_t             c_codec; // CCWK (WKdm) or CCLZ4 (LZ4)

    // Population count (for zero-page detection)
    uint16_t            c_popcount;
};
```

**Special Slot Values**:
```c
#define C_SLOT_EMPTY        0          // Empty slot
#define C_SLOT_SWAPPED      1          // Page swapped to disk
#define C_SLOT_INLINE_SV    2          // Single-value (zero page)
#define C_SLOT_PACKED_PTR   3          // Packed vm_page_t pointer
```

---

## 4. Compression Algorithms (from `vm_compressor_algorithms.c`)

### 4.1 Hybrid Adaptive Codec Selection

```c
// vm_compressor_algorithms.c — metacompressor()

typedef enum {
    CPRESELLZ4 = 0,   // Pre-select LZ4
    CSKIPLZ4   = 1,   // Skip LZ4 (force WKdm)
    CPRESELWK  = 2    // Pre-select WKdm
} compressor_preselect_t;

// Tunables (adjustable via sysctl)
struct compressor_tuneables_t {
    uint32_t lz4_threshold;           // 2048 bytes — LZ4 profitable threshold
    uint32_t wkdm_reeval_threshold;   // 1536 bytes — re-evaluate WKdm
    uint32_t lz4_max_failure_skips;   // 0 — max LZ4 failures before skip
    uint32_t lz4_max_failure_run_length; // ~0 — max consecutive failures
    uint32_t lz4_max_preselects;      // 0 — max LZ4 pre-selects
    uint32_t lz4_run_preselection_threshold; // ~0
    uint32_t lz4_run_continue_bytes;  // 0
    uint32_t lz4_profitable_bytes;    // 0
} vmctune;
```

### 4.2 Compression Flow

```c
int metacompressor(const uint8_t *in, uint8_t *cdst, int32_t outbufsz,
    uint16_t *codec, void *cscratch, boolean_t *incomp_copy, uint32_t *pop_count_p)
{
    int sz = -1;
    int dowk = FALSE, dolz4 = FALSE, skiplz4 = FALSE;

    // 1. Check forced codec (sysctl: vm_compressor_current_codec)
    if (vm_compressor_current_codec == CMODE_WK) dowk = TRUE;
    else if (vm_compressor_current_codec == CMODE_LZ4) dolz4 = TRUE;
    else if (vm_compressor_current_codec == CMODE_HYB) {
        // 2. Adaptive selection
        enum compressor_preselect_t presel = compressor_preselect();
        if (presel == CPRESELLZ4) dolz4 = TRUE;
        else if (presel == CSKIPLZ4) { dowk = TRUE; skiplz4 = TRUE; }
        else dowk = TRUE;
    }

    // 3. Try WKdm first (better for zeros/patterns)
    if (dowk) {
        *codec = CCWK;
        sz = WKdmC(in, cdst, scratch, incomp_copy, outbufsz, &pop_count);

        if (sz == -1) { /* WKdm failed */ }
        else if (sz == 0) { /* Single value (zero page) */ }
        else { /* Compressed */ }
    }

    // 4. Evaluate LZ4 if hybrid and WKdm not great
    if (vm_compressor_current_codec == CMODE_HYB) {
        if ((sz == -1 || sz >= vmctune.lz4_threshold) && !skiplz4) {
            dolz4 = TRUE;  // Try LZ4
        }
    }

    // 5. LZ4 compression
    if (dolz4) {
        *codec = CCLZ4;
        sz = lz4raw_encode_buffer(cdst, outbufsz, in, PAGE_SIZE, scratch);
        compressor_selector_update(sz, dowk, wksz);  // Update adaptive state
    }

    return sz;
}
```

### 4.3 WKdm (Weighted K-dictionary match)

```c
// osfmk/vm/WKdm_new.h / WKdm_new.c
// Optimized for:
//   - Zero pages (single-value encoding: 4 bytes)
//   - Repeating patterns
//   - Sparse data

// ARM64 has specialized 4KB and 16KB page versions:
#ifndef __ARM_16K_PG__
if (PAGE_SIZE == 4096) {
    WKdm_compress_4k(src, dst, scratch, limit);
} else
#endif
{
    WKdm_compress_16k(src, dst, scratch, limit);  // 16KB pages (M1+)
}
```

### 4.4 LZ4 (Fast compression)

```c
// osfmk/vm/lz4.c / lz4.h
// Yann Collet's LZ4 — extremely fast decompression
// Used when WKdm compression ratio poor (incompressible data)

sz = lz4raw_encode_buffer(cdst, outbufsz, in, PAGE_SIZE, scratch);
```

---

## 5. Compressor Lifecycle (from `vm_compressor.c`)

### 5.1 Page Compression (`vm_compressor_compress`)

```c
// Called from vm_pageout_scan when page selected for compression
kern_return_t vm_compressor_compress(vm_page_t m, boolean_t *page_compressed)
{
    // 1. Get/allocate c_segment (from c_filling_list_head)
    c_segment_t c_seg = c_seg_get_filling_segment();

    // 2. Find free slot in segment
    c_slot_t slot = c_seg_find_free_slot(c_seg);

    // 3. Compress page data
    uint8_t *src = (uint8_t *)PHYS_TO_KERN(VM_PAGE_GET_PHYS_PAGE(m));
    int compressed_size = metacompressor(src, slot_buffer, bufsize,
        &codec, scratch, &incomp_copy, &pop_count);

    if (compressed_size > 0) {
        // 4. Store compressed data in segment buffer
        slot->c_packed_ptr = C_SLOT_PACK_PTR(m);
        slot->c_size = compressed_size;
        slot->c_codec = codec;
        slot->c_popcount = pop_count;

        // 5. Update stats
        c_segment_pages_compressed++;
        *page_compressed = TRUE;
    }

    // 6. If segment full, move to age queue
    if (c_seg_is_full(c_seg)) {
        c_seg_move_to_age_queue(c_seg);
    }
}
```

### 5.2 Age Queues (LRU-like)

```c
// Multiple age queues for different "temperatures"
queue_head_t    c_age_list_head;              // Main age queue
queue_head_t    c_early_swappedin_list_head;  // Recently swapped in
queue_head_t    c_regular_swappedin_list_head;
queue_head_t    c_late_swappedin_list_head;
queue_head_t    c_early_swapout_list_head;    // Candidates for swap
queue_head_t    c_regular_swapout_list_head;
queue_head_t    c_late_swapout_list_head;
queue_head_t    c_swapio_list_head;           // I/O in progress
queue_head_t    c_swappedout_list_head;       // On disk
queue_head_t    c_swappedout_sparse_list_head; // Sparse (partial)
queue_head_t    c_major_list_head;            // Major compaction
queue_head_t    c_filling_list_head;          // Being filled
queue_head_t    c_bad_list_head;              // Errors
```

**Compaction** — merge partially-filled segments:
```c
// Minor compaction: triggered periodically
void vm_compressor_minor_compact(void) {
    // Move segments from age queues to c_minor_list_head
    // Merge slots from multiple segments into fewer segments
    // Free empty segments back to pool
}

// Major compaction: under memory pressure
void vm_compressor_major_compact(void) {
    // More aggressive merging
    // May trigger swapout
}
```

---

## 6. Decompression (`vm_compressor_decompress`)

```c
// Called on page fault for compressed page
kern_return_t vm_compressor_decompress(vm_page_t m, c_segment_t c_seg, c_slot_t slot)
{
    uint8_t *dst = (uint8_t *)PHYS_TO_KERN(VM_PAGE_GET_PHYS_PAGE(m));
    uint8_t *src = c_seg_slot_address(c_seg, slot);
    uint16_t codec = slot->c_codec;
    uint32_t csize = UNPACK_C_SIZE(slot);

    boolean_t success;
    if (codec == CCLZ4) {
        success = lz4raw_decode_buffer(dst, PAGE_SIZE, src, csize, scratch);
    } else { // CCWK
        success = WKdmD(src, dst, scratch, csize, &pop_count);
    }

    // Update slot to point to live page
    slot->c_packed_ptr = C_SLOT_PACK_PTR(m);
    c_seg->c_store.c_pages--;

    // If segment empty, free it
    if (c_seg->c_store.c_pages == 0) {
        c_seg_free(c_seg);
    }
}
```

---

## 7. Backing Store — Swap (from `vm_compressor_backing_store.c`)

### 7.1 Swap File Structure

```c
struct swapfile {
    queue_chain_t       swp_queue;      // Global swap file list
    char                *swp_path;      // Path (e.g., /private/var/vm/swapfile0)
    struct vnode        *swp_vp;        // Vnode for I/O
    uint64_t            swp_size;       // File size
    uint8_t             *swp_bitmap;    // Allocation bitmap
    unsigned int        swp_nsegs;      // Total segments
    unsigned int        swp_nseginuse;  // Segments in use
    unsigned int        swp_flags;      // SWAP_READY, SWAP_RECLAIM, SWAP_PINNED
    c_segment_t         *swp_csegs;     // Back-pointers for reclaim
    // ... delayed trim list for SSD TRIM
};
```

### 7.2 Swapout (Compressed → Disk)

```c
// vm_swapout_thread() — dedicated kernel thread
void vm_swapout_thread(void) {
    while (TRUE) {
        // 1. Get segment from c_early_swapout_list_head
        c_segment_t c_seg = c_seg_get_swapout_candidate();

        // 2. Allocate swap slot (bitmap)
        uint64_t f_offset = vm_swapfile_alloc_segment(c_seg);

        // 3. Encrypt + Write (AES-XTS)
        kern_return_t kr = vm_swapout_write(c_seg, f_offset);

        // 4. On success: move to c_swappedout_list_head
        //    Update slot to C_SLOT_SWAPPED
    }
}
```

### 7.3 Encryption (AES-XTS)

```c
// From vm_compressor_backing_store.c
#if ENCRYPTED_SWAP
#include <libkern/crypto/aesxts.h>

symmetric_xts   xts_modectx;
uint32_t        swap_crypt_key1[8];  // 256-bit key
uint32_t        swap_crypt_key2[8];  // 256-bit key

void swap_crypt_initialize(void) {
    cc_rand_generate(swap_crypt_key1, sizeof(swap_crypt_key1));
    cc_rand_generate(swap_crypt_key2, sizeof(swap_crypt_key2));
    xts_start(0, NULL, key1, keylen1, key2, keylen2, 0, 0, &xts_modectx);
}

// Per-segment encryption with unique IV (segment offset)
```

---

## 8. Phantom Cache (Speculative Pages)

```c
// CONFIG_PHANTOM_CACHE — keeps recently decompressed pages
// as "ghost" pages for fast re-access

#if CONFIG_PHANTOM_CACHE
#include <vm/vm_phantom_cache_internal.h>

// On decompression, if page not modified, can become phantom
// Phantom pages: no physical memory, but can be quickly
// re-materialized from compressor if accessed again
#endif
```

---

## 9. Statistics & Monitoring

```bash
# vm_stat output includes compressor stats:
vm_stat
# Pages compressed:        123456
# Pages decompressed:      111222
# Compressor pages:        50000
# Compressor size (bytes): 200MB

# sysctl tunables:
sysctl vm.compressor_mode          # 4 = compressor with swap
sysctl vm.compressor_current_codec # 0=WKdm, 1=LZ4, 2=Hybrid
sysctl vm_compression_limit        # 0 = unlimited
```

---

## 10. Why This Design Is Efficient

| Feature | Efficiency Gain |
|---------|-----------------|
| **In-memory compression** | Avoids ~90% of swap I/O |
| **Hybrid WKdm/LZ4** | Optimal ratio per page type |
| **Zero-page detection** | 4 bytes vs 4KB/16KB |
| **Segment-based** | Amortizes metadata overhead |
| **Age queues (LRU)** | Hot pages stay compressed in RAM |
| **Compaction** | Reduces fragmentation, frees segments |
| **Encrypted swap** | Security without performance cliff |
| **ARM64 16KB pages** | Better compression ratio, fewer segments |
| **Phantom cache** | Fast re-access for recently used compressed pages |

---

## Cross-References

| Topic | Document |
|-------|----------|
| Compression Algorithms Detail | `vm/03-compression-algorithms.md` |
| Pageout & Swap | `vm/04-pageout-swap.md` |
| pmap / Physical Map | `vm/05-pmap-physical-map.md` |
| Scheduler (pageout daemon) | `scheduling/01-scheduler-primitives.md` |

---

*Source: XNU `osfmk/vm/vm_compressor.c`, `vm_compressor_algorithms.c`, `vm_compressor_backing_store.c`, `vm_compressor_internal.h`*
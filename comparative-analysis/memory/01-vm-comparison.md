# Virtual Memory Management: macOS (XNU) vs Windows vs Linux

> **Deep Comparative Analysis** — VM architecture, page management, compression, swap, and performance characteristics.

---

## 1. VM Architecture Overview

| Aspect | XNU (macOS) | Windows NT | Linux |
|--------|-------------|------------|-------|
| **VM Model** | Mach VM (object-based, sparse) | Section Objects + VAD Tree | mm_struct + VMA + Page Cache |
| **Address Space** | Sparse, 48-bit (user), 52-bit (kernel) | 48-bit user, 57-bit kernel (5-level) | 48-bit (x86_64), 52-bit (ARM64) |
| **Page Size** | 4KB (x86), 16KB (ARM64) | 4KB (x86/ARM64), 64KB (ARM64 opt) | 4KB (x86), 4KB/16KB/64KB (ARM64) |
| **Core Abstraction** | VM Objects + Memory Objects | Section Objects (mapped files) | struct page + address_space |
| **Copy-on-Write** | Shadow objects (Mach) | Prototype PTEs + Copy-on-Access | page->mapping + COW faults |

---

## 2. macOS (XNU) — Mach VM Deep Dive

### 2.1 Core Philosophy

> **"Physical memory is a cache for virtual memory"**

```c
// Mach VM object hierarchy (osfmk/vm/vm_object.h)
struct vm_object {
    vm_object_t    shadow;        // COW chain
    vm_object_t    copy;          // Copy chain
    memory_object_t pager;        // Backing store (file, swap, device)
    queue_head_t   memq;          // Resident pages (vm_page_t)
    vm_object_offset_t size;      // Size in bytes
    // ... ref count, lock, flags
};

// Memory object = pager interface
// Types: default pager (swap), vnode pager (files), device pager, compressor pager
```

### 2.2 Key Innovations

| Feature | Implementation | Benefit |
|---------|----------------|---------|
| **Sparse Address Space** | vm_map = sparse list of entries | Fast `fork()` (no page table copy) |
| **Memory Objects** | Pager-backed persistent data | Unified file/swap/device mapping |
| **Shadow Chains** | COW via linked vm_objects | Efficient `fork()`, snapshot support |
| **UPL (Universal Page Lists)** | Batch page operations | Efficient I/O, cluster pagein/out |
| **Named Entries** | Port rights to VM objects | Secure shared memory |
| **Compressor Pager** | In-memory compression before swap | 2-4x effective RAM |

### 2.3 Memory Compressor (Unique to XNU)

```c
// vm_compressor.c — Hybrid WKdm/LZ4 adaptive compression
// Compresses inactive pages IN MEMORY before swapping to disk

// Segment = 64KB (ARM) or 256KB (x86) containing 16-64 compressed pages
// Age queues: LRU for compressed segments
// Phantom cache: recently decompressed pages kept as "ghosts" for fast re-access

// Statistics (vm_stat):
// Pages compressed:        1,234,567
// Pages decompressed:      1,112,222
// Compressor size:         2.5 GB (effective)
// Compression ratio:       ~3.2:1
```

**Why It Works**: Apple controls hardware + OS → optimized for SSD + unified memory (M-series). Compression avoids slow swap I/O entirely for most workloads.

### 2.4 pmap — Hardware Page Tables

```c
// ARM64 (Apple Silicon) — 16KB pages, 4-level (L0-L3)
// SPTM (Secure Page Table Monitor) — hardware-enforced page table isolation
// PAC (Pointer Authentication) — code pointers signed

// pmap_enter_options() with mapping_type:
//   PMAP_MAPPING_TYPE_DEFAULT
//   PMAP_MAPPING_TYPE_ROZONE      // Read-only (kernel text)
//   PMAP_MAPPING_TYPE_RESTRICTED  // No execute (kernel data)
```

---

## 3. Windows NT — Section Objects + VAD

### 3.1 Core Architecture

```c
// Virtual Address Descriptor (VAD) Tree — per-process
// Balanced tree (AVL) describing committed/reserved regions

typedef struct _MMVAD {
    struct _MMVAD *LeftChild;
    struct _MMVAD *RightChild;
    ULONG_PTR StartingVpn;
    ULONG_PTR EndingVpn;
    union {
        struct {
            ULONG CommitCharge : 19;
            ULONG NoChange : 1;
            ULONG PrivateMemory : 1;
            // ...
        };
    } u;
    struct _CONTROL_AREA *ControlArea;  // Backing section
    struct _MMPTE *FirstPrototypePte;   // Prototype PTEs for mapped files
    struct _MMPTE *LastContainingPte;
} MMVAD, *PMMVAD;

// Section Object = mapped file / pagefile backing
typedef struct _SECTION {
    struct _CONTROL_AREA *Segment;  // ControlArea = segment
    // ...
} SECTION;
```

### 3.2 Key Innovations

| Feature | Implementation | Benefit |
|---------|----------------|---------|
| **VAD Tree** | AVL tree of address ranges | Fast region lookup, no page table walk |
| **Prototype PTEs** | Shared PTE template for mapped files | Coherent file mapping across processes |
| **Working Set** | Per-process resident page tracking | Aggressive trimming, priority-based |
| **Standby/Modified Lists** | Global page lists (like LRU) | Fast page allocation, modified writer |
| **Large Pages** | 2MB/1GB (x64), 64KB (ARM64) | TLB efficiency for databases/HPC |
| **Page Combining** | Deduplicate identical pages | Memory savings (VMs, browsers) |

### 3.3 Working Set Manager

```c
// Per-process working set = resident pages
// Trimmer threads:
//   - Balance Set Manager (system-wide)
//   - Working Set Manager (per-process)

// Priority-based trimming:
//   - System cache: low priority
//   - User processes: based on priority class
//   - Shared pages: reference counting

// "Superfetch" / "SysMain" — predictive prefetching
// Traces page access patterns, preloads at boot/login
```

### 3.4 Memory Compression (Windows 10+)

```c
// Store Manager (smkm.sys) — in-kernel compression
// Similar concept to XNU but different implementation

// Compression store = dedicated memory region
// Pages compressed with XPRESS (LZ77 variant)
// Stored in "compressed page" format
// Decompressed on demand

// Key difference from XNU:
// - Windows: separate compression store (not integrated with pageout)
// - XNU: compressor IS the pageout path (seamless)
// - Windows: less aggressive, more conservative
```

---

## 4. Linux — mm_struct + VMA + Page Cache

### 4.1 Core Architecture

```c
// mm_struct = process address space
struct mm_struct {
    struct vm_area_struct *mmap;      // VMA list (also RB tree)
    struct rb_root mm_rb;             // Red-black tree for fast lookup
    pgd_t *pgd;                       // Page Global Directory
    atomic_t mm_users;                // Thread count
    atomic_t mm_count;                // Reference count
    // ... locks, counters, args
};

// vm_area_struct (VMA) = single contiguous region
struct vm_area_struct {
    unsigned long vm_start;           // Start address
    unsigned long vm_end;             // End address
    struct vm_area_struct *vm_next;   // List link
    struct rb_node vm_rb;             // RB tree link
    struct vm_operations_struct *vm_ops; // File-specific ops
    unsigned long vm_flags;           // VM_READ, VM_WRITE, VM_EXEC, VM_SHARED...
    struct file *vm_file;             // Backing file (if mapped)
    pgoff_t vm_pgoff;                 // Offset in file
    // ...
};
```

### 4.2 Page Cache — The Crown Jewel

```c
// Linux page cache = unified cache for ALL file I/O
// struct address_space = per-inode page cache
struct address_space {
    struct inode *host;               // Owning inode
    struct radix_tree_root pages;     // Page index → struct page
    spinlock_t tree_lock;             // Lock
    // ... writeback, dirty tracking
};

// struct page = physical page frame descriptor
struct page {
    unsigned long flags;              // PG_locked, PG_dirty, PG_uptodate...
    atomic_t _count;                  // Reference count
    union {
        struct address_space *mapping; // Page cache mapping
        // ... slab, buddy allocator
    };
    pgoff_t index;                    // Offset in mapping
    // ...
};
```

### 4.3 Key Innovations

| Feature | Implementation | Benefit |
|---------|----------------|---------|
| **Unified Page Cache** | All file I/O through page cache | Zero-copy, coherent, efficient |
| **Reverse Mapping (rmap)** | anon_vma + file rmap | Fast `fork()`, swap, migration |
| **Transparent Huge Pages (THP)** | khugepaged daemon | Automatic 2MB pages, no app changes |
| **KSM (Kernel Samepage Merging)** | Deduplicate identical pages | Massive savings for VMs, containers |
| **Zswap/Zram/Zcache** | Compressed swap in RAM | Configurable compression (lzo, lz4, zstd) |
| **Page Migration** | `migrate_pages()` | NUMA balancing, compaction, offline |
| **Folio (new)** | Multi-page compound page | Reduced metadata, better THP |

### 4.4 Swap & Reclaim

```c
// kswapd + direct reclaim
// LRU lists: active/inactive (file + anon)

// Watermarks: min, low, high
//   - min: direct reclaim (synchronous)
//   - low: kswapd wakes
//   - high: kswapd sleeps

// Reclaim priority: scan more aggressively under pressure
//   - Priority 0-12 (higher = more aggressive)

// writeback: flusher threads + per-bdi (backing device info)
```

---

## 5. Direct Comparison: Page Fault Handling

### 5.1 XNU (Mach VM)

```
Page Fault
    │
    ▼
vm_fault() → vm_map_lookup_entry() → find vm_map_entry
    │
    ├─► If vm_object exists: traverse shadow chain
    │
    ├─► If page resident (vm_page_t in memq): pmap_enter()
    │
    └─► If not resident: memory_object_data_request(pager)
            │
            ├─► Vnode pager: UPL read from file
            ├─► Default pager: decompress from compressor
            └─► Device pager: map device memory
```

### 5.2 Windows

```
Page Fault
    │
    ▼
MiDispatchFault() → Find VAD (MiLocateAddress)
    │
    ├─► If prototype PTE valid: copy to hardware PTE
    │
    ├─► If page in standby/modified list: repurpose
    │
    └─► If not resident: issue read to backing store
            │
            ├─► Mapped file: read from file (cached)
            ├─► Pagefile: read from pagefile
            └─► Demand zero: zero page
```

### 5.3 Linux

```
Page Fault
    │
    ▼
handle_mm_fault() → find_vma() → RB tree lookup
    │
    ├─► If VMA has vm_ops->fault: call it (file-specific)
    │       ├─► File: find page in address_space radix tree
    │       │       If not found: read from disk (submit_bio)
    │       └─► Anonymous: alloc page, zero, add to anon_vma
    │
    ├─► If COW: handle_mm_fault() → do_wp_page()
    │       copy page, update PTE
    │
    └─► Update page tables (pmd/pte), flush TLB if needed
```

---

## 6. Memory Compression Comparison

| Aspect | XNU (macOS) | Windows (Store Manager) | Linux (zswap/zram) |
|--------|-------------|-------------------------|---------------------|
| **Integration** | Core pageout path | Separate compression store | Optional (zswap=swap cache, zram=block device) |
| **Algorithm** | WKdm + LZ4 (hybrid, adaptive) | XPRESS (LZ77) + Huffman | lzo, lz4, zstd, 842 (configurable) |
| **Trigger** | Pageout daemon (inactive pages) | Working set trim + store manager | Swap write (zswap) / direct (zram) |
| **Granularity** | Segments (64KB/256KB, 16-64 pages) | Individual pages | Pages (zswap) / blocks (zram) |
| **Decompression** | On page fault (seamless) | On page fault | On swap read (zswap) / block read (zram) |
| **Phantom Cache** | Yes (recently decompressed) | No | No |
| **Stats Visibility** | vm_stat, sysctl | Performance Monitor, GetProcessMemoryInfo | /proc/meminfo, /sys/block/zram* |
| **Default Enabled** | Yes (always on macOS) | Yes (Windows 10+) | No (opt-in, distro-dependent) |
| **Effectiveness** | 2-4x RAM (unified memory) | Modest (10-30% compression) | High (zram: 3-5x, but uses RAM) |

---

## 7. Swap Architecture

| Aspect | XNU | Windows | Linux |
|--------|-----|---------|-------|
| **Swap Files** | Encrypted (AES-XTS), multiple, dynamic | pagefile.sys (single, can be multiple) | Multiple swap files/partitions, priority |
| **Encryption** | Always (per-segment IV) | Optional (BitLocker) | Optional (dm-crypt, swap files) |
| **Trim/Discard** | Automatic (SSD) | Automatic (TRIM) | discard mount option / blkdiscard |
| **Compression First** | Yes (compressor → swap) | No (compress store separate) | zswap: yes; zram: swap = compressed RAM |
| **Hibernation** | Compressed memory image | Full memory to hiberfil.sys | swsusp / uswsusp / TuxOnIce |

---

## 8. NUMA Support

| Aspect | XNU | Windows | Linux |
|--------|-----|---------|-------|
| **Architecture** | UMA (Apple Silicon = unified memory) | Full NUMA (multi-socket servers) | Full NUMA (best-in-class) |
| **Page Allocation** | N/A (single pool) | Preferred node, fallback | `alloc_pages_node()`, `numactl` |
| **Scheduler** | Thread group → cluster (P/E cores) | Ideal processor, node affinity | `sched_domains`, `numactl --cpunodebind` |
| **Memory Policy** | N/A | `SetProcessDefaultMemoryAffinity` | `mbind()`, `set_mempolicy()`, `numactl --interleave` |
| **Page Migration** | N/A | Limited | `move_pages()`, `migrate_pages()`, auto NUMA balancing |

---

## 9. Why Each Behaves This Way

### XNU: "Unified Memory + Flash First"
- Apple controls **entire stack**: CPU (M-series), GPU, RAM (unified), SSD
- **Compressor integrated with pageout** because flash is fast but not infinite
- **16KB pages** on ARM64 = better compression ratio, fewer page table entries
- **No NUMA** because Apple Silicon = single SoC with unified memory

### Windows: "Enterprise + Backward Compatibility"
- Must run on **everything**: 1-socket laptop → 64-socket server
- **VAD tree** scales better than linear list for massive address spaces
- **Prototype PTEs** enable coherent file mapping across 1000s of processes
- **Page combining** targets VM density (Hyper-V, Azure)

### Linux: "Scale from Embedded to Supercomputer"
- **Page cache unification** = single cache for all I/O = maximum efficiency
- **Reverse mapping** enables `fork()`, `migrate_pages()`, `ksm` — critical for cloud
- **Pluggable compression** (zswap/zram) = distro choice, workload tuning
- **Folio/KSM/THP** = continuous optimization for density

---

## 10. Where Each Breaks

| Workload | XNU Breaks | Windows Breaks | Linux Breaks |
|----------|------------|----------------|--------------|
| **Huge sparse heaps (TB)** | 48-bit limit (256TB) | 48-bit user (256TB) | 48-bit (x86), 52-bit (ARM64) |
| **Millions of processes** | Task port overhead | Handle table limits | pid_max, task_struct overhead |
| **Real-time + huge pages** | No PREEMPT_RT, no hugetlbfs | No hard RT, large page API complex | THP fragmentation, PREEMPT_RT not mainline |
| **GPU unified memory** | Excellent (Metal, unified) | WDDM overhead, copy engines | Heterogeneous (dma-buf, not unified) |
| **Container density** | No native containers | WSL2 = VM tax | Best (cgroups v2, KSM, page sharing) |
| **Persistent memory (PMEM)** | No DAX support | DAX (NTFS/ReFS) | DAX (ext4/xfs), ndbus — best support |
| **Deterministic allocation** | No real-time allocator | Pool tags, lookaside lists | SLUB, page pools, `GFP_ATOMIC` |

---

## Cross-References

| Topic | Document |
|-------|----------|
| XNU Memory Compressor Detail | `../../macos-architecture/vm/02-memory-compressor.md` |
| XNU VM Design | `../../macos-architecture/vm/01-mach-vm-design.md` |
| Scheduling | `scheduling/01-scheduler-comparison.md` |
| File Systems | `filesystem/01-fs-comparison.md` |

---

*Sources: XNU `osfmk/vm/`, Windows Internals Part 1/2, Linux `mm/`, `include/linux/mm.h`, `mm/vmscan.c`*
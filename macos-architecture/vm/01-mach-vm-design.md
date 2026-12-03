# Mach Virtual Memory Design — Deep Dive

> **Source**: [Kernel Programming Guide - Memory and Virtual Memory](https://developer.apple.com/library/archive/documentation/Darwin/Conceptual/KernelProgramming/vm/vm.html) · XNU `osfmk/vm/`

---

## 1. Core Philosophy: "Physical Memory is a Cache for Virtual Memory"

> From [Kernel Programming Guide - OS X VM Overview](https://developer.apple.com/library/archive/documentation/Darwin/Conceptual/KernelProgramming/vm/vm.html):
> > "The design of Mach VM centers around the concept of physical memory being a cache for virtual memory."

This fundamentally differs from traditional Unix where physical memory is the primary resource. In Mach VM:
- **Virtual address space is sparse** — only populated regions consume physical pages
- **Demand paging** — pages faulted in on first access
- **Memory objects** — persistent backing store (files, swap, device memory)
- **Copy-on-write** — `fork()` shares pages until modified

---

## 2. Key Abstractions

### 2.1 Address Space (`vm_map_t`)

```c
// osfmk/vm/vm_map.h (simplified)
struct vm_map {
    vm_map_header_t   hdr;           // Doubly-linked list of entries
    vm_map_offset_t   min_offset;    // Start of map
    vm_map_offset_t   max_offset;    // End of map
    pmap_t            pmap;          // Physical map (machine-dependent)
    // ... locks, hints, stats
};

// Each entry in the map
struct vm_map_entry {
    vm_map_offset_t   vme_start;     // Virtual address start
    vm_map_offset_t   vme_end;       // Virtual address end
    vm_object_t       vme_object;    // Backing VM object (or NULL)
    vm_object_offset_t vme_offset;   // Offset into object
    vm_prot_t         protection;    // Current protection
    vm_prot_t         max_protection;// Maximum allowed protection
    vm_inherit_t      inheritance;   // SHARED / COPY / NONE
    boolean_t         is_sub_map;    // Submap (shared library)
    boolean_t         use_pmap;      // Share physical mappings
    // ... wired, behavior, flags
};
```

**Key Properties**:
- **Sparse** — only allocated regions have entries
- **Inheritance** — `fork()` behavior: `SHARED` (threads), `COPY` (COW), `NONE`
- **Submaps** — shared libraries: code `use_pmap=TRUE` (shared), data `use_pmap=FALSE` (private copy)

### 2.2 VM Objects (`vm_object_t`)

```c
// osfmk/vm/vm_object.h (simplified)
struct vm_object {
    vm_object_t       shadow;        // Shadow object (COW chain)
    vm_object_t       copy;          // Copy object
    memory_object_t   pager;         // Backing pager (memory object)
    vm_object_offset_t size;         // Size in bytes
    queue_head_t      memq;          // Resident pages (vm_page_t)
    // ... ref count, lock, flags, pager info
};
```

**Shadow Chain** (Copy-on-Write):
```
Original Object ← Shadow 1 ← Shadow 2 ← ... ← Current
     (read-only)    (writes)     (writes)
```
- On `fork()`: child gets shadow object pointing to parent
- On write: page copied from parent to shadow, then modified
- Garbage collected: intermediate shadows removed when unreferenced

### 2.3 Memory Objects & Pagers

| Pager Type | Backing Store | Use Case |
|------------|---------------|----------|
| **Default pager** | Swap (compressed + disk) | Anonymous memory |
| **Vnode pager** | Files (APFS, NFS) | `mmap()` files, executables |
| **Device pager** | Device memory | Framebuffers, device registers |
| **Compressor pager** | Compressed memory | `vm_compressor_pager.c` |

---

## 3. Page Fault Flow

```
User Access → Page Fault (Exception)
                │
                ▼
        vm_fault() [osfmk/vm/vm_fault.c]
                │
                ├─► Lookup vm_map_entry for address
                │
                ├─► Get vm_object from entry
                │
                ├─► If shadow chain: traverse to find page
                │
                ├─► If page resident (vm_page_t in memq): map it
                │
                └─► If not resident: call pager (memory_object_data_request)
                        │
                        ├─► Vnode pager: read from file (UPL)
                        ├─► Default pager: decompress from compressor
                        └─► Device pager: map device memory
```

### 3.1 Universal Page Lists (UPL)

From [Kernel Programming Guide - Universal Page Lists](https://developer.apple.com/library/archive/documentation/Darwin/Conceptual/KernelProgramming/vm/vm.html):

```c
// UPL = batch of pages for I/O
struct upl {
    vm_object_offset_t u_offset;    // Offset in object
    upl_size_t         u_size;      // Size in bytes
    vm_page_t          *page_list;  // Array of vm_page_t
    // ... flags, io completion, mapping state
};
```

**UPL Lifecycle**:
1. `vm_map_create_upl()` — create UPL from address range
2. Pages locked in memory, marked busy
3. I/O initiated (read/write)
4. `upl_complete()` — release pages, update dirty/referenced

---

## 4. pmap — Machine-Dependent Physical Map

### 4.1 ARM64 Implementation (Apple Silicon)

```c
// osfmk/arm64/pmap.c — Key concepts

// Translation Table Levels (ARM64 16KB pages):
// L0 (PGD) → L1 (PUD) → L2 (PMD) → L3 (PTE)
// 48-bit VA: 9+9+9+13 bits (16KB) or 8+8+8+16 (4KB)

// SPTM (Secure Page Table Monitor) — hardware page table isolation
#if CONFIG_SPTM
enum pmap_mapping_type_t {
    PMAP_MAPPING_TYPE_INFER = SPTM_UNTYPED,
    PMAP_MAPPING_TYPE_DEFAULT = XNU_DEFAULT,
    PMAP_MAPPING_TYPE_ROZONE = XNU_ROZONE,        // Read-only zone
    PMAP_MAPPING_TYPE_RESTRICTED = XNU_KERNEL_RESTRICTED
};
#endif
```

### 4.2 Page Attributes (from `pmap.h`)

```c
// Cacheability / Memory Types
#define VM_MEMATTR_DEFAULT        0   // Write-back cacheable
#define VM_MEMATTR_UNCACHEABLE    1   // Uncached (device memory)
#define VM_MEMATTR_WRITE_THROUGH  2   // Write-through
#define VM_MEMATTR_WRITE_COMBINING 3  // Write-combining (framebuffer)
#define VM_MEMATTR_CACHED         4   // Explicit cached

// Page Protection
#define VM_PROT_READ    0x01
#define VM_PROT_WRITE   0x02
#define VM_PROT_EXECUTE 0x04
#define VM_PROT_ALL     (VM_PROT_READ|VM_PROT_WRITE|VM_PROT_EXECUTE)
#define VM_PROT_NO_CHANGE 0x08  // For pmap_enter_options
```

### 4.3 Key pmap Operations

| Function | Purpose |
|----------|---------|
| `pmap_enter()` | Map virtual → physical with protection |
| `pmap_remove()` | Unmap range |
| `pmap_page_protect()` | Change protection (e.g., COW → RO) |
| `pmap_disconnect()` | Remove all mappings to physical page |
| `pmap_zero_page()` | Zero a physical page (optimized) |
| `pmap_copy_page()` | Copy physical page (optimized) |

---

## 5. Memory Behavior Hints (from `vm_map_entry`)

```c
// osfmk/mach/memory_object_types.h
#define VM_BEHAVIOR_DEFAULT     0  // Default clustering
#define VM_BEHAVIOR_RANDOM      1  // Random access — no read-ahead
#define VM_BEHAVIOR_SEQUENTIAL  2  // Sequential — aggressive read-ahead
#define VM_BEHAVIOR_RSEQNTL     3  // Reverse sequential
#define VM_BEHAVIOR_WILLNEED    4  // Prefault (madvise MADV_WILLNEED)
#define VM_BEHAVIOR_DONTNEED    5  // Discard (madvise MADV_DONTNEED)
#define VM_BEHAVIOR_FREE        6  // Free immediately
#define VM_BEHAVIOR_REUSABLE    7  // Reusable (MADV_FREE_REUSABLE)
```

---

## 6. Named Entries — Shared Memory

```c
// Create shared memory object
mach_port_t named_entry;
kern_return_t kr = mach_make_memory_entry_64(
    mach_task_self(),           // Task
    &size,                      // Size (in/out)
    offset,                     // Offset in object
    VM_PROT_READ | VM_PROT_WRITE, // Protection
    &named_entry,               // Out: port right
    MACH_PORT_NULL              // Parent entry (optional)
);

// Map into another task
kr = vm_map(target_task, &address, size, mask, flags, named_entry, offset, FALSE, prot, max_prot, VM_INHERIT_DEFAULT);
```

**Submaps** — for shared libraries:
```c
// Create submap grouping multiple entries
vm_map_t submap;
vm_region_object_create(&submap, ...);  // Group mappings
// Map submap into multiple tasks — changes visible to all
```

---

## 7. Kernel Memory Allocators

| Allocator | Use Case | Source |
|-----------|----------|--------|
| `zalloc` / `kalloc` | Fixed-size objects (zone allocator) | `osfmk/kern/zalloc.c` |
| `kalloc_type` | Type-tagged allocations (MallocStackLogging) | `osfmk/kern/kalloc.c` |
| `vm_map_kmem` | Variable-size kernel virtual memory | `osfmk/vm/vm_kern.c` |
| `vm_page_alloc` | Physical pages | `osfmk/vm/vm_resident.c` |

**Zone Allocator** — per-CPU caches, magazine layers, NUMA-aware.

---

## 8. Cross-References

| Topic | Document |
|-------|----------|
| Memory Compressor | `vm/02-memory-compressor.md` |
| Compression Algorithms | `vm/03-compression-algorithms.md` |
| Pageout & Swap | `vm/04-pageout-swap.md` |
| pmap Details | `vm/05-pmap-physical-map.md` |
| Scheduler (fault handling) | `scheduling/01-scheduler-primitives.md` |

---

*Source: Kernel Programming Guide (Apple Developer Archive), XNU `osfmk/vm/` source, `osfmk/arm64/pmap.c`*
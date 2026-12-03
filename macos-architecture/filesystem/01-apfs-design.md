# APFS (Apple File System) — Deep Dive

> **Source**: Apple File System Reference · APFS open source (partial) · WWDC 2017/2018/2019 sessions · `bsd/vfs/apfs/`

---

## 1. Design Goals

| Goal | Solution |
|------|----------|
| **Flash/SSD optimized** | Copy-on-write, TRIM, no overwrite |
| **Encryption native** | Per-file, per-volume, multi-key |
| **Snapshots/Clones** | Metadata-only, instant |
| **Space sharing** | Single container, multiple volumes |
| **Crash protection** | Copy-on-write + checksums |
| **Performance** | Extent-based, I/O coalescing |

---

## 2. Container & Volume Architecture

```
APFS Container (physical partition)
│
├── Volume 1 (Macintosh HD)          ← Role: System
│   ├── File system tree
│   ├── Snapshot metadata
│   └── Encryption keys
│
├── Volume 2 (Data)                  ← Role: User data
│   ├── File system tree
│   └── Encryption keys (different)
│
├── Volume 3 (Preboot)               ← Role: Boot
│   └── Boot loader, kernel cache
│
├── Volume 4 (Recovery)              ← Role: Recovery
│   └── Recovery OS
│
└── Volume 5 (VM)                    ← Role: Swap
    └── Swap files

All volumes SHARE free space — no partitioning needed!
```

---

## 3. Core Data Structures

### 3.1 B-Tree (Bε-tree variant)

```c
// APFS uses B-trees for:
// - File system tree (fs_tree)
// - Extent tree (extents)
// - Snapshots tree
// - Omaps (object maps)

// Node structure (simplified)
struct btree_node {
    uint32_t    btn_magic;        // 'BTRN'
    uint32_t    btn_crc32;        // Checksum
    uint64_t    btn_oid;          // Object ID
    uint64_t    btn_generation;   // Generation (COW)
    uint16_t    btn_level;        // 0 = leaf, >0 = internal
    uint16_t    btn_nkeys;        // Number of keys
    // Keys + values follow
};
```

### 3.2 Object Identifiers

```
Every filesystem object has 64-bit OID:
- File/directory: inode number
- Extent: extent record
- Snapshot: snapshot ID
- Volume: volume ID

OIDs allocated monotonically (never reused) → simplifies snapshots
```

### 3.3 Extent-Based Allocation

```c
// File data stored as extents (not block lists)
struct extent_record {
    uint64_t    er_start;         // Logical offset in file
    uint64_t    er_length;        // Length in bytes
    uint64_t    er_phys_addr;     // Physical block address
    uint32_t    er_flags;         // Compressed, encrypted, etc.
};

// Benefits:
// - Fewer metadata entries for large files
// - Natural TRIM alignment
// - Easy clone (share extents)
```

---

## 4. Copy-on-Write (CoW)

### 4.1 Write Path

```
Write to file at offset X:
1. Lookup extent containing X
2. If extent shared (refcount > 1):
   a. Allocate new physical block
   b. Copy data to new block
   c. Update extent to point to new block
   d. Decrement old extent refcount
3. Modify data in (new) block
4. Update fs_tree with new generation number
5. Write metadata blocks (also CoW)
```

### 4.2 Crash Protection

```
Metadata updates are atomic:
- Each btree node has generation number
- Write new node → flush → update parent pointer → flush
- On crash: generation mismatch detected → rollback to last consistent state
- No journal needed (CoW provides consistency)
```

---

## 5. Snapshots

```c
// Snapshot = frozen root of fs_tree at point in time
// Created instantly (metadata only)
// Mountable read-only

// Snapshot structure:
struct snapshot {
    uint64_t    snap_oid;           // Snapshot OID
    uint64_t    snap_fs_tree_oid;   // Root of fs_tree at snapshot time
    uint64_t    snap_extents_oid;   // Root of extent tree
    char        snap_name[256];     // Name (e.g., "com.apple.TimeMachine.2024-01-15")
    uint64_t    snap_time;          // Creation time
};

// Space accounting:
// - Shared extents counted once
// - Unique extents attributed to snapshot
// - Deleting snapshot: decrement refcounts, free unreferenced extents
```

---

## 6. Clones (File/Dir Copy-on-Write)

```c
// clonefile() / cp -c / FICLONE ioctl
// Creates new inode sharing ALL extents with source
// Modifications trigger CoW per-extent

// Implementation:
// 1. New inode created (new OID)
// 2. fs_tree points to SAME extent records
// 3. Extent refcounts incremented
// 4. On write: CoW as normal

// Space: O(1) clone creation, only modified data consumes space
```

---

## 7. Encryption

### 7.1 Encryption Models

| Model | Keys | Use Case |
|-------|------|----------|
| **Unencrypted** | None | Non-sensitive |
| **Single-key** | 1 volume key | Simple encryption |
| **Multi-key** | Per-file + per-extent | FileVault, per-file keys |

### 7.2 Key Hierarchy

```
Volume Key (wrapped by KEK)
    │
    ├── File Key (per file)
    │     │
    │     └── Extent Key (per extent, derived)
    │
    └── Metadata Key (fs_tree, extents, etc.)

KEK (Key Encryption Key) derived from:
- User password (PBKDF2)
- Hardware UID (Secure Enclave)
- Recovery key
```

---

## 8. Space Sharing & Allocation

### 8.1 Allocator (Bitmap + Free Lists)

```c
// APFS uses:
// - Bitmap for allocated blocks
// - Free lists per size class (like buddy allocator)
// - Allocation groups (AG) for parallelism

// Allocation:
// 1. Find AG with free space
// 2. Search free list for extent size
// 3. Mark bitmap, update free lists
// 4. Return physical address
```

### 8.2 TRIM Integration

```c
// Automatic TRIM on free:
// - When extent freed, issue TRIM to SSD
// - Batched for performance
// - Configurable: trimforce, triminterval

// Space reclamation:
// - Snapshot deletion → free unreferenced extents → TRIM
// - Clone modification → CoW → old extent freed → TRIM
```

---

## 9. Fusion Drive (APFS + HDD)

```c
// Fusion Drive = SSD + HDD presented as single APFS container
// APFS manages tiering:

// Hot data (frequently accessed) → SSD
// Cold data (rarely accessed) → HDD

// Tiering policy:
// - New writes → SSD
// - Read heat tracking (per-extent)
// - Periodic demotion: cold extents → HDD
// - Promotion: hot extents on HDD → SSD (on read)

// Metadata ALWAYS on SSD (low latency critical)
```

---

## 10. Compression

```c
// Transparent compression (since macOS 10.13)
// - LZFSE (Apple's LZ-based, optimized for Apple Silicon)
// - Zlib (compatibility)

// Enabled per-file (com.apple.decmpfs xattr)
// Compressed extents flagged in extent record
// Decompression on read (cached in memory)

// Typical savings: 30-50% for system files, apps
```

---

## 11. Why APFS Design Is Efficient

| Feature | Efficiency Gain |
|---------|-----------------|
| **Copy-on-write** | No journal overhead; crash-safe |
| **Extent-based** | Less metadata, better SSD alignment |
| **Snapshots/Clones** | Instant, space-efficient backups/copies |
| **Space sharing** | No partition resizing; dynamic allocation |
| **Native encryption** | No FUSE/loop overhead; hardware AES |
| **TRIM integration** | SSD longevity, sustained performance |
| **Fusion tiering** | SSD speed for hot data, HDD capacity for cold |
| **Compression** | Transparent space savings |
| **Checksums** | Silent data corruption detection |
| **Allocation groups** | Parallel allocation on multi-core |

---

## Cross-References

| Topic | Document |
|-------|----------|
| VM / Swap | `vm/04-pageout-swap.md` |
| IOKit Storage | `iokit/01-iokit-architecture.md` |
| Encryption | `security/02-amfi-codesign.md` |
| Memory Compressor | `vm/02-memory-compressor.md` |

---

*Source: Apple File System Reference, APFS documentation, WWDC sessions, `bsd/vfs/apfs/` source*
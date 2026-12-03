# File System Comparison: macOS (APFS) vs Windows (NTFS/ReFS) vs Linux (ext4/XFS/btrfs/ZFS)

> **Deep Comparative Analysis** — FS architecture, features, performance, reliability, and use cases.

---

## 1. File System Overview

| Aspect | APFS (macOS) | NTFS (Windows) | ReFS (Windows Server) | ext4 (Linux) | XFS (Linux) | btrfs (Linux) | ZFS (Linux/FreeBSD) |
|--------|--------------|----------------|----------------------|--------------|-------------|---------------|---------------------|
| **Type** | Copy-on-write (CoW) | Journaling | Copy-on-write | Journaling | Journaling | Copy-on-write | Copy-on-write |
| **Max Volume** | 8 EiB | 256 TiB (8 EiB theoretical) | 35 PiB | 1 EiB | 8 EiB | 16 EiB | 256 ZiB |
| **Max File** | 8 EiB | 256 TiB | 35 PiB | 16 TiB | 8 EiB | 16 EiB | 16 EiB |
| **Snapshots** | Native (instant) | VSS (shadow copy) | Native | LVM (external) | Native (v5.10+) | Native | Native |
| **Clones** | Native (reflink) | Dedup (post-process) | Native | reflink (v4.20+) | reflink (v4.5+) | Native | Native |
| **Compression** | Transparent (LZFSE) | Transparent (LZNT1) | Transparent (XPRESS) | No (e4crypt) | No | Transparent (zstd/lzo) | Transparent (lz4/zstd) |
| **Encryption** | Native (per-file/vol) | BitLocker (volume) | BitLocker | fscrypt (per-file) | fscrypt (per-file) | Native (per-file) | Native (per-dataset) |
| **Deduplication** | No | Post-process | Real-time | No | No (v5.12+) | Native | Native |
| **RAID** | No (Apple RAID) | Storage Spaces | Native (mirror/parity) | md/raid | md/raid | Native (RAID 0/1/10/5/6) | Native (RAID-Z) |
| **Checksums** | Metadata only | No (ReFS: yes) | Data + metadata | Metadata only | Metadata only | Data + metadata | Data + metadata |
| **Self-Healing** | No | No | Yes (with mirror) | No | No | Yes (with RAID) | Yes (with redundancy) |

---

## 2. APFS (Apple File System) — Deep Dive

### 2.1 Core Design

> **Apple File System Reference** — Designed for Flash/SSD, encryption-first, snapshots/clones native

```
APFS Container (physical partition, GUID)
│
├── Volume 1 (Macintosh HD)        ← Role: System (sealed, signed)
│   ├── File system tree (fs_tree)
│   ├── Extent tree (extents)
│   ├── Snapshot metadata
│   └── Encryption keys (per-volume)
│
├── Volume 2 (Data)                ← Role: User data
│   ├── File system tree
│   └── Encryption keys (different)
│
├── Volume 3 (Preboot)             ← Role: Boot
│   └── Boot loader, kernel cache
│
├── Volume 4 (Recovery)            ← Role: Recovery OS
│
└── Volume 5 (VM)                  ← Role: Swap files
```

**Key Innovation**: All volumes **share free space** — no partitioning needed!

### 2.2 Core Data Structures

```c
// B-Tree (Bε-tree variant) for all metadata
// Node structure:
struct btree_node {
    uint32_t    btn_magic;        // 'BTRN'
    uint32_t    btn_crc32;        // Fletcher64 checksum
    uint64_t    btn_oid;          // Object ID (unique, monotonic)
    uint64_t    btn_generation;   // Generation (CoW)
    uint16_t    btn_level;        // 0 = leaf, >0 = internal
    uint16_t    btn_nkeys;        // Number of keys
    // Keys + values follow
};

// Object Identifiers (64-bit, never reused)
//   - Files/dirs: inode number
//   - Extents: extent record
//   - Snapshots: snapshot ID
//   - Volumes: volume ID

// Extent-based allocation (not block lists)
struct extent_record {
    uint64_t    er_start;         // Logical offset in file
    uint64_t    er_length;        // Length in bytes
    uint64_t    er_phys_addr;     // Physical block address
    uint32_t    er_flags;         // Compressed, encrypted, etc.
};
```

### 2.3 Copy-on-Write (CoW)

```c
// Write path:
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

// Crash protection: Metadata updates atomic
// - Write new node → flush → update parent pointer → flush
// - On crash: generation mismatch → rollback to last consistent state
// - No journal needed (CoW provides consistency)
```

### 2.4 Snapshots & Clones

```c
// Snapshot = frozen root of fs_tree at point in time
struct snapshot {
    uint64_t    snap_oid;
    uint64_t    snap_fs_tree_oid;
    uint64_t    snap_extents_oid;
    char        snap_name[256];
    uint64_t    snap_time;
};

// Creation: INSTANT (metadata only)
// Space: Shared extents counted once
// Deletion: Decrement refcounts, free unreferenced extents

// Clone (cp -c / FICLONE ioctl):
// 1. New inode created
// 2. fs_tree points to SAME extent records
// 3. Extent refcounts incremented
// 4. On write: CoW per-extent (not whole file)
// Space: O(1) creation, only modified data consumes space
```

### 2.5 Encryption

```c
// Models:
//   Unencrypted
//   Single-key (volume key)
//   Multi-key (per-file + per-extent) — FileVault

// Key hierarchy:
Volume Key (wrapped by KEK)
    │
    ├── File Key (per file)
    │     └── Extent Key (per extent, derived)
    │
    └── Metadata Key (fs_tree, extents, etc.)

// KEK derived from:
//   - User password (PBKDF2)
//   - Hardware UID (Secure Enclave)
//   - Recovery key
```

### 2.6 Compression

```c
// Transparent compression (LZFSE - Apple's LZ-based)
// Enabled per-file (com.apple.decmpfs xattr)
// Compressed extents flagged in extent record
// Decompression on read (cached in memory)

// Typical savings: 30-50% for system files, apps
```

### 2.7 Fusion Drive (APFS + HDD)

```c
// Fusion Drive = SSD + HDD as single APFS container
// APFS manages tiering:
//   Hot data → SSD
//   Cold data → HDD
//   Metadata ALWAYS on SSD

// Tiering policy:
//   - New writes → SSD
//   - Read heat tracking (per-extent)
//   - Periodic demotion: cold → HDD
//   - Promotion: hot on HDD → SSD (on read)
```

---

## 3. NTFS (New Technology File System) — Windows

### 3.1 Architecture

```c
// NTFS = Master File Table (MFT) + Journaling ($LogFile)
// Everything is a file (including MFT, bitmap, log)

MFT Record (1 KB typical):
├── Header (FILE0 magic, sequence #, link count, flags)
├── Standard Information (times, attributes)
├── Attribute List (if >1 attr)
├── File Name (multiple: DOS, Win32, POSIX)
├── Security Descriptor (ACL)
├── Data Attribute (resident or non-resident)
│   └── Resident: < 700 bytes stored in MFT
│   └── Non-resident: runs (extents) = VCN → LCN mapping
├── Index Root / Allocation (for directories)
└── Bitmap (for attribute)

// $LogFile = circular journal (redo/undo)
//   - Metadata transactions only (not data)
//   - Recovery at mount
```

### 3.2 Key Features

| Feature | Implementation |
|---------|----------------|
| **Journaling** | $LogFile (metadata only), $UsnJrnl (change journal) |
| **Compression** | LZNT1 (per-file, chunk-based 16-cluster) |
| **Sparse Files** | Zero runs not allocated |
| **Reparse Points** | Junctions, symlinks, mount points, WSL |
| **ACLs** | Security Descriptor (DACL/SACL) per file |
| **EFS** | Per-file encryption (DESX/AES) + user cert |
| **BitLocker** | Volume encryption (AES-XTS) + TPM |
| **VSS** | Shadow copies (block-level snapshots) |
| **Deduplication** | Post-process (chunk store + reparse points) |
| **Storage Spaces** | Software RAID (mirror/parity) + tiering |

### 3.3 Modern NTFS (Windows 10/11)

```c
// New features:
- LZNT1 + XPRESS (better compression)
- File-level tiering (Storage Spaces Direct)
- ReFS-style integrity streams (optional)
- Case-sensitive directories (WSL)
- Win32 long paths (>260 chars)
- OneFS compatibility (Isilon)
```

---

## 4. ReFS (Resilient File System) — Windows Server

### 4.1 Architecture

```c
// ReFS = Built for resilience, not general-purpose
// CoW metadata, alloc-on-write, integrity streams

// Key differences from NTFS:
// - No MFT (B+ tree for all metadata)
// - No hard links, no short names, no object IDs
// - No EFS, no compression (until Win 10 1709)
// - No quotas, no USN journal (has change tracking)
// - Block cloning (reflink) native
// - Integrity streams: checksum every 64KB
// - Salvage: mount even with corruption (read-only)
// - Mirror/Parity: native (Storage Spaces)
```

### 4.2 Use Cases

| Use Case | ReFS | NTFS |
|----------|------|------|
| **Hyper-V VMs** | ✅ (block cloning, integrity) | ❌ |
| **SQL Server** | ✅ (accelerated VDI) | ✅ |
| **File Server** | ✅ (dedup, integrity) | ✅ |
| **Boot/System** | ❌ | ✅ |
| **Removable Media** | ❌ | ✅ |
| **General Apps** | ❌ (compatibility) | ✅ |

---

## 5. Linux File Systems

### 5.1 ext4 (Fourth Extended)

```c
// Evolution: ext2 → ext3 (journal) → ext4 (extents, delayed alloc)
// Most widely used Linux FS

// Features:
// - Extent-based (48-bit physical blocks, up to 128MB per extent)
// - Delayed allocation (batch alloc, reduce fragmentation)
// - Multiblock allocation (mballoc)
// - Journal checksums (crc32c)
// - Online defrag (e4defrag)
// - Inline data (small files in inode)
// - Encryption (fscrypt, per-file/dir)
// - Project quotas
// - Metadata checksums (metadata_csum)

// Limits: 1 EiB volume, 16 TiB file, 4B inodes
```

### 5.2 XFS

```c
// High-performance, parallel I/O (SGI origin)
// Used by: RHEL default, large storage, media

// Features:
// - Allocation groups (AGs) = parallel allocation
// - B+ trees for everything (inodes, extents, free space)
// - Delayed allocation + speculative preallocation
// - Direct I/O optimized (no page cache)
// - Online grow (xfs_growfs)
// - Online repair (xfs_repair -n)
// - Reflink (v5.10+)
// - Quotas (project, group, user)
// - DMAPI (HSM)
// - CRC32c metadata checksums

// Limits: 8 EiB volume/file, 2^64 inodes
// Best for: Large files, high concurrency, media workloads
```

### 5.3 btrfs (B-Tree FS)

```c
// CoW, snapshots, RAID, subvolumes
// Used by: Fedora default, SUSE, Synology, Facebook

// Features:
// - CoW everything (data + metadata)
// - Snapshots (instant, read-only + writable)
// - Subvolumes (namespace within FS)
// - Native RAID: 0, 1, 10, 5, 6 (parity experimental)
// - Compression: zstd, lzo, zlib (per-file/mount)
// - Deduplication (userspace: duperemove)
// - Send/receive (incremental backup)
// - Subpage checksums (crc32c)
// - Self-healing (with RAID 1/10/5/6)
// - Device replace, balance, scrub

// Issues: RAID 5/6 write hole, ENOSPC fragmentation
// Best for: Snapshots, compression, integrated RAID
```

### 5.4 ZFS (Zettabyte FS)

```c
// Enterprise-grade, pooled storage (Sun → OpenZFS)
// Not in kernel tree (CDDL license) — DKMS/kmod

// Features:
// - Storage pools (zpool) = multiple vdevs
// - vdev types: mirror, raidz (1/2/3), special, log, cache
// - Copy-on-write + transaction groups (TXG)
// - Snapshots + clones (instant, space-efficient)
// - Send/receive (remote replication)
// - Compression: lz4 (default), zstd, gzip, zle
// - Deduplication (RAM-intensive!)
// - ARC (Adaptive Replacement Cache) + L2ARC (SSD cache)
// - SLOG (Separate Log Device) for sync writes
// - Self-healing (scrub + redundancy)
// - Delegated administration
// - Native encryption (per-dataset)
// - ZSTD fast compression

// Best for: Enterprise storage, NAS, backup, containers
```

---

## 6. Performance Comparison

| Workload | APFS | NTFS | ReFS | ext4 | XFS | btrfs | ZFS |
|----------|------|------|------|------|-----|-------|-----|
| **Small file create** | ★★★★★ | ★★★☆☆ | ★★★☆☆ | ★★★★☆ | ★★★☆☆ | ★★★☆☆ | ★★★☆☆ |
| **Large sequential write** | ★★★★★ | ★★★★☆ | ★★★★★ | ★★★★☆ | ★★★★★ | ★★★★☆ | ★★★★★ |
| **Random read (SSD)** | ★★★★★ | ★★★★☆ | ★★★★☆ | ★★★★☆ | ★★★★★ | ★★★★☆ | ★★★★★ |
| **Random write (SSD)** | ★★★★★ | ★★★☆☆ | ★★★★★ | ★★★★☆ | ★★★★☆ | ★★★☆☆ | ★★★★★ |
| **Metadata heavy** | ★★★★★ | ★★★☆☆ | ★★★★☆ | ★★★★☆ | ★★★★★ | ★★★☆☆ | ★★★★★ |
| **Snapshot create** | ★★★★★ (instant) | ★★☆☆☆ (VSS) | ★★★★★ | ★★★☆☆ (LVM) | ★★★★★ | ★★★★★ | ★★★★★ |
| **Clone/reflink** | ★★★★★ | ★★★☆☆ (dedup) | ★★★★★ | ★★★★☆ | ★★★★☆ | ★★★★★ | ★★★★★ |
| **Compression** | ★★★★★ (LZFSE) | ★★★☆☆ | ★★★★☆ | ❌ | ❌ | ★★★★★ | ★★★★★ |
| **Encryption** | ★★★★★ (native) | ★★★★☆ (BitLocker) | ★★★★☆ | ★★★★☆ (fscrypt) | ★★★★☆ | ★★★★★ | ★★★★★ |
| **RAID/Redundancy** | Apple RAID | Storage Spaces | Native | md/raid | md/raid | Native | Native (RAID-Z) |
| **Self-healing** | No | No | Yes | No | No | Yes (RAID) | Yes |

---

## 7. Why Each Behaves This Way

### APFS: "Flash-First + Apple Ecosystem"
- **CoW** = perfect for SSD (no overwrite, natural TRIM)
- **Unified container** = no partition resizing pain
- **Encryption native** = FileVault zero-overhead
- **Snapshots/clones** = Time Machine, APFS Instant Clone (VMs)
- **LZFSE** = Apple Silicon optimized compression
- **Weakness**: No RAID, no dedup, no self-healing, macOS-only

### NTFS: "Compatibility + Enterprise Features"
- **MFT** = simple, proven, 30 years of optimization
- **Journaling** = metadata only (fast), $UsnJrnl for apps
- **ACLs/EFS/BitLocker** = enterprise security
- **VSS** = backup integration
- **Storage Spaces** = software RAID
- **Weakness**: Fragmentation, no CoW, no native snapshots/clones, no checksums

### ReFS: "Resilience Over Features"
- **CoW metadata** = never overwrite metadata
- **Integrity streams** = detect/correct corruption
- **Block cloning** = Hyper-V VM optimization
- **Mirror/Parity** = Storage Spaces integration
- **Weakness**: No boot, limited compatibility, no EFS/compression (historically)

### ext4: "Conservative Evolution"
- **Extents** = better than indirect blocks
- **Delayed allocation** = batch writes, less fragmentation
- **Journal checksums** = corruption detection
- **fscrypt** = per-file encryption
- **Weakness**: No CoW, no snapshots, no RAID, no self-healing

### XFS: "Parallelism at Scale"
- **Allocation Groups** = parallel allocation on many cores
- **B+ trees** = O(log n) for everything
- **Direct I/O** = bypass page cache for databases
- **Online grow/repair** = zero downtime
- **Weakness**: No shrink, no native snapshots (until recently), no RAID

### btrfs: "Modern Features Integrated"
- **CoW** = snapshots, clones, send/receive
- **Compression** = transparent, multiple algorithms
- **RAID** = integrated (but 5/6 risky)
- **Subvolumes** = lightweight namespaces
- **Weakness**: ENOSPC issues, RAID 5/6 write hole, fragmentation

### ZFS: "Enterprise Storage OS"
- **Pooled storage** = zpool manages multiple vdevs
- **ARC/L2ARC/SLOG** = intelligent caching
- **Self-healing** = scrub + redundancy = data integrity
- **Send/receive** = efficient replication
- **Weakness**: RAM hungry (dedup), not in kernel, CDDL license

---

## 8. Where Each Breaks

| Scenario | APFS | NTFS | ReFS | ext4 | XFS | btrfs | ZFS |
|----------|------|------|------|------|-----|-------|-----|
| **Cross-platform (dual boot)** | ❌ | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ |
| **Windows boot** | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **macOS boot** | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **Linux root** | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ (DKMS) |
| **Large scale (PB+)** | ❌ | ❌ | ✅ | ❌ | ✅ | ⚠️ | ✅ |
| **Embedded (small)** | ❌ | ❌ | ❌ | ✅ | ⚠️ | ⚠️ | ❌ |
| **Database (OLTP)** | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ✅ |
| **VM images** | ✅ (clones) | ⚠️ | ✅ (clones) | ⚠️ | ⚠️ | ✅ | ✅ |
| **Backup (snapshots)** | ✅ | ⚠️ (VSS) | ✅ | ⚠️ | ✅ | ✅ | ✅ |
| **RAID 5/6** | ❌ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ✅ (RAID-Z) |
| **Self-healing** | ❌ | ❌ | ✅ | ❌ | ❌ | ✅ | ✅ |
| **Deduplication** | ❌ | ⚠️ (post) | ✅ | ❌ | ⚠️ | ✅ | ✅ |

---

## Cross-References

| Topic | Document |
|-------|----------|
| APFS Design | `../../macos-architecture/filesystem/01-apfs-design.md` |
| XNU VM (swap on APFS) | `../../macos-architecture/vm/04-pageout-swap.md` |
| IOKit Storage | `../../macos-architecture/iokit/01-iokit-architecture.md` |

---

*Sources: Apple File System Reference, Microsoft NTFS/ReFS docs, Linux kernel `fs/` source, OpenZFS documentation*
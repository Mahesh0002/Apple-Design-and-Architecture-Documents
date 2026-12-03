# macOS Architecture Deep Dive — Comprehensive Documentation

> **Authoritative source-based documentation** compiled from Apple's official Kernel Programming Guide, XNU open source (apple-oss-distributions), Energy Efficiency Guides, and WWDC sessions.

## Document Index

### 1. Kernel Architecture
| Document | Description |
|----------|-------------|
| `kernel/01-xnu-hybrid-architecture.md` | XNU = Mach + BSD + IOKit hybrid kernel design |
| `kernel/02-mach-fundamentals.md` | Tasks, threads, ports, IPC, VM objects, scheduling |
| `kernel/03-bsd-layer.md` | POSIX, processes, file systems, networking, syscalls |
| `kernel/04-iokit-driver-framework.md` | C++ driver model, nubs, matching, power management |

### 2. Virtual Memory & Memory Management
| Document | Description |
|----------|-------------|
| `vm/01-mach-vm-design.md` | Sparse address spaces, VM objects, memory objects, pagers |
| `vm/02-memory-compressor.md` | **vm_compressor.c** — WKdm/LZ4 hybrid, segment management |
| `vm/03-compression-algorithms.md` | **vm_compressor_algorithms.c** — Adaptive codec selection |
| `vm/04-pageout-swap.md` | **vm_pageout_xnu.h, vm_compressor_backing_store.c** — Swap, reclaim |
| `vm/05-pmap-physical-map.md` | **pmap.h** — ARM64/x86_64 page tables, SPTM, page attributes |

### 3. Scheduling & Thread Management
| Document | Description |
|----------|-------------|
| `scheduling/01-scheduler-primitives.md` | **sched_prim.c** — Timeshare, priorities, run queues |
| `scheduling/02-realtime-scheduling.md` | **sched_rt.c** — EDF, deadline constraints, spill/steal |
| `scheduling/03-thread-groups-qos.md` | **thread_group.c/h** — QoS tiers, thread groups, coalitions |
| `scheduling/04-timer-coalescing.md` | **timer_call.c** — App Nap, timer coalescing, leeway |
| `scheduling/05-resource-coalitions.md` | **coalition.c** — Resource/Jetsam coalitions, ledgers |

### 4. Interprocess Communication
| Document | Description |
|----------|-------------|
| `ipc/01-mach-ipc-fundamentals.md` | Ports, port rights, port sets, MIG |
| `ipc/02-kernel-messages.md` | **ipc_kmsg.c** — kmsg layout, descriptors, trailers |
| `ipc/03-ipc-ports.md` | **ipc_port.c** — Port lifecycle, requests, notifications |
| `ipc/04-xpc-distributed.md` | XPC, launchd, service discovery, sandbox IPC |

### 5. Power & Energy Efficiency
| Document | Description |
|----------|-------------|
| `power/01-energy-efficiency-guide.md` | QoS, work intervals, timer coalescing, App Nap |
| `power/02-clpc-performance-control.md` | **machine.h** — P-states, C-states, cluster management |
| `power/03-thermal-management.md` | CPU throttling, GPU/ANE power, thermal zones |
| `power/04-battery-optimization.md` | Dark wake, maintenance wake, background tasks |

### 6. IOKit & Device Drivers
| Document | Description |
|----------|-------------|
| `iokit/01-iokit-architecture.md` | Registry, nubs, drivers, matching, probing |
| `iokit/02-power-management.md` | IOPMPowerSource, idle, sleep/wake, device power |
| `iokit/03-interrupts-dma.md` | MSI/MSI-X, interrupt controllers, DMA mapping |

### 7. Grand Central Dispatch
| Document | Description |
|----------|-------------|
| `gcd/01-gcd-architecture.md` | libdispatch, queues, QoS, thread pool, vouchers |
| `gcd/02-qos-work-intervals.md` | QoS propagation, work intervals, priority inversion |

### 8. File System (APFS)
| Document | Description |
|----------|-------------|
| `filesystem/01-apfs-design.md` | Copy-on-write, snapshots, clones, encryption |
| `filesystem/02-apfs-performance.md` | I/O patterns, trim, compression, fusion drive |

### 9. Security Architecture
| Document | Description |
|----------|-------------|
| `security/01-sandbox-seatbelt.md` | Seatbelt, sandbox profiles, syscall filtering |
| `security/02-amfi-codesign.md` | AMFI, code signing, trust cache, hardened runtime |
| `security/03-entitlements.md` | Entitlements, provisioning, platform binary |
| `security/04-pointer-authentication.md` | PAC, APA, ptrauth, JOP mitigation |

### 10. Performance Analysis
| Document | Description |
|----------|-------------|
| `performance/01-instruments-profiling.md` | Instruments, dtrace, kperf, kdebug |
| `performance/02-memory-performance.md` | Compression stats, swap, phantom cache, jetsam |
| `performance/03-scheduler-performance.md` | Run queue latency, preemption, spill/steal |

---

## Key Source References

| Source | Location | Content |
|--------|----------|---------|
| **XNU Kernel Source** | `https://github.com/apple-oss-distributions/xnu` | Complete kernel source (Mach, BSD, IOKit) |
| **Kernel Programming Guide** | Apple Developer Archive | Mach, VM, Scheduler, IPC, Drivers |
| **Energy Efficiency Guide** | Apple Developer Archive | QoS, Timer Coalescing, App Nap |
| **opensource.apple.com** | `https://opensource.apple.com/releases` | Historical releases, build docs |

---

## How to Use This Documentation

1. **Start with** `kernel/01-xnu-hybrid-architecture.md` for the big picture
2. **Deep dive** into each subsystem using the numbered documents
3. **Cross-reference** source files (linked in each doc) for implementation details
4. **Search** for specific terms: `WKdm`, `timer_coalescing`, `thread_group`, `coalition`, `pmap`

---

## Version Information

- **XNU Version**: Based on `apple-oss-distributions/xnu` main branch (macOS 15+ / iOS 18+)
- **Documentation Date**: December 2026
- **Sources**: Apple open source releases, Kernel Programming Guide (archived), WWDC sessions

---

*All source code excerpts are under Apple Public Source License 2.0. Documentation is for educational/research purposes.*
# XNU Hybrid Kernel Architecture — Deep Dive

> **Source**: [apple-oss-distributions/xnu](https://github.com/apple-oss-distributions/xnu) · [Kernel Programming Guide](https://developer.apple.com/library/archive/documentation/Darwin/Conceptual/KernelProgramming/)

---

## 1. Why Hybrid? The Design Rationale

```
┌─────────────────────────────────────────────────────────────────────┐
│                         USER SPACE                                  │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌───────────┐  │
│  │  App 1      │  │  App 2      │  │  launchd    │  │  XPC Svcs │  │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘  └─────┬─────┘  │
└─────────┼────────────────┼────────────────┼───────────────┼────────┘
          │ Mach IPC       │ Mach IPC       │ Mach IPC      │
          ▼                ▼                ▼               ▼
┌─────────────────────────────────────────────────────────────────────┐
│                         KERNEL SPACE (Single Address Space)        │
│  ┌──────────────────┐  ┌──────────────────┐  ┌────────────────┐   │
│  │     MACH         │  │      BSD         │  │    IOKit       │   │
│  │  ┌────────────┐  │  │  ┌────────────┐  │  │ ┌────────────┐ │   │
│  │  │ Tasks/     │  │  │  │ Processes  │  │  │ │ Drivers    │ │   │
│  │  │ Threads    │  │  │  │ Files/     │  │  │ │ (C++)      │ │   │
│  │  │ VM         │  │  │  │ Network    │  │  │ │ Matching   │ │   │
│  │  │ IPC/Ports  │  │  │  │ Sockets    │  │  │ │ Power Mgmt │ │   │
│  │  │ Scheduler  │  │  │  │ Syscalls   │  │  │ │ Registry   │ │   │
│  │  └────────────┘  │  │  └────────────┘  │  │ └────────────┘ │   │
│  └────────┬─────────┘  └────────┬─────────┘  └───────┬────────┘   │
│           │                     │                      │           │
│           └─────────────────────┼──────────────────────┘           │
│                                 ▼                                  │
│                    ┌────────────────────────┐                      │
│                    │   Platform Expert      │                      │
│                    │   (pexpert)            │                      │
│                    │   - Interrupt ctl      │                      │
│                    │   - CPU topology       │                      │
│                    │   - Power mgmt (CLPC)  │                      │
│                    └────────────────────────┘                      │
└─────────────────────────────────────────────────────────────────────┘
```

**Key Insight**: Unlike pure microkernel (Mach 3.0) where servers run in user space, XNU links Mach + BSD + IOKit into **one kernel address space** for performance. Direct function calls replace RPC overhead.

> From [Kernel Programming Guide - Mach Overview](https://developer.apple.com/library/archive/documentation/Darwin/Conceptual/KernelProgramming/Mach/Mach.html):
> > "This is primarily for performance; it is much faster to make a direct call between linked components than it is to send messages or do remote procedure calls (RPC) between separate tasks."

---

## 2. Source Tree Structure (from XNU README)

```
xnu/
├── bsd/              # BSD subsystem (processes, FS, net, syscalls)
├── osfmk/            # Mach kernel (osfmk = OSF Mach Kernel)
│   ├── kern/         # Scheduler, threads, timers, locks, coalitions
│   ├── vm/           # Virtual memory, compressor, pmap
│   ├── ipc/          # Mach IPC (ports, messages, port sets)
│   ├── mach/         # Mach kernel interfaces (traps, MIG defs)
│   ├── iokit/        # IOKit C++ runtime (in libkern/)
│   └── ...
├── iokit/            # IOKit Kernel framework (C++ driver model)
├── libkern/          # C++ runtime for kernel (IOKit base classes)
├── libsa/            # Standalone library (boot)
├── libsyscall/       # Syscall stubs for userspace
├── pexpert/          # Platform expert (CPU, interrupt, power)
├── security/         # MAC Framework, sandbox, AMFI
├── config/           # Build configs per platform (ARM64, x86_64)
└── tools/            # Kernel debugging/profiling tools
```

---

## 3. Mach Layer — Core Abstractions

From [Kernel Programming Guide - Mach Overview](https://developer.apple.com/library/archive/documentation/Darwin/Conceptual/KernelProgramming/Mach/Mach.html):

### 3.1 Fundamental Abstractions

| Abstraction | Description | Source |
|-------------|-------------|--------|
| **Task** | Resource container: virtual address space, port namespace, threads | `osfmk/kern/task.c` |
| **Thread** | Unit of execution; minimal state (registers); belongs to one task | `osfmk/kern/thread.c` |
| **Port** | Secure simplex communication channel; capability-based security | `osfmk/ipc/ipc_port.c` |
| **Port Right** | Send / Receive / Send-once; transferred via IPC | `osfmk/ipc/ipc_right.c` |
| **IPC** | Messages, RPC, notifications, semaphores, lock sets | `osfmk/ipc/ipc_kmsg.c` |
| **VM Object** | Internal memory management unit; backed by memory objects | `osfmk/vm/memory_object.c` |
| **Memory Object** | Pager-managed persistent data; mapped into address spaces | `osfmk/vm/memory_object.c` |
| **Clock/Timer** | Real-time, monotonic, timers with leeway/coalescing | `osfmk/kern/timer.c`, `timer_call.c` |

### 3.2 Task/Thread Implementation

```c
// osfmk/kern/task.h (simplified)
struct task {
    vm_map_t          map;           // Virtual address space
    ipc_space_t       itk_space;     // Port namespace (rights)
    thread_t          threads;       // Thread list
    ledger_t          ledger;        // Resource accounting
    coalition_t       coalitions[COALITION_NUM_TYPES];  // Resource/Jetsam
    // ... scheduling, memory, security fields
};

// osfmk/kern/thread.h (simplified)
struct thread {
    task_t            task;          // Owning task
    thread_group_t    thread_group;  // QoS / scheduling group
    sched_pri         sched_pri;     // Current priority
    uint64_t          runtime;       // CPU time consumed
    // ... machine state, wait queues, timers
};
```

**Key Design**: Task = resource container (expensive), Thread = execution unit (lightweight). Multiple threads share task's address space and port rights.

---

## 4. BSD Layer — POSIX Personality

The BSD layer provides:
- **Process model**: `proc_t` wraps Mach `task_t` + POSIX semantics (PID, credentials, signals)
- **File systems**: VFS layer, APFS, NFS, tmpfs
- **Networking**: TCP/IP stack, sockets, PF_KEY, PF_SYSTEM
- **Syscalls**: BSD syscall vector + Mach traps
- **Resource limits**: `rlimit`, `getrlimit`, `setrlimit` (see `bsd/kern/kern_resource.c`)

```c
// bsd/sys/proc_internal.h (simplified)
struct proc {
    task_t              task;           // Mach task
    pid_t               p_pid;          // Process ID
    kauth_cred_t        p_ucred;        // Credentials
    struct plimit       *p_limit;       // Resource limits
    struct filedesc     *p_fd;          // File descriptors
    struct sigacts      *p_sigacts;     // Signal handlers
    coalition_t         p_coalitions[]; // Resource/Jetsam coalitions
    // ... scheduling, memory, audit
};
```

---

## 5. IOKit — C++ Driver Framework

Unique to XNU: **C++ in kernel** for device drivers.

| Component | Purpose |
|-----------|---------|
| `IOService` | Base class for all drivers/nubs |
| `IONub` | Represents hardware bus (PCIe, USB, I2C, SPI) |
| `IOService::probe()` | Match driver to device |
| `IOService::start()` | Initialize hardware |
| `IOPMrootDomain` | Power management coordination |
| `IORegistry` | Device tree (like Linux sysfs) |

**Matching**: Property-based (dictionary matching) — not hardcoded probe order.

---

## 6. Platform Expert (pexpert) — Hardware Abstraction

`osfmk/pexpert/` + `osfmk/kern/machine.h` define platform-specific operations:

```c
// osfmk/kern/machine.h — Key callbacks
extern void machine_thread_going_on_core(thread_t new_thread,
    thread_urgency_t urgency, uint64_t sched_latency, ...);

extern void machine_thread_going_off_core(thread_t old_thread, ...);

extern void machine_switch_perfcontrol_context(perfcontrol_event event,
    uint64_t timestamp, uint32_t flags, ...);

extern void machine_perfcontrol_running_timer_expire(uint64_t now,
    uint32_t flags, int cpu_id, uint64_t *timeout_ticks);

#if CONFIG_THREAD_GROUPS
extern void machine_thread_group_init(struct thread_group *tg);
extern void machine_thread_group_flags_update(struct thread_group *tg, uint32_t flags);
#endif
```

**CLPC (Closed Loop Performance Control)** — Apple's dynamic frequency/voltage scaling:
- Runs in kernel thread group `THREAD_GROUP_PERF_CONTROLLER`
- Receives scheduler hints via `machine_switch_perfcontrol_context`
- Manages P-states (frequency), C-states (idle), cluster online/offline

---

## 7. Boot Sequence (High Level)

```
1. Bootloader (iBoot) → loads kernelcache (prelinked kernel + kexts)
2. kernel_entry() → pexpert early init (MMU, timers, CPU topology)
3. vm_bootstrap() → pmap_init(), zone allocator, kernel map
4. mach_init() → IPC, scheduler, clock, timers
5. bsd_init() → proc 0 (kernel_task), proc 1 (launchd)
6. IOKit init → device tree, matching, driver probe/start
7. launchd (PID 1) → userspace bootstrap
```

---

## 8. Key Configurations (config/)

```
config/
├── MASTER          # Base config
├── ARM64/          # Apple Silicon (M1/M2/M3/M4)
│   ├── RELEASE     # Production
│   ├── DEVELOPMENT # Debug asserts, KASAN
│   └── DEBUG       # Full debug
├── X86_64/         # Intel Macs (legacy)
└── COMMON/         # Shared options
```

**Important Config Options**:
```makefile
# config/ARM64/RELEASE
CONFIG_SCHED_TIMESHARE_CORE=1    # Timeshare scheduler
CONFIG_SCHED_EDGE=1              # Edge scheduler (RT spill/steal)
CONFIG_THREAD_GROUPS=1           # QoS thread groups
CONFIG_COALITIONS=1              # Resource/Jetsam coalitions
CONFIG_FREEZE=1                  # Process freeze (iOS)
CONFIG_IOSCHED=1                 # I/O scheduler tiers
CONFIG_PHANTOM_CACHE=1           # Phantom cache (speculative pages)
CONFIG_SPTM=1                    # Secure Page Table Monitor (ARM64)
CONFIG_PMAP_CS=1                 # Code signing enforcement in pmap
```

---

## 9. Why This Architecture Is Efficient

| Design Choice | Efficiency Gain |
|---------------|-----------------|
| **Single kernel address space** | No context switch for Mach↔BSD↔IOKit calls |
| **Mach VM = sparse address spaces** | Efficient `fork()` (copy-on-write), shared memory |
| **Port rights = capabilities** | Fine-grained security without syscalls |
| **Thread groups + QoS** | Latency-critical work never starved by background |
| **Timer coalescing + leeway** | CPU stays in deep C-states longer |
| **Memory compressor (WKdm/LZ4)** | Avoids swap I/O; 2-4x compression ratio |
| **Clutch scheduler + edge spill/steal** | Real-time threads meet deadlines on heterogeneous CPUs |
| **SPTM / PAM / PAC** | Hardware-enforced security with near-zero overhead |
| **Coalitions + ledgers** | Per-app resource accounting without polling |

---

## 10. Cross-References

| Topic | Document |
|-------|----------|
| Mach Scheduling | `scheduling/01-scheduler-primitives.md` |
| Real-time Scheduling | `scheduling/02-realtime-scheduling.md` |
| Thread Groups / QoS | `scheduling/03-thread-groups-qos.md` |
| Virtual Memory | `vm/01-mach-vm-design.md` |
| Memory Compressor | `vm/02-memory-compressor.md` |
| IPC Internals | `ipc/01-mach-ipc-fundamentals.md` |
| Power Management | `power/02-clpc-performance-control.md` |
| IOKit Drivers | `iokit/01-iokit-architecture.md` |

---

*Source: XNU source (apple-oss-distributions/xnu main branch), Kernel Programming Guide (Apple Developer Archive), opensource.apple.com releases*
# Scheduler Comparison: macOS (XNU) vs Windows vs Linux

> **Deep Comparative Analysis** — Scheduling algorithms, thread models, real-time, QoS, power-aware scheduling, and scalability.

---

## 1. Scheduler Architecture Overview

| Aspect | XNU (macOS) | Windows NT | Linux |
|--------|-------------|------------|-------|
| **Algorithm** | Multi-band priority + QoS + Clutch | 32-level priority + Dynamic boost + QoS | CFS (Completely Fair Scheduler) + EEVDF |
| **Real-time** | Soft RT (Time Constraint Policy) | Hard RT (Priority 16-31) | PREEMPT_RT (optional), SCHED_FIFO/RR |
| **Thread Model** | Mach threads (kernel) + pthreads (1:1) | Native threads (1:1) + User-mode scheduling | clone() → 1:1 (NPTL) |
| **QoS/Priority** | 6-tier QoS + thread groups | 7 priority classes + CPU priority | nice (-20..19) + cgroups + sched_attr |
| **Power-aware** | CLPC (firmware) + timer coalescing | PPM (Processor Power Mgmt) + Core Parking | CPUIdle + cpufreq + schedutil + EAS |
| **Scalability** | Per-cluster runqueues (P/E cores) | Per-processor runqueues + Groups | Per-CPU runqueues + sched_domains |
| **Preemption** | Voluntary + AST + RT preempt | Preemptive + DPC/APC + IRQL | Voluntary + Preemptible + PREEMPT_RT |

---

## 2. macOS (XNU) — Multi-Band + QoS + Clutch

### 2.1 Priority Bands (from Kernel Programming Guide)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        XNU PRIORITY BANDS (High → Low)                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  REAL-TIME BAND (96-127)                                                    │
│  ─────────────────────────                                                 │
│  • Time Constraint Policy: "A cycles per B cycles"                         │
│  • EDF (Earliest Deadline First) within band                               │
│  • Spill/steal across P/E clusters (CONFIG_SCHED_EDGE)                     │
│  • Used by: CoreAudio, VideoToolbox, ARKit                                 │
│                                                                             │
│  KERNEL MODE ONLY (81-95)                                                   │
│  ─────────────────────────                                                 │
│  • IOKit workloops, interrupt handlers                                     │
│  • Higher than ALL user threads                                            │
│                                                                             │
│  SYSTEM HIGH PRIORITY (64-80)                                               │
│  ─────────────────────────                                                 │
│  • Boosted threads (I/O completion, lock handoff)                          │
│  • Temporary elevation                                                     │
│                                                                             │
│  NORMAL TIMESHARE (0-63)                                                    │
│  ─────────────────────────                                                 │
│  • BASEPRI_DEFAULT = 31                                                    │
│  • Dynamic priority decay based on CPU usage                               │
│  • QoS tiers mapped to sub-ranges:                                         │
│       USER_INTERACTIVE:  33-47   (foreground UI)                          │
│       USER_INITIATED:    25-32   (user-triggered work)                    │
│       DEFAULT:           17-24   (general purpose)                        │
│       UTILITY:            9-16   (background I/O)                         │
│       BACKGROUND:         1-8    (maintenance)                            │
│       MAINTENANCE:        0      (idle-time work)                         │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Thread Groups & Clutch Scheduler

```c
// Thread groups (osfmk/kern/thread_group.c) — QoS-based scheduling units
// Each group has its own Clutch scheduler (hierarchical fair queuing)

struct thread_group {
    uint64_t tg_id;
    char tg_name[32];
    uint32_t tg_flags;              // EFFICIENT, APPLICATION, CRITICAL, BEST_EFFORT
    cluster_type_t tg_recommendation; // P-core / E-core / SMP
#if CONFIG_SCHED_CLUTCH
    struct sched_clutch tg_sched_clutch; // Per-group runqueues
#endif
};

// Clutch scheduler (osfmk/kern/sched_clutch.c):
// - Hierarchical: system > background > applications
// - Weighted fair queuing between groups
// - Prevents priority inversion across groups
// - Thread group flags affect scheduling:
//   CRITICAL: never depress priority
//   BEST_EFFORT: aggressive decay, capped at BACKGROUND
//   UI_APP: boost to USER_INTERACTIVE band
```

### 2.3 Real-Time Scheduling (sched_rt.c)

```c
// Time Constraint Policy — NOT fixed priority!
// Thread declares: "Need computation=3ms every period=10ms"

// EDF runqueue per processor set (cluster):
struct rt_queue {
    rt_queue_pri_t rt_queue_pri[MAXPRI - BASEPRI_RTQUEUES + 1];
    uint64_t bitmap;               // Priority bitmap
    uint32_t earliest_deadline;    // Global earliest deadline
    uint32_t constraint;           // Tightest constraint
};

// Safety: Unsafe quanta tracking
// If thread exceeds computation without blocking → demote
#define MAX_UNSAFE_RT_QUANTA 100
#define SAFE_RT_MULTIPLIER 2

// Spill/Steal (Apple Silicon P/E cores):
// CLPC configures matrix: which clusters can spill/steal RT threads
// Default: homogeneous only (P→P, E→E), not P↔E
```

### 2.4 Timer Coalescing & App Nap

```c
// timer_call.c — Two-level timer queues
// Short-term: per-CPU, precise
// Long-term: global, batched (threshold = 1 sec x86, disabled ARM)

// QoS-based coalescing windows (leeway):
//   REALTIME:       ~100 µs   (minimal)
//   USER_INTERACTIVE: ~1 ms
//   USER_INITIATED: ~5 ms
//   DEFAULT:       ~10 ms
//   UTILITY:       ~50 ms
//   BACKGROUND:   ~100+ ms   (maximum)

// App Nap: Invisible apps → THREAD_QOS_BACKGROUND + THREAD_GROUP_BEST_EFFECT
// Effects: max timer coalescing, I/O throttling, CPU limit (400Hz preempt)
```

### 2.5 Power-Aware Scheduling (CLPC)

```c
// CLPC = Closed Loop Performance Control (firmware)
// Kernel provides HINTS, firmware decides P/C states

// machine_thread_going_on_core(thread, urgency, sched_latency, same_pri_latency)
// machine_work_interval_notify(thread, kwi_args) — proactive core warmup

// Urgency levels:
//   NORMAL, USER_CRITICAL, KERNEL_CRITICAL, REALTIME

// PCS (Powered Cores State) — dynamic core online/offline
// Thread group recommendation → CLPC powers cores
```

---

## 3. Windows NT — 32-Level Priority + Dynamic Boost

### 3.1 Priority Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        WINDOWS PRIORITY LEVELS (High → Low)                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  REAL-TIME CLASS (16-31)  ← Requires SE_INCREASE_QUOTA privilege           │
│  ─────────────────────────                                                │
│  • Priority 31: Critical (system threads only)                            │
│  • Priority 16-30: Time-critical applications                             │
│  • NO dynamic priority adjustment                                         │
│  • PREEMPTS ALL lower threads                                             │
│                                                                             │
│  HIGH PRIORITY CLASS (13-15)                                               │
│  ─────────────────────────                                                │
│  • Time-sensitive user apps                                               │
│                                                                             │
│  ABOVE NORMAL (10-12)                                                      │
│  NORMAL CLASS (7-9)        ← Default for most processes                   │
│  BELOW NORMAL (4-6)                                                      │
│  IDLE CLASS (1-3)          ← Only runs when CPU idle                      │
│                                                                             │
│  PRIORITY 0: Zero page thread, system idle                                │
│                                                                             │
│  DYNAMIC BOOST (within NORMAL class):                                     │
│  ─────────────────────────                                                │
│  • Foreground boost: +2 (user interactive)                                │
│  • I/O completion: temporary boost                                        │
│  • Wait satisfaction: boost                                               │
│  • CPU starvation: boost (priority inversion avoidance)                   │
│  • Boost decays over time (quantum expiration)                            │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Scheduler Data Structures

```c
// Per-processor Ready Queues (PRCB — Processor Control Block)
typedef struct _KPRCB {
    // Priority arrays (32 levels)
    LIST_ENTRY DispatcherReadyListHead[MAXIMUM_PRIORITY];  // 32 lists
    ULONG ReadySummary;           // Bitmap of non-empty queues
    ULONG QueueIndex;             // Highest non-empty priority

    // Thread selection
    PKTHREAD NextThread;          // Pre-selected next thread
    PKTHREAD IdleThread;          // Per-CPU idle thread

    // Power management
    struct _PPM_PERF_STATE *PerfStates;  // P-states
    // Core parking state
} KPRCB;

// Thread priority
typedef struct _KTHREAD {
    KPRIORITY Priority;           // Current (0-31)
    KPRIORITY BasePriority;       // Process base
    KPRIORITY QuantumReset;       // Quantum remaining
    // ...
    UCHAR Preempted;              // Was preempted
    UCHAR AdjustIncrement;        // Boost amount
    UCHAR AdjustReason;           // Why boosted
} KTHREAD;
```

### 3.3 Quantum & Preemption

```c
// Quantum = time slice (variable by priority class)
//   REALTIME:     Quantum = 6 * clock_interval (no decay)
//   VARIABLE:     Quantum = 2-12 * clock_interval (decays)

// Clock interval: ~15.6 ms (default), ~1 ms (multimedia timer)
// Multimedia timer (timeBeginPeriod): global resolution change (bad for power)

// Preemption:
//   - Higher priority thread ready → immediate preempt (IRQL = DISPATCH_LEVEL)
//   - Quantum expiry → DPC queued → context switch
//   - No voluntary preemption points in kernel (mostly)
```

### 3.4 CPU Priority Management (CPPM)

```c
// Processor Power Management (PPM) — OS-controlled P-states/C-states
// Unlike macOS CLPC (firmware), Windows manages in OS

// P-state selection:
//   - Utilization-based (perf history)
//   - Policy: Performance / Balanced / Power Saver
//   - Per-core or coordinated (Intel HWP)

// Core Parking:
//   - Park/unpark logical processors based on load
//   - Deep C-states for parked cores
//   - Override: "High Performance" = no parking

// Heterogeneous (ARM64 / Intel Hybrid):
//   - Thread scheduler aware of P/E cores
//   - "Quality of Service" hints (QoS) from apps
//   - Less mature than macOS CLPC
```

### 3.5 UMS (User-Mode Scheduling)

```c
// Windows 7+ — User-Mode Scheduling for high-throughput servers
// Application manages its own threads on top of kernel "Scheduler Activations"

// UMS Thread = lightweight user thread
// Kernel provides: completion lists, scheduler activations
// Used by: SQL Server, IIS (high concurrency)
// Bypasses kernel scheduler for user-mode threads
```

---

## 4. Linux — CFS + EEVDF + Real-Time

### 4.1 CFS (Completely Fair Scheduler) — 2.6.23 to 6.6

```c
// "Fair" = equal CPU time proportional to weight (nice)
// Virtual runtime (vruntime) tracks CPU consumption

struct sched_entity {
    struct load_weight load;        // Weight (1024 = nice 0)
    struct rb_node run_node;        // RB tree node (sorted by vruntime)
    u64 vruntime;                   // Virtual runtime
    u64 exec_start;                 // Start time of current run
    u64 sum_exec_runtime;           // Total CPU time
    // ...
};

// RB tree: leftmost = smallest vruntime = next to run
// pick_next_task(): rb_first() of cfs_rq->tasks_timeline

// Weight calculation:
//   nice 0  → weight 1024
//   nice -20 → weight 88761 (highest)
//   nice +19 → weight 15 (lowest)

// Slice = period * weight / total_weight
// Target latency: sysctl_sched_latency_ns (default 6ms)
// Min granularity: sysctl_sched_min_granularity_ns (0.75ms)
```

### 4.2 EEVDF (Earliest Eligible Virtual Deadline First) — 6.6+

```c
// Replaces CFS — more mathematically sound fairness
// Each task gets: deadline = vruntime + slice
// Eligible if vruntime ≤ system_vruntime

struct sched_entity {
    u64 vruntime;           // Virtual runtime (lag)
    u64 deadline;           // vruntime + slice
    u64 slice;              // Time slice (weight-based)
    u64 eligible_at;        // When becomes eligible
    // ...
};

// pick_next_task(): eligible task with earliest deadline
// Better: no "thundering herd" on wakeup, precise latency control
// Latency nice: sysctl_sched_latency_nice (scales slice with nice)
```

### 4.3 Real-Time Scheduling

```c
// SCHED_FIFO / SCHED_RR (POSIX)
// Priority 1-99 (99 highest) — separate from nice (-20..19)

// RT runqueue: 100 priority arrays (active + expired)
// SCHED_FIFO: runs until blocks/yields
// SCHED_RR: round-robin within priority (timeslice)

// PREEMPT_RT (Real-Time Patch Set):
//   - Spinlocks → mutexes (preemptible)
//   - Interrupt threads (threaded IRQs)
//   - Preemptible critical sections
//   - Priority inheritance (PI) for mutexes
//   - Not fully mainline (parts merged, rest in -rt tree)

// SCHED_DEADLINE (Earliest Deadline First):
//   - struct sched_attr: runtime, deadline, period
//   - Constant Bandwidth Server (CBS) enforcement
//   - Hard real-time capable (with PREEMPT_RT)
```

### 4.4 Scheduling Domains & NUMA

```c
// Hierarchical load balancing
struct sched_domain {
    struct sched_domain *parent;
    struct sched_group *groups;     // CPU groups at this level
    unsigned long min_interval;     // Min balance interval
    unsigned long max_interval;     // Max balance interval
    unsigned int flags;             // SD_LOAD_BALANCE, SD_NUMA, etc.
    // ...
};

// Levels (bottom-up):
//   SMT (hyperthread siblings)
//   MC (multi-core)
//   NUMA (node)
//   ALL (system)

// load_balance(): periodic + idle + exec
//   - Pull tasks from busiest group
//   - NUMA balancing: migrate to local memory
```

### 4.5 cgroups v2 + PSI (Pressure Stall Information)

```c
// cgroup v2: unified hierarchy, thread-granular
// cpu.controller: weight (relative), max (quota/period)

// PSI — measures stall time (CPU, memory, I/O)
// /proc/pressure/cpu:
//   some avg10=0.00 avg60=0.00 avg300=0.00
//   full avg10=0.00 avg60=0.00 avg300=0.00

// Used by: systemd-oomd, facebook's oomd, kubelet
// "some" = at least one task stalled
// "full" = all tasks stalled (system unusable)
```

### 4.6 Power-Aware Scheduling

```c
// EAS (Energy-Aware Scheduling) — ARM64 big.LITTLE / DSA
// Uses CPU capacity (arch_scale_cpu_capacity) + task utilization

// schedutil governor: frequency = utilization * max_freq
// cpufreq: ondemand, conservative, performance, powersave

// CPUIdle: C-state selection (menu, ladder governors)
// intel_idle: hardware-driven C-states

// Thermal: thermal zones, cooling devices, passive/active trips
```

---

## 5. Direct Comparison: Thread Wakeup & Selection

### 5.1 XNU

```
Wakeup (thread_wakeup):
    │
    ▼
thread_setrun() → thread_group_update_recommendation()
    │
    ├─► If RT: rt_thread_enqueue() → EDF queue → signal processor
    │
    ├─► If timeshare: compute_priority() → runq_enqueue()
    │       Priority = BASEPRI_DEFAULT - (usage / decay)
    │       QoS → priority band mapping
    │
    └─► CLPC notified: machine_thread_going_on_core() with urgency

Selection (thread_select):
    │
    ▼
1. RT queue (earliest deadline) → if runnable, run
2. Clutch scheduler (thread group hierarchy)
3. Timeshare runq (highest priority, bitmap scan)
4. Idle thread
```

### 5.2 Windows

```
Wakeup (KiReadyThread):
    │
    ▼
KiAcquireThreadLock → Priority = Thread->Priority
    │
    ├─► If boosted: apply boost (AdjustIncrement)
    │
    ▼
KiInsertQueueThread → PRCB->DispatcherReadyListHead[priority]
    PRCB->ReadySummary |= (1 << priority)
    │
    ▼
If priority > current thread: KiRequestDispatchInterrupt (IPI)

Selection (KiSelectNextThread):
    │
    ▼
1. PRCB->NextThread (pre-selected) → if valid, run
2. Scan ReadySummary bitmap (highest priority first)
3. Remove from list, set NextThread
4. Idle thread (priority 0)
```

### 5.3 Linux (EEVDF)

```
Wakeup (ttwu_do_wakeup):
    │
    ▼
enqueue_task_fair() → vruntime = max(vruntime, cfs_rq->min_vruntime)
    │
    ├─► place_entity(): vruntime -= slice (new task bonus)
    │
    ▼
rb_insert() into cfs_rq->tasks_timeline (by deadline)

Selection (pick_next_task_fair):
    │
    ▼
1. RT class (SCHED_FIFO/RR/DEADLINE) → if runnable, run
2. Fair class:
     Find leftmost eligible (vruntime ≤ system_vruntime)
     with earliest deadline
3. Idle class (SCHED_IDLE)
4. idle_task
```

---

## 6. Scalability Comparison

| Metric | XNU | Windows | Linux |
|--------|-----|---------|-------|
| **Max CPUs (practical)** | ~192 (M2 Ultra 24c × 8) | 64 (client), 640 (server) | 4096+ (tested 8192) |
| **Runqueue Locking** | Per-cluster + clutch locks | Per-PRCB (per-CPU) | Per-CPU rq_lock + RCU |
| **Load Balancing** | Cluster-aware (CLPC) | Perf-aware, group-aware | sched_domains, NUMA |
| **Cache Affinity** | Thread group → cluster | Ideal processor, affinity | SD_WAKE_AFFINE, cache_hot |
| **Huge Thread Counts** | Moderate (port overhead) | Good (handle table) | Excellent (pid_namespaces) |
| **Context Switch Cost** | ~1-2 µs | ~1-3 µs | ~0.5-1 µs (fastest) |

---

## 7. Why Each Behaves This Way

### XNU: "QoS First, Power Second"
- **User experience** = responsive UI, smooth audio/video
- **QoS tiers** map directly to user perception (interactive > background)
- **CLPC firmware** handles P/C states — OS just provides hints
- **Unified memory** = no NUMA complexity, but P/E cores need spill/steal
- **Timer coalescing** aggressive for battery (App Nap)

### Windows: "Compatibility + Enterprise"
- **32 fixed priorities** = deterministic, debuggable
- **Dynamic boost** = responsive feel without QoS APIs
- **PPM in OS** = works on any hardware (not just Apple)
- **Core parking** = saves power on servers with many idle cores
- **UMS** = niche but critical for SQL/IIS scale

### Linux: "Fairness + Flexibility"
- **CFS/EEVDF** = mathematically fair, no priority inversion
- **cgroups** = multi-tenancy, containers, cloud native
- **Pluggable schedulers** = `sched_ext` (eBPF), RT patch
- **NUMA-first** = scales to massive systems
- **PSI** = observability for automation (k8s, systemd)

---

## 8. Where Each Breaks

| Scenario | XNU Fails | Windows Fails | Linux Fails |
|----------|-----------|---------------|-------------|
| **Hard real-time** | Soft RT only | No PREEMPT_RT | PREEMPT_RT not mainline |
| **Massive scale (1000+ cores)** | Limited NUMA | Licensing, scheduler locks | Excels |
| **GPU compute scheduling** | Metal only | WDDM overhead | Best (DRM, compute shaders) |
| **Container density** | No native | WSL2 = VM tax | Best (cgroups v2, KSM) |
| **Deterministic latency** | Timer coalescing fights | DPC/ISR latency | isolcpus + nohz_full + PREEMPT_RT |
| **Heterogeneous (P/E) cores** | CLPC firmware | Immature QoS | EAS (good but complex) |
| **Priority inversion** | Clutch helps | Priority boost | PI mutexes (PREEMPT_RT) |
| **Sched extensibility** | Fixed | UMS (niche) | `sched_ext` (eBPF) — best |

---

## Cross-References

| Topic | Document |
|-------|----------|
| XNU Scheduler Primitives | `../../macos-architecture/scheduling/01-scheduler-primitives.md` |
| XNU Real-Time | `../../macos-architecture/scheduling/02-realtime-scheduling.md` |
| XNU Thread Groups/QoS | `../../macos-architecture/scheduling/03-thread-groups-qos.md` |
| XNU Timer Coalescing | `../../macos-architecture/scheduling/04-timer-coalescing.md` |
| XNU CLPC | `../../macos-architecture/power/02-clpc-performance-control.md` |

---

*Sources: XNU `osfmk/kern/sched_prim.c`, `sched_rt.c`, `thread_group.c`, `timer_call.c`; Windows Internals Part 1; Linux `kernel/sched/`, `kernel/sched/fair.c`, `kernel/sched/eevdf.c`*
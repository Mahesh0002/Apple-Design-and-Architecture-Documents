# Scheduler Primitives (sched_prim.c) — Deep Dive

> **Source**: XNU `osfmk/kern/sched_prim.c` (9,755 lines) · [Kernel Programming Guide - Mach Scheduling](https://developer.apple.com/library/archive/documentation/Darwin/Conceptual/KernelProgramming/scheduler/scheduler.html)

---

## 1. Scheduler Overview

XNU uses a **multi-priority timeshare scheduler** with **real-time** and **fixed-priority** bands:

```
Priority Bands (from Kernel Programming Guide):
┌─────────────────────────────────────────────────────────────────────┐
│  REAL-TIME BAND (highest)                                           │
│  ─────────────────────────                                          │
│  Threads with time constraints (A cycles per B cycles)             │
│  Used by: CoreAudio, video playback, VR                            │
│                                                                     │
│  KERNEL MODE ONLY                                                   │
│  ─────────────────────────                                          │
│  Kernel threads needing priority above all user threads            │
│  (I/O Kit workloops, interrupt handlers)                           │
│                                                                     │
│  SYSTEM HIGH PRIORITY                                               │
│  ─────────────────────────                                          │
│  Threads boosted above normal (e.g., I/O completion)               │
│                                                                     │
│  NORMAL BAND (lowest)                                               │
│  ─────────────────────────                                          │
│  Standard timeshare threads (most user threads)                    │
│  Priority dynamically adjusted based on CPU usage                  │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 2. Core Data Structures (from `sched_prim.c`)

### 2.1 Processor Set (`processor_set_t`)

```c
// osfmk/kern/processor.h (relevant fields)
struct processor_set {
    // Run queues per priority
    run_queue_t       runq[NRQS];           // Timeshare run queues
    rt_queue_t        rt_runq;              // Real-time run queue
    sched_clutch_t    clutch;               // Clutch scheduler (per-cluster)

    // Available CPUs for this pset
    cpumap_t          available_cpumap;
    cpumap_t          recommended_cpumap;   // CLPC recommended online CPUs

    // Scheduler state
    uint32_t          pset_type;            // SMP, ASMP, etc.
    boolean_t         is_SMT;               // Simultaneous Multi-Threading
};
```

### 2.2 Run Queue Structure

```c
// osfmk/kern/sched_prim.c

// Timeshare priorities: 0-63 (BASEPRI_DEFAULT = 31)
#define BASEPRI_DEFAULT       31
#define BASEPRI_FOREGROUND    34  // Boosted for foreground apps
#define BASEPRI_RTQUEUES      64  // Real-time starts here
#define MAXPRI                127 // Maximum priority

// Per-priority run queue
struct run_queue {
    queue_head_t      runq;           // Thread queue
    int               count;          // Thread count
    uint32_t          bitmap[NRQS/32]; // Priority bitmap for fast lookup
};

// Real-time queue (EDF - Earliest Deadline First)
struct rt_queue {
    rt_queue_pri_t    rt_queue_pri[MAXPRI - BASEPRI_RTQUEUES + 1];
    // Bitmap for fast priority lookup
    uint64_t          bitmap;
    uint32_t          count;
    uint32_t          earliest_deadline;
    uint32_t          constraint;
};
```

### 2.3 Thread Scheduling Fields

```c
// osfmk/kern/thread.h (scheduling-relevant fields)
struct thread {
    // Priority
    integer_t         sched_pri;        // Current priority
    integer_t         sched_pri_fixed;  // Fixed priority (if set)
    integer_t         max_priority;     // Maximum allowed

    // Timeshare
    uint32_t          cpu_usage;        // CPU usage for decay
    uint32_t          sched_usage;      // Scheduler usage
    uint32_t          depress_timer;    // Priority depress timer

    // Real-time
    struct thread_realtime {
        uint32_t      deadline;         // Absolute deadline
        uint32_t      computation;      // Computation time needed
        uint32_t      constraint;       // Period
        uint32_t      preemptible;      // Can be preempted
    } realtime;

    // Scheduling hints
    thread_urgency_t  urgency;          // URGENCY_NORMAL, USER_CRITICAL, etc.
    thread_qos_t      qos;              // QoS tier (see thread_group.md)

    // Processor affinity
    processor_t       bound_processor;  // Bound to specific CPU
    cpumap_t          affinity_set;     // Allowed CPUs

    // Run queue state
    run_queue_t       *runq;            // Current run queue
    boolean_t         runq_entered;     // On run queue
};
```

---

## 3. Timeshare Scheduling Algorithm

### 3.1 Priority Calculation

```c
// From sched_prim.c — simplified
// Priority = base_priority - (cpu_usage / decay_factor)

// Default quantum (time slice)
#define DEFAULT_PREEMPTION_RATE     100   // 100 Hz = 10ms quantum
#define DEFAULT_BG_PREEMPTION_RATE  400   // 400 Hz = 2.5ms for background

// Quantum varies by priority
uint32_t std_quantum;      // ~10ms for normal
uint32_t min_std_quantum;  // Minimum quantum
uint32_t bg_quantum;       // Shorter for background

// Load calculation (every 15ms)
uint32_t sched_load_compute_interval_us = 15000;
_Atomic uint64_t sched_load_compute_deadline;
```

### 3.2 Priority Decay (Aging)

```c
// From sched_prim.c — compute thread priority
void compute_priority(thread_t thread, boolean_t is_background)
{
    // Usage decay: higher usage → lower priority
    uint32_t usage = thread->cpu_usage;

    // Decay factor (accelerated aging)
    uint32_t decay_factor = sched_decay_usage_age_factor;  // 1 = 5/8^n

    // Foreground can decay past default to resolve inversions
    int decay_band_limit = sched_pri_decay_band_limit;  // +2 above default

    // Compute new priority
    int new_pri = BASEPRI_DEFAULT - (usage / decay_factor);

    // Clamp to band limits
    if (is_background) {
        new_pri = MAX(new_pri, BASEPRI_DEFAULT - decay_band_limit);
    } else {
        new_pri = MAX(new_pri, BASEPRI_DEFAULT);
    }

    thread->sched_pri = new_pri;
}
```

### 3.3 Thread Selection (`thread_select`)

```c
// Called when CPU needs next thread
thread_t thread_select(processor_t processor, thread_t current_thread)
{
    // 1. Check real-time queue first (highest priority)
    thread_t rt_thread = rt_thread_select(processor);
    if (rt_thread) return rt_thread;

    // 2. Check timeshare run queues
    run_queue_t *rq = processor->runq;
    for (int pri = MAXPRI; pri >= 0; pri--) {
        if (runq_empty(rq, pri)) continue;
        thread_t candidate = runq_first(rq, pri);

        // Check affinity, SMT, etc.
        if (processor_avail(candidate, processor)) {
            return candidate;
        }
    }

    // 3. Idle thread
    return processor->idle_thread;
}
```

---

## 4. Preemption Logic

```c
// Preemption rate tunables
TUNABLE(int, default_preemption_rate, "preempt", DEFAULT_PREEMPTION_RATE);
TUNABLE(int, default_bg_preemption_rate, "bg_preempt", DEFAULT_BG_PREEMPTION_RATE);

// Non-urgent preemption timer (50µs default)
TUNABLE_WRITEABLE(uint32_t, nonurgent_preemption_timer_us, "nonurgent_preemption_timer", 50);

// AST (Asynchronous System Trap) check
void ast_check(thread_t thread) {
    if (thread->ast & AST_PREEMPTION) {
        // Quantum expired or higher priority thread available
        thread_set_ast(thread, AST_PREEMPTION);
    }
}

// Cause preemption check
void cause_ast_check(processor_t processor) {
    // Signal processor to check AST on next instruction boundary
}
```

---

## 5. SMT (Simultaneous Multi-Threading) Awareness

```c
// From sched_prim.c — SMT-aware thread selection
processor_t pset_choose_processor_for_realtime_thread_smt(
    processor_set_t pset,
    processor_t processor,
    int consider_secondaries,
    boolean_t include_ast_urgent)
{
    // Try primary threads first
    // Then secondary threads if:
    //   - No primary available
    //   - Single-threaded pset
    //   - include_ast_urgent = true

    cpumap_t available_map = pset_available_cpumap(pset);
    // ... iterate CPUs, prefer primary threads
}
```

---

## 6. CPU Power Management Integration (CLPC)

```c
// From sched_prim.c — Powered Cores State (PCS)
struct global_powered_cores_state {
    bool    pcs_init_completed;
    cpumap_t pcs_managed_cores;
    cpumap_t pcs_requested_online_user;
    cpumap_t pcs_requested_online_clpc_user;
    cpumap_t pcs_requested_online_clpc_system;
    cpumap_t pcs_required_online_pmgr;      // ANE, etc.
    cpumap_t pcs_required_online_system;    // SMT1 for interrupts

    int32_t  pcs_powerdown_suspend_count;   // Suspend powerdown
    bool     pcs_user_online_core_control;
    bool     pcs_wants_kernel_sleep;

    struct powered_cores_state {
        cpumap_t pcs_powerdown_recommended_cores;
        cpumap_t pcs_online_cores;
        cpumap_t pcs_tempdown_cores;
    } pcs_effective, pcs_requested;

    cpumap_t pcs_recommended_cores;
    // ... debugger fields
} pcs;
```

**Key Insight**: Scheduler tells CLPC which cores are needed; CLPC manages P-states/C-states.

---

## 7. Scheduler Statistics (Per-CPU)

```c
struct sched_statistics PERCPU_DATA(sched_stats);
bool sched_stats_active;

// Key stats:
//   sched_stats.thread_switch_count
//   sched_stats.priority_changes
//   sched_stats.preemption_count
//   sched_stats.idle_time
//   sched_stats.rt_thread_count
```

---

## 8. Tunables (sysctl / boot-args)

| Tunable | Default | Description |
|---------|---------|-------------|
| `preempt` | 100 | Preemption rate (Hz) |
| `bg_preempt` | 400 | Background preemption rate |
| `nonurgent_preemption_timer` | 50µs | Non-urgent preemption timer |
| `cpulimit_affects_quantum` | true | CPU limit affects quantum |
| `max_unsafe_rt_quanta` | 100 | Max unsafe RT quanta |
| `safe_rt_multiplier` | 2 | Safe RT multiplier |

---

## 9. Why This Scheduler Is Efficient

| Feature | Efficiency Gain |
|---------|-----------------|
| **Priority bands** | RT threads never starved by timeshare |
| **Dynamic priority decay** | CPU hogs naturally yield to interactive |
| **Per-CPU run queues** | Lock-free enqueue/dequeue (mostly) |
| **SMT awareness** | Prefers primary threads for latency |
| **CLPC integration** | Cores powered down when not needed |
| **Edge scheduler (CONFIG_SCHED_EDGE)** | RT spill/steal across clusters |
| **Thread groups / QoS** | Latency-critical work grouped |

---

## Cross-References

| Topic | Document |
|-------|----------|
| Real-time Scheduling | `scheduling/02-realtime-scheduling.md` |
| Thread Groups / QoS | `scheduling/03-thread-groups-qos.md` |
| Timer Coalescing | `scheduling/04-timer-coalescing.md` |
| Coalitions | `scheduling/05-resource-coalitions.md` |
| CLPC / Power | `power/02-clpc-performance-control.md` |

---

*Source: XNU `osfmk/kern/sched_prim.c`, `osfmk/kern/sched.h`, Kernel Programming Guide*
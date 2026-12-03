# Real-Time Scheduling (sched_rt.c) — Deep Dive

> **Source**: XNU `osfmk/kern/sched_rt.c` (1,495 lines) · `osfmk/kern/sched_prim.c` · [Kernel Programming Guide - Real-time](https://developer.apple.com/library/archive/documentation/Darwin/Conceptual/KernelProgramming/scheduler/scheduler.html)

---

## 1. Real-Time Model: Time Constraint Policy

Unlike traditional fixed-priority RT, Mach/XNU uses **Time Constraint Policy**:

```
Thread declares: "I need A cycles of computation every B cycles of time"
                  (computation / constraint = duty cycle)

Example: Audio thread needs 3ms compute every 10ms period
         → computation=3ms, constraint=10ms, period=10ms
```

**From Kernel Programming Guide**:
> "A real-time thread tells the scheduler that it needs to run for `A` cycles out of the next `B` cycles. ... The kernel will make every effort to honor the request, but since this is soft real-time, it cannot be guaranteed."

---

## 2. Thread Policy API (from Kernel Programming Guide)

```c
// User-space API (mach/thread_policy.h)
kern_return_t thread_policy_set(
    thread_act_t            thread,
    thread_policy_flavor_t  flavor,
    thread_policy_t         policy_info,
    mach_msg_type_number_t  count);

// Real-time policy flavor
#define THREAD_TIME_CONSTRAINT_POLICY  2

struct thread_time_constraint_policy {
    uint32_t period;      // Period (absolute time units)
    uint32_t computation; // Computation time needed per period
    uint32_t constraint;  // Constraint (deadline within period)
    boolean_t preemptible; // Can be preempted by higher RT
};
```

---

## 3. Core Data Structures (from `sched_rt.c`)

### 3.1 Real-Time Run Queue (EDF - Earliest Deadline First)

```c
// osfmk/kern/sched_rt.c

// Per-priority EDF queue
struct rt_queue_pri {
    queue_head_t      pri_queue;          // Threads at this priority
    uint32_t          pri_count;          // Thread count
    uint32_t          pri_earliest_deadline; // Earliest deadline in queue
    uint32_t          pri_constraint;     // Tightest constraint
};

// Per-processor-set RT queue
struct rt_queue {
    rt_queue_pri_t    rt_queue_pri[MAXPRI - BASEPRI_RTQUEUES + 1];
    uint64_t          bitmap;             // Priority bitmap
    uint32_t          count;              // Total RT threads
    uint32_t          earliest_deadline;  // Global earliest deadline
    uint32_t          constraint;         // Global tightest constraint
    uint32_t          ed_index;           // Priority of earliest deadline
    rt_runq_stats_t   runq_stats;         // Statistics
};
```

### 3.2 Thread Real-Time State

```c
// osfmk/kern/thread.h (realtime fields)
struct thread_realtime {
    uint32_t      deadline;      // Absolute deadline (mach_absolute_time)
    uint32_t      computation;   // Computation time needed
    uint32_t      constraint;    // Period / constraint
    uint32_t      preemptible;   // Preemptible by higher RT
    uint32_t      unsafe_quanta; // Consecutive unsafe quanta
};
```

---

## 3.3 Time Base Initialization

```c
// sched_rt.c — sched_realtime_timebase_init()

void sched_realtime_timebase_init(void)
{
    uint64_t abstime;

    // Smallest RT computation (50 µs)
    clock_interval_to_absolutetime_interval(50, NSEC_PER_USEC, &abstime);
    min_rt_quantum = (uint32_t)abstime;

    // Maximum RT computation (50 ms)
    clock_interval_to_absolutetime_interval(50, 1000 * NSEC_PER_USEC, &abstime);
    max_rt_quantum = (uint32_t)abstime;

    // Constraint threshold for backup IPIs (4 ms)
    clock_interval_to_absolutetime_interval(4, NSEC_PER_MSEC, &abstime);
    rt_constraint_threshold = (uint32_t)abstime;

    // Deadline comparison epsilon (100 µs default)
    sched_set_rt_deadline_epsilon(100);
}
```

---

## 4. Scheduling Algorithm: EDF with Safety Checks

### 4.1 Thread Enqueue (`rt_thread_enqueue`)

```c
// When RT thread becomes runnable
void rt_thread_enqueue(thread_t thread, processor_set_t pset)
{
    rt_queue_t rt_runq = &pset->rt_runq;
    int pri = thread->sched_pri;
    rt_queue_pri_t *rqi = &rt_runq->rt_queue_pri[pri - BASEPRI_RTQUEUES];

    // 1. Add to priority queue
    enqueue_tail(&rqi->pri_queue, &thread->rt_queue_chain);
    rqi->pri_count++;
    rt_runq->count++;

    // 2. Update earliest deadline
    if (thread->realtime.deadline < rqi->pri_earliest_deadline) {
        rqi->pri_earliest_deadline = thread->realtime.deadline;
    }
    if (thread->realtime.constraint < rqi->pri_constraint) {
        rqi->pri_constraint = thread->realtime.constraint;
    }

    // 3. Update global bitmap
    rt_runq->bitmap |= (1ULL << (pri - BASEPRI_RTQUEUES));

    // 4. Update earliest deadline index
    if (thread->realtime.deadline < rt_runq->earliest_deadline) {
        rt_runq->earliest_deadline = thread->realtime.deadline;
        rt_runq->ed_index = pri - BASEPRI_RTQUEUES;
    }

    // 5. Signal processor if needed
    if (thread->realtime.deadline < current_deadline) {
        rt_signal_processor(pset);
    }
}
```

### 4.2 Thread Selection (`rt_thread_select`)

```c
// Choose highest priority RT thread with earliest deadline
thread_t rt_thread_select(processor_t processor)
{
    processor_set_t pset = processor->processor_set;
    rt_queue_t rt_runq = &pset->rt_runq;

    // 1. Check if any RT threads
    if (rt_runq->count == 0) return THREAD_NULL;

    // 2. Find highest priority with threads (bitmap scan)
    int pri = ffs(rt_runq->bitmap) + BASEPRI_RTQUEUES - 1;
    rt_queue_pri_t *rqi = &rt_runq->rt_queue_pri[pri - BASEPRI_RTQUEUES];

    // 3. Get thread with earliest deadline at this priority
    thread_t thread = (thread_t)queue_first(&rqi->pri_queue);
    while (!queue_end(&rqi->pri_queue, (queue_entry_t)thread)) {
        // Check if thread can run on this processor (affinity)
        if (processor_avail(thread, processor)) {
            return thread;
        }
        thread = (thread_t)queue_next(&thread->rt_queue_chain);
    }

    // 4. Check spill/steal from other clusters (CONFIG_SCHED_EDGE)
#if CONFIG_SCHED_EDGE
    return rt_spill_or_steal_thread(processor);
#else
    return THREAD_NULL;
#endif
}
```

---

## 5. Spill/Steal — Heterogeneous CPU Support (CONFIG_SCHED_EDGE)

Apple Silicon has **Performance (P) and Efficiency (E) cores**. RT threads may need to run on specific clusters.

### 5.1 Spill (RT thread moves to another cluster)

```c
// sched_rt.c — rt_choose_processor with spill
processor_t rt_choose_processor(processor_set_t starting_pset, thread_t thread)
{
    // 1. Try local cluster first
    processor_t proc = rt_choose_processor_local(starting_pset, thread);
    if (proc) return proc;

    // 2. Spill to other clusters (if policy allows)
#if CONFIG_SCHED_EDGE
    if (sched_rt_spill_allowed(starting_pset, thread)) {
        return rt_spill_to_cluster(starting_pset, thread);
    }
#endif

    return PROCESSOR_NULL;
}
```

### 5.2 Spill/Steal Policy Matrix (from `sched_rt.c`)

```c
// Default RT policy: spill allowed among homogeneous clusters
// Disallowed among heterogeneous (P ↔ E) by default

// Configurable via CLPC (sched_rt_matrix_set)
struct sched_clutch_edge {
    boolean_t sce_migration_allowed;  // Spill allowed
    boolean_t sce_steal_allowed;      // Steal allowed
    uint32_t  sce_migration_weight;   // Preference weight
};

// CLPC updates matrix based on thermal, power, performance needs
void sched_rt_matrix_set(
    sched_clutch_edge *rt_matrix,
    bool *edge_changes,
    uint64_t num_psets)
{
    // Atomic update of spill/steal permissions
    // Propagates to search orders
}
```

---

## 6. Safety Mechanisms

### 6.1 Unsafe Quanta Tracking

```c
// From sched_rt.c — prevent RT thread from monopolizing CPU
#define MAX_UNSAFE_RT_QUANTA  100
#define SAFE_RT_MULTIPLIER    2

// Thread exceeds its computation time without blocking
void rt_thread_quantum_expired(thread_t thread)
{
    thread->realtime.unsafe_quanta++;

    if (thread->realtime.unsafe_quanta > max_unsafe_rt_quanta) {
        // Demote: treat as fixed-priority or timeshare
        rt_demote_thread(thread);
    }
}

// Safe duration = computation * safe_multiplier
sched_safe_rt_duration = thread->realtime.computation * safe_rt_multiplier;
```

### 6.2 Backup IPIs for Deadline Misses

```c
// If thread approaching deadline on another CPU, send IPI
void rt_check_deadline_backup(thread_t thread)
{
    uint64_t now = mach_absolute_time();
    uint64_t time_to_deadline = thread->realtime.deadline - now;

    if (time_to_deadline < rt_constraint_threshold) {
        // Send backup IPI to processor running thread
        // Forces preemption check
        rt_send_backup_ipi(thread->realtime.processor);
    }
}
```

---

## 7. Real-Time Quantum Management

```c
// RT quantum = min(computation, max_rt_quantum)
// But bounded by constraint

uint32_t rt_compute_quantum(thread_t thread)
{
    uint32_t quantum = thread->realtime.computation;

    // Clamp to min/max
    quantum = MAX(quantum, min_rt_quantum);
    quantum = MIN(quantum, max_rt_quantum);

    // Cannot exceed constraint
    quantum = MIN(quantum, thread->realtime.constraint);

    return quantum;
}
```

---

## 8. Integration with Timeshare Scheduler

```c
// In thread_select():
// 1. First check RT queue (highest priority band)
// 2. Then check fixed-priority kernel threads
// 3. Then timeshare

// RT threads can preempt timeshare at any time
// Timeshare threads NEVER preempt RT threads
```

---

## 9. Statistics & Monitoring

```c
// From rt_runq_stats_t
struct rt_runq_stats {
    uint64_t rt_threads_scheduled;
    uint64_t rt_preemptions;
    uint64_t rt_deadline_misses;
    uint64_t rt_spill_count;
    uint64_t rt_steal_count;
    uint64_t rt_demotions;
};
```

---

## 10. Why This RT Design Is Efficient

| Feature | Efficiency Gain |
|---------|-----------------|
| **Time constraint policy** | More expressive than fixed priority |
| **EDF scheduling** | Optimal for meeting deadlines |
| **Soft real-time** | No hard lockup if overcommitted |
| **Unsafe quanta tracking** | Prevents RT abuse |
| **Spill/steal** | RT threads run on appropriate core type |
| **Backup IPIs** | Reduces deadline misses |
| **Per-cluster queues** | Scales to many-core (M1 Max/Ultra) |
| **CLPC integration** | Frequency scaled to RT demand |

---

## Cross-References

| Topic | Document |
|-------|----------|
| Scheduler Primitives | `scheduling/01-scheduler-primitives.md` |
| Thread Groups / QoS | `scheduling/03-thread-groups-qos.md` |
| CLPC / Power | `power/02-clpc-performance-control.md` |
| Timer Coalescing | `scheduling/04-timer-coalescing.md` |

---

*Source: XNU `osfmk/kern/sched_rt.c`, `osfmk/kern/sched_prim.c`, Kernel Programming Guide*
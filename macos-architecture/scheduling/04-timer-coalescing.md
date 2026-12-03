# Timer Coalescing & App Nap — Deep Dive

> **Source**: XNU `osfmk/kern/timer_call.c` (2,195 lines) · `osfmk/kern/timer_queue.c` · Energy Efficiency Guide (Apple) · `bsd/kern/kern_resource.c`

---

## 1. Problem: Timer Wakeups Kill Battery

```
Without coalescing:
┌─────────────────────────────────────────────────────────────────────┐
│  CPU                                                                │
│  ┌───┐ ┌───┐ ┌───┐ ┌───┐ ┌───┐ ┌───┐ ┌───┐ ┌───┐ ┌───┐ ┌───┐      │
│  │App│ │Bg1│ │Bg2│ │Bg3│ │Bg4│ │App│ │Bg1│ │Bg2│ │Bg3│ │Bg4│ ...  │
│  └───┘ └───┘ └───┘ └───┘ └───┘ └───┘ └───┘ └───┘ └───┘ └───┘      │
│   ↑     ↑     ↑     ↑     ↑     ↑     ↑     ↑     ↑     ↑         │
│  Timer  Timer Timer Timer Timer Timer Timer Timer Timer Timer     │
│  wakeup wakeup wakeup wakeup wakeup wakeup wakeup wakeup wakeup    │
│                                                                     │
│  Result: CPU never enters deep C-states → high power drain        │
└─────────────────────────────────────────────────────────────────────┘

With coalescing:
┌─────────────────────────────────────────────────────────────────────┐
│  CPU                                                                │
│  ┌─────────────┐   ┌─────────────┐   ┌─────────────┐               │
│  │  Batch 1    │   │  Batch 2    │   │  Batch 3    │               │
│  │ App+Bg1+Bg2 │   │ App+Bg3+Bg4 │   │ App+Bg1+Bg2 │               │
│  └─────────────┘   └─────────────┘   └─────────────┘               │
│        ↑                ↑                ↑                          │
│   Coalesced          Coalesced         Coalesced                   │
│   wakeup             wakeup             wakeup                     │
│                                                                     │
│  Result: Long idle periods → deep C-states → massive power savings │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 2. Timer Call Architecture (from `timer_call.c`)

### 2.1 Two-Level Timer Queue

```c
// timer_call.c — Short-term (local) + Long-term (global)

#define TIMER_LONGTERM_THRESHOLD (1ULL * NSEC_PER_SEC)  // 1 sec (x86_64)
// ARM64: disabled by default (TIMER_LONGTERM_NONE)

typedef struct {
    mpqueue_head_t  queue;          // Long-term timer list (deadline-ordered)
    uint64_t        enqueues;
    uint64_t        dequeues;
    uint64_t        escalates;      // Moved to short-term
    uint64_t        scan_time;
    threshold_t     threshold;      // Threshold management
    uint64_t        scan_limit;     // 100 µs max scan
    uint64_t        scan_interval;  // 100 µs between scans
} timer_longterm_t;

timer_longterm_t timer_longterm = {
    .scan_limit = 100 * NSEC_PER_USEC,
    .scan_interval = 100 * NSEC_PER_USEC,
};

// Short-term: per-CPU timer queue (timer_queue.c)
// Handled by timer_call_deadline_processor()
```

### 2.2 Timer Call Structure

```c
// osfmk/kern/timer_call.h
struct timer_call {
    timer_call_func_t   tc_func;        // Callback function
    timer_call_param_t  tc_param0;      // Parameter 0
    timer_call_param_t  tc_param1;      // Parameter 1 (for leeway)
    mpqueue_chain_t     tc_queue_chain; // Queue linkage
    queue_t             tc_queue;       // Current queue
    simple_lock_data_t  tc_lock;        // Lock
    boolean_t           tc_async_dequeue; // Async dequeue flag

    // Coalescing fields
    uint64_t            tc_deadline;    // Hard deadline
    uint64_t            tc_soft_deadline; // Soft deadline (with leeway)
    uint64_t            tc_ttd;         // Time to deadline
    uint32_t            tc_flags;       // TCF_* flags
};
```

---

## 3. Timer Coalescing Parameters (from `timer_call.c`)

### 3.1 Priority-Based Coalescing Windows

```c
// timer_call_init_abstime() — converts ns to absolute time units

struct timer_coalescing_priority_params_ns_t {
    // Idle entry timer processing threshold
    uint64_t idle_entry_timer_processing_hdeadline_threshold_ns;

    // Interrupt timer coalescing interrupt latency threshold
    uint64_t interrupt_timer_coalescing_ilat_threshold_ns;

    // Timer resort threshold
    uint64_t timer_resort_threshold_ns;

    // Per-QoS coalescing shift (divides leeway)
    uint32_t timer_coalesce_rt_shift;   // Real-time: minimal coalescing
    uint32_t timer_coalesce_bg_shift;   // Background: aggressive
    uint32_t timer_coalesce_kt_shift;   // Kernel thread
    uint32_t timer_coalesce_fp_shift;   // Fixed priority
    uint32_t timer_coalesce_ts_shift;   // Timeshare

    // Maximum coalescing per QoS (nanoseconds)
    uint64_t timer_coalesce_rt_ns_max;
    uint64_t timer_coalesce_bg_ns_max;
    uint64_t timer_coalesce_kt_ns_max;
    uint64_t timer_coalesce_fp_ns_max;
    uint64_t timer_coalesce_ts_ns_max;

    // Latency QoS tiers (for work intervals)
    uint64_t latency_qos_ns_max[NUM_LATENCY_QOS_TIERS];
    uint32_t latency_qos_scale[NUM_LATENCY_QOS_TIERS];
    boolean_t latency_tier_rate_limited[NUM_LATENCY_QOS_TIERS];
};
```

**Typical Values** (from Energy Efficiency Guide):
| QoS Tier | Max Coalescing | Shift | Behavior |
|----------|----------------|-------|----------|
| Real-time | ~100 µs | 0 | Almost no coalescing |
| User Interactive | ~1 ms | 1 | Light coalescing |
| User Initiated | ~5 ms | 2 | Moderate |
| Default | ~10 ms | 3 | Standard |
| Utility | ~50 ms | 4 | Aggressive |
| Background | ~100 ms+ | 5 | Maximum coalescing |

---

## 4. Coalescing Algorithm

### 4.1 Enqueue with Leeway

```c
// timer_call.c — timer_call_enter_internal()

boolean_t timer_call_enter_internal(
    timer_call_t call,
    timer_call_param_t param1,
    uint64_t deadline,
    uint64_t leeway,
    uint32_t flags,
    boolean_t ratelimited)
{
    // 1. Calculate soft deadline = deadline + leeway
    uint64_t soft_deadline = deadline + leeway;

    // 2. Calculate TTD (time to deadline)
    uint64_t now = mach_absolute_time();
    uint64_t ttd = deadline - now;

    // 3. Apply QoS-based coalescing shift
    // Higher QoS = less shift = less leeway used
    uint64_t coalesce_max = get_coalesce_max_for_qos(call_qos);
    if (leeway > coalesce_max) leeway = coalesce_max;

    // 4. Choose queue based on deadline
    if (ttd > TIMER_LONGTERM_THRESHOLD) {
        // Long-term queue (global)
        timer_longterm_enqueue_unlocked(call, now, deadline,
            soft_deadline, ttd, param1, flags);
    } else {
        // Short-term queue (per-CPU)
        timer_call_enqueue_deadline_unlocked(call, queue, deadline,
            soft_deadline, ttd, param1, flags);
    }
}
```

### 4.2 Deadline Processing (Coalescing Point)

```c
// timer_call.c — timer_call_deadline_processor()
// Called when timer interrupt fires

void timer_call_deadline_processor(void)
{
    uint64_t now = mach_absolute_time();

    // 1. Process short-term queue (per-CPU)
    timer_call_process_queue(&local_queue, now);

    // 2. Check long-term queue escalation
    if (now >= timer_longterm.threshold.deadline) {
        timer_longterm_scan(&timer_longterm, now);
    }

    // 3. Reprogram next timer interrupt
    timer_reprogram_next_deadline();
}

// timer_call_process_queue() — THE COALESCING LOGIC
static void timer_call_process_queue(mpqueue_head_t *queue, uint64_t now)
{
    timer_call_t call;
    while ((call = timer_call_dequeue_unlocked(queue)) != NULL) {
        // Check if past hard deadline (must fire)
        if (call->tc_deadline <= now + PAST_DEADLINE_TIMER_ADJUSTMENT) {
            call->tc_func(call->tc_param0, call->tc_param1);
            continue;
        }

        // Check if past soft deadline but within leeway
        // → COALESCE: requeue with updated deadline
        if (call->tc_soft_deadline <= now) {
            // Fold leeway into next deadline
            uint64_t new_deadline = call->tc_deadline + call->tc_ttd;
            timer_call_enter_internal(call, call->tc_param1,
                new_deadline, call->tc_ttd, call->tc_flags, FALSE);
            continue;
        }

        // Not yet due — requeue
        timer_call_enqueue_deadline_unlocked(call, queue,
            call->tc_deadline, call->tc_soft_deadline,
            call->tc_ttd, call->tc_param1, call->tc_flags);
    }
}
```

---

## 5. App Nap (from `kern_resource.c` + Energy Guide)

### 5.1 App Nap Triggers

```c
// bsd/kern/kern_resource.c — do_background_proc()

// Process becomes "napped" when:
// 1. Not visible (no windows on screen)
// 2. Not playing audio
// 3. Not holding assertions (PreventUserIdleSystemSleep, etc.)
// 4. Not in Game Mode / CarPlay Mode
// 5. Not a critical daemon

// Effects of App Nap:
// - THREAD_QOS_BACKGROUND for all threads
// - THREAD_GROUP_FLAGS_BEST_EFFORT
// - Timer leeway increased (max coalescing)
// - I/O throttled (IOSCHED_THROTTLE)
// - CPU time limited (sched_bg_preempt_rate = 400Hz)
```

### 5.2 App Nap Exit

```c
// Process exits nap when:
// - Window becomes visible
// - Audio starts playing
// - Assertion acquired
// - User interaction (click, key)
// - Network activity (if configured)
```

---

## 6. Work Intervals (Proactive Coalescing)

```c
// osfmk/kern/work_interval.h + timer_call.c

// App declares: "I will do work every 100ms for 5ms"
// System can: pre-warm cores, align timers, optimize CLPC

struct kern_work_interval_args {
    uint64_t    kwi_id;
    uint32_t    kwi_flags;
    thread_qos_t kwi_qos;
    uint64_t    kwi_deadline;    // Next deadline
    uint64_t    kwi_interval;    // Period (100ms)
    uint64_t    kwi_computation; // Work duration (5ms)
};

// From timer_call.c — timer_call_get_priority_params()
timer_coalescing_priority_params_ns_t *timer_call_get_priority_params(void);

// Work intervals inform coalescing parameters:
// - Reduce leeway for work interval periods
// - Align timer batches to interval boundaries
```

---

## 7. Rate Limiting (Prevent Timer Storms)

```c
// timer_call.c — Rate limiting for high-frequency timers

struct {
    uint64_t rate_limit_interval;  // Minimum interval between fires
    uint64_t last_fire_time;
} timer_rate_limit;

boolean_t timer_call_rate_limit_check(timer_call_t call)
{
    if (call->tc_flags & TCF_RATE_LIMITED) {
        uint64_t now = mach_absolute_time();
        if (now - call->last_fire_time < call->rate_limit_interval) {
            // Defer: requeue with rate limit interval
            timer_call_enter_internal(call, call->tc_param1,
                now + call->rate_limit_interval, 0, call->tc_flags, TRUE);
            return TRUE;
        }
        call->last_fire_time = now;
    }
    return FALSE;
}
```

---

## 8. Timer Scan Limits (Prevent Interrupt Latency)

```c
// Tunables (from timer_call.c)
TUNABLE_WRITEABLE(uint64_t, timer_scan_limit_us, "timer_scan_limit_us", 400);    // 400 µs
TUNABLE_WRITEABLE(uint64_t, timer_scan_interval_us, "timer_scan_interval_us", 40); // 40 µs

#define MAX_TIMER_SCAN_LIMIT    (30000 * NSEC_PER_USEC)  // 30 ms max
#define MIN_TIMER_SCAN_LIMIT    (50 * NSEC_PER_USEC)     // 50 µs min

// timer_call_deadline_processor() respects scan_limit:
// If processing takes > scan_limit_abstime:
//   - Stop scanning
//   - Requeue remaining timers
//   - Schedule continuation via timer_scan_interval
```

---

## 9. Statistics & Monitoring

```c
// From timer_call.c
SCALABLE_COUNTER_DEFINE(timer_scan_pauses_cnt);     // Scans aborted (limit hit)
SCALABLE_COUNTER_DEFINE(timer_scan_postpones_cnt);  // Hard deadlines postponed

// Per-priority stats (TCOAL_PRIO_STATS)
#if TCOAL_PRIO_STATS
int32_t nc_tcl, rt_tcl, bg_tcl, kt_tcl, fp_tcl, ts_tcl, qos_tcl;
#endif

// sysctl:
// kern.timer.coalescing_enabled = 1
// kern.timer.longterm_threshold = 1000000000 (1 sec)
```

---

## 10. Why This Design Is Efficient

| Feature | Power Savings |
|---------|---------------|
| **Priority-based leeway** | Critical timers fire on time; background batches |
| **Two-level queues** | Short-term = low latency; long-term = batching |
| **Work intervals** | CLPC pre-warms cores; avoids ramp-up latency |
| **App Nap** | Invisible apps → background QoS + max coalescing |
| **Rate limiting** | Prevents timer storms from buggy apps |
| **Scan limits** | Guarantees interrupt latency bounds |
| **Per-QoS shifts** | 5-100ms coalescing windows based on importance |
| **Idle entry hints** | Timer processing aligned to idle entry/exit |

---

## Cross-References

| Topic | Document |
|-------|----------|
| Scheduler Primitives | `scheduling/01-scheduler-primitives.md` |
| Thread Groups / QoS | `scheduling/03-thread-groups-qos.md` |
| CLPC / Power | `power/02-clpc-performance-control.md` |
| Real-time Scheduling | `scheduling/02-realtime-scheduling.md` |
| Energy Efficiency Guide | `power/01-energy-efficiency-guide.md` |

---

*Source: XNU `osfmk/kern/timer_call.c`, `osfmk/kern/timer_queue.c`, `bsd/kern/kern_resource.c`, Apple Energy Efficiency Guide*
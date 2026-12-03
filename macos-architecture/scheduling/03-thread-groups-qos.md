# Thread Groups & Quality of Service (QoS) — Deep Dive

> **Source**: XNU `osfmk/kern/thread_group.c` (1,554 lines) · `osfmk/kern/thread_group.h` · `osfmk/kern/coalition.c` (3,070 lines) · `bsd/kern/kern_resource.c`

---

## 1. QoS Tier Hierarchy

```
┌─────────────────────────────────────────────────────────────────────┐
│                    QoS TIERS (from mach/thread_policy.h)           │
├──────────────┬──────────────┬──────────────┬──────────────────────┤
│  Tier        │  Constant    │  Priority    │  Use Case            │
├──────────────┼──────────────┼──────────────┼──────────────────────┤
│  1 (Highest) │ THREAD_QOS_  │  33-47       │ User-interactive     │
│              │ USER_INTERACTIVE            │  (UI, animations)    │
├──────────────┼──────────────┼──────────────┼──────────────────────┤
│  2           │ THREAD_QOS_  │  25-32       │ User-initiated       │
│              │ USER_INITIATED              │  (user clicks, load) │
├──────────────┼──────────────┼──────────────┼──────────────────────┤
│  3           │ THREAD_QOS_  │  17-24       │ Default              │
│              │ DEFAULT                     │  (general work)      │
├──────────────┼──────────────┼──────────────┼──────────────────────┤
│  4           │ THREAD_QOS_  │  9-16        │ Utility              │
│              │ UTILITY                     │  (background I/O)    │
├──────────────┼──────────────┼──────────────┼──────────────────────┤
│  5           │ THREAD_QOS_  │  1-8         │ Background           │
│              │ BACKGROUND                  │  (maintenance, sync) │
├──────────────┼──────────────┼──────────────┼──────────────────────┤
│  6 (Lowest)  │ THREAD_QOS_  │  0           │ Maintenance          │
│              │ MAINTENANCE                 │  (cleanup, GC)       │
└──────────────┴──────────────┴──────────────┴──────────────────────┘
```

---

## 2. Thread Groups (from `thread_group.c` / `thread_group.h`)

### 2.1 Predefined System Thread Groups

```c
// osfmk/kern/thread_group.h
#define THREAD_GROUP_SYSTEM          0   // Kernel + launchd
#define THREAD_GROUP_BACKGROUND      1   // Background daemons
#define THREAD_GROUP_VM              3   // Kernel VM threads
#define THREAD_GROUP_IO_STORAGE      4   // Kernel I/O storage
#define THREAD_GROUP_PERF_CONTROLLER 5   // CLPC threads
#define THREAD_GROUP_CELLULAR        6   // Cellular modem threads

#define THREAD_GROUP_INVALID    UINT64_MAX
```

### 2.2 Thread Group Structure

```c
// osfmk/kern/thread_group.c
struct thread_group {
    uint64_t                tg_id;              // Unique ID
    char                    tg_name[32];        // Name (e.g., "system")
    struct os_refcnt        tg_refcount;        // Reference count
    struct {
        uint32_t                tg_flags;       // Flags (see below)
        cluster_type_t          tg_recommendation; // CPU cluster recommendation
    };
    struct mpsc_queue_chain tg_destroy_link;    // Deferred destroy
    queue_chain_t           tg_queue_chain;     // Global list
#if CONFIG_SCHED_CLUTCH
    struct sched_clutch     tg_sched_clutch;    // Clutch scheduler
#endif
    uint8_t                 tg_machine_data[];  // Platform-specific
} __attribute__((aligned(8)));
```

### 2.3 Thread Group Flags

```c
// Exclusive flags (mutually exclusive)
#define THREAD_GROUP_FLAGS_DEFAULT       0x0
#define THREAD_GROUP_FLAGS_EFFICIENT     0x1  // "Efficient" coalition
#define THREAD_GROUP_FLAGS_APPLICATION   0x2  // App thread group
#define THREAD_GROUP_FLAGS_CRITICAL      0x4  // Critical (no throttle)
#define THREAD_GROUP_FLAGS_BEST_EFFORT   0x8  // Best effort (throttle aggressively)

// Shared flags (can combine)
#define THREAD_GROUP_FLAGS_UI_APP            0x100  // UI application
#define THREAD_GROUP_FLAGS_MANAGED           0x200  // Managed by jetsam
#define THREAD_GROUP_FLAGS_STRICT_TIMERS     0x400  // Strict timer coalescing
#define THREAD_GROUP_FLAGS_GAME_MODE         0x800  // Game mode
#define THREAD_GROUP_FLAGS_CARPLAY_MODE     0x1000  // CarPlay mode
```

---

## 3. Thread → Thread Group Mapping

### 3.1 Task Coalition → Thread Group

```c
// From thread_group.c — thread_group_init_thread()
void thread_group_init_thread(thread_t t, task_t task)
{
    // Get thread group from task's coalition
    struct thread_group *tg = task_coalition_get_thread_group(task);
    t->thread_group = tg;

    KDBG_RELEASE(MACHDBG_CODE(DBG_MACH_THREAD_GROUP, MACH_THREAD_GROUP_SET),
        THREAD_GROUP_INVALID, thread_group_id(tg), (uintptr_t)thread_tid(t));
}
```

### 3.2 Coalition Types (from `coalition.c`)

```c
// osfmk/kern/coalition.c
#define COALITION_TYPE_RESOURCE   1  // Resource accounting (CPU, energy, I/O)
#define COALITION_TYPE_JETSAM     2  // Memory pressure / termination

// Resource coalition tracks per-QoS CPU time
struct i_resource_coalition {
    ledger_t ledger;                    // Resource ledger
    uint64_t cpu_time_eqos[6];          // CPU time per effective QoS
    uint64_t cpu_time_rqos[6];          // CPU time per requested QoS
    uint64_t energy;                    // Energy (nanojoules)
    uint64_t gpu_time;                  // GPU time
    uint64_t ane_mach_time;             // ANE (Neural Engine) time
    uint64_t ane_energy_nj;             // ANE energy
    _Atomic uint64_t gpu_energy_nj;
    // ... recount for per-thread attribution
};
```

---

## 4. Clutch Scheduler (CONFIG_SCHED_CLUTCH)

Thread groups have **dedicated run queues** via clutch scheduler:

```c
// From thread_group.c
#if CONFIG_SCHED_CLUTCH
sched_clutch_t sched_clutch_for_thread(thread_t thread)
{
    assert(thread->thread_group != NULL);
    return &(thread->thread_group->tg_sched_clutch);
}

sched_clutch_t sched_clutch_for_thread_group(struct thread_group *tg)
{
    return &(tg->tg_sched_clutch);
}
#endif
```

**Clutch Scheduler** (`osfmk/kern/sched_clutch.c`):
- Per-thread-group run queues
- Hierarchical scheduling (system > background > apps)
- Weighted fair queuing between groups
- Prevents priority inversion across groups

---

## 4.1 Thread Group Recommendation (CPU Cluster)

```c
// From thread_group.h / machine.h
cluster_type_t thread_group_recommendation(struct thread_group *tg);

// Cluster types (Apple Silicon):
// CLUSTER_TYPE_PERFORMANCE  — P-cores (high freq)
// CLUSTER_TYPE_EFFICIENCY   — E-cores (low power)
// CLUSTER_TYPE_SMP          — Any core (default)

void machine_thread_group_flags_update(struct thread_group *tg, uint32_t flags);
// Called when flags change — updates CLPC recommendation
```

---

## 5. QoS Propagation (Vouchers)

### 5.1 Voucher-Based QoS

```c
// From osfmk/kern/thread_group.c — bank voucher adoption
#if CONFIG_THREAD_GROUPS
int tg_set_by_bankvoucher = 1;  // Can be set via voucher
#endif

// When thread adopts voucher with QoS:
void thread_set_work_interval_thread_group(thread_t t, struct thread_group *tg)
{
    // Propagate QoS from voucher to thread group
    // Used for work intervals (see scheduling/04-timer-coalescing.md)
}
```

### 5.2 Work Intervals (QoS + Deadline)

```c
// From osfmk/kern/work_interval.h
struct kern_work_interval_args {
    uint64_t    kwi_id;           // Work interval ID
    uint32_t    kwi_flags;        // Flags
    thread_qos_t kwi_qos;         // QoS tier
    uint64_t    kwi_deadline;     // Absolute deadline
    uint64_t    kwi_interval;     // Period
};

// Notifies CLPC of upcoming work
extern void machine_work_interval_notify(thread_t thread,
    struct kern_work_interval_args* kwi_args);
```

---

## 6. Darwin Roles (from `kern_resource.c`)

```c
// bsd/kern/kern_resource.c — Process priority/role management

// Darwin process roles (setpriority/getpriority)
#define PRIO_DARWIN_PROCESS      7  // Background/foreground
#define PRIO_DARWIN_ROLE         8  // Role: default, bg, ui, game, carplay
#define PRIO_DARWIN_GAME_MODE    9  // Game mode
#define PRIO_DARWIN_CARPLAY_MODE 10 // CarPlay mode
#define PRIO_DARWIN_GPU          11 // GPU role
#define PRIO_DARWIN_RUNAWAY_MITIGATION 12 // Runaway mitigation

// Background process (daemon)
do_background_proc(curp, targetp, priority);
// Sets: THREAD_QOS_BACKGROUND, THREAD_GROUP_FLAGS_BEST_EFFORT

// UI Application (foreground)
proc_set_darwin_role(curp, targetp, PRIO_DARWIN_UI);
// Sets: THREAD_QOS_USER_INTERACTIVE, THREAD_GROUP_FLAGS_UI_APP

// Game Mode
proc_set_game_mode(targetp, priority);
// Sets: THREAD_GROUP_FLAGS_GAME_MODE, boosts priority

// CarPlay Mode
proc_set_carplay_mode(targetp, priority);
// Sets: THREAD_GROUP_FLAGS_CARPLAY_MODE
```

---

## 7. Jetsam Integration (Memory Pressure)

```c
// From coalition.c — Jetsam coalition
struct i_jetsam_coalition {
    task_t leader;                    // Process leader
    queue_head_t extensions;          // Memory limit extensions
    queue_head_t services;            // Service processes
    queue_head_t other;               // Other processes
    struct thread_group *thread_group; // Associated thread group
    bool swap_enabled;                // Swap allowed
    // ... policy flags
};

// Jetsam uses thread group for:
// - Memory limit enforcement per group
// - Priority-based termination order
// - Efficient coalition gets preference
```

---

## 8. Scheduler Integration

```c
// From sched_prim.c — thread_group affects scheduling

// Thread group flags affect priority calculation
void compute_priority(thread_t thread, boolean_t is_background)
{
    struct thread_group *tg = thread->thread_group;

    if (tg->tg_flags & THREAD_GROUP_FLAGS_CRITICAL) {
        // Critical: never depress priority
        thread->sched_pri = BASEPRI_FOREGROUND;
        return;
    }

    if (tg->tg_flags & THREAD_GROUP_FLAGS_BEST_EFFORT) {
        // Best effort: aggressive decay
        // Priority capped at BACKGROUND band
    }

    if (tg->tg_flags & THREAD_GROUP_FLAGS_UI_APP) {
        // UI app: boost to USER_INTERACTIVE band
    }
}
```

---

## 9. Auto-Join Thread Groups (CONFIG_SCHED_AUTO_JOIN)

```c
// Threads can auto-join thread group based on work characteristics
#if CONFIG_SCHED_AUTO_JOIN
void thread_set_autojoin_thread_group_locked(thread_t t, struct thread_group *tg)
{
    // Automatically assign thread to group based on:
    // - QoS of work
    // - Thread type (UI, I/O, compute)
    // - Process coalition
}
#endif
```

---

## 10. Why This QoS Design Is Efficient

| Feature | Efficiency Gain |
|---------|-----------------|
| **6-tier QoS** | Fine-grained priority without starvation |
| **Thread groups** | Batch scheduling decisions, reduce lock contention |
| **Clutch scheduler** | Hierarchical fair queuing across groups |
| **Cluster recommendation** | RT/UI work → P-cores; background → E-cores |
| **Voucher propagation** | QoS follows async work (XPC, GCD) |
| **Coalition accounting** | Per-app resource visibility (CPU, energy, GPU) |
| **Jetsam integration** | Memory pressure kills lowest-QoS first |
| **Work intervals** | CLPC pre-warms cores for known deadlines |
| **Auto-join** | Reduces manual QoS annotation burden |

---

## Cross-References

| Topic | Document |
|-------|----------|
| Scheduler Primitives | `scheduling/01-scheduler-primitives.md` |
| Real-time Scheduling | `scheduling/02-realtime-scheduling.md` |
| Timer Coalescing | `scheduling/04-timer-coalescing.md` |
| Coalitions | `scheduling/05-resource-coalitions.md` |
| CLPC / Power | `power/02-clpc-performance-control.md` |
| Grand Central Dispatch | `gcd/01-gcd-architecture.md` |

---

*Source: XNU `osfmk/kern/thread_group.c`, `thread_group.h`, `coalition.c`, `bsd/kern/kern_resource.c`, `osfmk/kern/sched_clutch.c`*
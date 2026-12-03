# CLPC (Closed Loop Performance Control) — Deep Dive

> **Source**: XNU `osfmk/kern/machine.h` · `osfmk/pexpert/` · `osfmk/kern/sched_prim.c` (PCS) · `osfmk/kern/sched_rt.c` (spill/steal) · Apple Silicon Firmware

---

## 1. What is CLPC?

**CLPC = Closed Loop Performance Control** — Apple's **hardware-software co-designed** dynamic power/performance management for Apple Silicon (M1/M2/M3/M4).

Unlike traditional OS-only DVFS (Linux cpufreq, Intel P-state), CLPC:
- **Runs in firmware** (Secure Enclave / SMC / PMGR)
- **OS provides hints** (workload classification, QoS, deadlines)
- **Firmware decides** P-states, C-states, cluster online/offline
- **Microsecond latency** decisions

---

## 2. Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        USER SPACE                                   │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                 │
│  │  App        │  │  GCD        │  │  Work       │                 │
│  │  (QoS)      │  │  (QoS)      │  │  Intervals  │                 │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘                 │
└─────────┼────────────────┼────────────────┼────────────────────────┘
          │ QoS            │ QoS            │ QoS + Deadline
          ▼                ▼                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                        KERNEL                                       │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ SCHEDULER                                                    │   │
│  │  • Thread groups → QoS                                       │   │
│  │  • Work intervals → Deadlines                                │   │
│  │  • RT threads → Constraints                                  │   │
│  └────────────────────────┬────────────────────────────────────┘   │
│                           │ machine_*() callbacks                  │
│                           ▼                                        │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ PLATFORM EXPERT (pexpert)                                    │   │
│  │  • machine_switch_perfcontrol_context()                      │   │
│  │  • machine_work_interval_notify()                            │   │
│  │  • machine_perfcontrol_running_timer_expire()                │   │
│  │  • machine_thread_group_flags_update()                       │   │
│  └────────────────────────┬────────────────────────────────────┘   │
└─────────────────────────┼──────────────────────────────────────────┘
                          │ PMGR / SMC Firmware Interface (HVFI / SMF)
                          ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      FIRMWARE (Secure Enclave / SMC)               │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ CLPC ENGINE                                                  │   │
│  │  • Per-cluster P-state (frequency/voltage)                   │   │
│  │  • C-state (idle depth) selection                            │   │
│  │  • Cluster online/offline (PCS)                              │   │
│  │  • Thermal management                                        │   │
│  │  • Power budget allocation (CPU + GPU + ANE + RAM)           │   │
│  └─────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 3. Kernel → Firmware Interface (from `machine.h`)

### 3.1 Context Switch Notification

```c
// osfmk/kern/machine.h
extern void machine_thread_going_on_core(
    thread_t   new_thread,
    thread_urgency_t    urgency,           // NORMAL, USER_CRITICAL, etc.
    uint64_t   sched_latency,              // Time waiting in run queue
    uint64_t   same_pri_latency,           // Time at same priority
    uint64_t   dispatch_time);             // When dispatched

extern void machine_thread_going_off_core(
    thread_t old_thread,
    boolean_t thread_terminating,
    uint64_t last_dispatch,
    boolean_t thread_runnable);
```

**Urgency Levels** (from `kern/sched_urgency.h`):
```c
typedef enum {
    THREAD_URGENCY_NORMAL = 0,
    THREAD_URGENCY_USER_CRITICAL = 1,    // User-interactive QoS
    THREAD_URGENCY_KERNEL_CRITICAL = 2,  // Kernel critical
    THREAD_URGENCY_REALTIME = 3,         // Real-time threads
} thread_urgency_t;
```

### 3.2 Perfcontrol Context Switch

```c
// osfmk/kern/machine.h
typedef enum {
    PERFCONTROL_EVENT_NONE = 0,
    PERFCONTROL_EVENT_THREAD_SWITCH = 1,
    PERFCONTROL_EVENT_WORK_INTERVAL_START = 2,
    PERFCONTROL_EVENT_WORK_INTERVAL_END = 3,
    PERFCONTROL_EVENT_CLUSTER_CHANGE = 4,
} perfcontrol_event;

extern void machine_switch_perfcontrol_context(
    perfcontrol_event event,
    uint64_t timestamp,
    uint32_t flags,
    uint64_t new_thread_same_pri_latency,
    thread_t old,
    thread_t new);
```

### 3.3 Work Interval Notification

```c
// osfmk/kern/machine.h
extern void machine_work_interval_notify(
    thread_t thread,
    struct kern_work_interval_args* kwi_args);

// kwi_args:
//   kwi_qos         — QoS tier
//   kwi_deadline    — Absolute deadline
//   kwi_interval    — Period
//   kwi_computation — Expected compute time
```

### 3.4 Running Timer Expire (CLPC Tick)

```c
// osfmk/kern/machine.h
extern void machine_perfcontrol_running_timer_expire(
    uint64_t now,
    uint32_t flags,
    int cpu_id,
    uint64_t *timeout_ticks);

// Called periodically by firmware to:
// - Update P-state based on utilization
// - Check thermal limits
// - Rebalance power budget
// Returns next timeout in ticks
```

---

## 4. Powered Cores State (PCS) — Cluster Online/Offline

From `sched_prim.c`:

```c
// Global powered cores state
struct global_powered_cores_state {
    bool    pcs_init_completed;
    cpumap_t pcs_managed_cores;           // All cores CLPC manages

    // Requests from various sources
    cpumap_t pcs_requested_online_user;       // User (sysctl)
    cpumap_t pcs_requested_online_clpc_user;  // CLPC user hint
    cpumap_t pcs_requested_online_clpc_system;// CLPC system hint
    cpumap_t pcs_required_online_pmgr;        // ANE, display, etc.
    cpumap_t pcs_required_online_system;      // Interrupts, boot CPU

    int32_t  pcs_powerdown_suspend_count;     // Suspend powerdown
    bool     pcs_user_online_core_control;    // User controls cores
    bool     pcs_wants_kernel_sleep;
    bool     pcs_in_kernel_sleep;

    // Effective state
    struct {
        cpumap_t pcs_powerdown_recommended_cores;
        cpumap_t pcs_online_cores;
        cpumap_t pcs_tempdown_cores;
    } pcs_effective, pcs_requested;

    // CLPC recommendations
    cpumap_t pcs_recommended_cores;
    cpumap_t pcs_requested_recommended_clpc;
    // ... failsafe, sleep override
} pcs;
```

**CLPC controls which cores are online**:
- **Performance cores (P-cores)**: High frequency, high power
- **Efficiency cores (E-cores)**: Low frequency, low power
- **Dynamic**: Cores powered up/down based on workload

---

## 5. Scheduler Integration

### 5.1 Thread Group Recommendations

```c
// From sched_prim.c — thread_group.c
void sched_update_recommended_cores_locked(processor_reason_t reason, cpumap_t core_going_offline)
{
    // CLPC recommends cores based on:
    // - Thread group QoS (UI → P-cores, BG → E-cores)
    // - RT thread constraints
    // - Work interval deadlines
    // - Thermal/power headroom
}

// Machine callback
extern void machine_thread_group_flags_update(
    struct thread_group *tg, uint32_t flags);
// Called when thread group flags change (UI app, critical, etc.)
```

### 5.2 RT Spill/Steal (Heterogeneous Scheduling)

From `sched_rt.c`:

```c
// Real-time threads can SPILL to other clusters
// Spill = RT thread runs on non-preferred cluster
// Steal = Cluster takes RT thread from another

#if CONFIG_SCHED_EDGE
// CLPC configures spill/steal matrix
void sched_rt_matrix_set(sched_clutch_edge *rt_matrix, bool *edge_changes, uint64_t num_psets);

// Default: spill allowed among homogeneous clusters (P→P, E→E)
// Disallowed P↔E by default (but CLPC can override)
#endif
```

---

## 6. Power States (P-states / C-states)

### 6.1 P-States (Frequency/Voltage)

| P-State | Frequency | Voltage | Use Case |
|---------|-----------|---------|----------|
| P0 (Max) | ~3.5-4.5 GHz | Highest | RT, UI critical, benchmarks |
| P1-Pn | Stepped down | Reduced | Default, utility |
| Pmin | ~600-800 MHz | Lowest | Background, idle |

**CLPC manages P-states per-cluster** (not per-core).

### 6.2 C-States (Idle Depth)

| C-State | Latency | Power | Wakeup |
|---------|---------|-------|--------|
| C0 | Active | Full | — |
| C1 | ~1 µs | Low | WFI |
| C2 | ~10 µs | Lower | Cluster wake |
| C3 | ~100 µs | Low | Full cluster wake |
| C4+ | ~1 ms | Lowest | Package wake |

**C-state selection**: Based on predicted idle duration (from timer coalescing).

---

## 7. Thermal & Power Budget

```
┌─────────────────────────────────────────────────────────────────────┐
│                    POWER BUDGET ALLOCATION                         │
│                                                                     │
│  Total Package Power Limit (e.g., 30W MacBook Air, 100W Mac Pro)  │
│                            │                                       │
│              ┌─────────────┼─────────────┐                         │
│              ▼             ▼             ▼                         │
│         CPU Package    GPU Package    ANE / NPU                    │
│         (P+E cores)    (cores)        (Neural Engine)              │
│              │             │             │                         │
│              └─────────────┼─────────────┘                         │
│                            ▼                                       │
│                   CLPC allocates based on:                         │
│                   - Active QoS (UI > BG)                           │
│                   - Work interval deadlines                        │
│                   - RT thread constraints                          │
│                   - Thermal sensors (per-cluster)                  │
│                   - Battery vs AC                                  │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 8. Dark Wake & Maintenance Wake

```c
// From vm_compressor.c
extern boolean_t vm_darkwake_mode;

// Dark wake: System wakes for maintenance (no display)
// - Backups, sync, updates
// - Runs at low QoS (BACKGROUND)
// - CLPC keeps minimal cores online (E-cores only)
// - No UI, no audio, no network (unless scheduled)

// Maintenance wake: Scheduled periodic wake
// - Controlled by launchd / powerd
// - CLPC optimizes for quick completion → back to sleep
```

---

## 9. Why CLPC Is Efficient

| Feature | Efficiency Gain |
|---------|-----------------|
| **Firmware-controlled** | Microsecond decisions, no OS latency |
| **Per-cluster P-states** | P-cores high perf, E-cores high efficiency |
| **Dynamic core online/offline** | Unused cores = zero power |
| **QoS-aware** | UI work → P-cores; background → E-cores |
| **Work intervals** | Pre-warm cores, avoid ramp latency |
| **RT spill/steal** | RT threads meet deadlines on any cluster |
| **Unified power budget** | CPU+GPU+ANE coordinated |
| **Thermal-aware** | Sustained performance without throttle |
| **Dark wake optimization** | Maintenance at minimum power |

---

## 10. Cross-References

| Topic | Document |
|-------|----------|
| Scheduler Primitives | `scheduling/01-scheduler-primitives.md` |
| Real-time Scheduling | `scheduling/02-realtime-scheduling.md` |
| Thread Groups / QoS | `scheduling/03-thread-groups-qos.md` |
| Timer Coalescing | `scheduling/04-timer-coalescing.md` |
| Energy Efficiency Guide | `power/01-energy-efficiency-guide.md` |
| IOKit Power Management | `iokit/02-power-management.md` |

---

*Source: XNU `osfmk/kern/machine.h`, `osfmk/kern/sched_prim.c`, `osfmk/kern/sched_rt.c`, `osfmk/pexpert/`, Apple Silicon Platform Security Guide*
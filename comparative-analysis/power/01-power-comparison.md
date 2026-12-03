# Power Management Comparison: macOS vs Windows vs Linux

> **Deep Comparative Analysis** — Power architecture, CPU idle/frequency management, thermal, battery optimization, and platform-specific innovations.

---

## 1. Power Management Architecture Overview

| Aspect | macOS (Apple Silicon) | Windows | Linux |
|--------|----------------------|---------|-------|
| **Architecture** | Firmware-controlled (CLPC) + OS hints | OS-controlled (PPM) + firmware | OS-controlled (cpuidle/cpufreq) + firmware |
| **P-States (Frequency)** | CLPC (microsecond decisions) | PPM (utilization-based) | cpufreq governors (schedutil, ondemand) |
| **C-States (Idle)** | CLPC + CPUIdle | CPUIdle + Core Parking | CPUIdle (menu/ladder/intel_idle) |
| **Heterogeneous** | P-core/E-core (CLPC spill/steal) | Intel Thread Director / AMD PPM | EAS (Energy-Aware Scheduling) |
| **Thermal** | CLPC + PMGR + sensors | DPTF (Dynamic Platform Thermal) | Thermal zones + cooling devices |
| **Battery Optimization** | App Nap + Timer Coalescing + Dark Wake | Modern Standby + Battery Saver | TLP / auto-cpufreq / laptop-mode |
| **Wake Sources** | Maintenance wake + Dark Wake | Modern Standby (S0ix) | Wakeup sources + cros_ec |
| **GPU/Accelerator PM** | Integrated (AGX, ANE, Media) | WDDM + DXGK | DRM + GuC/HuC + firmware |

---

## 2. macOS — CLPC (Closed Loop Performance Control)

### 2.1 Architecture: Firmware First

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        macOS POWER MANAGEMENT (Apple Silicon)               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   USER SPACE                                                                 │
│   ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                         │
│   │  Apps       │  │  GCD/Work   │  │  Timer      │                         │
│   │  (QoS)      │  │  Intervals  │  │  Coalescing │                         │
│   └──────┬──────┘  └──────┬──────┘  └──────┬──────┘                         │
│          │ QoS            │ QoS +          │ Leeway                          │
│          ▼ Deadline       ▼ Deadline       ▼                                │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │ KERNEL                                                               │   │
│   │  ┌─────────────────────────────────────────────────────────────┐    │   │
│   │  │ SCHEDULER + THREAD GROUPS                                     │    │   │
│   │  │ • QoS → priority band                                         │    │   │
│   │  │ • Work intervals → deadlines                                  │    │   │
│   │  │ • Timer coalescing → batched wakeups                          │    │   │
│   │  │ • Thread group → cluster recommendation (P/E)                 │    │   │
│   │  └─────────────────────────────────────────────────────────────┘    │   │
│   │                          │ machine_*() callbacks                    │   │
│   │                          ▼                                          │   │
│   │  ┌─────────────────────────────────────────────────────────────┐    │   │
│   │  │ PLATFORM EXPERT (pexpert)                                    │    │   │
│   │  │ • machine_thread_going_on_core() — urgency, latency         │    │   │
│   │  │ • machine_work_interval_notify() — proactive warmup         │    │   │
│   │  │ • machine_perfcontrol_running_timer_expire() — CLPC tick    │    │   │
│   │  │ • machine_thread_group_flags_update() — QoS changes         │    │   │
│   │  └─────────────────────────────────────────────────────────────┘    │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                    │ PMGR / SMC Firmware Interface          │
│                                    ▼                                        │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │ FIRMWARE (SMC / PMGR / Secure Enclave)                              │   │
│   │  ┌─────────────────────────────────────────────────────────────┐    │   │
│   │  │ CLPC ENGINE (Closed Loop Performance Control)                │    │   │
│   │  │ • Per-cluster P-state (frequency/voltage)                    │    │   │
│   │  │ • C-state (idle depth) selection                             │    │   │
│   │  │ • Cluster online/offline (PCS - Powered Cores State)         │    │   │
│   │  │ • Thermal management (per-sensor, per-cluster)               │    │   │
│   │  │ • Power budget allocation (CPU + GPU + ANE + RAM + SSD)      │    │   │
│   │  │ • Microsecond-latency decisions                              │    │   │
│   │  └─────────────────────────────────────────────────────────────┘    │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 2.2 CLPC Kernel→Firmware Interface

```c
// osfmk/kern/machine.h — Key callbacks

// Context switch notification
extern void machine_thread_going_on_core(
    thread_t   new_thread,
    thread_urgency_t    urgency,           // NORMAL, USER_CRITICAL, REALTIME
    uint64_t   sched_latency,              // Time waiting in run queue
    uint64_t   same_pri_latency,           // Time at same priority
    uint64_t   dispatch_time);             // When dispatched

extern void machine_thread_going_off_core(
    thread_t old_thread,
    boolean_t thread_terminating,
    uint64_t last_dispatch,
    boolean_t thread_runnable);

// Work interval notification (proactive)
extern void machine_work_interval_notify(
    thread_t thread,
    struct kern_work_interval_args* kwi_args);
//   kwi_qos, kwi_deadline, kwi_interval, kwi_computation

// CLPC tick (firmware-driven)
extern void machine_perfcontrol_running_timer_expire(
    uint64_t now,
    uint32_t flags,
    int cpu_id,
    uint64_t *timeout_ticks);

// Thread group QoS changes
extern void machine_thread_group_flags_update(
    struct thread_group *tg, uint32_t flags);
```

### 2.3 Powered Cores State (PCS)

```c
// osfmk/kern/sched_prim.c — Dynamic core online/offline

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
    bool     pcs_user_online_core_control;
    bool     pcs_wants_kernel_sleep;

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

### 2.4 Timer Coalescing + App Nap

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

// App Nap: Invisible apps → THREAD_QOS_BACKGROUND + THREAD_GROUP_BEST_EFFORT
// Effects: max timer coalescing, I/O throttling, CPU limit (400Hz preempt)

// Work Intervals (proactive):
// App declares: "I will do work every 100ms for 5ms"
// CLPC: pre-warm cores, align timers, reserve power budget
```

### 2.5 Dark Wake & Maintenance Wake

```c
// Dark wake: System wakes for maintenance (no display)
// - Backups, sync, updates
// - Runs at low QoS (BACKGROUND)
// - CLPC keeps minimal cores online (E-cores only)
// - No UI, no audio, no network (unless scheduled)

// Maintenance wake: Scheduled periodic wake
// - Controlled by launchd / powerd
// - CLPC optimizes for quick completion → back to sleep

// vm_compressor.c
extern boolean_t vm_darkwake_mode;
```

### 2.6 GPU/Accelerator Power

```c
// Apple Silicon = Unified SoC
// CLPC manages unified power budget:
//   CPU (P-cores + E-cores)
//   GPU (AGX)
//   ANE (Neural Engine)
//   Media Engine (encode/decode)
//   RAM (unified memory controller)
//   SSD controller

// Power allocation based on:
// - Active QoS (UI > BG)
// - Work interval deadlines
// - Thermal sensors (per-cluster)
// - Battery vs AC
```

---

## 3. Windows — PPM (Processor Power Management)

### 3.1 Architecture: OS-Controlled

```
Windows PPM (Processor Power Management):
┌─────────────────────────────────────────────────────────────────────────────┐
│ USER SPACE                                                                   │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                          │
│  │ Power Plans │  │  Modern     │  │  Battery    │                          │
│  │ (Balanced,  │  │  Standby    │  │  Saver      │                          │
│  │  High Perf, │  │  (S0ix)     │  │             │                          │
│  │  Power Save)│  │             │  │             │                          │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘                          │
└─────────┼────────────────┼────────────────┼──────────────────────────────────┘
          │ Policy         │ S0ix           │ Aggressive
          ▼                ▼                ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ KERNEL (PPM — Processor Power Management)                                   │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ PPM Engine (ppm.c)                                                   │   │
│  │ • P-State Selection (utilization-based)                              │   │
│  │ • C-State Selection (idle detection)                                 │   │
│  │ • Core Parking (park/unpark logical processors)                      │   │
│  │ • Heterogeneous Scheduling (Intel Thread Director / AMD PPM)         │   │
│  │ • Thermal Management (DPTF — Dynamic Platform Thermal Framework)     │   │
│  │ • Battery Saver (aggressive: lower P-states, park cores, dim)        │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                    │ ACPI / Firmware                       │
│                                    ▼                                       │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 3.2 P-State Selection (PPM)

```c
// Utilization-based P-state selection
// Per-core or coordinated (Intel HWP - Hardware P-states)

// Policy: Performance / Balanced / Power Saver
//   - Performance: max P-state, no parking
//   - Balanced: utilization-based, moderate parking
//   - Power Saver: aggressive downclock, deep parking

// Intel HWP (Hardware P-states):
//   - CPU autonomously selects P-state
//   - OS provides hints (desired performance, energy preference)
//   - IA32_HWP_REQUEST MSR per logical processor

// AMD CPPC (Collaborative Processor Performance Control):
//   - Similar to HWP, ACPI-based
```

### 3.3 C-States + Core Parking

```c
// C-States (Idle):
//   C0: Active
//   C1: Halt (WFI) — shallow
//   C1E: Enhanced halt — lower voltage
//   C2-C6: Deeper idle, longer latency
//   C7-C10: Package states (all cores idle)

// Core Parking:
//   - Park/unpark logical processors based on load
//   - Parked cores: deep C-states, no interrupts
//   - Override: "High Performance" = no parking

// Deep C-states require:
//   - All cores in package idle
//   - No pending timers (timer coalescing helps)
//   - No DMA activity
```

### 3.4 Heterogeneous Scheduling (Intel Thread Director / AMD PPM)

```c
// Windows 11 + Intel 12th Gen (P-core/E-core) / AMD Ryzen
// OS scheduler aware of core types

// Thread Director (Intel):
//   - Hardware provides "class" for each thread (0=P, 1=E)
//   - OS schedules: high priority → P-cores, background → E-cores
//   - Feedback: IPC (instructions per cycle) per thread

// AMD PPM:
//   - CPPC + preferred cores
//   - Scheduler uses core ranking

// Quality of Service (QoS) hints from apps:
//   - SetProcessDefaultMemoryAffinity
//   - Power throttling (EcoQoS)
```

### 3.5 Modern Standby (S0ix) — Connected Standby

```c
// S0 Low Power Idle (S0ix) — replaces S3 (suspend-to-RAM)
// System stays in S0 (running) but at very low power

// Phases:
//   Screen off → Maintenance window → Deep S0ix

// Maintenance Window:
//   - Network activity allowed (push notifications, sync)
//   - Scheduled tasks (updates, backups)
//   - Duration: configurable (default ~30 min)

// Deep S0ix:
//   - CPU in deep C-states (C6-C10)
//   - Memory in self-refresh
//   - WiFi in low-power (WoWLAN)
//   - SSD in low-power (DevSleep)

// Wake Sources:
//   - Network (WoWLAN patterns)
//   - Timer (RTC)
//   - GPIO (lid, power button)
//   - Bluetooth (proximity)

// Battery Saver:
//   - Activated at 20% (configurable)
//   - Lowers P-states, parks cores, dims screen
//   - Defers background sync
```

### 3.6 DPTF (Dynamic Platform Thermal Framework)

```c
// ACPI-based thermal management
// _TMP (temperature), _PSL (passive cooling), _ACx (active cooling)

// Participants:
//   - CPU (P-state clipping)
//   - GPU (frequency reduction)
//   - Skin temp (fan speed)
//   - Battery (charge rate limiting)
//   - Chassis (fan curves)

// Policies: Passive (throttle) vs Active (fan)
// Hysteresis to prevent oscillation
```

---

## 4. Linux — cpuidle + cpufreq + Thermal

### 4.1 Architecture: Modular Governors

```
Linux Power Management:
┌─────────────────────────────────────────────────────────────────────────────┐
│ USER SPACE                                                                   │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                          │
│  │ TLP /       │  │ thermald /  │  │ laptop-     │                          │
│  │ auto-cpufreq│  │ power-profiles-daemon      │                          │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘                          │
└─────────┼────────────────┼────────────────┼──────────────────────────────────┘
          │ Config         │ Policy         │ Profile
          ▼                ▼                ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ KERNEL                                                                       │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ cpufreq (Frequency Scaling)                                         │   │
│  │   Governors: schedutil (default), ondemand, conservative,           │   │
│  │   performance, powersave, userspace                                 │   │
│  │   Drivers: intel_pstate, amd_pstate, acpi_cpufreq, arm_cpufreq     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ cpuidle (Idle States)                                               │   │
│  │   Governors: menu (default, x86), ladder, teo, haltpoll            │   │
│  │   Drivers: intel_idle, acpi_idle, arm_cpuidle                      │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ Thermal (Thermal Zones + Cooling Devices)                          │   │
│  │   Zones: CPU, GPU, Battery, Skin, Ambient                          │   │
│  │   Cooling: cpufreq, fan, clock, custom                             │   │
│  │   Governors: step_wise, fair_share, bang_bang, pid                 │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ EAS (Energy-Aware Scheduling) — ARM big.LITTLE / DSA               │   │
│  │   Uses CPU capacity + task utilization for placement               │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 4.2 cpufreq Governors

```c
// Governors (selectable per-policy):

// schedutil (default since 4.7):
//   - Uses scheduler utilization (PELT)
//   - Frequency = utilization * max_freq
//   - Fast, scheduler-integrated

// ondemand:
//   - Sample utilization, ramp up fast, decay slow
//   - Up threshold (default 95%), sampling rate

// conservative:
//   - Like ondemand but smaller frequency steps
//   - Better for battery

// performance:
//   - Always max frequency

// powersave:
//   - Always min frequency

// intel_pstate / amd_pstate (hardware-managed):
//   - HWP / CPPC — CPU autonomously selects
//   - OS provides hints (energy_performance_preference)
//   - Modes: performance, balance_performance, balance_power, power

// arm_cpufreq / cpufreq-dt (Device Tree based)
```

### 4.3 cpuidle Governors

```c
// C-State selection (per-CPU)

// menu (default x86):
//   - Predicts next wakeup (timer, I/O)
//   - Selects deepest C-state meeting latency
//   - Considers: exit latency, residency, energy break-even

// teo (Timer Events Oriented) — newer, simpler:
//   - Focuses on timer events
//   - Better for tickless systems

// ladder:
//   - Simple: C1 → C2 → C3 based on idle duration

// haltpoll (KVM):
//   - Polls for short idle (avoid VM exit)

// intel_idle (driver):
//   - Uses MWAIT + C-state tables from ACPI
//   - Package C-states (all cores)

// acpi_idle (generic):
//   - Uses _CST (C-state table) from ACPI
```

### 4.4 EAS (Energy-Aware Scheduling) — Heterogeneous

```c
// For ARM big.LITTLE / DynamIQ / Intel Hybrid (Lakefield+)
// schedutil + CPU capacity awareness

// CPU Capacity:
//   arch_scale_cpu_capacity(cpu) → 0-1024 (1024 = max perf)
//   P-cores: 1024, E-cores: ~600-800

// Task Utilization (PELT):
//   pelt_se.util_avg → 0-1024 (recent CPU usage)

// Placement Decision:
//   fit_task(task, cpu):
//     capacity >= utilization * safety_margin
//   Prefer: highest capacity that fits

// Energy Model (EM):
//   Per-CPU: frequency → power (µW)
//   Used by: scheduler to minimize energy

// sysfs controls:
//   /sys/devices/system/cpu/cpu*/cpufreq/energy_performance_preference
//   Values: performance, balance_performance, balance_power, power
```

### 4.5 Thermal Management

```c
// Thermal Zones (sysfs: /sys/class/thermal/thermal_zone*)
// Each zone: temperature, trip points, cooling devices

// Trip Points:
//   - Passive: throttle CPU (cpufreq cooling device)
//   - Active: fan on (fan cooling device)
//   - Hot: emergency shutdown
//   - Critical: immediate poweroff

// Cooling Devices:
//   - cpufreq: clip max frequency
//   - fan: PWM control
//   - clock: reduce GPU/bus clocks
//   - custom: driver-specific

// Thermal Governors:
//   step_wise: discrete steps at trip points
//   fair_share: distribute cooling among devices
//   bang_bang: on/off at thresholds
//   pid: PID control (smooth)

// Userspace: thermald (Intel), power-profiles-daemon (systemd)
```

### 4.6 suspend/hibernate

```c
// Suspend-to-RAM (S3):
//   - Freeze userspace
//   - Suspend devices (driver .suspend)
//   - Save kernel state to RAM
//   - Enter ACPI S3
//   - Resume: reverse

// Hibernate (S4):
//   - Snapshot memory to swap (swsusp / uswsusp / TuxOnIce)
//   - Power off
//   - Resume: restore from swap

// Modern Standby (S0ix) — Linux 5.0+:
//   - Similar to Windows S0ix
//   - s2idle (shallow) vs deep (platform-dependent)
//   - Requires firmware support (ACPI S0ix)
```

---

## 5. Direct Comparison: Idle/Frequency Management

| Aspect | macOS (CLPC) | Windows (PPM) | Linux (cpuidle/cpufreq) |
|--------|--------------|---------------|-------------------------|
| **Decision Maker** | Firmware (CLPC) | OS (PPM) | OS (governors) |
| **Latency** | Microseconds | Milliseconds | Milliseconds |
| **P-State Algorithm** | CLPC (opaque, ML-based) | Utilization + HWP | schedutil / ondemand / intel_pstate |
| **C-State Algorithm** | CLPC (package-aware) | Core Parking + CPUIdle | menu / teo / intel_idle |
| **Heterogeneous** | P/E cores (CLPC spill/steal) | Thread Director / AMD PPM | EAS (Energy-Aware Scheduling) |
| **Thermal** | CLPC + PMGR (per-sensor) | DPTF (ACPI) | Thermal zones + governors |
| **User Control** | Limited (Energy Saver pref) | Power Plans + Battery Saver | Governors + TLP + thermald |
| **Deep Idle (S0ix/S3)** | Dark Wake + Maintenance | Modern Standby (S0ix) | s2idle / deep / S3 / S4 |
| **GPU PM** | Integrated (CLPC budget) | WDDM + DXGK | DRM + GuC/HuC |
| **Battery Life (typical)** | Excellent (10-22h) | Good (6-15h) | Variable (4-12h) |

---

## 6. Why Each Behaves This Way

### macOS CLPC: "Firmware Knows Best"
- **Apple controls entire stack**: CPU, GPU, RAM, SSD, firmware, OS
- **Firmware decisions** = microsecond latency, no OS overhead
- **Unified power budget** = CPU+GPU+ANE+RAM coordinated
- **P/E cores** = CLPC decides spill/steal based on QoS
- **App Nap + Timer Coalescing** = OS hints, firmware executes
- **Weakness**: Opaque, no user tuning, Apple hardware only

### Windows PPM: "OS Control + Enterprise Manageability"
- **Must run on everything**: Intel, AMD, Qualcomm, various firmware
- **OS control** = consistent behavior, group policy manageable
- **Power Plans** = enterprise standardization
- **Core Parking** = saves power on many-core servers
- **Modern Standby** = instant-on, connected
- **Weakness**: Higher latency, firmware dependency (ACPI), complex

### Linux: "Modular + Tunable + Transparent"
- **Governors** = choose algorithm per workload
- **EAS** = best-in-class heterogeneous scheduling (ARM)
- **intel_pstate/amd_pstate** = hardware-managed (HWP/CPPC)
- **Thermal zones** = flexible, per-device cooling
- **TLP/thermald** = userspace optimization
- **Weakness**: Fragmentation (distros), no unified firmware interface, battery life varies

---

## 7. Where Each Breaks

| Scenario | macOS (CLPC) | Windows (PPM) | Linux |
|----------|--------------|---------------|-------|
| **Custom hardware** | ❌ (Apple only) | ✅ (any x86/ARM) | ✅ (any) |
| **Real-time + power** | ❌ (CLPC opaque) | ⚠️ (DPC latency) | ✅ (isolcpus + nohz) |
| **Deep idle latency** | ✅ (CLPC microsecond) | ⚠️ (S0ix wake latency) | ⚠️ (C-state exit) |
| **Thermal throttling** | ✅ (per-sensor) | ⚠️ (DPTF complex) | ✅ (flexible zones) |
| **Battery life (laptop)** | ✅ (best-in-class) | ⚠️ (varies by OEM) | ⚠️ (depends on tune) |
| **Server (many cores)** | ❌ (no server Mac) | ✅ (core parking) | ✅ (best scalability) |
| **GPU compute + CPU** | ✅ (unified budget) | ⚠️ (WDDM separate) | ⚠️ (separate PM) |
| **User tuning** | ❌ (Energy Saver only) | ✅ (Power Plans) | ✅ (Governors + TLP) |
| **Deterministic latency** | ❌ (CLPC dynamic) | ⚠️ (PPM dynamic) | ✅ (isolcpus + nohz) |

---

## 8. Battery Life Real-World (Typical)

| Workload | macOS (M-series) | Windows (Intel/AMD) | Linux (Tuned) |
|----------|------------------|---------------------|---------------|
| **Video Playback** | 18-22 hours | 8-14 hours | 10-16 hours |
| **Web Browsing** | 12-18 hours | 6-12 hours | 8-14 hours |
| **Compile/Dev** | 6-10 hours | 3-6 hours | 4-8 hours |
| **Idle (sleep)** | 30+ days | 10-20 days | 15-30 days |
| **Gaming** | 2-4 hours | 1.5-3 hours | 1-2.5 hours |

---

## Cross-References

| Topic | Document |
|-------|----------|
| macOS CLPC Detail | `../../macos-architecture/power/02-clpc-performance-control.md` |
| macOS Timer Coalescing | `../../macos-architecture/scheduling/04-timer-coalescing.md` |
| macOS Thread Groups/QoS | `../../macos-architecture/scheduling/03-thread-groups-qos.md` |
| IOKit Power Management | `../../macos-architecture/iokit/02-power-management.md` |

---

*Sources: XNU `osfmk/kern/machine.h`, `sched_prim.c`, `timer_call.c`; Windows Internals Part 2 (Power Management); Linux `drivers/cpufreq/`, `drivers/cpuidle/`, `drivers/thermal/`, `kernel/sched/cpufreq_schedutil.c`*
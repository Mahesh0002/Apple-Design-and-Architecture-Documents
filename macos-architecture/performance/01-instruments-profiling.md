# Performance Analysis Tools — Deep Dive

> **Source**: Instruments.app · dtrace · kperf · kdebug · `osfmk/kern/kperf.c` · `osfmk/kern/kdebug.c` · `osfmk/kern/sched_prim.c` (stats)

---

## 1. Instruments (GUI Profiler)

### 1.1 Core Instruments

| Instrument | Purpose | Kernel Backend |
|------------|---------|----------------|
| **Time Profiler** | CPU sampling (statistical) | `kperf` (PMC sampling) |
| **System Trace** | Scheduler, syscalls, I/O | `kdebug` (tracepoints) |
| **Allocations** | Heap allocations | `malloc` hooks + `vm_map` |
| **Leaks** | Memory leaks | `malloc` + `vm_map` |
| **VM Tracker** | Virtual memory regions | `vm_map` snapshots |
| **File Activity** | File I/O | `kdebug` + `fs_usage` |
| **Network** | Network I/O | `kdebug` + `nettop` |
| **Energy Log** | Power/energy | `pmset` + `IOPM` |
| **Counters** | PMC (CPU counters) | `kperf` |
| **Points of Interest** | App annotations | `os_signpost` |

### 1.2 Time Profiler (Deep)

```c
// Uses kperf (kernel performance counters)
// Samples at configurable rate (default 1ms = 1000 Hz)

// kperf action: KPERF_ACTION_CPU_SAMPLE
// Configurable via:
//   kperf_action_set_cpu_sampling(rate, flags)
//   kperf_timer_set_action(KPERF_TIMER_CPU, action)

// Sample record:
struct kperf_sample {
    uint64_t    timestamp;      // mach_absolute_time
    uint64_t    pc;             // Program counter
    uint64_t    sp;             // Stack pointer
    uint32_t    pid;            // Process ID
    uint32_t    tid;            // Thread ID
    uint32_t    cpu_id;         // CPU core
    uint64_t    callstack[32];  // Unwound stack
};
```

### 1.3 System Trace (Scheduler Analysis)

```c
// kdebug tracepoints (see osfmk/kern/kdebug.h)

#define KDEBUG_TRACE  KERNEL_DEBUG_CONSTANT_IST

// Key tracepoints:
// DBG_MACH_SCHED            // Scheduler events
#define MACH_SCHED_THREAD_SWITCH      0x10  // Thread context switch
#define MACH_SCHED_THREAD_RUN         0x11  // Thread started running
#define MACH_SCHED_THREAD_WAIT        0x12  // Thread blocked
#define MACH_SCHED_THREAD_WAKEUP      0x13  // Thread woken
#define MACH_SCHED_PRIORITY_CHANGE    0x14  // Priority changed
#define MACH_SCHED_RT_DEADLINE_MISS   0x15  // RT deadline missed
#define MACH_SCHED_CLUSTER_CHANGE     0x16  // P-core/E-core switch

// DBG_MACH_VM               // VM events
#define MACH_VM_PAGE_FAULT       0x20
#define MACH_VM_COMPRESS         0x21
#define MACH_VM_DECOMPRESS       0x22
#define MACH_VM_SWAPOUT          0x23
#define MACH_VM_SWAPIN           0x24

// DBG_MACH_IPC              // IPC events
#define MACH_IPC_SEND            0x30
#define MACH_IPC_RECEIVE         0x31
#define MACH_IPC_PORT_CREATE     0x32
```

---

## 2. kperf (Kernel Performance Counters)

### 2.1 API

```c
// osfmk/kern/kperf.h

// Action types
#define KPERF_ACTION_CPU_SAMPLE     1
#define KPERF_ACTION_CPU_COUNT      2
#define KPERF_ACTION_TRACE          3
#define KPERF_ACTION_PET            4   // Precise Event Timer

// Configure action
kern_return_t kperf_action_set_cpu_sampling(uint32_t rate, uint32_t flags);
kern_return_t kperf_action_set_trace(uint32_t trace_class, uint32_t trace_type);

// Start/stop
kern_return_t kperf_start(void);
kern_return_t kperf_stop(void);

// Read samples
kern_return_t kperf_get_cpu_samples(kperf_sample_t *buf, uint32_t *count);
```

### 2.2 PMC (Performance Monitoring Counters)

```c
// Apple Silicon PMU events (ARM64)
// Accessible via kperf or kpc (Kernel Performance Counters)

#define KPC_CLASS_FIXED        0  // Instructions, cycles, ref cycles
#define KPC_CLASS_CONFIGURABLE 1  // Cache misses, branch mispredict, etc.
#define KPC_CLASS_POWER        2  // Energy, frequency, voltage
#define KPC_CLASS_RAWPMU       3  // Raw PMU registers

// Fixed counters (always available):
//   FIXED_CTR0: Instructions retired
//   FIXED_CTR1: Cycles (core)
//   FIXED_CTR2: Reference cycles (constant freq)

// Configurable (per-core, 4-6 counters):
//   L1D_CACHE_MISS, L2_CACHE_MISS, BRANCH_MISPRED, etc.
```

---

## 3. kdebug (Kernel Debug Tracing)

### 3.1 Tracepoint Format

```c
// osfmk/kern/kdebug.h
#define KERNEL_DEBUG_CONSTANT_IST(id, arg1, arg2, arg3, arg4, thread_id)

// ID format: (class << 24) | (subclass << 16) | code
// Class: high 8 bits
// Subclass: next 8 bits
// Code: low 16 bits

// Example: MACH_SCHED_THREAD_SWITCH
// class = DBG_MACH (0x10), subclass = SCHED (0x01), code = 0x10
// ID = 0x100110
```

### 3.2 Live Tracing (fs_usage, sc_usage, spindump)

```bash
# System-wide tracing
sudo fs_usage -f filesystem    # File system calls
sudo sc_usage                  # System calls
sudo spindump -reveal -noProcessingWhileSampling  # Hang analysis

# kdebug control
sysctl debug.kdebug.enable=1
sysctl debug.kdebug.flags=0xFFFFFFFF
```

---

## 4. Scheduler Statistics (from `sched_prim.c`)

```c
// Per-CPU scheduler stats
struct sched_statistics PERCPU_DATA(sched_stats);

// Key metrics:
sched_stats.thread_switch_count      // Context switches/sec
sched_stats.priority_changes         // Priority changes
sched_stats.preemption_count         // Preemptions
sched_stats.idle_time                // CPU idle time
sched_stats.rt_thread_count          // RT threads scheduled
sched_stats.rt_preemptions           // RT preemptions
sched_stats.rt_deadline_misses       // RT deadline misses
sched_stats.spill_count              // RT spill to other cluster
sched_stats.steal_count              // RT steal from other cluster
sched_stats.load_compute_count       // Load calculation runs
```

### 4.2 Access via sysctl

```bash
# Scheduler stats
sysctl kern.sched_statistics

# Per-CPU
sysctl kern.sched.cpu0.stats
sysctl kern.sched.cpu1.stats
```

---

## 5. VM / Memory Statistics

```bash
# vm_stat (mach VM stats)
vm_stat
# Pages free, active, inactive, speculative, compressed, purgeable

# memory_pressure
memory_pressure
# System memory pressure level (normal, warning, critical)

# Compressor stats
sysctl vm.compressor_pages_compressed
sysctl vm.compressor_pages_decompressed
sysctl vm.compressor_size
sysctl vm.swapusage

# Phantom cache
sysctl vm.phantom_cache_found_ghost
sysctl vm.phantom_cache_added_ghost
```

---

## 6. Energy / Power Metrics

```bash
# powermetrics (requires root)
sudo powermetrics --samplers smc,cpu_power,gpu_power,ane_power -i 1000

# Shows:
# - CPU frequency per cluster (P-core, E-core)
# - CPU power (mW)
# - GPU power
# - ANE (Neural Engine) power
# - Memory power
# - Thermal pressure
# - C-state residency
# - Wakeup sources
```

### 6.1 Energy Accounting (Coalitions)

```c
// From coalition.c — per-app energy tracking
struct i_resource_coalition {
    uint64_t energy;           // Nanojoules
    uint64_t gpu_energy_nj;    // GPU energy
    uint64_t ane_energy_nj;    // ANE energy
    // ... per-QoS CPU time
};

// Access via:
# taskpolicy -e <pid>   # Show energy for process
```

---

## 7. Profiling Best Practices

### 7.1 CPU Profiling

```bash
# 1. Time Profiler (Instruments)
#    - Sample rate: 1ms (default) to 100µs (high)
#    - Record: 30-60 seconds
#    - Analyze: Heaviest stack traces, self weight

# 2. Counters (Instruments)
#    - Select PMC events: Instructions, Cycles, Cache Misses
#    - Compute CPI (Cycles Per Instruction)
#    - Target: CPI < 1.0 (good), > 2.0 (investigate)

# 3. kperf command line
sudo kperf record --duration 30 --rate 1000 --out profile.kperf
kperf analyze profile.kperf --top 20
```

### 7.2 Scheduler Analysis

```bash
# System Trace in Instruments
# Look for:
# - Thread state transitions (Running → Waiting → Ready)
# - Priority inversions (high priority waiting on low)
# - RT deadline misses
# - Cluster switches (P-core ↔ E-core)
# - Wakeup latency (interrupt → thread running)
```

### 7.3 Memory Analysis

```bash
# VM Tracker (Instruments)
# Look for:
# - Compressed memory growth
# - Swap activity (should be minimal)
# - Speculative pages (phantom cache hits)
# - Memory leaks (Allocations instrument)

# Leaks instrument
# - Generational garbage collection
# - Tracks malloc/vm_allocate
```

---

## 8. Why These Tools Are Efficient

| Tool | Efficiency |
|------|------------|
| **Statistical sampling** | <1% overhead (vs instrumentation) |
| **kperf/kdebug in kernel** | No userspace perturbation |
| **PMC hardware counters** | Zero software overhead |
| **Per-CPU buffers** | Lock-free tracing |
| **Coalesced tracepoints** | Batch write to disk |
| **Energy accounting in coalitions** | Per-app attribution without polling |
| **System Trace** | Full system view, not just one process |

---

## Cross-References

| Topic | Document |
|-------|----------|
| Scheduler | `scheduling/01-scheduler-primitives.md` |
| Memory Compressor | `vm/02-memory-compressor.md` |
| CLPC / Power | `power/02-clpc-performance-control.md` |
| RT Scheduling | `scheduling/02-realtime-scheduling.md` |
| Thread Groups | `scheduling/03-thread-groups-qos.md` |

---

*Source: Instruments User Guide, `osfmk/kern/kperf.c`, `osfmk/kern/kdebug.c`, `osfmk/kern/sched_prim.c`, `bsd/kern/kern_workq.c`*
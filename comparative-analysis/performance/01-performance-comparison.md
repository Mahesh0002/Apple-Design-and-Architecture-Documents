# Performance Analysis Comparison: macOS vs Windows vs Linux

> **Deep Comparative Analysis** — Profiling tools, bottlenecks, optimization strategies, and real-world performance characteristics.

---

## 1. Profiling Toolchain Comparison

| Aspect | macOS | Windows | Linux |
|--------|-------|---------|-------|
| **Primary GUI Profiler** | Instruments | WPA (Windows Performance Analyzer) | Perf GUI / hotspot / KDAB Hotspot |
| **Sampling Profiler** | Time Profiler (kperf) | CPU Sampling (ETW) | perf record (PMC) |
| **Tracing** | System Trace (kdebug) | WPR (ETW) | perf trace / ftrace / bpftrace |
| **Memory** | Allocations / Leaks / VM Tracker | Windows Memory Diagnostic / VMMap | Valgrind / Massif / heaptrack |
| **I/O** | File Activity / Network | Diskspd / xperf / WPR | iotop / ioping / blktrace / bpftrace |
| **GPU** | Metal Debugger / Instruments | PIX / Nsight / GPUView | RadeonTop / Intel GPU Top / NVIDIA NSight |
| **Energy** | Energy Log / powermetrics | Powercfg / SleepStudy / HCK | powertop / turbostat / intel_gpu_top |
| **Kernel Counters** | kperf (PMC) | WMI / PMC / ETW | perf (PMC) / kpc |
| **eBPF** | Limited (DTrace) | Limited (eBPF for Windows) | Full (BCC, bpftrace, Cilium) |
| **Continuous Profiling** | Limited | Limited | Parca, Pyroscope, Continuous Profiler |

---

## 2. macOS — Instruments + kperf + kdebug

### 2.1 Instruments (GUI)

```bash
# Launch Instruments
open -a Instruments

# Key Instruments:
# Time Profiler          → CPU sampling (kperf backend)
# System Trace           → Scheduler, syscalls, I/O (kdebug)
# Allocations            → Heap allocations (malloc hooks)
# Leaks                  → Memory leaks
# VM Tracker             → Virtual memory regions
# File Activity          → File I/O (kdebug + fs_usage)
# Network                → Network I/O
# Energy Log             → Power/energy (pmset + IOPM)
# Counters               → PMC events (kperf)
# Points of Interest     → os_signpost annotations
```

### 2.2 Time Profiler (kperf Backend)

```c
// kperf = kernel performance counters
// Statistical sampling at configurable rate

// kperf action: KPERF_ACTION_CPU_SAMPLE
// Configurable:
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

// Command line:
sudo kperf record --duration 30 --rate 1000 --out profile.kperf
kperf analyze profile.kperf --top 20
```

### 2.3 System Trace (kdebug)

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

// Live tracing:
sysctl debug.kdebug.enable=1
sysctl debug.kdebug.flags=0xFFFFFFFF
```

### 2.4 powermetrics (Energy Analysis)

```bash
# Requires root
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

### 2.5 os_signpost (Points of Interest)

```swift
// Swift/Objective-C — Custom annotations in Instruments
import os.signpost

let log = OSLog(subsystem: "com.example.app", category: .pointsOfInterest)

// Begin interval
let signpostID = OSSignpostID(log: log)
os_signpost(.begin, log: log, name: "Image Processing", signpostID: signpostID)

// ... work ...

// End interval
os_signpost(.end, log: log, name: "Image Processing", signpostID: signpostID)

// Event
os_signpost(.event, log: log, name: "Cache Miss", "key: %{public}s", key)
```

---

## 3. Windows — WPA + ETW + PMC

### 3.1 WPA (Windows Performance Analyzer)

```bash
# Part of Windows Assessment and Deployment Kit (ADK)
# Analyzes .etl traces from WPR (Windows Performance Recorder)

# WPR Profiles:
#   CPU            → CPU sampling (ETW)
#   FileIO         → File I/O
#   Registry       → Registry access
#   Network        → Network I/O
#   Memory         → Heap, virtual memory
#   GPU            → GPU activity (DXGK)
#   Power          → Power transitions
#   Boot           → Boot performance
#   Custom         → Custom providers

# WPA Analysis:
#   - CPU Usage (Sampled)        → Call stacks, module breakdown
#   - CPU Usage (Precise)        → Context switches, ready thread
#   - Disk I/O                   → Latency, throughput, queue depth
#   - File I/O                   → File paths, operations
#   - Registry                   → Key access patterns
#   - Network                    → TCP/IP, HTTP, DNS
#   - Memory                     → Heap, working set, page faults
#   - GPU                        → Engine usage, memory, queue
#   - Power                      → C-states, P-states, wake sources
#   - Thread Pool                → Work items, throughput
```

### 3.2 ETW (Event Tracing for Windows)

```c
// ETW = High-performance, structured logging
// Providers: Kernel, CLR, IIS, SQL Server, custom

// Kernel Provider (Microsoft-Windows-Kernel-*)
//   - Process/Thread (create, exit, context switch)
//   - Image Load (DLLs)
//   - File I/O (create, read, write, close)
//   - Registry (open, read, write)
//   - Network (TCP/IP, UDP)
//   - Memory (page faults, working set)
//   - CPU (context switches, DPC/ISR)
//   - Power (idle, frequency, sleep)

// Custom Provider (TraceLogging):
TRACELOGGING_DEFINE_PROVIDER(g_provider, "MyProvider", (0x...));

TraceLoggingWrite(g_provider, "MyEvent",
    TraceLoggingInt32(value, "Value"),
    TraceLoggingString(message, "Message"));
```

### 3.3 PMC (Performance Monitoring Counters)

```bash
# Windows Performance Counters (typeperf, logman)
typeperf "\Processor(*)\% Processor Time" "\Memory\Available MBytes"

# PMC via WMI:
Get-Counter -Counter "\Processor Information(*)\% Privileged Time"

# Intel VTune / AMD uProf — hardware PMC access
# Requires kernel driver (vtss.sys / amdgpu.sys)
```

### 3.4 SleepStudy / Battery Report

```bash
# Sleep Study (Modern Standby analysis)
powercfg /sleepstudy

# Output: HTML report with:
# - Sleep sessions (S0ix duration, wake sources)
# - Battery drain per session
# - Top battery drainers (apps, drivers)
# - Connectivity (WiFi, Bluetooth)
# - Screen on/off time

# Battery Report
powercfg /batteryreport

# Output: HTML with:
# - Battery capacity history
# - Charge/discharge cycles
# - Usage history
# - Capacity estimates
```

### 3.5 GPU Profiling (PIX / Nsight / GPUView)

```bash
# PIX (Performance Investigator for Xbox/Windows)
# - GPU captures (command lists, pipelines, resources)
# - Timing (GPU duration, occupancy)
# - Memory (allocations, residency)
# - Shaders (assembly, registers, occupancy)

# NVIDIA Nsight Systems / Compute
# - CUDA kernels, memory, occupancy
# - NVLink, NVSwitch
# - DLSS, Ray Tracing

# GPUView (Windows SDK)
# - GPU scheduling, context switches
# - Queue depth, engine usage
# - Video memory paging
```

---

## 4. Linux — perf + ftrace + bpftrace + eBPF

### 4.1 perf (Standard Profiler)

```bash
# Statistical sampling (PMC)
perf record -g -p <pid> -- sleep 30
perf report --stdio

# System-wide:
perf record -a -g -- sleep 30

# Specific events:
perf record -e cycles,instructions,cache-misses,branch-misses -g -p <pid>

# Hardware events (Intel):
perf list hw
  cycles, instructions, cache-references, cache-misses
  branch-instructions, branch-misses
  bus-cycles, stalled-cycles-frontend, stalled-cycles-backend

# Software events:
perf list sw
  cpu-clock, task-clock, page-faults, context-switches
  cpu-migrations, alignment-faults, emulation-faults

# Tracepoints:
perf list tracepoint
  sched:sched_switch, sched:sched_wakeup
  syscalls:sys_enter_*, syscalls:sys_exit_*
  block:block_rq_issue, block:block_rq_complete
  net:net_dev_queue, net:netif_receive_skb
```

### 4.2 perf report Analysis

```bash
# Report options:
perf report --stdio --sort=comm,dso,symbol
perf report --call-graph=fractal
perf report --dsos=/lib/x86_64-linux-gnu/libc.so.6

# Annotate source:
perf annotate --symbol=my_function --source

# Diff two profiles:
perf diff profile1.data profile2.data
```

### 4.3 ftrace (Kernel Function Tracing)

```bash
# Mount tracefs
mount -t tracefs nodev /sys/kernel/tracing

# Available tracers:
cat /sys/kernel/tracing/available_tracers
  function, function_graph, nop, latency, irqsoff, preemptoff, preemptirqsoff

# Function tracer:
echo function > current_tracer
echo my_function > set_ftrace_filter
echo 1 > tracing_on
# ... run workload ...
echo 0 > tracing_on
cat trace

# Function graph (call graph):
echo function_graph > current_tracer
echo my_function > set_graph_function
echo 1 > tracing_on

# Latency tracers:
echo irqsoff > current_tracer    # IRQ disabled latency
echo preemptoff > current_tracer # Preemption disabled latency

# Histogram:
cat /sys/kernel/tracing/trace_stat/function*
```

### 4.4 bpftrace (High-Level eBPF)

```bash
# bpftrace = DTrace-like for Linux (eBPF backend)

# Syscall counts:
bpftrace -e 'tracepoint:syscalls:sys_enter_* { @[probe] = count(); }'

# Latency distribution:
bpftrace -e 'tracepoint:syscalls:sys_enter_read { @start[tid] = nsecs; }
    tracepoint:syscalls:sys_exit_read /@start[tid]/ {
        @lat = hist(nsecs - @start[tid]); delete(@start[tid]);
    }'

# On-CPU flame graph:
bpftrace -e 'profile:hz:99 { @[kstack] = count(); }' > stacks.bt
./flamegraph.pl stacks.bt > flame.svg

# Block I/O latency:
bpftrace -e 'tracepoint:block:block_rq_issue { @start[args->dev, args->sector] = nsecs; }
    tracepoint:block:block_rq_complete /@start[args->dev, args->sector]/ {
        @lat = hist(nsecs - @start[args->dev, args->sector]);
        delete(@start[args->dev, args->sector]);
    }'

# TCP retransmits:
bpftrace -e 'tracepoint:tcp:tcp_retransmit_skb { @[comm] = count(); }'
```

### 4.5 eBPF (BCC / Cilium / libbpf)

```python
# BCC (BPF Compiler Collection) — Python frontend
from bcc import BPF

# File opens by process
bpf_text = """
#include <uapi/linux/ptrace.h>
struct data_t { u32 pid; char comm[TASK_COMM_LEN]; char fname[256]; };
BPF_PERF_OUTPUT(events);
int trace_open(struct pt_regs *ctx, int dfd, const char __user *filename, int flags) {
    struct data_t data = {};
    data.pid = bpf_get_current_pid_tgid() >> 32;
    bpf_get_current_comm(&data.comm, sizeof(data.comm));
    bpf_probe_read_user_str(&data.fname, sizeof(data.fname), (void *)filename);
    events.perf_submit(ctx, &data, sizeof(data));
    return 0;
}
"""
b = BPF(text=bpf_text)
b.attach_kprobe(event="do_sys_openat2", fn_name="trace_open")

def print_event(cpu, data, size):
    event = b["events"].event(data)
    print(f"{event.pid} {event.comm.decode()} {event.fname.decode()}")

b["events"].open_perf_buffer(print_event)
while True:
    b.perf_buffer_poll()
```

### 4.6 perf script + Flame Graphs

```bash
# Generate flame graph
perf record -g -p <pid> -- sleep 30
perf script | ./stackcollapse-perf.pl | ./flamegraph.pl > flame.svg

# Off-CPU flame graph (blocked time)
perf record -g -e sched:sched_switch -p <pid> -- sleep 30
perf script | ./stackcollapse-perf.pl | ./flamegraph.pl --color=io > offcpu.svg

# Differential flame graph
perf record -g -p <pid> -- sleep 30  # baseline
perf record -g -p <pid> -- sleep 30  # optimized
perf script baseline.data > baseline.folded
perf script optimized.data > optimized.folded
./difffolded.pl baseline.folded optimized.folded | ./flamegraph.pl --negate > diff.svg
```

### 4.7 Specialized Tools

```bash
# powertop — Power analysis
sudo powertop --html=powertop.html

# turbostat — CPU frequency, C-states, power
sudo turbostat --Summary --show Busy%,Bzy_MHz,PkgWatt,RAMWatt --interval 1

# intel_gpu_top — Intel GPU metrics
sudo intel_gpu_top

# radeontop — AMD GPU metrics
radeontop

# iotop / ioping — I/O latency
iotop -o
ioping -c 10 /dev/nvme0n1

# blktrace + btt — Block layer tracing
blktrace -d /dev/nvme0n1 -o - | blkparse -i -
btt -i trace.blktrace.bin

# netperf / iperf3 — Network throughput
iperf3 -c server -t 30 -P 4

# sysbench — CPU/Memory/DB benchmark
sysbench cpu --threads=16 --time=30 run
sysbench memory --threads=16 --time=30 run
```

---

## 5. Key Metrics Comparison

| Metric | macOS | Windows | Linux |
|--------|-------|---------|-------|
| **Sampling Overhead** | ~1-2% (kperf) | ~2-5% (ETW) | ~0.5-1% (perf) |
| **Max Sampling Rate** | 10 kHz (kperf) | 1 kHz (ETW) | 100 kHz (perf) |
| **Context Switch Cost** | ~1-2 µs | ~1-3 µs | ~0.5-1 µs |
| **Syscall Overhead** | ~50-100 ns | ~100-200 ns | ~30-80 ns |
| **Page Fault Cost** | ~1-2 µs | ~2-5 µs | ~0.5-2 µs |
| **IPC Latency (local)** | ~1-2 µs (Mach) | ~2-5 µs (ALPC) | ~0.5-1 µs (io_uring) |
| **Memory Alloc (small)** | ~20-50 ns (malloc) | ~30-80 ns (Heap) | ~10-30 ns (SLUB) |
| **Thread Create** | ~5-10 µs | ~10-20 µs | ~2-5 µs (clone) |
| **Process Create** | ~1-2 ms | ~5-15 ms | ~0.5-2 ms |
| **Context Switch Rate (max)** | ~500k/s | ~300k/s | ~1M/s |

---

## 6. Optimization Strategies per OS

### macOS Optimization

```swift
// 1. Use QoS correctly
DispatchQueue.global(qos: .userInitiated).async { ... }
DispatchQueue.global(qos: .utility).async { ... }

// 2. Batch I/O (timer coalescing)
let timer = DispatchSource.makeTimerSource(queue: queue)
timer.schedule(deadline: .now(), repeating: 1.0, leeway: 0.5)  // 50% leeway

// 3. Avoid main thread work
// Use Instruments Time Profiler → "Main Thread" filter

// 4. Memory: ARC + weak/unowned
// Use Allocations instrument → "Leaks" + "VM Tracker"

// 5. Metal GPU — capture with Metal Debugger
// Avoid CPU-GPU sync (MTLBlitCommandEncoder)

// 6. App Nap awareness
// Disable for critical background: NSProcessInfo.disableAutomaticTermination()

// 7. os_signpost for custom profiling
import os.signpost
```

### Windows Optimization

```cpp
// 1. Use ETW for production tracing
// Windows Performance Recorder (WPR) → WPA

// 2. Thread Pool — avoid thread creation
// SubmitThreadpoolWork / CreateThreadpoolTimer

// 3. I/O Completion Ports (IOCP) for high concurrency
// CreateIoCompletionPort / GetQueuedCompletionStatus

// 4. Avoid DPC/ISR latency
// Use passive-level processing where possible

// 5. Memory: HeapSetInformation (LFH)
// HeapSetInformation(hHeap, HeapCompatibilityInformation, &enable, sizeof(enable))

// 6. GPU: PIX for timing, avoid CPU-GPU sync
// ID3D12Fence for synchronization

// 7. Power: PowerRequest for critical work
// PowerCreateRequest / PowerSetRequest

// 8. WPA Analysis:
//   - CPU Usage (Precise) → ReadyThread, ContextSwitch
//   - Disk I/O → Latency, QueueDepth
//   - CPU Usage (Sampled) → Call stacks
```

### Linux Optimization

```bash
# 1. Compiler optimizations
# -O2 -march=native -flto
# PGO: -fprofile-generate → run → -fprofile-use

# 2. Kernel tuning
# /proc/sys/kernel/sched_latency_ns
# /proc/sys/kernel/sched_min_granularity_ns
# /proc/sys/vm/dirty_ratio, dirty_background_ratio

# 3. perf-guided optimization
perf record -g -p <pid>
perf report --stdio --sort=comm,dso,symbol
# Focus on: high self-time, cache misses, branch misses

# 4. Compiler feedback (AutoFDO / AutoFDO)
# clang -fprofile-generate → run → clang -fprofile-use

# 5. Memory allocator
# jemalloc / mimalloc for multithreaded
# export LD_PRELOAD=/usr/lib/libjemalloc.so

# 6. I/O: io_uring for async
# liburing for high-throughput servers

# 7. CPU affinity
taskset -c 0-7 ./my_app
# Or in code: sched_setaffinity()

# 8. Huge pages
echo 2048 > /proc/sys/vm/nr_hugepages
# Or transparent huge pages: /sys/kernel/mm/transparent_hugepage/enabled

# 9. BPF-based optimization
# bpftrace for targeted analysis
# BCC for custom tools

# 10. Container optimization
# --cpuset-cpus, --cpu-quota, --memory-swappiness=0
```

---

## 7. Real-World Performance Scenarios

### 7.1 Database (OLTP)

| OS | Typical Throughput | Tuning |
|----|-------------------|--------|
| **macOS** | Not typical (no server) | N/A |
| **Windows** | High (SQL Server optimized) | MaxDOP, trace flags, Huge Pages |
| **Linux** | Highest (PostgreSQL, MySQL) | Huge Pages, io_uring, CPU affinity, tuned |

### 7.2 Web Server (High Concurrency)

| OS | Typical RPS | Tuning |
|----|-------------|--------|
| **macOS** | Limited (no server) | N/A |
| **Windows** | High (IIS, Kestrel) | IOCP, Thread Pool, HTTP.sys |
| **Linux** | Highest (nginx, envoy) | io_uring, SO_REUSEPORT, CPU affinity |

### 7.3 Video Encoding

| OS | Typical Speed | Tuning |
|----|---------------|--------|
| **macOS** | Excellent (Media Engine) | VideoToolbox, VTCompressionSession |
| **Windows** | Good (QuickSync, NVENC) | Media Foundation, NVENC SDK |
| **Linux** | Good (VAAPI, NVENC) | VAAPI, NVENC, ffmpeg -hwaccel |

### 7.4 ML/AI Inference

| OS | Typical Performance | Framework |
|----|---------------------|-----------|
| **macOS** | Excellent (ANE, Metal) | Core ML, MPS, Metal |
| **Windows** | Good (DirectML, CUDA) | ONNX Runtime, DirectML, TensorRT |
| **Linux** | Best (CUDA, ROCm, TensorRT) | PyTorch, TensorFlow, TensorRT |

### 7.5 Compilation (Large Codebase)

| OS | Typical Time (Chromium) | Tuning |
|----|-------------------------|--------|
| **macOS** | ~30-45 min (M2 Ultra) | ninja, clang, ccache, PGO |
| **Windows** | ~45-60 min | ninja, clang-cl, /MP, PGO |
| **Linux** | ~25-40 min | ninja, clang, ccache, mold linker, PGO |

---

## 8. Why Each Behaves This Way

### macOS: "Integrated Hardware/Software"
- **Unified memory** = zero-copy CPU↔GPU↔ANE
- **Media Engine** = dedicated encode/decode (zero CPU)
- **ANE** = matrix multiply accelerator (Core ML)
- **Metal** = low-overhead GPU API
- **Weakness**: No server workloads, no NUMA, limited tuning

### Windows: "Enterprise + Backward Compatibility"
- **IOCP** = scalable async I/O model
- **HTTP.sys** = kernel-mode HTTP stack (IIS)
- **SQL Server** = deeply optimized for Windows
- **WDDM** = mature GPU scheduling
- **Weakness**: Higher syscall overhead, DPC latency, legacy APIs

### Linux: "Scale + Flexibility + Open Source"
- **io_uring** = revolutionary async I/O
- **eBPF** = programmable kernel observability
- **NUMA awareness** = scale to 1000s of cores
- **Container native** = cgroups, namespaces
- **Weakness**: Fragmentation, no unified GPU stack, tuning complexity

---

## Cross-References

| Topic | Document |
|-------|----------|
| macOS Instruments | `../../macos-architecture/performance/01-instruments-profiling.md` |
| macOS Scheduler | `../../macos-architecture/scheduling/01-scheduler-primitives.md` |
| macOS Memory | `../../macos-architecture/vm/02-memory-compressor.md` |
| Linux perf | Linux `tools/perf/Documentation/` |
| Windows WPA | Windows Performance Analyzer Documentation |

---

*Sources: Apple Instruments User Guide, Windows Performance Analyzer Documentation, Linux perf wiki, Brendan Gregg's BPF/perf/flamegraph resources, real-world benchmarks from Phoronix, SPEC, and production deployments.*
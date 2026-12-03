# Grand Central Dispatch (libdispatch) — Deep Dive

> **Source**: Apple open source `libdispatch` · `osfmk/kern/work_interval.h` · `osfmk/kern/thread_group.c` · Energy Efficiency Guide

---

## 1. GCD Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                         USER SPACE                                  │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ libdispatch.dylib                                            │   │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │   │
│  │  │ Dispatch     │  │ Dispatch     │  │ Dispatch         │  │   │
│  │  │ Queues       │  │ Sources      │  │ Groups/Semaphores│  │   │
│  │  │ (serial/     │  │ (timer,      │  │ (barriers,       │  │   │
│  │  │  concurrent) │  │  signal,     │  │  wait, notify)   │  │   │
│  │  │              │  │  fd, mach)   │  │                  │  │   │
│  │  └──────┬───────┘  └──────┬───────┘  └────────┬─────────┘  │   │
│  │         │               │               │             │      │   │
│  │         └───────────────┼───────────────┼─────────────┘      │   │
│  │                         ▼               ▼                      │   │
│  │              ┌─────────────────────────────────────┐          │   │
│  │              │       Thread Pool Manager           │          │   │
│  │              │  • Global concurrent queues (QoS)   │          │   │
│  │              │  • Thread creation/destruction      │          │   │
│  │              │  • Parking/unparking                │          │   │
│  │              └─────────────────────────────────────┘          │   │
│  └─────────────────────────────────────────────────────────────┘   │
└────────────────────────────────┬────────────────────────────────────┘
                                 │ pthread_workqueue_* syscalls
                                 ▼
┌─────────────────────────────────────────────────────────────────────┐
│                         KERNEL                                      │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ Workqueue Subsystem (bsd/kern/kern_workq.c)                 │   │
│  │  • Thread pool per QoS tier                                   │   │
│  │  • Thread request/return                                      │   │
│  │  • Overcommit protection                                      │   │
│  │  • QoS propagation                                            │   │
│  └─────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 2. QoS in GCD (Direct Mapping to Kernel)

```c
// dispatch/qos.h — Matches kernel thread_qos_t
#define QOS_CLASS_USER_INTERACTIVE   0x21  // THREAD_QOS_USER_INTERACTIVE (33-47)
#define QOS_CLASS_USER_INITIATED     0x19  // THREAD_QOS_USER_INITIATED (25-32)
#define QOS_CLASS_DEFAULT            0x15  // THREAD_QOS_DEFAULT (17-24)
#define QOS_CLASS_UTILITY            0x11  // THREAD_QOS_UTILITY (9-16)
#define QOS_CLASS_BACKGROUND         0x09  // THREAD_QOS_BACKGROUND (1-8)
#define QOS_CLASS_MAINTENANCE        0x01  // THREAD_QOS_MAINTENANCE (0)
#define QOS_CLASS_UNSPECIFIED        0x00
```

### 2.1 Queue Creation with QoS

```c
// Serial queue
dispatch_queue_t q = dispatch_queue_create("com.example.serial",
    DISPATCH_QUEUE_SERIAL);

// Concurrent queue with QoS
dispatch_queue_t q = dispatch_queue_create("com.example.concurrent",
    DISPATCH_QUEUE_CONCURRENT);
dispatch_queue_set_qos(q, QOS_CLASS_USER_INITIATED);

// Global concurrent queues (pre-created per QoS)
dispatch_queue_t q = dispatch_get_global_queue(QOS_CLASS_UTILITY, 0);
```

---

## 3. Thread Pool Management (Kernel Workqueue)

### 3.1 Per-QoS Thread Pools

```c
// Kernel maintains thread pools per QoS:
// - Each pool: min_threads .. max_threads
// - Threads parked when idle (wait in kernel)
// - Woken when work enqueued

// sysctl tunables:
kern.workq.threads_per_qos[QOS_CLASS_USER_INTERACTIVE] = 64
kern.workq.threads_per_qos[QOS_CLASS_USER_INITIATED]   = 64
kern.workq.threads_per_qos[QOS_CLASS_DEFAULT]          = 64
kern.workq.threads_per_qos[QOS_CLASS_UTILITY]          = 64
kern.workq.threads_per_qos[QOS_CLASS_BACKGROUND]       = 32
kern.workq.threads_per_qos[QOS_CLASS_MAINTENANCE]      = 16
```

### 3.2 Thread Request/Return

```c
// User-space requests thread from kernel
// pthread_workqueue_addthreads_np(qos, count)

// Kernel (kern_workq.c):
int workq_threadreq(thread_t thread, struct workq_req *req)
{
    // req->wr_qos = QoS tier
    // req->wr_options = OVERCOMMIT / NO_OVERCOMMIT

    // 1. Check if thread available in pool
    // 2. If not, create new (if under limit)
    // 3. If overcommit allowed, create anyway
    // 4. Return thread to userspace
}

// Thread returns to pool when queue empty
// pthread_workqueue_threadreturn_np()
```

### 3.3 Overcommit Protection

```c
// Prevents thread explosion
#define WORKQ_OVERCOMMIT      0x1  // Allow exceeding thread limit
#define WORKQ_NO_OVERCOMMIT   0x0  // Block if at limit

// Global limit: kern.workq.maxthreads (default 512)
// Per-QoS limit: kern.workq.threads_per_qos[]

// If at limit and NO_OVERCOMMIT:
//   - Work stays in queue
//   - Thread returns when current work done
//   - Prevents memory exhaustion
```

---

## 4. QoS Propagation (Vouchers)

### 4.1 Automatic QoS Propagation

```c
// When work submitted to queue:
// 1. Current thread's QoS captured in voucher
// 2. Voucher attached to block
// 3. When block runs on worker thread:
//    - Voucher adopted → thread QoS updated
//    - CLPC notified via machine_thread_going_on_core()

// Example:
dispatch_async(dispatch_get_global_queue(QOS_CLASS_UTILITY, 0), ^{
    // This block inherits caller's QoS unless overridden
    // If caller is USER_INTERACTIVE, block runs at USER_INTERACTIVE
});

// Override QoS:
dispatch_async_with_qos(queue, QOS_CLASS_BACKGROUND, ^{
    // Runs at BACKGROUND regardless of caller
});
```

### 4.2 Voucher Adoption (Kernel)

```c
// osfmk/kern/thread_group.c
#if CONFIG_THREAD_GROUPS
int tg_set_by_bankvoucher = 1;  // Thread group set by voucher
#endif

// When thread adopts voucher with QoS:
// 1. thread_set_work_interval_thread_group() called
// 2. Thread group QoS updated
// 3. CLPC recommendation updated (machine_thread_group_flags_update)
// 4. Scheduler priority adjusted
```

---

## 5. Dispatch Sources (Event Integration)

```c
// Timer source (coalesced with timer_call)
dispatch_source_t timer = dispatch_source_create(
    DISPATCH_SOURCE_TYPE_TIMER, 0, 0, queue);
dispatch_source_set_timer(timer, 
    dispatch_time(DISPATCH_TIME_NOW, 1*NSEC_PER_SEC),  // Start
    1*NSEC_PER_SEC,                                     // Interval
    100*NSEC_PER_MSEC);                                 // Leeway (coalescing)

// Signal source
dispatch_source_t sig = dispatch_source_create(
    DISPATCH_SOURCE_TYPE_SIGNAL, SIGUSR1, 0, queue);

// File descriptor source
dispatch_source_t fd = dispatch_source_create(
    DISPATCH_SOURCE_TYPE_READ, fd, 0, queue);

// Mach port source
dispatch_source_t mach = dispatch_source_create(
    DISPATCH_SOURCE_TYPE_MACH_RECV, port, 0, queue);
```

---

## 6. Work Intervals (Proactive Scheduling)

```c
// dispatch/workinterval.h
dispatch_workinterval_t wi = dispatch_workinterval_create(
    ^(dispatch_workinterval_t wi, uint64_t deadline) {
        // Called when work interval starts
        // deadline = absolute time work should complete
    });

// Configure interval
dispatch_workinterval_set_interval(wi, 100*NSEC_PER_MSEC);  // 100ms period
dispatch_workinterval_set_deadline(wi, 10*NSEC_PER_MSEC);   // 10ms compute
dispatch_workinterval_set_qos(wi, QOS_CLASS_USER_INITIATED);

// Start
dispatch_workinterval_start(wi);
```

**Kernel notification** (from `machine.h`):
```c
extern void machine_work_interval_notify(thread_t thread,
    struct kern_work_interval_args* kwi_args);

// CLPC uses this to:
// - Pre-warm cores before interval
// - Align timer coalescing to interval boundaries
// - Reserve power budget
```

---

## 7. Priority Inversion Prevention

```c
// GCD uses priority inheritance for:
// - Dispatch semaphores
// - Dispatch barriers (sync on concurrent queue)
// - dispatch_sync on serial queue (same thread)

// Kernel support: turnstiles (osfmk/kern/turnstile.c)
// When high-QoS thread waits on low-QoS thread's lock:
//   - Low-QoS thread boosted to high QoS temporarily
//   - Prevents priority inversion
```

---

## 8. Why GCD Design Is Efficient

| Feature | Efficiency Gain |
|---------|-----------------|
| **Per-QoS thread pools** | No thread explosion; threads reused |
| **QoS propagation** | Critical work never stuck behind background |
| **Kernel workqueue** | Thread parking = zero CPU when idle |
| **Overcommit protection** | Bounded memory/thread usage |
| **Timer coalescing** | Leeway integrated with kernel timer_call |
| **Work intervals** | CLPC pre-warms cores; avoids ramp latency |
| **Voucher adoption** | Thread group QoS updated automatically |
| **Priority inheritance** | No priority inversion deadlocks |
| **Dispatch sources** | Unified event loop (timers, signals, fd, Mach) |

---

## 9. Cross-References

| Topic | Document |
|-------|----------|
| Scheduler Primitives | `scheduling/01-scheduler-primitives.md` |
| Thread Groups / QoS | `scheduling/03-thread-groups-qos.md` |
| Timer Coalescing | `scheduling/04-timer-coalescing.md` |
| CLPC / Power | `power/02-clpc-performance-control.md` |
| Mach IPC | `ipc/01-mach-ipc-fundamentals.md` |

---

*Source: Apple open source `libdispatch`, XNU `osfmk/kern/work_interval.h`, `bsd/kern/kern_workq.c`, Energy Efficiency Guide*
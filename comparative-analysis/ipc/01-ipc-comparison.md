# IPC Comparison: macOS (Mach) vs Windows (LPC/ALPC) vs Linux

> **Deep Comparative Analysis** — IPC primitives, message passing, synchronization, performance, and architectural philosophy.

---

## 1. IPC Philosophy Comparison

| Aspect | XNU (Mach) | Windows NT | Linux |
|--------|------------|------------|-------|
| **Core Model** | Capability-based ports | Object-based ports (LPC/ALPC) | File descriptor + netlink + io_uring |
| **Message Passing** | Mach messages (typed, rights transfer) | LPC/ALPC messages (typed, sections) | Unix sockets, pipes, D-Bus, binder |
| **Synchronization** | Semaphores, lock sets, port sets | Events, mutexes, semaphores, SRW locks | Futex, mutex, condvar, seqlock, RCU |
| **Service Discovery** | Bootstrap port + launchd | RPC endpoint mapper + SCM | D-Bus, systemd, vsock, netlink |
| **Userspace Driver IPC** | DriverKit (XPC) | UMDF (ALPC) | VFIO, UIO, io_uring |
| **Kernel-User Boundary** | Mach traps (mach_msg) | System calls (Nt*) + ALPC | Syscalls + io_uring (poll-less) |

---

## 2. macOS (XNU) — Mach IPC

### 2.1 Core Abstractions

```c
// Mach IPC = Capability System
// Port = unforgeable reference (capability)
// Port Right = SEND / RECEIVE / SEND_ONCE / PORT_SET

// Port structure (osfmk/ipc/ipc_port.c)
struct ipc_port {
    ipc_object_t    ip_object;      // Base (refs, locks)
    natural_t       ip_srights;     // Send right count
    natural_t       ip_sorights;    // Send-once count
    natural_t       ip_nsrequest;   // No-senders notifications
    ipc_port_t      ip_receiver;    // Receive right holder
    ipc_kmsg_queue  ip_messages;    // Message queue
    struct ipc_port_request *ip_requests; // Sync RPC requests
    // ...
};

// Port rights in task's IPC space (osfmk/ipc/ipc_entry.c)
struct ipc_entry {
    struct ipc_object *ie_object;   // Port / port set / dead name
    mach_port_type_t ie_bits;       // Type + rights (SEND, RECV, etc.)
    union {
        mach_port_index_t next;     // Free list
        struct ipc_table *table;    // Port set members
    } index;
};
```

### 2.2 Message Structure

```c
// Kernel message (ipc_kmsg.c) — simpler than userspace
// <header> <desc-count> <descriptors> <body>

// Descriptor types (16 bytes each in kernel):
#define MACH_MSG_PORT_DESCRIPTOR        0  // Port right (copy/move)
#define MACH_MSG_OOL_DESCRIPTOR         1  // Out-of-line memory
#define MACH_MSG_OOL_PORTS_DESCRIPTOR   2  // Array of port rights
#define MACH_MSG_OOL_VOLATILE_DESCRIPTOR 3 // Discardable memory
#define MACH_MSG_GUARDED_PORT_DESCRIPTOR 4 // Guarded port (guard + right)

// Port descriptor (copy/move semantics)
typedef struct {
    mach_port_t         name;           // Port name in sender's space
    mach_msg_type_name_t disposition;   // COPY / MOVE / MAKE_SEND
    mach_msg_type_t     type;           // PORT_DESCRIPTOR
} mach_msg_port_descriptor_t;

// OOL descriptor (zero-copy for large data)
typedef struct {
    void                *address;       // User address (or NULL)
    boolean_t           deallocate;     // Deallocate on send
    mach_msg_type_t     type;           // OOL_DESCRIPTOR
    mach_msg_size_t     size;           // Size in bytes
    mach_port_t         copy;           // Copy strategy
} mach_msg_ool_descriptor_t;
```

### 2.3 Send/Receive Path

```c
// mach_msg trap (user → kernel)
kern_return_t mach_msg_send(mach_msg_header_t *msg)
{
    // 1. Translate destination port (send right)
    ipc_port_t dest = ipc_port_translate_send(space, msg->msgh_remote_port);
    
    // 2. Expand user descriptors → kernel descriptors
    // 3. Allocate kmsg (zone: ZONE_ID_IPC_KMSG)
    // 4. Copy message data
    // 5. Enqueue to port's message queue (ipc_mqueue_send)
    // 6. If receiver waiting: thread_go() (wakeup)
    // 7. Return KERN_SUCCESS
}

// Receive
kern_return_t mach_msg_receive(mach_msg_header_t *msg, ...)
{
    // 1. Wait on port's wait queue (ipc_mqueue_receive)
    // 2. Dequeue kmsg
    // 3. Contract kernel descriptors → user descriptors
    // 4. Copy to user buffer
    // 5. Return KERN_SUCCESS
}
```

### 2.4 Port Sets (Multiplexing)

```c
// Port set = wait on multiple ports with single receive
mach_port_t port_set;
mach_port_allocate(task, MACH_PORT_RIGHT_PORT_SET, &port_set);

mach_port_move_member(task, port1, port_set);
mach_port_move_member(task, port2, port_set);

// Single mach_msg_receive(port_set) returns which port in msgh_remote_port
// Used by: launchd, XPC, IOKit workloops
```

### 2.5 MIG (Mach Interface Generator)

```c
// .defs file → client stub + server demux
// Example: myservice.defs

subsystem myservice 1000;

routine myservice_do_work(
    server: myservice_t;
    in data: data_t;
    out result: kern_return_t
);

// Generates:
// - Client: myservice_do_work(server, data, &result)
// - Server: myservice_server(mach_msg_header_t *, mach_msg_header_t *)
// - Type descriptors for data_t (de/serialization)

// Used by: ALL kernel-user interfaces (VM, task, thread, IPC, VM, etc.)
```

### 2.6 XPC (Higher-Level IPC)

```c
// XPC = structured messaging on Mach ports
// xpc_connection_t = bidirectional channel

// Message = xpc_object_t (dictionary, array, data, fd, uuid, etc.)
// Automatic serialization, type safety

// Connection types:
//   xpc_connection_create_mach_service("com.example.service", ...)
//   xpc_connection_create_endpoint(endpoint)

// Used by: ALL system daemons, launchd, sandbox communication
// Security: entitlements, code signing, sandbox profile
```

### 2.7 Synchronization Primitives

```c
// Semaphores (built on ports)
kern_return_t semaphore_create(task, semaphore_t *, policy, value);
kern_return_t semaphore_wait(semaphore_t);
kern_return_t semaphore_signal(semaphore_t);
kern_return_t semaphore_signal_all(semaphore_t);

// Lock Sets (port-based)
kern_return_t lock_set_create(task, lock_set_t *, count);
kern_return_t lock_acquire(lock_set, lock_id);
kern_return_t lock_release(lock_set, lock_id);

// Notifications (no-senders, port-deleted, port-destroyed)
```

---

## 3. Windows — LPC/ALPC

### 3.1 Evolution: LPC → ALPC

```
LPC (Local Procedure Call) — NT 3.1 (1993)
  • Port-based, synchronous request-reply
  • Used by: CSRSS (Win32 subsystem), LSAss, SMSS
  • Limitations: no async, no large messages, no security

ALPC (Advanced LPC) — Vista+ (2006)
  • Async, message-based, security descriptors
  • Completion lists, direct messaging
  • Used by: ALL modern system communication
```

### 3.2 ALPC Port Types

```c
// Port types (ALPC_PORT_TYPE)
#define ALPC_PORT_TYPE_MAIN         1  // Server port (listen)
#define ALPC_PORT_TYPE_WORKER       2  // Worker thread port
#define ALPC_PORT_TYPE_UNCONNECTED  3  // Client port (connect)

// Port object (ntoskrnl/alpc/alpctypes.h)
typedef struct _ALPC_PORT {
    struct _ALPC_PORT *ConnectedPort;  // Peer port
    struct _ALPC_COMMUNICATION_INFO *CommunicationInfo;
    LIST_ENTRY MessageQueue;           // Pending messages
    KSEMAPHORE Semaphore;              // Waiters
    struct _SECURITY_CLIENT_CONTEXT SecurityContext;
    // ... completion lists, message zones
} ALPC_PORT, *PALPC_PORT;
```

### 3.3 Message Structure

```c
// ALPC Message (variable header + optional body + attributes)
typedef struct _PORT_MESSAGE {
    union {
        struct {
            CSHORT DataLength;      // Body size
            CSHORT TotalLength;     // Header + body
        } s1;
        ULONG Length;
    } u1;
    union {
        struct {
            CSHORT Type;            // Message type
            CSHORT DataInfoOffset;  // Offset to data info
        } s2;
        ULONG ZeroInit;
    } u2;
    CLIENT_ID ClientId;             // Sender PID/TID
    ULONG MessageId;                // Sequence number
    ULONG_PTR ClientViewSize;       // Section view size
    // Optional: PORT_DATA_INFO, PORT_DATA_ENTRIES
} PORT_MESSAGE, *PPORT_MESSAGE;

// Attributes (attached to message):
//   ALPC_MESSAGE_VIEW_ATTRIBUTE      // Section view
//   ALPC_MESSAGE_CONTEXT_ATTRIBUTE   // Context
//   ALPC_MESSAGE_HANDLE_ATTRIBUTE    // Handle transfer
//   ALPC_MESSAGE_SECURITY_ATTRIBUTE  // Security QOS
```

### 3.4 ALPC Operations

```c
// Server: Create port
NtAlpcCreatePort(&port, &objAttr, &portAttr);

// Server: Wait for message
NtAlpcReceiveWaitReplyPort(port, &msg, NULL, NULL, NULL, NULL, &msg, NULL, NULL);

// Client: Connect
NtAlpcConnectPort(&port, &portName, &objAttr, &portAttr, 
    &reqMsg, NULL, &connMsg, NULL, NULL, NULL);

// Async: Completion Lists
NtAlpcCreateCompletionList(port, &attr, &completionList);
// Bind thread to completion list
NtAlpcRegisterCompletionListThread(port, completionList);
```

### 3.5 Section Views (Large Data)

```c
// Section = shared memory / mapped file
// ALPC_MESSAGE_VIEW_ATTRIBUTE transfers section view

// 1. Create section
NtCreateSection(&section, SECTION_ALL_ACCESS, NULL, &maxSize, 
    PAGE_READWRITE, SEC_COMMIT, NULL);

// 2. Create view attribute
ALPC_MESSAGE_VIEW_ATTR viewAttr = {
    .Flags = ALPC_MVIEW_SECURE,
    .SectionHandle = section,
    .ViewBase = 0,
    .ViewSize = size
};

// 3. Send with attribute
NtAlpcSendWaitReplyPort(port, 0, &msg, &viewAttr, NULL, &reply, NULL, NULL);
```

### 3.6 Synchronization

```c
// Kernel objects (signaled/non-signaled)
// Wait functions: NtWaitForSingleObject, NtWaitForMultipleObjects

// Event: manual/auto reset
NtCreateEvent(&event, EVENT_ALL_ACCESS, NULL, NotificationEvent, FALSE);

// Mutex: recursive, ownership
NtCreateMutant(&mutex, MUTANT_ALL_ACCESS, NULL, FALSE);

// Semaphore: count
NtCreateSemaphore(&sem, SEMAPHORE_ALL_ACCESS, NULL, 0, max);

// Timer: one-shot/periodic
NtCreateTimer(&timer, TIMER_ALL_ACCESS, NULL, SynchronizationTimer);

// SRW Lock (Vista+) — user-mode, fast
InitializeSRWLock(&srw);
AcquireSRWLockExclusive(&srw);
ReleaseSRWLockExclusive(&srw);

// Condition Variable (Vista+)
InitializeConditionVariable(&cv);
SleepConditionVariableSRW(&cv, &srw, INFINITE, 0);
```

---

## 4. Linux — File Descriptors + Netlink + io_uring

### 4.1 Traditional IPC

```c
// Pipes (unidirectional)
pipe(int pipefd[2]);           // Anonymous
mkfifo(path, mode);            // Named (FIFO)

// Unix Domain Sockets (bidirectional, datagram/stream)
socket(AF_UNIX, SOCK_STREAM, 0);  // Stream (TCP-like)
socket(AF_UNIX, SOCK_DGRAM, 0);   // Datagram (UDP-like)
// Supports: SCM_RIGHTS (fd passing), SCM_CREDENTIALS

// System V IPC (legacy)
msgget(), msgsnd(), msgrcv();   // Message queues
shmget(), shmat(), shmdt();     // Shared memory
semget(), semop();              // Semaphores

// POSIX MQ (mqueue)
mq_open(), mq_send(), mq_receive();

// Eventfd (lightweight notification)
eventfd(0, EFD_CLOEXEC | EFD_NONBLOCK);

// Signal (limited, async)
signal(), sigaction(), kill();
```

### 4.2 Netlink (Kernel ↔ Userspace)

```c
// Netlink = socket-based, structured, multicast
socket(AF_NETLINK, SOCK_RAW, NETLINK_KOBJECT_UEVENT);  // uevents
socket(AF_NETLINK, SOCK_RAW, NETLINK_ROUTE);          // Network config
socket(AF_NETLINK, SOCK_RAW, NETLINK_GENERIC);        // Generic (extensible)

// Message header
struct nlmsghdr {
    __u32 nlmsg_len;      // Length including header
    __u16 nlmsg_type;     // Message type
    __u16 nlmsg_flags;    // NLM_F_REQUEST, NLM_F_ACK, NLM_F_DUMP
    __u32 nlmsg_seq;      // Sequence
    __u32 nlmsg_pid;      // Sender PID
};

// Used by: iproute2 (ip), systemd, udev, firewalld, CNI plugins
// Extensible: register new NETLINK_GENERIC family
```

### 4.3 D-Bus (System/Session Bus)

```c
// D-Bus = message bus, daemon-mediated
// libdbus / sd-bus (systemd) / GDBus (GLib)

// Message: method call, reply, signal, error
// Type system: basic (int, string) + containers (array, dict, variant)
// Introspection: XML interface description

// System bus: privileged daemons (NetworkManager, polkit, logind)
// Session bus: per-user desktop apps

// Performance: daemon bottleneck, serialization overhead
// Alternatives: kdbus (abandoned), binder (Android), vsock (VM)
```

### 4.4 binder (Android / Linux)

```c
// binder = high-performance IPC (Android origin)
// Merged into Linux 5.10+ (CONFIG_ANDROID_BINDER)

// Kernel driver: /dev/binder
// Thread pool in kernel (binder_thread)
// Transaction = synchronous call with reply
// Objects: strong/weak references, death notifications

// Used by: Android (all IPC), Chrome OS, some embedded
// NOT used by: standard Linux desktop/server
```

### 4.5 io_uring (Async I/O + IPC) — 5.1+

```c
// io_uring = ring buffer for syscalls (poll-less)
// Can replace: epoll, aio, D-Bus, netlink, vsock

// Setup
io_uring_queue_init(entries, &ring, 0);

// Submission Queue Entry (SQE)
struct io_uring_sqe {
    __u8 opcode;        // IORING_OP_*
    __u8 flags;         // IOURING_FSQE_*
    __u16 ioprio;
    __s32 fd;
    __u64 off;
    __u64 addr;
    __u32 len;
    __u32 opcode_flags;
    __u64 user_data;    // User context
    // ...
};

// Opcodes for IPC:
//   IORING_OP_SENDMSG, IORING_OP_RECVMSG (sockets)
//   IORING_OP_SEND, IORING_OP_RECV
//   IORING_OP_SPLICE, IORING_OP_TEE (zero-copy)
//   IORING_OP_URING_CMD (passthrough)

// Completion Queue Entry (CQE)
struct io_uring_cqe {
    __u64 user_data;
    __s32 res;          // Result (bytes, error)
    __u32 flags;        // IORING_CQE_F_*
};

// Performance: 1M+ IOPS, sub-µs latency, zero syscalls for completion
// Used by: ScyllaDB, Redis, NGINX, PostgreSQL, SPDK
```

### 4.6 Synchronization (Futex-Based)

```c
// futex = Fast Userspace Mutex
// Kernel only involved on contention

// Wait
futex(&uaddr, FUTEX_WAIT, val, timeout, uaddr2, val3);

// Wake
futex(&uaddr, FUTEX_WAKE, count, timeout, uaddr2, val3);

// Advanced:
//   FUTEX_WAIT_BITSET, FUTEX_WAKE_BITSET (bitmask)
//   FUTEX_CMP_REQUEUE (requeue to another futex)
//   FUTEX_WAIT_REQUEUE_PI (priority inheritance)
//   FUTEX_LOCK_PI (PI mutex)

// pthreads built on futex:
//   pthread_mutex_t → futex (PI for PTHREAD_PRIO_INHERIT)
//   pthread_cond_t → futex (wait queue)
//   pthread_rwlock_t → futex + seqcount
//   pthread_barrier_t → futex

// seqlock / RCU (read-mostly, kernel)
```

---

## 5. Direct Comparison: Message Passing

| Aspect | XNU (Mach) | Windows (ALPC) | Linux (io_uring + sockets) |
|--------|------------|----------------|----------------------------|
| **Paradigm** | Capability ports | Object ports | File descriptors + rings |
| **Message Copy** | Copy (small), OOL (large) | Copy, Section views | Copy, splice/tee (zero-copy) |
| **Rights Transfer** | Explicit (COPY/MOVE) | Handle transfer attr | SCM_RIGHTS (fd passing) |
| **Async** | Port sets + notifications | Completion lists | io_uring (SQE/CQE) |
| **Service Discovery** | Bootstrap + launchd | RPC endpoint mapper | D-Bus, systemd, netlink |
| **Security** | Port rights + sandbox | Security descriptors + ACL | uid/gid + capabilities + SELinux |
| **Kernel-User Boundary** | mach_msg trap | NtAlpc* syscalls | io_uring (ring) + syscalls |
| **Userspace Driver IPC** | DriverKit (XPC) | UMDF (ALPC) | VFIO + io_uring |

---

## 6. Synchronization Comparison

| Primitive | XNU | Windows | Linux |
|-----------|-----|---------|-------|
| **Mutex** | lock_set (port-based) | Mutex / SRW Lock | pthread_mutex (futex PI) |
| **Semaphore** | semaphore_t (port) | Semaphore | sem_t (futex) |
| **Event** | N/A (use semaphore) | Event (manual/auto) | eventfd + futex |
| **Condition Var** | N/A | Condition Variable | pthread_cond (futex) |
| **RW Lock** | N/A | SRW Lock (shared/excl) | pthread_rwlock (futex) |
| **Barrier** | N/A | N/A (custom) | pthread_barrier (futex) |
| **Spinlock** | hw_lock (kernel only) | KSPIN_LOCK | raw_spinlock, arch_spinlock |
| **RCU** | N/A | N/A | RCU (read-copy-update) |
| **Seqcount** | N/A | N/A | seqcount (lockless readers) |

---

## 7. Performance Characteristics

| Metric | XNU | Windows | Linux |
|--------|-----|---------|-------|
| **Message Latency (local)** | ~1-2 µs | ~2-5 µs | ~0.5-1 µs (io_uring) |
| **Context Switch** | ~1-2 µs | ~1-3 µs | ~0.5-1 µs |
| **fd/port Passing** | Port rights (fast) | Handle transfer (moderate) | SCM_RIGHTS (fast) |
| **Zero-Copy** | OOL + vm_map | Section views | splice/tee/io_uring |
| **Multicast** | Port sets | Completion lists | Netlink multicast / io_uring |
| **Scalability** | Moderate (port locks) | Good (per-port queues) | Excellent (per-CPU rings) |
| **Kernel Overhead** | Moderate | High (object manager) | Low (io_uring = no syscall) |

---

## 8. Why Each Behaves This Way

### XNU: "Capability Security + Structured Data"
- **Mach ports = capabilities** — unforgeable, fine-grained delegation
- **MIG** = type-safe RPC, no manual serialization bugs
- **XPC** = structured data (dict/array) + fd passing + security
- **Port sets** = scalable multiplexing (launchd handles 1000s of services)
- **Weakness**: Complexity, no stable KPI, port leaks = resource leaks

### Windows: "Object Model + Enterprise Integration"
- **ALPC** = secure, auditable, integrates with Windows security (ACLs, tokens)
- **Section views** = large data transfer without copy
- **Completion lists** = high-throughput async (IIS, SQL Server)
- **RPC/COM** built on ALPC = enterprise standard
- **Weakness**: Heavy, complex, LPC legacy, no stable kernel ABI

### Linux: "Composable Primitives + Performance"
- **File descriptors** = universal namespace (everything is a file)
- **io_uring** = revolutionary: async, zero-copy, poll-less, userspace-driven
- **Netlink** = kernel↔user structured config (network, cgroups, thermal)
- **Futex** = userspace fast path, kernel only on contention
- **Weakness**: Fragmentation (D-Bus vs binder vs vsock), no unified high-level IPC

---

## 9. Where Each Breaks

| Scenario | XNU Breaks | Windows Breaks | Linux Breaks |
|----------|------------|----------------|--------------|
| **Millions of connections** | Port table limits | Handle table, non-paged pool | Excellent (io_uring, epoll) |
| **Cross-VM IPC** | vmnet (limited) | Hyper-V sockets, vsock | vsock, virtio-vsock |
| **GPU IPC** | Metal + IOSurface | WDDM shared handles | dma-buf, DRM syncobj |
| **Sandboxed IPC** | XPC + entitlements | AppContainer + ALPC | D-Bus + Flatpak portals |
| **Kernel-User Streaming** | Limited | Kernel streaming | io_uring + fixed buffers |
| **Deterministic Latency** | Timer coalescing | DPC latency | io_uring + isolated CPUs |
| **Formal Verification** | No | Some (SDV) | seL4 (separate), Kani, KLEE |

---

## Cross-References

| Topic | Document |
|-------|----------|
| XNU IPC Fundamentals | `../../macos-architecture/ipc/01-mach-ipc-fundamentals.md` |
| XNU Kernel Messages | `../../macos-architecture/ipc/02-kernel-messages.md` |
| XNU Ports | `../../macos-architecture/ipc/03-ipc-ports.md` |
| XNU XPC | `../../macos-architecture/ipc/04-xpc-distributed.md` |
| XNU Scheduler (IPC wakeups) | `../../macos-architecture/scheduling/01-scheduler-primitives.md` |

---

*Sources: XNU `osfmk/ipc/`; Windows Internals Part 1 (ALPC chapter); Linux `ipc/`, `io_uring/`, `net/netlink/`, `kernel/binder/`*
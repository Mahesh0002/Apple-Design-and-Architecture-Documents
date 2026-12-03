# Mach IPC Fundamentals — Deep Dive

> **Source**: XNU `osfmk/ipc/` · [Kernel Programming Guide - IPC](https://developer.apple.com/library/archive/documentation/Darwin/Conceptual/KernelProgramming/ipc/ipc.html) · `osfmk/ipc/ipc_kmsg.c` · `osfmk/ipc/ipc_port.c`

---

## 1. IPC Philosophy: Capabilities via Ports

> From [Kernel Programming Guide - Ports](https://developer.apple.com/library/archive/documentation/Darwin/Conceptual/KernelProgramming/Mach/Mach.html):
> > "Ports are secure, simplex communication channels, accessible only via send and receive capabilities (known as port rights). ... Having a right to an object is to have a capability to access or manipulate that object."

**Key Insight**: Unlike Unix file descriptors (global namespace), Mach ports are **capabilities** — unforgeable references passed explicitly via IPC.

---

## 2. Core Abstractions

| Abstraction | Description |
|-------------|-------------|
| **Port** | Simplex communication channel endpoint |
| **Port Right** | Capability: SEND, RECEIVE, SEND-ONCE |
| **Port Set** | Group of receive rights — wait on multiple ports |
| **Message** | Typed data + port rights (copy/move) |
| **MIG** | Mach Interface Generator — compiles .defs → RPC stubs |

---

## 3. Port Rights (from `ipc_port.c`)

```c
// Port right types
#define MACH_PORT_RIGHT_SEND        0  // Send capability
#define MACH_PORT_RIGHT_RECEIVE     1  // Receive capability (unique)
#define MACH_PORT_RIGHT_SEND_ONCE   2  // Single-use send
#define MACH_PORT_RIGHT_PORT_SET    3  // Port set membership
#define MACH_PORT_RIGHT_DEAD_NAME   4  // Dead port placeholder

// Port right counts in ipc_port_t
struct ipc_port {
    ipc_object_t        ip_object;      // Base object
    natural_t           ip_srights;     // Send right count
    natural_t           ip_sorights;    // Send-once right count
    natural_t           ip_nsrequest;   // Notification requests
    // ... receiver, wait queue, messages
};
```

**Right Transfer Semantics**:
| Operation | Send Right | Receive Right | Send-Once Right |
|-----------|------------|---------------|-----------------|
| `mach_msg` (send) | **Copy** (count++) | **Move** (count=0) | **Move** (consumed) |
| `mach_msg` (receive) | — | — | Created for reply |
| `mach_port_move_member` | — | — | — |

---

## 4. Message Structure (from `ipc_kmsg.c`)

### 4.1 Kernel Message (`ipc_kmsg_t`)

```c
// osfmk/ipc/ipc_kmsg.c — Kernel message layout

// In kernel, complex messages have simpler representation:
//
// <header>
// <desc-count>
// <descriptors> * desc-count
// <body>
//
// Descriptors are mach_msg_kdescriptor_t (16 bytes)

#define KERNEL_DESC_SIZE        sizeof(mach_msg_kdescriptor_t)  // 16
#define USER_DESC_SIZE_MIN      sizeof(mach_msg_type_descriptor_t) // 12
#define USER_DESC_SIZE_MAX      KERNEL_DESC_SIZE

// Message types
#define IKM_TYPE_ALL_INLINED    0  // Small message: header + body inline
#define IKM_TYPE_UDATA_OOL      1  // User data out-of-line
#define IKM_TYPE_KDATA_OOL      2  // Kernel data out-of-line
```

### 4.2 Message Header

```c
// mach/message.h
typedef struct {
    mach_msg_bits_t     msgh_bits;      // Flags + descriptor count
    mach_msg_size_t     msgh_size;      // Total size
    mach_port_t         msgh_remote_port; // Destination port
    mach_port_t         msgh_local_port;  // Reply port
    mach_msg_id_t       msgh_id;        // Message ID (subsystem + routine)
} mach_msg_header_t;

// Complex message adds:
typedef struct {
    mach_msg_header_t   header;
    mach_msg_body_t     body;           // Descriptor count
} mach_msg_kbase_t;
```

### 4.3 Descriptors (Port Rights + OOL Data)

```c
// mach/msg_type.h — Descriptor types
#define MACH_MSG_PORT_DESCRIPTOR        0  // Port right
#define MACH_MSG_OOL_DESCRIPTOR         1  // Out-of-line memory
#define MACH_MSG_OOL_PORTS_DESCRIPTOR   2  // Array of port rights
#define MACH_MSG_OOL_VOLATILE_DESCRIPTOR 3 // Volatile OOL (discardable)
#define MACH_MSG_GUARDED_PORT_DESCRIPTOR 4 // Guarded port (guard + right)

// Port descriptor
typedef struct {
    mach_port_t         name;           // Port name in sender's space
    mach_msg_type_name_t disposition;   // COPY / MOVE / MAKE_SEND
    mach_msg_type_t     type;           // PORT_DESCRIPTOR
} mach_msg_port_descriptor_t;

// OOL descriptor
typedef struct {
    void                *address;       // Address (user) or NULL (kernel)
    boolean_t           deallocate;     // Deallocate on send
    mach_msg_type_t     type;           // OOL_DESCRIPTOR
    mach_msg_size_t     size;           // Size in bytes
    mach_port_t         copy;           // Copy strategy
} mach_msg_ool_descriptor_t;
```

---

## 5. Message Send/Receive Flow

### 5.1 Send (`mach_msg` trap)

```c
// User calls mach_msg(&msg, MACH_SEND_MSG, send_size, 0, MACH_PORT_NULL, 0, MACH_PORT_NULL)

// Kernel path (simplified):
kern_return_t mach_msg_send(mach_msg_header_t *msg)
{
    // 1. Lookup destination port (send right)
    ipc_port_t dest_port = ipc_port_translate_send(space, msg->msgh_remote_port);

    // 2. Validate message (descriptors, size)
    // 3. Expand user descriptors → kernel descriptors
    // 4. Allocate kmsg (ipc_kmsg_alloc)
    // 5. Copy message data to kmsg
    // 6. Enqueue to port's message queue (ipc_mqueue_send)
    // 7. If receiver waiting: wakeup thread (thread_go)
    // 8. Return KERN_SUCCESS
}
```

### 5.2 Receive (`mach_msg` trap)

```c
kern_return_t mach_msg_receive(mach_msg_header_t *msg, mach_msg_size_t rcv_size,
    mach_port_name_t rcv_name, mach_msg_timeout_t timeout)
{
    // 1. Lookup receive right (port set or single port)
    // 2. Wait on port's wait queue (ipc_mqueue_receive)
    // 3. Dequeue message (ipc_kmsg_dequeue)
    // 4. Contract kernel descriptors → user descriptors
    // 5. Copy message data to user buffer
    // 6. Return KERN_SUCCESS
}
```

---

## 6. Port Sets (Wait on Multiple Ports)

```c
// Create port set
mach_port_t port_set;
mach_port_allocate(mach_task_self(), MACH_PORT_RIGHT_PORT_SET, &port_set);

// Add receive rights to set
mach_port_move_member(mach_task_self(), port1, port_set);
mach_port_move_member(mach_task_self(), port2, port_set);

// Receive from set
mach_msg(&msg, MACH_RCV_MSG, 0, sizeof(msg), port_set, 0, MACH_PORT_NULL);
// Returns which port in msg->msgh_remote_port
```

---

## 7. MIG — Mach Interface Generator

### 7.1 `.defs` File Example

```c
// myservice.defs
subsystem myservice 1000;

routine myservice_do_work(
    server: myservice_t;
    in data: data_t;
    out result: kern_return_t
);
```

### 7.2 Generated Code

```c
// MIG generates:
// 1. Client stub: myservice_do_work()
// 2. Server demux: myservice_server()
// 3. Type descriptors for data_t

// Client calls:
kern_return_t kr = myservice_do_work(server_port, data, &result);

// Server implements:
kern_return_t myservice_do_work(myservice_t server, data_t data, kern_return_t *result)
{
    // Actual implementation
    *result = do_the_work(data);
    return KERN_SUCCESS;
}
```

---

## 8. Special Ports & Bootstrap

```c
// Task special ports (always available)
mach_port_t task_self = mach_task_self();        // Task control port
mach_port_t thread_self = mach_thread_self();    // Thread control port
mach_port_t reply_port = mach_reply_port();      // Auto-reply port

// Bootstrap port (service discovery)
mach_port_t bootstrap_port;
task_get_bootstrap_port(mach_task_self(), &bootstrap_port);

// Service registration (launchd)
bootstrap_register(bootstrap_port, "com.example.myservice", service_port);

// Service lookup
mach_port_t service_port;
bootstrap_look_up(bootstrap_port, "com.example.myservice", &service_port);
```

---

## 9. Synchronization Primitives (Built on IPC)

| Primitive | Implementation |
|-----------|----------------|
| **Semaphore** | Port with counter; wait = receive, signal = send |
| **Lock Set** | Port set + lock protocol |
| **Notification** | No-senders, port-deleted, port-destroyed |
| **RPC** | Request + reply port (MIG) |

---

## 10. Kernel IPC Statistics

```c
// From ipc_kmsg.c
SCALABLE_COUNTER_DEFINE(ipc_kmsg_alloc_count);
SCALABLE_COUNTER_DEFINE(ipc_kmsg_free_count);
SCALABLE_COUNTER_DEFINE(ipc_kmsg_copy_count);

// From ipc_port.c
SCALABLE_COUNTER_DEFINE(ipc_port_alloc_count);
SCALABLE_COUNTER_DEFINE(ipc_port_dealloc_count);
```

---

## 11. Why This IPC Design Is Efficient

| Feature | Efficiency Gain |
|---------|-----------------|
| **Capabilities (port rights)** | No global namespace lookup; unforgeable |
| **Copy-on-send / Move-on-receive** | Zero-copy for large data (OOL) |
| **Port sets** | Single `mach_msg` waits on N ports |
| **MIG generated stubs** | Type-safe, no manual marshaling |
| **Kernel message caching** | `ipc_kmsg` zone with per-CPU magazines |
| **Async dequeue** | Non-blocking receive for servers |
| **Voucher propagation** | QoS/context flows with messages |

---

## Cross-References

| Topic | Document |
|-------|----------|
| Kernel Messages | `ipc/02-kernel-messages.md` |
| IPC Ports | `ipc/03-ipc-ports.md` |
| XPC / Distributed | `ipc/04-xpc-distributed.md` |
| Scheduler (IPC wakeups) | `scheduling/01-scheduler-primitives.md` |
| Thread Groups | `scheduling/03-thread-groups-qos.md` |

---

*Source: XNU `osfmk/ipc/ipc_kmsg.c`, `ipc_port.c`, `ipc_mqueue.c`, Kernel Programming Guide*
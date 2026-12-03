# Driver Model Comparison: macOS (IOKit) vs Windows (WDM/KMDF/UMDF) vs Linux

> **Deep Comparative Analysis** — Driver architecture, frameworks, power management, hot-plug, security, and development experience.

---

## 1. Driver Architecture Overview

| Aspect | XNU (IOKit) | Windows (WDM/KMDF/UMDF) | Linux |
|--------|-------------|-------------------------|-------|
| **Language** | C++ (restricted subset) | C (WDM/KMDF), C++ (UMDF v2) | C (kernel), Rust (experimental) |
| **Framework** | IOKit (single, unified) | WDM → KMDF → UMDF (evolution) | kobject + bus_type + subsystems |
| **Model** | Object-oriented (nub + driver) | Layered (function/filter/bus) | bus_type + probe + callbacks |
| **Matching** | Property-based (plist) | INF + hardware IDs | Device Tree + ACPI + modalias |
| **Power Mgmt** | Built-in (IOPM) | WDM PoFx / KMDF idle | Runtime PM + system sleep |
| **Hot-Plug** | Registry + matching | PnP Manager + KMDF | uevent + kobject + udev |
| **Userspace Drivers** | DriverKit (XPC, full framework) | UMDF (ALPC, COM-like) | VFIO, UIO, vfio-pci, vfio-iommu |
| **Signing** | Apple Developer ID + Notarization | WHQL / EV Cert / Attestation | Module signing (optional, distro) |
| **Stable ABI** | None (Kernel Programming Interfaces) | Stable (WDF, WDM DDI) | None (in-tree), DKMS (out-of-tree) |

---

## 2. macOS (IOKit) — C++ Object-Oriented

### 2.1 Class Hierarchy

```
OSObject (root, refcounted)
  │
  ├─ OSMetaClassBase (runtime type info)
  ├─ OSString, OSData, OSArray, OSDictionary, OSSet, OSSymbol
  │
  └─ IOService (base for ALL drivers/nubs)
        │
        ├─ IOResources (platform resources: CPU, memory, NVRAM)
        │
        ├─ IONub (bus controllers — match children)
        │    ├─ IOPCIBridge (PCIe root complex)
        │    ├─ IOUSBHostController (USB)
        │    ├─ IOI2CController (I2C)
        │    ├─ IOSPIController (SPI)
        │    └─ IOThunderboltController
        │
        ├─ IODevice (leaf drivers — actual hardware)
        │    ├─ IOBlockStorageDevice (NVMe, SATA, SD)
        │    ├─ IONetworkController (WiFi, Ethernet, Bluetooth)
        │    ├─ IOGraphicsDevice (GPU, display)
        │    ├─ IOAudioDevice (codec, DSP)
        │    ├─ IOHIDDevice (keyboard, mouse, touch)
        │    └─ IOStorageDevice
        │
        └─ IOPlatformExpert (platform-specific)
             ├─ IOPlatformExpertDevice (Mac)
             └─ IOPlatformExpertDevice (iPhone/iPad)
```

### 2.2 Driver Lifecycle

```cpp
// Every driver overrides these virtual methods:

class MyDriver : public IOService {
    OSDeclareDefaultStructors(MyDriver)

public:
    // 1. PROBE — Matching phase (static + dynamic)
    virtual SInt32 probe(IOService *provider, SInt32 *score) override;
    //   - provider = parent nub (bus controller)
    //   - Return score: 0 = no match, higher = better match
    //   - Can read provider properties (device tree)

    // 2. START — Initialize hardware, publish services
    virtual bool start(IOService *provider) override;
    //   - Register client interfaces (newUserClient)
    //   - Enable interrupts, DMA
    //   - Register with power management

    // 3. STOP — Cleanup
    virtual void stop(IOService *provider) override;

    // 4. FREE — Final destruction
    virtual void free() override;

    // Power Management (required)
    virtual IOReturn setPowerState(unsigned long state, IOService *what) override;

    // User Client (userspace access)
    virtual IOReturn newUserClient(task_t owningTask, void *securityID,
                                   UInt32 type, IOUserClient **handler) override;
};
```

### 2.3 Property-Based Matching

```xml
<!-- Info.plist personality -->
<key>IOKitPersonalities</key>
<dict>
    <key>MyCustomDriver</key>
    <dict>
        <key>CFBundleIdentifier</key>
        <string>com.example.MyDriver</string>
        <key>IOClass</key>
        <string>MyCustomDriver</string>
        <key>IOProviderClass</key>
        <string>IOPCIDevice</string>
        <key>IOPCIPrimaryMatch</key>
        <string>0x12345678</string>
        <key>IOProbeScore</key>
        <integer>1000</integer>
        <key>Properties</key>
        <dict>
            <key>MyCustomProperty</key>
            <true/>
        </dict>
    </dict>
</dict>
```

**Matching Algorithm**:
1. Collect personalities matching `IOProviderClass`
2. Filter by properties (`IOPCIPrimaryMatch`, `IOPCIClassMatch`, etc.)
3. Sort by `IOProbeScore` (higher first)
4. Call `probe()` on candidates
5. Highest probe score wins → `start()`

### 2.4 Power Management (IOPM)

```cpp
// Power states defined in driver
static IOPMPowerState powerStates[] = {
    // State 0: Off
    { 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0 },
    // State 1: Idle (low power)
    { 1, kIOPMDeviceUsable, kIOPMPowerOn, kIOPMPowerOn, 0, 0, 0, 0, 0, 0, 0, 0 },
    // State 2: Active
    { 2, kIOPMDeviceUsable, kIOPMPowerOn, kIOPMPowerOn, 0, 0, 0, 0, 0, 0, 0, 0 },
};

// Register with PM root domain
pm_power_state_register(this, powerStates, 3, this);

// Idle timer
registerIdleSleepHandler(this, 
    (IOIdleSleepHandler)&MyDriver::idleHandler, 1000);  // 1 second

// System sleep/wake
virtual IOReturn systemWillSleep(IOService *);
virtual IOReturn systemDidWake(IOService *);
```

### 2.5 User Client (Userspace Access)

```cpp
// Kernel: IOUserClient subclass
class MyUserClient : public IOUserClient {
public:
    virtual IOReturn clientClose() override;
    
    virtual IOReturn externalMethod(uint32_t selector,
                                    IOExternalMethodArguments *args,
                                    IOExternalMethodDispatch *dispatch,
                                    OSObject *target, void *reference) override;
};

// Dispatch table
static const IOExternalMethodDispatch sMethods[] = {
    // selector, function, scalar_in, scalar_out, struct_in, struct_out
    { 0, (IOExternalMethodAction)&MyUserClient::method0, 0, 0, 0, 0 },
    { 1, (IOExternalMethodAction)&MyUserClient::method1, 2, 1, 0, 0 },
};

// Userspace:
// IOConnectCallScalarMethod(conn, selector, input, inputCnt, output, outputCnt)
// IOConnectCallStructMethod(...)
// IOConnectMapMemory(...)
// IOConnectSetNotificationPort(...)
```

### 2.6 DriverKit (macOS 10.15+) — User-Space Drivers

```swift
// DriverKit = full driver framework in USERSPACE
// No kernel panic on bug; standard debugging (lldb, Instruments)

import DriverKit

class MyDriver: IOService {
    override func start(provider: IOService) -> Bool {
        // Match, probe, start in user space
        return super.start(provider: provider)
    }
    
    // Hardware access via IOMemoryMap, IODMACommand
    // Interrupts via IOInterruptEventSource
    // Matching via IORegistryEntry matching
}

// Advantages:
// ✅ No kernel crash on bug
// ✅ Swift/Objective-C
// ✅ Sandboxed
// ✅ Standard debugging
// ✅ Can use system frameworks
```

---

## 3. Windows — WDM/KMDF/UMDF Evolution

### 3.1 Driver Model Evolution

```
WDM (Windows Driver Model) — NT 4.0 (1996)
  • IRP-based, manual everything
  • Complex, error-prone, boilerplate

KMDF (Kernel-Mode Driver Framework) — Vista (2006) / WDF 1.0
  • Framework handles PnP, Power, I/O queues
  • Object-oriented (C), callbacks
  • Versioned (1.0, 1.1, 1.5, 1.7, 1.9, 1.11, 1.13, 1.15, 1.17, 1.19, 1.21)

UMDF (User-Mode Driver Framework) — Vista (2006) / UMDF 1.x
  • COM-like, hosted in reflector process
  • UMDF 2.0 (Win 8.1): non-COM, C++, better performance
  • UMDF 2.3+ (Win 10): default for new drivers

WDM still required for: boot drivers, filter drivers, some bus drivers
```

### 3.2 WDM — IRP-Based

```c
// DriverEntry
NTSTATUS DriverEntry(PDRIVER_OBJECT DriverObject, PUNICODE_STRING RegistryPath) {
    DriverObject->DriverUnload = MyUnload;
    DriverObject->MajorFunction[IRP_MJ_CREATE] = MyCreate;
    DriverObject->MajorFunction[IRP_MJ_CLOSE] = MyClose;
    DriverObject->MajorFunction[IRP_MJ_READ] = MyRead;
    DriverObject->MajorFunction[IRP_MJ_WRITE] = MyWrite;
    DriverObject->MajorFunction[IRP_MJ_DEVICE_CONTROL] = MyIoctl;
    DriverObject->MajorFunction[IRP_MJ_PNP] = MyPnp;
    DriverObject->MajorFunction[IRP_MJ_POWER] = MyPower;
    // ...
    return STATUS_SUCCESS;
}

// PnP IRP handling (complex state machine)
NTSTATUS MyPnp(PDEVICE_OBJECT DeviceObject, PIRP Irp) {
    PIO_STACK_LOCATION stack = IoGetCurrentIrpStackLocation(Irp);
    switch (stack->MinorFunction) {
        case IRP_MN_START_DEVICE:     // Allocate resources, enable interrupts
        case IRP_MN_STOP_DEVICE:      // Disable, free resources
        case IRP_MN_REMOVE_DEVICE:    // Delete device object
        case IRP_MN_QUERY_RESOURCE_REQUIREMENTS:
        case IRP_MN_FILTER_RESOURCE_REQUIREMENTS:
        case IRP_MN_QUERY_CAPABILITIES:
        case IRP_MN_SURPRISE_REMOVAL:
        // ...
    }
}

// Power IRP
NTSTATUS MyPower(PDEVICE_OBJECT DeviceObject, PIRP Irp) {
    // System power (S0-S5) + Device power (D0-D3)
    // PoFx (Power Framework) for modern idle management
}
```

### 3.3 KMDF — Framework-Based

```c
// DriverEntry → WdfDriverCreate
NTSTATUS DriverEntry(PDRIVER_OBJECT DriverObject, PUNICODE_STRING RegistryPath) {
    WDF_DRIVER_CONFIG config;
    WDF_DRIVER_CONFIG_INIT(&config, MyDeviceAdd);
    return WdfDriverCreate(DriverObject, RegistryPath, WDF_NO_OBJECT_ATTRIBUTES, &config, WDF_NO_HANDLE);
}

// Device Add (PnP callback)
NTSTATUS MyDeviceAdd(WDFDRIVER Driver, PWDFDEVICE_INIT DeviceInit) {
    WDF_OBJECT_ATTRIBUTES attrs;
    WDF_OBJECT_ATTRIBUTES_INIT_CONTEXT_TYPE(&attrs, DEVICE_CONTEXT);
    
    WDFDEVICE device;
    WdfDeviceCreate(&DeviceInit, &attrs, &device);
    
    // Configure I/O queues
    WDF_IO_QUEUE_CONFIG qConfig;
    WDF_IO_QUEUE_CONFIG_INIT_DEFAULT_QUEUE(&qConfig, WdfIoQueueDispatchParallel);
    qConfig.EvtIoDeviceControl = MyIoctl;
    qConfig.EvtIoRead = MyRead;
    qConfig.EvtIoWrite = MyWrite;
    WdfIoQueueCreate(device, &qConfig, WDF_NO_OBJECT_ATTRIBUTES, NULL);
    
    // PnP/Power callbacks
    WdfDeviceInitSetPnpPowerEventCallbacks(DeviceInit, &pnpPowerCallbacks);
    
    return STATUS_SUCCESS;
}

// PnP/Power callbacks (simplified)
EVT_WDF_DEVICE_PREPARE_HARDWARE MyPrepareHardware;
EVT_WDF_DEVICE_RELEASE_HARDWARE MyReleaseHardware;
EVT_WDF_DEVICE_D0_ENTRY MyD0Entry;
EVT_WDF_DEVICE_D0_EXIT MyD0Exit;
```

### 3.4 UMDF — User-Mode

```cpp
// UMDF 2.x — C++, ATL-free
class MyDevice : public CUnknown, public IPnpCallbackHardware, 
                 public IPnpCallback, public IPowerCallback {
public:
    // IPnpCallbackHardware
    HRESULT OnPrepareHardware(IWDFDevice *device, IWDFDeviceResources *resources);
    HRESULT OnReleaseHardware(IWDFDevice *device, IWDFDeviceResources *resources);
    
    // IPnpCallback
    HRESULT OnD0Entry(IWDFDevice *device, WDF_POWER_DEVICE_STATE previousState);
    HRESULT OnD0Exit(IWDFDevice *device, WDF_POWER_DEVICE_STATE targetState);
    
    // IFileCallback
    HRESULT OnRead(IWDFFile *file, IWDFIoRequest *request);
    HRESULT OnWrite(IWDFFile *file, IWDFIoRequest *request);
    HRESULT OnDeviceIoControl(IWDFFile *file, IWDFIoRequest *request);
};

// Hosted in reflector process (WUDFHost.exe)
// Communicates via ALPC with kernel reflector
// No direct hardware access — uses kernel reflector for I/O
```

### 3.5 INF Files (Installation)

```ini
; MyDriver.inf
[Version]
Signature="$WINDOWS NT$"
Class=System
Provider=%MFG%
DriverVer=01/01/2024,1.0.0.0

[Manufacturer]
%MFG%=DeviceList,NTamd64

[DeviceList.NTamd64]
%DEVICE_DESC%=MyDevice_Install, PCI\VEN_1234&DEV_5678

[MyDevice_Install.NT]
CopyFiles=MyDriver_CopyFiles
AddReg=MyDriver_AddReg

[MyDevice_Install.NT.HW]
AddReg=MyDevice_HW_AddReg

[MyDriver_CopyFiles]
MyDriver.sys

[MyDriver_AddReg]
HKR,,DeviceClass,0x00010000,System
HKR,,DeviceInterfaceGUIDS,0x00010000,{GUID}

[DestinationDirs]
MyDriver_CopyFiles=12  ; drivers directory
```

### 3.6 Power Management (PoFx)

```c
// Power Framework (PoFx) — modern idle management
// Component-based, autonomous transitions

PO_FX_COMPONENT_V1 component = {
    .Id = 0,
    .IdleStateCount = 2,
    .IdleStates = {
        { .TransitionLatency = 100, .ResidencyRequirement = 1000, .NominalPower = 50 },  // Idle
        { .TransitionLatency = 1000, .ResidencyRequirement = 10000, .NominalPower = 5 }  // Deep idle
    },
    .Type = PoFxComponentTypeActive,  // or Idle
};

PoFxRegisterDevice(device, &pofxParams, &handle);
PoFxActivateComponent(handle, 0, 0);
PoFxIdleComponent(handle, 0, 0);
```

---

## 4. Linux — kobject + bus_type + Subsystems

### 4.1 Driver Model Core

```c
// struct device_driver — per-driver
struct device_driver {
    const char *name;
    struct bus_type *bus;
    struct module *owner;
    const char *mod_name;
    bool suppress_bind_attrs;
    const struct of_device_id *of_match_table;  // Device Tree
    const struct acpi_device_id *acpi_match_table;
    int (*probe) (struct device *dev);
    int (*remove) (struct device *dev);
    void (*shutdown) (struct device *dev);
    int (*suspend) (struct device *dev, pm_message_t state);
    int (*resume) (struct device *dev);
    // ...
};

// struct device — per-device instance
struct device {
    struct device *parent;
    struct device_private *p;
    struct kobject kobj;
    const char *init_name;
    struct device_type *type;
    struct bus_type *bus;
    struct device_driver *driver;
    void *platform_data;
    void *driver_data;
    // ... power, dma, links
};

// Registration
int driver_register(struct device_driver *drv);
void driver_unregister(struct device_driver *drv);
```

### 4.2 Bus Types

```c
// Each bus type defines matching + probing
struct bus_type {
    const char *name;
    struct bus_attribute *bus_attrs;
    struct device_attribute *dev_attrs;
    struct driver_attribute *drv_attrs;
    int (*match) (struct device *dev, struct device_driver *drv);
    int (*uevent) (struct device *dev, struct kobj_uevent_env *env);
    int (*probe) (struct device *dev);
    int (*remove) (struct device *dev);
    void (*shutdown) (struct device *dev);
    // ... PM callbacks
    const struct dev_pm_ops *pm;
    const char **dma_mask_names;
};

// Standard buses: PCI, USB, I2C, SPI, Platform, ACPI, AMBA, etc.
```

### 4.3 PCI Driver Example

```c
// PCI driver (drivers/pci/pci-driver.c)
static const struct pci_device_id my_pci_ids[] = {
    { PCI_DEVICE(0x1234, 0x5678) },
    { 0 }
};
MODULE_DEVICE_TABLE(pci, my_pci_ids);

static int my_probe(struct pci_dev *pdev, const struct pci_device_id *ent) {
    // 1. Enable device
    pci_enable_device(pdev);
    
    // 2. Request regions (BARs)
    pci_request_regions(pdev, "my_driver");
    
    // 3. Map BARs
    void __iomem *bar0 = pci_ioremap_bar(pdev, 0);
    
    // 4. Set DMA mask
    pci_set_dma_mask(pdev, DMA_BIT_MASK(64));
    pci_set_consistent_dma_mask(pdev, DMA_BIT_MASK(64));
    
    // 5. Enable MSI/MSI-X
    pci_alloc_irq_vectors(pdev, 1, 4, PCI_IRQ_MSI | PCI_IRQ_MSIX);
    
    // 6. Allocate driver data
    struct my_dev *dev = devm_kzalloc(&pdev->dev, sizeof(*dev), GFP_KERNEL);
    pci_set_drvdata(pdev, dev);
    
    // 7. Request IRQ
    request_irq(pdev->irq, my_isr, IRQF_SHARED, "my_driver", dev);
    
    return 0;
}

static void my_remove(struct pci_dev *pdev) {
    struct my_dev *dev = pci_get_drvdata(pdev);
    free_irq(pdev->irq, dev);
    pci_release_regions(pdev);
    pci_disable_device(pdev);
}

static struct pci_driver my_driver = {
    .name = "my_driver",
    .id_table = my_pci_ids,
    .probe = my_probe,
    .remove = my_remove,
    .driver = {
        .pm = &my_pm_ops,
    },
};

module_pci_driver(my_driver);
```

### 4.4 Platform Driver (Device Tree / ACPI)

```c
// Platform driver (non-discoverable buses)
static const struct of_device_id my_of_match[] = {
    { .compatible = "vendor,my-device" },
    { }
};
MODULE_DEVICE_TABLE(of, my_of_match);

static const struct acpi_device_id my_acpi_match[] = {
    { "VND0001", 0 },
    { }
};
MODULE_DEVICE_TABLE(acpi, my_acpi_match);

static int my_platform_probe(struct platform_device *pdev) {
    struct device *dev = &pdev->dev;
    struct resource *res;
    
    // Get memory resource
    res = platform_get_resource(pdev, IORESOURCE_MEM, 0);
    void __iomem *base = devm_ioremap_resource(dev, res);
    
    // Get IRQ
    int irq = platform_get_irq(pdev, 0);
    devm_request_irq(dev, irq, my_isr, 0, "my_driver", dev);
    
    // DMA
    dma_set_mask(dev, DMA_BIT_MASK(64));
    
    return 0;
}

static struct platform_driver my_driver = {
    .probe = my_platform_probe,
    .remove_new = my_remove,
    .driver = {
        .name = "my_driver",
        .of_match_table = my_of_match,
        .acpi_match_table = my_acpi_match,
        .pm = &my_pm_ops,
    },
};

module_platform_driver(my_driver);
```

### 4.5 Runtime Power Management

```c
// Runtime PM — autonomous suspend/resume
// Device must call pm_runtime_enable()

static int my_runtime_suspend(struct device *dev) {
    // Disable interrupts, save context, power down
    return 0;
}

static int my_runtime_resume(struct device *dev) {
    // Power up, restore context, enable interrupts
    return 0;
}

static int my_runtime_idle(struct device *dev) {
    // Return 0 to allow autosuspend
    return 0;
}

static const struct dev_pm_ops my_pm_ops = {
    .runtime_suspend = my_runtime_suspend,
    .runtime_resume = my_runtime_resume,
    .runtime_idle = my_runtime_idle,
    .suspend = my_suspend,      // System sleep
    .resume = my_resume,
    .freeze = my_freeze,        // Hibernate
    .thaw = my_thaw,
    .poweroff = my_poweroff,
    .restore = my_restore,
};
```

### 4.6 Userspace Drivers (VFIO/UIO)

```c
// VFIO (Virtual Function I/O) — safe userspace device access
// /dev/vfio/vfio → group → device

// 1. Open group
int group_fd = open("/dev/vfio/12", O_RDWR);

// 2. Get device
struct vfio_group_status group_status = { .argsz = sizeof(group_status) };
ioctl(group_fd, VFIO_GROUP_GET_STATUS, &group_status);

int device_fd = ioctl(group_fd, VFIO_GROUP_GET_DEVICE_FD, "0000:01:00.0");

// 3. Map BARs
struct vfio_device_info dev_info = { .argsz = sizeof(dev_info) };
ioctl(device_fd, VFIO_DEVICE_GET_INFO, &dev_info);

struct vfio_region_info reg_info = { .argsz = sizeof(reg_info), .index = 0 };
ioctl(device_fd, VFIO_DEVICE_GET_REGION_INFO, &reg_info);
void *bar0 = mmap(NULL, reg_info.size, PROT_READ|PROT_WRITE, MAP_SHARED, device_fd, reg_info.offset);

// 4. Interrupts (eventfd)
struct vfio_irq_info irq_info = { .argsz = sizeof(irq_info), .index = VFIO_PCI_MSI_IRQ_INDEX };
ioctl(device_fd, VFIO_DEVICE_GET_IRQ_INFO, &irq_info);

int irq_fd = eventfd(0, EFD_CLOEXEC);
struct vfio_irq_set irq_set = {
    .argsz = sizeof(irq_set), .index = VFIO_PCI_MSI_IRQ_INDEX,
    .flags = VFIO_IRQ_SET_DATA_EVENTFD | VFIO_IRQ_SET_ACTION_TRIGGER,
    .count = 1, .data = &irq_fd
};
ioctl(device_fd, VFIO_DEVICE_SET_IRQS, &irq_set);

// 5. DMA (IOMMU)
struct vfio_iommu_type1_dma_map dma_map = { ... };
ioctl(container_fd, VFIO_IOMMU_MAP_DMA, &dma_map);
```

---

## 5. Hot-Plug Comparison

| Aspect | XNU (IOKit) | Windows (PnP) | Linux |
|--------|-------------|---------------|-------|
| **Mechanism** | Registry matching + nub | PnP Manager + PDO/FDO | uevent + kobject + udev |
| **Bus Driver** | Nub (IONub) | Bus driver (FDO) | bus_type (PCI, USB, etc.) |
| **Child Enumeration** | Nub calls `registerService()` | Bus driver reports PDO | Bus driver calls `device_add()` |
| **Matching** | Property-based (plist) | INF hardware IDs | Device Tree / ACPI / modalias |
| **Userspace Notification** | IOKit notifications | WM_DEVICECHANGE | uevent → udev → systemd |
| **Authorization** | Sandbox + entitlements | Device Installation Policy | udev rules + polkit |
| **Surprise Removal** | `kIOMessageServiceIsTerminated` | IRP_MN_SURPRISE_REMOVAL | `device_del()` + uevent |

---

## 6. Power Management Comparison

| Feature | IOKit (IOPM) | Windows (PoFx/KMDF) | Linux (Runtime PM) |
|---------|--------------|---------------------|---------------------|
| **Model** | State machine (0=off, 1=idle, 2=on) | Component-based (PoFx) | Autosuspend + callbacks |
| **Idle Detection** | Driver registers idle handler | PoFx component states | `pm_runtime_idle()` callback |
| **Latency/Residency** | Fixed per-state | Per-component configurable | Per-device configurable |
| **System Sleep** | `systemWillSleep`/`DidWake` | S0ix/S3/S4 + D0-D3 | `.suspend`/`.resume` + `.freeze`/`.thaw` |
| **Wakeup** | Interrupt → power up | Wake-capable interrupts | `wakeup_source` + IRQ |
| **Integration** | CLPC (firmware hints) | PPM (OS-controlled) | CPUIdle + cpuidle governors |

---

## 7. Why Each Behaves This Way

### IOKit: "C++ Abstraction + Hardware Integration"
- **Single unified framework** — no version fragmentation (WDM/KMDF/UMDF)
- **Property matching** — declarative, no probe ordering hacks
- **Power built-in** — every driver gets PM for free
- **DriverKit** — unique: full userspace driver framework
- **Weakness**: No stable KPI, C++ in kernel (rare), Apple-only

### Windows: "Evolution + Enterprise Stability"
- **Three generations** (WDM→KMDF→UMDF) = backward compatibility
- **INF + signing** = enterprise deployment, attestation
- **WDF versioning** = stable DDI per version
- **UMDF** = safety for complex protocols (USB, Bluetooth)
- **Weakness**: Complexity, multiple models, heavy

### Linux: "Subsystem-Based + In-Tree"
- **Bus-specific subsystems** (PCI, USB, I2C, etc.) = optimized per-bus
- **In-tree drivers** = no DKMS hell, kernel updates fix drivers
- **Device Tree/ACPI** = hardware description, not code
- **VFIO** = best userspace driver story (DPDK, QEMU, GPU passthrough)
- **Weakness**: No stable ABI, fragmentation (out-of-tree), no unified PM framework

---

## 8. Where Each Breaks

| Scenario | IOKit Breaks | Windows Breaks | Linux Breaks |
|----------|--------------|----------------|--------------|
| **Proprietary driver** | No stable KPI; rebuild per OS | WHQL cost, EV cert, attestation | DKMS fragile, taints kernel |
| **Rapid hardware enablement** | Apple-only hardware | Slow (WHQL, partner) | Best (in-tree, device tree) |
| **Complex protocol (Bluetooth)** | IOKit Bluetooth stack | UMDF (good) | BlueZ (userspace, complex) |
| **GPU compute** | Metal only (closed) | WDDM + DX/DXR (best) | DRM/KMD + Mesa (open) |
| **FPGA/Accelerator** | Limited | Good (WDF, DXGK) | Excellent (VFIO, DRM, XRT) |
| **Boot-critical (NVMe)** | IOKit storage stack | Storport + miniport | blk-mq + nvme (fastest) |
| **Security certification** | Apple controls | Common Criteria, FIPS | Varies (distro-dependent) |
| **Driver debugging** | Kernel panic on bug | Kernel debugger (KD) | kgdb, kdump, ftrace |

---

## Cross-References

| Topic | Document |
|-------|----------|
| IOKit Architecture | `../../macos-architecture/iokit/01-iokit-architecture.md` |
| IOKit Power Management | `../../macos-architecture/iokit/02-power-management.md` |
| XNU CLPC | `../../macos-architecture/power/02-clpc-performance-control.md` |
| Linux Kernel Modules | Linux `Documentation/driver-api/` |

---

*Sources: XNU `osfmk/iokit/`, `iokit/`; Windows Internals Part 2 (I/O System); Linux `drivers/base/`, `include/linux/device.h`, `Documentation/driver-api/`*
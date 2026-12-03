# IOKit Driver Framework — Deep Dive

> **Source**: XNU `osfmk/iokit/` · `iokit/` · `libkern/` · [Kernel Programming Guide - Drivers](https://developer.apple.com/library/archive/documentation/Darwin/Conceptual/KernelProgramming/drivers/drivers.html)

---

## 1. Why C++ in Kernel?

IOKit is **unique** — it uses a **restricted C++ subset** in the kernel:
- No exceptions, no RTTI, no STL
- Virtual functions, inheritance, templates (limited)
- Reference counting (`OSObject` → `IOService`)

**Benefits**: 
- **Driver model** — consistent, reusable classes
- **Matching** — property-based, not hardcoded
- **Power management** — built into class hierarchy
- **Hot-plug** — dynamic device discovery

---

## 2. Core Class Hierarchy

```
OSObject (root)
  │
  ├─ OSMetaClassBase (metaclass)
  ├─ OSString, OSData, OSArray, OSDictionary, OSSet (containers)
  ├─ OSSymbol (string interning)
  │
  └─ IOService (base for all drivers/nubs)
        │
        ├─ IOResources (platform resources)
        ├─ IONub (bus controllers: PCIe, USB, I2C, SPI, Thunderbolt)
        │    │
        │    ├─ IOPPCIBridge (PCIe)
        │    ├─ IOUSBHostController (USB)
        │    ├─ IOI2CController (I2C)
        │    └─ IOSPIController (SPI)
        │
        ├─ IODevice (leaf drivers)
        │    │
        │    ├─ IOBlockStorageDevice (SSD, NVMe)
        │    ├─ IONetworkController (WiFi, Ethernet)
        │    ├─ IOGraphicsDevice (GPU)
        │    ├─ IOAudioDevice
        │    ├─ IOHIDDevice (input)
        │    └─ IOStorageDevice
        │
        └─ IOPlatformExpert (platform-specific)
             │
             ├─ IOPlatformExpertDevice (Mac)
             └─ IOPlatformExpertDevice (iPhone/iPad)
```

---

## 3. Device Matching (Property-Based)

### 3.1 Personality Dictionaries (Info.plist)

```xml
<!-- Driver Info.plist -->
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

### 3.2 Matching Algorithm

```c
// IOKit matching (simplified)
// 1. Collect all personalities matching IOProviderClass
// 2. Filter by property match (IOPCIPrimaryMatch, etc.)
// 3. Score by IOProbeScore (higher = better match)
// 4. Call probe() on candidates
// 5. Highest probe score wins → start()

// Probe returns score (0 = no match, higher = better)
virtual SInt32 probe(IOService *provider, SInt32 *score);
```

---

## 4. Driver Lifecycle

```cpp
// IOService methods (override in driver)

class MyDriver : public IOService {
    OSDeclareDefaultStructors(MyDriver)

public:
    // 1. Probe — called during matching
    virtual SInt32 probe(IOService *provider, SInt32 *score) override;

    // 2. Start — initialize hardware, register services
    virtual bool start(IOService *provider) override;

    // 3. Stop — cleanup, unregister
    virtual void stop(IOService *provider) override;

    // 4. Free — final cleanup
    virtual void free() override;

    // Power management
    virtual IOReturn setPowerState(unsigned long powerStateOrdinal,
                                   IOService *whatDevice) override;

    // Client connection (user-space)
    virtual IOReturn newUserClient(task_t owningTask, void *securityID,
                                   UInt32 type, IOUserClient **handler) override;
};
```

---

## 5. Registry & Device Tree

```
IORegistry (like Linux sysfs)
├── IOResources
│   ├── cpu
│   ├── memory
│   └── nvram
├── IOPlatformExpertDevice
│   ├── ACPI
│   ├── SMC
│   └── PMGR
├── PCIe@0
│   ├── AppleT8103PCIeController
│   │   ├── NVMe@0
│   │   │   └── AppleNVMeController
│   │   │       └── APPLE SSD AP0512M
│   │   └── GPU@1
│   │       └── AGXG13G
├── USB@0
│   ├── AppleT8103USBXHCI
│   │   ├── Keyboard
│   │   └── Trackpad
├── I2C@0
│   ├── AppleT8103I2CController
│   │   ├── ALS (ambient light)
│   │   └── Battery
└── SPI@0
    ├── AppleT8103SPIController
    │   └── Touchpad
```

**Explore with**: `ioreg -l`, `kextstat`, `kmutil showloaded`

---

## 6. User-Space Driver Access (IOUserClient)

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
    // selector, func, scalar_in, scalar_out, struct_in, struct_out
    { 0, (IOExternalMethodAction)&MyUserClient::method0, 0, 0, 0, 0 },
    { 1, (IOExternalMethodAction)&MyUserClient::method1, 2, 1, 0, 0 },
};

// User-space (IOKit framework):
// IOConnectCallScalarMethod(conn, selector, input, inputCnt, output, outputCnt)
```

---

## 7. Power Management (IOPM)

### 7.1 Power State Definitions

```cpp
// In driver's Info.plist or code
static IOPMPowerState sPowerStates[] = {
    // State 0: Off
    { 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0 },
    // State 1: Idle (low power)
    { 1, kIOPMDeviceUsable, kIOPMPowerOn, kIOPMPowerOn, 0, 0, 0, 0, 0, 0, 0, 0 },
    // State 2: Active
    { 2, kIOPMDeviceUsable, kIOPMPowerOn, kIOPMPowerOn, 0, 0, 0, 0, 0, 0, 0, 0 },
};

// Register with PM
pm_power_state_register(this, sPowerStates, 3, this);
```

### 7.2 Power Transitions

```cpp
// Called by IOPMrootDomain
IOReturn MyDriver::setPowerState(unsigned long state, IOService *what)
{
    switch (state) {
        case 0: // Off
            // Save context, power down hardware
            break;
        case 1: // Idle
            // Reduce clocks, gate unused blocks
            break;
        case 2: // Active
            // Full performance
            break;
    }
    return kIOReturnSuccess;
}

// Driver requests idle timer
registerIdleSleepHandler(this, 
    (IOIdleSleepHandler)&MyDriver::idleHandler, 
    1000); // 1 second
```

---

## 8. Interrupts & DMA

### 8.1 Interrupt Controller (MSI/MSI-X)

```cpp
// Modern Apple Silicon uses MSI/MSI-X (message signaled interrupts)
// No shared IRQ lines — each device gets dedicated interrupt

// In driver:
IOReturn MyDriver::initInterrupts()
{
    // Get interrupt controller from provider (PCIe nub)
    IOInterruptController *controller = OSDynamicCast(IOInterruptController, provider);
    
    // Allocate MSI interrupt source
    OSNumber *msiNumber = OSDynamicCast(OSNumber, provider->getProperty("MSI-Interrupt"));
    if (msiNumber) {
        interruptSource = controller->createInterruptSource(msiNumber->unsigned32BitValue());
    }
    
    // Register handler
    interruptSource->setHandler(&MyDriver::interruptHandler, this);
    interruptSource->enable();
    return kIOReturnSuccess;
}
```

### 8.2 DMA Mapping (IOMMU / SMMU)

```cpp
// Apple Silicon: SMMU (System MMU) for DMA isolation
// Driver uses IODMACommand

IODMACommand *dmaCmd = IODMACommand::withSpecification(
    kIODMACommandOutputHost,  // Direction
    64,                         // Max segment size
    16,                         // Max segments
    PAGE_SIZE,                  // Alignment
    0,                          // Flags
    NULL);                      // Mapper

// Map buffer for DMA
IOReturn kr = dmaCmd->prepare(buffer, length, 
    (IODMACommand::Completion)&MyDriver::dmaComplete, this);

if (kr == kIOReturnSuccess) {
    // Get physical addresses for device
    IODMACommand::Segment32 seg;
    dmaCmd->gen32IOVMSegments(&seg, &numSegs);
    // Program device with seg.address, seg.length
}
```

---

## 9. Kernel Extensions (kexts) → DriverKit

### 9.1 Legacy kexts (in-kernel)

```bash
# Load kext
kextload /Library/Extensions/MyDriver.kext

# Info.plist keys
<key>OSBundleRequired</key><string>Root</string>
<key>IOKitPersonalities</key>...
```

### 9.2 DriverKit (macOS 10.15+) — User-Space Drivers

```swift
// DriverKit — runs in user space, no kernel panic risk
import DriverKit

class MyDriver: IOService {
    override func start(provider: IOService) -> Bool {
        // Match, probe, start in user space
        return super.start(provider: provider)
    }
    
    // Hardware access via IOMemoryMap, IODMACommand
    // Interrupts via IOInterruptEventSource
}
```

**DriverKit advantages**:
- No kernel crash on driver bug
- Standard debugging (lldb, Instruments)
- Swift/Objective-C
- Sandboxed

---

## 10. Why IOKit Design Is Efficient

| Feature | Efficiency Gain |
|---------|-----------------|
| **Property-based matching** | No probe ordering hacks; declarative |
| **Class hierarchy** | Code reuse; consistent power management |
| **Reference counting** | No memory leaks; automatic cleanup |
| **User-client separation** | Policy/mechanism separation |
| **DriverKit** | Safer, debuggable, sandboxed |
| **SMMU/IOMMU** | DMA isolation; security |
| **MSI/MSI-X** | No IRQ sharing; scalable |
| **Power states in class** | Automatic idle/wake handling |
| **Registry** | Single source of truth for device tree |

---

## Cross-References

| Topic | Document |
|-------|----------|
| IOKit Power Management | `iokit/02-power-management.md` |
| Interrupts/DMA | `iokit/03-interrupts-dma.md` |
| CLPC / Firmware | `power/02-clpc-performance-control.md` |
| Scheduler (driver threads) | `scheduling/01-scheduler-primitives.md` |
| Thread Groups | `scheduling/03-thread-groups-qos.md` |

---

*Source: XNU `osfmk/iokit/`, `iokit/`, `libkern/`, Kernel Programming Guide*
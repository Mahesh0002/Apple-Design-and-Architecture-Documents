# Security Architecture Comparison: macOS vs Windows vs Linux

> **Deep Comparative Analysis** — Mandatory access control, code signing, sandboxing, hardware security, exploit mitigations, and threat models.

---

## 1. Security Architecture Overview

| Aspect | macOS | Windows | Linux |
|--------|-------|---------|-------|
| **MAC Framework** | Seatbelt (sandbox) + AMFI | Mandatory Integrity Control (MIC) + AppContainer | LSM (SELinux, AppArmor, Smack, TOMOYO) |
| **Code Signing** | AMFI (mandatory, per-page) | WHQL / Authenticode (driver), AppContainer | Module signing (optional), fsverity, IMA |
| **Sandboxing** | App Sandbox + Hardened Runtime | AppContainer + Win32k lockdown | Namespaces + seccomp + Landlock |
| **Hardware Security** | Secure Enclave (SEP) + T2/M-series | TPM 2.0 + VBS/HVCI + Pluton | TPM 2.0, HSM, SEV/SME, TXT |
| **Exploit Mitigations** | PAC, SPTM, ASLR, W^X | CET, CFG, ACG, HVCI, VBS | KPTI, KASLR, SMEP/SMAP, CET, CFI |
| **Kernel Integrity** | AMFI + KPP (Kernel Patch Protection) | PatchGuard + HVCI + VBS | Module signing, lockdown, KPTI |
| **User Auth** | Touch ID / Face ID + Secure Enclave | Windows Hello + TPM + VBS | PAM + FIDO2 + TPM |
| **Encryption** | FileVault (APFS native) | BitLocker (volume) | LUKS2 (dm-crypt), fscrypt, eCryptfs |

---

## 2. macOS — AMFI + Seatbelt + Secure Enclave

### 2.1 AMFI (Apple Mobile File Integrity)

```c
// AMFI = Mandatory code signing enforcement
// Hooks into: vnode_execve(), vnode_mmap(), memory_region_create()

// security/amfi/amfi.c
int amfi_verify_code_signature(vnode_t vp, struct proc *p) {
    // 1. Check LC_CODE_SIGNATURE exists
    // 2. Validate CMS signature (Apple CA chain)
    // 3. Verify Code Directory hashes (per-page SHA-256)
    // 4. Check entitlements (platform binary, get-task-allow, etc.)
    // 5. Apply code signing flags: CS_SIGNED, CS_VALID, CS_HARD, CS_KILL
    // 6. Hardened runtime: additional restrictions
}

// Trust Cache = pre-verified CDHash → signature mapping
// Avoids full CMS verification for system binaries
// Kernel trust cache in __LINKEDIT of kernelcache
```

### 2.2 Code Signing Architecture

```
Mach-O Binary:
┌─────────────────────────────────────────────────────────────────┐
│ Mach-O Header                                                     │
│ Load Commands                                                     │
│   ├── LC_CODE_SIGNATURE  ──→ Code Signature Blob                 │
│   │     ├── Superblob                                           │
│   │     ├── Code Directory (hashes per page)                    │
│   │     ├── Requirements (entitlements, designated req)         │
│   │     ├── Entitlements (plist)                                │
│   │     └── CMS Signature (signed by Apple CA)                  │
│   └── LC_DYLD_INFO (rebasing/binding)                           │
│                                                                   │
│ Segments:                                                         │
│   __TEXT (rx) ──→ Signed, immutable (AMFI enforces W^X)         │
│   __DATA (rw) ──→ Copy-on-write, signed                         │
│   __LINKEDIT ──→ Contains signature, symbols                     │
└─────────────────────────────────────────────────────────────────┘
```

### 2.3 Hardened Runtime (macOS 10.14+)

```xml
<!-- Entitlements enabling hardened runtime -->
<key>com.apple.security.cs.hardened-runtime</key><true/>

<!-- Restrictions enforced by AMFI:
- No unsigned code (JIT, plugins, dylibs)
- No writable + executable memory (W^X enforced in pmap)
- No task_for_pid / thread_for_pid (debugging)
- No DYLD_INSERT_LIBRARIES
- Library validation (only Apple-signed or same-team)
- No memory mapping with PROT_WRITE | PROT_EXEC
- No dyld environment variables
- No fork() without entitlement
-->
```

### 2.4 Pointer Authentication (PAC) / ptrauth

```c
// ARM64 hardware PAC (Apple Silicon M1/M2/M3/M4)
// PAC = cryptographic signature in top bits of pointer

#include <ptrauth.h>

// Sign pointer
void *signed_ptr = ptrauth_sign_unauthenticated(raw_ptr, 
    ptrauth_key_asia, 0);  // Instruction address key

// Authenticate pointer
void *raw_ptr = ptrauth_authenticate(signed_ptr,
    ptrauth_key_asia, 0);

// Keys (per-process, derived from Secure Enclave):
//   ptrauth_key_asia  — Instruction addresses (code)
//   ptrauth_key_asda  — Data addresses (stack, heap)
//   ptrauth_key_asia  — Generic data

// JOP/ROP mitigation:
// Without PAC: attacker controls register → arbitrary jump
// With PAC: register must have valid PAC → forged pointer fails auth

// Kernel uses PAC for:
// - Function pointers (return addresses, vtables)
// - Kernel stack canaries
// - Kext function pointers
// - IPC port pointers
```

### 2.5 SPTM (Secure Page Table Monitor)

```c
// Hardware page table isolation (ARM64)
// SPTM = Secure world monitors page table updates
// Prevents kernel from mapping RWX pages

enum sptm_frame_type_t {
    SPTM_UNTYPED = 0,
    XNU_DEFAULT = 1,              // Normal kernel/user
    XNU_ROZONE = 2,               // Read-only zone (kernel text)
    XNU_KERNEL_RESTRICTED = 3,    // Restricted kernel data
};

// pmap_enter() checks SPTM:
bool pmap_will_retype(pmap_t pmap, vm_map_address_t vaddr, 
    ppnum_t pn, vm_prot_t prot, unsigned int options,
    pmap_mapping_type_t mapping_type);

// If mapping_type == XNU_ROZONE and prot includes WRITE → REJECT
// If mapping_type == XNU_KERNEL_RESTRICTED and prot includes EXEC → REJECT
```

### 2.6 Seatbelt (App Sandbox)

```c
// Sandbox profile = Scheme (SBPL) compiled to bytecode
// Enforced by: kernel (sandbox_check) + userspace (sandboxd)

// Example profile (simplified):
(version 1)
(deny default)
(allow file-read* (regex #"/usr/lib/.*"))
(allow file-read* (home))
(allow network-outbound)
(deny network-inbound)
(allow mach-lookup (global-name "com.apple.coreservices.launchservicesd"))

// Checks in kernel:
// - sandbox_check() for each operation
// - MACF (Mandatory Access Control Framework) hooks
// - Vnode, proc, socket, mach, sysctl labels

// Container: ~/Library/Containers/com.app.bundle/
//   - Data/ (Documents, Library)
//   - tmp/ (cleared on reboot)
```

### 2.7 Secure Enclave (SEP / T2 / M-series)

```
Secure Enclave = Separate CPU (ARM Cortex-A7/A53) + own OS (sepOS)
┌─────────────────────────────────────────────────────────────────┐
│                    SECURE ENCLAVE                                │
├─────────────────────────────────────────────────────────────────┤
│  • AES Engine (hardware)                                        │
│  • Key Manager (UID/GID keys, derived keys)                     │
│  • Random Number Generator (TRNG)                               │
│  • Secure Boot (Root of Trust)                                  │
│  • Biometric Processing (Touch ID / Face ID)                    │
│  • Secure Storage (Keychain, passcode)                          │
│  • Anti-Replay Counter (monotonic)                              │
│  • Time Services (secure timestamp)                             │
└─────────────────────────────────────────────────────────────────┘

Communication: Mailbox + Shared Memory (AP ↔ SEP)
OS: sepOS (microkernel, signed by Apple)
```

### 2.8 FileVault (APFS Native Encryption)

```c
// Per-volume or per-file encryption
// Key hierarchy:
Volume Key (wrapped by KEK)
    │
    ├── File Key (per file)
    │     └── Extent Key (per extent, derived)
    │
    └── Metadata Key (fs_tree, extents, etc.)

// KEK derived from:
//   - User password (PBKDF2, 100k+ iterations)
//   - Hardware UID (Secure Enclave) — tied to device
//   - Recovery key (escrowed to Apple/iCloud)

// Unlock: User password → KEK → Volume Key → decrypt metadata → mount
// Hardware acceleration: AES-XTS in CPU + Secure Enclave key wrapping
```

---

## 3. Windows — MIC + AppContainer + VBS/HVCI

### 3.1 Mandatory Integrity Control (MIC)

```c
// Integrity Levels (IL) — labels on processes + objects
// Process can only write to objects with IL <= process IL

// Levels (low → high):
#define SECURITY_MANDATORY_UNTRUSTED_RID     0x00000000  // Untrusted (IE Protected Mode)
#define SECURITY_MANDATORY_LOW_RID           0x00001000  // Low (IE Protected Mode)
#define SECURITY_MANDATORY_MEDIUM_RID        0x00002000  // Medium (standard user)
#define SECURITY_MANDATORY_MEDIUM_PLUS_RID   0x00002800  // Medium+ (UAC elevated)
#define SECURITY_MANDATORY_HIGH_RID          0x00003000  // High (Admin, elevated)
#define SECURITY_MANDATORY_SYSTEM_RID        0x00004000  // System
#define SECURITY_MANDATORY_PROTECTED_PROCESS_RID 0x00005000 // Protected Process (PPL)

// Token IL checked on:
// - File/registry access (write requires IL >= object IL)
// - Process creation (child IL <= parent IL)
// - IPC (ALPC, COM)
// - Window messages (UIPI)
```

### 3.2 AppContainer (Windows 8+)

```c
// Strong sandbox for Store apps / Edge / isolated processes
// Capabilities = explicit permissions (like entitlements)

// Capabilities (from package manifest):
<Capabilities>
    <Capability Name="internetClient" />
    <Capability Name="internetClientServer" />
    <Capability Name="privateNetworkClientServer" />
    <Capability Name="picturesLibrary" />
    <Capability Name="videosLibrary" />
    <Capability Name="musicLibrary" />
    <Capability Name="documentsLibrary" />
    <Capability Name="removableStorage" />
    <Capability Name="microphone" />
    <Capability Name="webcam" />
    <Capability Name="location" />
    <DeviceCapability Name="bluetooth" />
    <DeviceCapability Name="usb" />  <!-- restricted -->
</Capabilities>

// Enforcement:
// - ACL on filesystem (AppContainer SID + capability SIDs)
// - Firewall rules (per-capability)
// - Network isolation (loopback blocked by default)
// - Registry virtualization
// - Win32k lockdown (limited syscalls)
```

### 3.3 VBS (Virtualization-Based Security) + HVCI

```c
// VBS = Hyper-V isolates secure memory region (VTL1)
// Normal OS = VTL0, Secure World = VTL1

// HVCI (Hypervisor-Protected Code Integrity):
// - All kernel code pages validated by hypervisor before mapping
// - No RWX pages in kernel (hypervisor enforces)
// - Unsigned drivers blocked (even with test signing)
// - Kernel CET (shadow stacks) enforced by hypervisor

// VBS Features:
// - Credential Guard (LSASS in VTL1)
// - Kernel DMA Protection (IOMMU)
// - System Guard Secure Launch (measured boot)
// - Memory encryption (SEV-SNP on AMD)
// - VTL1: LSASS, Code Integrity, Key Protection

// Requirements:
// - CPU: SLAT (EPT/NPT), VT-x/AMD-V
// - Memory: 4GB+ (8GB recommended)
// - Windows 10 Enterprise/Education/Pro (not Home)
```

### 3.4 PatchGuard (Kernel Patch Protection)

```c
// x64 only — prevents kernel patching
// Periodic checks (timer DPC) for:
// - IDT/GDT/IDTR/GDTR modifications
// - MSR modifications (SYSCALL, etc.)
// - Kernel code section modifications
// - Critical structure modifications (KPCR, KPRCB, etc.)

// If violation detected: KeBugCheckEx(CRITICAL_STRUCTURE_CORRUPTION)
// Bypasses: DKOM (direct kernel object manipulation) — but detected eventually
```

### 3.4 Control Flow Guard (CFG) + CET

```c
// CFG (Control Flow Guard) — indirect call validation
// Compiler inserts __guard_check_icall_fptr before indirect calls
// Bitmap of valid call targets (compiled in)
// Kernel: CFG + kCFG (kernel mode)

// CET (Control-flow Enforcement Technology) — Intel Tiger Lake+
// Shadow Stack (CET-SS):
//   - Separate stack for return addresses
//   - Hardware enforces match on RET
//   - Supervisor Shadow Stack (kernel)

// Indirect Branch Tracking (CET-IBT):
//   - ENDBRANCH instruction required at indirect jump targets
//   - Missing ENDBRANCH → #CP exception
```

### 3.5 Windows Hello + TPM

```c
// Windows Hello = Biometric/PIN auth → Key derivation
// TPM 2.0 = Hardware key storage + attestation

// Key hierarchy:
// User gesture (face/fingerprint/PIN)
//     │
//     ▼
// TPM: Auth value → Key Authorization
//     │
//     ▼
// TPM: Sign/Decrypt with RSA/ECC key
//     │
//     ▼
// Derived key → DPAPI-NG → Credential encryption

// Credential Guard: LSASS in VTL1 → NTLM/Kerberos secrets isolated
```

---

## 4. Linux — LSM + seccomp + Lockdown

### 4.1 LSM (Linux Security Modules)

```c
// LSM = Hook framework for MAC
// Major implementations:

// SELinux (NSA) — Type Enforcement (TE)
//   - Every object has type (httpd_t, user_home_t)
//   - Every process has domain (unconfined_t, httpd_t)
//   - Policy: allow domain type:class { perms }
//   - MLS/MCS (Multi-Level Security / Multi-Category Security)
//   - Used by: RHEL, Fedora, Android

// AppArmor (Canonical) — Path-based
//   - Profiles per executable path
//   - Path globbing (/** r, /home/** rw)
//   - Simpler than SELinux
//   - Used by: Ubuntu, SUSE, openSUSE

// Smack (Simplified MAC) — Label-based
//   - Labels on processes/files (_, *, ^, @, ?)
//   - Rules: subject object access
//   - Used by: Tizen, some embedded

// TOMOYO — Pathname-based learning mode
//   - Learning mode → policy generation
//   - Used by: some embedded
```

### 4.2 seccomp (Secure Computing Mode)

```c
// seccomp = Syscall filtering (per-thread)
// Modes:
//   SECCOMP_MODE_STRICT: only read/write/exit/sigreturn
//   SECCOMP_MODE_FILTER: BPF program filters syscalls

// BPF filter example (libseccomp):
scmp_filter_ctx ctx = seccomp_init(SCMP_ACT_KILL);  // Default deny
seccomp_rule_add(ctx, SCMP_ACT_ALLOW, SCMP_SYS(read), 0);
seccomp_rule_add(ctx, SCMP_ACT_ALLOW, SCMP_SYS(write), 0);
seccomp_rule_add(ctx, SCMP_ACT_ALLOW, SCMP_SYS(exit_group), 0);
seccomp_load(ctx);

// Used by: Chrome, Firefox, systemd, Docker, gVisor, Kata Containers
```

### 4.3 Landlock (Linux 5.13+)

```c
// Landlock = Unprivileged access control
// Unlike seccomp: filesystem + network, not just syscalls

// Ruleset creation:
int ruleset_fd = landlock_create_ruleset(LANDLOCK_SCOPE_FS, 0, 0);

// Add rule:
struct landlock_path_beneath_attr attr = {
    .allowed_access = LANDLOCK_ACCESS_FS_EXECUTE | LANDOCK_ACCESS_FS_READ_FILE,
    .parent_fd = open("/usr", O_PATH | O_CLOEXEC),
};
landlock_add_rule(ruleset_fd, LANDLOCK_RULE_PATH_BENEATH, &attr, 0);

// Enforce on current thread:
landlock_restrict_self(ruleset_fd, 0);

// Used by: untrusted code execution, plugin sandboxes
```

### 4.4 Kernel Hardening

```c
// Lockdown Mode (Linux 5.4+)
//   /sys/kernel/security/lockdown: none / integrity / confidentiality
//   - integrity: block module loading, kexec, raw I/O, /dev/mem
//   - confidentiality: + block tracing, perf, bpf, module params

// Kernel Page Table Isolation (KPTI) — Meltdown mitigation
//   - Separate kernel/user page tables
//   - PCID (Process Context ID) for performance

// KASLR (Kernel ASLR) — Randomize kernel base
//   - CONFIG_RANDOMIZE_BASE
//   - KPTI + KASLR = strong isolation

// SMEP/SMAP — User memory access prevention
//   - SMEP: kernel cannot execute user pages
//   - SMAP: kernel cannot access user pages (without explicit opt-in)

// CET (Control-flow Enforcement Technology) — Linux 5.10+
//   - Shadow stacks (x86_64)
//   - IBT (Indirect Branch Tracking)

// Hardened usercopy — Validate copy_to/from_user sizes
//   - CONFIG_HARDENED_USERCOPY
//   - Checks against object size (SLAB/SLUB)

// Refcount hardening — Saturate on overflow
//   - refcount_t (saturating atomic)
```

### 4.5 IMA/EVM (Integrity Measurement Architecture)

```c
// IMA = Measure files at access (hash → TPM PCR)
//   - Policy: which files to measure
//   - Appraisal: verify signature/hash before access

// EVM (Extended Verification Module) = Protect xattrs
//   - HMAC of security.xattr (SELinux label, IMA hash)
//   - Key in kernel (or TPM-sealed)

// fsverity = File content verification (Android 11+, Linux 5.4+)
//   - Merkle tree of file blocks
//   - Signature in fsverity xattr
//   - Used by: Android APK verification, rpm-ostree
```

### 4.6 Module Signing + Secure Boot

```c
// Module signing (CONFIG_MODULE_SIG)
//   - Sign modules with X.509 key
//   - Kernel verifies on load
//   - enforce: CONFIG_MODULE_SIG_FORCE

// Secure Boot (UEFI)
//   - shim → GRUB → Kernel (all signed)
//   - MOK (Machine Owner Key) for custom keys
//   - Kernel lockdown triggered by Secure Boot state

// IMA Appraisal + Secure Boot = Verified boot chain
```

---

## 5. Hardware Security Comparison

| Feature | macOS (Secure Enclave) | Windows (TPM 2.0 + VBS) | Linux (TPM 2.0 + HSM) |
|---------|------------------------|-------------------------|----------------------|
| **Root of Trust** | Secure Enclave (SEP) | TPM 2.0 + VBS | TPM 2.0 / HSM |
| **Key Storage** | SEP (UID/GID keys) | TPM NV / VTL1 | TPM NV / Kernel keyring |
| **Biometrics** | Touch ID / Face ID (SEP) | Windows Hello (TPM) | FIDO2 / PAM |
| **Disk Encryption** | FileVault (APFS native) | BitLocker (TPM) | LUKS2 (dm-crypt) |
| **Secure Boot** | Apple silicon (hardware) | UEFI Secure Boot + VBS | UEFI Secure Boot + shim |
| **Measured Boot** | Apple (hardware) | TPM PCR + VBS | TPM PCR + IMA |
| **Attestation** | DeviceCheck / App Attest | TPM Quote + VBS | TPM Quote + IMA |
| **Key Derivation** | SEP (hardware) | TPM KDF | TPM KDF / Kernel |
| **Anti-Replay** | SEP monotonic counter | TPM monotonic counter | TPM monotonic counter |

---

## 6. Exploit Mitigation Comparison

| Mitigation | macOS | Windows | Linux |
|------------|-------|---------|-------|
| **ASLR** | 48-bit (user), 52-bit (kernel) | 64-bit (user/kernel) | 48-bit (user), KASLR (kernel) |
| **W^X** | AMFI + pmap (hardware) | DEP + HVCI | NX + KPTI |
| **Stack Protection** | Stack canaries + PAC | /GS (cookies) + CET-SS | Stack canaries + CET-SS |
| **Heap Protection** | Guard pages, quarantine | LFH + Guard pages | SLUB hardening, guard pages |
| **CFI** | PAC (hardware) | CFG + CET-IBT | CFI (Clang) + CET-IBT |
| **Shadow Stacks** | PAC (return addr signing) | CET-SS (hardware) | CET-SS (hardware, 5.10+) |
| **KPTI** | No (hardware separate) | Yes (Meltdown) | Yes (Meltdown) |
| **SMEP/SMAP** | Hardware (ARM64) | Hardware (x86) | Hardware (x86) |
| **VBS/HVCI** | No (SEP separate) | Yes (Hyper-V) | No (KVM-based alternatives) |

---

## 7. Threat Model & Design Philosophy

| OS | Threat Model | Design Philosophy |
|----|--------------|-------------------|
| **macOS** | Malware, spyware, data theft, supply chain | **"Secure by Default"** — Code signing mandatory, sandbox default, hardware root of trust, privacy-first |
| **Windows** | Enterprise malware, ransomware, lateral movement, kernel exploits | **"Defense in Depth"** — Layers (MIC, AppContainer, VBS, HVCI, PatchGuard), enterprise manageability, backward compatibility |
| **Linux** | Server compromise, container escape, kernel exploits, supply chain | **"Configurable Hardening"** — Opt-in (SELinux, seccomp, lockdown), diversity (distros), transparency, auditability |

---

## 8. Where Each Breaks

| Scenario | macOS Fails | Windows Fails | Linux Fails |
|----------|-------------|---------------|-------------|
| **Unsigned kernel module** | Blocked (AMFI) | Test signing mode | Allowed (no enforce) |
| **Kernel exploit → ring 0** | PAC + SPTM limit | HVCI + PatchGuard | KPTI + KASLR only |
| **Container escape** | No native containers | WSL2 = VM boundary | seccomp bypass, namespace bugs |
| **Firmware/bootkit** | Hardware RoT | VBS + Secure Boot | Secure Boot + IMA (optional) |
| **DMA attack** | IOMMU (Apple silicon) | Kernel DMA Protection (VBS) | IOMMU (VT-d/AMD-Vi) |
| **Side-channel (Spectre)** | PAC + SPTM + mitigations | VBS isolation + mitigations | KPTI + retpoline + mitigations |
| **Supply chain (signed malware)** | Notarization + revocation | WHQL + SmartScreen | Package signing (varies) |
| **Insider (admin/root)** | SIP (System Integrity Protection) | PPL (Protected Process Light) | Lockdown mode + LSM |

---

## Cross-References

| Topic | Document |
|-------|----------|
| macOS AMFI + PAC + SPTM | `../../macos-architecture/security/02-amfi-codesign.md` |
| macOS Sandbox | `../../macos-architecture/security/01-sandbox-seatbelt.md` |
| macOS Pointer Auth | `../../macos-architecture/security/04-pointer-authentication.md` |
| IOKit Driver Signing | `../../macos-architecture/iokit/01-iokit-architecture.md` |
| XNU CLPC | `../../macos-architecture/power/02-clpc-performance-control.md` |

---

*Sources: Apple Platform Security Guide, Microsoft Windows Security Documentation, Linux Kernel Documentation (Security, LSM, seccomp, Landlock), SELinux/AppArmor docs*
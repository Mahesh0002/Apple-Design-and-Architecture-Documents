# AMFI (Apple Mobile File Integrity) & Code Signing — Deep Dive

> **Source**: XNU `security/` · `osfmk/kern/machine.h` (PAC/ptrauth) · `osfmk/arm64/pmap.c` (SPTM) · Apple Platform Security Guide

---

## 1. Code Signing Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                    CODE SIGNING VERIFICATION                        │
│                                                                     │
│  Signed Binary (Mach-O)                                            │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ Mach-O Header                                                │   │
│  │ Load Commands                                                │   │
│  │   ├── LC_CODE_SIGNATURE  ──→ Code Signature Blob            │   │
│  │   │     ├── Superblob                                      │   │
│  │   │     ├── Code Directory (hashes per page)               │   │
│  │   │     ├── Requirements (entitlements, designated req)    │   │
│  │   │     ├── Entitlements (plist)                           │   │
│  │   │     └── CMS Signature (signed by Apple CA)             │   │
│  │   │                                                        │   │
│  │   └── LC_DYLD_INFO (rebasing/binding)                      │   │
│  │                                                             │   │
│  │ Segments:                                                   │   │
│  │   __TEXT (rx) ──→ Signed, immutable                         │   │
│  │   __DATA (rw) ──→ Copy-on-write, signed                     │   │
│  │   __LINKEDIT ──→ Contains signature, symbols                │   │
│  └─────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 2. AMFI (Apple Mobile File Integrity)

### 2.1 AMFI Kernel Extension

```c
// security/amfi/amfi.c — Core AMFI logic

// AMFI hooks into:
// - vnode_execve() — verify signature on exec
// - vnode_mmap() — verify mapping permissions
// - memory_region_create() — enforce W^X
// - task_set_code_signing_flags() — hardened runtime

// Key functions:
int amfi_verify_code_signature(vnode_t vp, struct proc *p);
int amfi_check_dyld_policy(proc_t p);
int amfi_validate_page(proc_t p, vm_offset_t addr);
```

### 2.2 Verification Flow

```
execve("/bin/ls")
    │
    ▼
vnode_execve()
    │
    ▼
amfi_verify_code_signature()
    │
    ├── 1. Check code signature exists (LC_CODE_SIGNATURE)
    │
    ├── 2. Validate CMS signature (Apple CA chain)
    │
    ├── 3. Verify Code Directory hashes:
    │       For each page in __TEXT:
    │         SHA-256(page) == code_directory_hash[page_index]?
    │
    ├── 4. Check entitlements (platform binary, get-task-allow, etc.)
    │
    ├── 5. Check designated requirement (if any)
    │
    ├── 6. Apply code signing flags to process:
    │       CS_SIGNED, CS_VALID, CS_HARD, CS_KILL, etc.
    │
    └── 7. If hardened runtime: enforce additional restrictions
```

---

## 3. Hardened Runtime (macOS 10.14+)

```c
// Entitlements that enable hardened runtime:
<key>com.apple.security.cs.hardened-runtime</key><true/>

// Restrictions enforced by AMFI:
- No unsigned code (JIT, plugins, dylibs)
- No writable + executable memory (W^X)
- No task_for_pid / thread_for_pid (debugging)
- No DYLD_INSERT_LIBRARIES
- No unsigned kernel extensions
- Library validation (only Apple-signed or same-team)
- No memory mapping with PROT_WRITE | PROT_EXEC
```

---

## 4. Pointer Authentication (PAC) / ptrauth

### 4.1 ARM64 Pointer Authentication

```c
// Apple Silicon (ARM64) — hardware PAC instructions
// PAC = Pointer Authentication Code (cryptographic signature in pointer)

#include <ptrauth.h>

// Sign pointer
void *signed_ptr = ptrauth_sign_unauthenticated(raw_ptr, 
    ptrauth_key_asia, 0);

// Authenticate pointer
void *raw_ptr = ptrauth_authenticate(signed_ptr,
    ptrauth_key_asia, 0);

// Keys (per-process, derived from keys in Secure Enclave):
// ptrauth_key_asia  — Instruction addresses (code)
// ptrauth_key_asda  — Data addresses (stack, heap)
// ptrauth_key_asia  — Generic data
```

### 4.2 PAC in Kernel (from `machine.h`)

```c
// osfmk/kern/machine.h
#if __has_feature(ptrauth_calls)
#include <libkern/ptrauth_utils.h>
#endif

// Kernel uses PAC for:
// - Function pointers (return addresses, vtables)
// - Kernel stack canaries
// - Kext function pointers
// - IPC port pointers

// JOP (Jump-Oriented Programming) mitigation:
// Without PAC: attacker controls register → arbitrary jump
// With PAC: register must have valid PAC → forged pointer fails auth
```

### 4.3 Userspace PAC (AMFI Enforced)

```c
// AMFI enforces PAC for:
// - All system binaries (signed with PAC)
// - App binaries (opt-in via entitlement)
// - Hardened runtime requires PAC

// amfi_verify_code_signature() checks:
// - Code Directory has PAC signatures for pointers
// - PAC keys match process keys
```

---

## 5. SPTM (Secure Page Table Monitor)

```c
// osfmk/arm64/sptm/sptm.h — Hardware page table isolation

// SPTM = Secure world monitors page table updates
// Prevents kernel from mapping RWX pages

enum sptm_frame_type_t {
    SPTM_UNTYPED = 0,
    XNU_DEFAULT = 1,              // Normal kernel/user
    XNU_ROZONE = 2,               // Read-only zone (kernel text)
    XNU_KERNEL_RESTRICTED = 3,    // Restricted kernel data
};

// pmap_enter() checks SPTM:
// bool pmap_will_retype(pmap_t pmap, vm_map_address_t vaddr, 
//     ppnum_t pn, vm_prot_t prot, unsigned int options,
//     pmap_mapping_type_t mapping_type);

// If mapping_type == XNU_ROZONE and prot includes WRITE → REJECT
// If mapping_type == XNU_KERNEL_RESTRICTED and prot includes EXEC → REJECT
```

---

## 6. Trust Cache (AMFI Optimization)

```c
// Trust cache = pre-verified hash → signature mapping
// Avoids full CMS verification for system binaries

// Kernel trust cache (in __LINKEDIT of kernelcache):
struct trust_cache_entry {
    uint8_t     cdhash[20];       // SHA-1 of Code Directory
    uint32_t    flags;            // Platform binary, etc.
};

// amfi_verify_code_signature():
// 1. Compute CDHash of binary
// 2. Check trust cache (O(1) lookup)
// 3. If found: trust cached result
// 4. If not: full CMS verification

// User trust cache: /System/Library/Security/trustcache
// Updated by system updates
```

---

## 7. Entitlements & Provisioning

```c
// Embedded in code signature (Entitlements.plist)
// Verified by AMFI at launch

// Common entitlements:
<key>com.apple.security.application-groups</key>
<array><string>group.com.example.app</string></array>

<key>com.apple.security.network.client</key><true/>
<key>com.apple.security.network.server</key><true/>

<key>com.apple.security.files.user-selected.read-write</key><true/>

<key>com.apple.security.cs.allow-jit</key><true/>
<key>com.apple.security.cs.allow-unsigned-executable-memory</key><true/>
<key>com.apple.security.cs.disable-library-validation</key><true/>
<key>com.apple.security.cs.debugger</key><true/>

// Platform binary entitlement (Apple-signed only):
<key>platform-application</key><true/>
```

---

## 8. Kernel Code Signing Enforcement

```c
// pmap_cs.h — Code signing in pmap

#if CONFIG_PMAP_CS
// Enforce code signing for executable pages
extern void pmap_cs_enforce_page(ppnum_t pn, vm_prot_t prot);

// Called from pmap_enter() when prot includes EXECUTE
// Verifies page belongs to signed code region
// Uses trust cache for fast path
#endif

// Kernel extensions (kexts):
// - Must be signed by Apple or approved Developer ID
// - Verified at load time (kextload)
// - AMFI checks team ID, certificate chain
```

---

## 9. Runtime Enforcement

| Check | When | Enforced By |
|-------|------|-------------|
| Signature validity | execve | AMFI |
| Page hash match | Page fault | AMFI + pmap |
| W^X (no RWX) | mmap/mprotect | AMFI + pmap |
| PAC validation | Indirect branch | Hardware |
| SPTM page types | pmap_enter | Hardware + pmap |
| Library validation | dlopen | dyld + AMFI |
| Hardened runtime | Various | AMFI |

---

## 10. Why This Security Design Is Efficient

| Feature | Efficiency Gain |
|---------|-----------------|
| **Hardware PAC** | Near-zero overhead JOP/ROP mitigation |
| **SPTM** | Hardware page table isolation, no hypervisor |
| **Trust cache** | O(1) verification for system binaries |
| **Per-page hashes** | Demand verification (only faulted pages) |
| **W^X enforced in pmap** | No userspace bypass |
| **Entitlement-based** | Fine-grained, no capability explosion |
| **Kernel kext signing** | No unsigned kernel code |
| **CoW + signing** | Pages verified once, then immutable |

---

## Cross-References

| Topic | Document |
|-------|----------|
| pmap / SPTM | `vm/05-pmap-physical-map.md` |
| Sandbox | `security/01-sandbox-seatbelt.md` |
| Pointer Auth | `security/04-pointer-authentication.md` |
| IOKit (driver signing) | `iokit/01-iokit-architecture.md` |

---

*Source: XNU `security/`, `osfmk/arm64/pmap.c`, `osfmk/arm64/sptm/`, Apple Platform Security Guide*
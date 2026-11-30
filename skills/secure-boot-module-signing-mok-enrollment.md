---
name: secure-boot-module-signing-mok-enrollment
description: "Kernel modules fail to load when Secure Boot is enabled because the kernel is in lockdown mode. Re-signing with an enrolled MOK key or disabling Secure Boot resolves it. Use when: (1) modprobe fails with 'Operation not permitted' or 'Required key not available', (2) nvidia-smi fails after driver install, (3) dmesg shows 'Lockdown' or 'module verification failed', (4) a DKMS-built module won't load."
category: debugging
date: "2026-11-28"
version: "1.0.0"
user-invocable: false
tags: [secure-boot, module-signing, mok, kernel, lockdown, nvidia, dkms, debugging]
---

# Secure Boot and Kernel Module Signing (MOK Enrollment)

## Overview

| Field | Value |
|-------|-------|
| **Date** | 2026-11-28 |
| **Objective** | Diagnose and resolve kernel module load failures caused by Secure Boot lockdown. |
| **Outcome** | Operational — diagnostic steps and fix options documented. |

## When to Use

- `modprobe` fails with "Operation not permitted" or "Required key not available"
- `nvidia-smi` fails after driver installation with "couldn't communicate with the NVIDIA driver"
- `dmesg` shows "Lockdown" or "module verification failed: signature and/or required key missing"
- A DKMS-built module won't load despite being installed
- You need to determine whether Secure Boot is blocking a module

## Verified Workflow

### Quick Reference

```bash
# Check Secure Boot state
mokutil --sb-state

# Check if kernel is in lockdown
dmesg | grep -i 'lockdown' | head -3

# Check module signature
modinfo <module> | grep -i 'sig\|signer'

# Option 1: Disable Secure Boot (simplest)
# Enter BIOS → Security → Secure Boot → Disabled → Save & Exit

# Option 2: Re-sign module with enrolled MOK key
# (complex, may not persist across kernel updates)
```

### Diagnostic Steps

1. **Check Secure Boot state:**
   ```bash
   mokutil --sb-state
   # "SecureBoot enabled" → kernel is in lockdown mode
   ```

2. **Check dmesg for lockdown messages:**
   ```bash
   dmesg | grep -i 'lockdown\|module.*signature\|Required key'
   ```

3. **Check module signature:**
   ```bash
   modinfo nvidia | grep -i 'sig\|signer'
   # If "signer" doesn't match an enrolled MOK, the module won't load
   ```

4. **Check enrolled MOK keys:**
   ```bash
   mokutil --list-enrolled
   # Compare fingerprint with module's signer
   ```

5. **Check if nouveau or other driver has claimed the device:**
   ```bash
   lspci -k | grep -A3 'VGA\|3D'
   ```

### Fix Options

#### Option A: Disable Secure Boot (Recommended)

The simplest and most reliable fix. Secure Boot provides minimal security benefit on a personal workstation.

1. Reboot and enter BIOS (F2/Del/F12)
2. Navigate to Security → Secure Boot
3. Set to Disabled
4. Save and exit

**Pros:** Simple, permanent, works for all modules
**Cons:** Reduces boot security (minimal impact on personal machines)

#### Option B: Re-sign Module with Enrolled MOK Key

More complex but keeps Secure Boot enabled.

1. Find the module file: `/lib/modules/$(uname -r)/updates/dkms/<module>.ko.zst`
2. Decompress: `zstd -d <module>.ko.zst -o <module>.ko`
3. Sign: `/usr/src/linux-headers-$(uname -r)/scripts/sign-file sha512 <mok.priv> <mok.der> <module>.ko`
4. Recompress: `zstd -f <module>.ko -o <module>.ko.zst`
5. Update deps: `depmod -a`
6. Load: `modprobe <module>`

**Caveat:** DKMS auto-generates a signing key during build. The enrolled MOK may not match this key. If they don't match, re-signing with the MOK key works, but the next DKMS rebuild (kernel update) will re-sign with the auto-generated key, breaking Secure Boot again.

**Pros:** Keeps Secure Boot enabled
**Cons:** Fragile — breaks on kernel updates; requires manual re-signing

#### Option C: Enroll DKMS Signing Key as MOK

1. Find the DKMS signing key (usually auto-generated during build)
2. Enroll it: `mokutil --import <key.der>`
3. Reboot and follow the MOK enrollment prompt
4. After reboot, the auto-signed module will be trusted

**Caveat:** The DKMS signing key may not be in a standard location. Check `/var/lib/dkms/` for `.der` or `.pub` files.

### Decision Rules

1. **Try Option A first.** Disabling Secure Boot is the simplest and most reliable fix for personal workstations.
2. **Use Option B only if Secure Boot must stay enabled** (e.g., corporate policy). Be aware it breaks on kernel updates.
3. **Option C is the "correct" fix** but requires finding the DKMS signing key, which varies by distribution.
4. **Don't waste time on MOK enrollment if the module itself rejects the hardware.** Some drivers (like NVIDIA 470 for Fermi) will refuse to load regardless of signing — check dmesg for "supported through" messages.
5. **Always check dmesg first.** The kernel often explains exactly why a module won't load.

### Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
|---------|----------------|---------------|----------------|
| MOK enrollment (Option C) | Enrolled a MOK key via `mokutil --import` | The enrolled MOK key didn't match the DKMS signing key; module still rejected | Check that the MOK fingerprint matches the module's signer before enrolling |
| Re-sign with MOK key (Option B) | Re-signed NVIDIA module with enrolled MOK key | Module loaded but driver rejected the GPU ("supported through 390.xx only") | Module signing ≠ hardware compatibility; check dmesg for driver-GPU mismatch |
| Assume Secure Boot is the only issue | Blamed Secure Boot for nvidia-smi failure | The real issue was driver-GPU incompatibility; Secure Boot was a secondary blocker | Always read dmesg — the kernel explains the actual failure |

## Results & Parameters

### Configuration

| Parameter | Value | Notes |
|-----------|-------|-------|
| Secure Boot state | `mokutil --sb-state` | "SecureBoot enabled" or "disabled" |
| Kernel lockdown | `dmesg \| grep lockdown` | Shows if kernel is in lockdown mode |
| Module signer | `modinfo <mod> \| grep signer` | Must match an enrolled MOK or be signed by Canonical |
| Enrolled MOKs | `mokutil --list-enrolled` | Lists trusted keys |
| DKMS signing key | Varies by distribution | Check `/var/lib/dkms/` for `.der`/`.pub` files |

### Verification

```bash
# After fix, verify module loads
modprobe <module>
echo "Exit code: $?"

# Verify device is accessible
ls /dev/nvidia* 2>/dev/null || echo "No device nodes"

# Check dmesg for success
dmesg | grep -i '<module>.*loaded\|<module>.*initialized' | tail -3
```
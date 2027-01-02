---
name: cups-driverless-ipp-replace-32bit-vendor-driver
license: BSD-3-Clause
description: "Replace a missing or 32-bit-only vendor CUPS driver with a native IPP Everywhere driverless PPD on a 64-bit Linux host. Use when a CUPS queue fails with a missing vendor filter or the vendor driver package is i386-only."
category: tooling
date: 2027-01-01
version: "1.0.0"
user-invocable: false
verification: verified-local
tags:
  - cups
  - ipp-everywhere
  - driverless
  - printing
  - lpadmin
  - linux
  - 32-bit
  - multiarch
---

# CUPS Driverless IPP PPD for 32-Bit-Only Vendor Drivers

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2027-01-01 |
| **Objective** | Restore printing on a 64-bit Linux host when a printer vendor provides only a 32-bit CUPS driver or its filter is missing. |
| **Outcome** | Operational. The existing CUPS queue uses a native IPP Everywhere driverless PPD, and a test print completes. |

## When to Use

Use this skill when these conditions apply:

- A CUPS queue fails with a missing vendor filter, such as `File "/usr/lib/cups/filter/<vendor-filter>" not available`.
- The printer vendor supplies no amd64 package, or its only Linux driver package is i386.
- The printer is reachable on the network and advertises IPP or AirPrint through DNS-SD (`_ipp._tcp`) or a direct IPP endpoint.
- The host should not add a 32-bit runtime or multiarch dependency for one printer.

## Verified Workflow

### Quick Reference

Inspect the broken queue, confirm the vendor package architecture, and check IPP support:

```bash
lpstat -p "$QUEUE" -l
lpstat -v "$QUEUE"
grep -E '^\*(cupsFilter|cupsFilter2|ModelName)' "/etc/cups/ppd/$QUEUE.ppd"
dpkg-deb -f vendor-driver.deb Architecture
ipptool -tv "ipp://$PRINTER_IP:631/ipp/print" get-printer-attributes.test
```

Generate and apply an IPP Everywhere PPD while keeping the existing device URI:

```bash
BK="$HOME/cups-$QUEUE-backup-$(date +%Y%m%d-%H%M%S)"
mkdir -p "$BK"
sudo cat "/etc/cups/ppd/$QUEUE.ppd" > "$BK/$QUEUE.ppd"
lpstat -v "$QUEUE" > "$BK/device-uri.txt"
driverless "ipp://$PRINTER_IP:631/ipp/print" > "$BK/everywhere.ppd"
grep -E '^\*(ModelName|NickName|Manufacturer)' "$BK/everywhere.ppd"
sudo lpadmin -p "$QUEUE" -E -v "$DEVICE_URI" -P "$BK/everywhere.ppd"
```

Verify the active PPD and print one test page:

```bash
lpstat -p "$QUEUE" -l
ipptool -tv "ipp://localhost:631/printers/$QUEUE" get-printer-attributes.test \
  | grep -E 'printer-state|printer-make-and-model'
lpoptions -p "$QUEUE" -l
lp -d "$QUEUE" /usr/share/cups/data/testprint
lpstat -o
```

### Suggested Approach

1. Record the existing device URI with `lpstat -v`. Keep a `dnssd://` URI when the queue already uses one so that DNS-SD address changes continue to work.
2. Confirm that the vendor package is i386-only. `dpkg-deb -f vendor-driver.deb Architecture` prints the package architecture. Unpack the package and use `file` on its filter or helper binaries to confirm that they are 32-bit. Do not enable multiarch only to install the driver when a native path exists.
3. Confirm IPP support on the printer before you change the queue. A successful `ipptool ... get-printer-attributes.test` response (`successful-ok`) shows that the printer accepts IPP requests. The `driverless` command from the `cups-filters` package can then build a PPD from the printer attributes.
4. Back up the old PPD and queue state before you change the queue.
5. Apply the generated PPD with `lpadmin -P`. On CUPS 2.4.2, `lpadmin -p "$QUEUE" -m everywhere` can exit with status 0 and leave the old vendor PPD active. The explicit `-P` path replaces the PPD. CUPS can print a deprecation warning for printer drivers; this warning does not prevent the operation.
6. Verify the result. `lpstat -p` must show no missing-filter error. The printer's `printer-make-and-model` attribute must contain `driverless, cups-filters <version>`. `lpoptions -l` must list the available media, color mode, duplex, and tray options. Submit one test print and wait until `lpstat -o` shows no pending job.
7. If `ipptool` fails or the printer does not advertise IPP, do not apply a driverless PPD. Select a maintained native driver that lists the printer model in `lpinfo -m`. Use the vendor i386 driver only when the 32-bit runtime requirement is acceptable.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | -------------- |
| Reinstall the vendor driver package | Installed the vendor `.deb` package to restore the missing filter. | The vendor supplied only an i386 package with 32-bit ELF binaries. It needs a 32-bit runtime and does not provide a 64-bit driver. | Check `dpkg-deb -f ... Architecture` and binary bit width before installing a vendor package when 64-bit operation is a requirement. |
| Use `-m everywhere` on the existing queue | Ran `lpadmin -p <queue> -m everywhere` with the existing `dnssd://` URI. | The command exited with status 0, but the vendor PPD stayed active and the missing-filter error remained. A scratch queue with a `dnssd://` URI and `-m everywhere` also produced no PPD. | Generate the PPD with `driverless`, apply it with `lpadmin -P`, and verify the active PPD and `printer-make-and-model` attribute. Do not treat exit status 0 as proof that the PPD changed. |

## Results & Parameters

### Configuration

```yaml
queue_name: <cups-queue>
device_uri: <existing dnssd:// or ipp:// URI>
ppd_source: driverless ipp://<printer-host>:631/ipp/print
apply_command: lpadmin -p <queue> -E -v <device-uri> -P <ppd-file>
```

### Expected Output

- `lpstat -p <queue>` shows the queue as idle and enabled, with no missing-filter message.
- `printer-make-and-model` contains `driverless, cups-filters <version>`.
- `lpoptions -l` shows color mode, duplex, media size, and input tray choices negotiated from the printer.
- The test print job completes and produces correct output.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Debian 12-based 64-bit workstation (CUPS 2.4.2, cups-filters 1.28.17) | Existing CUPS queue after an OS upgrade | Missing vendor filter replaced by a generated driverless PPD over the existing `dnssd://` URI; test print completed. |

## References

- [OpenPrinting CUPS](https://github.com/OpenPrinting/cups)
- [PWG IPP Everywhere](https://www.pwg.org/ipp/everywhere.html)
- [Preserve mDNS printer discovery during workstation hardening](linux-workstation-harden-preserve-bambu-avahi-mdns.md)

<p align="center">
  <img src="https://silent-tears-web.vercel.app/og-image.png" alt="Silent Tears — We see what you don't." width="100%">
</p>

# Silent Tears

A local-first security monitor for Windows PCs that explains every alert, maps detections to MITRE ATT&CK, and asks before it acts.

| | |
|---|---|
| **Status** | Beta · v0.9.0 |
| **Platform** | Windows 10 and 11, 64-bit |
| **Website** | <https://silent-tears-web.vercel.app> |
| **Download** | [Installer and checksums](https://github.com/xtheoputra/silent-tears-releases) |

## Overview

Windows already records much of what matters on a PC: sign-ins, new processes, PowerShell activity, Defender events. Silent Tears connects those signals on the machine itself, explains each finding in the shared vocabulary of MITRE ATT&CK, and is explicit about what it cannot see. Nothing leaves the PC unless the user turns on an optional notifier.

## Features

- **Sign-in monitoring**: failed and successful logons, lockouts, and RDP sessions from the Windows Security log, with a warning when logon auditing is switched off.
- **Process monitoring**: process starts through kernel-fed WMI events with Administrator rights, or a WMI survey without them, plus suspicious parent-to-child chains and decoded `-EncodedCommand` payloads.
- **Network and persistence**: inbound and outbound connections, beacon-like timing, per-process DNS queries, and changes across persistence locations.
- **MITRE ATT&CK mapping**: an offline catalogue of 150 techniques and correlation rules that join related events into a single case.
- **AEGIS, the local analyst**: reads the machine through read-only tools and turns every action (terminate, block, quarantine, isolate) into a proposal that the user confirms.
- **Zero telemetry**: no analytics and no cloud backend. Hostnames come from the Windows DNS cache, and GeoIP data is bundled.

## Quality

- 1,884 automated tests, run on Windows in CI on every change.
- Every finding states its evidence and its confidence, which is capped below 100%.

## Known limitations

- The installer is not code-signed yet, so SmartScreen shows "Unknown publisher".
- The interface is currently in Indonesian.

## Source code

The source code is private. For licensing, partnerships, or a private demo, contact **mail.harastaputra@gmail.com**.

---

Silent Tears is a product of [xTheo Labs](https://xtheo-labs.vercel.app) by [Harasta Rahman Tri Putra](https://github.com/xtheoputra). © 2026. All rights reserved.

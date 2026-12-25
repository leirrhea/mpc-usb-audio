# mpc-usb-audio

<div align="center">
  <img src="docs/teaser.png" alt="MPC USB ASIO - 32-in / 6-out USB audio driver for a standalone MPC" width="100%">
</div>

> **32 IN · 6 OUT · 44.1 kHz · 64-bit ASIO** — plain USB Audio Class 2.0, **no controller app, no SSH, no virtual stream**. Just plug the MPC in and pick **MPC USB ASIO** in your DAW.

Turn a standalone MPC into a **32-in / 6-out USB audio interface** for any
64-bit ASIO DAW — over plain USB Audio Class 2.0, with **no controller app, no SSH and no
virtual stream**.

```
MPC engine Out 1/2 .. Out 31/32  --(USB Audio 2.0, usbaudio2)-->  ASIO inputs 1..32
MPC inputs 3/4, 5/6, 7/8         <--(USB Audio 2.0, usbaudio2)--  ASIO outputs 1..6
```

- **32 ASIO inputs** (44.1 kHz, float32): `Out 1/2 L/R` .. `Out 31/32 L/R` from the MPC engine's
  32 output channels (16 stereo pairs).
- **6 ASIO outputs**: `In 3/4 L/R`, `In 5/6 L/R`, `In 7/8 L/R` into MPC inputs 3/4, 5/6, 7/8
  (MPC inputs 1/2 stay the hardware inputs).
- Windows needs no custom kernel driver: the MPC's USB add-in presents standard USB Audio 2.0
  functions, driven by Windows' built-in `usbaudio2` class driver.
- Verified on MPC One+ (MPC OS 3.11): all 32 input channels carry audio; the six outputs reach
  MPC inputs 3/4, 5/6 and 7/8; works in any 64-bit ASIO host.

## Layout

| Path | What |
| --- | --- |
| `Windows/` | `mpc_usb_asio.cpp` — self-contained 64-bit ASIO driver **MPC USB ASIO** (opens the USB capture/render endpoints directly through WASAPI); `build_usb_asio.cmd`, `register_usb_asio.cmd`, `unregister_usb_asio.cmd`, `asio_usb_test.cpp` (ASIO host test) |
| `MPC/` | 32-channel USB audio add-in (`src/`, armv7 `LD_PRELOAD` into the MPC app, `usbaudio.conf`, `build_armv7.sh`, SSH `install_usb_audio.ps1` / `uninstall_usb_audio.ps1`) |
| `docs/DESIGN.md` | Architecture, channel map, why the USB side uses two 16-channel UAC2 functions, measured behaviour, future single-function experiment |
| `TODO.md` | Backlog / experiments (incl. single 32-channel UAC2 function branch) |

## Install

A ready-to-copy Windows driver + MPC add-in package (`MPC-USB-ASIO-Driver-1.0.0.zip`) is
attached to the releases, or build from source:

**1. MPC side** (PowerShell, from `MPC/`; needs SSH root to the MPC):

```powershell
.\install_usb_audio.ps1 -MpcHost <mpc-ip> -Restart
```

Builds/deploys `libmpc_usb32.so` to `/data/mpc-addins/usb32/` and a persistent systemd drop-in
(`/etc/systemd/system/acvs.service.d/91-mpc-usb-audio.conf`, or the writable upper layer of MPC
OS's stacked read-only `/etc` overlay). The MPC restarts; Windows sees `MPC USB Audio` (16-ch
capture + 6-ch playback) and `MPC USB Audio 2` (16-ch capture) under USB serial `usb32p3`.

**2. Windows side** (from `Windows/`): right-click `register_usb_asio.cmd` →
**Run as administrator** (copies `mpc_usb_asio.dll` to `%LOCALAPPDATA%\MPC USB ASIO\` and
registers `MPC USB ASIO` in HKLM/HKCU).

**3. DAW:** select **MPC USB ASIO** at **44.1 kHz**. Inputs 1..32 = MPC Out 1/2..31/32;
outputs 1..6 = MPC In 3/4, 5/6, 7/8.

**Quick test:**

```powershell
Windows\tools\asio_usb_test.exe "{B7E4C2A1-9D63-4F1B-8A55-2C7E6F0D9A31}" 3 out.wav 0.15
```
Records 3 s of the 32 inputs and plays 330/550/770 Hz into MPC inputs 3/4, 5/6, 7/8.

## Build

- **MPC add-in:** `ZIG=/path/to/zig MPC/build_armv7.sh` → `MPC/build/libmpc_usb32.so` (zig
  `arm-linux-gnueabihf.2.31`, GLIBC ≤ 2.17 symbols).
- **Windows ASIO driver:** run `Windows/build_usb_asio.cmd` (w64devkit g++) →
  `mpc_usb_asio.dll` + `asio_usb_test.exe`.

## Requirements / limits

- 64-bit Windows host, 44.1 kHz only (MPC engine rate), buffer sizes 32..2048 (preferred 128).
- MPC OS 3.10.1+ on models whose USB device port can run a UAC2 gadget in standalone mode
  (verified MPC One+; not Force / MPC Live II / MPC X — see upstream notes).
- The two USB capture functions are independent streams and may differ by a few milliseconds
  (~4 ms measured); see `docs/DESIGN.md` for why and how to compensate.
- No 32-bit host build, no control panel. Not affiliated with Akai / InMusic; MPC is a
  trademark of its owner.

## Credits / license

- MPC add-in derived from [jacob-sabella/mpc-addin-usb-audio](https://github.com/jacob-sabella/mpc-addin-usb-audio)
  (MIT, Copyright (c) 2026 Jacob Sabella; full notice in `LICENSE` and `MPC/LICENSE`).
- Windows ASIO driver and packaging: MIT, Copyright (c) 2026 Leirrhea.

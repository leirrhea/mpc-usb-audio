# Design notes

## Signal path

```
MPC engine 32 float output buffers (Out 1/2 .. Out 31/32)
  |  MPC/src/engtap.c: EmbeddedLinuxAudioDeviceManager::Impl vtable hook -> out_ring (32 ch)
  v
forwarder thread (MPC/src/fwd.c) -> gadget ALSA playback (UAC2 capture to the PC)
  |- uac2.usbaudio  "MPC USB Audio"   : 16 capture ch (Out 1/2..15/16)  + 6 playback ch
  `- uac2.usbaudio2 "MPC USB Audio 2" : 16 capture ch (Out 17/18..31/32) + 6 playback ch (unused)

Windows usbaudio2 exposes:
  |- "MPC USB Audio"   : 16-ch capture + 6-ch render  (44.1 kHz float32)
  `- "MPC USB Audio 2" : 16-ch capture + 6-ch render
          |
          v
  Windows/mpc_usb_asio.cpp ("MPC USB ASIO"):
    captures both 16-ch endpoints with WASAPI shared mode -> 32 ASIO inputs
    ASIO outputs 1..6 -> WASAPI render ("MPC USB Audio", 6 ch)

MPC input direction:
  ASIO outputs 1..6 -> 6-ch UAC2 playback -> gadget capture -> play_in_ring
  -> MpcJuceFilter::processBlock hook (MPC/src/engtap.c input_pb) writes engine input
     channels 2..7 = MPC inputs 3/4, 5/6, 7/8; Inputs 1/2 are left to hardware codec capture
     (`input_mode=off` in usbaudio.conf).
```

## Design choice: two 16-channel UAC2 functions, not one 32-channel function

The 32 capture channels are split across two UAC2 audio functions (`uac2.usbaudio` with
`p_chmask=0xffff` = 16 channels and `uac2.usbaudio2` with another 16 channels). This is a
deliberate choice, not a USB bandwidth limitation (32 ch x 4 B x 44.1 kHz is ~5.6 MB/s, about
705 B per 125 us high-speed isochronous packet):

1. **MPC kernel / upstream cap:** the add-in builds on Linux `f_uac2` and Jacob Sabella's
   add-in, whose channel map is capped at 16 channels per function (`MPCUA_MAX_CH = 16`). A
   second function reused the same tested descriptor/ALSA/forwarder path instead of changing
   descriptor generation and risking the MPC kernel's UAC2 gadget.
2. **Windows class driver:** Windows' built-in USB Audio 2.0 driver exposes each UAC2 function
   as its own audio endpoint. Two 16-channel endpoints (`MPC USB Audio` and `MPC USB Audio 2`)
   are well-behaved multichannel capture formats. A single 32-channel endpoint is unusual for
   `usbaudio2`; its channel-cluster / channel-mask handling and the Windows audio engine's
   format support would have to be validated and might reject the endpoint.
3. **Return path simplification:** the primary function carries 16 capture + 6 playback
   channels; the secondary only carries the other 16 capture channels. Keeping a 22-channel
   interface and a 16-channel interface separate was simpler than one 38-channel UAC2 function.

**Consequences**

- The two functions are independent USB streams (and ALSA cards) to Windows, so they are not
  sample-locked. Measured on a 1 kHz test tone: `MPC USB Audio` and `MPC USB Audio 2` differed
  by ~181 samples (~4.1 ms) while both followed the same MPC engine clock.
- `mpc_usb_asio.cpp` merges the two capture endpoints in block order without automatic delay
  compensation. For recording/mixing this is fine; if exact phase between Out 1..16 and Out
  17..32 matters, compensate the second half in the DAW (or wait for the single-function
  experiment in `TODO.md`).
- The kernel `f_uac2` descriptors on this MPC also only advertise high-speed endpoint sizes for
  16 channels per function; the host link ran at high speed in all tests.

**USB serial `usb32p3`:** Windows `usbaudio2` caches endpoint formats per USB device instance
(VID/PID/serial). Changing channel counts/layout requires a new serial so Windows creates a
fresh device instance and fresh endpoint formats. That is why the dual-function/6-channel return
build bumped the serial to `usb32p3`; the single-function experiment will need `usb32p4`.

**Single-function alternative (future branch):** `TODO.md` has an experiment to replace both
functions with one UAC2 function using `p_chmask=0xffffffff` (32 channels), extending the
add-in channel maps/rings and bumping the serial to `usb32p4`. Benefits would be one
sample-locked 32-channel USB stream, one capture endpoint in Windows, and no inter-function
delay; risks are `f_uac2`/`usbaudio2` descriptor or channel-count rejection and the extra add-in
work. The current 16+16 design is the verified fallback.

## Windows ASIO driver

`Windows/mpc_usb_asio.cpp` is a 64-bit in-process COM ASIO driver (CLSID
`{B7E4C2A1-9D63-4F1B-8A55-2C7E6F0D9A31}`). It finds active `MPC USB Audio` /
`MPC USB Audio 2` WASAPI endpoints via the registry (`MMDevices\Audio\{Capture,Render}`),
captures both in shared mode (float32, 44.1 kHz), merges them into a local int16 32-channel
ring, and feeds ASIO buffer switches paced at the wall clock with an 8192-frame (~186 ms)
cushion (`cushionMax` 32768). If capture stops for 250 ms it feeds silence so the host stays
alive; missing endpoints are retried every second. The 6 ASIO outputs are pushed through a
shared-mode 6-channel WASAPI render stream (`MPC USB Audio`) when the host creates output
buffers. No shared memory, controller app or SSH is involved.

## Add-in details (MPC side)

- `MPC/src/engtap.c` finds the engine's `EmbeddedLinuxAudioDeviceManager::Impl` (vtable
  `base+0x6f40ed8`), reads its 32 channel pointers for the output tap, and patches
  `MpcJuceFilter::processBlock` (vtable `base+0x6f872d4`, slot `+0x1c`) so the original
  callback receives the six computer-to-MPC channels in its IO buffer `chans[2..7]`
  (kind `{ int nc; int ns; ...; float **chans }`). Inputs 1/2 are never written.
- `MPC/src/fwd.c` feeds both gadget PCMs with per-card pacing/drift control (`Playback Pitch` /
  `Capture Pitch` via UAC2 controls, `max_ppm=3000`) and tracks card recreation (reopens after
  USB reset/gadget rebuild). The 6-ch playback path writes `play_in_ring`; the engine hook
  primes at 256 frames and logs underruns.
- Installer writes a persistent drop-in into MPC OS's stacked read-only `/etc` overlay upper
  layer (`/data/system/etc/overlay/systemd/system/acvs.service.d/91-mpc-usb-audio.conf`) and
  relies on the existing `mpc-addins-reload.service` boot unit to reload systemd after `/etc`
  is mounted.

## Verification record (2026-12-25, MPC One+ OS 3.11)

- `test_tone=1` in the add-in: all 32 capture channels recorded 1 kHz at peak 0.250, rms 0.168.
- `asio_usb_test` outputs 0.15: 330 Hz reached MPC inputs 3/4, 550 Hz -> 5/6, 770 Hz -> 7/8
  (engine input memory scan), peak 0.150.
- Primary vs secondary capture endpoints: ~181 samples (~4.1 ms) offset on the shared 1 kHz
  tone (primary channels 0..15 identical; secondary channels 16..31 identical).
- `register_usb_asio.cmd`/HKCU + probe, `asio_tap_probe` and `asio_usb_test` verified 32/32
  active inputs and 44.1 kHz pacing; MPC log at full 44.1 kfr/s on both functions.

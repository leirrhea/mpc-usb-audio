# TODO

## [ ] Experiment: combine the two UAC2 functions into one 32-channel function (separate branch)

Try in a different branch: combine `uac2.usbaudio` + `uac2.usbaudio2` into one UAC2 function
with `p_chmask=0xffffffff` (32 channels) + extend the add-in to 32-channel channel maps/rings +
change the USB serial again (`usb32p4`) to force Windows re-enumeration.

- [ ] Add-in: raise `MPCUA_MAX_CH` 16 -> 32 (`MPC/src/chmap.h`), make the primary `to_host`
      map cover all 32 engine outputs, extend forwarder scratch/pending buffers for 32 capture
      channels (`fwd.c`, `engtap.c` rings are already 32-ch; check all size assumptions).
- [ ] Gadget: single `uac2` function with `p_chmask=0xffffffff` (32 capture) and
      `c_chmask=0x3f` (6 playback); keep the two-function configuration selectable as fallback.
- [ ] Bump `serial` `usb32p3` -> `usb32p4` (Windows `usbaudio2` caches endpoint formats per
      USB device instance).
- [ ] Test MPC kernel 6.18 `f_uac2`: valid 32-channel descriptor/UAC2 channel cluster, one ALSA
      card/PCM pair at 44.1 kHz, full-duplex 32 capture + 6 playback without underruns.
- [ ] Test Windows `usbaudio2`: single 32-channel capture endpoint + 6-channel playback,
      WASAPI mix format (32 ch float 44.1 kHz), 32/32 channels with `test_tone=1`.
- [ ] Update `Windows/mpc_usb_asio.cpp`: single capture endpoint mode (optionally auto-detect
      one 32-ch endpoint or the two 16-ch endpoints), verify with `asio_usb_test`/DAW.
- [ ] Compare latency/jitter/CPU and inter-channel alignment vs the 16+16 split (does the
      ~4 ms secondary endpoint offset disappear?), then update `docs/DESIGN.md` and README
      (or record why the experiment was rejected).

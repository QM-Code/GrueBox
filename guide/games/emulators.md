# Frame-controlled games

Choose this path when the worker can ask for exactly N frames. For a standalone emulator with only a window, use [desktop capture](desktop.md). The player sees game pixels, permitted audio and declared controls. Keep game RAM out of observations.

## Connect one software core

1. Identify platform, region, image format, firmware needs, core architecture and revision. Prefer a compatible installed frontend exposing deterministic stepping. Otherwise implement a thin libretro frontend in an isolated child. Use the [core lifecycle](https://docs.libretro.com/development/cores/developing-cores/) and [canonical ABI header](https://github.com/libretro/libretro-common/blob/master/include/libretro.h). Compile against the header or declare exact FFI pointer widths, struct layouts and callback signatures. Keep callback objects alive through deinitialization.
2. Verify the trusted core digest and API version. Register environment, video refresh, audio sample, audio batch, input poll and input state callbacks before initialization. Expose read-only system files, a private save directory, stable core options and supported pixel formats. Decline unsupported environment requests. Do not claim a graphics context you cannot provide.
3. Initialize and inspect system information. Respect `need_fullpath`. Supply a verified file or a pinned buffer with a lifetime spanning the game. Fail with the missing dependency on rejection. Set port devices and read AV geometry, display aspect, native frame rate and sample rate after loading. Honor subsequent format and geometry changes.
4. Restore only the selected identity’s compatible save RAM after load and when initialized. Require the expected byte count. Keep save-state serialization, if offered, under a separate exact-core and edition fingerprint.
5. Each step freezes all port masks, then calls `retro_run()` exactly once per emulation tick. Repeated polls during one tick read the same mask. Return zero for unassigned ports and unsupported buttons. Implement declared analog ranges and pad devices. Clear all controls on cancellation or loss of ownership.
6. Copy video before returning from the callback. Respect pitch in **bytes**, native endianness, 0RGB1555, RGB565 or XRGB8888 and actual dimensions. Reuse the previous image on a duplicate frame. Handle hardware frame callbacks on a separate [rendering path](media.md). Copy interleaved stereo PCM with its native rate and return the number of sample frames consumed.
7. Checkpoint authorized native saves while the core is alive. On orderly shutdown release input, collect final save data, unload the game, deinitialize and join the process. If it crashes, preserve the previous checkpoint and name the failing revision.

## Worker boundary

Use one private command pipe and a bounded shared frame buffer. A useful exchange follows. Dimensions and controller names are illustrative.

```json
{"op":"ready","width":256,"height":240,"rate_num":60,"rate_den":1,"audio_hz":48000,"buttons":["left","right","a","b","start"],"can_step":true}
{"op":"advance","request":17,"frames":5,"ports":[["right","b"]]}
{"op":"advanced","request":17,"frame":105,"buffer":1,"revision":23,"pcm_frames":4000}
```

Declare one JSON object per line. Serialize or number requests. Reject stale replies and zero or excessive step counts. Publish completed buffers with a revision and copy or lease a stable buffer until the consumer releases it. Drain stderr separately. A hung worker gets a bounded shutdown, an interrupted result and a diagnostic. Never start a second instance over the same save.

## Variants

| Adapter | First proof |
| --- | --- |
| Cartridge | Cold boot twice, repeat one timed input and compare the same visible endpoint |
| CD or multi-disc | Verify all tracks and relative references, then perform a supported eject, swap and resume |
| Arcade | Match emulator and set revision, map coin and start separately, persist cabinet NVRAM per owner |
| DOS or PC emulator | Use a private writable overlay and a known start command. Test key-up, mouse scaling, sound and native save paths |
| Linked handheld | Use a core with real link support and a common clock. Map one display, port and save per participant |

Treat title attract mode as an observation. To prove agency, compare an idle boot with a deliberate menu choice and verify the following gameplay state. Record the evidence in [acceptance](../verification.md).

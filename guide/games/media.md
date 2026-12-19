# Frame pacing, rendering and recording

## Keep three clocks distinct

The emulator supplies native ticks. The compositor samples pictures for a spectator. The model gets a current observation on demand. Feeding a player delayed spectator video makes the coach appear to predict the future. Stamp every frame with instance, generation, native frame index and monotonic capture time. Give the player its seat’s latest stable image before compositing.

Start at 12 spectator fps. With game rate R and video rate F, video slot i consumes `round((i+1)×R/F) − round(i×R/F)` game ticks. Use rational rates and a consistent rounding rule. At 60 Hz this is five ticks. A 24-frame queue spans four full slots and four ticks of the next. Emit the held endpoint and silence for any audio gap. Never advance a neutral tick to fill a video slot. Keep the room clock alive on pause. Rebase after a stall to avoid catch-up bursts.

For the first build poll an uncached latest-frame JPEG or PNG. Keep one or two completed buffers per seat. Drop stale **preview** frames when consumers fall behind. Preserve accepted input order, native timing, evidence frames and audio timestamps. Log gaps and mark incomplete recordings.

## Pick a renderer and an encoder independently

| Decision | Start with | Switch when |
| --- | --- | --- |
| 2D emulator | Software pixel callbacks | The core requires a supported hardware context or misses native speed |
| 3D game | Its tested renderer | A repeatable scene proves the alternative faster with correct output |
| Video encode | H.264 software at a modest resolution | A real hardware trial improves frame deadlines and leaves rendering headroom |
| Vision | Crop the game and preserve aspect, nearest-neighbor for pixel art | Readability checks fail on score, text or small cues |

Probe the installed core and driver, then compare the same 60-second route, first solo and then at the intended seat count. Record p95 capture age, missed slots, effective game rate, CPU/GPU, memory, audio skew and decode failures. Count readback and format conversion time. For hardware libretro cores implement the requested context, framebuffer, procedure lookup, reset and destroy callbacks. Check orientation and color. After initialization failure tear down the child and start a fresh tested software worker if supported. Changing renderers during an attempt invalidates direct replay comparisons.

## One composite encode

For N independent seats use `ceil(sqrt(N))` columns and `ceil(N/columns)` rows. Preserve display aspect with even dimensions. Fill in seat order and black-fill unused cells. A coach occupies no cell. For a shared screen encode once. Maintain one stereo track per occupied seat and one video timeline. Default to one audible track. Cropping a selected seat in the browser must reuse the existing decode.

Use a resampler from each native rate to a common rate such as 48 kHz. Allocate stereo sample frames per video slot with the same difference-of-rounded-totals rule. At 12 fps that is 4,000 stereo sample frames or 16,000 bytes of signed 16-bit PCM per seat. Drain pipes concurrently, bound buffers and track drift. Pad silence on holds. Choose a common start time and publish audio and video atomically.

The following [FFmpeg HLS](https://ffmpeg.org/ffmpeg-formats.html#hls-2) smoke test uses a synthetic source. Run it in a new empty temporary directory. In production replace the source with raw RGB frames at the known composite size and rate. Use pipe arguments such as `-f rawvideo -pixel_format rgb24 -video_size 1024x960 -framerate 12 -i pipe:0`.

```sh
ffmpeg -hide_banner -loglevel error -f lavfi -i testsrc2=size=640x480:rate=12 \
  -t 6 -an -c:v libx264 -preset ultrafast -crf 23 -pix_fmt yuv420p \
  -g 24 -sc_threshold 0 -f hls -hls_time 2 -hls_playlist_type event \
  -hls_flags independent_segments+temp_file -hls_segment_type fmp4 \
  -hls_fmp4_init_filename init.mp4 -hls_segment_filename 'part-%05d.m4s' live.m3u8
ffprobe -v error -count_frames -select_streams v:0 -show_entries stream=nb_read_frames live.m3u8
```

Expect 72 decoded frames, three roughly two-second segments, an init file and a finalized playlist. For live audio encode each track as AAC with aligned timestamps. Use alternate audio renditions or synchronize the chosen audio element to video. Serve correct MIME types, avoid caching live playlists and use unique run-relative segment names. Prefer native HLS where it works or a locally bundled compatible player. Drain and close encoders, probe duration and seekability, then rename completed recordings. A failing encoder should leave control and Stop responsive.

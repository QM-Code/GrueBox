# Offline diagnostic

A builder can implement this probe in a few lines with no game, network, model or artwork. Draw a **calibration strip** with a cursor at column zero on a 64-column grid and the frame number printed below it. Use a 60 Hz manual clock. On each tick move one column right or left for that held direction, clamp to 0–63 and otherwise stay put. Render the result after consuming the input. Ignore all other buttons. Keep a list of masks for inspection. An empty queue holds.

Load [the first route](route.json) as `approach` and [the second](return.json) as `return`. While paused, submit `["route","queue","approach"]`. Advance 5 frames. The cursor is at 5. Read the returned queue ID and append `return` while playback continues. After 12 frames the cursor is at 12. At frame 15 it is still at 12. After 20 frames it is at 7 and the emulator is held. No neutral frame was inserted at the join. Re-run with no append and check that it holds at frame 15. A late append must fail.

Use the [sample run](run.json) and [prototype](../prototypes/index.html) to test the UI without secrets. Label this **Diagnostic**. When prerequisites arrive, replace the adapter and connection bindings and repeat the real control and AI tests.

See the [contracts](../schemas/README.md) for the remaining sample objects. Return to [first play](../FIRST-PLAY.md) when the probe passes.

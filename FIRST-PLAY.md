# From blank directory to first play

The times below are planning targets for a machine with prerequisites. Work through the first failing row before adding features. Do not spend the whole first run indexing the library.

| Target | Work | Pass condition |
| --- | --- | --- |
| 0–3 min | Discover local capabilities and choose an edition | One game, legal launch path, adapter, model, spending boundary and free loopback port |
| 3–7 min | Start a worker with isolated state | Two timestamped frames and a verified safe input or an explicit capture-only result |
| 7–12 min | Serve a small Watch view, room clock and stop switch | Watch keeps updating while the model is idle. Stop releases all controls |
| 12–17 min | Connect one player and one separate coach | The player acts on a fresh image. The coach observes and offers a concrete cue |
| 17–20 min | End, inspect and reopen | History shows the run. A persistent identity can find its own credited lesson |

## Inventory before installing

Inspect OS, architecture, display session, available RAM and disk, Python or another familiar runtime, SQLite, a browser, FFmpeg and the selected game's launcher. Probe model capabilities through the configured client. Do not dump environment variables, key files or full process arguments. Record only conclusions.

```sh
# Linux and macOS, read-only probes. Missing commands identify optional work.
uname -sm
python3 -c 'import sys,sqlite3; print(sys.version.split()[0],sqlite3.sqlite_version)'
ffmpeg -hide_banner -version
ffmpeg -hide_banner -encoders
ffmpeg -hide_banner -hwaccels
```

On Windows use PowerShell `Get-Command python,ffmpeg,ffprobe -ErrorAction SilentlyContinue`, inspect the game’s usual shortcut and choose an available capture API. A listed GPU encoder still needs a short encode test. Read [media](guide/games/media.md) only when the initial preview works.

**If choices are missing**, ask together which game or folder to use, which existing model connection may see the game, and whether any paid usage is allowed. Continue offline while waiting. If several games qualify, prefer a simple local single-player game with a proven controller and a reversible menu action. Avoid setup screens that might overwrite progress.

## Fast build order

1. Use a project-local environment. A practical baseline is Python 3.11+, SQLite, a small loopback HTTP framework, a local image encoder and CSS with browser-native JavaScript. Adapt to available equivalents. Pin installed dependencies and keep one start command. Use [the storage layout](guide/games/storage.md) and write an inventory entry for **only the selected edition**. A PYZM can wait.
2. Choose [a libretro worker](guide/games/emulators.md) if a compatible core and image exist. Otherwise use [a permitted game window](guide/games/desktop.md). Keep the adapter outside the HTTP process. Start in observation mode. Show the game title, capture rectangle, frame counter, current controller and a visible emergency stop.
3. Prove control. Take a before image. Choose a harmless menu movement, send press then release, and verify the selection changed in the next image. Reverse the movement. Compare against passive animation. For a desktop title verify focus and window identity again. A changed hash alone does not prove control.
4. Implement [the local endpoints](guide/app/runtime.md) with one active room, a run, one player, one coach, a frame buffer, and a short event log. Render [Watch](guide/app/ui.md) first. Poll a latest-frame image at 8–12 fps until you need synchronized video. Allow a human to take over and stop even if model inference hangs.
5. Bind one existing vision connection using [two persistent sessions](guide/teams/agents.md). Load [the school opening](guide/teams/school.md). Give the player a small objective and the coach the same objective plus the player's observations. Use clean memory for a disposable test or an isolated persistent pilot home for a handoff. Never overwrite the human’s saves.
6. Run a one-minute pilot. Verify one model-driven input changes the intended game state, the next turn remembers a cue, the coach sees the same edition and a teammate can receive a tip. Check stop, close the worker and reopen History. Record actual costs or missing telemetry. Use [the acceptance checklist](guide/verification.md) before scaling up.

If no adapter or connection is ready, use the [offline diagnostic](examples/README.md) to check the wiring. For follow-up work pick one task from the [build guide](guide/README.md).

# Build the workspace

Explore [GrueBox.ai](https://gruebox.ai/) for the live design or open the [offline prototype](../../prototypes/index.html). For a specific interaction, inspect the page in browser developer tools. You can [reuse the code](../../README.md#code-reuse) directly. Start with the [seat layout](https://gruebox.ai/static/shared/watch-layout.mjs), [viewer styles](https://gruebox.ai/static/shared/watch-viewer.css) or [playback and team chat](https://gruebox.ai/static/shared/watch-viewer.mjs).

Keep the local build self-contained. Bring over the parts you need, resolve their imports locally and bind them to [local server state](runtime.md). Serve the UI and API from one origin with browser history and deep links. No sign-in screen.

## First seat

Open **Session → Live**. With no room, show one action to start a timed room. In an empty room, show **Add game**, the room deadline and a clear end-room action. The form selects an available edition, a team or custom lineup, a coach, duration, memory mode, objective, recording and cost limits. Disable Start until the server can resolve every dependency. Show a specific repair for a missing requirement. Do not make the user create a reusable definition first.

On success open `/watch/{run}/`. The green header always shows the catalog game and platform. The gold strip below it holds the editable trial title. Below that keep room and game clocks separate. Provide Return, Take control, Release control, Extend, End game and End room. Identify which run will end. Confirm room-wide closure if it also ends other games. Emergency release must work without a modal.

Use a dark stage for the original-aspect image, one labeled tile per view, and a side panel with time-stamped chat, coaching and optional actions. Distinguish paused, waiting for model, playing a queue, disconnected, review and left. Show the last frame age and remaining queued time. Provide per-seat audio, enlarge, fit, captions where available, and keyboard access. A player leaving should leave a labeled tile. Chat text and backgrounds must carry identity without relying on color alone. On a phone put the panel below the picture and keep release reachable.

## Add screens as their data becomes available

| Route | Required interaction |
| --- | --- |
| `/session/live/` | Live runs, status, participants and clock. Click a row to watch. Switch games without closing the room |
| `/session/queue/` | Scheduled start, order, serialized or parallel mode, occupied identities and conflict reason. Editing a waiting game preserves other start times |
| `/session/history/` | Frozen lineup, result, replay, evidence, usage and a prepare-again action that revalidates current settings |
| `/games/` | Add a folder or installed title. Filter by platform, runtime and readiness. Open edition details, controller guide, manual, save support and last probe |
| `/agents/` | Search names, summaries and members. Sort by team. Keep Team and Summary on one line, wrap members, distinguish coaches by text and weight. Gear opens column visibility and Show archived teams. Archives are read-only |
| `/agents/players/` | Filter active people by role, model and effort. Edit identity and inspect available assignments. Model changes never rewrite a completed run |
| `/agents/apis/` | Show connection aliases, vision and tool probes, session capacity, last success and reconnect. Keep credentials out of HTML |
| `/agents/head-coach/` | Review private handoffs, promote verified lessons, inspect provenance, conflicts and superseded versions |
| `/agents/workshop/` | Search rules, test examples, inspect a mismatch and save a credited revision |
| `/library/` | Select an edition. Browse objectives, definitions, manuals, landmarks, routes and shared tools. A run captures an immutable assignment |
| `/usage/` | Per-model and per-seat API equivalents, actual charges, quota windows, clear counts, latency and missing reports. Keep coach costs visible |

## Interaction details

Use a dark evergreen header, warm paper background, restrained gold rule and readable system fonts with Unicode fallbacks. Prefer dense, sortable tables with sticky headings, visible filters and 30-row pages. Include empty, loading, permission-denied, degraded and recoverable-error states. Preserve search and scroll on return. Scope layout preferences to this device.

Refresh by event sequence. On disconnect keep the last image with a stale indicator and disable duplicate submits. Reconnect with the last seen sequence, reconcile authoritative state and refresh video independently. Escape exits enlarged views. Restore focus to the opener after a modal. Test keyboard navigation, 200% zoom, narrow layouts and mixed-direction display names.

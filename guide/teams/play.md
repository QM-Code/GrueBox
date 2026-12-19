# Timing, controls and route queues

Advertise only the controls the selected adapter can actually perform. A frame means one game tick. Make a controller guide available with device, port, legal combinations, axes, labels, timing, pause capability and examples. Teach the player to inspect a harmless input and release before relying on it.

## Minimum tools

| Player arguments | Effect |
| --- | --- |
| `{"argv":["controls"]}` | Current controls, limits, timing and capabilities |
| `{"argv":["live","frame"]}` | Latest seat image, pause state, game frame and active queue |
| `{"argv":["live","pause"]}` or `{"argv":["live","resume"]}` | Hold or resume only where supported. Preserve the in-progress hold |
| `{"turn":[{"buttons":["right"],"frames":6}]}` | From an idle pause, apply a bounded practice sequence and hold again |
| `{"argv":["leave"]}` | Revoke the seat’s control and stop further turns |
| `{"argv":["route","find","opening"]}` | Search current edition collections without taking control |
| `{"argv":["route","set","Opening"]}` | Return the ordered segment names and source IDs, preserving repetitions |
| `{"argv":["route","library","source-id"]}` | Read the shared recipe and cue. Use `shared:source-id` when playing |

Use the [route shape](../../schemas/route.schema.json). Each hold is 1–30 frames. Empty buttons explicitly release all buttons. Limit a practice turn to 16 holds and 120 frames. A named route allows 64 holds, 600 frames and 8 KiB of encoded JSON. Check capabilities, mutually exclusive directions and total duration on the server. Keep the exact cue, game edition, revision, frame count and ending evidence with each named recipe.

## Prepare the next decision during play

Send one command per call. The value in `JSON` below is a serialized route document. Names use lowercase letters, digits and hyphens, start with a letter and fit in 40 characters.

1. `["route","check",JSON]` validates without playing. `["route","save",NAME,JSON]` atomically saves a private copy. `["route","compare",A,B]` compares expanded masks from matched starting conditions.
2. From the verified paused cue, `["route","queue",A,B]` accepts one or more names, freezes all recipes and reserves their combined input budget. On success resume immediately and return `id`, current segment, tail, remaining frames and seconds. Any failure leaves the existing state intact.
3. During playback allow lookups, file reads, drafts, saves, team messages and fresh frames. `["route","status"]` retrieves the cursor. `["route","append",ID,C]` preflights and appends one or more recipes to that same active queue even during a manual hold. An edited source cannot change a queued copy. Repeated segments are intentional.
4. Spend each video slot's remaining ticks on the current mask. At a boundary consume leftover ticks in the next hold immediately. No automatic release, image conversion or model rendezvous at joins. Keep completed route evidence with before and after frame digests, end frame and author. Preserve partial progress separately.
5. On exhaustion or `["route","cancel",ID]` hold the exact resulting frame. Reject late or wrong IDs. Inspect the cue before starting another queue. Never allow a second controller, reset continuation or ghost input after leave. A pause that resumes the queue differs from cancellation.
6. Use `["route","play",NAME]` for one blocking segment or `["route","chain",A,B]` for a fixed blocking chain from pause. Return the endpoint screen. `["route","result",TEXT]` records what the player saw after a completed replay. The engine verifies inputs, the player checks the outcome.

The objective is a deathless uninterrupted attempt where the game permits it. Count actual emulator holds and game-menu pauses separately from continuous play. Never force a player to wait for a coach. If a queue needs 4 seconds of planning and decisions take 8 seconds, start with a longer verified stretch or ask the coach to scout ahead. Do not queue an uncertain branch simply to avoid a pause.

Reproduce the exact [20-frame diagnostic](../../examples/README.md) before enabling this facility on a real game.

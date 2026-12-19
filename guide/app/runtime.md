# Runtime and local protocol

## The first seat

Use a local supervisor, one game worker per independent game instance, a browser and a model dispatcher. Only the worker advances its game. The HTTP service validates and records requests, then passes typed messages over private pipes or a local socket. Models can take seconds to answer. Never wait for a model, database checkpoint, slow viewer or encoder while holding the clock lock.

```text
browser ── JSON requests + events ── supervisor ── commands ── worker
    ▲                                   │   ▲                   │
    └──── latest preview / recording ────┘   └── frames + PCM ───┘
                                        │
                               dispatcher ↔ persistent seats
                                        │
                          SQLite · player homes · Library
```

Generate stable opaque IDs. A **room** is a time-limited worker reservation. A **run** is one game assignment within it. A **seat** maps one frozen participant to a role and an optional controller port. For four independent attempts use four workers and one coach. For a local multiplayer game use one worker, a port map, a single coordinated frame step and one screen. Keep the coach out of the port map. Start with one room and one active run. Introduce simultaneous runs only after the [isolation tests](../verification.md) pass.

## Local browser boundary

Listen on `127.0.0.1` only. Use an OS-assigned port or probe 8785 and fall back to a free port. Print the exact URL. Serve HTML and API from that origin. Use a fixed expected Host including port, reject unrelated origins, never enable permissive CORS and require same-origin JSON requests with a custom header and a per-launch random nonce for writes. Embed the nonce in the initial same-origin HTML, keep it in memory and out of URLs, logs, media and persistent storage. Reject cross-site embeds and validate WebSocket origins if using them. No mutation through GET. Give the service private filesystem permissions. A loopback service assumes trusted local OS users. On shared machines prefer a per-user socket and a native shell. See [MDN on browser request protection](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/CSRF).

One human owns the installation. Do not build account, password, registration, email or recovery screens. Model access and OS permissions remain separate. Treat free text as text, never markup. Serve media by indexed IDs with an explicit content type, a fixed root and no arbitrary path parameter. Never accept a command, shell fragment, executable path or provider secret from a gameplay tool.

## Small service contract

Use JSON unless the representation is named. Serve these paths under `/api`. They describe the generated app. Return 201 for creation, 202 for queued work, 200 for completed reads or changes. Writes carry a unique request ID in `X-Request-ID`. Store the result per operation and request ID so a browser retry cannot start a second game. Reject reuse with a different body.

| Method and path | Request and result |
| --- | --- |
| GET /health | Version, ready flag, worker count, clock lag and available adapters. Redact paths and credentials |
| GET /games | Edition IDs, titles, platform, availability, controller and missing prerequisites |
| GET /teams | Team IDs, names, member IDs, roles and archived state. Include archived only on request |
| POST /rooms | `{"duration_s":1800}` → room ID, state and deadline |
| POST /rooms/{room}/runs | [Run request](../../examples/run.json) → run ID, frozen lineup and queue state |
| GET /runs/{run} | Revision, state, title, edition, time left, per-seat status, queue status, capabilities and most recent event number |
| GET /runs/{run}/events?after=42 | Ordered events with sequence greater than 42. Return last sequence and a resync marker if history was trimmed |
| GET /runs/{run}/seats/{seat}/frame | Latest image with frame number and capture time in response headers, no HTTP caching. Use 204 until available |
| POST /runs/{run}/command | `{"seat":1,"argv":["live","pause"]}` → accepted revision or a reason. Human commands take precedence |
| POST /runs/{run}/messages | `{"audience":"team","text":"Check the landing."}` → sequence and sender |
| POST /runs/{run}/end | Idempotent stop of that run. Other queued runs keep their order |
| POST /rooms/{room}/end | Stop active runs, cancel waiting entries, release reservation |
| GET /history | Final states, results, projected API cost, replay availability and evidence links |

For subsequent screens add scoped list, create and update operations for people, teams, lessons, tools and definitions. Use revision checks for concurrent edits. Represent conflicts as 409, invalid combinations as 422, blocked local access as 403 and unknown IDs as 404. An error body such as `{"code":"busy","message":"Seat 2 is still closing.","retryable":true}` is useful to both browser and builder. Keep raw exceptions in local diagnostics.

## Lifecycle and persistence

1. At admission, validate the [run contract](../../schemas/run.schema.json), model image support, budget, game digest, controller, role counts, saved effort and private memory policy. Require unique member IDs including coach. Use a transaction to acquire one unique lease per identity, check overlaps, reserve capacity and freeze the assignment. Roll back the whole request on failure.
2. Transition `queued → starting → playing → closing → complete`. Also support `cancelled` before play, `failed` on errors and `interrupted` after worker loss. Preflight assets and initialize workers before starting the run clock. Announce why a seat is waiting. Record room start, run start, first image, first input and any late join independently.
3. Use monotonic time for elapsed intervals and UTC timestamps for durable records. A paused game still consumes room and run time. Set the effective deadline to the earlier of the two deadlines. Extending a run must explicitly check room coverage. A reconnect inherits deadlines. It cannot restart the clock.
4. During play, publish events like [this example](../../examples/event.json). Assign a strictly increasing sequence within each run. Keep the emulator frame, event creation time and video presentation timestamp distinct. A spectator sees the buffered past. Messages use the originating event time.
5. On stop or leave, revoke control first, neutralize held buttons, stop leases, notify the coach, flush native saves when authorized, finalize media, reconcile usage, close subprocesses, and only then release identities and media leases. A single seat may leave voluntarily. Do not requeue that identity automatically.
6. On restart, reconcile orphaned workers and locks before admitting new work. Mark an unresumable game interrupted. Never replay unconfirmed inputs or relaunch a paid turn. Keep the last valid save and all completed evidence. Make close and crash recovery safe to repeat.

Suggested SQLite tables are `rooms`, `runs`, `assignments`, `active_members`, `events`, `requests`, `usage`, `artifacts` and `schema_version`. Use foreign keys, unique keys on `(run,seq)` and `(run,seat)`, and a primary key on `active_members.member_id`. Use short write transactions, busy timeouts and a serialized writer. Blob writes, subprocess startup and inference happen outside transactions.

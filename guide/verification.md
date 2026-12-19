# Acceptance checks

Record the result and evidence for each applicable row in the generated app’s build log. Mark unavailable dependencies and skipped checks explicitly. The first five checks establish first play. A diagnostic-only build cannot pass the real game or AI checks.

| Check | Method | Required observation |
| --- | --- | --- |
| Local launch | Start twice, then refresh Watch | One service or reported port conflict. Loopback only. No sign-in. Refresh preserves run and clock |
| Real game | Compare idle playback to a safe input and release | A player action changes the expected state. Attract-mode animation alone fails |
| Player and coach | Interleave two image-based conversations and a coach tip | Correct independent cue recall, visible game response, new coach observation and no coach input authority |
| Human override | Take over while a model is slow, then stop | Held buttons release. A late decision cannot act. The selected game is the only target |
| Handoff | Finish a persistent test, reopen its history and start a new session | Exact lineup, last verified cue, saved note and one credited lesson survive restart |

## Isolation tests

- Submit a duplicate start request and two simultaneous bookings sharing a participant across roles. Expect one committed start and a clear conflict. Try an expired lease, duplicate turn and another seat’s ID. None may advance a frame.
- Try writing outside the player home, importing a traversal member, a duplicate ZIP name and an oversized catalog. Expect rejection before extraction. Reject a wrong Host, unrelated Origin and missing nonce. Inspect browser traffic for credentials.
- Hash one three-byte fixture twice. Verify a single object. Change one byte in a disposable copy and confirm the mismatched reference fails. Verify a snapshot or clean run leaves the source unchanged. Exercise a persistent native save, orderly shutdown and restore in a separate home.
- Start two seats, leave one, then end a different game in the same room. Verify unaffected clocks, media and leases. Kill a test worker midway through a checkpoint. Restart twice and verify last valid save, interrupted history and no automatic paid retries.

## Timing and data tests

- Run the [calibration strip](../examples/README.md). Edit the saved route after enqueueing. Pause mid-hold and resume. Check the 20-frame result and reject stale appends. Reject a 630-frame route with 21 legal 30-frame holds. Validate the whole addition before applying any part.
- Read the Library, check and save another route and send chat while inputs advance. Verify no extra controller frame at joins. Compare frame indices, start and endpoint images with a blocking replay. Compare input traces too, since a matching image can hide a timing difference.
- Test [video](games/media.md) in solo, four-view and shared-screen modes. Verify one video encode, seat-specific audio, stable aspect, pause silence and no accumulated drift. Disconnect a viewer and simulate a slow recorder. Measure game speed and the model’s independent latest-frame age.
- Price the [usage sample](../examples/usage.json) at $0.0201. Submit it twice and count once. Try a missing report, output smaller than its reasoning subset and a reset between quota samples. Unknown usage stays visible. Check budget reservation under concurrent requests.

## Troubleshooting

| Symptom | Inspect first |
| --- | --- |
| Chat moves but gameplay does not | Actual accepted inputs, game focus, pause owner, stale lease, demo mode and control mapping |
| Coach reports events before the viewer sees them | Compare native frame and video timestamps. Align chat to the replay clock |
| One seat never starts | Provider concurrency, outstanding poll owner, model availability and startup failure. Preserve the session when retrying |
| Repeated greetings or rising time per call | Session identity, repeated prompt bytes, image history, cache reuse and prefill |
| Long silent periods | Pause ledger, blocking commands, queue underruns and inactivity. Silence alone cannot distinguish them |
| Input timing changes with viewers | Move encoding and network writes off the clock path. Check buffer bounds |
| Save appears missing | Effective memory mode, edition, save owner, native save command and previous checkpoint |
| Control continues after focus loss | Disable the desktop adapter until neutralization and target checks pass |

Finish with the local URL, one start and one stop command, the tested title and model, real versus simulated checks, data root and next unsupported capability. Avoid a dump of every log line.

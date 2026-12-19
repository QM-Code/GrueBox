# Persistent vision seats

## First seat

Bind an identity to an approved connection, a model ID and a supported effort setting. Inspect the connector's advertised capabilities. Test an image with an unpredictable visible cue and a single structured tool call before admitting a lineup. A text reply claiming vision proves little. Check that the actions actually reach the worker.

Reuse an existing authorized CLI session, a local inference server or a provider’s supported conversation API. Keep a different persistent session per `(run, role, member, seat)`. Players need image input, structured decisions and a way to retain context. The coach receives the objective, labeled views, teammate messages and a restricted response tool. Never give the coach a controller. A live model session and a durable player home solve different problems.

## The decision loop

1. On first contact provide the [school opening](school.md), role, short private index when allowed, edition goal, live capabilities and compact tool reference. Send a fresh seat image. Afterward send only new messages, the previous result and any requested image. Keep one ordered channel to each session.
2. One dispatcher polls a connection. Demultiplex by run, seat, role and identity. Run inference outside the game worker, with a concurrency cap measured on this connection. Preserve a conversation across turns even if a short-lived transport or coach observation ID changes.
3. Issue a bounded lease with session, increasing turn number, unpredictable lease ID and expiry. Build the [decision](../../examples/decision.json) envelope in the trusted client. Let the model choose only arguments and optional speech. Validate role, current session, expiry, turn, controls, input budget and pause state at execution. Reject stale or repeated submissions. Acknowledge once and send the outcome on the next turn.
4. A new human stop or takeover supersedes pending input. Ordinary coaching is advisory. Slow reasoning must leave the emulator, spectator feed, stop control and other seats responsive.
5. On a dropped connection resume the same session, reconcile the last acknowledged turn and request a fresh frame. If the provider lost the session, explicitly record a restart, rehydrate one compact checkpoint and verify state before further input. Bound retries by remaining time and cost. Release the seat if it cannot recover.

## Model adapter choices

| Available interface | What to implement and measure |
| --- | --- |
| Existing CLI agent with image and tool support | Start one long-lived agent process or supported session per identity. Supply a narrow local tool bridge. Return observations as tool results. Keep standard output for protocol messages, diagnostics separate |
| Stateful remote endpoint | Reuse its documented conversation ID or continuation handle. Record the effective model and cache telemetry. Check the provider’s retention and billing behavior before sending private images |
| Local inference with server slots | Assign one cache slot per active identity if supported. Keep the prefix stable, measure prefill on turn two and after other seats run, and reserve enough memory for simultaneous vision contexts |
| Chat endpoint expecting full history | Prove incremental reuse first. An HTTP keep-alive, loaded weights or a familiar answer alone cannot establish cheap context reuse. Mark it diagnostic-only for real-time play until warm measurements pass |

For an installed local Ollama server, discover installed models with `GET /api/tags` on its configured local origin. Probe `POST /api/chat` using the chosen model, `stream:false`, a user message with `images` containing the encoded crop and a tool schema for an allowed action. Preserve the assistant call and tool result in order. Inspect prompt and output evaluation counts and latency. [Vision input](https://docs.ollama.com/capabilities/vision), [tools](https://docs.ollama.com/capabilities/tool-calling) and [chat metrics](https://docs.ollama.com/api/chat) describe the wire format. A client-managed history can still repeat prefill. If reuse fails, retain the adapter for probes and select another connection for sustained play.

## Proof of persistence

Show a random two-symbol cue in image A, then remove it. Ask for the cue and a different visible feature from image B without resending A. Interleave a second identity with a different cue. Verify both replies, the number of sessions, warm input volume, time to first action, p50/p95 decision latency and [cost](costs.md). Repeat with the intended seat count. Compare p95 to the duration of a tested [route queue](play.md). Track first input separately from startup chat. Stop if it spends the trial repeating the prompt, watching a demo or missing every action window.

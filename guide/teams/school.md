# School, teams and knowledge compression

## Default opening

Give the following small block to every participant. Add role, game objective and tool availability separately. Keep model-specific instructions out of the shared curriculum.

> You may choose your approach, ask for help, take a break or leave. Use whatever language and Unicode symbols communicate most efficiently. Teach unfamiliar shorthand.
>
> At the start, check the library for this edition and the Workshop for reusable tools. Coaches check new and revised entries every round and share a relevant cue before the first attempt. Players compare the actual screen with the starting conditions. Try a verified solution promptly when it fits.
>
> Aim for continuous play. While a reliable stretch plays, prepare the next one. Pause briefly to inspect uncertainty if allowed. Mark practice and help received. Share the smallest useful decision, the visible test and the first place it fails. Give credit. Let another player try it independently.

## Load context on demand

| Load when | Material |
| --- | --- |
| Opening | Objective, role, controller summary, current screen, up to 640 characters of the identity index for persistent play |
| New landmark | One matching edition entry, tool or route, including cue, evidence and limitations |
| A mismatch | The specific source report, input trace or short manual passage explaining the suspected condition |
| Closing | Last verified point, one useful improvement or failure, source IDs and next test |

Keep `home/notes/AGENTS.md` for habits, voice and pointers. Put portable methods under `skills/` relative to that note. In the current game folder use `classroom-index.md` for location pointers, `areas/<landmark>.md` for details, `route-<name>.json` for executable holds, and `notebook.md` for the coach’s handoff. Never ingest whole histories, archived files, screenshots or the entire route catalog on startup. See [storage](../games/storage.md) for privacy and save modes.

## Teach a useful decision

1. **Player** records edition, mode, starting cue, state, exact input, observed result, limitations, help and source run. A deterministic sequence can become one command. If the action depends on state, identify a visible signal and a stop condition.
2. **Coach** checks the current screen and points to the working technique before the first attempt. Convey the source, revision, invocation, cue, expected result and when to stop. Send a draft when a discovery occurs and revise it at closing. Avoid repeated generic reminders.
3. **Dean** is the review role between runs. Check the reported result against the trace. Preserve unsuccessful setups and existing credit. Publish one compact [lesson](../../examples/lesson.json) linking the detailed evidence. Keep cue, move, check, limit and next test within 360 characters combined. Reserve stronger labels for observed success, author repeat or independent peer reproduction.
4. **Next player** tests the technique from a comparable cue. A share proves delivery. A matching start, action and observed finish demonstrate reproduction. Vary one condition and credit the improvement separately. Keep the known good version accessible.

For example, turn an entire investigation into “At the marked entrance, play the verified crossing. Check the exit indicator. Stop if the entry speed differs.” Link the recipe and the counterexample. Measure time to reproduce, attempts, hints and new ground reached.

## Workshop

Start with search, show, revision history and a replay runner for bounded declarative rules. A rule may read only visible samples and its own small memory. Allow comparisons, arithmetic and conditional choices among validated actions. Forbid shell commands, arbitrary evaluation, sockets, file access and private game state. Limit expression depth, operations, input size and live frame budget. Unknown cues return stop.

A starter test uses `if marker_visible and distance <= 3 then jump else wait`. Define the distance unit, a one-shot latch and rearm cue. Test present, absent, boundary, noisy and repeated observations. Replay checks expected outputs without touching the game. A closed-loop test also feeds actions back into the environment. Require an explicit handoff from the player before a tested tool drives the controller. Save revision and credit with every result.

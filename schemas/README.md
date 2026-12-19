# Contracts

Load only the object you are implementing. Use JSON Schema Draft 2020-12 with format checking. These documents describe the portable local subset. Unknown runtime capabilities stay disabled.

| Object | Example | Checks beyond JSON Schema |
| --- | --- | --- |
| [Run](run.schema.json) | [One player and a coach](../examples/run.json) | Resolve every ID against the live installation. Require distinct identities and the authorized saved settings. Require snapshot ID only for snapshot mode and a participating save owner for a shared writable game |
| [Decision](decision.schema.json) | [Start a queue](../examples/decision.json) | Bind the lease to one role. Players get advertised argv and turn commands. Coaches can message or leave. Never dispatch a generic argv array as a system command |
| [Route](route.schema.json) | [Approach](../examples/route.json) · [Return](../examples/return.json) | Verify allowed combinations, printable cue, ≤600 total frames and ≤8 KiB. This subset handles digital buttons |
| [Event](event.schema.json) | [Finish](../examples/event.json) | Require monotonic sequence and valid seat membership. Check kind-specific detail before acting on it |
| [Lesson](lesson.schema.json) | [Credited decision](../examples/lesson.json) | Check the referenced event, matching author, evidence, edition and combined 360-character rule |
| [Usage](usage.schema.json) | [Synthetic rate card](../examples/usage.json) | Dedupe requests, require disjoint cache buckets within input and reasoning within output. Keep unknowns null |
| [Manifest](manifest.schema.json) | [PYZM root](../examples/manifest.json) | Verify actual ZIP members, platform, catalog counts, object and core hashes before use |
| [Catalog](catalog.schema.json) | [Database rows](../examples/catalog.json) | Join all foreign IDs and serialize metadata objects into SQLite TEXT. Preserve the [column order](../guide/games/storage.md) |

The worked example uses synthetic identities, rate data, an inert three-byte test object and a fake lease. Use the diagnostic adapter only. A structurally valid document alone grants no access.

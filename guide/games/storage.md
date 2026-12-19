# Installations, packages and private state

Keep three things separate. The catalog tells you **what** a game is. The installation registry tells this machine **how** to launch it. The player's home stores **what changed**. Rebuilding the catalog must leave the last two intact.

## Filesystem

Pick an application data root in the human’s profile. Use a private directory under the platform's application-data location. The service should print its resolved root in the local build notes. The tree below is relative to that root.

```text
mods/<module>/<module>.pyzm                  immutable module catalog
engines/<platform>/<revision>/              trusted local runtime and license
state/registry.sqlite3                      installation, people, teams and runs
state/game-objects/<first-two>/<sha256>     immutable content, one file per digest
state/media-cache/<digest>/                 verified derived or extracted media
state/people/<member>/home/notes/AGENTS.md  concise private index
state/people/<member>/home/notes/skills/    transferable private techniques
state/people/<member>/games/<platform>/<edition>/
    areas/   saves/   route-*.json   notebook.md
state/library/<platform>/<edition>/         credited lessons and immutable revisions
state/workshop/<tool>/<revision>/           bounded rules and replay cases
state/runs/<run>/                           assignment, events, usage and recording
state/runs/<run>/seats/<seat>/              temporary overlays, input log and frames
```

Use stable IDs for directories. Display names can contain any language, change and collide. Resolve all relative paths beneath the authorized directory. Reject absolute paths, dot components, symlink escapes, device files and cross-seat references. Do not index an entire home folder. Keep a file-picker or explicit import roots. Credentials stay in the user's approved provider client or OS store.

## Fast path for an existing game

Create an installation record with a stable ID, adapter, source locator, detected build, controller, capture permission, supported actions and last health result. Record a Steam app ID and installation selection or a user-approved executable and argument vector. A changed path is a repairable locator error. Recheck the build and mark old routes unverified on change. Do not copy a Steam library into object storage. A standalone cartridge can initially have a direct read-only path and a verified media digest.

## Publish an immutable object

1. Stream the original bytes into an exclusive temporary file on the destination filesystem while computing SHA-256 and byte count. Use bounded chunks. Compare any supplied digest and size. The hash identifies those exact bytes, including headers.
2. Flush and sync the temporary file. Resolve the destination using exactly 64 lowercase hexadecimal digits, with the first two as a shard. Publish create-only, for example with a same-filesystem hard link from the temporary file. If the destination exists, verify its contents before reuse. Sync the containing directory on supporting filesystems and remove only the temporary name. An invalid existing object is a repair condition.
3. Publish references after the bytes are durable. Keep immutable files read-only. Never modify a hard-linked original. Install a replacement package on a new inode, verify it, then atomically change the catalog reference. Retain old references for running games and reproducible replays.
4. Lease derived media until the last worker closes. Cache by digest and transformation revision. Clean only expired unleased derivatives. For object cleanup compute reachability from **all** installed and pinned packages, runs, user assets and backups. Produce a dry-run list and preserve originals.

The three ASCII bytes `abc` without a newline hash to `ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad`. Both imports should resolve to the same file under `state/game-objects/ba/`. This fixture cannot boot a console.

## Build a PYZM

A GrueBox .pyzm is a ZIP archive. Read it as data. For the common v5 single-core cartridge layout put **one** `gruebox.json` at the ZIP root beside `games.sqlite3`, `controllers.sqlite3` and `extras.sqlite3`. See the [manifest specimen](../../examples/manifest.json), [schema](../../schemas/manifest.schema.json) and [catalog rows](../../examples/catalog.json). The example is a synthetic calibration module for the generated application. The core digest is a fixture. A production module needs its actual platform ID, compatible runtime, metadata and real checksums.

| Database and table | Ordered columns |
| --- | --- |
| games.sqlite3 → games | id, name, description, resource, icon, manual, release, metadata, notes, region, collection |
| controllers.sqlite3 → controllers | id, name, instructions, metadata |
| extras.sqlite3 → extras | id, parent, name, description, resource, mimetype |

Use SQLite TEXT columns and a unique non-null primary key `id` in each. Require non-null values except game icon, manual, release and region. Write metadata as a JSON object serialized once into TEXT. Resource, icon and manual use bare SHA-256 strings when present. Use `main` or `extras` for collection and SQL NULL for unknown region. Join `games.metadata.controller` to the controller ID. Each extra's parent is a game ID. Build an empty extras table when needed. Create the databases in a staging directory, commit and close them, run integrity and referential checks and include no WAL or journal sidecars. Compress the files themselves at the root, without a wrapping folder.

For a packaged single software core include `emulators/libretro.so`, its license, provenance, applicable corresponding source and build instructions. Verify its hash against the manifest and require an explicit trust decision before loading native code. A simpler private installation can map a manifest to a separately trusted local core in the installation registry. Mark this as a local variant. Existing v5 platform readers can require particular filenames, platform IDs, BIOS records, core variants, discs and controller metadata. This minimal profile does not claim universal import compatibility. Keep dependencies and private firmware out of a public guide.

## Read and verify

Reject duplicate member names, traversal, symlinks, ambiguous root manifests and excessive member counts or expansion sizes. Do not execute setup scripts from imported archives. Open staged catalogs read-only with extension loading disabled, validate column order, field types, uniqueness, object paths, controller references, hash and size. Bound the work. Check manifest counts against rows. Treat unsupported profiles as unavailable with a specific missing capability. For multi-disc editions preserve relative track names and order in a verified bundle. Pin both the archive digest and the selected game resource plus runtime, BIOS and configuration fingerprints in the run.

## Save policies and recovery

- **Clean** starts with an empty private overlay. Discard it on close.
- **Snapshot** copies a consistent, quiescent source into a new overlay. Changes stay there. No writeback.
- **Persistent** leases one identity and edition. Stage native save updates and validate size and format. Sync and atomically replace the previous known-good file, retaining a recoverable prior version. A shared console has a named save owner. Notes remain per participant.

Native saves, emulator states, screenshots, route inputs and recordings are distinct. A desktop game using global or cloud saves may not support isolation. Disable unverified policies and require the human to choose a safe profile. Never imply an overlay protects an external save path.

Back up the registry with the SQLite backup API, checkpoint quiet player homes, Library, Workshop and pinned media together, and record schema version and digests. Restore into an empty root, verify hashes and launch a disposable test before switching roots. Keep the last verified backup through migrations.

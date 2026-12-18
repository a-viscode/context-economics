# Version history

One folder per release. The repo root always holds the current version; these folders are immutable snapshots kept for the record.

Rules:
- Folder name = the exact version string, e.g. `v1.1.1`, `v1.2.0`.
- Copy, never move: a snapshot is frozen once written.
- Each snapshot carries its own README, CHANGELOG, LICENSE, package.json, src, test, examples — the repo as it shipped on that date.
- A later release lands as `version-history/<version>/`, and the repo root moves to that version. No snapshot folder is created for an unreleased or deferred version.

Current snapshots:
- `v1.1.1` — previous measured code/data release; its files are untouched.
- `v1.2.0` — current release (18 December 2026), documentation and research data only. Its snapshot also includes the final research update, roadmap and `.gitignore`. It changes no cache code, tests, examples or historical measurements; the measured code and data remain those of v1.1.1.

v1.1.2 (seven-day data snapshot and controlled cache-evidence pack) remains deferred and incomplete. No v1.1.2 snapshot exists; it would land as `version-history/v1.1.2/` only if released. The planned Obsidian vault, RAG and memory-hygiene lane formerly discussed as v1.2.0 is now v1.3.0.

# Changelog

Measured releases of this repository. A version changes when the measurements or
the code they describe change; the date is the day the data was extracted.

## Unreleased — 2026-12-18

Documentation and metadata only. No cache code, tests, examples or historical snapshots changed.

- Repository renamed to **`context-economics`** (**Context Economics**), formerly `Prompt-Cache-Optimization-Billed-vs-Unbilled`. The package name `prompt-cache-ordering` and version **1.2.0** are unchanged for continuity.
- `ROADMAP.md` revised later on 18 December 2026: v1.4.0 supervisory delegation keeps **backup bundled in that lane**; the new v1.5.0 covers planned **Custom Compaction rules and time models**; the conditional backup-only v1.5.0 lane is removed. No measured outcomes are claimed for the planned lanes.
- `README.md` updated to note the new repository name and the revised roadmap scope.
- The `version-history/v1.2.0/` snapshot remains immutable at its release-day content; the existing `v1.2.0` tag is unchanged.

## 1.2.0 — 2026-12-18

Documentation and research-data release only. Current version: **1.2.0**. No cache code, tests, examples, or historical measurements changed. This release does **not** complete or claim the deferred **v1.1.2** controlled cache-evidence pack, and no v1.1.2 snapshot exists.

### Added

- `RESEARCH-UPDATE-2026-12-18.md` — research notes: T0 instrumentation parity, the new-session pilot, the seven-day retrospective baseline, billing limits and a single-session field observation. These are provisional or observational unless the note explicitly labels them otherwise.
- `ROADMAP.md` — the deferred v1.1.2 evidence pack, the current v1.2.0 research-data release, and the planned v1.3.0–v1.4.0 and conditional v1.5.0 lanes, each labeled by status. The v1.3.0 section adds an Obsidian vault integration outline: configuration/folder contract, cache-safe injection, write-back/maintenance, and installation/usage notes, all planned and unmeasured.
- `.gitignore` — ignores local artifacts; no generated files are published.
- `version-history/v1.2.0/` — immutable snapshot of this documentation/research-data release as shipped.

### Changed

- `package.json` — version 1.2.0; no other field changed.
- `README.md` — added links to the research update and roadmap near the top, listed both documents under repository contents, and identified v1.2.0 as the current research-data release while the measured code/data release remains v1.1.1.
- `version-history/README.md` — records v1.2.0 as current alongside the untouched v1.1.1 snapshot and notes that v1.1.2 would land only if released.
- No cache code, tests, examples or historical v1.1.1 measurements or snapshots were changed.

### Deferred

- The v1.1.2 seven-day data snapshot and controlled cache-evidence pack remain deferred and incomplete; v1.1.2 is not released or claimed.

## 1.1.1 â€” 2026-12-10

### Measured

- Replaced the four-day window with the 2026-12-04 â†’ 2026-12-10 export (UTC+7).
  Four days carry usage, three have no rows and are shown as absent.
- Window: 4,517 requests Â· 946,909,533 prompt tokens Â· 930,247,808 cache hits Â·
  16,661,725 cache misses Â· 4,604,380 output tokens Â· 98.2% hit ratio.
- Billed Â¥53.1851 CNY and $1.9657 USD. The two wallets are kept apart; no total
  across currencies is stated.
- Per-day rows for 2026-12-07 â€¦ 2026-12-10. 2026-12-10 is the export's last day
  and is partial.
- Regenerated `examples/week-billing.csv` from the same export, one row per price
  tier, so `node examples/reconcile.mjs examples/week-billing.csv` reproduces the
  window: 17.1Ã— on the yuan wallet (Â¥908.7766 â†’ Â¥53.1851) and 22.3Ã— on the dollar
  one ($43.7531 â†’ $1.9657).

### Corrected against 1.1.0

- 2026-12-09 is withdrawn as published: 1.1.0 printed 25.7M hit tokens and
  Â¥1.8764 for the day; the closed day is 71.5M hit tokens and Â¥3.5728. Same day,
  same boundary, same prices â€” a restatement, not a lost saving.
- "three days carry data" â†’ four days carry data.
- "98.0% of prompt tokens were cache hits" â†’ 98.2%.
- "16.5Ã— on the yuan wallet" â†’ 17.1Ã—. "22.3Ã— on the dollar one" is unchanged.
- The window total (Â¥53.1851) is higher than 1.1.0's Â¥38.1257 because the window
  is more complete, not because a token got dearer. The 2026-12-08 miss line
  (10,178,736 tokens, 97.6%) is still the weakest day; it recovers to 98.8% on
  2026-12-09 and 2026-12-10.

### Changed

- `package.json` version 1.1.1.
- README: the four-day section, and a "What changed since 1.1.0" cross-check.
- Author credit uses the A_Viscode brand link only; no other content changed.

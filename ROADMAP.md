# Roadmap — 18 December 2026

Current package version in this repository: **1.2.0**, the research-data release shipped on 18 December 2026. That release is documentation and research only: it does not change cache code or measurements. **v1.1.1** remains the previous measured code/data release. **v1.1.2** is the deferred, incomplete controlled cache-evidence pack and is not shipped or claimed. The lanes after v1.2.0 are **not shipped**; v1.3.0, v1.4.0 and v1.5.0 are planning lanes, with no measured results claimed here. For the current evidence and its limits, see the [research update](RESEARCH-UPDATE-2026-12-18.md).

This roadmap was revised later on 18 December 2026. The repository is now **Context Economics** (`context-economics`), renamed from `Prompt-Cache-Optimization-Billed-vs-Unbilled`; the package name `prompt-cache-ordering` and version **1.2.0** remain unchanged. The immutable `version-history/v1.2.0/` snapshot retains the release-day roadmap and is not edited by this revision.

## At a glance

| Lane | Status | Scope |
|---|---|---|
| v1.1.1 | Previous measured code/data release | Existing ordering, guards, reconciliation example and historical measurements. |
| v1.1.2 | Deferred, incomplete — not shipped | Seven-day data snapshot plus controlled cache-evidence pack; no snapshot exists. |
| v1.2.0 | Current release — shipped 18 December 2026 | Research-data update: research notes and roadmap only; no cache code or measurement change. |
| v1.3.0 | Planned, not shipped | Obsidian vault, RAG and memory hygiene (formerly discussed as v1.2.0; shifted because v1.2.0 is this research-data release). |
| v1.4.0 | Planned, not shipped | Supervisory delegation, with backup kept bundled in this lane. |
| v1.5.0 | Planned, not shipped | Custom Compaction rules and time models. |

## v1.1.2 — seven-day data snapshot and controlled cache-evidence pack

**Status: deferred and incomplete — not shipped or claimed.** v1.2.0 is a documentation/research-data release and does not complete this pack. No `version-history/v1.1.2/` snapshot exists; it would land as `version-history/v1.1.2/` only if released.

What is still missing is listed in the [research update](RESEARCH-UPDATE-2026-12-18.md#still-unverified--why-v112-is-deferred): true cold T1 with a nonce before every other byte (5 runs), a controlled 5-run T2 sample, T3 idle decay, T4/T5/T9 compaction runs, T6 A/B control, a fresh provider billing export for the seven-day window, and fingerprint-boundary refinement. The T0 parity check, new-session pilot and retrospective baseline are useful inputs, but they do not complete that pack.

## v1.2.0 — research-data update (current release, 18 December 2026)

**Status: shipped 18 December 2026.** Documentation and research-data release only: adds the research notes and this roadmap, README links and contents, version-history rules and the immutable `version-history/v1.2.0/` snapshot. It changes no cache code, tests, examples or historical measurements; the measured code and data remain those of **v1.1.1**. It does not complete or claim the deferred v1.1.2 controlled cache-evidence pack.

## v1.3.0 — Obsidian vault, RAG and memory hygiene

**Status: planned, not shipped.** This lane was formerly discussed as v1.2.0; it is shifted to **v1.3.0** because v1.2.0 is this 18 December 2026 research-data release. Planned work is to apply the same measurement discipline to the memory lanes that shape the prompt:

- keep stable anchors and system instructions in the prefix;
- place retrieved slices and volatile memory at the tail;
- use cold-tier pruning and duplicate/memory-hygiene maintenance to keep the default working set lean, so history is reached deliberately rather than injected into every request.

No v1.3.0 token counts, hit ratios, savings or other measured outcomes are claimed. The work is grounded in early vault history, not in a completed measurement of this lane; it is planned only, with no measured outcome.

**Early motivation.** The 7 December 2026 vault record shows memory work already joining retrieval to prefix ordering: `vault-memory` 1.3.0 brought an anchors prefix and dependency-free hybrid contextual retrieval (synonyms, fuzzy matching, BM25; 16/16 tests in that work). The cache-strategy note from the same day placed stable anchors in the system prefix and volatile memory slices after the system message so retrieval would not invalidate the cached prefix, while warning that mid-session context compaction could cause a large miss.

A memory-consolidation design dated 8 December 2026 — recorded as **proposed, not built** — identified the related defect: duplication across tiers meant one decision could compete with copies of itself in retrieval, and raw history was indexed alongside living notes. It proposed one home per fact, a cold index over bodies that remain reachable by deliberate recall, and no deletion. That is design and maintenance history, not evidence that v1.3.0 outcomes have been measured.

### Obsidian vault integration (planned for v1.3.0, not measured)

**Status: planned only.** Nothing in this integration is shipped or measured in v1.2.0, and no cache result is claimed. The design uses a plain Markdown Obsidian vault that the host-only `@ashua/vault-memory` bundle reads and writes directly — no Obsidian API and no embedding service. Open the same folder in Obsidian for graph, search and manual editing.

**Configuration and folder contract.** Set `vaultRoot` to the vault folder; folder names are configurable. Defaults:

- `00_Anchors/` — stable, read-only anchors; never written automatically.
- `01_Projects/` — project notes and task ledgers.
- `02_Weekly_Memory/` — daily digests, decisions, session archives and briefs.
- `_pruned/` — cold copies; nothing is deleted.

`searchExclude` keeps `01_Projects/delegated`, `_pruned`, `02_Weekly_Memory/sessions` and `02_Weekly_Memory/briefs` out of default retrieval. Cold bodies stay reachable by deliberate recall.

**Cache-safe injection.**

- Anchors live in the stable system-prompt prefix and are never auto-written. A prefix-shift guard fingerprints the anchors before each send and flags mid-session edits (`grew`, `shrank`, `rewritten`).
- Retrieval slices are volatile tail context, rebuilt once per user turn (`sliceRefresh: 'turn'`) and reused across that turn's steps. They are bounded by `maxSliceTokens: 600` and use hybrid contextual BM25, synonym expansion and bounded fuzzy matching — no embeddings.
- The active task ledger `[TASK]` is injected every turn; a short `[BRIEF]` is injected only on a new session's first step. Both stay at the tail and never enter the system prompt.

**Write-back and maintenance.** A zero-model-call turn digest and deterministic decision capture write back to the vault; `/remember` and `/recall` handle explicit memory, session archives preserve readable notes, and long subagent reports are spilled to a file and trimmed in the prompt. Weekly maintenance/hygiene moves stale or duplicate material to `_pruned/` with no deletion, keeping the default working set lean.

**Installation and use.** Configure `vaultRoot` and the folder directories, load the bundle as a DSH host bundle, then open the same folder in Obsidian. These are usage notes for the planned lane, not evidence of a measured cache benefit.

## v1.4.0 — supervisory delegation

**Status: planned, not shipped.** Planned scope is supervisory delegation, with **backup kept bundled in this lane**. No separate backup-only lane is planned now. Details are to be specified; no measured result is claimed.

## v1.5.0 — Custom Compaction rules and time models

**Status: planned, not shipped.** Planned scope: custom rules for when and how context is compacted, and models for time-dependent effects in long sessions.

Existing evidence already suggests that compaction rewrites history and can trigger a one-time re-prime, and that cache/context economics depend on time (idle gaps, cache lifetime and session age). No rules, model details, numbers or measured outcomes are claimed for this lane yet; design and acceptance criteria are to be specified.

## How we got here

Dates are WIB. Early entries are grounded in cold-storage daily notes and the repository's own record; later hygiene facts come from vault maintenance records.

- **7 December 2026 — vault retrieval and anchors groundwork.** The cold-storage record notes `vault-memory` 1.3.0 with an anchors prefix and contextual retrieval (synonyms, fuzzy matching, BM25). The cache-strategy work from the same day put stable anchors in the system prefix and volatile memory slices after the system message, and flagged mid-session compaction as a source of large misses.
- **8 December 2026 — sanitized repo built, with a measured hour behind the opening arithmetic.** The cold-storage digest at 04:57 records the first `prompt-cache-ordering` build as 8 files, 11/11 tests passing and zero personal data. The measured 04:00 billing-hour analysis was priced earlier that morning and became the README's opening arithmetic. The repo was moved into the sanitized publishing folder later the same day. The historical figures in the README remain untouched.
- **9–10 December 2026 — week update and v1.1.1 corrections.** Repository history records the week-window update dated 10 December as v1.1.1: four of seven days carry data (10 December partial), and the earlier 9 December hit-token figure was withdrawn and restated. The cold-storage copies for 9–10 December were not present for this update, so this entry comes from the repository's own README and CHANGELOG, not from a recovered cold note.
- **16–17 December 2026 — memory hygiene and consolidation work.** Vault maintenance records show an archive-only vault reorganisation with a manifest and memory-retrieval quality work targeting repeated and near-duplicate turns on 16 December. On 17 December a mid-week hygiene pass applied protected-store, continuation-split and minimal-tag rules and reported 30 sections split across 22 notes. These are maintenance facts, not measured cache improvements.
- **17 December 2026 — T0 pilot and the new-session finding.** An independent probe matched the existing usage logger token-for-token on six pilot requests across four fresh sessions. New sessions' first requests already hit 22,528 shared-prefix tokens (~84.2–84.5%), showing that a new session is not necessarily a cold start. True cold T1 required a nonce at the top and had not run; the pilot was provisional and the full v1.1.2 pack remained incomplete.
- **18 December 2026 — research update published as v1.2.0; evidence pack still deferred.** In one running session, a fresh volatile block placed early in the prompt drove one step to 17.9% hit (22,528 hit / 103,154 miss); the next step recovered to 98.5%, and the 26-step cumulative ratio was 92.6%. This was a single-session observation, not controlled. The research update and roadmap were published as **v1.2.0** (documentation/research data only; package version now **1.2.0**). The v1.1.2 controlled evidence pack remains deferred and incomplete, and no v1.1.2 snapshot is claimed.
- **18 December 2026 (later) — roadmap revised and repository renamed.** The roadmap was revised to extend the planning lanes to a new v1.5.0: v1.4.0 supervisory delegation keeps backup bundled in that lane, and v1.5.0 now covers Custom Compaction rules and time models, replacing the conditional backup-only lane. The repository was renamed from `Prompt-Cache-Optimization-Billed-vs-Unbilled` to **`context-economics`** (**Context Economics**). Package name `prompt-cache-ordering` and version **1.2.0** are unchanged; the immutable `version-history/v1.2.0/` snapshot retains the release-day roadmap.

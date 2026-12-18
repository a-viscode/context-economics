# Research update — 18 December 2026

Status: research-data release **v1.2.0** (18 December 2026) — documentation and research only. It does **not** complete the deferred **v1.1.2** controlled cache-evidence pack; no cache code or cache-algorithm change, and no v1.1.2 release or version-history snapshot, is claimed. The v1.1.2 evidence pack remains incomplete and deferred; the [roadmap](ROADMAP.md) records the planned lanes.

## Outcome first

- Cache reuse remains large in ordinary retrospective traffic: **98.67% of prompt tokens over the seven-day record were hits**. This is a retrospective, mixed-traffic baseline, not a controlled result.
- “New session” did not mean “cold cache.” Across four fresh pilot sessions, the first request already hit **22,528 shared-prefix tokens**, about **84.2–84.5%** of its roughly 26.7k-token prompt. This is provisional: true cold runs with a nonce before every other byte have not been run.
- A single running session showed how expensive an early prefix change can be: context re-assembly placed a fresh volatile block early in the prompt, one step hit only **17.9%**, and the next step recovered to **98.5%**. That is a one-session field observation, not a controlled experiment.
- The evidence needed to release v1.1.2 does not exist yet. No v1.1.2 release or version-history snapshot is claimed.

## T0 instrumentation pilot

An independent probe was compared with the existing usage logger on **6 pilot requests across 4 fresh sessions**. On every one of the 6 rows, the hit, miss and output token counts matched exactly. The probe stores usage counts and fingerprints, not prompt text.

Status: instrumentation parity passed on this pilot sample and remains provisional for the full evidence pack. A fingerprint caveat also remains: the current prefix fingerprint hashes the prompt before the newest message, including session-specific scaffold. It is a prompt-variant fingerprint, not yet a fingerprint of only the provider-cached prefix.

## New-session pilot (provisional)

Four fresh sessions were observed: two T1-style first-request runs and two T2 warm-fresh-session runs, with one follow-up turn in each T1-style session.

| Request | Prompt tokens | Hit tokens | Miss tokens | Hit ratio |
|---|---:|---:|---:|---:|
| First request, T1-style (2 sessions) | 26,675–26,699 | 22,528 | 4,147–4,171 | 84.4–84.5% |
| First request, T2-style warm fresh session (2 sessions) | 26,675–26,744 | 22,528 | 4,147–4,216 | 84.2–84.5% |
| Second turn in the same T1-style session (2 turns) | 29,170–29,203 | 26,624 | 2,546–2,579 | 91.2–91.3% |

The shared system prompt, anchors and tools from earlier sessions were already warm, so a fresh session's first request still received the shared-prefix hit. T1-style and T2-style looked similar here. T2 had only **2 runs** and did not demonstrate an advantage over T1. True cold T1 requires a nonce before every other byte; that nonce injection was not yet implemented or run for these requests, so these are provisional T1/T2 numbers, not the final T1 result.

## Seven-day retrospective baseline

Window: **WIB 2026-12-11 through 2026-12-17** (17 December was partial at extraction). Population: **one model route (`deepseek-flash`)**, with **5,623 main requests** and **15 non-main rows excluded**.

| Segment | Requests | Token-weighted hit | Median request | Other measures |
|---|---:|---:|---:|---|
| All main requests | 5,623 | 98.67% | — | Daily weighted hit 97.64–99.40%; daily average prompt ~134k–360k tokens |
| Ordinary requests (not turn 1 / step 1) | 5,582 | 98.69% | 99.74% | Average prompt ~286,757 tokens |
| First requests in new sessions | 49 requests / 49 sessions | 66.5% | 77.2% | p10 4.3%; worst 3.2% |

First requests of new sessions were much more variable than the steady state: half hit at least 77.2%, while the worst hit only 3.2%. The ordinary-request line is the steady state this baseline describes.

This is a **retrospective baseline over mixed traffic** — real sessions, subagents and tests, not a controlled comparison. It is a reference line, not proof that one ordering change caused the ratio.

## Billing status

**No fresh provider billing export for 2026-12-11 through 2026-12-17 was available** when this update was prepared. The seven-day retrospective baseline above is therefore **not reconciled against provider billing**, and no baseline billing reconciliation is claimed.

The only export available was the older 2026-12-07 through 2026-12-10 export already represented in `examples/week-billing.csv`. In a cross-check against usage logs, only **2026-12-09 matched exactly**. The other days differed in coverage or snapshot timing: the log started after the beginning of 7 December, and the export was taken during 10 December. Those are coverage differences to name, not evidence of logger error.

## Field observation — 18 December (single session, not controlled)

In one running session, context re-assembly placed a fresh volatile block early in the prompt. At turn 2, step 1, the step logged **22,528 hit tokens and 103,154 miss tokens**, a **17.9% hit ratio**. The next step hit **126,208 of 128,176 prompt tokens (98.5%)**, and subsequent steps settled at **98–99.7%**. Across **26 steps**, the session accumulated **2,411,264 hit tokens and 193,692 miss tokens**, a **92.6% cumulative hit ratio**.

Interpretation: a cache matches a prefix. A changed block early in the prompt can re-prime the conversation behind it even when much of the later content is unchanged. Keep handoff and volatile context at the tail; keep the system prompt, tools and standing references stable at the front. This is **one session's field observation**, not a controlled experiment and not a general estimate of how often this happens.

## Still unverified — why v1.1.2 is deferred

| Evidence item | Status |
|---|---|
| True T1: nonce before every other byte, 5 runs | Not yet run. The current T1-style results are new-session requests against a shared warm prefix, not true cold starts. |
| T2: controlled warm-fresh-session median and worst case, 5 runs | Pilot has only 2 runs. |
| T3: idle-gap decay | Not yet tested. |
| T4 / T5 / T9: compaction cases | Not yet tested. |
| T6: A/B control | Not yet tested. |
| Fresh provider billing export for 2026-12-11 through 2026-12-17 | Not yet available; baseline not reconciled. |
| Fingerprint-boundary refinement | Current fingerprint includes session-specific scaffold, so it is not yet provider-cached-prefix-only. |

The same pilot report also lists **T8 topic switch** as not yet tested. These gaps are why the v1.1.2 seven-day data snapshot and controlled cache-evidence pack remain deferred and incomplete, and why no v1.1.2 release or snapshot is claimed. The current release is **v1.2.0**, a documentation/research-data update only; the measured code and data remain those of **v1.1.1**.

The planned memory, delegation and conditional backup lanes are described in [ROADMAP.md](ROADMAP.md), including the planned [Obsidian vault integration](ROADMAP.md#obsidian-vault-integration-planned-for-v130-not-measured) under v1.3.0. They are planned only, not measured outcomes. See [CHANGELOG.md](CHANGELOG.md) for the v1.2.0 research-data release entry.

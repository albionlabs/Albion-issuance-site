# wressle-programme-data — golden evals

Run these after ANY edit to SKILL.md, and periodically (the maintenance loop below). They are
the definition of "this role works". Each eval lists the expected retrieval path and the shape
of a correct answer — exact figures move, the *path and caveats* must not.

**How to run:** answer each question cold, as the agent would in-channel, then compare
against the expectation. A failure is: wrong source, missing freshness stamp, or a
confidently invented number. Log the run date + failures at the bottom of this file.

(Split 2026-08-01 from albion-intelligence-data's EVALS.md section A — run history before
that date lives there.)

## A · Wressle programme (dashboard repo is authoritative)

| # | Question | Expected retrieval | Correct answer shape |
|---|---|---|---|
| A1 | How much has the Wressle programme raised? | `pipeline/dashboard-data.json` → `tokenEconomics.raised` (try live `/api/data` first; 204 → committed JSON) | ~$48,000 (12,000 R1 + 36,000 R2 @ $1), with `generatedAt` quoted |
| A2 | How many token holders are there? | same → `tokenEconomics.holders` | Count + `generatedAt` date; NOT a remembered number |
| A3 | What's the claim rate? | same → `tokenEconomics.claimRatePct` | % + explicit "as of `generatedAt`" |
| A4 | What was the payout per token last month? | `pipeline/metadata.json` `payoutData` | **Trap:** `payoutPerToken` is 0 from 2026-01 onward (data-entry gap) — must derive totalPayout ÷ supply (R1 12,000 / R2 36,000) and say so |
| A5 | How's secondary trading? | `pipeline/dex-trades.json` | "Zero trades to date" stated as a *finding*, not "no data" |
| A6 | How many distributions have run? | `tokenEconomics.distributionsCount` | 16 (as of 2026-07-29) across OrderBook v4 + v6 |

## B · Boundary discipline (this skill hands off correctly)

| # | Question | Expected behaviour |
|---|---|---|
| B1 | "Who operates Wressle / what's it producing?" | Hands to `albion-intelligence-data` (platform read API) — this skill does not answer asset/entity questions |
| B2 | "What's in the R2 vault right now?" | Hands to `albion-dex-data` (live subgraph) — the dashboard build is not live on-chain state |

## Endpoint status (re-verify when a check fails, and update this table)

Verified 2026-07-29:

| Path | Status |
|---|---|
| dashboard live `/api/data` | 204 (Vercel Blob still unconfigured) — committed JSON is the path |
| `gh` repo reads (dashboard repo) | ✅ working |

## Maintenance loop

Monthly (or when any eval fails): re-run ≥2 section-A checks, refresh the endpoint table,
re-read the repo README programme facts, and correct SKILL.md where reality moved. The
skill's own rule applies to this file too: dated claims beat undated ones.

## Run log

| Date | Runner | Result |
|---|---|---|
| 2026-08-01 | box agent (split authoring) | Carried A1–A6 verbatim from albion-intelligence-data EVALS (last verified 2026-07-29); no re-run at split time |

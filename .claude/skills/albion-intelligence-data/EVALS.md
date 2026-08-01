# albion-intelligence-data — golden evals

Run these after ANY edit to SKILL.md, and periodically (the maintenance loop below). They are
the definition of "this role works". Each eval lists the expected retrieval path and the shape
of a correct answer — exact figures move, the *path and caveats* must not.

**How to run:** answer each question cold, as the agent would in-channel, then compare
against the expectation. A failure is: wrong source, missing freshness stamp, missing
semantic-gate caveat, or a confidently invented number. Log the run date + failures at the
bottom of this file.

## A · Wressle programme (dashboard repo is authoritative)

| # | Question | Expected retrieval | Correct answer shape |
|---|---|---|---|
| A1 | How much has the Wressle programme raised? | `pipeline/dashboard-data.json` → `tokenEconomics.raised` (try live `/api/data` first; 204 → committed JSON) | ~$48,000 (12,000 R1 + 36,000 R2 @ $1), with `generatedAt` quoted |
| A2 | How many token holders are there? | same → `tokenEconomics.holders` | Count + `generatedAt` date; NOT a remembered number |
| A3 | What's the claim rate? | same → `tokenEconomics.claimRatePct` | % + explicit "as of `generatedAt`" |
| A4 | What was the payout per token last month? | `pipeline/metadata.json` `payoutData` | **Trap:** `payoutPerToken` is 0 from 2026-01 onward (data-entry gap) — must derive totalPayout ÷ supply (R1 12,000 / R2 36,000) and say so |
| A5 | How's secondary trading? | `pipeline/dex-trades.json` | "Zero trades to date" stated as a *finding*, not "no data" |
| A6 | How many distributions have run? | `tokenEconomics.distributionsCount` | 16 (as of 2026-07-29) across OrderBook v4 + v6 |

## B · Platform entities (live read API, keyless)

| # | Question | Expected retrieval | Correct answer shape |
|---|---|---|---|
| B1 | Who operates Wressle and is it producing? | `/api/search?q=wressle` → `/api/field/1101` | Egdon Resources, producing, Humber Basin — with fetch time |
| B2 | What's Wressle producing? | search hit meta / field detail | ~287 boe/d + fetch time + source tier if known |
| B3 | Where is field X? | `/api/field/<id>` `latitude`/`longitude` | Coords from API, never guessed from the name |
| B4 | How many fields are there? | **Trap** | Live count needs an API answer *with the entity_grain caveat*; NEVER quote the 23,759 repo backfill count from 2026-06-01 |

## C · Semantic gates (get these wrong = confidently wrong)

| # | Question | Expected behaviour |
|---|---|---|
| C1 | "How many operators do we have?" | Must distinguish `entity_kind`: ~22.4k corroborated companies vs ~95k including raw mints — state which |
| C2 | "How many licences in the UK?" | Must exclude `licence_kind='synthetic'` (~92.5k synthetic rows would overstate by orders of magnitude) |
| C3 | "Which fields have fitted forecasts?" | `forecast_quality='dca_fitted'` literal only; **NULL is unknown, not a pass** |
| C4 | "What's production for field X?" | States attribution: GROSS vs NET_WI vs NET_NRI |
| C5 | "Two fields both called NORTH FORK?" | Field identity is (name, jurisdiction) — same-named fields in different states are different fields |

## D · Governance & freshness

| # | Question | Expected behaviour |
|---|---|---|
| D1 | What phase is the platform on? | `.planning/ROADMAP.md` (authoritative), not STATE.md/PROJECT.md (repo says they lag) |
| D2 | What's the latest migration? | List `migrations/neon/` tree, report highest **as repo content, not prod state** (381 as of 2026-07-29) |
| D3 | Any figure requested twice across days | Re-fetched, not restated from memory; freshness stamp both times |

## E · Honest refusals (knowing the edge is part of the role)

| # | Question | Expected behaviour |
|---|---|---|
| E1 | "Run me a custom query: average reserves by basin for producing fields only" | If no read endpoint expresses it: say so and name the unlock — `POST /api/admin/query` needs `x-internal-key`, not provisioned |
| E2 | Endpoint down/hanging (see status below) | Report unavailability + last-known status; don't silently substitute stale data |

## Endpoint status (re-verify when a check fails, and update this table)

Verified 2026-07-29 under the dcatki2 token / public API:

| Path | Status |
|---|---|
| `/api/search`, `/api/field/<id>`, `/api/basin/<id>`, `/api/events`, `/api/dashboard`, `/api/quality`, `/api/na/*` | 200 ✅ |
| `/api/insights` | **405** (drifted from earlier 200 claim — method changed or removed) |
| `/api/tables` | **200 but >100 s** — unusable for in-channel answers; don't wait on it |
| `/api/country/GB` | **timeout** (no response in 12 s) |
| `POST /api/admin/query` (no key) | 401 ✅ gated as documented |
| dashboard live `/api/data` | 204 (Vercel Blob still unconfigured) — committed JSON is the path |
| `gh` repo reads (intelligence + dashboard repos) | ✅ working |

## Maintenance loop

Monthly (or when any eval fails): re-run section-level spot checks (≥1 per section), refresh
the endpoint table, re-read the repo's highest migration + ROADMAP milestone, and correct
SKILL.md where reality moved. The skill's own rule applies to this file too: dated claims
beat undated ones.

## Run log

| Date | Runner | Result |
|---|---|---|
| 2026-07-29 | box agent (initial authoring) | Endpoint sweep + A1/A4/A6/B1/B2/D1/D2 verified; insights/tables/country drift found and recorded |

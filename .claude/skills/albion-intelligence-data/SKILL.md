---
name: albion-intelligence-data
description: >
  Read, interpret and communicate data from the Albion Intelligence platform and the Wressle
  programme dashboard without misreporting it. Use whenever the user asks about a petroleum
  field, operator, licence, well, position, production figure, reserve, forecast or projection
  that lives in albion.intelligence — or about the Wressle programme and its tokens. Triggers on:
  how much claimed/unclaimed/distributed/raised, claim rate, token holders, holder count,
  distributions, payouts, payout per token, R1, R2, ALB-WR1, Wressle tokens, vault, Raindex,
  how many fields, what's the production for, who operates, what's the reserve estimate,
  field count, operator count, licence count, well count, forecast for, projection,
  origination score, data health, coverage, what does the platform say about, look it up in
  albion.intelligence, check the dashboard, programme status, ontology, entity grain, or any
  request whose answer is a number or fact sourced from the Albion platform rather than from
  general energy knowledge. NEVER answer "I don't have that data" about Wressle claims,
  distributions, holders or KPIs without reading this skill first — that data IS available
  via the GitHub contents API recipes inside. ALSO trigger before quoting any figure recalled from memory or a
  prior conversation about these datasets — this skill's freshness rules exist to stop stale
  numbers being restated as current. This skill knows the semantic gates (entity_grain,
  licence_kind, entity_kind, forecast_quality) that determine whether a count or figure is
  meaningful, and reading it wrong produces confidently wrong answers.
---

<!-- VENDORED from albionlabs/albion.agent (skills/). Canonical source lives there — edit there, re-copy here. -->

# Albion Intelligence data — read it right or don't quote it

Two private repos under `github.com/albionlabs`. You reach them through the **`gh` CLI**
(authenticated via `GITHUB_TOKEN`, scopes include `repo`). You do **not** have a local clone
and you do **not** have database access — you read the repo, not the production data.

Golden evals for this role live in `EVALS.md` next to this file — run them after editing
this skill, and keep its endpoint-status table current when reality drifts.

| Repo | What it is | Live |
|---|---|---|
| `albionlabs/albion.intelligence` | Global energy intelligence + operator management platform. SvelteKit 5 + Cloudflare Pages + Neon Postgres + Workers AI. TypeScript monorepo. | `albion-intelligence.pages.dev` |
| `albionlabs/albion-programme-dashboard` | Wressle programme dashboard — `api/`, `pipeline/`, `public/`. HTML. | — |

## Two very different data situations — do not confuse them

This is the single most important thing in this skill. The two repos differ completely in
whether you can actually get at the numbers.

### Wressle programme dashboard — you CAN read the real figures ✅

`albion-programme-dashboard` **commits its assembled data as JSON under `pipeline/`**. There is
no database in the way. You can read actual payouts, holders, distributions and projections
directly, and you should — this is the authoritative source for Wressle token questions.

| File | Size | Contents |
|---|---|---|
| `pipeline/dashboard-data.json` | ~123 KB | **The main one.** 25 top-level keys — see below |
| `pipeline/metadata.json` | ~295 KB | Per-contract on-chain metadata + full `payoutData` history (month, date, `totalPayout`, `payoutPerToken`, `txHash`, `orderHash`, note) |
| `pipeline/payments.json` | ~6 KB | Operator payment schedule |
| `pipeline/holders-timeseries.json` | ~1.5 KB | Holder growth over time |
| `pipeline/token-transfers.json` | ~590 KB | Raw transfer log |
| `pipeline/claims-registry.json`, `orders-claims.json` | | Claim events / registry |
| `pipeline/safe-usdc-flows.json` | | USDC settlement flows |
| `pipeline/sft.json` | | SFT (semi-fungible token) state |
| `pipeline/dex-trades.json` | ~110 B | Secondary trades — **currently effectively empty; zero trades is the actual finding, not missing data** |
| `pipeline/brent.json`, `wti.json`, `spy.json` | | Commodity / index reference series |
| `pipeline/csv-rows.json` | ~805 KB | Raw spreadsheet rows |

`dashboard-data.json` top-level keys:

```
asset  assetEconomics  bridge  claimCompliance  claimEventsFlat  concentration
correlation  distributions  fairValue  fees  generatedAt  holdersTimeseries  kpis
marketEvidence  monthly  priceDifferential  prodActualVsPlanned  productionHistory
projections  rails  returns  safeFlows  sensitivity  tokenEconomics
tokenLifetimeEntitlement
```

**`generatedAt` is your freshness stamp — always read it and quote it.**

There is also a **public, unauthenticated** live endpoint:
`GET https://albion-programme-dashboard.vercel.app/api/data` (`api/data.mjs`). **As of
2026-07-28 it returns HTTP 204** — Vercel Blob storage + `CRON_SECRET` were never configured
in the project, so the every-6h on-chain refresh cron fails closed and no stored build
exists. Try it first (one cheap request); on 200 it is the freshest source, on 204 fall
back to the committed JSON above — the committed JSON is the working path today. Note the
site's own header carries two distinct freshness markers — the on-chain refresh time *and*
the month operator payments run through. They are not the same thing and conflating them
misstates how current a figure is.

Programme facts from the repo README (verify before quoting — they change):
$48,000 raised · 12,000 `ALB-WR1-R1` + 36,000 `ALB-WR1-R2` @ $1 · 16 distributions across
OrderBook v4 + v6 · field end Dec 2027 · 4.5% royalty · secondary trades currently zero.

### albion.intelligence platform — LIVE via the public read API ✅ (raw SQL ❌)

The platform serves **public, keyless, read-only HTTP endpoints** (verified live 2026-07-28).
Base: `https://albion-intelligence.pages.dev`. Use plain `curl`:

```bash
BASE=https://albion-intelligence.pages.dev
# Find an entity (fields, operators, basins — grouped hits with ids)
curl -s "$BASE/api/search?q=wressle" | jq '.results[0].hits[0]'
#  → {"type":"field","val":1101,"label":"WRESSLE","sublabel":"GB · Egdon Resources · Humber Basin · producing","meta":"287 boe/d"}
# Full field detail (status, operator, coords, discovery/first-production, production, reserves)
curl -s "$BASE/api/field/1101" | jq '.field | {name, status, operator, first_production_date}'
# Other public reads (statuses re-verified 2026-07-29 — full table in EVALS.md):
# /api/basin/<id>, /api/na/... (NA positions), /api/events (entity change feed),
# /api/dashboard, /api/quality — all 200.
# DRIFTED: /api/insights returns 405; /api/country/<code> times out; /api/tables answers
# but takes >100 s. Do not promise those three; re-check EVALS.md endpoint table first.
```

What you still **cannot** do keylessly: arbitrary SQL. `POST /api/admin/query` (read-only
SELECT/EXPLAIN/WITH, parameterised) exists but requires the `x-internal-key` header —
the platform's highest-privilege key, not wired into this workspace. If a question needs a
query the read endpoints can't express, say so and name that endpoint as the unlock.

- ✅ "WRESSLE (field 1101) is producing at 287 boe/d, operator Egdon Resources" — from
  `/api/search` / `/api/field/1101`, live, quote the fetch time.
- ✅ "The schema defines `petroleum_fields.entity_grain` with five values (mig 322/337)."
- ❌ "There are 23,759 live fields" *from the repo* — that was a migration backfill count
  from 2026-06-01. Live counts must come from the API (or stay unanswered), never from
  committed historical artefacts.

**So: Wressle payout questions AND platform entity questions are both answerable with real
data now — payouts from the dashboard repo/API, entities from the live read API. Only
free-form analytics (raw SQL) remains gated.**

## Semantic gates — get these wrong and the answer is wrong

`albion.intelligence`'s own `CLAUDE.md` is emphatic about these. Every one of them means a
naive `COUNT(*)` is misleading.

| Column | Values | Why it gates the answer |
|---|---|---|
| `petroleum_fields.entity_grain` | `asset`, `regulatory_field`, `reporting_facility`, `play_aggregate`, `licence_block` | **THE semantic gate** (migs 322 + 337). A "field count" mixing grains is meaningless — an operator's asset and a regulator's reporting facility are not the same kind of thing. Read the grain column; never infer it from jurisdiction folklore. |
| `licences.licence_kind` | `regulatory`, `synthetic` | mig 323. ~92.5k **synthetic** operator-of-record rows are deliberately excluded from licence UIs. A licence count including synthetic rows overstates by orders of magnitude. |
| `operators.entity_kind` | `company`, `raw_mint`, `noc_umbrella` | mig 334. ~22.4k corroborated **companies** vs ~72.6k **raw mints**. "How many operators" is ~22k or ~95k depending entirely on this column — always say which you mean. |
| `forecast_quality` | `'dca_fitted'` literal | migs 326/327. **NULL never means fitted.** Treat NULL as unknown, not as a pass. |
| `position_forecast.routing_confidence` | — | Renamed from `forecast_confidence` (mig 333). A **distinct fact** from `positions.forecast_confidence`. Don't conflate them. |

Two more traps worth knowing:

- **Coverage denominators are status-aware.** The `/data-health` dashboard (mig 335) distinguishes
  *known-zero* from *gap*. A field with genuinely zero production is not missing data. Never
  report known-zero as a coverage hole.
- **Two things share a name-shape.** A `forecast_engine_cell_routing` DB table exists (created in
  Phase 52.6 for **NA-onshore** position routing), but the **North Sea** read path uses a frozen
  const `APPROACH2_CELL_WINNERS` in `packages/core/src/domain/engines/forecast-substrate/`.
  Do not conflate the two routing mechanisms.

## Source tiers

Ordering is canonical and defined once in `apps/web/src/lib/constants/tiers.ts`:

```
gov(7) > opr(6) > com(5) > ai_h(4) > ai_l(3) > est(2) > der(1) > unknown(0)
```

When you report a figure, report its tier if you know it. A `gov`-tier reserve number and an
`est`-tier one deserve different confidence language. Never redefine this ordering yourself.

## Ontology v4 naming

- `petroleum_fields.country` → **`country_code`** (ISO2); same for `petroleum_wells`
- `petroleum_fields.jurisdiction` — sub-national (`US-TX`, `CA-AB`, `GB-UKCS`)
- `production_events.attribution` — `GROSS` (default) | `NET_WI` | `NET_NRI` — **always state
  which** when quoting production; gross and net-WI differ materially
- Field identity is `UNIQUE (name, COALESCE(jurisdiction, country_code))` (mig 182) — this
  exists because cross-state homonyms were fusing into one row (NORTH FORK was one fused
  MT+ND+WY row). Two same-named fields in different states are two fields.

## Where authority actually lives

Docs in that repo disagree with each other, deliberately. The precedence:

1. **`.planning/ROADMAP.md`** — authoritative phase status
2. **`docs/HANDOVER.md`** — canonical architecture/orientation/landmines
3. **`CLAUDE.md`** — operational rulebook
4. `PRODUCT-VISION.md` — product strategy (Albion = discovery/qualification top-of-funnel for
   the Albion DEX tokenisation platform)
5. `git log --oneline` — when docs and reality disagree, trust git

`.planning/STATE.md` and `PROJECT.md` **lag** ROADMAP — the repo says so explicitly. Do not
quote them as current.

For migration state, the repo's instruction is blunt: confirm via
`SELECT MAX(version::int) FROM schema_migrations WHERE version ~ '^[0-9]+$'` rather than
trusting any doc — the `CLAUDE.md` table stops at 182 while 183–381 landed via concurrent
branches. Since you cannot run that query, **read the highest-numbered file in
`migrations/neon/`** and say that is what the repo contains, not what prod has applied.

## Reading it live with `gh`

Always read fresh. Do not answer from memory of a previous session.

```bash
# Is my picture current? Compare against your last read.
gh repo view albionlabs/albion.intelligence --json pushedAt,defaultBranchRef

# Authoritative phase status
gh api repos/albionlabs/albion.intelligence/contents/.planning/ROADMAP.md --jq .content | base64 -d

# Highest migration present in the repo
gh api repos/albionlabs/albion.intelligence/git/trees/main:migrations/neon --jq '.tree[].path' \
  | sort -V | tail -5

# What changed recently
gh api repos/albionlabs/albion.intelligence/commits --jq '.[0:10][] | "\(.sha[0:7]) \(.commit.message | split("\n")[0])"'

# Search the codebase without cloning
gh search code --repo albionlabs/albion.intelligence "entity_grain"

# Wressle programme dashboard
gh api repos/albionlabs/albion-programme-dashboard/contents/README.md --jq .content | base64 -d
```

### Wressle data — copy-paste recipes

`gh api .../contents/<path> --jq .content | base64 -d` gives you the raw file; pipe to `jq`.
The `--jq .content | base64 -d` step is required — the contents API returns base64.

```bash
DASH=repos/albionlabs/albion-programme-dashboard/contents/pipeline

# Freshness FIRST, before quoting anything
gh api $DASH/dashboard-data.json --jq .content | base64 -d | jq -r '.generatedAt'

# Headline KPIs
gh api $DASH/dashboard-data.json --jq .content | base64 -d | jq '.kpis'

# Returns per $1 token, fair value, sensitivity grid
gh api $DASH/dashboard-data.json --jq .content | base64 -d | jq '.returns, .fairValue'
gh api $DASH/dashboard-data.json --jq .content | base64 -d | jq '.sensitivity'

# All distributions, and claim behaviour
gh api $DASH/dashboard-data.json --jq .content | base64 -d | jq '.distributions'
gh api $DASH/dashboard-data.json --jq .content | base64 -d | jq '.claimCompliance'

# Production actual vs planned
gh api $DASH/dashboard-data.json --jq .content | base64 -d | jq '.prodActualVsPlanned'

# Per-token payout history straight from on-chain metadata (R2 example)
gh api $DASH/metadata.json --jq .content | base64 -d \
  | jq -r '.["0x1d57246fd0ba134d7cc78ddf3ed829379d95f4b7"][0].data
           | .symbol, (.payoutData[] | "\(.month)  $\(.tokenPayout.totalPayout)  \(.tokenPayout.payoutPerToken)/token")'

# Holder growth
gh api $DASH/holders-timeseries.json --jq .content | base64 -d | jq '.'

# Has the pipeline been re-run since I last looked?
gh api 'repos/albionlabs/albion-programme-dashboard/commits?path=pipeline&per_page=3' \
  --jq '.[] | "\(.commit.committer.date)  \(.commit.message | split("\n")[0])"'
```

Known contract addresses (from the group system prompts and `metadata.json`):
`ALB-WR1-R1` = `0xf836a500910453a397084ade41321ee20a5aade1`,
`ALB-WR1-R2` = `0x1d57246fd0ba134d7cc78ddf3ed829379d95f4b7`.

`csv-rows.json` (805 KB) and `token-transfers.json` (590 KB) are large — always `jq` a slice,
never pull them whole into context.

### Two Wressle traps found by actually running these (2026-07-28)

**1. `payoutPerToken` is 0 for recent months while `totalPayout` is not.** Observed on
`ALB-WR1-R2`:

```
2025-11  $2390.854  0.1106/token
2025-12  $2448.979  0.1361/token
2026-01  $2657.779  0/token      ← totalPayout real, per-token zero
2026-02  $2630.254  0/token
2026-03  $4035.604  0/token
2026-04  $3889.654  0/token
```

Do **not** report "$0 per token" for those months — that is a gap in the **on-chain metadata as
published** (the per-token field stopped being filled after 2025-12), not a zero distribution.
The dashboard itself never uses this field — it derives per-token as `total / supply`. Report the
`totalPayout`, and say the per-token figure is not populated in the source metadata for that
month. If a per-token number is genuinely needed, derive it (`totalPayout / supply`, supplies:
R1 12,000 / R2 20,000) and show your working.

**2. The committed data can be weeks stale.** `generatedAt` once read `2026-07-10` on 2026-07-28
— 18 days old — and in that gap 14 claims had settled on-chain (claim rate had moved 63.76% →
70.18%). The pipeline is run on demand, not continuously. So:

- Always read `generatedAt` and **state it** alongside any figure.
- If freshness matters, try the live `GET /api/data` endpoint first, but expect 204 until
  the Vercel Blob setup is done (see above) — the committed JSON is the reliable path.
- "As of the YYYY-MM-DD build" is a correct answer. "Currently" is not, unless you checked.
- If the data is stale, `pipeline/refresh-onchain.mjs` (in the dashboard repo) refreshes
  holders/claims/trades **keylessly** from the public Goldsky subgraphs, reusing all committed
  statics: `node pipeline/refresh-onchain.mjs && node pipeline/assemble.mjs && node
  pipeline/embed.mjs`, then commit. It refuses to run when a new distribution needs CSVs it
  doesn't have — that still requires the full `update-from-spreadsheet.mjs` flow (Pinata
  credentials + the payments spreadsheet, neither of which you have).

`CLAUDE.md` is ~60 KB — do not pull it wholesale into context. Fetch the section you need, or
use `gh search code`.

## Freshness discipline

This is the part that most often goes wrong, and it is why this skill triggers on recalled
figures as well as new questions.

1. **Date every figure you quote.** "As of the 2026-07-03 `CLAUDE.md` note…" not "there are…".
2. **Re-read before restating.** A number you reported last week is not evidence for this week.
   Check `pushedAt` first — `albion.intelligence` is actively developed (multiple pushes/week).
3. **Say when something is stale or unknown.** "The repo's last recorded ingestion run was
   2026-06-19; I don't know whether it has run since" is a good answer. Inventing continuity
   is not.
4. **Distinguish shipped from planned.** That repo's history is full of items marked
   code-complete-but-not-run (e.g. the UK/LSE financials lane and change-detection were
   built but unrun as of Phase 55). "Built" ≠ "has produced data".
5. **Never launder a migration backfill count into a current total.** Those numbers were true
   at the moment the migration ran.

## Handing off

- Token pricing / royalty economics → `royalty-quant`
- Asset-level technical analysis → `energy-analyst`, `reservoir-analyst`
- On-chain queries → `chain-query`
- Wressle deal context and dossier → `deal-pipeline` (`store/wressle-dossier.md`)
- Building a UI against this data → `albion-sveltekit-dev`, `albion-uiux`

This skill's job is to make sure the **numbers and entities** you hand those skills are read
correctly in the first place.

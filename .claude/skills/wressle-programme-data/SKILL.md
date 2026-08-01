---
name: wressle-programme-data
description: >
  Read, interpret and communicate Wressle programme + token data (the albion-programme-dashboard
  repo) without misreporting it. Use whenever the user asks about the Wressle programme, its
  tokens or its economics. Triggers on: how much claimed/unclaimed/distributed/raised, claim
  rate, token holders, holder count, distributions, payouts, payout per token, R1, R2, ALB-WR1,
  Wressle tokens, programme status, fair value, returns, sensitivity, secondary trading,
  production actual vs planned, check the dashboard — or any request whose answer is a Wressle
  programme number. NEVER answer "I don't have that data" about Wressle claims, distributions,
  holders or KPIs without reading this skill first — that data IS available via the GitHub
  contents API recipes inside. ALSO trigger before quoting any Wressle figure recalled from
  memory or a prior conversation — the freshness rules exist to stop stale numbers being
  restated as current. Split 2026-08-01 from albion-intelligence-data: platform entity/field
  questions (who operates X, production, reserves, licences) belong to that skill; live
  DEX/vault state belongs to albion-dex-data.
---

<!-- VENDORED from albionlabs/albion.agent (skills/). Canonical source lives there — edit there, re-copy here. -->

# Wressle programme data — read it right or don't quote it

One private repo: `github.com/albionlabs/albion-programme-dashboard` (Wressle programme
dashboard — `api/`, `pipeline/`, `public/`). You reach it through the **`gh` CLI**
(authenticated via `GITHUB_TOKEN`, scopes include `repo`). You do **not** have a local clone.

Golden evals for this role live in `EVALS.md` next to this file — run them after editing
this skill, and keep its endpoint-status table current when reality drifts.

## The dashboard commits its data — you CAN read the real figures ✅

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

## Copy-paste recipes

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

# The repo README (programme facts)
gh api repos/albionlabs/albion-programme-dashboard/contents/README.md --jq .content | base64 -d
```

Known contract addresses (from the group system prompts and `metadata.json`):
`ALB-WR1-R1` = `0xf836a500910453a397084ade41321ee20a5aade1`,
`ALB-WR1-R2` = `0x1d57246fd0ba134d7cc78ddf3ed829379d95f4b7`.

`csv-rows.json` (805 KB) and `token-transfers.json` (590 KB) are large — always `jq` a slice,
never pull them whole into context.

## Two traps found by actually running these (2026-07-28)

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

## Freshness discipline

1. **Date every figure you quote.** "As of the 2026-07-10 build…" not "there are…".
2. **Re-read before restating.** A number you reported last week is not evidence for this
   week — check whether the pipeline has been re-run (recipe above) before repeating it.
3. **Say when something is stale or unknown.** "The committed build is from YYYY-MM-DD; I
   don't know whether claims have moved since" is a good answer. Inventing continuity is not.
4. **Distinguish the build date from the operator-payment month.** The dashboard carries both;
   conflating them misstates how current a figure is.

## Handing off

- Field/operator/licence/production data (the asset itself) → `albion-intelligence-data`
- Live DEX state: standing orders, vault balances, on-chain trades → `albion-dex-data`
- Token pricing / royalty economics → `royalty-quant`
- On-chain queries → `chain-query`
- Wressle deal context and dossier → `deal-pipeline` (`store/wressle-dossier.md`)

This skill's job is to make sure the **programme numbers** you hand those skills are read
correctly in the first place.

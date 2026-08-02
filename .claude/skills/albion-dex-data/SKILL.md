---
name: albion-dex-data
description: >
  Answer Albion DEX and trading questions with real on-chain data — orders, trades, vaults,
  liquidity, swap quotes and trading activity for Albion royalty tokens on Base. Use whenever
  anyone asks about DEX trades, secondary market activity, order status, the Rita or Carl
  orders, vault balances or liquidity, ALB-WR1 token trading, Raindex/OrderBook activity,
  swap pricing, trader activity, or "any trades this week/month". Also trigger for the
  Trader Monitor and any scheduled trading briefing — those must use these same recipes.
  All live reads are public and keyless via the Goldsky ob4-base subgraph; the Albion REST
  API (api.albionlabs.org) is credential-gated and NOT provisioned on this box — this skill
  says exactly what that leaves unanswerable. Zero trades is a real finding, not missing
  data; never report it as "no data available".
---

<!-- VENDORED from albionlabs/albion.agent (skills/). Canonical source lives there — edit there, re-copy here. -->

# Albion DEX data — orders, trades, vaults, with real numbers

Three sources with completely different access. Recipes below were all run and verified
2026-07-29.

| Source | Access | Use for |
|---|---|---|
| **Goldsky ob4-base subgraph** | public, keyless GraphQL | live orders / trades / vaults — the primary source |
| **Albion REST API** — `https://api.albionlabs.org` | HTTP Basic (`ALBION_API_KEY`/`SECRET`) — **not on this box** | swap quotes, DCA calldata, per-address trade history |
| **Wressle pipeline** `pipeline/dex-trades.json` | `gh` read of `albionlabs/albion-programme-dashboard` | committed snapshot only — freshness = its commit, not now |

```bash
SG="https://api.goldsky.com/api/public/project_clv14x04y9kzi01saerx7bxpg/subgraphs/ob4-base/2026-02-05-c4ef/gn"
q(){ curl -s "$SG" -H 'content-type: application/json' -d "{\"query\":\"$1\"}"; }
```

That URL is **deployment-pinned** (`2026-02-05-c4ef`). The canonical copy lives in the
Trader Monitor state (`business/albion-labs/trading/monitor-state.json` → `subgraph`) — if
queries start 404ing, re-read it from there and update this skill, not the other way round.

## Freshness first — every answer quotes the block

```bash
q '{ _meta { block { number timestamp } } }'
```

Convert `timestamp` and say "as of block N (HH:MM UTC)". The subgraph tracks **OrderBook v4
on Base (chain 8453)**. Wressle *distributions* ran across OrderBook **v4 + v6** — payout
questions belong to `albion-intelligence-data` (dashboard repo), NOT here. Distributions are
not secondary trades; conflating them is the classic error in this domain.

## Albion tokens (Base)

From `albionlabs/tokenlist` → `albion.tokenlist.json` (re-read it rather than trusting this
table if anything looks off):

| Symbol | Address |
|---|---|
| ALB-WR1-R1 | `0xf836a500910453A397084ADe41321ee20a5AAde1` |
| ALB-WR1-R2 | `0x1d57246fd0ba134d7cc78ddf3ed829379d95f4b7` |

Subgraph `where` filters want these **lowercased**.

## The standing Albion orders ("Rita" and "Carl")

Two active market-making orders, tracked by the Trader Monitor. State (hashes, seen trade
ids) lives at `business/albion-labs/trading/monitor-state.json` in the intel workspace —
read it, don't re-derive:

```bash
q '{ orders(where:{orderHash_in:[\"<rita>\",\"<carl>\"]}) { orderHash active timestampAdded trades(first:10){ timestamp tradeEvent { transaction { id } } } } }'
```

Verified 2026-07-29: both `active: true`, added 2026-02-21, **zero trades to date** — that
zero is the finding; report it as such with the block stamp.

## Recipes

**Recent trades, whole orderbook** (is anything moving at all?):

```bash
q '{ trades(first:10, orderBy: timestamp, orderDirection: desc) { id timestamp order { orderHash } } }'
```

**Vault liquidity for the ALB tokens:**

```bash
q '{ vaults(where:{token_in:[\"0xf836a500910453a397084ade41321ee20a5aade1\",\"0x1d57246fd0ba134d7cc78ddf3ed829379d95f4b7\"]}) { vaultId owner balance token { symbol decimals } } }'
```

**Trap:** `balance` returns a **hex-encoded uint256** — decode and divide by `10^decimals`
before quoting, and label per-vault balances by owner. Never paste raw hex at a user.

**Other queryable entities** (introspected 2026-07-29): `deposits`, `withdrawals`,
`takeOrders`, `clears`, `vaultBalanceChanges`, `addOrders`/`removeOrders`, `erc20S`,
`transactions`, `events`. Filter patterns are uniform GraphQL (`where`, `orderBy`, `first`).

## REST API — know it precisely, including that you can't call it

Repo `albionlabs/albion.rest.api` (readable with `gh`; Rocket + SQLite). Live host is
**`api.albionlabs.org`** — the docs' `api.albion.rest` hostname is dead (000; verified
2026-07-29). `/health` is open (200); everything else is HTTP Basic `key_id:secret`:

| Endpoint | Purpose |
|---|---|
| `GET /v1/tokens` | tradable tokens/pairs |
| `GET /v1/trades/{address}` | paginated trade history for an address |
| `POST /v1/swap/quote` · `POST /v1/swap/calldata` | swap pricing / tx calldata |
| `POST /v1/order/dca` | DCA order calldata |
| `GET /registry` | active registry config URL |

Credentials are **not provisioned on this box**. If a question needs these endpoints (swap
quotes, address-level history), say so and name the unlock: `ALBION_API_KEY`/`ALBION_API_SECRET`
wired via openclaw secrets. Do not guess prices in place of a quote endpoint you can't call.

## Consistency duties (one data path, three consumers)

The **Trader Monitor** cron, the weekly **Wressle dex-trades refresh**
(`pipeline/refresh-onchain.mjs`), and **ad-hoc channel answers** must all agree with the
subgraph. If your ad-hoc answer disagrees with `dex-trades.json`, the committed snapshot is
stale — say which is which with both dates, and prefer the live read. When the monitor
reports a first-ever trade, expect it to appear in the next weekly refresh; if it doesn't,
flag the pipeline.

## Golden checks (run after editing this skill)

1. `_meta` returns a block ≤ a few minutes old.
2. Rita/Carl query returns both orders with `active` state and their trade lists.
3. Vault query returns ALB vaults with decodable balances.
4. "Any secondary trades?" → answer contains a block/date stamp and treats zero as a finding.
5. A swap-quote question → names the gated REST endpoint and the exact credential unlock.
6. A distributions question → routed to `albion-intelligence-data`, not answered from here.

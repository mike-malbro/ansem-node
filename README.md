# ansemlp_index_node

Runnable **ANSEM LP INDEX** node (`ansemlp_index_node`). **No local database required.** Pull the public pool list (hub API or controller wallet on-chain), fund **your** wallets with SOL, deposit into pools on Meteora, run fee ticks locally or on Railway. **Keys never leave this process.**

Mike’s node (`HpJbzERP44V21mKGRDDUArb9JJaL9NdPSgXzZ9uyieVB`) is **influence / controller** — a read-only reference book. Your deposits and keys are independent.

## Setup in one screen

```text
clone → set YOUR pubkeys → secrets in cell_secrets.env
  → fund SOL (LP ~0.05+, operator ~0.02+)
  → pnpm index          # book from hub — no Postgres on your machine
  → LP on app.meteora.ag with YOUR LP wallet
  → pnpm doctor → pnpm dry → pnpm start   # DRY_RUN=true
```

## Join

1. **Buy `$ANSEMLP`** (when live) — creator fees fund buybacks and growth into Index pools.
2. **Fund SOL** into *your* `LP_WALLET` / `OPERATOR_WALLET` (not a protocol deposit address).
3. **Deposit independently** into any TOKEN–ANSEM pool on [Meteora](https://app.meteora.ag).
4. **Pull the index** (no keys, no local DB):

```bash
pnpm install
pnpm index          # JSON from hub GET /api/public
pnpm index --csv
```

The hub may cache the controller book in Postgres for the website. **You do not need that DB** — `pnpm index` is enough; the controller pubkey’s on-chain Meteora positions are the source of truth.

5. **Run a node** — local or Railway (below).

Hub join guide: https://hub-production-7867.up.railway.app/join  
Public API: https://hub-production-7867.up.railway.app/api/public

## Security (hard rules)

| Do | Don’t |
|----|--------|
| Put keys in `cell_secrets.env` (chmod 600) or Railway secrets | Commit `.env` / `cell_secrets.env` |
| Sign only in this node process | Paste keys into the public hub or Postgres |
| Keep `DRY_RUN=true` until doctor + dry ticks are clean | Go live with empty `OPERATOR_WALLET` / dest |
| Use *your* `LP_WALLET` | Point your node at Mike’s LP **private** key |

## Local

```bash
cp .env.example .env
cp cell_secrets.env.example cell_secrets.env
# set LP_WALLET, OPERATOR_WALLET, ANSEM_DEST_WALLET (pubkeys)
# set LP_PRIVATE_KEY + OPERATOR_PRIVATE_KEY in cell_secrets.env
chmod 600 cell_secrets.env

pnpm install
pnpm index        # confirm book pulls
# fund SOL + open ≥1 Meteora TOKEN–ANSEM LP with LP_WALLET
pnpm doctor
pnpm dry          # one dry tick — no live signing
pnpm start        # loop, still DRY_RUN until flipped
```

### SOL floors (suggested)

| Wallet | Floor |
|--------|-------|
| LP | ~0.05–0.08+ SOL operating + deployable capital |
| Operator (if separate) | ~0.02+ SOL gas |

Leave rent for new pairs (~0.008 SOL each). Do not swap all SOL → ANSEM.

## Railway / server

1. New Railway service → this repo (or this folder).
2. Dockerfile is included (`railway.toml` healthcheck `/health`).
3. Set env: pubkeys + `LP_PRIVATE_KEY` / `OPERATOR_PRIVATE_KEY` as **secrets**.
4. Leave `DRY_RUN=true` `SIMULATION_MODE=true` until ready.
5. Go live: `DRY_RUN=false` `SIMULATION_MODE=false`.

## Fee tick

```
claim LP fees → sweep SOL → Jupiter buy ANSEM → send to ANSEM_DEST
```

Default split: **70%** buy+send ANSEM · **30%** SOL reserve.  
`$ANSEMLP` creator fees (when live) are the program flywheel; this node claims **your** pool LP fees.

## Influence vs custody

- **Influence / controller:** Mike’s map wallet sizes the public index story. Optional reference (`INFLUENCE_LEADER_LP`).
- **Custody:** Only wallets *you* fund and keys *you* store in secrets.
- **Hub:** Pubkeys + pool list only. Never signing material. No operator Postgres required.

## Publish this repo

This folder is its **own GitHub project**: https://github.com/i-am-aemon/ansemlp_index_node

Sync from the hub monorepo with copy or subtree-split — see [PUBLISH.md](./PUBLISH.md).

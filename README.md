# Vector

**Autonomous trading agent for Bitget** — four independent signals vote before the model decides.

[![Live demo](https://img.shields.io/badge/demo-live-22c55e?style=flat-square)](https://vector-demo-qzdb.onrender.com)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
[![Bitget Hackathon](https://img.shields.io/badge/Bitget-AI%20Hackathon%20S1-f59e0b?style=flat-square)](https://bitget-ai.gitbook.io/hackathon)

**Live demo:** [vector-demo-qzdb.onrender.com](https://vector-demo-qzdb.onrender.com)  
**Track:** Trading Agent · Bitget AI Base Camp Hackathon S1  
**Mode:** Dry-run paper trading by default (real market data, simulated orders)

---

## Overview

Most AI trading bots collapse the whole decision into a single LLM prompt. When that guess is wrong, nothing is inspectable.

Vector is structured like a trading desk:

1. **Signal Tribunal** — four channels vote independently (technical, funding, news, on-chain)
2. **Qwen** — reconciles the jury; does not invent a signal from scratch
3. **Risk guards** — deterministic caps, conflict sizing, and hold gates
4. **Execute + journal** — paper wallet, full audit trail

```
Perceive → Tribunal → Decide (Qwen) → Risk → Execute → Reflect → Journal
```

---

## Features

- **Cinematic landing** — one-screen thesis + CTA at `/`
- **Multi-view desk** — Command desk, Tribunal, Agent, Portfolio, Journal, Autopilot, Settings, Help
- **Live data** — Bitget prices & funding, Exa news, DexScreener on-chain, Qwen (`qwen3.6-plus`)
- **Paper ledger** — $1,000 start equity, equity curve, win rate, exportable trade log
- **Autopilot** — optional loop with interval control
- **Seeded history** — empty hosts hydrate from committed paper cycles so demos never look blank
- **Design system** — dark-first zinc surfaces, amber accent, Bayer dither texture (see `brand.md`)

---

## Quick start

**Requirements:** Node.js 20+, [pnpm](https://pnpm.io)

```bash
git clone https://github.com/cryptoduke01/vector.git
cd vector
cp .env.example .env
pnpm install
```

| Command | Description |
| --- | --- |
| `pnpm api` | Demo web app → [http://localhost:4100](http://localhost:4100) |
| `pnpm start` | One agent cycle (dry run) |
| `pnpm batch 20 12` | 20 cycles, 12s apart |
| `pnpm export:log` | Export paper trading log → `submissions/` |
| `pnpm typecheck` | TypeScript check |

Open the app and click **Run cycle**. A full cycle takes ~30–50s while Qwen reasons. Hosted free-tier cold starts can add ~20–30s.

---

## Architecture

### Signal Tribunal

| Channel | Source | Votes on |
| --- | --- | --- |
| Technical | Bitget 24h change + 15m candles | Momentum / trend |
| Funding | Bitget perpetual funding | Crowd positioning |
| News | Exa (last 24h) | Headline sentiment |
| On-chain | DexScreener (Solana DEX) | Flow / activity regime |

Regime (trend / range / volatile) reweights channels. Split juries cut size or force a hold.

### Risk (post-LLM)

- Conflict → half size, confidence capped
- Alignment &lt; 50% or confidence &lt; 0.55 → HOLD
- Hard caps on notional and leverage
- Missing stop-loss → 2% default injected

### App views

| Route | Purpose |
| --- | --- |
| `/` | Landing — thesis, flow, open desk |
| `/desk` | Command center — decision, wallet, tribunal snapshot |
| `/tribunal` | Four-channel jury, weights, scores |
| `/agent` | Plan, reasoning, reflection, memory |
| `/portfolio` | Equity curve, performance stats |
| `/journal` | Audit trail + JSON export |
| `/autopilot` | Loop control |
| `/settings` | Pair, profile, caps, dry-run |
| `/help` | Thesis and judge walkthrough |

---

## Environment

Copy `.env.example` → `.env`.

| Variable | Required | Description |
| --- | --- | --- |
| `LLM_API_KEY` | Recommended | Qwen / OpenAI-compatible key. Fallback heuristics if missing. |
| `LLM_BASE_URL` | No | Default: `https://hackathon.bitgetops.com/v1` |
| `LLM_MODEL` | No | Default: `qwen3.6-plus` |
| `EXA_API_KEY` | Recommended | News channel. Neutral if missing. |
| `BITGET_API_KEY` | Live only | With secret + passphrase when dry-run is off |
| `BITGET_SECRET_KEY` | Live only | |
| `BITGET_PASSPHRASE` | Live only | |
| `AGENT_DRY_RUN` | No | Default `true` |
| `AGENT_MAX_NOTIONAL_USDT` | No | Default `100` |
| `AGENT_MAX_LEVERAGE` | No | Default `5` |
| `SIGNAL_PROFILE` | No | `balanced` · `momentum` · `contrarian` · `sol-alpha` |

---

## API

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/health` | Liveness |
| `GET` | `/api/meta` | Identity, pipeline, data sources |
| `GET` | `/api/status` | Latest cycle, portfolio, autopilot, settings |
| `GET` | `/api/journal?limit=N` | Cycle audit trail |
| `GET` | `/api/export` | Paper trading log (judge format) |
| `GET` | `/api/performance` | Aggregated stats |
| `POST` | `/api/cycle` | Run one cycle |
| `POST` | `/api/autopilot/start` | Start loop |
| `POST` | `/api/autopilot/stop` | Stop loop |
| `PATCH` | `/api/settings` | Update runtime settings |

---

## Project layout

```
src/
  agent/       Loop, memory, reflection, autopilot
  api/         Express server
  config/      Env, settings, signal profiles
  decide/      Tribunal, strategist, risk
  execute/     Bitget execution
  lib/         LLM, public Bitget client, logger
  perceive/    Market, news, on-chain, regime
  portfolio/   Paper wallet
  storage/     Journal + seed hydration
public/        Multi-view dashboard
seed/          Committed paper history for empty hosts
scripts/       Export utilities
submissions/   Paper trading log for judges
```

---

## Stack

- **Runtime:** Node 20, TypeScript, Express, Zod
- **Exchange:** Bitget public API + `bitget-core`
- **Model:** Hackathon Qwen (`qwen3.6-plus`)
- **News:** Exa · **On-chain:** DexScreener
- **UI:** Vanilla HTML/CSS/JS, Chart.js — no frontend framework

---

## Paper trading log

Every cycle is journaled and exportable for judges:

- Timestamp, pair, direction, price, notional, leverage
- Balance / equity change, execution status
- Tribunal votes, plan, reasoning, reflection

```bash
pnpm export:log
# → submissions/paper-trading-log.json
```

Also available live: `GET /api/export`

---

## License

[MIT](LICENSE)

---

## Links

- [Live demo](https://vector-demo-qzdb.onrender.com)
- [Bitget AI Hackathon docs](https://bitget-ai.gitbook.io/hackathon)
- [Bitget Agent Hub](https://www.bitget.com/activity-hub/agent-hub)
- [bitget-core](https://www.npmjs.com/package/bitget-core)

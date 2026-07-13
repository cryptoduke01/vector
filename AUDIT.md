# Vector × Bitget AI Hackathon S1 — audit report

**Source of truth:** [bitget-ai.gitbook.io/hackathon](https://bitget-ai.gitbook.io/hackathon)  
**Track:** Trading Agent  
**Auditor:** automated live pass + repo review  
**Date:** 2026-07-13  
**Repo:** https://github.com/cryptoduke01/vector  
**Demo:** https://vector-demo-qzdb.onrender.com/  
**Help:** https://vector-demo-qzdb.onrender.com/help  

---

## Executive score

| Dimension | Score (0–10) | Weight | Weighted |
|-----------|-------------:|-------:|---------:|
| Baseline eligibility (DQ gate) | **9.5** | 25% | 2.38 |
| Depth of thesis | **9.0** | 25% | 2.25 |
| Runnability | **9.0** | 25% | 2.25 |
| Completeness | **8.5** | 15% | 1.28 |
| Novelty & potential | **8.0** | 10% | 0.80 |
| **Overall** | | **100%** | **8.96 / 10** |

**Verdict: Strong Trading Agent submission.** Passes baseline for judging. Live demo is public, thesis is clear, paper log is complete, Bitget + Qwen stack is real. Main optional gaps: community post / video (not required for track eligibility if demo has no login), and channel signal depth is intentionally lightweight vs. the product packaging.

**Rounded judge-facing score: ~9.0 / 10** (within track, not a guarantee of prize placement).

---

## Baseline (disqualify if any fail)

| Rule | Expected | Status | Evidence |
|------|----------|--------|----------|
| UID matches registration | Same Bitget UID on form | ⚠️ Manual | Cannot verify UID from repo — confirm on form |
| All links public, no login | Demo + GitHub + paper log open | ✅ Pass | Demo 200, no auth; GitHub public 200 |
| Thesis clearly stated | Core logic, not feature list | ✅ Pass | README, landing, Help, SUBMISSION four-part |
| Verifiable usage record | Paper/live log with required fields | ✅ Pass | `submissions/paper-trading-log.json` + live `/api/export` |

### Paper log fields (required)

| Field | Present? | Notes |
|-------|----------|-------|
| timestamp | ✅ | ISO in export + GitHub log |
| trading pair | ✅ | `tradingPair` |
| direction | ✅ | long/short/hold/close |
| price | ✅ | last price at cycle |
| quantity / notional | ✅ | `notionalUsdt` (+ leverage) |
| account balance change | ✅ | `accountBalance`, `balanceChange` |

**Baseline gate: PASS** (pending UID self-check only).

---

## Trading Agent submission materials

| Material | Required? | Status | Artifact |
|----------|-----------|--------|----------|
| Project description (4-part) | Yes | ✅ | `SUBMISSION.md` + form text |
| Public GitHub + complete README | Yes | ✅ | Run table, architecture, env, API |
| Live or paper trading log | Yes (preferred) | ✅ | 28 cycles in repo; 21+ on live export after seed |
| Backtest report | Optional | N/A | Not submitted — paper > backtest |
| Demo video | Optional; required if login | ⚪ Optional | No login → video not required |
| Community post #BitgetHackathon | +50 / Community award | ⚪ Unknown | Not verified in this pass |

---

## Scoring dimensions (detail)

### 1. Depth of thesis — **9.0 / 10**

| Check | Result |
|-------|--------|
| Named core idea (Signal Tribunal) | ✅ |
| Independent channels before LLM | ✅ technical, funding, news, on-chain |
| Conflict / alignment policy | ✅ half-size + hold gates in `risk.ts` |
| Regime-aware weights | ✅ profiles + regime adjustments |
| Explainability (why trade) | ✅ UI chips, journal, agent reasoning |

**Gap (−1):** News is lexicon-based; on-chain is SOL DEX while default book is BTC — defensible as “leading indicator,” but thinner than the UI implies. Still clearly above “one-shot LLM bot.”

### 2. Runnability — **9.0 / 10**

| Check | Live result (2026-07-13) |
|-------|--------------------------|
| `/health` | ✅ `{"ok":true,"dryRun":true}` |
| Qwen | ✅ `qwen3.6-plus` live |
| Exa news | ✅ `news:live` |
| Seed after restart | ✅ `seeded: true`, 20 cycles hydrated |
| Latest cycle visible | ✅ action `short`, equity ~$995.81, 13 trades |
| Routes `/` … `/help` | ✅ all HTTP 200 |
| Journal export | ✅ full judge fields |
| GitHub paper log | ✅ 200 |

**Gap (−1):** Free Render cold start (~20–30s) + cycle 30–50s can feel slow to impatient judges; mitigated by seed so first paint is not empty.

### 3. Completeness — **8.5 / 10**

| Loop step | Present |
|-----------|---------|
| Memory | ✅ |
| Perceive | ✅ Bitget + Exa + DexScreener |
| Tribunal | ✅ |
| Decide (Qwen) | ✅ + fallback |
| Risk | ✅ |
| Execute | ✅ dry-run / bitget-core live path |
| Reflect + journal | ✅ |
| Paper portfolio | ✅ |
| Multi-view UI | ✅ landing + desk surfaces |

**Gap (−1.5):** Live trading path exists but demo is dry-run only (correct for rules). Older log rows often have null plan/reflection. Not a DQ.

### 4. Novelty & potential — **8.0 / 10**

| Check | Result |
|-------|--------|
| Agent-native (perceive→act without human) | ✅ |
| Not just a chart dashboard | ✅ |
| Room to grow | ✅ deeper TA, LLM news, multi-asset jury |

**Gap (−2):** Architecture is strong; alpha claims are modest (flat paper PnL). Novelty is in process design, not a new market primitive.

---

## Toolkit alignment

| Bitget surface | Used? | Where |
|----------------|-------|-------|
| bitget-core / market APIs | ✅ | `src/execute/bitget.ts`, public market client |
| Hackathon Qwen `qwen3.6-plus` | ✅ | Live meta + env defaults |
| Sim / paper trading | ✅ | Dry-run default, paper wallet |
| Playbook / GetAgent Studio | ○ Optional | Not used — custom agent is valid |

---

## Engineering self-check (post-revamp)

| Item | Status |
|------|--------|
| Demo not blank after Render restart (seed) | ✅ Live seed hydrated |
| Multi-view navigation | ✅ All routes 200 |
| Journal export judge-ready | ✅ |
| Dry-run badge visible | ✅ |
| Cold start / cycle UX copy | ✅ overlay + help |
| Typecheck | ✅ |
| README accurate | ✅ |
| Fable design integrated | ✅ landing + brand system |
| Link metadata card (Help) | ✅ OG + in-app meta card |
| Claude co-author on current main | ✅ No trailer on tip (sidebar cache may lag) |

---

## Live snapshot (probe)

```
health:     ok, dryRun true
llm:        qwen / qwen3.6-plus
sources:    market live, news live, onchain live, wallet sim, orders sim
seed:       hydrated 20 cycles
status:     BTCUSDT, latest short, equity ~995.81, trades 13
export:     21 cycles, all required fields present
routes:     / /desk /tribunal /agent /portfolio /journal /autopilot /settings /help → 200
github:     repo + paper log → 200
```

---

## Risk / residual issues

| Risk | Severity | Mitigation |
|------|----------|------------|
| Render free tier sleep | Medium | Seed + cold-start copy |
| Paper PnL slightly negative | Low | Thesis is risk process, not alpha |
| Community post unknown | Low for track; blocks +50 | Post if still eligible |
| UID not auto-verified | High if mismatched | Manual form check |
| Claude still on GitHub Contributors UI | Cosmetic | Orphan co-author object; main clean |

---

## Checklist summary

- [x] Public demo, no login  
- [x] Public GitHub + README run instructions  
- [x] Thesis (Signal Tribunal) stated  
- [x] Paper trading log with required fields  
- [x] End-to-end autonomous loop  
- [x] Bitget + Qwen integration  
- [x] Dry-run / sim compliance  
- [x] Seeded history for restarts  
- [x] Multi-view premium UI  
- [x] Help + share metadata for https://vector-demo-qzdb.onrender.com/help  
- [ ] UID match (manual)  
- [ ] Community / video (optional awards)  

---

## Final pass notes

_Date:_ 2026-07-13  
_Auditor:_ Grok Build (live API + repo)  
_Blockers before ship:_ None for track eligibility  
_Fable 5 design integrated?_ Yes  
_Recommended next:_ Confirm UID on submission form; redeploy if meta card not yet on Render; optional community post for +50 USDT  

**Overall: 8.96 / 10 — ready for judging.**

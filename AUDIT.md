# Vector × Bitget AI Hackathon S1 — audit checklist

Source of truth: [https://bitget-ai.gitbook.io/hackathon](https://bitget-ai.gitbook.io/hackathon)

Track: **Trading Agent**  
Repo: https://github.com/cryptoduke01/vector  
Demo: https://vector-demo-qzdb.onrender.com/

Use this after engineering + Fable 5 design land. Mark each row Pass / Fail / N/A with notes.

---

## Baseline (disqualify if any fail)

| Rule | Expected | Status | Notes |
|------|----------|--------|-------|
| UID matches registration | Same Bitget UID on form as registration | | Verify manually |
| All links public, no login | Demo + GitHub + paper log open without auth | | Demo has no login |
| Thesis clearly stated | Core logic, not feature list | | README + Help view + SUBMISSION four-part |
| Verifiable usage record | Paper/live log with required fields | | `submissions/paper-trading-log.json` + `/api/export` |

### Paper log fields (required)

| Field | Present? |
|-------|----------|
| timestamp | |
| trading pair | |
| direction | |
| price | |
| quantity / notional | |
| account balance change | |

---

## Trading Agent submission materials

| Material | Required? | Artifact | Status |
|----------|-----------|----------|--------|
| Project description (4-part) | Yes | SUBMISSION.md / form | |
| Public GitHub + complete README | Yes | README run instructions | |
| Live or paper trading log | Yes (preferred) | submissions/ + export API | |
| Backtest report | Optional | — | N/A unless added |
| Demo video | Optional; required if login | — | |
| Community post #BitgetHackathon | For +50 / Community award | X link | |

---

## Scoring dimensions (holistic)

| Dimension | What judges want | How Vector hits it | Status / gaps |
|-----------|------------------|--------------------|---------------|
| **Depth of thesis** | Sound core assumption | Signal Tribunal before Qwen; conflict sizing; regime weights | |
| **Runnability** | Live/paper > backtest > concept | Public demo, one-click Run cycle, seed history after restart | |
| **Completeness** | End-to-end MVP, honest | Perceive → tribunal → decide → risk → execute → journal | |
| **Novelty & potential** | Agent-native idea with room to grow | Multi-channel jury + reflection loop | |

---

## Toolkit alignment

| Bitget surface | Used? | Where |
|----------------|-------|-------|
| bitget-core / Agent Hub APIs | Yes | `src/execute/bitget.ts`, public market client |
| Hackathon Qwen `qwen3.6-plus` | Yes | `LLM_BASE_URL` + model defaults |
| Sim / paper trading allowed | Yes | Dry-run default, paper portfolio |
| Playbook / GetAgent Studio | Optional | Not required if custom agent |

---

## Engineering self-check (post-revamp)

| Item | Status |
|------|--------|
| Demo not blank after Render restart (seed) | |
| Multi-view navigation works (desk/tribunal/agent/portfolio/journal/autopilot/settings/help) | |
| Run cycle works on live demo | |
| Journal export downloads judge-ready JSON | |
| Dry-run badge always visible | |
| Cold start / 30–50s cycle UX clear | |
| Typecheck passes | |
| README still accurate after UI change | |

---

## Final pass notes

_Date:_  
_Auditor:_  
_Blockers before ship:_  
_Fable 5 design integrated?_  

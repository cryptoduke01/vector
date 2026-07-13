# Brand — Vector

_Status: active_

Vector is an autonomous AI trading agent for Bitget USDT perpetuals. A **Signal Tribunal**
of four independent channels (Technical, Funding, News, On-chain) votes *before* the LLM
(qwen3.6-plus) decides. Dry-run paper wallet by default — real prices, simulated orders.

## Mood

Premium autonomous trading desk. Linear's restraint · Bloomberg density without noise ·
Stripe/Vercel typography quality. Institutional, calm, sharp, expensive. Dark-first.
Dither/halftone texture (Bayer-matrix) is the signature graphic device — used sparingly on
hero surfaces, progress bars, and chart fills. Never neon gradients, never glassmorphism
spam, never crypto-twitter aesthetics.

## Palette (dark, default)

| Token | Value | Use |
|---|---|---|
| `--bg` | `#0a0a0c` | App background (near-black zinc) |
| `--bg-raised` | `#0e0e12` | Sidebar / topbar |
| `--card` | `#121217` | Elevated surface |
| `--card-inner` | `#17171d` | Nested surface |
| `--border` | `#1e1e26` | Hairline borders (1px only) |
| `--text` | `#f4f4f5` | Primary text (soft white, never pure) |
| `--text-secondary` | `#b0b0ba` | Secondary |
| `--text-muted` | `#83838f` | Meta / captions (AA on card) |
| `--accent` | `#f0a63c` | Amber — primary CTA + agent thinking. ONE accent, disciplined. |
| `--cyan` | `#38cfe0` | Live data only |
| `--purple` | `#a78bfa` | AI/agent only |
| `--green` | `#3fd08c` | Long / bullish |
| `--red` | `#f0655d` | Short / bearish |
| Hold / neutral | zinc grays | Never colored |
| Conflict | amber warning | Never panic red |

Light mode mirrors the same semantic logic on clean zinc/white.

## Typography

- **UI + display:** Switzer (Fontshare) — 400/500/600. Display headings tight (-0.03em),
  medium weight, never bold-heavy.
- **Data + numbers:** Geist Mono — every price, equity, score, and timestamp.
  `font-variant-numeric: tabular-nums` everywhere numbers change.
- Hierarchy: page title 20px → section 15px → card title 13px → meta 11–12px uppercase
  tracked labels → data in mono.

## Voice

Precise, confident, institutional. Short labels.
Good: "Four channels vote before Qwen." Bad: "🚀 AI moon bot!"
Always distinguish **Live data** vs **Simulated wallet** — premium, not apologetic.

## Motion

Micro 100ms / short 150ms / medium 250ms. `ease-out` on enter, `ease-in` on exit.
Never `transition: all`. Everything respects `prefers-reduced-motion`.
The 30–50s cycle wait is a first-class designed state, not a spinner.

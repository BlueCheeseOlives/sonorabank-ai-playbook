# Financial Analysis

```bash
# Financial Analysis (CLI Style)

===========================================================
NPV (2025–32) .... A: ~$32M | B: ~$28M | C: ~$36M
IRR ............... A: 20–25% | B: 15–18% | C: 18–22%
PI ................ A: 4.0 | B: 1.5 | C: 1.7
BCR ............... A: ~4.0 | B: ~1.5 | C: ~1.7
EVA ............... Positive earliest in Option A
Throughput ........ A: Service bottleneck | B: Analyst bottleneck | C: Sales bottleneck
===========================================================

Notes:
- NPV calculated assuming 10% discount rate, 2025–2032 horizon.
- Revenue shares based on Bloomberg Intelligence segments:
  A → Conversational AI (~0.01% share by 2032),
  B → Generative Advisory (~0.05% share),
  C → Business Services AI (~0.1% share).
- IRR approximations: annualized cashflow projections with 
  breakeven timelines factored.
- PI = NPV / Initial Cost (vendor case shown).
- BCR mirrors PI but focuses on benefits vs costs ratio.
===========================================================

```
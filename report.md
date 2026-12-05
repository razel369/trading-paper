# Paper trading — signal for the close of 2026-12-04
_Generated 2026-12-04 22:02 New York time. Research only, not investment advice._

## Tonight's orders (buy MOC at the close, sell overnight legs MOO at the next open)

**V6** — 50% SOXL + 50% Leg M' (blind-passed)
- 10% LLYX (2x LLY) — overnight
- 10% AMDL (2x AMD) — overnight
- 10% AMZU (2x AMZN) — overnight
- 10% MSFU (2x MSFT) — overnight
- 10% AAPU (2x AAPL) — overnight

**LegM** — Leg M' 100% (blind-passed)
- 20% LLYX (2x LLY) — overnight
- 20% AMDL (2x AMD) — overnight
- 20% AMZU (2x AMZN) — overnight
- 20% MSFU (2x MSFT) — overnight
- 20% AAPU (2x AAPL) — overnight

**V6A** — V6, Leg M' picks only if m250 > 10 bp (round 13, forward test)
- 10% LLYX (2x LLY) — overnight
- 10% AMDL (2x AMD) — overnight

**LegMA** — Leg M' 100%, picks only if m250 > 10 bp (round 13, forward test)
- 20% LLYX (2x LLY) — overnight
- 20% AMDL (2x AMD) — overnight

**V8** — 50%: best 2 of 8 liquid 3x funds by m250 + 50% LegMA (round 15, forward test)
- 25% UDOW (3x DIA) — overnight
- 25% FAS (3x XLF) — overnight
- 10% LLYX (2x LLY) — overnight
- 10% AMDL (2x AMD) — overnight

**V7** — Leg M', trend sleeve when idle (withdrawn, comparison)
- 20% LLYX (2x LLY) — overnight
- 20% AMDL (2x AMD) — overnight
- 20% AMZU (2x AMZN) — overnight
- 20% MSFU (2x MSFT) — overnight
- 20% AAPU (2x AAPL) — overnight

SOXX above 200-day MA: **False**. Leg M' picks: **LLY, AMD, AMZN, MSFT, AAPL**

### Leg M' ranking (top-20 by 20-day dollar volume)

```
       dv20_$M  above200  m250_bp
NVDA   59748.9     False     17.0
MU     25654.7     False     47.5
AMD    20758.1      True     20.1
AAPL   14890.7      True      2.2
MSFT   13707.7      True      5.1
SPCX   12864.8     False      NaN
TSLA   12457.9      True     -1.8
SNDK   11794.1     False     49.2
AMZN   11651.3      True      7.3
GOOGL  10581.4     False     -0.7
AVGO   10150.3     False     18.4
META    9166.6     False      6.6
INTC    6949.7     False     21.6
GOOG    6802.6     False     -3.1
TSM     6343.4     False     27.7
MRVL    4628.9     False     41.7
LLY     4290.0      True     24.8
NBIS    3707.4     False     32.3
CRWV    3545.4     False      4.5
BE      3426.3     False     67.4
```

## Performance since start (model = synthetic leverage as in backtests; real = actual funds)

| strategy | nights | model | real | last 5 real |
|---|---|---|---|---|
| V6 | 39 | -25.9% | -23.5% | +0.5 -0.1 -0.2 -0.2 -1.7 |
| LegM | 39 | -22.4% | -18.7% | +1.0 -0.2 -0.4 -0.4 -3.3 |
| V6A | 39 | -23.2% | -20.7% | +0.1 -0.0 -0.5 +0.5 -1.2 |
| LegMA | 39 | -16.6% | -12.4% | +0.2 -0.1 -1.0 +1.0 -2.4 |
| V8 | 39 | -12.0% | -9.9% | +0.4 +0.4 -0.5 -0.8 -1.6 |
| V7 | 39 | -22.2% | -18.4% | +1.0 -0.2 -0.4 -0.4 -3.3 |

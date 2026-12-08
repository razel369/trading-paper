# Paper trading — signal for the close of 2026-12-07
_Generated 2026-12-08 02:16 New York time. Research only, not investment advice._

## Tonight's orders (buy MOC at the close, sell overnight legs MOO at the next open)

**V6** — 50% SOXL + 50% Leg M' (blind-passed)
- 10% LLYX (2x LLY) — overnight
- 10% METU (2x META) — overnight
- 10% AMZU (2x AMZN) — overnight
- 10% MSFU (2x MSFT) — overnight
- 10% AAPU (2x AAPL) — overnight

**LegM** — Leg M' 100% (blind-passed)
- 20% LLYX (2x LLY) — overnight
- 20% METU (2x META) — overnight
- 20% AMZU (2x AMZN) — overnight
- 20% MSFU (2x MSFT) — overnight
- 20% AAPU (2x AAPL) — overnight

**V6A** — V6, Leg M' picks only if m250 > 10 bp (round 13, forward test)
- 10% LLYX (2x LLY) — overnight

**LegMA** — Leg M' 100%, picks only if m250 > 10 bp (round 13, forward test)
- 20% LLYX (2x LLY) — overnight

**V8** — 50%: best 2 of 8 liquid 3x funds by m250 + 50% LegMA (round 15, forward test)
- 25% FAS (3x XLF) — overnight
- 25% LABU (3x XBI) — overnight
- 10% LLYX (2x LLY) — overnight

**V7** — Leg M', trend sleeve when idle (withdrawn, comparison)
- 20% LLYX (2x LLY) — overnight
- 20% METU (2x META) — overnight
- 20% AMZU (2x AMZN) — overnight
- 20% MSFU (2x MSFT) — overnight
- 20% AAPU (2x AAPL) — overnight

SOXX above 200-day MA: **False**. Leg M' picks: **LLY, META, AMZN, MSFT, AAPL**

### Leg M' ranking (top-20 by 20-day dollar volume)

```
       dv20_$M  above200  m250_bp
NVDA   60249.7     False     14.3
MU     25155.0     False     44.0
AMD    20204.7     False     17.6
AAPL   14650.7      True      2.7
MSFT   13499.9      True      5.6
TSLA   13155.7     False     -5.0
SPCX   12636.2     False      NaN
SNDK   11593.2     False     44.5
AMZN   11485.1      True      7.5
GOOGL  10425.5     False      0.2
AVGO   10023.7     False     15.8
META    9201.8      True      7.6
GOOG    6701.2     False     -2.3
INTC    6699.6     False     19.4
TSM     6243.5     False     25.1
MRVL    4570.5     False     43.0
LLY     4243.5      True     25.2
NBIS    3647.0     False     30.5
CRWV    3541.2     False      5.1
PANW    3409.6      True     -3.5
```

## Performance since start (model = synthetic leverage as in backtests; real = actual funds)

| strategy | nights | model | real | last 5 real |
|---|---|---|---|---|
| V6 | 40 | -26.1% | -23.8% | -0.1 -0.2 -0.2 -1.7 -0.3 |
| LegM | 40 | -23.0% | -19.1% | -0.2 -0.4 -0.4 -3.3 -0.6 |
| V6A | 40 | -23.9% | -21.4% | -0.0 -0.5 +0.5 -1.2 -0.8 |
| LegMA | 40 | -18.2% | -13.9% | -0.1 -1.0 +1.0 -2.4 -1.7 |
| V8 | 40 | -12.4% | -10.3% | +0.4 -0.5 -0.8 -1.6 -0.4 |
| V7 | 40 | -22.8% | -18.9% | -0.2 -0.4 -0.4 -3.3 -0.6 |

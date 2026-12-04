# Paper trading — signal for the close of 2026-12-03
_Generated 2026-12-04 05:48 New York time. Research only, not investment advice._

## Tonight's orders (buy MOC at the close, sell overnight legs MOO at the next open)

**V6** — 50% SOXL + 50% Leg M' (blind-passed)
- 10% BE (1x, no 2x fund) — overnight
- 10% LLYX (2x LLY) — overnight
- 10% AMDL (2x AMD) — overnight
- 10% PLTU (2x PLTR) — overnight
- 10% AMZU (2x AMZN) — overnight

**LegM** — Leg M' 100% (blind-passed)
- 20% BE (1x, no 2x fund) — overnight
- 20% LLYX (2x LLY) — overnight
- 20% AMDL (2x AMD) — overnight
- 20% PLTU (2x PLTR) — overnight
- 20% AMZU (2x AMZN) — overnight

**V6A** — V6, Leg M' picks only if m250 > 10 bp (round 13, forward test)
- 10% BE (1x, no 2x fund) — overnight
- 10% LLYX (2x LLY) — overnight
- 10% AMDL (2x AMD) — overnight

**LegMA** — Leg M' 100%, picks only if m250 > 10 bp (round 13, forward test)
- 20% BE (1x, no 2x fund) — overnight
- 20% LLYX (2x LLY) — overnight
- 20% AMDL (2x AMD) — overnight

**V8** — 50%: best 2 of 8 liquid 3x funds by m250 + 50% LegMA (round 15, forward test)
- 25% UDOW (3x DIA) — overnight
- 25% UPRO (3x SPY) — overnight
- 10% BE (1x, no 2x fund) — overnight
- 10% LLYX (2x LLY) — overnight
- 10% AMDL (2x AMD) — overnight

**V7** — Leg M', trend sleeve when idle (withdrawn, comparison)
- 20% BE (1x, no 2x fund) — overnight
- 20% LLYX (2x LLY) — overnight
- 20% AMDL (2x AMD) — overnight
- 20% PLTU (2x PLTR) — overnight
- 20% AMZU (2x AMZN) — overnight

SOXX above 200-day MA: **False**. Leg M' picks: **BE, LLY, AMD, PLTR, AMZN**

### Leg M' ranking (top-20 by 20-day dollar volume)

```
       dv20_$M  above200  m250_bp
NVDA   60140.7     False     19.9
MU     26881.0     False     50.1
AMD    21416.1      True     22.4
AAPL   15597.2      True      1.9
MSFT   14210.2      True      6.0
SPCX   13453.0     False      NaN
TSLA   13184.2      True     -1.5
AMZN   12288.1      True      7.9
GOOGL  10925.7     False     -0.2
AVGO   10487.0     False     20.8
META    9608.2      True      6.5
INTC    7333.2     False     24.3
GOOG    7104.5     False     -2.6
TSM     6853.5     False     29.8
MRVL    4852.9     False     44.9
LLY     4410.7      True     24.5
NBIS    3853.6     False     34.2
PLTR    3681.6      True      8.0
CRWV    3603.0     False      8.3
BE      3576.1      True     68.6
```

## Performance since start (model = synthetic leverage as in backtests; real = actual funds)

| strategy | nights | model | real | last 5 real |
|---|---|---|---|---|
| V6 | 38 | -24.2% | -22.2% | +0.0 +0.5 -0.1 -0.2 -0.2 |
| LegM | 38 | -18.8% | -15.8% | +0.0 +1.0 -0.2 -0.4 -0.4 |
| V6A | 38 | -21.8% | -19.7% | +0.0 +0.1 -0.0 -0.5 +0.5 |
| LegMA | 38 | -13.6% | -10.2% | +0.0 +0.2 -0.1 -1.0 +1.0 |
| V8 | 38 | -10.1% | -8.5% | +1.2 +0.4 +0.4 -0.5 -0.8 |
| V7 | 38 | -18.6% | -15.6% | +1.7 +1.0 -0.2 -0.4 -0.4 |

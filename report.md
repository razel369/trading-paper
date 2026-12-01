# Paper trading — signal for the close of 2026-11-30
_Generated 2026-12-01 05:10 New York time. Research only, not investment advice._

## Tonight's orders (buy MOC at the close, sell overnight legs MOO at the next open)

**V6** — 50% SOXL + 50% Leg M' (blind-passed)
- 10% LLYX (2x LLY) — overnight
- 10% METU (2x META) — overnight
- 10% AMZU (2x AMZN) — overnight
- 10% PLTU (2x PLTR) — overnight
- 10% MSFU (2x MSFT) — overnight

**LegM** — Leg M' 100% (blind-passed)
- 20% LLYX (2x LLY) — overnight
- 20% METU (2x META) — overnight
- 20% AMZU (2x AMZN) — overnight
- 20% PLTU (2x PLTR) — overnight
- 20% MSFU (2x MSFT) — overnight

**V6A** — V6, Leg M' picks only if m250 > 10 bp (round 13, forward test)
- 10% LLYX (2x LLY) — overnight

**LegMA** — Leg M' 100%, picks only if m250 > 10 bp (round 13, forward test)
- 20% LLYX (2x LLY) — overnight

**V8** — 50%: best 2 of 8 liquid 3x funds by m250 + 50% LegMA (round 15, forward test)
- 25% UDOW (3x DIA) — overnight
- 25% UPRO (3x SPY) — overnight
- 10% LLYX (2x LLY) — overnight

**V7** — Leg M', trend sleeve when idle (withdrawn, comparison)
- 20% LLYX (2x LLY) — overnight
- 20% METU (2x META) — overnight
- 20% AMZU (2x AMZN) — overnight
- 20% PLTU (2x PLTR) — overnight
- 20% MSFU (2x MSFT) — overnight

SOXX above 200-day MA: **False**. Leg M' picks: **LLY, META, AMZN, PLTR, MSFT**

### Leg M' ranking (top-20 by 20-day dollar volume)

```
       dv20_$M  above200  m250_bp
NVDA   58487.2     False     21.8
MU     26598.7     False     47.6
AMD    22351.8     False     21.9
AAPL   17506.1      True      2.3
MSFT   15181.1      True      5.7
SPCX   14034.8     False      NaN
TSLA   13677.6      True     -0.5
AMZN   12776.1      True      9.0
SNDK   11932.9     False     49.5
GOOGL  11280.9     False      0.8
AVGO   10452.0     False     19.7
META   10444.2      True      9.1
INTC    8105.3     False     24.5
GOOG    7326.6     False     -1.6
TSM     6987.3     False     29.9
MRVL    5005.9     False     48.8
ORCL    4592.8     False      8.4
LLY     4425.7      True     23.6
PLTR    4225.5      True      7.9
NBIS    3848.7     False     34.1
```

## Performance since start (model = synthetic leverage as in backtests; real = actual funds)

| strategy | nights | model | real | last 5 real |
|---|---|---|---|---|
| V6 | 35 | -23.8% | -21.9% | +0.0 -1.6 -2.2 +0.0 +0.5 |
| LegM | 35 | -17.9% | -15.0% | +0.0 -3.3 -4.3 +0.0 +1.0 |
| V6A | 35 | -21.8% | -19.7% | +0.0 -1.3 +0.0 +0.0 +0.1 |
| LegMA | 35 | -13.6% | -10.2% | +0.0 -2.7 +0.0 +0.0 +0.2 |
| V8 | 35 | -9.3% | -7.6% | +1.4 -1.4 -1.8 +1.2 +0.4 |
| V7 | 35 | -17.7% | -14.8% | +2.4 -3.3 -4.3 +1.7 +1.0 |

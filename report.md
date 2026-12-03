# Paper trading — signal for the close of 2026-12-02
_Generated 2026-12-03 16:09 New York time. Research only, not investment advice._

## Tonight's orders (buy MOC at the close, sell overnight legs MOO at the next open)

**V6** — 50% SOXL + 50% Leg M' (blind-passed)
- 10% BE (1x, no 2x fund) — overnight
- 10% LLYX (2x LLY) — overnight
- 10% AMDL (2x AMD) — overnight
- 10% METU (2x META) — overnight
- 10% AMZU (2x AMZN) — overnight

**LegM** — Leg M' 100% (blind-passed)
- 20% BE (1x, no 2x fund) — overnight
- 20% LLYX (2x LLY) — overnight
- 20% AMDL (2x AMD) — overnight
- 20% METU (2x META) — overnight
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
- 20% METU (2x META) — overnight
- 20% AMZU (2x AMZN) — overnight

SOXX above 200-day MA: **False**. Leg M' picks: **BE, LLY, AMD, META, AMZN**

### Leg M' ranking (top-20 by 20-day dollar volume)

```
       dv20_$M  above200  m250_bp
NVDA   59641.4     False     21.8
MU     26993.1     False     48.4
AMD    21972.6      True     21.6
AAPL   16581.3      True      2.0
MSFT   15143.6      True      6.7
SPCX   13898.3     False      NaN
TSLA   13576.0      True     -0.8
AMZN   13078.3      True      8.7
GOOGL  11266.7     False      0.4
AVGO   10591.5     False     20.4
META   10301.1      True      9.4
INTC    7566.9     False     23.6
GOOG    7350.4     False     -2.0
TSM     6959.5     False     29.4
MRVL    4934.9     False     44.0
LLY     4484.0      True     24.4
ORCL    3988.7     False      7.5
PLTR    3842.7      True      8.1
NBIS    3842.4     False     34.1
BE      3668.3      True     67.8
```

## Performance since start (model = synthetic leverage as in backtests; real = actual funds)

| strategy | nights | model | real | last 5 real |
|---|---|---|---|---|
| V6 | 37 | -24.3% | -22.1% | -2.2 +0.0 +0.5 -0.1 -0.2 |
| LegM | 37 | -19.2% | -15.6% | -4.3 +0.0 +1.0 -0.2 -0.4 |
| V6A | 37 | -22.5% | -20.1% | +0.0 +0.0 +0.1 -0.0 -0.5 |
| LegMA | 37 | -15.0% | -11.1% | +0.0 +0.0 +0.2 -0.1 -1.0 |
| V8 | 37 | -9.7% | -7.7% | -1.8 +1.2 +0.4 +0.4 -0.5 |
| V7 | 37 | -18.9% | -15.3% | -4.3 +1.7 +1.0 -0.2 -0.4 |

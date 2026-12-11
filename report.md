# Paper trading — signal for the close of 2026-12-10
_Generated 2026-12-11 06:07 New York time. Research only, not investment advice._

## Tonight's orders (buy MOC at the close, sell overnight legs MOO at the next open)

**V6** — 50% SOXL + 50% Leg M' (blind-passed)
- 10% LLYX (2x LLY) — overnight
- 10% METU (2x META) — overnight
- 10% AMZU (2x AMZN) — overnight
- 10% PLTU (2x PLTR) — overnight
- 10% AAPU (2x AAPL) — overnight

**LegM** — Leg M' 100% (blind-passed)
- 20% LLYX (2x LLY) — overnight
- 20% METU (2x META) — overnight
- 20% AMZU (2x AMZN) — overnight
- 20% PLTU (2x PLTR) — overnight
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
- 20% PLTU (2x PLTR) — overnight
- 20% AAPU (2x AAPL) — overnight

SOXX above 200-day MA: **False**. Leg M' picks: **LLY, META, AMZN, PLTR, AAPL**

### Leg M' ranking (top-20 by 20-day dollar volume)

```
       dv20_$M  above200  m250_bp
NVDA   54568.9     False     14.4
MU     25813.9     False     43.8
AMD    17908.9     False     17.6
AAPL   14585.5      True      2.1
TSLA   13469.0     False     -6.1
MSFT   13174.5     False      5.4
SPCX   12538.6     False      NaN
AMZN   10977.9      True      7.4
SNDK   10959.3     False     43.9
GOOGL  10492.1     False      0.3
AVGO   10275.4     False     18.3
META    9123.6      True      9.7
GOOG    6742.1     False     -2.1
INTC    6224.4     False     18.6
TSM     6187.2     False     25.4
MRVL    4254.8     False     42.5
LLY     4138.6      True     23.7
PANW    3721.9      True     -4.4
NBIS    3350.2     False     32.0
PLTR    3327.5      True      7.0
```

## Performance since start (model = synthetic leverage as in backtests; real = actual funds)

| strategy | nights | model | real | last 5 real |
|---|---|---|---|---|
| V6 | 43 | -26.6% | -24.2% | -1.7 -0.3 +0.6 -0.5 -0.6 |
| LegM | 43 | -24.1% | -20.1% | -3.3 -0.6 +1.2 -1.1 -1.3 |
| V6A | 43 | -24.1% | -21.6% | -1.2 -0.8 +0.0 -0.1 -0.1 |
| LegMA | 43 | -18.7% | -14.3% | -2.4 -1.7 +0.0 -0.3 -0.2 |
| V8 | 43 | -14.3% | -12.4% | -1.6 -0.4 -0.2 -0.3 -1.8 |
| V7 | 43 | -23.8% | -19.9% | -3.3 -0.6 +1.2 -1.1 -1.3 |

# Paper trading — signal for the close of 2026-11-24
_Generated 2026-11-24 23:33 New York time. Research only, not investment advice._

## Tonight's orders (buy MOC at the close, sell overnight legs MOO at the next open)

**V6** — 50% SOXL + 50% Leg M' (blind-passed)
- 10% LLYX (2x LLY) — overnight
- 10% AMZU (2x AMZN) — overnight
- 10% PLTU (2x PLTR) — overnight
- 10% MSFU (2x MSFT) — overnight
- 10% AAPU (2x AAPL) — overnight

**LegM** — Leg M' 100% (blind-passed)
- 20% LLYX (2x LLY) — overnight
- 20% AMZU (2x AMZN) — overnight
- 20% PLTU (2x PLTR) — overnight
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
- 20% AMZU (2x AMZN) — overnight
- 20% PLTU (2x PLTR) — overnight
- 20% MSFU (2x MSFT) — overnight
- 20% AAPU (2x AAPL) — overnight

SOXX above 200-day MA: **False**. Leg M' picks: **LLY, AMZN, PLTR, MSFT, AAPL**

### Leg M' ranking (top-20 by 20-day dollar volume)

```
       dv20_$M  above200  m250_bp
NVDA   55739.3     False     25.0
MU     26618.3     False     48.6
AMD    22240.9     False     23.0
AAPL   17557.1      True      1.8
MSFT   15963.7      True      6.4
SPCX   14133.0     False      NaN
AMZN   13818.9      True      9.6
TSLA   13533.9      True     -1.7
GOOGL  13294.0     False      1.2
META   11742.8     False      8.5
AVGO   10379.6     False     19.0
INTC    9669.6     False     24.9
GOOG    8616.0     False     -1.4
TSM     6916.9     False     29.9
MRVL    5531.0     False     47.3
ORCL    5248.6     False     10.3
LLY     4556.8      True     22.7
PLTR    4318.9      True      8.3
LITE    4072.8     False     48.0
NBIS    3989.7     False     36.5
```

## Performance since start (model = synthetic leverage as in backtests; real = actual funds)

| strategy | nights | model | real | last 5 real |
|---|---|---|---|---|
| V6 | 32 | -22.6% | -20.5% | +0.5 +1.5 -1.1 +0.0 -1.6 |
| LegM | 32 | -15.4% | -12.0% | +0.9 +3.0 -2.3 +0.0 -3.3 |
| V6A | 32 | -22.0% | -19.8% | +0.1 +0.1 -0.6 +0.0 -1.3 |
| LegMA | 32 | -13.9% | -10.4% | +0.3 +0.2 -1.3 +0.0 -2.7 |
| V8 | 32 | -9.1% | -7.4% | -0.1 +0.9 -1.3 +1.4 -1.4 |
| V7 | 32 | -16.6% | -13.2% | +0.9 +3.0 -2.3 +2.4 -3.3 |

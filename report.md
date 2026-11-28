# Paper trading — signal for the close of 2026-11-27
_Generated 2026-11-27 22:30 New York time. Research only, not investment advice._

## Tonight's orders (buy MOC at the close, sell overnight legs MOO at the next open)

**V6** — 50% SOXL + 50% Leg M' (blind-passed)
- 10% LLYX (2x LLY) — overnight
- 10% AMZU (2x AMZN) — overnight
- 10% METU (2x META) — overnight
- 10% PLTU (2x PLTR) — overnight
- 10% MSFU (2x MSFT) — overnight

**LegM** — Leg M' 100% (blind-passed)
- 20% LLYX (2x LLY) — overnight
- 20% AMZU (2x AMZN) — overnight
- 20% METU (2x META) — overnight
- 20% PLTU (2x PLTR) — overnight
- 20% MSFU (2x MSFT) — overnight

**V6A** — V6, Leg M' picks only if m250 > 10 bp (round 13, forward test)
- 10% LLYX (2x LLY) — overnight

**LegMA** — Leg M' 100%, picks only if m250 > 10 bp (round 13, forward test)
- 20% LLYX (2x LLY) — overnight

**V8** — 50%: best 2 of 8 liquid 3x funds by m250 + 50% LegMA (round 15, forward test)
- 25% UDOW (3x DIA) — overnight
- 25% FAS (3x XLF) — overnight
- 10% LLYX (2x LLY) — overnight

**V7** — Leg M', trend sleeve when idle (withdrawn, comparison)
- 20% LLYX (2x LLY) — overnight
- 20% AMZU (2x AMZN) — overnight
- 20% METU (2x META) — overnight
- 20% PLTU (2x PLTR) — overnight
- 20% MSFU (2x MSFT) — overnight

SOXX above 200-day MA: **False**. Leg M' picks: **LLY, AMZN, META, PLTR, MSFT**

### Leg M' ranking (top-20 by 20-day dollar volume)

```
       dv20_$M  above200  m250_bp
NVDA   58063.5     False     22.2
MU     26534.7     False     45.2
AMD    22743.3     False     20.3
AAPL   17574.0      True      2.1
MSFT   15129.1      True      5.4
SPCX   14216.0     False      NaN
TSLA   13551.6      True     -2.4
AMZN   13446.4      True      8.6
GOOGL  11162.0     False      0.0
META   10611.6      True      8.5
AVGO   10470.5     False     17.5
INTC    9230.6     False     23.3
GOOG    7303.1     False     -2.5
TSM     7117.3     False     27.9
MRVL    5184.5     False     47.5
ORCL    4665.1     False      7.7
LLY     4451.1      True     23.0
PLTR    4222.3      True      6.8
NBIS    3873.9     False     32.7
LITE    3652.4     False     48.6
```

## Performance since start (model = synthetic leverage as in backtests; real = actual funds)

| strategy | nights | model | real | last 5 real |
|---|---|---|---|---|
| V6 | 34 | -24.3% | -22.2% | -1.1 +0.0 -1.6 -2.2 +0.0 |
| LegM | 34 | -19.0% | -15.8% | -2.3 +0.0 -3.3 -4.3 +0.0 |
| V6A | 34 | -22.0% | -19.8% | -0.6 +0.0 -1.3 +0.0 +0.0 |
| LegMA | 34 | -14.0% | -10.4% | -1.3 +0.0 -2.7 +0.0 +0.0 |
| V8 | 34 | -9.8% | -8.0% | -1.3 +1.4 -1.4 -1.8 +1.2 |
| V7 | 34 | -18.8% | -15.6% | -2.3 +2.4 -3.3 -4.3 +1.7 |

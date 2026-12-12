# Paper trading — signal for the close of 2026-12-11
_Generated 2026-12-12 06:28 New York time. Research only, not investment advice._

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
- 10% METU (2x META) — overnight

**LegMA** — Leg M' 100%, picks only if m250 > 10 bp (round 13, forward test)
- 20% LLYX (2x LLY) — overnight
- 20% METU (2x META) — overnight

**V8** — 50%: best 2 of 8 liquid 3x funds by m250 + 50% LegMA (round 15, forward test)
- 25% FAS (3x XLF) — overnight
- 25% LABU (3x XBI) — overnight
- 10% LLYX (2x LLY) — overnight
- 10% METU (2x META) — overnight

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
NVDA   50123.5     False     14.3
MU     26365.7     False     45.2
AMD    16796.7     False     18.2
AAPL   14720.7      True      2.1
SPCX   13466.9     False      NaN
TSLA   13435.7     False     -6.5
MSFT   13281.7     False      5.3
AMZN   10975.4      True      7.6
SNDK   10737.2     False     46.1
GOOGL  10567.3     False     -0.7
AVGO   10525.8     False     21.9
META    9567.6      True     11.0
GOOG    6809.6     False     -3.0
INTC    6197.9     False     19.2
TSM     6180.2     False     25.3
MRVL    4217.9     False     43.2
LLY     4166.1      True     23.7
PANW    3805.5      True     -4.3
PLTR    3389.0      True      6.8
DELL    3366.4     False     21.8
```

## Performance since start (model = synthetic leverage as in backtests; real = actual funds)

| strategy | nights | model | real | last 5 real |
|---|---|---|---|---|
| V6 | 44 | -26.4% | -24.1% | -0.3 +0.6 -0.5 -0.6 +0.2 |
| LegM | 44 | -23.6% | -19.8% | -0.6 +1.2 -1.1 -1.3 +0.4 |
| V6A | 44 | -24.1% | -21.6% | -0.8 +0.0 -0.1 -0.1 -0.0 |
| LegMA | 44 | -18.7% | -14.4% | -1.7 +0.0 -0.3 -0.2 -0.1 |
| V8 | 44 | -14.6% | -12.8% | -0.4 -0.2 -0.3 -1.8 -0.5 |
| V7 | 44 | -23.3% | -19.5% | -0.6 +1.2 -1.1 -1.3 +0.4 |

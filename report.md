# Paper trading — signal for the close of 2026-12-14
_Generated 2026-12-15 10:40 New York time. Research only, not investment advice._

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
NVDA   48464.9     False     13.6
MU     26832.2     False     44.7
AMD    15938.7     False     17.7
AAPL   14785.2      True      2.0
SPCX   13726.5     False      NaN
TSLA   13603.6     False     -6.5
MSFT   13177.2     False      5.3
AMZN   11045.6      True      7.4
SNDK   10634.1     False     45.0
AVGO   10611.8     False     21.9
GOOGL  10559.5     False     -0.8
META    9615.2      True     10.9
GOOG    6797.9     False     -3.1
TSM     6139.1     False     24.8
INTC    6120.8     False     18.3
LLY     4234.8      True     23.3
MRVL    4189.5     False     43.8
PANW    3848.9      True     -5.4
ORCL    3411.8     False      9.3
PLTR    3409.6      True      6.3
```

## Performance since start (model = synthetic leverage as in backtests; real = actual funds)

| strategy | nights | model | real | last 5 real |
|---|---|---|---|---|
| V6 | 45 | -26.4% | -24.0% | +0.6 -0.5 -0.6 +0.2 +0.1 |
| LegM | 45 | -23.7% | -19.6% | +1.2 -1.1 -1.3 +0.4 +0.2 |
| V6A | 45 | -24.2% | -21.5% | +0.0 -0.1 -0.1 -0.0 +0.1 |
| LegMA | 45 | -18.9% | -14.3% | +0.0 -0.3 -0.2 -0.1 +0.1 |
| V8 | 45 | -14.0% | -11.9% | -0.2 -0.3 -1.8 -0.5 +1.0 |
| V7 | 45 | -23.4% | -19.4% | +1.2 -1.1 -1.3 +0.4 +0.2 |

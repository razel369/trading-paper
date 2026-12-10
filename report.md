# Paper trading — signal for the close of 2026-12-09
_Generated 2026-12-10 04:56 New York time. Research only, not investment advice._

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
- 25% UDOW (3x DIA) — overnight
- 25% FAS (3x XLF) — overnight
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
NVDA   55811.5     False     14.3
MU     25645.8     False     44.2
AMD    18631.4     False     17.7
AAPL   14509.9      True      2.6
TSLA   13442.0     False     -6.4
MSFT   13359.9      True      5.7
SPCX   12681.2     False      NaN
SNDK   11340.3     False     44.3
AMZN   11041.2      True      7.6
GOOGL  10400.1     False      0.7
AVGO    9928.2     False     16.6
META    9131.6      True      8.9
GOOG    6679.6     False     -1.6
INTC    6397.2     False     19.2
TSM     6149.3     False     25.6
MRVL    4383.9     False     42.4
LLY     4074.5      True     24.6
PANW    3660.1      True     -4.0
NBIS    3559.7     False     31.6
CRWV    3397.9     False      7.2
```

## Performance since start (model = synthetic leverage as in backtests; real = actual funds)

| strategy | nights | model | real | last 5 real |
|---|---|---|---|---|
| V6 | 42 | -26.1% | -23.7% | -0.2 -1.7 -0.3 +0.6 -0.5 |
| LegM | 42 | -23.0% | -19.1% | -0.4 -3.3 -0.6 +1.2 -1.1 |
| V6A | 42 | -24.0% | -21.5% | +0.5 -1.2 -0.8 +0.0 -0.1 |
| LegMA | 42 | -18.4% | -14.1% | +1.0 -2.4 -1.7 +0.0 -0.3 |
| V8 | 42 | -12.9% | -10.8% | -0.8 -1.6 -0.4 -0.2 -0.3 |
| V7 | 42 | -22.8% | -18.8% | -0.4 -3.3 -0.6 +1.2 -1.1 |

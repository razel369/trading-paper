# Paper trading — signal for the close of 2026-12-21
_Generated 2026-12-21 21:51 New York time. Research only, not investment advice._

## Tonight's orders (buy MOC at the close, sell overnight legs MOO at the next open)

**V6** — 50% SOXL + 50% Leg M' (blind-passed)
- 10% AVGX (2x AVGO) — overnight
- 10% LLYX (2x LLY) — overnight
- 10% AMDL (2x AMD) — overnight
- 10% METU (2x META) — overnight
- 10% AMZU (2x AMZN) — overnight

**LegM** — Leg M' 100% (blind-passed)
- 20% AVGX (2x AVGO) — overnight
- 20% LLYX (2x LLY) — overnight
- 20% AMDL (2x AMD) — overnight
- 20% METU (2x META) — overnight
- 20% AMZU (2x AMZN) — overnight

**V6A** — V6, Leg M' picks only if m250 > 10 bp (round 13, forward test)
- 10% AVGX (2x AVGO) — overnight
- 10% LLYX (2x LLY) — overnight
- 10% AMDL (2x AMD) — overnight
- 10% METU (2x META) — overnight

**LegMA** — Leg M' 100%, picks only if m250 > 10 bp (round 13, forward test)
- 20% AVGX (2x AVGO) — overnight
- 20% LLYX (2x LLY) — overnight
- 20% AMDL (2x AMD) — overnight
- 20% METU (2x META) — overnight

**V8** — 50%: best 2 of 8 liquid 3x funds by m250 + 50% LegMA (round 15, forward test)
- 25% FAS (3x XLF) — overnight
- 25% LABU (3x XBI) — overnight
- 10% AVGX (2x AVGO) — overnight
- 10% LLYX (2x LLY) — overnight
- 10% AMDL (2x AMD) — overnight
- 10% METU (2x META) — overnight

**V7** — Leg M', trend sleeve when idle (withdrawn, comparison)
- 20% AVGX (2x AVGO) — overnight
- 20% LLYX (2x LLY) — overnight
- 20% AMDL (2x AMD) — overnight
- 20% METU (2x META) — overnight
- 20% AMZU (2x AMZN) — overnight

SOXX above 200-day MA: **False**. Leg M' picks: **AVGO, LLY, AMD, META, AMZN**

### Leg M' ranking (top-20 by 20-day dollar volume)

```
       dv20_$M  above200  m250_bp
NVDA   44541.9     False     15.9
MU     30255.3     False     37.7
SPCX   16404.7     False      NaN
AAPL   16259.0      True      1.9
TSLA   14022.0      True     -4.3
MSFT   13427.4      True      7.8
AMD    13327.6      True     18.3
AVGO   12491.5      True     22.3
AMZN   11227.6      True      8.0
GOOGL  10532.2     False      1.3
SNDK   10412.2     False     39.2
META   10005.0      True     14.0
GOOG    6982.2     False     -1.0
INTC    5949.6     False     17.0
TSM     5307.9     False     25.1
LLY     4335.8      True     21.9
MRVL    4304.8     False     43.9
ORCL    4240.2     False     12.6
PANW    3798.9      True     -2.3
PLTR    3710.2      True      7.9
```

## Performance since start (model = synthetic leverage as in backtests; real = actual funds)

| strategy | nights | model | real | last 5 real |
|---|---|---|---|---|
| V6 | 50 | -26.6% | -24.3% | +1.2 +0.0 +0.0 -1.8 +0.2 |
| LegM | 50 | -24.1% | -20.4% | +2.4 +0.0 +0.0 -3.7 +0.4 |
| V6A | 50 | -25.0% | -22.4% | +0.5 +0.0 +0.0 -1.8 +0.2 |
| LegMA | 50 | -20.5% | -16.3% | +1.0 +0.0 +0.0 -3.7 +0.4 |
| V8 | 50 | -14.3% | -12.6% | +1.0 +0.0 +0.0 -2.2 +0.4 |
| V7 | 50 | -20.7% | -16.9% | +2.4 +2.2 +1.9 -3.7 +0.4 |

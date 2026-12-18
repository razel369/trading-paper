# Paper trading — signal for the close of 2026-12-17
_Generated 2026-12-17 19:58 New York time. Research only, not investment advice._

## Tonight's orders (buy MOC at the close, sell overnight legs MOO at the next open)

**V6** — 50% SOXL + 50% Leg M' (blind-passed)
- 10% MUU (2x MU) — overnight
- 10% AVGX (2x AVGO) — overnight
- 10% LLYX (2x LLY) — overnight
- 10% AMDL (2x AMD) — overnight
- 10% METU (2x META) — overnight

**LegM** — Leg M' 100% (blind-passed)
- 20% MUU (2x MU) — overnight
- 20% AVGX (2x AVGO) — overnight
- 20% LLYX (2x LLY) — overnight
- 20% AMDL (2x AMD) — overnight
- 20% METU (2x META) — overnight

**V6A** — V6, Leg M' picks only if m250 > 10 bp (round 13, forward test)
- 10% MUU (2x MU) — overnight
- 10% AVGX (2x AVGO) — overnight
- 10% LLYX (2x LLY) — overnight
- 10% AMDL (2x AMD) — overnight
- 10% METU (2x META) — overnight

**LegMA** — Leg M' 100%, picks only if m250 > 10 bp (round 13, forward test)
- 20% MUU (2x MU) — overnight
- 20% AVGX (2x AVGO) — overnight
- 20% LLYX (2x LLY) — overnight
- 20% AMDL (2x AMD) — overnight
- 20% METU (2x META) — overnight

**V8** — 50%: best 2 of 8 liquid 3x funds by m250 + 50% LegMA (round 15, forward test)
- 25% FAS (3x XLF) — overnight
- 25% LABU (3x XBI) — overnight
- 10% MUU (2x MU) — overnight
- 10% AVGX (2x AVGO) — overnight
- 10% LLYX (2x LLY) — overnight
- 10% AMDL (2x AMD) — overnight
- 10% METU (2x META) — overnight

**V7** — Leg M', trend sleeve when idle (withdrawn, comparison)
- 20% MUU (2x MU) — overnight
- 20% AVGX (2x AVGO) — overnight
- 20% LLYX (2x LLY) — overnight
- 20% AMDL (2x AMD) — overnight
- 20% METU (2x META) — overnight

SOXX above 200-day MA: **False**. Leg M' picks: **MU, AVGO, LLY, AMD, META**

### Leg M' ranking (top-20 by 20-day dollar volume)

```
       dv20_$M  above200  m250_bp
NVDA   46449.8     False     16.1
MU     29096.2      True     42.9
AAPL   15210.2      True      1.6
AMD    15158.3      True     21.1
SPCX   14332.0     False      NaN
TSLA   13644.5     False     -3.9
MSFT   13215.7     False      6.8
AVGO   11308.3      True     23.5
AMZN   11080.7      True      7.4
GOOGL  10573.8     False     -0.0
SNDK   10398.2     False     45.1
META    9970.3      True     13.2
GOOG    6817.0     False     -2.3
INTC    6167.9     False     19.8
TSM     5791.0     False     26.0
MRVL    4300.5     False     46.0
ORCL    4196.3     False     14.5
LLY     4186.7      True     22.2
PANW    3799.4      True     -3.8
PLTR    3482.1      True      7.9
```

## Performance since start (model = synthetic leverage as in backtests; real = actual funds)

| strategy | nights | model | real | last 5 real |
|---|---|---|---|---|
| V6 | 48 | -25.5% | -23.1% | +0.2 +0.1 +1.2 +0.0 +0.0 |
| LegM | 48 | -21.7% | -17.7% | +0.4 +0.2 +2.4 +0.0 +0.0 |
| V6A | 48 | -23.8% | -21.1% | -0.0 +0.1 +0.5 +0.0 +0.0 |
| LegMA | 48 | -18.0% | -13.4% | -0.1 +0.1 +1.0 +0.0 +0.0 |
| V8 | 48 | -13.0% | -11.0% | -0.5 +1.0 +1.0 +0.0 +0.0 |
| V7 | 48 | -18.2% | -14.0% | +0.4 +0.2 +2.4 +2.2 +1.9 |

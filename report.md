# Paper trading — signal for the close of 2026-12-18
_Generated 2026-12-18 19:52 New York time. Research only, not investment advice._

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
MU     30865.5      True     39.5
AAPL   16965.1      True      2.0
SPCX   16460.3     False      NaN
AMD    14309.9      True     20.0
TSLA   14287.5      True     -4.4
MSFT   13901.7      True      7.1
AVGO   12824.8      True     22.7
AMZN   11584.4      True      7.7
GOOGL  10726.2     False     -0.0
SNDK   10473.3     False     41.5
META   10214.3      True     13.5
GOOG    7120.2     False     -2.3
INTC    6257.5     False     18.6
TSM     5711.5     False     25.2
MRVL    4409.9     False     45.2
LLY     4347.4      True     22.0
ORCL    4316.4     False     12.3
PANW    3821.9      True     -2.8
PLTR    3752.2      True      7.8
CSCO    3416.8      True     12.4
```

## Performance since start (model = synthetic leverage as in backtests; real = actual funds)

| strategy | nights | model | real | last 5 real |
|---|---|---|---|---|
| V6 | 49 | -26.8% | -24.5% | +0.1 +1.2 +0.0 +0.0 -1.8 |
| LegM | 49 | -24.4% | -20.7% | +0.2 +2.4 +0.0 +0.0 -3.7 |
| V6A | 49 | -25.1% | -22.6% | +0.1 +0.5 +0.0 +0.0 -1.8 |
| LegMA | 49 | -20.9% | -16.6% | +0.1 +1.0 +0.0 +0.0 -3.7 |
| V8 | 49 | -14.8% | -13.0% | +1.0 +1.0 +0.0 +0.0 -2.2 |
| V7 | 49 | -21.0% | -17.2% | +0.2 +2.4 +2.2 +1.9 -3.7 |

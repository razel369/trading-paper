# Paper trading — signal for the close of 2026-12-28
_Generated 2026-12-28 22:58 New York time. Research only, not investment advice._

## Tonight's orders (buy MOC at the close, sell overnight legs MOO at the next open)

**V6** — 50% SOXL + 50% Leg M' (blind-passed)
- 10% LLYX (2x LLY) — overnight
- 10% AVGX (2x AVGO) — overnight
- 10% AMDL (2x AMD) — overnight
- 10% METU (2x META) — overnight
- 10% CSCO (1x, no 2x fund) — overnight

**LegM** — Leg M' 100% (blind-passed)
- 20% LLYX (2x LLY) — overnight
- 20% AVGX (2x AVGO) — overnight
- 20% AMDL (2x AMD) — overnight
- 20% METU (2x META) — overnight
- 20% CSCO (1x, no 2x fund) — overnight

**V6A** — V6, Leg M' picks only if m250 > 10 bp (round 13, forward test)
- 10% LLYX (2x LLY) — overnight
- 10% AVGX (2x AVGO) — overnight
- 10% AMDL (2x AMD) — overnight
- 10% METU (2x META) — overnight
- 10% CSCO (1x, no 2x fund) — overnight

**LegMA** — Leg M' 100%, picks only if m250 > 10 bp (round 13, forward test)
- 20% LLYX (2x LLY) — overnight
- 20% AVGX (2x AVGO) — overnight
- 20% AMDL (2x AMD) — overnight
- 20% METU (2x META) — overnight
- 20% CSCO (1x, no 2x fund) — overnight

**V8** — 50%: best 2 of 8 liquid 3x funds by m250 + 50% LegMA (round 15, forward test)
- 25% UPRO (3x SPY) — overnight
- 25% FAS (3x XLF) — overnight
- 10% LLYX (2x LLY) — overnight
- 10% AVGX (2x AVGO) — overnight
- 10% AMDL (2x AMD) — overnight
- 10% METU (2x META) — overnight
- 10% CSCO (1x, no 2x fund) — overnight

**V7** — Leg M', trend sleeve when idle (withdrawn, comparison)
- 20% LLYX (2x LLY) — overnight
- 20% AVGX (2x AVGO) — overnight
- 20% AMDL (2x AMD) — overnight
- 20% METU (2x META) — overnight
- 20% CSCO (1x, no 2x fund) — overnight

SOXX above 200-day MA: **False**. Leg M' picks: **LLY, AVGO, AMD, META, CSCO**

### Leg M' ranking (top-20 by 20-day dollar volume)

```
       dv20_$M  above200  m250_bp
NVDA   35631.4     False     13.4
MU     28383.1     False     32.7
SPCX   16179.9     False      NaN
AAPL   14733.1      True      2.7
TSLA   12831.6      True     -4.4
MSFT   12273.7      True      8.7
AVGO   11978.4      True     20.8
AMD    11180.2      True     15.8
AMZN   10360.2      True      8.2
SNDK    9864.4     False     33.7
GOOGL   9611.7     False      1.0
META    9408.2      True     14.7
GOOG    6306.7     False     -1.4
INTC    5282.9     False     15.7
TSM     4419.7     False     22.1
LLY     4013.5      True     23.1
MRVL    3988.1     False     39.8
ORCL    3987.4     False     12.0
CSCO    3836.1      True     12.2
PANW    3709.4      True     -2.2
```

## Performance since start (model = synthetic leverage as in backtests; real = actual funds)

| strategy | nights | model | real | last 5 real |
|---|---|---|---|---|
| V6 | 54 | -27.5% | -25.3% | +0.2 -1.3 +0.0 +0.0 +0.0 |
| LegM | 54 | -25.9% | -22.4% | +0.4 -2.6 +0.0 +0.0 +0.0 |
| V6A | 54 | -25.9% | -23.5% | +0.2 -1.3 +0.0 +0.0 +0.0 |
| LegMA | 54 | -22.6% | -18.5% | +0.4 -2.7 +0.0 +0.0 +0.0 |
| V8 | 54 | -15.1% | -13.6% | +0.4 -1.2 +0.0 +0.0 +0.0 |
| V7 | 54 | -21.9% | -18.3% | +0.4 -2.6 +0.3 +0.2 +0.4 |

# Paper trading — signal for the close of 2026-12-01
_Generated 2026-12-02 12:00 New York time. Research only, not investment advice._

## Tonight's orders (buy MOC at the close, sell overnight legs MOO at the next open)

**V6** — 50% SOXL + 50% Leg M' (blind-passed)
- 10% BE (1x, no 2x fund) — overnight
- 10% LLYX (2x LLY) — overnight
- 10% AMDL (2x AMD) — overnight
- 10% METU (2x META) — overnight
- 10% AMZU (2x AMZN) — overnight

**LegM** — Leg M' 100% (blind-passed)
- 20% BE (1x, no 2x fund) — overnight
- 20% LLYX (2x LLY) — overnight
- 20% AMDL (2x AMD) — overnight
- 20% METU (2x META) — overnight
- 20% AMZU (2x AMZN) — overnight

**V6A** — V6, Leg M' picks only if m250 > 10 bp (round 13, forward test)
- 10% BE (1x, no 2x fund) — overnight
- 10% LLYX (2x LLY) — overnight
- 10% AMDL (2x AMD) — overnight

**LegMA** — Leg M' 100%, picks only if m250 > 10 bp (round 13, forward test)
- 20% BE (1x, no 2x fund) — overnight
- 20% LLYX (2x LLY) — overnight
- 20% AMDL (2x AMD) — overnight

**V8** — 50%: best 2 of 8 liquid 3x funds by m250 + 50% LegMA (round 15, forward test)
- 25% UDOW (3x DIA) — overnight
- 25% UPRO (3x SPY) — overnight
- 10% BE (1x, no 2x fund) — overnight
- 10% LLYX (2x LLY) — overnight
- 10% AMDL (2x AMD) — overnight

**V7** — Leg M', trend sleeve when idle (withdrawn, comparison)
- 20% BE (1x, no 2x fund) — overnight
- 20% LLYX (2x LLY) — overnight
- 20% AMDL (2x AMD) — overnight
- 20% METU (2x META) — overnight
- 20% AMZU (2x AMZN) — overnight

SOXX above 200-day MA: **False**. Leg M' picks: **BE, LLY, AMD, META, AMZN**

### Leg M' ranking (top-20 by 20-day dollar volume)

```
       dv20_$M  above200  m250_bp
NVDA   59107.2     False     22.6
MU     26701.8     False     48.9
AMD    22291.5      True     22.6
AAPL   17086.7      True      1.9
MSFT   15115.1      True      5.5
SPCX   14005.4     False      NaN
TSLA   13550.9      True     -0.1
AMZN   12803.3      True      8.1
GOOGL  11232.4     False      0.6
AVGO   10576.4     False     20.5
META   10336.7      True      9.0
INTC    7735.9     False     24.6
GOOG    7372.9     False     -1.9
TSM     6986.7     False     30.0
MRVL    4884.9     False     49.4
LLY     4444.2      True     24.0
ORCL    4389.6     False      7.9
PLTR    4139.4      True      8.0
NBIS    3858.2     False     35.2
BE      3631.8      True     68.2
```

## Performance since start (model = synthetic leverage as in backtests; real = actual funds)

| strategy | nights | model | real | last 5 real |
|---|---|---|---|---|
| V6 | 36 | -23.8% | -21.9% | -1.6 -2.2 +0.0 +0.5 -0.1 |
| LegM | 36 | -18.1% | -15.2% | -3.3 -4.3 +0.0 +1.0 -0.2 |
| V6A | 36 | -21.7% | -19.7% | -1.3 +0.0 +0.0 +0.1 -0.0 |
| LegMA | 36 | -13.4% | -10.2% | -2.7 +0.0 +0.0 +0.2 -0.1 |
| V8 | 36 | -8.8% | -7.2% | -1.4 -1.8 +1.2 +0.4 +0.4 |
| V7 | 36 | -17.9% | -14.9% | -3.3 -4.3 +1.7 +1.0 -0.2 |

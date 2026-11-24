# Paper trading — signal for the close of 2026-11-23
_Generated 2026-11-24 00:29 New York time. Research only, not investment advice._

## Tonight's orders (buy MOC at the close, sell overnight legs MOO at the next open)

**V6** — 50% SOXL + 50% Leg M' (blind-passed)
- 10% AMDL (2x AMD) — overnight
- 10% LLYX (2x LLY) — overnight
- 10% AMZU (2x AMZN) — overnight
- 10% PLTU (2x PLTR) — overnight
- 10% MSFU (2x MSFT) — overnight

**LegM** — Leg M' 100% (blind-passed)
- 20% AMDL (2x AMD) — overnight
- 20% LLYX (2x LLY) — overnight
- 20% AMZU (2x AMZN) — overnight
- 20% PLTU (2x PLTR) — overnight
- 20% MSFU (2x MSFT) — overnight

**V6A** — V6, Leg M' picks only if m250 > 10 bp (round 13, forward test)
- 10% AMDL (2x AMD) — overnight
- 10% LLYX (2x LLY) — overnight
- 10% AMZU (2x AMZN) — overnight

**LegMA** — Leg M' 100%, picks only if m250 > 10 bp (round 13, forward test)
- 20% AMDL (2x AMD) — overnight
- 20% LLYX (2x LLY) — overnight
- 20% AMZU (2x AMZN) — overnight

**V8** — 50%: best 2 of 8 liquid 3x funds by m250 + 50% LegMA (round 15, forward test)
- 25% FAS (3x XLF) — overnight
- 25% LABU (3x XBI) — overnight
- 10% AMDL (2x AMD) — overnight
- 10% LLYX (2x LLY) — overnight
- 10% AMZU (2x AMZN) — overnight

**V7** — Leg M', trend sleeve when idle (withdrawn, comparison)
- 20% AMDL (2x AMD) — overnight
- 20% LLYX (2x LLY) — overnight
- 20% AMZU (2x AMZN) — overnight
- 20% PLTU (2x PLTR) — overnight
- 20% MSFU (2x MSFT) — overnight

SOXX above 200-day MA: **False**. Leg M' picks: **AMD, LLY, AMZN, PLTR, MSFT**

### Leg M' ranking (top-20 by 20-day dollar volume)

```
       dv20_$M  above200  m250_bp
NVDA   53655.1     False     24.7
MU     26459.0     False     49.9
AMD    21862.2      True     23.0
AAPL   17520.0      True      1.8
MSFT   15907.5      True      6.6
SPCX   14191.0     False      NaN
TSLA   13902.9      True     -1.8
AMZN   13826.9      True     10.1
GOOGL  13279.3     False      2.2
META   12974.7     False      9.7
AVGO   10346.0     False     21.4
INTC    9729.6     False     26.2
GOOG    8565.4     False     -0.3
TSM     6812.0     False     30.5
MRVL    5534.0     False     48.1
ORCL    5303.1     False      9.9
LLY     4458.3      True     22.7
PLTR    4349.7      True      8.2
LITE    4188.1     False     48.4
NBIS    4039.0     False     36.6
```

## Performance since start (model = synthetic leverage as in backtests; real = actual funds)

| strategy | nights | model | real | last 5 real |
|---|---|---|---|---|
| V6 | 31 | -21.2% | -19.2% | -0.1 +0.5 +1.5 -1.1 +0.0 |
| LegM | 31 | -12.4% | -9.0% | -0.1 +0.9 +3.0 -2.3 +0.0 |
| V6A | 31 | -20.8% | -18.7% | +0.0 +0.1 +0.1 -0.6 +0.0 |
| LegMA | 31 | -11.4% | -8.0% | +0.1 +0.3 +0.2 -1.3 +0.0 |
| V8 | 31 | -7.8% | -6.1% | -0.8 -0.1 +0.9 -1.3 +1.4 |
| V7 | 31 | -13.5% | -10.3% | -0.1 +0.9 +3.0 -2.3 +2.4 |

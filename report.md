# Paper trading — signal for the close of 2026-12-08
_Generated 2026-12-09 01:06 New York time. Research only, not investment advice._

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
NVDA   57630.4     False     14.3
MU     24819.4     False     44.7
AMD    19314.6     False     18.0
AAPL   14470.2      True      2.8
MSFT   13461.7      True      6.0
TSLA   13220.2     False     -5.7
SPCX   12443.9     False      NaN
SNDK   11381.7     False     44.8
AMZN   11199.1      True      7.7
GOOGL  10365.7     False      0.6
AVGO    9814.2     False     16.3
META    9144.5      True      8.4
GOOG    6618.3     False     -1.8
INTC    6449.3     False     19.3
TSM     6166.7     False     25.7
MRVL    4432.7     False     43.7
LLY     4135.3      True     25.0
NBIS    3590.6     False     31.5
PANW    3551.7      True     -3.0
CRWV    3509.4     False      6.4
```

## Performance since start (model = synthetic leverage as in backtests; real = actual funds)

| strategy | nights | model | real | last 5 real |
|---|---|---|---|---|
| V6 | 41 | -25.7% | -23.3% | -0.2 -0.2 -1.7 -0.3 +0.6 |
| LegM | 41 | -22.1% | -18.2% | -0.4 -0.4 -3.3 -0.6 +1.2 |
| V6A | 41 | -23.9% | -21.4% | -0.5 +0.5 -1.2 -0.8 +0.0 |
| LegMA | 41 | -18.2% | -13.9% | -1.0 +1.0 -2.4 -1.7 +0.0 |
| V8 | 41 | -12.6% | -10.5% | -0.5 -0.8 -1.6 -0.4 -0.2 |
| V7 | 41 | -21.8% | -17.9% | -0.4 -0.4 -3.3 -0.6 +1.2 |

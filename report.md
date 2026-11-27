# Paper trading — signal for the close of 2026-11-25
_Generated 2026-11-26 22:46 New York time. Research only, not investment advice._

## Tonight's orders (buy MOC at the close, sell overnight legs MOO at the next open)

**V6** — 50% SOXL + 50% Leg M' (blind-passed)
- cash

**LegM** — Leg M' 100% (blind-passed)
- cash

**V6A** — V6, Leg M' picks only if m250 > 10 bp (round 13, forward test)
- cash

**LegMA** — Leg M' 100%, picks only if m250 > 10 bp (round 13, forward test)
- cash

**V8** — 50%: best 2 of 8 liquid 3x funds by m250 + 50% LegMA (round 15, forward test)
- 25% FAS (3x XLF) — overnight
- 25% LABU (3x XBI) — overnight

**V7** — Leg M', trend sleeve when idle (withdrawn, comparison)
- trend SPY: exposure +14% of capital (long via UPRO / short via SPXU; divide by fund leverage) — hold
- trend QQQ: exposure +9% of capital (long via TQQQ / short via SQQQ; divide by fund leverage) — hold
- trend IWM: exposure +12% of capital (long via TNA / short via TZA; divide by fund leverage) — hold
- trend TLT: exposure -22% of capital (long via TMF / short via TMV; divide by fund leverage) — hold
- trend IEF: exposure -37% of capital (long via TYD / short via TYO; divide by fund leverage) — hold
- trend GLD: exposure -9% of capital (long via UGL / short via GLL; divide by fund leverage) — hold
- trend SLV: exposure -6% of capital (long via AGQ / short via ZSL; divide by fund leverage) — hold
- trend DBC: exposure +13% of capital (long via DBC / short via -; divide by fund leverage) — hold
- trend USO: exposure +6% of capital (long via UCO / short via SCO; divide by fund leverage) — hold
- trend UUP: exposure +47% of capital (long via UUP / short via UDN; divide by fund leverage) — hold
- trend EFA: exposure +15% of capital (long via EFA / short via EFZ; divide by fund leverage) — hold
- trend EEM: exposure +9% of capital (long via EDC / short via EDZ; divide by fund leverage) — hold
- trend VNQ: exposure +15% of capital (long via DRN / short via DRV; divide by fund leverage) — hold
- trend FXE: exposure -49% of capital (long via ULE / short via EUO; divide by fund leverage) — hold
- trend FXY: exposure -29% of capital (long via YCL / short via YCS; divide by fund leverage) — hold
- trend XLE: exposure +9% of capital (long via ERX / short via ERY; divide by fund leverage) — hold

SOXX above 200-day MA: **False**. Leg M' picks: **none (cash)**

### Leg M' ranking (top-20 by 20-day dollar volume)

```
       dv20_$M  above200  m250_bp
NVDA   57494.4     False     21.2
MU     26710.3     False     44.2
AMD    22747.2     False     19.3
AAPL   17909.7      True      1.8
MSFT   15861.9      True      4.7
SPCX   14364.7     False      NaN
AMZN   14139.0     False      8.0
TSLA   13479.9     False     -3.6
GOOGL  12834.0     False     -0.4
META   11237.8     False      7.4
AVGO   10497.7     False     17.1
INTC    9628.5     False     22.4
GOOG    8426.8     False     -3.0
TSM     7132.5     False     27.0
MRVL    5514.4     False     44.1
ORCL    4856.7     False      5.5
LLY     4628.6      True     22.9
PLTR    4290.1      True      5.8
NBIS    3935.6     False     31.1
LITE    3930.9     False     45.2
```

## Performance since start (model = synthetic leverage as in backtests; real = actual funds)

| strategy | nights | model | real | last 5 real |
|---|---|---|---|---|
| V6 | 33 | -24.3% | -22.2% | +1.5 -1.1 +0.0 -1.6 -2.2 |
| LegM | 33 | -19.0% | -15.8% | +3.0 -2.3 +0.0 -3.3 -4.3 |
| V6A | 33 | -22.0% | -19.8% | +0.1 -0.6 +0.0 -1.3 +0.0 |
| LegMA | 33 | -14.0% | -10.4% | +0.2 -1.3 +0.0 -2.7 +0.0 |
| V8 | 33 | -10.9% | -9.1% | +0.9 -1.3 +1.4 -1.4 -1.8 |
| V7 | 33 | -20.1% | -17.0% | +3.0 -2.3 +2.4 -3.3 -4.3 |

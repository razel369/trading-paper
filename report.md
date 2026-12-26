# Paper trading — signal for the close of 2026-12-24
_Generated 2026-12-25 20:42 New York time. Research only, not investment advice._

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
- cash

**V7** — Leg M', trend sleeve when idle (withdrawn, comparison)
- trend SPY: exposure +11% of capital (long via UPRO / short via SPXU; divide by fund leverage) — hold
- trend QQQ: exposure +7% of capital (long via TQQQ / short via SQQQ; divide by fund leverage) — hold
- trend IWM: exposure +11% of capital (long via TNA / short via TZA; divide by fund leverage) — hold
- trend TLT: exposure -23% of capital (long via TMF / short via TMV; divide by fund leverage) — hold
- trend IEF: exposure -41% of capital (long via TYD / short via TYO; divide by fund leverage) — hold
- trend GLD: exposure -9% of capital (long via UGL / short via GLL; divide by fund leverage) — hold
- trend SLV: exposure -5% of capital (long via AGQ / short via ZSL; divide by fund leverage) — hold
- trend DBC: exposure +14% of capital (long via DBC / short via -; divide by fund leverage) — hold
- trend USO: exposure +6% of capital (long via UCO / short via SCO; divide by fund leverage) — hold
- trend UUP: exposure +32% of capital (long via UUP / short via UDN; divide by fund leverage) — hold
- trend EFA: exposure +14% of capital (long via EFA / short via EFZ; divide by fund leverage) — hold
- trend EEM: exposure +8% of capital (long via EDC / short via EDZ; divide by fund leverage) — hold
- trend VNQ: exposure +16% of capital (long via DRN / short via DRV; divide by fund leverage) — hold
- trend FXE: exposure -41% of capital (long via ULE / short via EUO; divide by fund leverage) — hold
- trend FXY: exposure -51% of capital (long via YCL / short via YCS; divide by fund leverage) — hold
- trend XLE: exposure +9% of capital (long via ERX / short via ERY; divide by fund leverage) — hold

SOXX above 200-day MA: **False**. Leg M' picks: **LLY, AVGO, AMD, META, CSCO**

### Leg M' ranking (top-20 by 20-day dollar volume)

```
       dv20_$M  above200  m250_bp
NVDA   36030.1     False     13.7
MU     28358.1     False     33.9
SPCX   16039.8     False      NaN
AAPL   14744.8      True      2.5
TSLA   12942.2      True     -4.5
MSFT   12325.8      True      8.6
AVGO   11924.2      True     20.3
AMD    11298.3      True     15.8
AMZN   10414.9      True      8.4
SNDK    9963.1     False     34.2
GOOGL   9675.5     False      1.2
META    9441.5      True     14.9
GOOG    6303.9     False     -1.2
INTC    5296.5     False     16.2
TSM     4442.5     False     22.3
LLY     4043.0      True     23.2
MRVL    4032.3     False     40.3
ORCL    3978.9     False     12.2
PANW    3719.1      True     -2.2
CSCO    3715.0      True     12.1
```

## Performance since start (model = synthetic leverage as in backtests; real = actual funds)

| strategy | nights | model | real | last 5 real |
|---|---|---|---|---|
| V6 | 53 | -27.5% | -25.3% | -1.8 +0.2 -1.3 +0.0 +0.0 |
| LegM | 53 | -25.9% | -22.4% | -3.7 +0.4 -2.6 +0.0 +0.0 |
| V6A | 53 | -25.9% | -23.5% | -1.8 +0.2 -1.3 +0.0 +0.0 |
| LegMA | 53 | -22.6% | -18.5% | -3.7 +0.4 -2.7 +0.0 +0.0 |
| V8 | 53 | -15.1% | -13.6% | -2.2 +0.4 -1.2 +0.0 +0.0 |
| V7 | 53 | -22.2% | -18.6% | -3.7 +0.4 -2.6 +0.3 +0.2 |

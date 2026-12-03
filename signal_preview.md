# PREVIEW (intraday, not journaled) — signal for the close of 2026-12-03
_Generated 2026-12-03 15:15 New York time. Research only, not investment advice._

## Tonight's orders (buy MOC at the close, sell overnight legs MOO at the next open)

**V6** — 50% SOXL + 50% Leg M' (blind-passed)
- 10% BE (1x, no 2x fund) — overnight
- 10% LLYX (2x LLY) — overnight
- 10% AMDL (2x AMD) — overnight
- 10% PLTU (2x PLTR) — overnight
- 10% AMZU (2x AMZN) — overnight

**LegM** — Leg M' 100% (blind-passed)
- 20% BE (1x, no 2x fund) — overnight
- 20% LLYX (2x LLY) — overnight
- 20% AMDL (2x AMD) — overnight
- 20% PLTU (2x PLTR) — overnight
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
- 20% PLTU (2x PLTR) — overnight
- 20% AMZU (2x AMZN) — overnight

SOXX above 200-day MA: **False**. Leg M' picks: **BE, LLY, AMD, PLTR, AMZN**

### Leg M' ranking (top-20 by 20-day dollar volume)

```
       dv20_$M  above200  m250_bp
NVDA   59802.1     False     19.9
MU     26671.6     False     50.1
AMD    21246.4      True     22.4
AAPL   15392.9      True      1.9
MSFT   14038.6      True      5.9
SPCX   13351.7     False      NaN
TSLA   13053.0      True     -1.5
AMZN   12140.3      True      8.0
GOOGL  10724.1     False     -0.2
AVGO   10373.6     False     20.7
META    9493.3      True      6.5
INTC    7263.7     False     24.3
GOOG    7024.9     False     -2.6
TSM     6789.1     False     29.8
MRVL    4791.0     False     44.9
LLY     4338.4      True     24.5
NBIS    3826.5     False     34.2
PLTR    3629.2      True      8.0
CRWV    3583.3     False      8.3
BE      3549.6      True     68.6
```

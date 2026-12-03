# PREVIEW (intraday, not journaled) — signal for the close of 2026-12-03
_Generated 2026-12-03 15:42 New York time. Research only, not investment advice._

## Tonight's orders (buy MOC at the close, sell overnight legs MOO at the next open)

**V6** — 50% SOXL + 50% Leg M' (blind-passed)
- 10% LLYX (2x LLY) — overnight
- 10% AMDL (2x AMD) — overnight
- 10% PLTU (2x PLTR) — overnight
- 10% AMZU (2x AMZN) — overnight
- 10% METU (2x META) — overnight

**LegM** — Leg M' 100% (blind-passed)
- 20% LLYX (2x LLY) — overnight
- 20% AMDL (2x AMD) — overnight
- 20% PLTU (2x PLTR) — overnight
- 20% AMZU (2x AMZN) — overnight
- 20% METU (2x META) — overnight

**V6A** — V6, Leg M' picks only if m250 > 10 bp (round 13, forward test)
- 10% LLYX (2x LLY) — overnight
- 10% AMDL (2x AMD) — overnight

**LegMA** — Leg M' 100%, picks only if m250 > 10 bp (round 13, forward test)
- 20% LLYX (2x LLY) — overnight
- 20% AMDL (2x AMD) — overnight

**V8** — 50%: best 2 of 8 liquid 3x funds by m250 + 50% LegMA (round 15, forward test)
- 25% UDOW (3x DIA) — overnight
- 25% UPRO (3x SPY) — overnight
- 10% LLYX (2x LLY) — overnight
- 10% AMDL (2x AMD) — overnight

**V7** — Leg M', trend sleeve when idle (withdrawn, comparison)
- 20% LLYX (2x LLY) — overnight
- 20% AMDL (2x AMD) — overnight
- 20% PLTU (2x PLTR) — overnight
- 20% AMZU (2x AMZN) — overnight
- 20% METU (2x META) — overnight

SOXX above 200-day MA: **False**. Leg M' picks: **LLY, AMD, PLTR, AMZN, META**

### Leg M' ranking (top-20 by 20-day dollar volume)

```
       dv20_$M  above200  m250_bp
NVDA   59870.5     False     19.9
MU     26712.8     False     50.1
AMD    21285.8      True     22.4
AAPL   15411.2      True      1.9
MSFT   14069.1      True      5.9
SPCX   13372.8     False      NaN
TSLA   13072.7      True     -1.5
AMZN   12164.1      True      8.0
SNDK   12130.4     False     50.8
GOOGL  10736.9     False     -0.2
AVGO   10383.9     False     20.7
META    9511.0      True      6.5
INTC    7276.8     False     24.3
GOOG    7032.1     False     -2.6
TSM     6799.8     False     29.8
MRVL    4802.6     False     44.9
LLY     4351.2      True     24.5
NBIS    3831.7     False     34.2
PLTR    3634.4      True      8.0
CRWV    3588.9     False      8.3
```

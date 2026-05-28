# Initial Balance

> The session-opening high / low established over the first `period`
> bars after each `reset()`. Once `period` bars are in, the IB locks
> and stays fixed for every subsequent bar until the caller resets at
> the next session boundary.

## Quick reference

| Item                | Value                                                       |
|---------------------|-------------------------------------------------------------|
| Family              | Market Profile                                              |
| Input type          | `Candle` (uses `high`, `low`)                              |
| Output type         | `InitialBalanceOutput { high: f64, low: f64 }`              |
| Output range        | unbounded; `low ≤ high`                                     |
| Default parameters  | `period = 12`  (one-hour IB on 5-min bars, US-equities convention) |
| Warmup period       | `1` (output is available after the very first bar; locks at `period`) |
| Interpretation      | Session-opening range used as intraday support / resistance |

## Formula

```
on each bar c:
  if not locked:
      high = max(high, c.high)
      low  = min(low,  c.low)
      bars_seen += 1
      if bars_seen >= period: locked = true
  emit (high, low)
```

After `period` bars the values are frozen. `reset()` clears
`bars_seen` / `high` / `low` / `locked` so the next session can start
over. See `crates/wickra-core/src/indicators/initial_balance.rs`.

## Parameters

| Name     | Type    | Default | Constraint | Description |
|----------|---------|---------|------------|-------------|
| `period` | `usize` | `12`    | `> 0`      | Number of bars over which the IB accumulates before locking. `0` errors with `Error::PeriodZero`. |

`InitialBalance::classic()` constructs the 12-bar default. Other
common conventions:
- 1-hour IB on 1-minute bars → `period = 60`
- 30-minute IB on 5-minute bars → `period = 6`
- 1-day IB on 1-hour bars → `period = 24` (full session)

## Inputs / Outputs

From `crates/wickra-core/src/indicators/initial_balance.rs`:

```rust
impl Indicator for InitialBalance {
    type Input = Candle;
    type Output = InitialBalanceOutput;
    // update(&mut self, candle: Candle) -> Option<InitialBalanceOutput>
}
```

`InitialBalanceOutput` is `{ high, low }`. Both are `f64`. Python
returns a `(high, low)` tuple per bar (or a 2-D `numpy.ndarray` with
`NaN` for warmup rows in batch mode). Node returns
`{ high, low } | null`.

## Warmup

`warmup_period() == 1`. The IB emits its first value on the first
bar — that bar is both the high and the low so far. Each subsequent
bar within `period` widens the IB; once `bars_seen == period` the IB
is locked and every later bar returns the same `(high, low)` pair.

## Edge cases

- **Bar with `high == low` (single-print)** — counts as a bar against
  `bars_seen` and updates IB normally; both high and low get this
  price.
- **Reset semantics.** Calling `reset()` clears the lock and resets
  `bars_seen` / `high` / `low`. The very next bar starts a fresh
  IB. **You MUST drive the reset on session boundaries yourself** —
  the indicator has no notion of wall-clock time.
- **Bars after lock.** Even extreme outliers (e.g. a flash crash bar
  after the IB has locked) do not modify the IB. The IB is by design
  a record of the opening period, not a session running envelope.
- **NaN / infinity inputs.** Rejected by `Candle::new` before they
  ever reach `InitialBalance`.

## Examples

### Rust

```rust
use wickra::{Candle, Indicator, InitialBalance};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut ib = InitialBalance::new(3)?;
    let bars = [
        Candle::new(100.0, 102.0, 99.0,  101.0, 10.0, 0)?,
        Candle::new(101.0, 103.0, 100.0, 102.0, 10.0, 1)?,
        Candle::new(102.0, 104.0, 101.0, 103.0, 10.0, 2)?,
        // After bar 2 the IB is locked; this outlier no longer matters.
        Candle::new(103.0, 120.0, 80.0,  105.0, 10.0, 3)?,
    ];
    for b in bars {
        let out = ib.update(b).expect("first bar already emits a value");
        println!("high={}  low={}", out.high, out.low);
    }
    Ok(())
}
```

Output:

```
high=102  low=99
high=103  low=99
high=104  low=99
high=104  low=99
```

The locked bar 3 with `high=120, low=80` is ignored — exactly the
design intent.

### Python

```python
import numpy as np
import wickra as ta

ib = ta.InitialBalance(3)
high  = np.array([102.0, 103.0, 104.0, 120.0])
low   = np.array([ 99.0, 100.0, 101.0,  80.0])
close = np.array([101.0, 102.0, 103.0, 105.0])
print(ib.batch(high, low, close))   # numpy ndarray, two columns
```

### Node

```javascript
const ta = require('wickra');
const ib = new ta.InitialBalance(3);
const high  = [102, 103, 104, 120];
const low   = [ 99, 100, 101,  80];
const close = [101, 102, 103, 105];
console.log(ib.batch(high, low, close));
```

## Interpretation

The Initial Balance is the **session-opening range** that
liquidity-taking participants establish in the first minutes of a
session. Classic intraday playbook:

- **IB extension up.** A bar trading above `IB.high` after the lock
  is interpreted as a buy-side imbalance carrying into the session;
  the IB.high then often acts as support.
- **IB extension down.** Mirror of the above on the sell side.
- **IB rotation.** Price stays bounded by `[IB.low, IB.high]` for the
  rest of the session — sideways "balance" day, often associated with
  low realised volatility and mean-reversion behaviour around the
  Value Area POC ([Indicator-ValueArea](Indicator-ValueArea)).

## Common pitfalls

- **Forgetting `reset()` at the session boundary.** Without reset the
  IB locks at the first session's first `period` bars and *never*
  recomputes — you would silently get the wrong IB for every subsequent
  session in the same stream.
- **Picking `period` so large the IB locks at end-of-day.** With
  `period = bars_in_session`, IB ≡ session high/low and the
  *opening-range* semantic vanishes. Match `period` to the
  opening-window length you actually want (15 / 30 / 60 minutes
  worth of bars at your chart resolution).

## References

The Initial Balance concept comes from CBOT's *Liquidity Data Bank*
and CME's *Market Profile* — see J. Peter Steidlmayer's
*Steidlmayer on Markets*. The "first hour" convention dates back to
the floor-trading era when open-outcry imbalances established the
session range in the first 60 minutes.

## See also

- [Indicator-OpeningRange](Indicator-OpeningRange) — same lock-after-N
  semantics plus a breakout-distance output channel.
- [Indicator-ValueArea](Indicator-ValueArea) — rolling volume-weighted
  value-area complement of the IB.
- [Indicators-Overview](Indicators-Overview) — the full taxonomy.

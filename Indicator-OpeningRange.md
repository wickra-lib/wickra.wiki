# Opening Range

> Session-opening high / low established over the first `period` bars
> plus a signed breakout distance from the range midpoint. Conceptually
> [`Indicator-InitialBalance`](Indicator-InitialBalance) with a smaller
> default window and a third output channel that turns it into a usable
> breakout indicator.

## Quick reference

| Item                | Value                                                                                                  |
|---------------------|--------------------------------------------------------------------------------------------------------|
| Family              | Market Profile                                                                                          |
| Input type          | `Candle` (uses `high`, `low`, `close`)                                                                 |
| Output type         | `OpeningRangeOutput { high: f64, low: f64, breakout_distance: f64 }`                                   |
| Output range        | unbounded; `low ≤ high`; `breakout_distance` signed (positive above midpoint, negative below)          |
| Default parameters  | `period = 6`  (30-minute OR on 5-minute bars)                                                          |
| Warmup period       | `1` (emits after the very first bar; range locks at `period`)                                          |
| Interpretation      | Opening-range breakout signal: distance from midpoint that turns positive when price breaks the OR up  |

## Formula

```
on each bar c:
  if not locked:
      high = max(high, c.high)
      low  = min(low,  c.low)
      bars_seen += 1
      if bars_seen >= period: locked = true
  mid = (high + low) / 2
  breakout_distance = c.close - mid
  emit (high, low, breakout_distance)
```

After `period` bars the high / low are frozen. The breakout_distance
keeps updating bar-by-bar with the live close. `reset()` clears
state so the next session starts fresh. See
`crates/wickra-core/src/indicators/opening_range.rs`.

## Parameters

| Name     | Type    | Default | Constraint | Description |
|----------|---------|---------|------------|-------------|
| `period` | `usize` | `6`     | `> 0`      | Number of bars over which the OR accumulates before locking. `0` errors with `Error::PeriodZero`. |

`OpeningRange::classic()` constructs the 6-bar default. Common
conventions:
- 30-minute OR on 5-minute bars → `period = 6`
- 15-minute OR on 1-minute bars → `period = 15`
- 1-hour OR on 5-minute bars → `period = 12` (matches default IB)

## Inputs / Outputs

From `crates/wickra-core/src/indicators/opening_range.rs`:

```rust
impl Indicator for OpeningRange {
    type Input = Candle;
    type Output = OpeningRangeOutput;
    // update(&mut self, candle: Candle) -> Option<OpeningRangeOutput>
}
```

`OpeningRangeOutput` is `{ high, low, breakout_distance }`. Python
returns a 3-tuple per bar (or a 2-D `numpy.ndarray` with three
columns and `NaN` rows for warmup in batch mode). Node returns
`{ high, low, breakoutDistance } | null`.

## Warmup

`warmup_period() == 1`. The OR emits on the first bar with both
high and low equal to that bar's high/low and `breakout_distance = 0`.
The range widens with each new bar until `bars_seen == period`; from
that bar onward `breakout_distance` is the only field that still
moves.

## Edge cases

- **Bar with `high == low` (single-print)** — counts as a bar against
  `bars_seen`. Range width stays where it was, `breakout_distance`
  updates from the close.
- **Reset semantics.** `reset()` clears the lock and resets
  `bars_seen` / `high` / `low` / `last_close`. The very next bar
  starts a fresh OR. **You MUST drive the reset on session
  boundaries yourself** — the indicator has no notion of wall-clock
  time.
- **Locked-period behaviour.** Once locked, `high` and `low` are
  immutable; only `breakout_distance` changes per bar. A bar with
  `high > OR.high` does *not* extend the range — that's the
  difference between OR and a rolling envelope.
- **NaN / infinity inputs.** Rejected by `Candle::new` before they
  ever reach `OpeningRange`.

## Examples

### Rust

```rust
use wickra::{Candle, Indicator, OpeningRange};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut or = OpeningRange::new(2)?;
    let bars = [
        Candle::new(100.0, 102.0, 99.0,  101.0, 10.0, 0)?,
        Candle::new(101.0, 103.0, 100.0, 102.0, 10.0, 1)?,
        // Now locked; only breakout_distance moves bar-by-bar.
        Candle::new(102.0, 110.0, 102.0, 105.0, 10.0, 2)?,
        Candle::new(105.0, 106.0, 100.0, 100.5, 10.0, 3)?,
    ];
    for b in bars {
        let v = or.update(b).expect("first bar already emits a value");
        println!(
            "high={}  low={}  breakout_distance={:+.2}",
            v.high, v.low, v.breakout_distance,
        );
    }
    Ok(())
}
```

Output:

```
high=102  low=99   breakout_distance=-0.50
high=103  low=99   breakout_distance=+1.00
high=103  low=99   breakout_distance=+4.00
high=103  low=99   breakout_distance=-0.50
```

After bar 2 the OR is locked at `(103, 99)`, midpoint `101`. Bar 3
closes at `105` → `+4.00` (breakout up); bar 4 closes at `100.5` →
`−0.50` (back into the range).

### Python

```python
import numpy as np
import wickra as ta

or_ind = ta.OpeningRange(2)
high  = np.array([102.0, 103.0, 110.0, 106.0])
low   = np.array([ 99.0, 100.0, 102.0, 100.0])
close = np.array([101.0, 102.0, 105.0, 100.5])
print(or_ind.batch(high, low, close))   # ndarray with 3 columns
```

### Node

```javascript
const ta = require('wickra');
const orInd = new ta.OpeningRange(2);
const high  = [102, 103, 110, 106];
const low   = [ 99, 100, 102, 100];
const close = [101, 102, 105, 100.5];
console.log(orInd.batch(high, low, close));
```

## Interpretation

The Opening Range Breakout (ORB) is one of the oldest mechanical
intraday strategies:

- **`breakout_distance > 0` after lock.** Price is trading above the
  OR midpoint. Classic ORB entry: trigger long when price closes
  **above `OR.high`** with the breakout distance moving outside the
  range width.
- **`breakout_distance < 0` after lock.** Mirror of the above — entry
  short on a close below `OR.low`.
- **Failed breakout.** Price clears `OR.high`, then `breakout_distance`
  rotates back negative within a few bars — a common reversal pattern
  signalling that the breakout was rejected, often a higher-confidence
  short entry than a fresh break.

The `breakout_distance` field is the difference between OR and
[`Indicator-InitialBalance`](Indicator-InitialBalance) — IB tells you
*where* the opening range was, OR tells you *how far* price has now
moved from its midpoint.

## Common pitfalls

- **Forgetting `reset()` on session start.** Same hazard as IB: the
  OR locks for the very first session and never recomputes. Drive the
  reset externally.
- **Using `breakout_distance` raw, without normalising for price
  scale.** A `+4.0` breakout on BTC at \$70k is invisible noise; on a
  \$10 stock it is a major move. Normalise by `OR.high - OR.low` or
  by an ATR baseline if you want comparable cross-asset signals.
- **Confusing OR with a rolling Donchian channel.** Donchian
  ([`Indicator-Donchian`](Indicator-Donchian)) recomputes high/low
  over a sliding window every bar; OR locks them after the opening
  window. Different semantics, different signals.

## References

Opening Range Breakout in its modern form was popularised by Toby
Crabel's *Day Trading with Short Term Price Patterns and Opening
Range Breakout* (1990). The general idea of treating the opening
range as a session reference goes back to floor-trading folklore.

## See also

- [Indicator-InitialBalance](Indicator-InitialBalance) — same
  lock-after-N mechanism without the breakout-distance output.
- [Indicator-ValueArea](Indicator-ValueArea) — rolling
  volume-weighted value-area complement.
- [Indicator-Donchian](Indicator-Donchian) — rolling-window
  high/low alternative to the locked OR.
- [Indicators-Overview](Indicators-Overview) — the full taxonomy.

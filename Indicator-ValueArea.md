# Value Area

> Rolling market-profile-style volume distribution over the last `period`
> candles. Emits the Point of Control plus the High / Low of the Value
> Area — the price range that contains a configurable share (default
> 70%) of the rolling-window volume.

## Quick reference

| Item                | Value                                                                                |
|---------------------|--------------------------------------------------------------------------------------|
| Family              | Market Profile                                                                        |
| Input type          | `Candle` (uses `high`, `low`, `volume`)                                              |
| Output type         | `ValueAreaOutput { poc: f64, vah: f64, val: f64 }`                                   |
| Output range        | unbounded; `val ≤ poc ≤ vah`                                                         |
| Default parameters  | `period = 20`, `bin_count = 50`, `value_area_pct = 0.70`                             |
| Warmup period       | `period`                                                                              |
| Interpretation      | POC = highest-volume price level; Value Area = where 70% of trade happened           |

## Formula

For each step the indicator buckets the volume from every candle in the
trailing window into `bin_count` equal-width price bins between the
window's `min(low)` and `max(high)`. Each candle spreads its volume
uniformly across the bins it touches; single-print bars (`low == high`)
drop their entire volume into one bin.

```
win_low  = min over window: candle.low
win_high = max over window: candle.high
bin_width = (win_high - win_low) / bin_count
bins[i] += volume_share for each bin a candle touches

POC = price of bins[argmax bins[i]]
Expand outward from POC, always absorbing the higher-volume neighbour
next, until cumulative volume >= value_area_pct * total_volume.
VAH = upper edge of the highest absorbed bin
VAL = lower edge of the lowest absorbed bin
```

Ties at the expansion frontier break upward, matching the CME
convention. A degenerate window where every candle has the same
single price (span ≤ 0) returns `POC = VAH = VAL = win_low`. See
`crates/wickra-core/src/indicators/value_area.rs`.

## Parameters

| Name             | Type    | Default | Constraint                  | Description |
|------------------|---------|---------|-----------------------------|-------------|
| `period`         | `usize` | `20`    | `> 0`                       | Number of trailing candles considered. `0` errors with `Error::PeriodZero`. |
| `bin_count`      | `usize` | `50`    | `> 0`                       | Number of equal-width price bins the window is bucketed into. Higher = finer profile + more compute per `update`. |
| `value_area_pct` | `f64`   | `0.70`  | finite, in `(0, 1]`         | Share of total window volume the Value Area must enclose. Outside this range returns `Error::InvalidPeriod`. |

`ValueArea::classic()` constructs the `(20, 50, 0.70)` default. Python
defaults come from the `#[pyo3(signature = …)]` annotation in
`bindings/python/src/lib.rs`.

## Inputs / Outputs

From `crates/wickra-core/src/indicators/value_area.rs`:

```rust
impl Indicator for ValueArea {
    type Input = Candle;
    type Output = ValueAreaOutput;
    // update(&mut self, candle: Candle) -> Option<ValueAreaOutput>
}
```

`ValueAreaOutput` carries three `f64` fields — `poc`, `vah`, `val`.
Python returns a `(poc, vah, val)` tuple per bar (or a 2-D
`numpy.ndarray` with `NaN` rows for warmup in batch mode). Node returns
`{ poc, vah, val } | null` from `update`, and a flat `Float64Array`
packing three values per bar from `batch`.

## Warmup

`ValueArea::new(period, ...).warmup_period() == period`. The first
non-empty value is emitted on the `period`-th `update()` call — the
indicator waits for a full window of bars before bucketing volume.
Each call after warmup runs `O(period · bin_count)` work to rebuild
the histogram from the current window.

## Edge cases

- **Constant-price window.** Every candle has `high == low == p` →
  histogram span collapses, all bins fold into bin 0, and
  `(POC, VAH, VAL) = (p, p, p)`. The Value-Area expansion is a no-op.
- **Zero-volume bars.** Candles with `volume == 0.0` are skipped
  during bucketing (their `[low, high]` range still contributes to
  the window's `win_low` / `win_high` envelope, but they add no mass).
- **Single-print bars** (`high == low`). Whole volume drops into the
  one bin matching the bar price. Same as constant-price-window
  semantics for that bar.
- **`value_area_pct = 1.0`.** Value Area expands to fill the entire
  histogram. `VAH = win_high`, `VAL = win_low`.
- **NaN / infinity inputs.** `Candle::new` rejects non-finite
  `open` / `high` / `low` / `close` / `volume` before they reach
  `ValueArea`.
- **Reset.** `reset()` clears the rolling window and the cached
  output; the next `update` starts a fresh warmup countdown.

## Examples

### Rust

```rust
use wickra::{Candle, Indicator, ValueArea};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut va = ValueArea::classic();   // (period=20, bin_count=50, value_area_pct=0.70)
    for i in 0..30 {
        let base = 100.0 + f64::from(i);
        let c = Candle::new(base, base + 2.0, base - 2.0, base + 0.5, 10.0, i64::from(i))?;
        if let Some(out) = va.update(c) {
            println!("bar {i:2}: POC={:6.2}  VAH={:6.2}  VAL={:6.2}", out.poc, out.vah, out.val);
        }
    }
    Ok(())
}
```

### Python

```python
import numpy as np
import wickra as ta

va = ta.ValueArea(20, 50, 0.70)
high   = np.array([102.0, 103.0, 104.0, 105.0, 106.0])
low    = np.array([ 98.0,  99.0, 100.0, 101.0, 102.0])
close  = np.array([100.5, 101.5, 102.5, 103.5, 104.5])
volume = np.array([ 10.0,  12.0,  11.0,  13.0,  10.0])
print(va.batch(high, low, close, volume))   # numpy ndarray, NaN for warmup rows
```

### Node

```javascript
const ta = require('wickra');
const va = new ta.ValueArea(20, 50, 0.70);
const high   = [102, 103, 104, 105, 106];
const low    = [ 98,  99, 100, 101, 102];
const close  = [100.5, 101.5, 102.5, 103.5, 104.5];
const volume = [ 10,  12,  11,  13,  10];
console.log(va.batch(high, low, close, volume));
```

## Interpretation

The Value Area summarises **where the market spent most of its time**
during the rolling window:

- **POC** is the price that absorbed the most volume — the magnet that
  most trading clustered around. Tested as support/resistance on the
  re-test.
- **VAH / VAL** delimit the *fair-value range*. Trade above `VAH` or
  below `VAL` is regarded as outside fair value, often interpreted as
  a breakout or breakdown that either continues (sustained
  out-of-value trade) or reverts to the POC (failed breakout).

The default `(20, 50, 0.70)` are session-trader defaults; intraday
scalpers might use `(60, 100, 0.70)` over 1-minute bars, swing traders
`(30, 50, 0.70)` over daily bars.

## Common pitfalls

- **`bin_count` too small.** Below ~20 bins the POC becomes a coarse
  approximation and may move erratically as volume sloshes between two
  adjacent bins of nearly equal mass.
- **Forgetting that `ValueArea` is rolling, not session-anchored.** If
  you want session-anchored value area (resets at every session
  boundary like a TPO chart), drive the `reset()` call externally on
  the session boundary rather than letting the window slide.
- **Mixing very-large-volume bars with very-small-volume bars.** The
  histogram is volume-weighted, so a single outsized bar (e.g. an
  opening-auction print) dominates. Pre-filter the volume column if
  the venue convention inflates auction prints.

## References

The bin-approximation Volume Profile / Value Area formulation comes
from CBOT's *Liquidity Data Bank* and CME's *Market Profile* —
introduced in J. Peter Steidlmayer's *Steidlmayer on Markets*. The
70% value-area share is the CME convention.

## See also

- [Indicator-InitialBalance](Indicator-InitialBalance) — session
  high/low established over a fixed opening window.
- [Indicator-OpeningRange](Indicator-OpeningRange) — IB-style
  high/low plus breakout-distance signal.
- [Indicators-Overview](Indicators-Overview) — the full taxonomy.

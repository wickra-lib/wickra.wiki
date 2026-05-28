# Volty Stop

> ATR-anchored two-state trailing stop. While long, trails `close -
> multiplier * ATR(period)`; while short, trails `close + multiplier *
> ATR(period)`. State flips when the close crosses the active stop.

## Quick reference

| Item                | Value                                                                |
|---------------------|----------------------------------------------------------------------|
| Family              | Trailing Stops                                                       |
| Input type          | `Candle` (uses `high`, `low`, `close`)                              |
| Output type         | `f64` — the active stop level                                        |
| Output range        | unbounded; tracks the input price scale                              |
| Default parameters  | `atr_period = 14`, `multiplier = 2.0`                                |
| Warmup period       | `atr_period`                                                         |
| Interpretation      | Volatility-adaptive trailing stop; flips state on close crossings    |

## Formula

```
on each bar:
  atr   = ATR(period)
  if state == long:
      stop_candidate = close - multiplier * atr
      stop = max(stop, stop_candidate)        -- never moves the stop down
      if close < stop: flip to short, stop = close + multiplier * atr
  else (short):
      stop_candidate = close + multiplier * atr
      stop = min(stop, stop_candidate)        -- never moves the stop up
      if close > stop: flip to long, stop = close - multiplier * atr
```

The stop ratchets in the direction of the trade — it never gives back
once moved. See `crates/wickra-core/src/indicators/volty_stop.rs`.

## Parameters

| Name         | Type    | Default | Constraint            | Description |
|--------------|---------|---------|-----------------------|-------------|
| `atr_period` | `usize` | `14`    | `> 0`                 | Period for the underlying ATR. |
| `multiplier` | `f64`   | `2.0`   | finite, `> 0`         | ATR multiplier defining the stop distance from close. |

`VoltyStop::classic()` constructs the `(14, 2.0)` default.

## Inputs / Outputs

`Indicator<Input = Candle, Output = f64>`. Python: `float | None`;
Node: `number | null`.

## Warmup

`warmup_period() == atr_period`. The first stop emits once ATR is
defined.

## Edge cases

- **Constant series.** ATR collapses to 0, stop sits exactly at the
  close — first non-flat bar flips state.
- **Stop ratchet.** In a long, even if the close drops back towards
  the stop, `stop` only moves *up*; same in mirror for short.
- **Reset.** Clears ATR state, the stop and the direction.
- **NaN / infinity.** Rejected by `Candle::new` upstream.

## Examples

### Rust

```rust
use wickra::{Candle, Indicator, VoltyStop};
let mut vs = VoltyStop::classic();
// feed candles; first stop emits at bar 14
```

### Python

```python
import wickra as ta
vs = ta.VoltyStop(14, 2.0)
```

### Node

```javascript
const ta = require('wickra');
const vs = new ta.VoltyStop(14, 2.0);
```

## Interpretation

Volty Stop is the **all-in-one trend-follower** trailing stop:

- Long when state is long → stop sits `multiplier * ATR` below the
  close, ratcheting up as the trend extends.
- Short when state is short → mirror.
- The flip signal acts as both exit and reverse-entry.

Wider `multiplier` = fewer flips (more whipsaw immunity, but larger
risk per trade); tighter `multiplier` = more flips (better-timed
exits, but more transaction costs).

## Common pitfalls

- **Comparing Volty Stop to a fixed-distance stop.** The whole point
  of ATR-anchoring is that the stop distance breathes with volatility
  — a fixed % stop will be too tight in volatile regimes and too
  loose in quiet ones.
- **Stacking two Volty Stops with different periods.** They flip on
  the same close crossings; using a fast one as entry and a slow one
  as stop is correlated — pair Volty with a different family
  (`HiLoActivator`, `SuperTrend`) instead.

## References

Volatility-adaptive trailing stops trace back to Welles Wilder's
*New Concepts in Technical Trading Systems* (1978) chapter on ATR;
the specific "Volty" naming and 2× ATR default come from MetaStock
EasyLanguage shares circa 2005.

## See also

- [Indicator-YoyoExit](Indicator-YoyoExit) — high-water-mark-anchored
  ATR trailing stop.
- [Indicator-SuperTrend](Indicator-SuperTrend) — ATR-band
  trailing stop with explicit upper/lower bands.
- [Indicator-AtrTrailingStop](Indicator-AtrTrailingStop) — simpler
  one-direction ATR trailing stop.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

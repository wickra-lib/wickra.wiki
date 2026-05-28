# TD Risk Level

> DeMark's protective-stop level for positions taken on a completed
> Setup. The stop sits at the lowest true-low (for a long taken on a
> buy Setup) or highest true-high (short on a sell Setup) of the
> setup-window bars, plus / minus the same bar's TR. Acts as the
> companion stop indicator to TD Setup / TD Sequential.

## Quick reference

| Item                | Value                                                                                |
|---------------------|--------------------------------------------------------------------------------------|
| Family              | DeMark                                                                               |
| Input type          | `Candle` (uses `high`, `low`, `close`)                                              |
| Output type         | `TdRiskLevelOutput { long_stop, short_stop: f64 }` (`NaN` until first setup completes) |
| Output range        | unbounded; tracks price scale                                                        |
| Default parameters  | `lookback = 4`, `target = 9`                                                         |
| Warmup period       | `lookback + 1`                                                                       |
| Interpretation      | Protective stop for long (after buy setup) or short (after sell setup) positions     |

## Formula

```
on every completed buy setup:
    bar_with_lowest_true_low = argmin(true_low) of the setup bars
    long_stop = true_low_of_that_bar - true_range_of_that_bar
on every completed sell setup:
    bar_with_highest_true_high = argmax(true_high) of the setup bars
    short_stop = true_high_of_that_bar + true_range_of_that_bar
```

The stop equals "the most extreme bar of the setup, extended by one
TR on the same side" — a DeMark-canonical placement that allows for
one extra bar of noise beyond the setup extreme. Both fields are
`NaN` until the first matching setup completes. See
`crates/wickra-core/src/indicators/td_risk_level.rs`.

## Parameters

| Name       | Type    | Default | Description |
|------------|---------|---------|-------------|
| `lookback` | `usize` | `4`     | Setup-phase close-vs-close lookback. |
| `target`   | `usize` | `9`     | Setup target count. |

`TdRiskLevel::classic()` constructs `(4, 9)`.

## Inputs / Outputs

`Indicator<Input = Candle, Output = TdRiskLevelOutput>`. Python:
2-tuple `(long_stop, short_stop)`; Node:
`{ longStop, shortStop } | null`.

## Warmup

`warmup_period() == lookback + 1`. Both `long_stop` and `short_stop`
are `NaN` until the first matching setup completes.

## Edge cases

- **`NaN` until first setup of that side.** Mask out the field
  before using it.
- **Reset.** Clears the running risk levels.

## Examples

### Rust

```rust
use wickra::{Candle, Indicator, TdRiskLevel};
let mut trl = TdRiskLevel::classic();
let o = trl.update(candle).unwrap();
if !o.long_stop.is_nan() && in_long_position {
    if candle.close < o.long_stop {
        // protective stop hit
    }
}
```

### Python

```python
import wickra as ta
trl = ta.TdRiskLevel()
```

### Node

```javascript
const ta = require('wickra');
const trl = new ta.TdRiskLevel();
```

## Interpretation

TD Risk Level is DeMark's canonical **position-protection stop**:

- After a Buy Setup 9 → enter long, stop at `long_stop`.
- After a Sell Setup 9 → enter short, stop at `short_stop`.
- Stop moves with each new setup completion of the same side.

The `(extreme_bar - TR_of_that_bar)` placement is wider than e.g.
the lowest setup-low alone — designed to absorb one bar of
overshoot before signalling that the setup signal was wrong.

## Common pitfalls

- **Treating long_stop and short_stop as a symmetric channel.**
  They come from *different setups* (buy / sell), evaluated at
  different bars; they're not a band around the current price.
- **Updating the stop continuously.** TD Risk Level only changes on
  setup completions; in between, the stop is static.

## References

Tom DeMark, *The New Science of Technical Analysis* (1994), Chapter 3.

## See also

- [Indicator-TdSetup](Indicator-TdSetup) — Setup that creates the
  stop reference.
- [Indicator-TdSequential](Indicator-TdSequential) — main DeMark
  signal.
- [Indicator-TdLines](Indicator-TdLines) — TDST support/resistance
  lines from the same setup.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

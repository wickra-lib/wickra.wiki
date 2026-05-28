# Renko Trailing Stop

> Trailing stop driven by Renko-block confirmation. The stop sits two
> block sizes below the last confirmed up-block (in long mode) or
> two blocks above the last confirmed down-block (in short mode); a
> close that crosses the stop confirms a new opposite-direction
> Renko block and flips the state.

## Quick reference

| Item                | Value                                                                       |
|---------------------|-----------------------------------------------------------------------------|
| Family              | Trailing Stops                                                              |
| Input type          | `f64` (typically the close)                                                 |
| Output type         | `f64` — the active stop level                                               |
| Output range        | unbounded; tracks the input price scale                                     |
| Default parameters  | `block_size = 1.0`                                                          |
| Warmup period       | `1`                                                                         |
| Interpretation      | Trailing stop that filters out reversals smaller than two Renko blocks      |

## Formula

```
state = up | down
anchor = price of last confirmed block

on each input x:
  if state == up:
      while x >= anchor + block_size:
          anchor += block_size                  -- confirm a new up-block
      stop = anchor - 2 * block_size            -- 2-block reversal threshold
      if x <= stop: flip to down, anchor = x
  else (down):
      while x <= anchor - block_size:
          anchor -= block_size
      stop = anchor + 2 * block_size
      if x >= stop: flip to up, anchor = x
```

The 2-block flip distance is the standard "Renko reversal" filter —
new blocks form on every `block_size` move with the trend, but a
reversal requires two blocks against the trend. See
`crates/wickra-core/src/indicators/renko_trailing_stop.rs`.

## Parameters

| Name         | Type  | Default | Constraint        | Description |
|--------------|-------|---------|-------------------|-------------|
| `block_size` | `f64` | `1.0`   | finite, `> 0`     | Absolute price size of one Renko block. |

`RenkoTrailingStop::classic()` constructs the 1.0 default.

## Inputs / Outputs

`Indicator<Input = f64, Output = f64>`. Python: `float | None`; Node:
`number | null`.

## Warmup

`warmup_period() == 1`.

## Edge cases

- **`block_size` too small.** State flips on almost every other bar
  (small Renko blocks behave like a tick filter, not a trend filter).
- **`block_size` too large.** No new blocks form for many bars; stop
  drifts further from the price as the trend extends.
- **Gap through stop.** A single large move that exceeds the
  2-block reversal threshold flips state immediately on that bar.
- **Reset.** Clears the anchor, state, and stop.
- **NaN / infinity.** Silently dropped.

## Examples

### Rust

```rust
use wickra::{Indicator, RenkoTrailingStop};
let mut rs = RenkoTrailingStop::new(1.0)?;
for p in [100.0, 101.0, 102.0, 103.0, 102.5, 101.8, 101.0, 100.5] {
    println!("price={}  stop={}", p, rs.update(p).unwrap());
}
```

### Python

```python
import wickra as ta
rs = ta.RenkoTrailingStop(1.0)
```

### Node

```javascript
const ta = require('wickra');
const rs = new ta.RenkoTrailingStop(1.0);
```

## Interpretation

Renko trailing stop is the **trend-vs-noise compromise**:

- A run of same-direction blocks ratchets the stop in your favour
  block-by-block.
- A 2-block reversal flips the state — generally not until price
  has moved meaningfully against you.

Often used by Renko-chart traders who want their exit logic to align
with the chart view they're trading on. Pair with chart-source Renko
bricks rather than time-source bars if the strategy is Renko-native.

## Common pitfalls

- **Comparing across timeframes.** Renko is time-agnostic — the stop
  on a 5-minute series of closes is identical to the stop on the
  equivalent block-by-block stream. But the path-dependence means
  the same block sequence in a different order produces a different
  stop trace.
- **Treating the stop as a candle stop.** The 2-block reversal
  filter assumes the input series is reasonably noiseless — feeding
  raw tick prices yields a stop that flips on every spread bounce.

## References

The Renko-block formulation comes from S. Nison's *Beyond
Candlesticks* (1994); the 2-block reversal filter is the original
Steve Nison spec.

## See also

- [Indicator-StepTrailingStop](Indicator-StepTrailingStop) —
  fixed-step-size analogue without state-flipping.
- [Indicator-PercentageTrailingStop](Indicator-PercentageTrailingStop)
  — percentage-distance trailing stop.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

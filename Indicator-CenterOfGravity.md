# Center of Gravity

> John Ehlers' linear-weighted price barycenter. Computes the
> centroid of the last `period` prices weighted by position — a
> "where is the mass of recent price located" measure that lags
> SMA / EMA significantly less.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Ehlers / Cycle (DSP)                                             |
| Input type          | `f64`                                                            |
| Output type         | `f64`                                                            |
| Output range        | unbounded; tracks input price scale                              |
| Default parameters  | `period` is required                                             |
| Warmup period       | `period`                                                         |
| Interpretation      | Near-zero-lag price barycenter; price-vs-CG crossings = turns    |

## Formula

```
sum_x  = sum over i in [0, period): (i + 1) * price_{t - i}
sum_w  = sum over i in [0, period): price_{t - i}
CG_t   = -sum_x / sum_w + (period + 1) / 2
```

Subtracting `(period + 1) / 2` centres the barycenter so that a
constant series yields 0; the sign flip makes the indicator move
*with* price rather than against it. See
`crates/wickra-core/src/indicators/center_of_gravity.rs`.

## Parameters

| Name     | Type    | Default | Constraint | Description |
|----------|---------|---------|------------|-------------|
| `period` | `usize` | none    | `>= 2`     | Rolling-window length. |

## Inputs / Outputs

`Indicator<Input = f64, Output = f64>`. Python: `float | None`;
Node: `number | null`.

## Warmup

`warmup_period() == period`.

## Edge cases

- **`sum_w == 0`.** Possible if inputs sum exactly to zero (rare on
  prices; possible on residuals fed in). Wickra returns 0 for that
  bar.
- **Constant input.** CG sits at 0.
- **Reset.** Clears the window.

## Examples

### Rust

```rust
use wickra::{CenterOfGravity, Indicator};
let mut cog = CenterOfGravity::new(10)?;
```

### Python

```python
import wickra as ta
cog = ta.CenterOfGravity(10)
```

### Node

```javascript
const ta = require('wickra');
const cog = new ta.CenterOfGravity(10);
```

## Interpretation

Center of Gravity is a **near-zero-lag** oscillator-style trend
indicator:

- **CG rising.** Centroid of recent prices is shifting up — trend up.
- **CG falling.** Trend down.
- **CG zero.** Recent prices balanced around the window mean.
- **Price-vs-CG crossings.** Trend turns; faster signal than
  price-vs-SMA crossings of equivalent period.

## Common pitfalls

- **Mixing CG period with SMA period.** CG(10) is faster than
  SMA(10) — comparable lag is achieved with CG period of about
  `0.6 * SMA_period`.

## References

John Ehlers, "The CG Oscillator", *Stocks & Commodities* 2002.

## See also

- [Indicator-Wma](Indicator-Wma) — close cousin (linear weights
  too, but no barycenter recentering).
- [Indicator-Sma](Indicator-Sma) — equal-weight baseline.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

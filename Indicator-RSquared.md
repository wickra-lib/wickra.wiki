# R² (Coefficient of Determination)

> R² of the rolling OLS fit — the fraction of total variance that
> the linear trend explains. Lives in `[0, 1]`; close to 1 means
> the price hugs its trend line, close to 0 means noise dominates.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Price Statistics                                                  |
| Input type          | `f64`                                                            |
| Output type         | `f64`                                                            |
| Output range        | `[0, 1]`                                                         |
| Default parameters  | `period`                                                         |
| Warmup period       | `period`                                                         |
| Interpretation      | Trend quality; > 0.8 = strong trend, < 0.3 = noise               |

## Formula

```
Fit y = a*x + b over period
SS_res = Σ (y_t - (a*t + b))^2
SS_tot = Σ (y_t - mean(y))^2
R² = 1 - SS_res / SS_tot      (1 if SS_tot == 0)
```

See `crates/wickra-core/src/indicators/r_squared.rs`.

## Parameters

| Name     | Type    | Default | Constraint | Description |
|----------|---------|---------|------------|-------------|
| `period` | `usize` | none    | `>= 2`     | Rolling window. |

## Inputs / Outputs

`Indicator<Input = f64, Output = f64>`.

## Warmup

`warmup_period() == period`.

## Edge cases

- **Constant input.** SS_tot = 0; indicator returns 1.0 by
  convention.
- **Reset.** Clears the OLS state.

## Examples

### Rust

```rust
use wickra::{Indicator, RSquared};
let mut r2 = RSquared::new(20)?;
```

### Python

```python
import wickra as ta
r2 = ta.RSquared(20)
```

### Node

```javascript
const ta = require('wickra');
const r2 = new ta.RSquared(20);
```

## Interpretation

R² is the **trend-quality filter**:

- **R² > 0.8.** Strong linear trend; trend-following strategies
  reliable.
- **0.5 - 0.8.** Moderate trend; some noise.
- **< 0.3.** Sideways / noisy; mean-reversion strategies
  appropriate, trend-following will whipsaw.

Pair with the OLS slope ([Indicator-LinRegSlope](Indicator-LinRegSlope))
for a complete "trend quality + direction" pair.

## Common pitfalls

- **Treating R² as a trend-strength measure.** It's a
  *quality*-of-trend measure, not a *direction* or magnitude. A
  strong downtrend can have R² = 0.95.

## References

Statistics textbook measure.

## See also

- [Indicator-LinearRegression](Indicator-LinearRegression) — the
  trend value.
- [Indicator-LinRegSlope](Indicator-LinRegSlope) — trend
  direction / magnitude.
- [Indicator-DetrendedStdDev](Indicator-DetrendedStdDev) —
  residual-noise complement.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

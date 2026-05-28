# Standard Error

> Standard error of estimate for the rolling OLS linear fit, with
> `n - 2` residual degrees of freedom. Measures the typical
> deviation of price from its trend line.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Price Statistics                                                  |
| Input type          | `f64`                                                            |
| Output type         | `f64`                                                            |
| Output range        | `[0, +∞)`                                                        |
| Default parameters  | `period`                                                         |
| Warmup period       | `period`                                                         |
| Interpretation      | Trend-line deviation; used as the radius for StandardErrorBands  |

## Formula

```
Fit y = a*x + b over period
residual_t = y_t - (a*t + b)
SE = sqrt(Σ residual_t^2 / (period - 2))
```

Denominator is `period - 2`, not `period` — the `-2` accounts for
the two parameters of the OLS fit (slope and intercept). See
`crates/wickra-core/src/indicators/standard_error.rs`.

## Parameters

| Name     | Type    | Default | Constraint | Description |
|----------|---------|---------|------------|-------------|
| `period` | `usize` | none    | `>= 3`     | Rolling window; minimum 3 (since denominator is `n - 2`). |

## Inputs / Outputs

`Indicator<Input = f64, Output = f64>`.

## Warmup

`warmup_period() == period`.

## Edge cases

- **Constant input.** Residuals = 0, SE = 0.
- **`period == 2`.** Denominator 0 → constructor rejects.
- **Reset.** Clears the OLS state.

## Examples

### Rust

```rust
use wickra::{Indicator, StandardError};
let mut se = StandardError::new(14)?;
```

### Python

```python
import wickra as ta
se = ta.StandardError(14)
```

### Node

```javascript
const ta = require('wickra');
const se = new ta.StandardError(14);
```

## Interpretation

Standard Error is the **band-radius** for [Indicator-StandardErrorBands](Indicator-StandardErrorBands):

- Small SE = price hugs the trend → channel walls tight.
- Large SE = price scatters around the trend → channel walls wide.

Also used as the denominator in t-statistic tests on the OLS
slope — a slope is "statistically significant" when its
magnitude exceeds ~2 SE.

## Common pitfalls

- **Confusing SE with StdDev.** SE measures dispersion around a
  *trend line*; StdDev measures dispersion around the *mean*. On
  trending data SE is much smaller than StdDev.

## References

Statistics textbook regression measure.

## See also

- [Indicator-StandardErrorBands](Indicator-StandardErrorBands) —
  trend channel using SE as radius.
- [Indicator-DetrendedStdDev](Indicator-DetrendedStdDev) — sibling
  residual-dispersion (uses `n` denominator, no df correction).
- [Indicator-RSquared](Indicator-RSquared) — fit quality.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

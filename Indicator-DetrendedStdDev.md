# Detrended StdDev

> Standard deviation of the **OLS residuals** over the rolling
> window. Measures the dispersion that *remains* after fitting a
> linear trend — the "noise" component of price.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Volatility & Bands                                                |
| Input type          | `f64`                                                            |
| Output type         | `f64`                                                            |
| Output range        | `[0, +∞)`                                                        |
| Default parameters  | `period`                                                         |
| Warmup period       | `period`                                                         |
| Interpretation      | Trend-stripped volatility; less than plain StdDev in trending markets |

## Formula

```
Fit y = a*x + b over period
residual_t = y_t - (a*t + b)
DetrendedStdDev = stddev(residuals over period)
```

See `crates/wickra-core/src/indicators/detrended_std_dev.rs`.

## Parameters

| Name     | Type    | Default | Constraint | Description |
|----------|---------|---------|------------|-------------|
| `period` | `usize` | none    | `>= 2`     | Rolling window. |

## Inputs / Outputs

`Indicator<Input = f64, Output = f64>`.

## Warmup

`warmup_period() == period`.

## Edge cases

- **Perfect linear input.** Residuals = 0, DetrendedStdDev = 0.
- **Reset.** Clears the OLS state.

## Examples

### Rust

```rust
use wickra::{DetrendedStdDev, Indicator};
let mut dsd = DetrendedStdDev::new(20)?;
```

### Python

```python
import wickra as ta
dsd = ta.DetrendedStdDev(20)
```

### Node

```javascript
const ta = require('wickra');
const dsd = new ta.DetrendedStdDev(20);
```

## Interpretation

Detrended StdDev removes the linear-trend "fake volatility" that
plain StdDev picks up on trending series:

- A clean uptrend has high plain StdDev (price spread) but low
  Detrended StdDev (small residuals around the trend line).
- A choppy ranging market has high Detrended StdDev (lots of
  noise around a flat trend).

Useful in regime classification: low Detrended StdDev = clean
trend; high = noise-dominated.

## Common pitfalls

- **Using on returns rather than prices.** Returns have no
  systematic trend; Detrended StdDev ≈ regular StdDev.

## References

Standard time-series detrending. Documented in
*Time Series Analysis* by Hamilton (1994).

## See also

- [Indicator-StdDev](Indicator-StdDev) — non-detrended baseline.
- [Indicator-StandardError](Indicator-StandardError) — OLS-residual
  standard error sibling.
- [Indicator-RSquared](Indicator-RSquared) — quality of the
  underlying linear fit.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

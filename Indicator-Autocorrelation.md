# Autocorrelation

> Rolling lag-`k` Pearson autocorrelation of the input series.
> Measures how strongly each value correlates with its value
> `lag` bars earlier. Returns a number in `[-1, +1]`.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Price Statistics                                                  |
| Input type          | `f64`                                                            |
| Output type         | `f64`                                                            |
| Output range        | `[-1, +1]`                                                       |
| Default parameters  | `period`, `lag` required                                          |
| Warmup period       | `period + lag`                                                    |
| Interpretation      | Cycle / periodicity strength; near +1 = strong period detected   |

## Formula

Standard Pearson over the lag-pair `(x_t, x_{t-lag})` across the
trailing `period` observations:

```
mean_x = mean(x over period)
mean_y = mean(x_{t-lag} over period)
cov_xy = (1/n) * Σ (x - mean_x) * (x_{t-lag} - mean_y)
var_x  = (1/n) * Σ (x - mean_x)^2
var_y  = (1/n) * Σ (x_{t-lag} - mean_y)^2

autocorr = cov_xy / sqrt(var_x * var_y)          (0 if either var is 0)
```

See `crates/wickra-core/src/indicators/autocorrelation.rs`.

## Parameters

| Name     | Type    | Default | Constraint | Description |
|----------|---------|---------|------------|-------------|
| `period` | `usize` | none    | `>= 2`     | Rolling window. |
| `lag`    | `usize` | none    | `>= 1`     | Lag offset. |

## Inputs / Outputs

`Indicator<Input = f64, Output = f64>`.

## Warmup

`warmup_period() == period + lag`.

## Edge cases

- **Zero variance.** Returns 0.
- **Reset.** Clears the rolling buffers.

## Examples

### Rust

```rust
use wickra::{Autocorrelation, Indicator};
let mut ac = Autocorrelation::new(50, 1)?;
```

### Python

```python
import wickra as ta
ac = ta.Autocorrelation(50, 1)
```

### Node

```javascript
const ta = require('wickra');
const ac = new ta.Autocorrelation(50, 1);
```

## Interpretation

- **Autocorr ≈ +1.** Strong periodicity at `lag` bars.
- **Autocorr ≈ 0.** White-noise behaviour at that lag.
- **Autocorr ≈ -1.** Anti-periodicity (oscillation matched to lag).

Scan multiple lags to estimate the dominant cycle (peaks at the
true cycle period and its multiples).

## Common pitfalls

- **Single-lag interpretation.** A high lag-1 autocorrelation
  means *trending behaviour*, not periodicity. For periodicity you
  need to inspect lags 1 through ~period/2.

## References

George E. P. Box, Gwilym M. Jenkins, *Time Series Analysis:
Forecasting and Control* (1970).

## See also

- [Indicator-HurstExponent](Indicator-HurstExponent) — trend
  persistence measure.
- [Indicator-RSquared](Indicator-RSquared) — linear-fit quality.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

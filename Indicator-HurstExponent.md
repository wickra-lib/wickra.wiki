# Hurst Exponent

> Rescaled-range (R/S) analysis estimator of the Hurst exponent of
> the input series. Values around 0.5 indicate random walk; > 0.5
> indicates trend persistence; < 0.5 indicates mean reversion.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Price Statistics                                                  |
| Input type          | `f64`                                                            |
| Output type         | `f64`                                                            |
| Output range        | `(0, 1)` typically; clamped if R/S degenerate                     |
| Default parameters  | `period`, `chunks` required                                       |
| Warmup period       | `period`                                                         |
| Interpretation      | > 0.5 = persistent trend; 0.5 = random walk; < 0.5 = mean revert |

## Formula

Standard R/S analysis: split the window into `chunks` sub-series,
for each compute the rescaled range `R/S = range / stddev`,
regress `log(R/S)` against `log(n)` over the chunk sizes; slope
is the Hurst exponent. See
`crates/wickra-core/src/indicators/hurst_exponent.rs`.

## Parameters

| Name     | Type    | Default | Constraint                           | Description |
|----------|---------|---------|--------------------------------------|-------------|
| `period` | `usize` | none    | `>= 2 * chunks`                      | Total window length. |
| `chunks` | `usize` | none    | `>= 2`, `period >= 2*chunks`         | Number of sub-series to compute R/S on. |

## Inputs / Outputs

`Indicator<Input = f64, Output = f64>`.

## Warmup

`warmup_period() == period`.

## Edge cases

- **Degenerate R/S** (constant sub-series). Indicator emits the
  previous value (carry).
- **Reset.** Clears the rolling buffer.

## Examples

### Rust

```rust
use wickra::{HurstExponent, Indicator};
let mut h = HurstExponent::new(100, 4)?;
```

### Python

```python
import wickra as ta
h = ta.HurstExponent(100, 4)
```

### Node

```javascript
const ta = require('wickra');
const h = new ta.HurstExponent(100, 4);
```

## Interpretation

Hurst tells you the **memory regime** of the series:

- **H ≈ 0.5.** Random walk — no exploitable trend persistence.
- **H > 0.5 (up to 1.0).** Trend persistence — past trends tend
  to continue. Trend-following strategies are well-suited.
- **H < 0.5 (down to 0.0).** Mean reversion — past trends tend
  to reverse. Mean-reversion strategies are well-suited.

Liquid equity index futures sit near 0.5; commodity prices can
trend at H ≈ 0.55-0.65; individual mid-cap stocks often show
mean-reversion at H ≈ 0.4.

## Common pitfalls

- **Computing on short windows.** R/S analysis needs hundreds of
  bars for stable estimates. `period = 100, chunks = 4` is the
  minimum useful configuration.
- **Treating Hurst as predictive.** It's a *regime classifier*,
  not a forecast.

## References

H. E. Hurst, "Long-term Storage Capacity of Reservoirs",
*Transactions of the American Society of Civil Engineers* 1951.

## See also

- [Indicator-Autocorrelation](Indicator-Autocorrelation) —
  lag-correlation sibling.
- [Indicator-RSquared](Indicator-RSquared) — trend-quality
  measure.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

# Coefficient of Variation

> Dimensionless dispersion measure: standard deviation divided by
> the mean. Allows comparing volatility across assets / regimes
> with very different price scales.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Price Statistics                                                  |
| Input type          | `f64`                                                            |
| Output type         | `f64`                                                            |
| Output range        | unbounded; `[0, +∞)` for positive-mean series                      |
| Default parameters  | `period`                                                         |
| Warmup period       | `period`                                                         |
| Interpretation      | Volatility as a fraction of the mean; comparable across assets   |

## Formula

```
mean = mean(x over period)
stddev = sqrt(variance(x over period))
CV = stddev / mean         (0 if mean == 0)
```

See `crates/wickra-core/src/indicators/coefficient_of_variation.rs`.

## Parameters

| Name     | Type    | Default | Constraint | Description |
|----------|---------|---------|------------|-------------|
| `period` | `usize` | none    | `> 0`      | Rolling window. |

## Inputs / Outputs

`Indicator<Input = f64, Output = f64>`.

## Warmup

`warmup_period() == period`.

## Edge cases

- **Mean = 0.** Returns 0 by convention.
- **Negative mean.** CV can be negative (uncommon — typically used
  on positive series like prices).
- **Reset.** Clears window and sums.

## Examples

### Rust

```rust
use wickra::{CoefficientOfVariation, Indicator};
let mut cv = CoefficientOfVariation::new(20)?;
```

### Python

```python
import wickra as ta
cv = ta.CoefficientOfVariation(20)
```

### Node

```javascript
const ta = require('wickra');
const cv = new ta.CoefficientOfVariation(20);
```

## Interpretation

CV is the **scale-invariant volatility** measure:

- **CV = 0.10.** Stddev is 10% of mean — moderately volatile.
- **CV = 0.50.** Very volatile.
- **CV near 0.** Near-constant series.

Useful for comparing relative volatility across instruments
with very different price levels (compare a \$5 stock to a \$2000
stock without scale interference).

## Common pitfalls

- **Computing on returns.** Returns have near-zero mean —
  CV diverges. CV is for price-like positive series, not returns.

## References

Standard statistics textbook measure.

## See also

- [Indicator-StdDev](Indicator-StdDev) — numerator alone.
- [Indicator-Variance](Indicator-Variance) — squared sibling.
- [Indicator-Skewness](Indicator-Skewness) — distribution-shape
  sibling.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

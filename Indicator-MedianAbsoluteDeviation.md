# Median Absolute Deviation (MAD)

> Robust dispersion measure: the median of absolute deviations
> from the median. Outlier-resistant alternative to standard
> deviation.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Price Statistics                                                  |
| Input type          | `f64`                                                            |
| Output type         | `f64`                                                            |
| Output range        | `[0, +∞)`                                                        |
| Default parameters  | `period`                                                         |
| Warmup period       | `period`                                                         |
| Interpretation      | Robust volatility; ignores tails / outliers                       |

## Formula

```
median = median(x over period)
MAD = median(|x - median|)
```

See `crates/wickra-core/src/indicators/median_absolute_deviation.rs`.

## Parameters

| Name     | Type    | Default | Constraint | Description |
|----------|---------|---------|------------|-------------|
| `period` | `usize` | none    | `> 0`      | Rolling window. |

## Inputs / Outputs

`Indicator<Input = f64, Output = f64>`.

## Warmup

`warmup_period() == period`. Computation is O(period · log period)
per update because of the in-window sort.

## Edge cases

- **Constant input.** Median = constant, MAD = 0.
- **Reset.** Clears the window.

## Examples

### Rust

```rust
use wickra::{Indicator, MedianAbsoluteDeviation};
let mut mad = MedianAbsoluteDeviation::new(20)?;
```

### Python

```python
import wickra as ta
mad = ta.MedianAbsoluteDeviation(20)
```

### Node

```javascript
const ta = require('wickra');
const mad = new ta.MedianAbsoluteDeviation(20);
```

## Interpretation

MAD is **outlier-robust StdDev**:

- A single large spike pushes StdDev a lot, MAD only a little.
- For Gaussian data: `StdDev ≈ 1.4826 * MAD`. If empirical ratio
  diverges from this constant, the series has non-Gaussian tails.

Use when your input may contain corrupt prints (bad ticks, flash
crashes) that would distort plain StdDev.

## Common pitfalls

- **Scaling vs StdDev.** MAD is `≈ 0.67 * StdDev` for Gaussian; if
  you want a 1:1 substitute multiply by 1.4826.

## References

F. R. Hampel, "The Influence Curve and Its Role in Robust
Estimation", *JASA* 1974.

## See also

- [Indicator-StdDev](Indicator-StdDev) — non-robust baseline.
- [Indicator-Variance](Indicator-Variance) — second moment.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

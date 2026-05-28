# Skewness

> Rolling third standardised moment (Pearson skewness) of the input
> series. Measures distribution asymmetry — positive skewness =
> right tail longer; negative = left tail longer.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Price Statistics                                                  |
| Input type          | `f64`                                                            |
| Output type         | `f64`                                                            |
| Output range        | unbounded; financial returns typically `[-2, +2]`                 |
| Default parameters  | `period`                                                         |
| Warmup period       | `period`                                                         |
| Interpretation      | Distribution asymmetry; 0 = symmetric, > 0 = right tail dominant  |

## Formula

```
mean = mean(x over period)
m2   = (1/n) * Σ (x - mean)^2
m3   = (1/n) * Σ (x - mean)^3
Skew = m3 / m2^(3/2)      (0 if m2 == 0)
```

See `crates/wickra-core/src/indicators/skewness.rs`.

## Parameters

| Name     | Type    | Default | Constraint | Description |
|----------|---------|---------|------------|-------------|
| `period` | `usize` | none    | `>= 3`     | Rolling window; minimum 3 for non-degenerate skewness. |

## Inputs / Outputs

`Indicator<Input = f64, Output = f64>`.

## Warmup

`warmup_period() == period`.

## Edge cases

- **Zero variance.** Returns 0 (skewness undefined).
- **Reset.** Clears the rolling buffer.

## Examples

### Rust

```rust
use wickra::{Indicator, Skewness};
let mut s = Skewness::new(20)?;
```

### Python

```python
import wickra as ta
s = ta.Skewness(20)
```

### Node

```javascript
const ta = require('wickra');
const s = new ta.Skewness(20);
```

## Interpretation

- **Skew > 0.** Right tail longer — small frequent losses, rare
  large gains. Lottery-like distribution.
- **Skew = 0.** Symmetric (Gaussian-like).
- **Skew < 0.** Left tail longer — small frequent gains, rare
  large losses. Equity-index returns typically show this.

Combine with [Indicator-Kurtosis](Indicator-Kurtosis) for full
tail-shape characterisation.

## Common pitfalls

- **Reading absolute level too literally.** Skewness is noisy for
  small samples — needs `period >= 100` for stable estimates on
  noisy series like returns.

## References

Statistics textbook measure.

## See also

- [Indicator-Kurtosis](Indicator-Kurtosis) — fourth-moment sibling.
- [Indicator-Variance](Indicator-Variance) — second-moment.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

# Variance

> Rolling population variance of the input series. Squared sibling
> of [Indicator-StdDev](Indicator-StdDev).

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Price Statistics                                                  |
| Input type          | `f64`                                                            |
| Output type         | `f64`                                                            |
| Output range        | `[0, +∞)`                                                        |
| Default parameters  | `period`                                                         |
| Warmup period       | `period`                                                         |
| Interpretation      | Dispersion squared; use StdDev for human-readable units          |

## Formula

```
mean = mean(x over period)
Var  = (1/n) * Σ (x - mean)^2          (population variance)
```

Population variance (denominator `n`), not sample variance. See
`crates/wickra-core/src/indicators/variance.rs`.

## Parameters

| Name     | Type    | Default | Constraint | Description |
|----------|---------|---------|------------|-------------|
| `period` | `usize` | none    | `> 0`      | Rolling window. |

## Inputs / Outputs

`Indicator<Input = f64, Output = f64>`.

## Warmup

`warmup_period() == period`.

## Edge cases

- **Constant input.** Variance = 0.
- **Catastrophic cancellation.** Wickra uses Welford's online
  formula plus periodic reseeding to keep f64 precision stable on
  long-running streams.
- **Reset.** Clears the rolling buffer and sums.

## Examples

### Rust

```rust
use wickra::{Indicator, Variance};
let mut v = Variance::new(20)?;
```

### Python

```python
import wickra as ta
v = ta.Variance(20)
```

### Node

```javascript
const ta = require('wickra');
const v = new ta.Variance(20);
```

## Interpretation

Variance is the **second central moment**. For human-readable
units, use [Indicator-StdDev](Indicator-StdDev) instead — it's
just the square root.

Variance is more useful when:
- The downstream calculation is itself squared
  (e.g. portfolio variance).
- You're working with a sum of variances (which only makes sense
  in squared units).

## Common pitfalls

- **Population vs sample variance.** Wickra emits population
  (`/n`); some libraries emit sample (`/(n-1)`). Multiply by
  `n / (n-1)` to convert.

## References

Statistics textbook measure.

## See also

- [Indicator-StdDev](Indicator-StdDev) — square-root sibling.
- [Indicator-CoefficientOfVariation](Indicator-CoefficientOfVariation)
  — variance-normalised-by-mean.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

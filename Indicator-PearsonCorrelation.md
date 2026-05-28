# Pearson Correlation

> Rolling Pearson correlation between two synchronised series.
> Returns a number in `[-1, +1]` measuring linear association.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Price Statistics                                                  |
| Input type          | `(f64, f64)` — `(x, y)` pair per bar                              |
| Output type         | `f64`                                                            |
| Output range        | `[-1, +1]`                                                       |
| Default parameters  | `period`                                                         |
| Warmup period       | `period`                                                         |
| Interpretation      | Linear correlation; +1 perfect positive, -1 perfect negative     |

## Formula

```
mean_x = mean(x)  ;  mean_y = mean(y)
cov_xy = (1/n) * Σ (x - mean_x) * (y - mean_y)
var_x  = (1/n) * Σ (x - mean_x)^2
var_y  = (1/n) * Σ (y - mean_y)^2

Pearson = cov_xy / sqrt(var_x * var_y)         (0 if either var is 0)
```

See `crates/wickra-core/src/indicators/pearson_correlation.rs`.

## Parameters

| Name     | Type    | Default | Constraint | Description |
|----------|---------|---------|------------|-------------|
| `period` | `usize` | none    | `>= 2`     | Rolling window. |

## Inputs / Outputs

`Indicator<Input = (f64, f64), Output = f64>`.

## Warmup

`warmup_period() == period`.

## Edge cases

- **Zero variance in either series.** Returns 0.
- **Reset.** Clears the rolling pair window.

## Examples

### Rust

```rust
use wickra::{Indicator, PearsonCorrelation};
let mut p = PearsonCorrelation::new(50)?;
let v = p.update((0.01, 0.012));
```

### Python

```python
import wickra as ta
p = ta.PearsonCorrelation(50)
```

### Node

```javascript
const ta = require('wickra');
const p = new ta.PearsonCorrelation(50);
```

## Interpretation

Pearson is the **standard linear correlation**:

- **+1.** Perfectly co-move.
- **0.** No linear association.
- **-1.** Perfectly inverse.

Used for pair-trading mean-reversion entries (very high
correlation pairs that briefly break down), portfolio
diversification (low-correlation assets), and beta-neutral
hedging.

## Common pitfalls

- **Linear only.** Pearson misses non-linear relationships entirely.
  Pair with [Indicator-SpearmanCorrelation](Indicator-SpearmanCorrelation)
  for monotone-but-non-linear detection.
- **Sensitive to outliers.** A single bad tick can shift Pearson
  substantially. Use Spearman or robust pre-filter.

## References

Statistics textbook measure since Pearson (1895).

## See also

- [Indicator-SpearmanCorrelation](Indicator-SpearmanCorrelation) —
  rank-based outlier-robust analogue.
- [Indicator-Beta](Indicator-Beta) — Pearson scaled by stddev ratio.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

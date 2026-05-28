# Kurtosis

> Rolling excess kurtosis (fourth standardised moment minus 3) of
> the input series. Measures distribution tail-heaviness — 0 means
> Gaussian-like tails, > 0 means heavier tails (frequent extremes).

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Price Statistics                                                  |
| Input type          | `f64`                                                            |
| Output type         | `f64`                                                            |
| Output range        | unbounded; financial returns typically `[1, 10]`                  |
| Default parameters  | `period`                                                         |
| Warmup period       | `period`                                                         |
| Interpretation      | Tail heaviness; > 0 = "fat tails", 0 = normal, < 0 = thin tails  |

## Formula

```
mean = mean(x over period)
m2   = (1/n) * Σ (x - mean)^2
m4   = (1/n) * Σ (x - mean)^4
ExcessKurtosis = m4 / m2^2 - 3      (0 if m2 == 0)
```

The `-3` shift makes the standard normal distribution have excess
kurtosis 0. See `crates/wickra-core/src/indicators/kurtosis.rs`.

## Parameters

| Name     | Type    | Default | Constraint | Description |
|----------|---------|---------|------------|-------------|
| `period` | `usize` | none    | `>= 4`     | Rolling window. Minimum 4 for non-degenerate kurtosis. |

## Inputs / Outputs

`Indicator<Input = f64, Output = f64>`.

## Warmup

`warmup_period() == period`.

## Edge cases

- **Zero variance.** Returns 0 by convention (kurtosis undefined).
- **Reset.** Clears the rolling buffer.

## Examples

### Rust

```rust
use wickra::{Indicator, Kurtosis};
let mut k = Kurtosis::new(20)?;
```

### Python

```python
import wickra as ta
k = ta.Kurtosis(20)
```

### Node

```javascript
const ta = require('wickra');
const k = new ta.Kurtosis(20);
```

## Interpretation

Excess Kurtosis quantifies **tail risk**:

- **K > 3.** Heavy tails — extreme events more frequent than
  Gaussian. Typical of equity returns.
- **K ≈ 0.** Near-Gaussian tails.
- **K < 0.** Thin tails — extremes are rarer than Gaussian. Often
  bounded-by-construction series (e.g. RSI).

Kurtosis spikes ahead of regime changes — quiet regimes have
K ≈ 0, regime-break events push K up violently.

## Common pitfalls

- **Reading "regular" kurtosis vs "excess".** Wickra emits
  *excess* kurtosis (minus 3). Some libraries emit raw kurtosis;
  add 3 to compare.

## References

Statistics textbook measure. Refresher in
*Time Series Analysis* by James Hamilton (1994).

## See also

- [Indicator-Skewness](Indicator-Skewness) — third-moment sibling.
- [Indicator-Variance](Indicator-Variance) — second-moment.
- [Indicator-StdDev](Indicator-StdDev) — square-root of variance.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

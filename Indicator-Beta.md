# Beta

> Rolling OLS slope of an asset's returns against a benchmark's
> returns. The CAPM sensitivity coefficient — how much the asset
> moves per unit move in the benchmark.

## Quick reference

| Item                | Value                                                                |
|---------------------|----------------------------------------------------------------------|
| Family              | Price Statistics                                                     |
| Input type          | `(f64, f64)` — `(asset_return, benchmark_return)` pair per bar       |
| Output type         | `f64`                                                                |
| Output range        | unbounded; equities typically `[0.5, 2.0]`                            |
| Default parameters  | `period`                                                              |
| Warmup period       | `period`                                                             |
| Interpretation      | Sensitivity to benchmark; 1.0 = moves with benchmark, > 1 = amplifies |

## Formula

```
cov_ab = (1/n) * Σ a*b − ā*b̄
var_b  = (1/n) * Σ b² − b̄²
Beta   = cov_ab / var_b                          (0 if var_b == 0)
```

See `crates/wickra-core/src/indicators/beta.rs`.

## Parameters

| Name     | Type    | Default | Constraint | Description |
|----------|---------|---------|------------|-------------|
| `period` | `usize` | none    | `>= 2`     | Rolling window. |

## Inputs / Outputs

`Indicator<Input = (f64, f64), Output = f64>`. Python:
`float | None`; Node: `number | null`.

## Warmup

`warmup_period() == period`.

## Edge cases

- **Zero variance in benchmark.** Beta = 0.
- **Reset.** Clears the rolling pair window.

## Examples

### Rust

```rust
use wickra::{Beta, Indicator};
let mut b = Beta::new(252)?;
let beta = b.update((0.01, 0.008));
```

### Python

```python
import wickra as ta
b = ta.Beta(252)
```

### Node

```javascript
const ta = require('wickra');
const b = new ta.Beta(252);
```

## Interpretation

- **Beta > 1.** Asset amplifies benchmark moves (high-beta stock).
- **Beta = 1.** Asset moves 1:1 with benchmark.
- **0 < Beta < 1.** Asset dampens benchmark moves (defensive).
- **Beta = 0.** No linear relationship with benchmark.
- **Beta < 0.** Inverse relationship (rare, e.g. gold ETF vs equity).

Use as the denominator of [Indicator-TreynorRatio](Indicator-TreynorRatio),
the slope in CAPM expected-return equations, and as the basis for
beta-neutral hedging.

## Common pitfalls

- **Comparing Beta across rolling windows of different lengths.**
  Beta-on-a-week is much noisier than Beta-on-a-year.
- **Using log returns vs simple returns.** Convention differs;
  Beta is *typically* computed on simple returns. Wickra does not
  distinguish — feed whichever you intend.

## References

William Sharpe, "Capital Asset Prices: A Theory of Market
Equilibrium under Conditions of Risk", *Journal of Finance* 1964.

## See also

- [Indicator-Alpha](Indicator-Alpha) — CAPM-alpha companion.
- [Indicator-TreynorRatio](Indicator-TreynorRatio) —
  return-per-Beta ratio.
- [Indicator-PearsonCorrelation](Indicator-PearsonCorrelation) —
  correlation analogue (Beta = correlation × σ_asset / σ_bench).
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

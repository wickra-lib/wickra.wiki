# Information Ratio

> Average active return (asset minus benchmark) divided by the
> tracking error (standard deviation of active returns) over a
> rolling window. Measures how consistently the asset outperforms
> the benchmark.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Risk / Performance                                               |
| Input type          | `(f64, f64)` — `(asset_return, benchmark_return)` pair per bar    |
| Output type         | `f64`                                                            |
| Output range        | unbounded; typically `[-2, +2]` per-period                        |
| Default parameters  | `period`                                                         |
| Warmup period       | `period`                                                         |
| Interpretation      | Consistency of out-/under-performance; > 0.5 per-period = strong |

## Formula

```
active_t = asset_t - benchmark_t
mean_active = mean(active over period)
tracking_error = stddev(active over period)
IR = mean_active / tracking_error                (0 if tracking_error == 0)
```

See `crates/wickra-core/src/indicators/information_ratio.rs`.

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

- **Zero tracking error** (asset perfectly tracks benchmark).
  Indicator returns 0 rather than diverging.
- **Reset.** Clears the rolling pair window.

## Examples

### Rust

```rust
use wickra::{Indicator, InformationRatio};
let mut ir = InformationRatio::new(252)?;
let v = ir.update((0.01, 0.008));
```

### Python

```python
import wickra as ta
ir = ta.InformationRatio(252)
```

### Node

```javascript
const ta = require('wickra');
const ir = new ta.InformationRatio(252);
```

## Interpretation

Information Ratio is the **active-management quality** measure:

- **> 0.5 per period.** Manager / strategy consistently outperforms
  benchmark.
- **0.25 - 0.5.** Modest out-performance.
- **< 0.25.** Out-performance is too noisy to be reliable.
- **Negative.** Under-performs benchmark consistently.

Annualise by `IR * sqrt(periods_per_year)` for the canonical
fund-management number; institutional bar is annualised IR > 0.5.

## Common pitfalls

- **Comparing IR across different benchmarks.** A manager's IR vs
  SPY is not comparable to the same manager's IR vs an industry
  ETF — the benchmark choice defines the question.

## References

William Sharpe, "The Sharpe Ratio", *Journal of Portfolio
Management* 1994 (Information Ratio is Sharpe's generalisation
relative to any benchmark, not just risk-free).

## See also

- [Indicator-SharpeRatio](Indicator-SharpeRatio) — vs-risk-free
  baseline.
- [Indicator-Alpha](Indicator-Alpha) — CAPM-alpha companion.
- [Indicator-TreynorRatio](Indicator-TreynorRatio) — beta-adjusted
  analogue.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

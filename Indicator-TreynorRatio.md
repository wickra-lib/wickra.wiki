# Treynor Ratio

> Sharpe-style risk-adjusted return where "risk" is replaced by
> **Beta** — the asset's sensitivity to a benchmark — rather than
> standard deviation. Useful for diversified portfolios where
> idiosyncratic volatility has been mostly diversified away.

## Quick reference

| Item                | Value                                                                 |
|---------------------|-----------------------------------------------------------------------|
| Family              | Risk / Performance                                                    |
| Input type          | `(f64, f64)` — `(asset_return, benchmark_return)` pair per bar        |
| Output type         | `f64`                                                                 |
| Output range        | unbounded; typically `[-0.5, +0.5]` per-period                         |
| Default parameters  | `period`, `risk_free`                                                  |
| Warmup period       | `period`                                                              |
| Interpretation      | Excess return per unit of systematic (beta) risk                      |

## Formula

```
cov_ab = (1/n) * Σ a*b − ā*b̄
var_b  = (1/n) * Σ b² − b̄²
Beta   = cov_ab / var_b                          (0 if var_b == 0)
Treynor = (mean(asset) - risk_free) / Beta       (0 if Beta == 0)
```

See `crates/wickra-core/src/indicators/treynor_ratio.rs`.

## Parameters

| Name        | Type    | Default | Constraint | Description |
|-------------|---------|---------|------------|-------------|
| `period`    | `usize` | none    | `>= 2`     | Rolling window. |
| `risk_free` | `f64`   | none    | finite     | Per-period risk-free rate. |

## Inputs / Outputs

`Indicator<Input = (f64, f64), Output = f64>`. The `update` call
takes `(asset_return, benchmark_return)`. Python: `float | None`
return per `(asset, bench)` pair; Node: `number | null`.

## Warmup

`warmup_period() == period`.

## Edge cases

- **Zero variance in benchmark.** Beta = 0, Treynor = 0.
- **Zero Beta.** Treynor = 0 (asset has no exposure to benchmark).
- **Reset.** Clears the rolling pair window.

## Examples

### Rust

```rust
use wickra::{Indicator, TreynorRatio};
let mut t = TreynorRatio::new(252, 0.0)?;
let v = t.update((0.01, 0.005));   // 1% asset, 0.5% benchmark
```

### Python

```python
import wickra as ta
t = ta.TreynorRatio(252, 0.0)
```

### Node

```javascript
const ta = require('wickra');
const t = new ta.TreynorRatio(252, 0.0);
```

## Interpretation

Treynor is the **systematic-risk-adjusted return**:

- **> 0.5 per period.** Strong excess return per unit of beta.
- **Treynor > Sharpe.** Asset's idiosyncratic vol is large relative
  to its market exposure — diversification would help.
- **Negative Treynor.** Asset underperforms risk-free on a
  beta-adjusted basis.

Used in CAPM-flavoured analysis where you want to know "is this
asset paying me for its market exposure, ignoring noise?".

## Common pitfalls

- **Computing without a meaningful benchmark.** If the benchmark
  isn't actually a market proxy (e.g. you fed in random walk),
  Beta is meaningless and Treynor is noise.

## References

Jack Treynor, "How to Rate Management of Investment Funds",
*Harvard Business Review* 1965.

## See also

- [Indicator-SharpeRatio](Indicator-SharpeRatio) — total-risk
  analogue.
- [Indicator-InformationRatio](Indicator-InformationRatio) —
  active-return-per-tracking-error analogue.
- [Indicator-Alpha](Indicator-Alpha) — CAPM alpha companion.
- [Indicator-Beta](Indicator-Beta) — denominator exposed
  standalone.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

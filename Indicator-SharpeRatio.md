# Sharpe Ratio

> Rolling Sharpe Ratio. Mean excess return (returns minus
> `risk_free` per-period rate) divided by the standard deviation of
> returns, over a trailing window of `period` returns.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Risk / Performance                                               |
| Input type          | `f64` (per-period return)                                        |
| Output type         | `f64`                                                            |
| Output range        | unbounded; typical realistic range `[-3, +3]`                    |
| Default parameters  | `period` and `risk_free` required (no default)                   |
| Warmup period       | `period`                                                         |
| Interpretation      | Risk-adjusted return; > 1 = strong, > 2 = excellent              |

## Formula

```
excess_t = r_t - risk_free
mean_e   = (1/n) * Σ excess          over period
sd_e     = sqrt((1/(n-1)) * Σ (excess_t - mean_e)^2)
Sharpe   = mean_e / sd_e             (0 if sd_e == 0)
```

The output is **per-period** Sharpe — to annualise, multiply by
`sqrt(periods_per_year)` outside the indicator. See
`crates/wickra-core/src/indicators/sharpe_ratio.rs`.

## Parameters

| Name        | Type    | Default | Constraint     | Description |
|-------------|---------|---------|----------------|-------------|
| `period`    | `usize` | none    | `>= 2`         | Rolling window length. |
| `risk_free` | `f64`   | none    | finite         | Per-period risk-free rate (e.g. `0.02 / 252` for 2%/yr daily). |

## Inputs / Outputs

`Indicator<Input = f64, Output = f64>`. Python: `float | None`;
Node: `number | null`.

## Warmup

`warmup_period() == period`.

## Edge cases

- **Zero stddev (constant returns).** Indicator returns `0.0`
  rather than diverging.
- **Reset.** Clears the rolling window and running sums.

## Examples

### Rust

```rust
use wickra::{Indicator, SharpeRatio};
let mut sr = SharpeRatio::new(252, 0.0)?;
```

### Python

```python
import wickra as ta
sr = ta.SharpeRatio(252, 0.0)
```

### Node

```javascript
const ta = require('wickra');
const sr = new ta.SharpeRatio(252, 0.0);
```

## Interpretation

Sharpe is the **risk-adjusted return** benchmark:

- **> 2.0.** Excellent strategy / very high risk-adjusted return.
- **1.0 - 2.0.** Strong; institutional-quality.
- **0.0 - 1.0.** Modest; market-like.
- **< 0.0.** Strategy is losing money on a risk-adjusted basis.

The above thresholds assume **annualised** Sharpe. Per-period
Sharpe (what the indicator emits) is smaller — multiply by
`sqrt(periods_per_year)` first.

## Common pitfalls

- **Treating per-period Sharpe as annualised.** Wickra emits
  per-period; annualise outside.
- **Sharpe over small windows.** With `period = 20`, Sharpe is
  noisy and not statistically meaningful. Use `period >= 100`.
- **Negative-skew strategies look great on Sharpe.** Sharpe
  punishes volatility symmetrically; tail-loss strategies (selling
  options) appear high-Sharpe right up until they blow up.

## References

William Sharpe, "The Sharpe Ratio", *Journal of Portfolio
Management* 1994.

## See also

- [Indicator-SortinoRatio](Indicator-SortinoRatio) —
  downside-deviation analogue.
- [Indicator-CalmarRatio](Indicator-CalmarRatio) —
  drawdown-based analogue.
- [Indicator-OmegaRatio](Indicator-OmegaRatio) — gain-to-loss
  ratio.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

# Sortino Ratio

> Sharpe-style risk-adjusted return that punishes only **downside**
> deviation. Mean excess return divided by the standard deviation
> of returns below the Minimum Acceptable Return (MAR) — typically
> zero.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Risk / Performance                                               |
| Input type          | `f64`                                                            |
| Output type         | `f64`                                                            |
| Output range        | unbounded; typically `[-3, +5]`                                  |
| Default parameters  | `period` and `mar` required                                      |
| Warmup period       | `period`                                                         |
| Interpretation      | Downside-risk-adjusted return; > 1 strong, > 2 excellent         |

## Formula

```
mean_excess = mean(r_t - mar)                          over period
downside_t  = max(mar - r_t, 0)                        only negative excess counts
downside_dev = sqrt(mean(downside_t^2))
Sortino = mean_excess / downside_dev                   (0 if denom is 0)
```

Identical to Sharpe except the denominator uses the
square-root of mean squared *downside* deviations. See
`crates/wickra-core/src/indicators/sortino_ratio.rs`.

## Parameters

| Name     | Type    | Default | Constraint | Description |
|----------|---------|---------|------------|-------------|
| `period` | `usize` | none    | `>= 2`     | Rolling window. |
| `mar`    | `f64`   | none    | finite     | Minimum Acceptable Return (per-period). 0.0 is typical. |

## Inputs / Outputs

`Indicator<Input = f64, Output = f64>`. Python: `float | None`;
Node: `number | null`.

## Warmup

`warmup_period() == period`.

## Edge cases

- **Zero downside deviation** (all returns ≥ MAR). Indicator
  returns `0.0` rather than diverging.
- **Reset.** Clears window and running sums.

## Examples

### Rust

```rust
use wickra::{Indicator, SortinoRatio};
let mut so = SortinoRatio::new(252, 0.0)?;
```

### Python

```python
import wickra as ta
so = ta.SortinoRatio(252, 0.0)
```

### Node

```javascript
const ta = require('wickra');
const so = new ta.SortinoRatio(252, 0.0);
```

## Interpretation

Sortino is **Sharpe but fairer to upside-skew**:

- Strategies that occasionally have huge winning bars (lottery-like
  upside) get punished by Sharpe but **rewarded** by Sortino —
  because Sortino doesn't count upside volatility as risk.
- Strategies with frequent small losses get punished by both.
- > 1 = strong, > 2 = excellent — same thresholds as Sharpe but
  expect Sortino numbers to be 1.2-1.5× Sharpe on the same
  strategy.

Annualise by multiplying by `sqrt(periods_per_year)` outside the
indicator.

## Common pitfalls

- **Setting `mar > 0` arbitrarily.** Most academic literature uses
  `mar = 0` (downside = "any loss"). Setting `mar = risk_free`
  gives a Sortino-vs-risk-free which is one common alternative.

## References

Frank Sortino, "The Sortino Ratio", *Journal of Portfolio
Management* 1994.

## See also

- [Indicator-SharpeRatio](Indicator-SharpeRatio) — symmetric
  baseline.
- [Indicator-CalmarRatio](Indicator-CalmarRatio) —
  drawdown-based analogue.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

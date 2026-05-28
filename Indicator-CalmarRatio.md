# Calmar Ratio

> Mean per-period return divided by the maximum drawdown of the
> equity curve over the trailing `period`-bar window. Risk-adjusted
> return where "risk" is the worst drawdown rather than volatility.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Risk / Performance                                               |
| Input type          | `f64` (per-period return)                                        |
| Output type         | `f64`                                                            |
| Output range        | unbounded; typical `[-3, +5]` per-period                          |
| Default parameters  | `period` required                                                |
| Warmup period       | `period`                                                         |
| Interpretation      | Return per unit of worst-case loss; > 1 strong                   |

## Formula

```
build equity curve from returns over the window
mdd = max peak-to-trough drawdown of that equity curve
Calmar = mean(returns) / mdd      (0 if mdd == 0)
```

See `crates/wickra-core/src/indicators/calmar_ratio.rs`.

## Parameters

| Name     | Type    | Default | Constraint | Description |
|----------|---------|---------|------------|-------------|
| `period` | `usize` | none    | `>= 2`     | Rolling window length. |

## Inputs / Outputs

`Indicator<Input = f64, Output = f64>`. Python: `float | None`;
Node: `number | null`.

## Warmup

`warmup_period() == period`.

## Edge cases

- **Zero drawdown** (monotonically rising equity within window).
  Calmar returns 0 by convention.
- **Reset.** Clears window.

## Examples

### Rust

```rust
use wickra::{CalmarRatio, Indicator};
let mut cr = CalmarRatio::new(252)?;
```

### Python

```python
import wickra as ta
cr = ta.CalmarRatio(252)
```

### Node

```javascript
const ta = require('wickra');
const cr = new ta.CalmarRatio(252);
```

## Interpretation

Calmar answers the question: **for every unit of worst-case
drawdown I tolerate, how much return do I get?**

- **> 1.** Returns exceed the worst drawdown — strong risk-adjusted
  performance.
- **0.5 - 1.0.** Acceptable.
- **< 0.5.** Drawdowns dominate returns — strategy may not be worth
  the pain.

Often preferred over Sharpe for trend-following strategies, where
the return distribution has fat tails that Sharpe's symmetric
treatment misrepresents.

## Common pitfalls

- **Reading per-period Calmar as annualised.** Annualise by
  multiplying numerator (mean return) by `periods_per_year`.

## References

Terry Young, "Calmar Ratio: A Smoother Tool", *Futures Magazine* 1991.

## See also

- [Indicator-MaxDrawdown](Indicator-MaxDrawdown) — the denominator
  exposed standalone.
- [Indicator-SharpeRatio](Indicator-SharpeRatio) —
  volatility-based analogue.
- [Indicator-SortinoRatio](Indicator-SortinoRatio) —
  downside-volatility analogue.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

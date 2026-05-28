# Profit Factor

> Sum of positive returns divided by absolute sum of negative
> returns over a rolling window. > 1 = strategy is profitable;
> standard backtesting metric.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Risk / Performance                                               |
| Input type          | `f64` (per-period return or per-trade P&L)                       |
| Output type         | `f64`                                                            |
| Output range        | `[0, +∞)`; `+∞` if no losses                                      |
| Default parameters  | `period`                                                         |
| Warmup period       | `period`                                                         |
| Interpretation      | Gross-gains / gross-losses ratio; > 1 = profitable               |

## Formula

```
gains  = Σ max(r_t, 0)         over period
losses = Σ max(-r_t, 0)        over period       (absolute value of losses)
ProfitFactor = gains / losses                    (+∞ if losses == 0 and gains > 0)
```

See `crates/wickra-core/src/indicators/profit_factor.rs`.

## Parameters

| Name     | Type    | Default | Constraint | Description |
|----------|---------|---------|------------|-------------|
| `period` | `usize` | none    | `> 0`      | Rolling window. |

## Inputs / Outputs

`Indicator<Input = f64, Output = f64>`. Python: `float | None`;
Node: `number | null`.

## Warmup

`warmup_period() == period`.

## Edge cases

- **No losses.** `+∞` output if any gains exist; 0 if all returns
  are 0.
- **No gains.** Output = 0 if any losses exist.
- **Reset.** Clears window.

## Examples

### Rust

```rust
use wickra::{Indicator, ProfitFactor};
let mut pf = ProfitFactor::new(100)?;
```

### Python

```python
import wickra as ta
pf = ta.ProfitFactor(100)
```

### Node

```javascript
const ta = require('wickra');
const pf = new ta.ProfitFactor(100);
```

## Interpretation

Profit Factor is the **classical trade-strategy benchmark**:

- **> 2.** Solid strategy; gains are double the losses.
- **1.5 - 2.0.** Tradable.
- **1.0 - 1.5.** Marginal; may not survive transaction costs.
- **< 1.0.** Losing strategy.

Most reliable when computed on **per-trade P&L** rather than
per-period returns — that's the textbook definition. Per-period
returns work too but reflect a slightly different "what fraction
of bars were up vs down" interpretation.

## Common pitfalls

- **Per-bar PF vs per-trade PF.** Backtesting tools usually quote
  per-trade; Wickra accepts either since it doesn't distinguish.
  Document which you're feeding.

## References

Standard mechanical-trading metric since the late 1980s; see e.g.
Larry Williams, *Long-Term Secrets to Short-Term Trading* (1999).

## See also

- [Indicator-OmegaRatio](Indicator-OmegaRatio) — same ratio against
  a non-zero threshold.
- [Indicator-GainLossRatio](Indicator-GainLossRatio) — average-gain
  vs average-loss (rather than sum vs sum).
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

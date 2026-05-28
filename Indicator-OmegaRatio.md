# Omega Ratio

> Gain-to-loss ratio above / below a threshold. Sum of returns
> exceeding the threshold divided by sum of shortfalls below. By
> construction Omega ≥ 0; > 1 means gains dominate losses.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Risk / Performance                                               |
| Input type          | `f64`                                                            |
| Output type         | `f64`                                                            |
| Output range        | `[0, +∞)`; `+∞` if no losses                                      |
| Default parameters  | `period`, `threshold` required                                   |
| Warmup period       | `period`                                                         |
| Interpretation      | > 1 = gains dominate; 1 = balanced; < 1 = losses dominate        |

## Formula

```
gains  = Σ max(r_t - threshold, 0)   over period
losses = Σ max(threshold - r_t, 0)   over period
Omega  = gains / losses              (0 if both 0; +∞ if losses == 0 and gains > 0)
```

See `crates/wickra-core/src/indicators/omega_ratio.rs`.

## Parameters

| Name        | Type    | Default | Constraint | Description |
|-------------|---------|---------|------------|-------------|
| `period`    | `usize` | none    | `> 0`      | Rolling window. |
| `threshold` | `f64`   | none    | finite     | Per-period target return. 0.0 is most common. |

## Inputs / Outputs

`Indicator<Input = f64, Output = f64>`. Python: `float | None`;
Node: `number | null`. Note `+∞` outputs are possible when no
losses exist in the window — handle in downstream code.

## Warmup

`warmup_period() == period`.

## Edge cases

- **No losses.** Indicator returns `f64::INFINITY` if any gains
  exist; `0` if all returns equal threshold.
- **All zero.** Returns 0 by convention.
- **Reset.** Clears window.

## Examples

### Rust

```rust
use wickra::{Indicator, OmegaRatio};
let mut o = OmegaRatio::new(252, 0.0)?;
```

### Python

```python
import wickra as ta
o = ta.OmegaRatio(252, 0.0)
```

### Node

```javascript
const ta = require('wickra');
const o = new ta.OmegaRatio(252, 0.0);
```

## Interpretation

Omega keeps the **full shape of the loss tail** unlike Sharpe
(which collapses everything into stddev):

- **> 2.** Gains are twice the losses — strong.
- **1 - 2.** Mildly profitable.
- **< 1.** Losses dominate.

Particularly useful for evaluating strategies with non-normal
return distributions (option-selling, tail-risk strategies).

## Common pitfalls

- **`+∞` output.** Possible if no return in the window is below
  threshold. Treat as "win-only window so far" rather than a
  data error.

## References

Con Keating, William F. Shadwick, "An Introduction to Omega",
*The Finance Development Centre* 2002.

## See also

- [Indicator-SharpeRatio](Indicator-SharpeRatio) — symmetric
  volatility analogue.
- [Indicator-SortinoRatio](Indicator-SortinoRatio) — downside
  analogue.
- [Indicator-ProfitFactor](Indicator-ProfitFactor) — gains/losses
  ratio for trades rather than per-period returns.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

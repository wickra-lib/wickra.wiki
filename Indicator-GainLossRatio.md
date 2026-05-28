# Gain / Loss Ratio

> Average winning return divided by average losing return (in
> absolute value) over a rolling window. Sister metric of
> [Indicator-ProfitFactor](Indicator-ProfitFactor) — Gain/Loss
> Ratio uses *averages*, Profit Factor uses *sums*.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Risk / Performance                                               |
| Input type          | `f64` (per-period return or per-trade P&L)                       |
| Output type         | `f64`                                                            |
| Output range        | `[0, +∞)`; `+∞` if no losses                                      |
| Default parameters  | `period`                                                         |
| Warmup period       | `period`                                                         |
| Interpretation      | Avg-win / avg-loss; > 2 = strong even with 50% win rate          |

## Formula

```
wins   = returns where r > 0   in the window
losses = returns where r < 0   in the window
avg_win  = mean(wins)
avg_loss = mean(|losses|)
GL = avg_win / avg_loss        (+∞ if avg_loss == 0 and avg_win > 0)
```

See `crates/wickra-core/src/indicators/gain_loss_ratio.rs`.

## Parameters

| Name     | Type    | Default | Constraint | Description |
|----------|---------|---------|------------|-------------|
| `period` | `usize` | none    | `> 0`      | Rolling window. |

## Inputs / Outputs

`Indicator<Input = f64, Output = f64>`.

## Warmup

`warmup_period() == period`.

## Edge cases

- **No losing bars.** `+∞` output if any winning bar; 0 if all
  zeros.
- **No winning bars.** Output = 0.
- **Reset.** Clears window.

## Examples

### Rust

```rust
use wickra::{GainLossRatio, Indicator};
let mut gl = GainLossRatio::new(100)?;
```

### Python

```python
import wickra as ta
gl = ta.GainLossRatio(100)
```

### Node

```javascript
const ta = require('wickra');
const gl = new ta.GainLossRatio(100);
```

## Interpretation

Gain/Loss tells you the **typical win vs typical loss**:

- **> 2.** Average winner is at least twice the average loser —
  a 50% win rate becomes very profitable.
- **1 - 2.** Tradable with a good win rate.
- **< 1.** Wins are smaller than losses — needs > 50% win rate
  to be profitable.

Pair with win-rate to get a complete picture: GL = 1 with win-rate
60% is profitable; GL = 3 with win-rate 30% is profitable. GL = 1
with win-rate 50% is break-even.

## Common pitfalls

- **Confusing with ProfitFactor.** PF = sum/sum, GL = mean/mean.
  They differ when you have many small wins vs few big ones (GL
  punishes small wins more).

## References

Standard trade-statistics output of every backtester since
TradeStation EasyLanguage (early 1990s).

## See also

- [Indicator-ProfitFactor](Indicator-ProfitFactor) — sum-based
  analogue.
- [Indicator-OmegaRatio](Indicator-OmegaRatio) — threshold-based
  gain/loss ratio.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

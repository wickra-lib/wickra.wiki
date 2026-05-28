# Kelly Criterion

> Optimal-bet-size fraction over the trailing window. Combines the
> win rate and average gain/loss into the Kelly formula
> `K = (W * R - (1-W)) / R` where `W` = win rate, `R` =
> avg-win / avg-loss. Output capped to `[0, 1]`.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Risk / Performance                                               |
| Input type          | `f64` (per-trade or per-period return)                           |
| Output type         | `f64` (Kelly fraction in `[0, 1]`)                                |
| Output range        | `[0, 1]` (negative-Kelly clamped to 0)                            |
| Default parameters  | `period`                                                          |
| Warmup period       | `period`                                                          |
| Interpretation      | Optimal fraction of capital to risk on each bet                  |

## Formula

```
W = (# winning bars) / period
loss_ratio = mean(|losses|) / mean(wins)         (call this 1/R)

Kelly = (W - (1 - W) * loss_ratio)               -- simplified Kelly for bet-fractional outcomes
Kelly = max(0, min(1, Kelly))                    -- clamp
```

See `crates/wickra-core/src/indicators/kelly_criterion.rs`.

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

- **No losses.** Kelly = 1.0 (bet full capital — full-Kelly).
- **No wins.** Kelly = 0 (don't bet).
- **Negative-Kelly.** Clamped to 0; the criterion says "don't bet".
- **Reset.** Clears window.

## Examples

### Rust

```rust
use wickra::{Indicator, KellyCriterion};
let mut k = KellyCriterion::new(100)?;
```

### Python

```python
import wickra as ta
k = ta.KellyCriterion(100)
```

### Node

```javascript
const ta = require('wickra');
const k = new ta.KellyCriterion(100);
```

## Interpretation

Kelly gives the **optimal fraction** to risk:

- **K = 0.10.** Risk 10% of capital per bet.
- **K = 0.50.** Risk 50% — typical for a strong edge.
- **K = 1.0.** "Full Kelly" — bet everything; in practice never
  recommended due to estimation noise.

Most practitioners use **fractional Kelly** (multiplier of 0.25
or 0.5) to compensate for the fact that real-world `W` and `R`
are noisy estimates of the true distribution. A 1.0 Kelly bet
sized off a noisy estimate has high risk of ruin.

## Common pitfalls

- **Trading full Kelly directly.** Estimation error makes
  full-Kelly almost always too aggressive. Half-Kelly is industry-
  standard.
- **Treating Kelly as a strategy-quality metric.** It's a
  *sizing* metric. A strategy with Kelly = 0.05 can still be very
  profitable when run many times at small size.

## References

J. L. Kelly Jr., "A New Interpretation of Information Rate",
*Bell System Technical Journal* 1956.

## See also

- [Indicator-SharpeRatio](Indicator-SharpeRatio) — strategy-quality
  baseline.
- [Indicator-GainLossRatio](Indicator-GainLossRatio) — `R` component
  of the Kelly formula.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

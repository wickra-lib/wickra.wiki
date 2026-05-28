# Recovery Factor

> Net return divided by the maximum drawdown of the equity series
> seen so far. Streaming metric — does not have a fixed window;
> tracks first input as the seed and updates with every new equity
> sample.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Risk / Performance                                               |
| Input type          | `f64` (equity level — not return!)                               |
| Output type         | `f64`                                                            |
| Output range        | unbounded; > 1 = recovered to net-positive                       |
| Default parameters  | none                                                              |
| Warmup period       | `1`                                                              |
| Interpretation      | Net return per unit of worst drawdown experienced                |

## Formula

```
on first input v:  first = peak = v;  max_dd = 0
on each subsequent input v:
    peak = max(peak, v)
    dd   = (peak - v) / peak    if peak > 0 else 0
    max_dd = max(max_dd, dd)
    last = v

RecoveryFactor = (last / first - 1) / max_dd     (0 if max_dd == 0)
```

Unlike Sharpe / Calmar / etc., RecoveryFactor takes **equity
levels** as input, not returns. See
`crates/wickra-core/src/indicators/recovery_factor.rs`.

## Parameters

None.

## Inputs / Outputs

`Indicator<Input = f64, Output = f64>`. Python: `float | None`;
Node: `number | null`.

## Warmup

`warmup_period() == 1`. The first input seeds the indicator.

## Edge cases

- **No drawdown.** RecoveryFactor = 0 by convention.
- **All-negative inputs.** Peak stays at the first input; outputs
  remain non-sensical (don't feed negative equity).
- **Reset.** Clears seed / peak / drawdown.
- **NaN inputs.** Carry previous value (don't advance peak or dd).

## Examples

### Rust

```rust
use wickra::{Indicator, RecoveryFactor};
let mut rf = RecoveryFactor::new();
// Feed equity values, not returns
for eq in [1.00, 1.05, 1.10, 1.02, 0.95, 1.08, 1.15] {
    rf.update(eq);
}
println!("recovery factor: {:?}", rf.value());
```

### Python

```python
import wickra as ta
rf = ta.RecoveryFactor()
```

### Node

```javascript
const ta = require('wickra');
const rf = new ta.RecoveryFactor();
```

## Interpretation

Recovery Factor answers "did I make back **what I lost**?":

- **RF > 1.** Net return exceeds the worst drawdown — strategy
  recovered the drawdown and then some.
- **RF = 1.** Net return equals the worst drawdown — break-even on
  drawdown-adjusted terms.
- **RF < 1.** Net return is less than the worst drawdown — even if
  net-positive, drawdown size is larger than net profit.

The fundamental "is the drawdown worth it?" check.

## Common pitfalls

- **Feeding returns instead of equity levels.** RecoveryFactor
  expects equity (running NAV). If you feed period returns,
  outputs are meaningless.
- **Stateless interpretation.** RecoveryFactor is monotonically
  history-tracking — it does not roll forward. The value at bar t
  reflects the entire history since the last `reset()`.

## References

Standard equity-curve metric. Documented in Pardo's
*Evaluation and Optimization of Trading Strategies* (2008).

## See also

- [Indicator-MaxDrawdown](Indicator-MaxDrawdown) — denominator,
  exposed standalone but for returns-input not equity-input.
- [Indicator-CalmarRatio](Indicator-CalmarRatio) — similar
  ratio over a rolling window.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

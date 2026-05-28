# Max Drawdown

> Rolling maximum drawdown of the equity curve constructed from the
> per-period returns over the last `period` bars. Always non-negative
> (`0` = no drawdown; `0.20` = 20% drawdown).

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Risk / Performance                                               |
| Input type          | `f64` (per-period return)                                        |
| Output type         | `f64` (drawdown magnitude in [0, ∞))                              |
| Output range        | `[0, +∞)`; practically `[0, 1]` if returns are fractional        |
| Default parameters  | `period`                                                         |
| Warmup period       | `period`                                                         |
| Interpretation      | Peak-to-trough loss over the rolling window                       |

## Formula

```
build equity curve from compounded returns over the window:
   equity_0 = 1
   equity_t = equity_{t-1} * (1 + return_t)

peak = max(equity)
trough = min(equity after the peak)
MDD = (peak - trough) / peak       (0 if peak <= 0)
```

The drawdown is the worst peak-to-trough percentage decline within
the window — not a percentage of the *latest* equity, but of the
peak reached. See `crates/wickra-core/src/indicators/max_drawdown.rs`.

## Parameters

| Name     | Type    | Default | Constraint | Description |
|----------|---------|---------|------------|-------------|
| `period` | `usize` | none    | `> 0`      | Rolling window length. |

## Inputs / Outputs

`Indicator<Input = f64, Output = f64>`. Python: `float | None`;
Node: `number | null`.

## Warmup

`warmup_period() == period`.

## Edge cases

- **Monotonic uptrend.** MDD = 0.
- **Window starts with the worst drawdown.** Captured as soon as
  the trough is in the rolling window; falls off the back as the
  window slides past.
- **Reset.** Clears the window.

## Examples

### Rust

```rust
use wickra::{Indicator, MaxDrawdown};
let mut mdd = MaxDrawdown::new(252)?;
```

### Python

```python
import wickra as ta
mdd = ta.MaxDrawdown(252)
```

### Node

```javascript
const ta = require('wickra');
const mdd = new ta.MaxDrawdown(252);
```

## Interpretation

Max Drawdown is the **worst-case downside** within the rolling
window:

- **0.10 = 10% drawdown.** Likely tolerable for most strategies.
- **0.20 = 20%.** Painful; many retail traders stop here.
- **0.50+.** Severe; usually triggers institutional risk-management
  intervention.

Pair with [Indicator-DrawdownDuration](Indicator-DrawdownDuration)
to measure both *how deep* and *how long* drawdowns are.

## Common pitfalls

- **Comparing MDD across rolling windows of different lengths.**
  Larger window = more chances to capture a deeper drawdown.
- **Confusing rolling MDD with all-time MDD.** Rolling MDD falls
  off as the worst trough slides out of the window; all-time MDD
  never decreases.

## References

The concept dates to the 1960s. The bounded-window version exposed
here is a Wickra streaming-first reformulation.

## See also

- [Indicator-AverageDrawdown](Indicator-AverageDrawdown) — typical
  drawdown depth rather than worst.
- [Indicator-DrawdownDuration](Indicator-DrawdownDuration) —
  time-under-water companion.
- [Indicator-PainIndex](Indicator-PainIndex) — integrated
  drawdown-area measure.
- [Indicator-CalmarRatio](Indicator-CalmarRatio) — return/MDD.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

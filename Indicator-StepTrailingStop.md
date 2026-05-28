# Step Trailing Stop

> Trailing stop that advances in fixed-size price steps. The stop
> moves up by `step_size` each time the peak input has moved up by
> at least `step_size` from the previous step level — never
> continuously, always in discrete jumps.

## Quick reference

| Item                | Value                                                                |
|---------------------|----------------------------------------------------------------------|
| Family              | Trailing Stops                                                       |
| Input type          | `f64` (typically the close)                                          |
| Output type         | `f64` — the active step-stop level                                   |
| Output range        | unbounded; tracks the input price scale                              |
| Default parameters  | `step_size = 1.0`                                                    |
| Warmup period       | `1`                                                                  |
| Interpretation      | Discrete-step trailing stop; ignores sub-step noise                  |

## Formula

```
on each input x:
  peak = max(peak, x)
  while peak - stop >= 2 * step_size:
      stop += step_size
  emit stop
```

`stop` is initialised on the first input as `x - step_size` so the
first stop sits one step below the seed. Each time the peak has
walked up by at least two full step sizes from the stop, the stop
jumps up by one step. See
`crates/wickra-core/src/indicators/step_trailing_stop.rs`.

## Parameters

| Name        | Type  | Default | Constraint        | Description |
|-------------|-------|---------|-------------------|-------------|
| `step_size` | `f64` | `1.0`   | finite, `> 0`     | Absolute price step the stop advances by. |

`StepTrailingStop::classic()` constructs the 1.0 default.

## Inputs / Outputs

`Indicator<Input = f64, Output = f64>`. Python: `float | None`; Node:
`number | null`.

## Warmup

`warmup_period() == 1`.

## Edge cases

- **Sub-step pullbacks.** Once a step is taken, a pullback smaller
  than `step_size` does not move the stop down.
- **Large jump.** A peak that jumps up by 5× `step_size` advances
  the stop by 4 steps in a single bar (the loop runs until the
  invariant `peak - stop < 2 * step_size` holds).
- **Reset.** Clears the peak and stop.
- **NaN / infinity.** Silently dropped.

## Examples

### Rust

```rust
use wickra::{Indicator, StepTrailingStop};
let mut ts = StepTrailingStop::new(1.0)?;
let prices = [100.0, 102.0, 103.5, 105.0, 104.5, 106.0, 105.5];
for p in prices {
    println!("price={}  stop={}", p, ts.update(p).unwrap());
}
```

### Python

```python
import wickra as ta
ts = ta.StepTrailingStop(1.0)
```

### Node

```javascript
const ta = require('wickra');
const ts = new ta.StepTrailingStop(1.0);
```

## Interpretation

Step trailing stop is the **noise-filter alternative** to a
continuous trailer:

- **Discrete jumps** make the stop behave more like a manual trader's
  mental model ("I'll move my stop up by \$1 every time the stock is
  \$2 above it").
- **Ignores intra-step wobble**, so you don't get whipsawed by ticks
  that briefly touch a continuously-trailing stop.
- **Trade-off:** the stop can lag a fast move by up to one full step,
  giving back more profit than an ATR-based trailer would.

Choose `step_size` to be a few times the typical bar range — too
small and it behaves like a continuous trailer; too large and the
stop barely moves.

## Common pitfalls

- **`step_size = 0`.** Returns `Error::InvalidPeriod`; not allowed.
- **Currency-relative `step_size` on cross-asset strategies.** A
  `step_size = 1.0` is huge on EUR/USD (4 pips) and tiny on BTC ($1
  out of $70k). Normalise per asset.

## References

Fixed-step trailing stops are folk-knowledge floor-trader practice;
the recursive "while peak − stop ≥ 2·step" form is the textbook
"chair-stop" rule in Larry Williams' early-1980s trading manuals.

## See also

- [Indicator-PercentageTrailingStop](Indicator-PercentageTrailingStop)
  — percentage-distance analogue.
- [Indicator-RenkoTrailingStop](Indicator-RenkoTrailingStop) —
  block-confirmation analogue with reversal-block tolerance.
- [Indicator-AtrTrailingStop](Indicator-AtrTrailingStop) —
  volatility-adaptive analogue.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

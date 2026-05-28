# Drawdown Duration

> Counts how many consecutive bars the equity curve has been
> below its all-time peak (within the running equity). Time-under-
> water complement of [Indicator-MaxDrawdown](Indicator-MaxDrawdown).

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Risk / Performance                                               |
| Input type          | `f64` (per-period return)                                        |
| Output type         | `u32` (bars under water)                                          |
| Output range        | `[0, +∞)` in u32                                                  |
| Default parameters  | none                                                              |
| Warmup period       | `1`                                                              |
| Interpretation      | Time spent in drawdown; resets to 0 on a new all-time-peak       |

## Formula

```
equity_0 = 1
equity_t = equity_{t-1} * (1 + return_t)
peak     = max(equity so far)
duration = duration_{t-1} + 1 if equity_t < peak else 0
```

The duration counter resets to `0` on every new equity high (peak
update). See `crates/wickra-core/src/indicators/drawdown_duration.rs`.

## Parameters

None.

## Inputs / Outputs

`Indicator<Input = f64, Output = u32>` (note `u32` not `f64`!).
Python: `int | None`; Node: `number | null`.

## Warmup

`warmup_period() == 1`. Emits 0 on the very first bar.

## Edge cases

- **At all-time high.** Duration = 0.
- **Reset.** Clears the equity and peak; next bar starts fresh.

## Examples

### Rust

```rust
use wickra::{DrawdownDuration, Indicator};
let mut dd = DrawdownDuration::new();
```

### Python

```python
import wickra as ta
dd = ta.DrawdownDuration()
```

### Node

```javascript
const ta = require('wickra');
const dd = new ta.DrawdownDuration();
```

## Interpretation

Time-under-water is the **psychological** dimension of drawdown:

- A 20% MDD that lasts 3 days is bearable.
- A 5% MDD that lasts 12 months is excruciating.

Use DrawdownDuration alongside MaxDrawdown — strategies with low
MDD *and* low typical Duration are the rare gems; usually you
trade one against the other.

## Common pitfalls

- **u32 output type.** Don't try to multiply by f64 without an
  explicit `f64::from(d)` conversion in Rust.

## References

Standard equity-curve-analysis metric in portfolio management;
quantified e.g. in Markowitz's *Portfolio Selection* (1959).

## See also

- [Indicator-MaxDrawdown](Indicator-MaxDrawdown) — drawdown
  *depth* sibling.
- [Indicator-AverageDrawdown](Indicator-AverageDrawdown) — typical
  drawdown depth.
- [Indicator-PainIndex](Indicator-PainIndex) — integrated
  depth-times-time.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

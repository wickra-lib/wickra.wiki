# Average Drawdown

> Mean drawdown over the rolling window — the typical drawdown
> depth rather than the worst. Complements
> [Indicator-MaxDrawdown](Indicator-MaxDrawdown): MDD answers "how
> bad does it get?", AvgDD answers "how bad is it usually?".

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Risk / Performance                                               |
| Input type          | `f64` (per-period return)                                        |
| Output type         | `f64`                                                            |
| Output range        | `[0, +∞)`; practically `[0, 1]`                                  |
| Default parameters  | `period`                                                         |
| Warmup period       | `period`                                                         |
| Interpretation      | Mean drawdown per bar; cleaner risk metric than MDD              |

## Formula

```
build equity over window; for each bar t inside window:
    dd_t = (max(equity over [0, t]) - equity_t) / max(equity over [0, t])
AvgDD = mean(dd_t)
```

See `crates/wickra-core/src/indicators/average_drawdown.rs`.

## Parameters

| Name     | Type    | Default | Constraint | Description |
|----------|---------|---------|------------|-------------|
| `period` | `usize` | none    | `> 0`      | Rolling window. |

## Inputs / Outputs

`Indicator<Input = f64, Output = f64>`.

## Warmup

`warmup_period() == period`.

## Edge cases

- **Monotonic equity.** AvgDD = 0.
- **Reset.** Clears window.

## Examples

### Rust

```rust
use wickra::{AverageDrawdown, Indicator};
let mut a = AverageDrawdown::new(252)?;
```

### Python

```python
import wickra as ta
a = ta.AverageDrawdown(252)
```

### Node

```javascript
const ta = require('wickra');
const a = new ta.AverageDrawdown(252);
```

## Interpretation

AvgDD smooths over the single worst-case to give a sense of
*persistent* discomfort:

- **AvgDD ≈ MDD.** Strategy lives in a sustained drawdown — bad
  shape.
- **AvgDD << MDD.** Strategy has one bad episode but mostly OK —
  better shape.

Useful for sizing risk: AvgDD is the drawdown you should expect
typical, not worst-case.

## Common pitfalls

- **Treating AvgDD as a substitute for MDD.** Both are needed — a
  low AvgDD with a high MDD still means catastrophic outlier risk.

## References

Standard portfolio-analytics measure. Documented in
*Risk Quantitative Investment Solutions* by Riccardo Rebonato (2010).

## See also

- [Indicator-MaxDrawdown](Indicator-MaxDrawdown) — worst-case
  sibling.
- [Indicator-PainIndex](Indicator-PainIndex) — area-under-drawdown
  integral.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

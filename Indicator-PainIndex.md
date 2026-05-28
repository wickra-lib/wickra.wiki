# Pain Index

> Average drawdown over a rolling window — same construction as
> [Indicator-AverageDrawdown](Indicator-AverageDrawdown) but
> framed as the textbook "Pain Index" metric (Becker, 1996). Often
> used as the denominator of the Pain Ratio.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Risk / Performance                                               |
| Input type          | `f64` (per-period return)                                        |
| Output type         | `f64`                                                            |
| Output range        | `[0, +∞)`                                                        |
| Default parameters  | `period`                                                         |
| Warmup period       | `period`                                                         |
| Interpretation      | Integrated depth-of-drawdown over time; lower = less "pain"      |

## Formula

```
build equity curve over the window
dd_t = (max(equity up to t) - equity_t) / max(equity up to t)
Pain = (1 / period) * Σ dd_t
```

See `crates/wickra-core/src/indicators/pain_index.rs`.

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

- **No drawdowns in window.** PainIndex = 0.
- **Reset.** Clears window.

## Examples

### Rust

```rust
use wickra::{Indicator, PainIndex};
let mut p = PainIndex::new(252)?;
```

### Python

```python
import wickra as ta
p = ta.PainIndex(252)
```

### Node

```javascript
const ta = require('wickra');
const p = new ta.PainIndex(252);
```

## Interpretation

Pain Index captures the **integrated cost** of being in drawdown:

- A 10% drawdown for 100 bars contributes the same Pain as a 50%
  drawdown for 20 bars — duration-weighted.
- Useful for ranking strategies that have similar MDD but very
  different drawdown timings.

Often used as denominator of `Pain Ratio = mean(return) / Pain Index`
— analogue of Calmar but using integrated rather than worst-case
drawdown.

## Common pitfalls

- **Same numerical answer as AverageDrawdown.** That's by design;
  the difference is naming + intended downstream use. Wickra
  exposes both for readability.

## References

Thomas Becker, "Pain Ratio: An Equity-Curve Measure of Investment
Risk", *Journal of Investment Consulting* 1996.

## See also

- [Indicator-AverageDrawdown](Indicator-AverageDrawdown) —
  same metric, different name.
- [Indicator-MaxDrawdown](Indicator-MaxDrawdown) — worst-case
  sibling.
- [Indicator-CalmarRatio](Indicator-CalmarRatio) — return/MDD
  ratio (Pain Ratio analogue).
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

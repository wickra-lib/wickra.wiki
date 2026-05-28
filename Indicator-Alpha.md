# Alpha (Jensen)

> CAPM Jensen's alpha: realised excess return minus the
> Beta-implied expected excess return. Positive alpha = the asset
> earned more than CAPM would predict for its risk level.

## Quick reference

| Item                | Value                                                                 |
|---------------------|-----------------------------------------------------------------------|
| Family              | Risk / Performance                                                    |
| Input type          | `(f64, f64)` — `(asset_return, benchmark_return)` pair per bar        |
| Output type         | `f64`                                                                 |
| Output range        | unbounded; per-period typically `[-0.05, +0.05]`                       |
| Default parameters  | `period`, `risk_free`                                                  |
| Warmup period       | `period`                                                              |
| Interpretation      | Excess return above CAPM-predicted; positive = "alpha generation"     |

## Formula

```
cov_ab = (1/n) * Σ a*b − ā*b̄
var_b  = (1/n) * Σ b² − b̄²
Beta   = cov_ab / var_b                          (0 if var_b == 0)
Alpha  = mean(asset) - risk_free - Beta * (mean(benchmark) - risk_free)
```

See `crates/wickra-core/src/indicators/alpha.rs`.

## Parameters

| Name        | Type    | Default | Constraint | Description |
|-------------|---------|---------|------------|-------------|
| `period`    | `usize` | none    | `>= 2`     | Rolling window. |
| `risk_free` | `f64`   | none    | finite     | Per-period risk-free rate. |

## Inputs / Outputs

`Indicator<Input = (f64, f64), Output = f64>`. Python:
`float | None`; Node: `number | null`.

## Warmup

`warmup_period() == period`.

## Edge cases

- **Zero variance in benchmark.** Beta is 0, Alpha collapses to
  `mean(asset) - risk_free`.
- **Reset.** Clears the rolling pair window.

## Examples

### Rust

```rust
use wickra::{Alpha, Indicator};
let mut a = Alpha::new(252, 0.0)?;
let v = a.update((0.01, 0.008));
```

### Python

```python
import wickra as ta
a = ta.Alpha(252, 0.0)
```

### Node

```javascript
const ta = require('wickra');
const a = new ta.Alpha(252, 0.0);
```

## Interpretation

Alpha is the **CAPM-residual excess return**:

- **Alpha > 0.** Asset returned more than its market exposure
  predicted — "alpha generation".
- **Alpha = 0.** Asset returned exactly what CAPM predicted —
  beta-explained.
- **Alpha < 0.** Asset under-performed CAPM prediction.

Annualise per-period alpha by `Alpha * periods_per_year` for the
canonical fund-management number. Fund managers compete on
annualised alpha — a sustained 2-3% annualised alpha is
institutional-grade.

## Common pitfalls

- **Treating one-period Alpha as meaningful.** Per-period Alpha
  is noisy; aggregate over at least 100 bars before drawing
  conclusions.
- **Using a poorly-chosen benchmark.** Alpha vs SPY for a
  bond strategy is meaningless — the implied Beta is small and the
  CAPM-predicted return is mostly risk-free.

## References

Michael Jensen, "The Performance of Mutual Funds in the Period
1945–1964", *Journal of Finance* 1968.

## See also

- [Indicator-Beta](Indicator-Beta) — the Beta component exposed
  standalone.
- [Indicator-InformationRatio](Indicator-InformationRatio) —
  active-return-per-tracking-error analogue.
- [Indicator-TreynorRatio](Indicator-TreynorRatio) —
  beta-adjusted excess-return ratio.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

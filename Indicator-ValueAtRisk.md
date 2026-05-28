# Value at Risk

> Rolling historical Value-at-Risk. Reports the empirical
> `(1 - confidence)`-quantile of returns over the trailing
> `period`-bar window, sign-flipped so a 5% VaR is reported as
> `0.05` (a positive magnitude).

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Risk / Performance                                               |
| Input type          | `f64` (per-period return)                                        |
| Output type         | `f64` (loss magnitude — sign-flipped)                            |
| Output range        | `[0, +∞)`                                                        |
| Default parameters  | `period`, `confidence` required                                  |
| Warmup period       | `period`                                                         |
| Interpretation      | "With X% confidence, the loss won't exceed VaR per period"       |

## Formula

```
q = 1 - confidence
sorted = ascending sort of the last `period` returns
quantile = linear-interpolated (type 7 / NumPy default) percentile at q

VaR = -quantile if quantile < 0 else 0
```

See `crates/wickra-core/src/indicators/value_at_risk.rs`.

## Parameters

| Name         | Type    | Default | Constraint               | Description |
|--------------|---------|---------|--------------------------|-------------|
| `period`     | `usize` | none    | `>= 2`                   | Rolling window. |
| `confidence` | `f64`   | none    | finite, in `(0, 1)`      | Confidence level. 0.95 → 5%-tail VaR. |

## Inputs / Outputs

`Indicator<Input = f64, Output = f64>`. Python: `float | None`;
Node: `number | null`.

## Warmup

`warmup_period() == period`.

## Edge cases

- **All returns non-negative.** Quantile is non-negative; VaR
  returns 0 (no loss).
- **Integer quantile position.** If `q * (n-1)` is an integer, no
  interpolation needed — uses the exact sample.
- **Reset.** Clears the window.

## Examples

### Rust

```rust
use wickra::{Indicator, ValueAtRisk};
let mut v = ValueAtRisk::new(252, 0.95)?;
```

### Python

```python
import wickra as ta
v = ta.ValueAtRisk(252, 0.95)
```

### Node

```javascript
const ta = require('wickra');
const v = new ta.ValueAtRisk(252, 0.95);
```

## Interpretation

VaR is the **per-period worst-case loss at the chosen confidence**:

- **`VaR = 0.05` at confidence 0.95.** With 95% confidence, the
  per-period loss won't exceed 5%.
- **`VaR = 0.10` at confidence 0.99.** With 99% confidence, the
  per-period loss won't exceed 10%.

Historical VaR (what this indicator computes) is the cleanest
non-parametric formulation. For thick-tail markets (crypto, single
stocks), augment with CVaR (see below) — VaR doesn't tell you how
bad the tail actually is when it bites.

## Common pitfalls

- **VaR is per-period.** Annualise by `VaR * sqrt(periods_per_year)`
  if you need an annualised loss estimate (this assumes
  iid-normal returns; for non-normal returns the annualisation is
  approximate).
- **VaR ignores tail beyond the quantile.** A 5%-VaR of 5% can sit
  in front of a 30% tail event. Use CVaR / ExpectedShortfall to
  characterise the tail beyond VaR.

## References

J. P. Morgan, *RiskMetrics Technical Document* (1996).

## See also

- [Indicator-ConditionalValueAtRisk](Indicator-ConditionalValueAtRisk)
  — Expected Shortfall sibling, captures the tail beyond VaR.
- [Indicator-MaxDrawdown](Indicator-MaxDrawdown) — equity-curve
  worst-case sibling.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

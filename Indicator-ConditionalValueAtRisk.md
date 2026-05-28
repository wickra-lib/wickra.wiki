# Conditional Value at Risk (CVaR / Expected Shortfall)

> Average return *in the tail below* the
> [Indicator-ValueAtRisk](Indicator-ValueAtRisk) quantile —
> answers "given that I'm in the bad tail, how bad is it?".
> Output sign-flipped so a 7% expected-shortfall loss reports
> as `0.07`.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Risk / Performance                                               |
| Input type          | `f64` (per-period return)                                        |
| Output type         | `f64` (loss magnitude — sign-flipped)                            |
| Output range        | `[0, +∞)`                                                        |
| Default parameters  | `period`, `confidence` required                                  |
| Warmup period       | `period`                                                         |
| Interpretation      | Mean loss in the bottom `(1-confidence)` of return distribution  |

## Formula

```
q = 1 - confidence
sorted = ascending sort of last `period` returns
tail_size = max(1, floor(q * period))         -- at least one sample
tail = sorted[:tail_size]
CVaR = -mean(tail)                            if mean(tail) < 0 else 0
```

By construction `CVaR ≥ VaR` — CVaR averages losses *beyond* the
VaR threshold. See
`crates/wickra-core/src/indicators/conditional_value_at_risk.rs`.

## Parameters

| Name         | Type    | Default | Constraint            | Description |
|--------------|---------|---------|-----------------------|-------------|
| `period`     | `usize` | none    | `>= 2`                | Rolling window. |
| `confidence` | `f64`   | none    | finite, in `(0, 1)`   | Confidence level (same as VaR). |

## Inputs / Outputs

`Indicator<Input = f64, Output = f64>`. Python: `float | None`;
Node: `number | null`.

## Warmup

`warmup_period() == period`.

## Edge cases

- **Tail has all non-negative returns.** CVaR = 0 (no expected loss).
- **`q * period < 1`.** Forces tail_size = 1 (use the worst single
  return).
- **Reset.** Clears the window.

## Examples

### Rust

```rust
use wickra::{ConditionalValueAtRisk, Indicator};
let mut c = ConditionalValueAtRisk::new(252, 0.95)?;
```

### Python

```python
import wickra as ta
c = ta.ConditionalValueAtRisk(252, 0.95)
```

### Node

```javascript
const ta = require('wickra');
const c = new ta.ConditionalValueAtRisk(252, 0.95);
```

## Interpretation

CVaR completes the VaR picture:

- **VaR at 95%.** "I'm 95% sure I won't lose more than X."
- **CVaR at 95%.** "When I'm in the worst 5%, I lose on average Y."

Y is almost always larger than X — CVaR captures the *expected*
loss in the tail, not just the quantile boundary. Required for
many institutional risk-management frameworks (Basel III's
Expected Shortfall capital requirements specifically replace VaR
with CVaR).

## Common pitfalls

- **Comparing CVaR thresholds to VaR thresholds 1:1.** CVaR ≥ VaR
  by construction; setting both to 5% is asymmetric.
- **Small `tail_size` instability.** With short windows and high
  confidence, the tail can be a single sample → very noisy estimate.

## References

R. T. Rockafellar, S. Uryasev, "Optimization of Conditional
Value-at-Risk", *Journal of Risk* 2000.

## See also

- [Indicator-ValueAtRisk](Indicator-ValueAtRisk) — the quantile
  boundary CVaR averages beyond.
- [Indicator-MaxDrawdown](Indicator-MaxDrawdown) — equity-curve
  worst-case.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

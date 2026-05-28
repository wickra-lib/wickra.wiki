# Adaptive Cycle

> Alternative dominant-cycle estimator to
> [Indicator-HilbertDominantCycle](Indicator-HilbertDominantCycle).
> Uses a different Hilbert-discriminator chain plus heavier
> smoothing — converges slower but the cycle estimate is steadier
> in choppy markets.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Ehlers / Cycle (DSP)                                             |
| Input type          | `f64`                                                            |
| Output type         | `f64` — estimated dominant-cycle period in bars                  |
| Output range        | `[6.0, 50.0]` (clamped)                                          |
| Default parameters  | none                                                             |
| Warmup period       | ~10 inputs (Hilbert filter + heavy smoothing)                    |
| Interpretation      | Smoother adaptive period parameter for other indicators          |

## Formula

Same Hilbert discriminator + period inversion as
[Indicator-HilbertDominantCycle](Indicator-HilbertDominantCycle),
but with extra exponential smoothing on the period estimate. See
`crates/wickra-core/src/indicators/adaptive_cycle.rs`.

## Parameters

None.

## Inputs / Outputs

`Indicator<Input = f64, Output = f64>`. Python: `float | None`;
Node: `number | null`.

## Warmup / Edge cases

Same as [Indicator-HilbertDominantCycle](Indicator-HilbertDominantCycle).

## Examples

### Rust

```rust
use wickra::{AdaptiveCycle, Indicator};
let mut ac = AdaptiveCycle::new();
```

### Python

```python
import wickra as ta
ac = ta.AdaptiveCycle()
```

### Node

```javascript
const ta = require('wickra');
const ac = new ta.AdaptiveCycle();
```

## Interpretation

Same as Hilbert Dominant Cycle but with **lower-noise estimates** —
trade-off is slower convergence on regime changes.

Pick Adaptive Cycle when the dominant-cycle estimate is being fed
into a parameter slot that you don't want to jitter (e.g. an
adaptive EMA period). Pick Hilbert Dominant Cycle when you need
faster response.

## Common pitfalls

- **Same as Hilbert Dominant Cycle.** Don't trade the cycle
  estimate directly; feed it into other indicators.

## References

John Ehlers, *Cycle Analytics for Traders* (2013), Chapter 7.

## See also

- [Indicator-HilbertDominantCycle](Indicator-HilbertDominantCycle)
  — faster-response analogue.
- [Indicator-Mama](Indicator-Mama) — paired adaptive MA system.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

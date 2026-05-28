# Cybernetic Cycle

> John Ehlers' cycle-component extractor. Detrends the price and
> outputs the cycle component using a fixed second-order recurrence
> tuned to the specified period. EasyLanguage-original from the
> mid-1990s.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Ehlers / Cycle (DSP)                                             |
| Input type          | `f64`                                                            |
| Output type         | `f64`                                                            |
| Output range        | centered on 0                                                    |
| Default parameters  | `period` is required                                             |
| Warmup period       | `period`                                                         |
| Interpretation      | Cycle-component signal; zero crossings = cycle inflections       |

## Formula

```
alpha = 2 / (period + 1)
Smooth_t = (price_t + 2*price_{t-1} + 2*price_{t-2} + price_{t-3}) / 6
Cycle_t  = (1 - 0.5*alpha)^2 * (Smooth_t - 2*Smooth_{t-1} + Smooth_{t-2})
         + 2*(1-alpha)*Cycle_{t-1}
         - (1-alpha)^2 * Cycle_{t-2}
```

The 4-tap pre-smoother removes 2-bar noise; the second-order
recurrence applies the cycle-tuned bandpass. See
`crates/wickra-core/src/indicators/cybernetic_cycle.rs`.

## Parameters

| Name     | Type    | Default | Constraint | Description |
|----------|---------|---------|------------|-------------|
| `period` | `usize` | none    | `>= 2`     | Target cycle period in bars. |

## Inputs / Outputs

`Indicator<Input = f64, Output = f64>`. Python: `float | None`;
Node: `number | null`.

## Warmup

`warmup_period() == period`.

## Edge cases

- **Constant input.** Cycle collapses to 0.
- **Reset.** Clears the recursion state and the smoother buffer.

## Examples

### Rust

```rust
use wickra::{CyberneticCycle, Indicator};
let mut cc = CyberneticCycle::new(10)?;
```

### Python

```python
import wickra as ta
cc = ta.CyberneticCycle(10)
```

### Node

```javascript
const ta = require('wickra');
const cc = new ta.CyberneticCycle(10);
```

## Interpretation

Cybernetic Cycle is a **simple cycle oscillator**:

- **Cycle > 0.** Recent price is above the detrended trend — late
  upswing of a cycle.
- **Cycle < 0.** Late downswing.
- **Zero crossings.** Cycle inflection points.

Less adaptive than [Indicator-Mama](Indicator-Mama) — `period` is
fixed; the indicator only really works well when the market's
dominant cycle is close to that period.

## Common pitfalls

- **Mismatching `period` to the actual cycle.** If the dominant
  cycle is 25 and you feed `period = 10`, the indicator outputs
  noise centred on 0. Pair with
  [Indicator-HilbertDominantCycle](Indicator-HilbertDominantCycle)
  to auto-detect the right period.

## References

John Ehlers, *Rocket Science for Traders* (2001), Chapter 9.

## See also

- [Indicator-HilbertDominantCycle](Indicator-HilbertDominantCycle)
  — gives you the right `period` to feed.
- [Indicator-Decycler](Indicator-Decycler) — trend-removal
  alternative.
- [Indicator-RoofingFilter](Indicator-RoofingFilter) — bandpass
  alternative.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

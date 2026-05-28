# Decycler

> John Ehlers' highpass-complement smoother. Removes cycle content
> shorter than `period` bars, leaving the **trend component** of the
> price. Conceptually `price - HighPassFilter(price, period)`.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Ehlers / Cycle (DSP)                                             |
| Input type          | `f64`                                                            |
| Output type         | `f64`                                                            |
| Output range        | unbounded; tracks input price scale                              |
| Default parameters  | `period` is required                                             |
| Warmup period       | `period`                                                         |
| Interpretation      | Smoothed trend line; price-vs-decycler crossings = trend turns   |

## Formula

```
alpha = (cos(2π/period) + sin(2π/period) - 1) / cos(2π/period)
hp_t  = (1 - alpha/2)^2 * (price_t - 2*price_{t-1} + price_{t-2})
       + 2*(1-alpha)*hp_{t-1}
       - (1-alpha)^2 * hp_{t-2}

decycler_t = price_t - hp_t
```

The highpass output represents the *cycle* content; subtracting it
from price leaves the *trend* — hence "Decycler". See
`crates/wickra-core/src/indicators/decycler.rs`.

## Parameters

| Name     | Type    | Default | Constraint | Description |
|----------|---------|---------|------------|-------------|
| `period` | `usize` | none    | `>= 2`     | Highpass cutoff in bars. |

## Inputs / Outputs

`Indicator<Input = f64, Output = f64>`. Python: `float | None`;
Node: `number | null`.

## Warmup

`warmup_period() == period`.

## Edge cases

- **Constant input.** Highpass collapses to 0; decycler equals input.
- **Step change.** Decycler shows damped trend adjustment with
  characteristic 2-pole response.
- **Reset.** Clears the highpass recursion state.

## Examples

### Rust

```rust
use wickra::{Decycler, Indicator};
let mut dc = Decycler::new(20)?;
```

### Python

```python
import wickra as ta
dc = ta.Decycler(20)
```

### Node

```javascript
const ta = require('wickra');
const dc = new ta.Decycler(20);
```

## Interpretation

Decycler is the **clean trend line** for Ehlers traders:

- Smoother than SMA / EMA at the same period.
- Less phase lag than SMA.
- Crossings of price vs decycler mark trend changes — cleaner than
  price-vs-EMA crossings.

Used as the trend-context layer in many Ehlers-published systems.

## Common pitfalls

- **Comparing decycler period to SMA period.** Ehlers tuned the
  highpass cutoff — decycler(20) is roughly equivalent to SMA(30)
  in lag.

## References

John Ehlers, *Cycle Analytics for Traders* (2013), Chapter 5.

## See also

- [Indicator-DecyclerOscillator](Indicator-DecyclerOscillator) —
  paired oscillator built from two decyclers.
- [Indicator-SuperSmoother](Indicator-SuperSmoother) — lowpass
  complement.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

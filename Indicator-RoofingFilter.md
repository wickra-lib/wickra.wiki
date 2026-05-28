# Roofing Filter

> John Ehlers' bandpass: a highpass filter at `hp_period` cascaded
> with a SuperSmoother lowpass at `lp_period`. Outputs the
> cycle-band content of the price, suitable as input to
> oscillators that should *only* see cycles, not trends or noise.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Ehlers / Cycle (DSP)                                             |
| Input type          | `f64`                                                            |
| Output type         | `f64`                                                            |
| Output range        | centered on 0; ~`[-σ, +σ]` of the cycle band                      |
| Default parameters  | `lp_period` and `hp_period` required; common pair `(10, 48)`     |
| Warmup period       | `hp_period`                                                      |
| Interpretation      | Cycle-band-isolated price; clean input for oscillator chains     |

## Formula

```
hp_t = highpass(price, hp_period)        -- removes content slower than hp_period
roof_t = SuperSmoother(hp_t, lp_period)  -- removes content faster than lp_period
```

See `crates/wickra-core/src/indicators/roofing_filter.rs`.

## Parameters

| Name        | Type    | Default | Constraint | Description |
|-------------|---------|---------|------------|-------------|
| `lp_period` | `usize` | none    | `>= 2`     | SuperSmoother lowpass cutoff (faster cycles allowed). |
| `hp_period` | `usize` | none    | `>= 2`     | Highpass cutoff (slower trends removed). Should be > `lp_period`. |

## Inputs / Outputs

`Indicator<Input = f64, Output = f64>`. Python: `float | None`;
Node: `number | null`.

## Warmup

`warmup_period() == hp_period` (the highpass dominates).

## Edge cases

- **`lp_period >= hp_period`.** Filter passes nothing — output ≈ 0.
- **Constant input.** Filter collapses to 0.
- **Reset.** Clears both stages' recursion state.

## Examples

### Rust

```rust
use wickra::{Indicator, RoofingFilter};
let mut rf = RoofingFilter::new(10, 48)?;
```

### Python

```python
import wickra as ta
rf = ta.RoofingFilter(10, 48)
```

### Node

```javascript
const ta = require('wickra');
const rf = new ta.RoofingFilter(10, 48);
```

## Interpretation

Roofing Filter is the **bandpass prefilter** for Ehlers
oscillators:

- Removes long-term trends (highpass).
- Removes high-frequency noise (lowpass).
- Leaves only the **trade-able cycle band**.

Feed Roofing Filter output into `Stochastic`, `Rsi`, etc., and the
oscillator no longer false-fires on trend / noise — only on
genuine cycle moves.

## Common pitfalls

- **Using Roofing Filter output as a standalone signal.** It's a
  cycle-pass filter — useful as a *cleaner input* for downstream
  oscillators, not as a directional indicator on its own.
- **Forgetting that `hp_period` > `lp_period`.** Reversing them
  produces zero output.

## References

John Ehlers, *Cycle Analytics for Traders* (2013), Chapter 6.

## See also

- [Indicator-SuperSmoother](Indicator-SuperSmoother) — lowpass
  building block.
- [Indicator-Decycler](Indicator-Decycler) — highpass-removal
  complement.
- [Indicator-EhlersStochastic](Indicator-EhlersStochastic) — uses
  Roofing Filter output as its input.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

# Super Smoother

> John Ehlers' 2-pole Butterworth lowpass filter. Removes
> high-frequency noise while preserving trend much better than a
> simple SMA / EMA. Cornerstone building block of Ehlers' cycle
> indicator catalogue.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Ehlers / Cycle (DSP)                                             |
| Input type          | `f64`                                                            |
| Output type         | `f64`                                                            |
| Output range        | unbounded; tracks input price scale                              |
| Default parameters  | `period` is required                                             |
| Warmup period       | `period`                                                         |
| Interpretation      | Smoothed price level; cleaner than SMA, less lag than EMA        |

## Formula

```
a1 = exp(-sqrt(2) * π / period)
b1 = 2 * a1 * cos(sqrt(2) * π / period)
c2 = b1
c3 = -a1 * a1
c1 = 1 - c2 - c3

filter_t = c1 * (price_t + price_{t-1}) / 2
         + c2 * filter_{t-1}
         + c3 * filter_{t-2}
```

The recursion is a closed-form 2-pole IIR lowpass tuned to the
specified `period`. See
`crates/wickra-core/src/indicators/super_smoother.rs`.

## Parameters

| Name     | Type    | Default | Constraint | Description |
|----------|---------|---------|------------|-------------|
| `period` | `usize` | none    | `>= 2`     | Cutoff period of the filter. |

## Inputs / Outputs

`Indicator<Input = f64, Output = f64>`. Python: `float | None`;
Node: `number | null`.

## Warmup

`warmup_period() == period`. The 2-pole recursion needs two prior
inputs and a settling phase to converge.

## Edge cases

- **Constant input.** Filter converges to the constant.
- **Step change.** Filter rises monotonically toward the new level
  with characteristic 2-pole damping (no overshoot for the textbook
  Butterworth tuning).
- **Reset.** Clears the recursion state.

## Examples

### Rust

```rust
use wickra::{Indicator, SuperSmoother};
let mut ss = SuperSmoother::new(10)?;
```

### Python

```python
import wickra as ta
ss = ta.SuperSmoother(10)
```

### Node

```javascript
const ta = require('wickra');
const ss = new ta.SuperSmoother(10);
```

## Interpretation

Super Smoother is the **DSP-grade replacement** for SMA / EMA in
Ehlers' framework:

- **Better noise rejection** at the chosen cutoff than SMA.
- **Less lag** than EMA of equivalent period — the 2-pole shape
  has flatter group delay.
- **No overshoot** on step changes.

Used as the prefilter inside almost every Ehlers cycle / momentum
indicator (`Decycler`, `RoofingFilter`, `Mama`'s discriminator
chain, etc.).

## Common pitfalls

- **Treating `period` as the SMA period.** SuperSmoother's `period`
  is the half-cycle of the filter cutoff — not directly comparable
  to SMA's window length. SuperSmoother(10) sits between SMA(10)
  and SMA(20) in lag.

## References

John Ehlers, *Cycle Analytics for Traders* (2013), Chapter 4.

## See also

- [Indicator-Decycler](Indicator-Decycler) — paired highpass-removal
  smoother.
- [Indicator-RoofingFilter](Indicator-RoofingFilter) — bandpass
  built on SuperSmoother.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

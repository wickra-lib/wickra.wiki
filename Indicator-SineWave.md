# Sine Wave

> John Ehlers' Hilbert-transform-based phase visualiser. Returns
> `sin(phase)` of the dominant-cycle instantaneous phase — a
> sinusoidal indicator that oscillates between -1 and +1, with
> zero-crossings marking cycle inflection points.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Ehlers / Cycle (DSP)                                             |
| Input type          | `f64`                                                            |
| Output type         | `f64`                                                            |
| Output range        | `[-1, +1]`                                                       |
| Default parameters  | none                                                             |
| Warmup period       | ~7 inputs (Hilbert filter settling)                              |
| Interpretation      | Cycle phase — zero crossings = cycle turns                       |

## Formula

```
phase = atan2(Q, I)        -- from the Hilbert quadrature filter
sine  = sin(phase)
```

The Hilbert pair I/Q is the same as in
[Indicator-HilbertDominantCycle](Indicator-HilbertDominantCycle).
See `crates/wickra-core/src/indicators/sine_wave.rs`.

## Parameters

None.

## Inputs / Outputs

`Indicator<Input = f64, Output = f64>`. Python: `float | None`;
Node: `number | null`.

## Warmup

`warmup_period()` mirrors the Hilbert filter settling time.

## Edge cases

- **Constant input.** Hilbert filter output collapses, phase is
  undefined; Wickra emits the previous phase (no progression).
- **Phase wraparound.** Handled smoothly by `atan2` (returns
  `(-π, π]`).
- **Reset.** Clears the Hilbert filter state.

## Examples

### Rust

```rust
use wickra::{Indicator, SineWave};
let mut sw = SineWave::new();
```

### Python

```python
import wickra as ta
sw = ta.SineWave()
```

### Node

```javascript
const ta = require('wickra');
const sw = new ta.SineWave();
```

## Interpretation

Sine Wave shows the **cycle phase**:

- **Zero crossing upward.** Cycle low — bullish.
- **Zero crossing downward.** Cycle high — bearish.
- **Near ±1.** Mid-cycle peak / trough.

The sine and a 45°-phase-shifted "lead sine" (Ehlers' published
version emits both) make a leading-trailing indicator pair where the
lead's cross precedes the sine's cross. Wickra exposes only the
sine; the lead is a phase-shifted variant of the same data.

## Common pitfalls

- **Treating zero crossings in ranging markets as cycle turns.**
  Without a clear dominant cycle, the Hilbert phase is noisy and
  zero crossings emit on every other bar.
- **Mixing with non-cyclical inputs.** Sine Wave assumes the input
  series has *some* cyclical content; on pure trending series
  (steady drift) the output is meaningless.

## References

John Ehlers, *Rocket Science for Traders* (2001), Chapter 8.

## See also

- [Indicator-HilbertDominantCycle](Indicator-HilbertDominantCycle)
  — cycle-period sibling using the same Hilbert filter.
- [Indicator-CyberneticCycle](Indicator-CyberneticCycle) —
  EasyLanguage-style cycle component.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

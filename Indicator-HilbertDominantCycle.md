# Hilbert Dominant Cycle

> Hilbert-transform-based estimator of the dominant cycle period of
> a price series. Returns the instantaneous cycle length in bars
> (clamped to `[6, 50]`) on each new bar. Cornerstone of Ehlers'
> adaptive indicator suite.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Ehlers / Cycle (DSP)                                             |
| Input type          | `f64`                                                            |
| Output type         | `f64` — estimated dominant cycle period in bars                  |
| Output range        | `[6.0, 50.0]`                                                    |
| Default parameters  | none                                                             |
| Warmup period       | ~7 inputs                                                        |
| Interpretation      | Adaptive period parameter for other Ehlers indicators            |

## Formula

A detrender plus a Hilbert-transform discriminator extracts the
in-phase (`I`) and quadrature (`Q`) components of the price; the
phase angle `atan2(Q, I)` is differentiated to estimate the
instantaneous frequency, which inverts to the cycle period.
Smoothing keeps the estimate stable. See
`crates/wickra-core/src/indicators/hilbert_dominant_cycle.rs`.

## Parameters

None.

## Inputs / Outputs

`Indicator<Input = f64, Output = f64>`. Python: `float | None`;
Node: `number | null`.

## Warmup

`warmup_period()` is the conservative bound for the Hilbert filter's
settling time (≈7 inputs).

## Edge cases

- **Clamp at `[6, 50]`.** The output is the standard Ehlers
  cycle-period clamp — most TA timeframes have dominant cycles in
  this range.
- **Reset.** Clears the Hilbert filter state.
- **NaN / infinity.** Silently dropped.

## Examples

### Rust

```rust
use wickra::{HilbertDominantCycle, Indicator};
let mut hdc = HilbertDominantCycle::new();
```

### Python

```python
import wickra as ta
hdc = ta.HilbertDominantCycle()
```

### Node

```javascript
const ta = require('wickra');
const hdc = new ta.HilbertDominantCycle();
```

## Interpretation

The dominant-cycle output is **not directly tradable** — it's a
parameter feeder for other indicators. Typical uses:

- Auto-tune an EMA's period to the current dominant cycle (creates
  an adaptive Ehlers-style EMA).
- Feed into [Indicator-CenterOfGravity](Indicator-CenterOfGravity)
  or similar to make the indicator self-adapting.

In ranging markets the dominant cycle tends to be short (≈ 10
bars); in trends it stretches longer (≈ 25-40 bars). Watching the
cycle estimate is itself a regime classifier.

## Common pitfalls

- **Trading the cycle estimate directly.** Reading the cycle as
  buy/sell signal is the wrong mental model — it's a period.
- **Believing the clamp.** Extreme regime changes (gap days, news
  events) can produce noisy estimates that pin to the clamp's
  bounds. Treat clamp-pinning as a signal-loss event.

## References

John Ehlers, *Rocket Science for Traders* (2001), Chapter 6.

## See also

- [Indicator-AdaptiveCycle](Indicator-AdaptiveCycle) — alternative
  cycle-period estimator.
- [Indicator-SineWave](Indicator-SineWave) — Hilbert-based phase
  visualiser that uses the same machinery.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

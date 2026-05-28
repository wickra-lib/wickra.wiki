# Decycler Oscillator

> Difference between a fast and a slow Decycler, expressed as a
> percentage of price. Acts as a zero-line cycle oscillator —
> positive values indicate the price-trend is short-term ahead of
> long-term, negative values the opposite.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Ehlers / Cycle (DSP)                                             |
| Input type          | `f64`                                                            |
| Output type         | `f64`                                                            |
| Output range        | unbounded, but typically `[-10, +10]` percent for normal data    |
| Default parameters  | `fast` and `slow` required; common pair is `(10, 30)`            |
| Warmup period       | `slow`                                                           |
| Interpretation      | Zero-line oscillator; crossings = trend regime changes           |

## Formula

```
DecyclerOsc_t = 100 * (Decycler_fast_t - Decycler_slow_t) / price_t
```

Two [Indicator-Decycler](Indicator-Decycler)s of different periods
are subtracted; the difference is scaled to a percent-of-price to
make the indicator comparable across asset classes. See
`crates/wickra-core/src/indicators/decycler_oscillator.rs`.

## Parameters

| Name   | Type    | Default | Constraint | Description |
|--------|---------|---------|------------|-------------|
| `fast` | `usize` | none    | `>= 2`     | Fast Decycler period. |
| `slow` | `usize` | none    | `>= 2`     | Slow Decycler period. Should be > `fast`. |

## Inputs / Outputs

`Indicator<Input = f64, Output = f64>`. Python: `float | None`;
Node: `number | null`.

## Warmup

`warmup_period() == slow`. The slow decycler dominates the warmup.

## Edge cases

- **Price at or near zero.** Percentage denominator collapses; output
  diverges. Don't use on log-price series or zero-mean residuals.
- **`fast == slow`.** Output always 0.
- **Reset.** Clears both decycler states.

## Examples

### Rust

```rust
use wickra::{DecyclerOscillator, Indicator};
let mut dco = DecyclerOscillator::new(10, 30)?;
```

### Python

```python
import wickra as ta
dco = ta.DecyclerOscillator(10, 30)
```

### Node

```javascript
const ta = require('wickra');
const dco = new ta.DecyclerOscillator(10, 30);
```

## Interpretation

DecyclerOsc is the **trend-regime oscillator** of the Ehlers family:

- **> 0.** Fast trend is ahead of slow trend — bullish regime.
- **< 0.** Fast behind slow — bearish regime.
- **Crossings of zero.** Trend changes; the canonical Ehlers entry
  signal.
- **Extreme values.** Trend acceleration; trend-following entries
  on pullbacks.

## Common pitfalls

- **Reading the absolute value.** It's a *difference* — meaningful
  signals come from the sign and the zero-crossings, not the
  magnitude in isolation.

## References

John Ehlers, *Cycle Analytics for Traders* (2013), Chapter 5.

## See also

- [Indicator-Decycler](Indicator-Decycler) — building-block
  smoother.
- [Indicator-RoofingFilter](Indicator-RoofingFilter) — bandpass
  alternative.
- [Indicator-MacdIndicator](Indicator-MacdIndicator) — classical
  zero-line oscillator analogue.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

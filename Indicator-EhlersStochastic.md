# Ehlers Stochastic

> John Ehlers' bandpass-prefiltered Stochastic oscillator.
> Conventional Stochastic computed on the output of a
> [Indicator-RoofingFilter](Indicator-RoofingFilter), so the
> oscillator only sees the cycle-band content of price — fewer
> false signals than vanilla Stochastic on trending markets.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Ehlers / Cycle (DSP)                                             |
| Input type          | `f64`                                                            |
| Output type         | `f64`                                                            |
| Output range        | `[0, 100]`                                                       |
| Default parameters  | `period` is required                                             |
| Warmup period       | `period` (after the underlying RoofingFilter has settled)        |
| Interpretation      | Cycle-only Stochastic; > 80 overbought, < 20 oversold            |

## Formula

```
roof_t = RoofingFilter(price, lp=10, hp=48)
hi_n   = max(roof over period)
lo_n   = min(roof over period)
stoch_t = 100 * (roof_t - lo_n) / (hi_n - lo_n)
ehlers_stoch_t = SuperSmoother(stoch_t, period)   -- additional smoothing
```

See `crates/wickra-core/src/indicators/ehlers_stochastic.rs`.

## Parameters

| Name     | Type    | Default | Constraint | Description |
|----------|---------|---------|------------|-------------|
| `period` | `usize` | none    | `>= 2`     | Lookback for the stochastic-normalisation window. |

## Inputs / Outputs

`Indicator<Input = f64, Output = f64>`. Python: `float | None`;
Node: `number | null`.

## Warmup

`warmup_period() == period` plus the upstream Roofing Filter
settling.

## Edge cases

- **Flat cycle.** `hi_n == lo_n` → division by zero, indicator
  emits the previous value.
- **Reset.** Clears the Roofing Filter and Stochastic states.

## Examples

### Rust

```rust
use wickra::{EhlersStochastic, Indicator};
let mut es = EhlersStochastic::new(20)?;
```

### Python

```python
import wickra as ta
es = ta.EhlersStochastic(20)
```

### Node

```javascript
const ta = require('wickra');
const es = new ta.EhlersStochastic(20);
```

## Interpretation

Conventional Stochastic-style readings:

- **> 80.** Cycle-band overbought.
- **< 20.** Cycle-band oversold.

But because the input has been bandpass-filtered, the readings
reflect *cycle position*, not trend-and-cycle blended. Fewer false
signals in trending markets — when classical Stochastic would stay
pinned at the extreme through a trend, Ehlers Stochastic oscillates
because the trend has been filtered out.

## Common pitfalls

- **Same parameters as classical Stochastic.** Ehlers Stochastic
  is downstream of a Roofing Filter; the effective period is
  combined. Tune empirically per asset / timeframe.

## References

John Ehlers, "Predictive Indicators for Effective Trading
Strategies", *Cycle Analytics for Traders* (2013), Chapter 6.

## See also

- [Indicator-Stochastic](Indicator-Stochastic) — classical
  unfiltered baseline.
- [Indicator-RoofingFilter](Indicator-RoofingFilter) — prefilter.
- [Indicator-StochRsi](Indicator-StochRsi) — RSI-on-Stochastic
  variant for the classical setup.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

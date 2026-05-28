# Instantaneous Trendline

> John Ehlers' near-zero-lag trend extractor. Uses a fixed
> recurrence tuned by `period` to estimate the trend component
> of price almost instantaneously — at the cost of some
> noise compared to slower smoothers.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Ehlers / Cycle (DSP)                                             |
| Input type          | `f64`                                                            |
| Output type         | `f64`                                                            |
| Output range        | unbounded; tracks input price scale                              |
| Default parameters  | `period` is required                                             |
| Warmup period       | `period`                                                         |
| Interpretation      | Near-zero-lag trend line; cleaner than EMA at equivalent period  |

## Formula

```
alpha = (cos(2π/period) + sin(2π/period) - 1) / cos(2π/period)

iTrend_t = (alpha - alpha^2 / 4) * price_t
         + 0.5 * alpha^2 * price_{t-1}
         - (alpha - 0.75 * alpha^2) * price_{t-2}
         + 2 * (1 - alpha) * iTrend_{t-1}
         - (1 - alpha)^2 * iTrend_{t-2}
```

Tuned to remove the in-phase oscillation at the specified period
while preserving the trend. See
`crates/wickra-core/src/indicators/instantaneous_trendline.rs`.

## Parameters

| Name     | Type    | Default | Constraint | Description |
|----------|---------|---------|------------|-------------|
| `period` | `usize` | none    | `>= 2`     | Cycle period the trendline is tuned to suppress. |

## Inputs / Outputs

`Indicator<Input = f64, Output = f64>`. Python: `float | None`;
Node: `number | null`.

## Warmup

`warmup_period() == period`.

## Edge cases

- **Constant input.** iTrend converges to the constant.
- **Reset.** Clears the recursion state.

## Examples

### Rust

```rust
use wickra::{Indicator, InstantaneousTrendline};
let mut it = InstantaneousTrendline::new(20)?;
```

### Python

```python
import wickra as ta
it = ta.InstantaneousTrendline(20)
```

### Node

```javascript
const ta = require('wickra');
const it = new ta.InstantaneousTrendline(20);
```

## Interpretation

Instantaneous Trendline is the **near-zero-lag trend line** in
Ehlers' framework:

- Price crossings of iTrend are faster trend-change signals than
  price-vs-EMA / price-vs-SMA.
- Less smoothing than [Indicator-Decycler](Indicator-Decycler) at
  the same period — sharper response, slightly more noise.

Use when you need to detect trend turns fast and can tolerate some
noise.

## Common pitfalls

- **Mistaking the period semantics.** Like all Ehlers DSP, the
  `period` here is the cycle to suppress, not the SMA-equivalent
  smoothing window. iTrend(20) is much faster than SMA(20).

## References

John Ehlers, *Rocket Science for Traders* (2001), Chapter 7.

## See also

- [Indicator-Decycler](Indicator-Decycler) — slower trend
  extractor.
- [Indicator-SuperSmoother](Indicator-SuperSmoother) — pure
  2-pole lowpass.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

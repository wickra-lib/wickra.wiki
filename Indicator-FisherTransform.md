# Fisher Transform

> John Ehlers' Fisher Transform of price. Normalises the input
> through `0.5 * ln((1+x) / (1-x))` after first rescaling the
> price to `[-1, +1]` over a rolling window. The Fisher
> transformation converts the typically non-Gaussian price
> distribution into something close to Gaussian — exhaustion
> extremes become much more visible.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Ehlers / Cycle (DSP)                                             |
| Input type          | `f64`                                                            |
| Output type         | `f64`                                                            |
| Output range        | mostly `[-3, +3]`, theoretically `(-∞, +∞)`                      |
| Default parameters  | `period = 10` (Ehlers default)                                   |
| Warmup period       | `period`                                                         |
| Interpretation      | `|Fisher| > 2` = extreme overbought / oversold                   |

## Formula

```
mid_t = (high_t + low_t) / 2     -- or `close` when used as scalar
hi_n  = max(mid over period)
lo_n  = min(mid over period)
norm_t = 2 * (mid_t - lo_n) / (hi_n - lo_n) - 1     in [-1, +1]
value_t = 0.33 * norm_t + 0.67 * prev_value_t       -- light smoothing
value_t = clamp(value_t, -0.999, 0.999)             -- keep argument of ln in range
fisher_t = 0.5 * ln((1 + value_t) / (1 - value_t)) + 0.5 * prev_fisher_t
```

The clamping at ±0.999 prevents the Fisher integral from diverging
when price hits the rolling extreme. See
`crates/wickra-core/src/indicators/fisher_transform.rs`.

## Parameters

| Name     | Type    | Default | Constraint | Description |
|----------|---------|---------|------------|-------------|
| `period` | `usize` | `10`    | `> 0`      | Rolling window for the high/low normalisation. |

## Inputs / Outputs

`Indicator<Input = f64, Output = f64>`. Python: `float | None`;
Node: `number | null`.

## Warmup

`warmup_period() == period`.

## Edge cases

- **Flat window.** `hi_n == lo_n` → division by zero, indicator
  emits the previous value (no update) until the window has any
  range.
- **Clamping at ±0.999.** Hit when price equals the period
  extreme; produces a finite Fisher value rather than ±infinity.
- **Reset.** Clears the rolling window and smoothing memory.

## Examples

### Rust

```rust
use wickra::{FisherTransform, Indicator};
let mut ft = FisherTransform::new(10)?;
```

### Python

```python
import wickra as ta
ft = ta.FisherTransform(10)
```

### Node

```javascript
const ta = require('wickra');
const ft = new ta.FisherTransform(10);
```

## Interpretation

Fisher Transform turns price into a **Gaussian-like distribution**
where extremes are tail events:

- **Fisher > +2.** Strong overbought (top 5%-ish of typical
  distribution).
- **Fisher < -2.** Strong oversold.
- **Crossings of zero.** Cycle-low / cycle-high inflection points.

Ehlers designed it as an early-detection version of overbought /
oversold — the Gaussian shape means extreme values cluster much
more tightly than they do in raw price space.

## Common pitfalls

- **Forgetting the clamping.** Naive Fisher implementations get
  `±infinity` outputs at the rolling extreme. Wickra clamps.
- **Comparing thresholds to RSI's 70/30.** Fisher's scale is
  different — its ±2 threshold is roughly equivalent to RSI's
  ~85 / 15 in tail-event probability.

## References

John Ehlers, "Using the Fisher Transform", *Stocks & Commodities*
2002.

## See also

- [Indicator-InverseFisherTransform](Indicator-InverseFisherTransform) — `tanh`-based bounded counterpart.
- [Indicator-Rsi](Indicator-Rsi) — classic overbought/oversold
  oscillator.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

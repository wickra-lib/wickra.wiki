# Tweezer

> Two-bar matching-extreme reversal: the current bar's high
> approximately matches the previous bar's high (Tweezer Top,
> bearish) or low matches previous low (Tweezer Bottom, bullish).
> Reflects a rejected double-test of an extreme.

## Quick reference

| Item                | Value                                                              |
|---------------------|--------------------------------------------------------------------|
| Family              | Candlestick Patterns                                               |
| Input type          | `Candle`                                                           |
| Output type         | `f64` — `+1.0` Tweezer Bottom, `-1.0` Tweezer Top, `0.0` none      |
| Output range        | `{-1, 0, +1}`                                                      |
| Default parameters  | none                                                               |
| Warmup period       | `2`                                                                |
| Interpretation      | Double-test of an extreme that failed — reversal candidate         |

## Formula

```
tweezer_top    = abs(high_t - high_{t-1}) <= tolerance * range
              AND bar_{t-1} was green AND bar_t is red    (color reversal)
tweezer_bottom = abs(low_t  - low_{t-1})  <= tolerance * range
              AND bar_{t-1} was red AND bar_t is green
```

Wickra uses a small percentage-of-range tolerance for the "matching"
extreme (exact float equality is unrealistic on real data). See
`crates/wickra-core/src/indicators/tweezer.rs`.

## Parameters

None.

## Inputs / Outputs

`Indicator<Input = Candle, Output = f64>`.

## Warmup

`warmup_period() == 2`.

## Edge cases

- **Same-direction colour bars.** Both green or both red disqualify
  — the colour reversal is part of the signal.
- **Wide tolerance.** Wickra's tolerance is sized for typical price
  noise; an exact match isn't required.
- **Reset.** Clears the previous-bar cache.

## Examples

### Rust

```rust
use wickra::{Candle, Indicator, Tweezer};
let mut t = Tweezer::new();
```

### Python

```python
import wickra as ta
t = ta.Tweezer()
```

### Node

```javascript
const ta = require('wickra');
const t = new ta.Tweezer();
```

## Interpretation

A Tweezer is a **double-test of an extreme** that failed:

- **Tweezer Bottom in a downtrend.** Two consecutive bars made the
  same low; the second was a green colour-reversal — buyers
  defended that level. Bullish.
- **Tweezer Top in an uptrend.** Mirror.

Weak signal in isolation (the price tested the same level twice but
didn't break it — common in ranging markets too). Pair with
volume / trend context.

## Common pitfalls

- **Requiring exact equality on the extremes.** Real price data
  rarely matches exactly; insist on a small tolerance.

## References

Steve Nison, *Japanese Candlestick Charting Techniques* (1991),
Chapter 6.

## See also

- [Indicator-Engulfing](Indicator-Engulfing) — stronger two-bar
  reversal.
- [Indicator-Hammer](Indicator-Hammer) — single-bar bottom
  rejection.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

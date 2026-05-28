# Inverted Hammer

> Single-bar bullish reversal pattern: small body near the bottom
> of the bar, long upper wick (at least twice the body), little / no
> lower wick. Conceptually a Hammer flipped vertically — same
> bullish meaning when it appears at the *bottom* of a downtrend.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Candlestick Patterns                                             |
| Input type          | `Candle`                                                         |
| Output type         | `f64` — `+1.0` if pattern detected, `0.0` otherwise              |
| Output range        | `{0, +1}`                                                        |
| Default parameters  | none                                                             |
| Warmup period       | `1`                                                              |
| Interpretation      | Bottom-rejection pattern; bullish in a downtrend context         |

## Formula

```
body          = abs(close - open)
upper_wick    = high - max(open, close)
lower_wick    = min(open, close) - low
range         = high - low

emit +1.0 if range > 0
       AND upper_wick >= 2 * body
       AND lower_wick <= body
       AND body / range >= small_body_min
```

The shape is a Hammer with the long wick on top instead of below.
See `crates/wickra-core/src/indicators/inverted_hammer.rs`.

## Parameters

None.

## Inputs / Outputs

`Indicator<Input = Candle, Output = f64>`.

## Warmup

`warmup_period() == 1`.

## Edge cases

- **Long lower wick.** Disqualifies — that's a regular Hammer.
- **Doji-thin body.** Filtered out by the body-floor.
- **Reset.** No state.

## Examples

### Rust

```rust
use wickra::{Candle, Indicator, InvertedHammer};
let mut h = InvertedHammer::new();
```

### Python

```python
import wickra as ta
h = ta.InvertedHammer()
```

### Node

```javascript
const ta = require('wickra');
const h = new ta.InvertedHammer();
```

## Interpretation

Inverted Hammer in a **downtrend** is the conventional bullish
reversal — buyers tested higher prices and got rejected, but the
small body high in the bar shows they're starting to dominate the
session.

Less reliable than the regular Hammer in isolation; usually paired
with a next-bar confirmation candle.

## Common pitfalls

- **Confusing with Shooting Star.** Same shape, different *context*
  — Shooting Star is bearish in an uptrend, Inverted Hammer is
  bullish in a downtrend. Wickra's `InvertedHammer` is the
  bullish-context detector; use [Indicator-ShootingStar](Indicator-ShootingStar)
  for the bearish version.

## References

Steve Nison, *Japanese Candlestick Charting Techniques* (1991).

## See also

- [Indicator-Hammer](Indicator-Hammer) — long-lower-wick sibling.
- [Indicator-ShootingStar](Indicator-ShootingStar) — same shape,
  bearish context.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

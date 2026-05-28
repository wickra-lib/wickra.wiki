# Hammer

> Single-bar bullish reversal pattern: small body near the top of
> the bar, long lower wick (at least twice the body), little / no
> upper wick. Classical "rejection of lower prices" signal.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Candlestick Patterns                                             |
| Input type          | `Candle`                                                         |
| Output type         | `f64` — `+1.0` bullish hammer, `0.0` no pattern                  |
| Output range        | `{0, +1}`                                                        |
| Default parameters  | none                                                             |
| Warmup period       | `1`                                                              |
| Interpretation      | Bottom-rejection pattern; bullish in a downtrend context         |

## Formula

```
body          = abs(close - open)
range         = high - low
upper_wick    = high - max(open, close)
lower_wick    = min(open, close) - low

emit +1.0 if range > 0
       AND lower_wick >= 2 * body
       AND upper_wick <= body
       AND body / range >= small_body_min   -- not a Doji
```

Pattern requires a clearly defined small body (not Doji-thin) plus a
long lower wick — the canonical Nison hammer template. See
`crates/wickra-core/src/indicators/hammer.rs`.

## Parameters

None.

## Inputs / Outputs

`Indicator<Input = Candle, Output = f64>`.

## Warmup

`warmup_period() == 1`.

## Edge cases

- **Doji-thin body.** Filtered out by the `body / range` floor — a
  body too small qualifies as Doji, not Hammer.
- **Upper wick too long.** Disqualifies — that's an
  inverted-hammer / shooting-star shape instead.
- **Reset.** No state.

## Examples

### Rust

```rust
use wickra::{Candle, Hammer, Indicator};
let mut h = Hammer::new();
```

### Python

```python
import wickra as ta
h = ta.Hammer()
```

### Node

```javascript
const ta = require('wickra');
const h = new ta.Hammer();
```

## Interpretation

A hammer in a **downtrend** marks bottom-rejection: sellers pushed
price down during the bar, buyers stepped in and recovered most of
the move. Typical entries fire on the next bar's close above the
hammer's high.

## Common pitfalls

- **Treating hammers in uptrends as bullish.** The pattern's edge
  is in the *context* — same shape in a clear uptrend is just a
  pullback wick.
- **Ignoring the upper-wick constraint.** A bar with a long lower
  wick *and* a long upper wick is a Spinning Top, not a Hammer.

## References

Steve Nison, *Japanese Candlestick Charting Techniques* (1991).

## See also

- [Indicator-InvertedHammer](Indicator-InvertedHammer) — same shape
  flipped vertically.
- [Indicator-HangingMan](Indicator-HangingMan) — same shape, used
  bearish in an uptrend.
- [Indicator-Doji](Indicator-Doji) — thinner-body sibling.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

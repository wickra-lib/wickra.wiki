# Engulfing

> Two-bar reversal pattern: the second bar's body completely engulfs
> the first bar's body and closes in the opposite direction.
> `+1.0` for a bullish engulfing (down bar engulfed by an up bar);
> `-1.0` for a bearish engulfing (up bar engulfed by a down bar);
> `0.0` otherwise.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Candlestick Patterns                                             |
| Input type          | `Candle`                                                         |
| Output type         | `f64` — `+1.0` bullish, `-1.0` bearish, `0.0` none               |
| Output range        | `{-1, 0, +1}`                                                    |
| Default parameters  | none                                                             |
| Warmup period       | `2`                                                              |
| Interpretation      | Strong two-bar reversal; bullish at lows, bearish at highs       |

## Formula

Let `b1`, `b2` be the previous and current bars' bodies
(`[min(open,close), max(open,close)]`):

```
bullish_engulf = (close_{t-1} < open_{t-1})
              AND (close_t > open_t)
              AND b2.encloses(b1)

bearish_engulf = (close_{t-1} > open_{t-1})
              AND (close_t < open_t)
              AND b2.encloses(b1)
```

The engulfment check uses *bodies* only, not wicks — a common
DeMark / Nison convention. See
`crates/wickra-core/src/indicators/engulfing.rs`.

## Parameters

None.

## Inputs / Outputs

`Indicator<Input = Candle, Output = f64>`.

## Warmup

`warmup_period() == 2`. The pattern needs two consecutive bars.

## Edge cases

- **Equal-direction bars.** Neither bullish nor bearish engulf —
  output 0.
- **Same body size.** Bodies must *strictly* contain (a tie does
  not engulf).
- **Doji-first.** Engulfing a doji works as long as the body sign
  is unambiguous (close ≠ open on the doji bar); if the doji has
  close == open, neither sign holds and the pattern does not
  trigger.
- **Reset.** Clears the previous-bar cache.

## Examples

### Rust

```rust
use wickra::{Candle, Engulfing, Indicator};
let mut e = Engulfing::new();
```

### Python

```python
import wickra as ta
e = ta.Engulfing()
```

### Node

```javascript
const ta = require('wickra');
const e = new ta.Engulfing();
```

## Interpretation

Engulfing is one of the **strongest two-bar reversal patterns**:

- **Bullish engulfing in a downtrend.** Buyers overwhelmed sellers
  enough on bar 2 to erase bar 1's losses and add gains. High-
  conviction reversal candidate.
- **Bearish engulfing in an uptrend.** Mirror.

Volume confirmation (volume on the engulfing bar > volume on the
engulfed bar) strengthens the signal materially.

## Common pitfalls

- **Body-only vs total-range engulfment.** Some libraries require
  the high/low of the engulfing bar to also engulf the previous —
  that's a stricter "outside-bar" pattern. Wickra follows the
  Nison convention: bodies only.
- **Trading engulfings in ranging markets.** Without trend context,
  the signal has weak edge.

## References

Steve Nison, *Japanese Candlestick Charting Techniques* (1991).

## See also

- [Indicator-Harami](Indicator-Harami) — opposite shape (inside-bar
  reversal).
- [Indicator-PiercingDarkCloud](Indicator-PiercingDarkCloud) —
  partial-engulf two-bar reversal.
- [Indicator-ThreeInside](Indicator-ThreeInside) — three-bar Harami
  + confirmation variant.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

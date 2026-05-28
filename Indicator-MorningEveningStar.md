# Morning / Evening Star

> Three-bar reversal pattern. Morning Star: a long red bar, then a
> small-body bar (the "star") that gaps below, then a long green bar
> closing back into the red bar's range — bullish. Evening Star is
> the mirror (long-green, small-body, long-red gap-up) — bearish.

## Quick reference

| Item                | Value                                                              |
|---------------------|--------------------------------------------------------------------|
| Family              | Candlestick Patterns                                               |
| Input type          | `Candle`                                                           |
| Output type         | `f64` — `+1.0` Morning Star, `-1.0` Evening Star, `0.0` none       |
| Output range        | `{-1, 0, +1}`                                                      |
| Default parameters  | none                                                               |
| Warmup period       | `3`                                                                |
| Interpretation      | Three-bar exhaustion-and-reversal signal                           |

## Formula

```
Morning Star (+1):
  bar_{t-2}: red, long body
  bar_{t-1}: small body (the star), gaps down from bar_{t-2} body
  bar_t:    green, long body, closes into bar_{t-2}'s body (>= midpoint)

Evening Star (-1): mirror
```

The "gap" is allowed in either direction (close-vs-close gap or body-
overlap gap — Wickra uses the body-overlap convention). See
`crates/wickra-core/src/indicators/morning_evening_star.rs`.

## Parameters

None.

## Inputs / Outputs

`Indicator<Input = Candle, Output = f64>`.

## Warmup

`warmup_period() == 3`.

## Edge cases

- **Star bar not small enough.** Pattern requires the middle bar
  to be a small-body (similar to a doji or small spinning top).
  Larger middle bodies disqualify.
- **Third bar close.** Must close at least half-way into the first
  bar's body — a weaker recovery disqualifies.
- **Reset.** Clears the 3-bar cache.

## Examples

### Rust

```rust
use wickra::{Candle, Indicator, MorningEveningStar};
let mut me = MorningEveningStar::new();
```

### Python

```python
import wickra as ta
me = ta.MorningEveningStar()
```

### Node

```javascript
const ta = require('wickra');
const me = new ta.MorningEveningStar();
```

## Interpretation

Morning / Evening Star is one of the **highest-conviction**
three-bar candlestick reversals:

- **Morning Star.** Long red bar shows downtrend pressure; small
  middle bar shows momentum exhaustion; long green third bar shows
  buyers stepping back in with enough force to recover at least
  half of the red bar. Bullish entry the next bar.
- **Evening Star.** Mirror — distribution topping.

Published backtests (Nison, Bulkowski) consistently rank it in the
top quartile of candlestick reversal patterns.

## Common pitfalls

- **Mistaking the middle bar's color requirement.** The star can be
  red *or* green — what matters is that its body is small. Wickra
  follows the body-size-only convention.
- **Requiring an exact gap.** Many implementations demand a true
  price gap; Wickra accepts body-non-overlap which fires more often
  on 24/7 markets (crypto, FX) that rarely gap.

## References

Steve Nison, *Japanese Candlestick Charting Techniques* (1991),
Chapter 7.

## See also

- [Indicator-Engulfing](Indicator-Engulfing) — two-bar reversal.
- [Indicator-ThreeSoldiersOrCrows](Indicator-ThreeSoldiersOrCrows) —
  three-bar same-direction continuation.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

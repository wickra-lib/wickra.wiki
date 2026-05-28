# Three Outside Up / Down

> Three-bar reversal: an Engulfing on bars t-2 and t-1, followed by
> a confirmation bar continuing in the engulf's direction. Three
> Outside Up (+1) bullish; Three Outside Down (-1) bearish.

## Quick reference

| Item                | Value                                                              |
|---------------------|--------------------------------------------------------------------|
| Family              | Candlestick Patterns                                               |
| Input type          | `Candle`                                                           |
| Output type         | `f64` — `+1.0` up, `-1.0` down, `0.0` none                         |
| Output range        | `{-1, 0, +1}`                                                      |
| Default parameters  | none                                                               |
| Warmup period       | `3`                                                                |
| Interpretation      | Confirmed Engulfing reversal — strongest in this family            |

## Formula

```
Three Outside Up (+1):
  bar_{t-2}: red
  bar_{t-1}: bullish engulfing of bar_{t-2}
  bar_t:    green, close > close_{t-1}                  -- continuation

Three Outside Down (-1): mirror
```

See `crates/wickra-core/src/indicators/three_outside.rs`.

## Parameters

None.

## Inputs / Outputs

`Indicator<Input = Candle, Output = f64>`.

## Warmup

`warmup_period() == 3`.

## Edge cases

- **Confirmation bar weaker than engulfing.** If bar_t closes below
  bar_{t-1}'s close, pattern doesn't fire — the third bar must
  *extend* the reversal direction.
- **Reset.** Clears the 3-bar cache.

## Examples

### Rust

```rust
use wickra::{Candle, Indicator, ThreeOutside};
let mut to = ThreeOutside::new();
```

### Python

```python
import wickra as ta
to = ta.ThreeOutside()
```

### Node

```javascript
const ta = require('wickra');
const to = new ta.ThreeOutside();
```

## Interpretation

Three Outside is the **confirmed-Engulfing** pattern — strictly
stronger than the bare Engulfing:

- **Three Outside Up.** Bullish Engulfing followed by a green
  confirmation closing higher = downtrend exhausted, reversal
  underway.
- **Three Outside Down.** Mirror.

Bulkowski's published statistics consistently rank Three Outside
Up among the top-5 most-reliable candlestick reversals.

## Common pitfalls

- **Counting any-green-after-engulfing as confirmation.** The third
  bar's close must exceed the engulfing bar's close — a flat or
  weaker green third bar doesn't qualify.

## References

Steve Nison, *Japanese Candlestick Charting Techniques* (1991).
Thomas Bulkowski, *Encyclopedia of Candlestick Charts* (2008).

## See also

- [Indicator-Engulfing](Indicator-Engulfing) — unconfirmed sibling.
- [Indicator-ThreeInside](Indicator-ThreeInside) — Harami +
  confirmation variant.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

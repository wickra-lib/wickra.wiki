# Harami

> Two-bar inside-bar reversal: the current bar's body is small and
> contained entirely within the previous bar's body, with opposite
> direction. Pregnant-pause signal — Japanese "harami" means
> "pregnant".

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Candlestick Patterns                                             |
| Input type          | `Candle`                                                         |
| Output type         | `f64` — `+1.0` bullish harami, `-1.0` bearish, `0.0` none        |
| Output range        | `{-1, 0, +1}`                                                    |
| Default parameters  | none                                                             |
| Warmup period       | `2`                                                              |
| Interpretation      | Inside-bar momentum pause — possible turn                        |

## Formula

```
bullish_harami = (close_{t-1} < open_{t-1})                  -- prev was a red bar
              AND b1.encloses(b2)                            -- this bar's body is inside
              AND (close_t > open_t)                         -- this bar is green
bearish_harami = mirror
```

Body-encloses-body check; wicks are ignored. See
`crates/wickra-core/src/indicators/harami.rs`.

## Parameters

None.

## Inputs / Outputs

`Indicator<Input = Candle, Output = f64>`.

## Warmup

`warmup_period() == 2`.

## Edge cases

- **Doji as the inside bar.** Wickra requires close ≠ open on the
  inside bar (otherwise the bar's direction is undefined). A doji
  inside-bar is a "Harami Cross" — separate pattern not in this MVP.
- **Equal-body sizes.** The inside bar's body must strictly contain
  inside the previous bar's — touching boundaries do not count.
- **Reset.** Clears the previous-bar cache.

## Examples

### Rust

```rust
use wickra::{Candle, Harami, Indicator};
let mut h = Harami::new();
```

### Python

```python
import wickra as ta
h = ta.Harami()
```

### Node

```javascript
const ta = require('wickra');
const h = new ta.Harami();
```

## Interpretation

Harami is the **opposite** of Engulfing:

- **Bullish harami in a downtrend.** Strong red bar followed by a
  small green inside bar — momentum has stalled, possible turn.
- **Bearish harami in an uptrend.** Mirror.

Weaker signal than Engulfing in isolation — usually wait for a
next-bar confirming close in the harami's direction.

## Common pitfalls

- **Confusing Harami with Engulfing.** Harami = small bar inside
  large prev bar; Engulfing = large bar swallows small prev bar.
  Shape and meaning are inverse.
- **Trading Harami without confirmation.** Hit rate is meaningfully
  lower than Engulfing in published backtests; treat as a
  "potential turn", not a fresh entry.

## References

Steve Nison, *Japanese Candlestick Charting Techniques* (1991),
Chapter 6.

## See also

- [Indicator-Engulfing](Indicator-Engulfing) — opposite shape.
- [Indicator-ThreeInside](Indicator-ThreeInside) — Harami + a
  third-bar confirmation candle.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

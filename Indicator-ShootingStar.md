# Shooting Star

> Single-bar bearish reversal pattern: small body near the bottom of
> the bar, long upper wick (at least twice the body), little / no
> lower wick. Inverted Hammer's bearish twin — same shape,
> read bearishly in an uptrend.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Candlestick Patterns                                             |
| Input type          | `Candle`                                                         |
| Output type         | `f64` — `-1.0` if detected, `0.0` otherwise                      |
| Output range        | `{-1, 0}`                                                        |
| Default parameters  | none                                                             |
| Warmup period       | `1`                                                              |
| Interpretation      | Top-rejection pattern; bearish in an uptrend context             |

## Formula

Identical predicate as [Indicator-InvertedHammer](Indicator-InvertedHammer)
(small body at bottom, long upper wick), output sign `-1.0` instead
of `+1.0`. See `crates/wickra-core/src/indicators/shooting_star.rs`.

## Parameters

None.

## Inputs / Outputs

`Indicator<Input = Candle, Output = f64>`.

## Warmup

`warmup_period() == 1`.

## Edge cases

- **Same shape as Inverted Hammer.** Context determines which the
  caller actually intends; Wickra emits separate detectors so the
  caller picks per-strategy.
- **Reset.** No state.

## Examples

### Rust

```rust
use wickra::{Candle, Indicator, ShootingStar};
let mut s = ShootingStar::new();
```

### Python

```python
import wickra as ta
s = ta.ShootingStar()
```

### Node

```javascript
const ta = require('wickra');
const s = new ta.ShootingStar();
```

## Interpretation

Shooting Star at the **top of an uptrend** = bearish reversal candidate.
Buyers pushed price up intra-bar but failed to hold it; the long
upper wick is the visible record of that rejection.

Pair with a trend filter (ADX > 20, slope of SMA, etc.) to filter
out lone shooting stars in ranging markets where the pattern is
noise.

## Common pitfalls

- **Trading the pattern without trend context.** Pure Shooting Star
  signals in ranging markets have near-50% hit rate.
- **Confusing with Hanging Man.** Both are bearish; Shooting Star
  has the long *upper* wick, Hanging Man has the long *lower* wick.
  The shape difference matters — Shooting Star reflects
  intra-bar rejection at the high, Hanging Man at the low.

## References

Steve Nison, *Japanese Candlestick Charting Techniques* (1991).

## See also

- [Indicator-InvertedHammer](Indicator-InvertedHammer) — same shape,
  bullish context.
- [Indicator-HangingMan](Indicator-HangingMan) — bearish reversal
  with long *lower* wick.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

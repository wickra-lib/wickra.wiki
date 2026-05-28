# Three Inside Up / Down

> Three-bar reversal: a Harami (inside-bar) on bars t-2 and t-1,
> followed by a confirmation bar that closes beyond the first bar's
> open in the harami's direction. Three Inside Up (+1) bullish; Three
> Inside Down (-1) bearish.

## Quick reference

| Item                | Value                                                              |
|---------------------|--------------------------------------------------------------------|
| Family              | Candlestick Patterns                                               |
| Input type          | `Candle`                                                           |
| Output type         | `f64` — `+1.0` up, `-1.0` down, `0.0` none                         |
| Output range        | `{-1, 0, +1}`                                                      |
| Default parameters  | none                                                               |
| Warmup period       | `3`                                                                |
| Interpretation      | Confirmed Harami reversal — adds a third-bar follow-through        |

## Formula

```
Three Inside Up (+1):
  bar_{t-2}: long red body
  bar_{t-1}: small green body inside bar_{t-2}'s body       (Harami)
  bar_t:    close > open of bar_{t-2}                       (confirmation)

Three Inside Down (-1): mirror
```

See `crates/wickra-core/src/indicators/three_inside.rs`.

## Parameters

None.

## Inputs / Outputs

`Indicator<Input = Candle, Output = f64>`.

## Warmup

`warmup_period() == 3`.

## Edge cases

- **Confirmation bar too weak.** If bar_t doesn't close beyond
  bar_{t-2}'s open, pattern doesn't fire (a Harami without
  confirmation is just a Harami — use
  [Indicator-Harami](Indicator-Harami) for that).
- **Reset.** Clears the 3-bar cache.

## Examples

### Rust

```rust
use wickra::{Candle, Indicator, ThreeInside};
let mut ti = ThreeInside::new();
```

### Python

```python
import wickra as ta
ti = ta.ThreeInside()
```

### Node

```javascript
const ta = require('wickra');
const ti = new ta.ThreeInside();
```

## Interpretation

Three Inside Up / Down is the **confirmed-Harami** pattern — strictly
stronger than the bare Harami:

- **Three Inside Up.** Long red bar + inside green Harami + green
  confirmation closing above the first bar's open = full reversal
  with two confirmations. High-conviction long.
- **Three Inside Down.** Mirror.

Bulkowski's *Encyclopedia of Candlestick Charts* ranks Three Inside
Up/Down materially above bare Harami in observed reliability.

## Common pitfalls

- **Mistaking the confirmation rule.** The third bar must close
  beyond the *open* of the first bar, not its close — a subtle
  detail many implementations get wrong.

## References

Steve Nison, *Japanese Candlestick Charting Techniques* (1991).
Thomas Bulkowski, *Encyclopedia of Candlestick Charts* (2008).

## See also

- [Indicator-Harami](Indicator-Harami) — unconfirmed sibling.
- [Indicator-ThreeOutside](Indicator-ThreeOutside) — Engulfing
  variant with confirmation bar.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

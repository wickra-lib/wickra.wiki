# Three White Soldiers / Three Black Crows

> Three consecutive long-bodied bars in the same direction, each
> closing higher (soldiers / bullish) or lower (crows / bearish)
> than the previous close. Continuation-confirmation pattern.

## Quick reference

| Item                | Value                                                              |
|---------------------|--------------------------------------------------------------------|
| Family              | Candlestick Patterns                                               |
| Input type          | `Candle`                                                           |
| Output type         | `f64` — `+1.0` soldiers, `-1.0` crows, `0.0` none                  |
| Output range        | `{-1, 0, +1}`                                                      |
| Default parameters  | none                                                               |
| Warmup period       | `3`                                                                |
| Interpretation      | Strong-momentum continuation; rarely fires as a reversal           |

## Formula

```
Three White Soldiers (+1):
  three consecutive bars where:
    close > open (green) for all three
    each close > previous close
    each open within previous body
    each body is "long" (large body/range ratio)

Three Black Crows (-1): mirror
```

The "open inside previous body" requirement filters out random three-
green-in-a-row sequences. See
`crates/wickra-core/src/indicators/three_soldiers_or_crows.rs`.

## Parameters

None.

## Inputs / Outputs

`Indicator<Input = Candle, Output = f64>`.

## Warmup

`warmup_period() == 3`.

## Edge cases

- **Doji or small body in the middle.** Disqualifies — all three
  must be long-bodied.
- **Open below previous body** (gap-up). Disqualifies the soldier
  pattern; symmetrical for crows.
- **Reset.** Clears the 3-bar cache.

## Examples

### Rust

```rust
use wickra::{Candle, Indicator, ThreeSoldiersOrCrows};
let mut tsc = ThreeSoldiersOrCrows::new();
```

### Python

```python
import wickra as ta
tsc = ta.ThreeSoldiersOrCrows()
```

### Node

```javascript
const ta = require('wickra');
const tsc = new ta.ThreeSoldiersOrCrows();
```

## Interpretation

- **Three White Soldiers.** Three consecutive strong-buy bars
  signal sustained buyer dominance. Most often seen at the start
  of a new uptrend (off a base) — the canonical continuation
  signal.
- **Three Black Crows.** Mirror — sustained seller dominance,
  often at the start of a new downtrend.

Less useful at the end of an already-extended move (overbought /
oversold contexts) — soldiers near a 52-week high are usually a
distribution warning, not a continuation.

## Common pitfalls

- **Trading at the end of a long run.** Pattern's edge is on
  *initiating* trends, not extending them.
- **Tolerating weak bodies.** Many lazy implementations skip the
  body-size check and fire on three consecutive small-body green
  bars — those are not soldiers, they're indecision in a slow drift.

## References

Steve Nison, *Japanese Candlestick Charting Techniques* (1991),
Chapter 7.

## See also

- [Indicator-MorningEveningStar](Indicator-MorningEveningStar) —
  three-bar reversal sibling.
- [Indicator-Engulfing](Indicator-Engulfing) — two-bar
  high-conviction reversal.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

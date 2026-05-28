# Hanging Man

> Single-bar bearish reversal pattern: small body near the top with
> a long lower wick. Same physical shape as a Hammer, but
> semantically bearish when it appears at the *top* of an uptrend.
> Wickra's `HangingMan` is the bearish-context detector.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Candlestick Patterns                                             |
| Input type          | `Candle`                                                         |
| Output type         | `f64` — `-1.0` if pattern detected, `0.0` otherwise              |
| Output range        | `{-1, 0}`                                                        |
| Default parameters  | none                                                             |
| Warmup period       | `1`                                                              |
| Interpretation      | Top-rejection pattern; bearish in an uptrend context             |

## Formula

Identical shape predicate as [Indicator-Hammer](Indicator-Hammer)
(small body at top, long lower wick), but with output sign flipped to
-1.0 to reflect the bearish reading. See
`crates/wickra-core/src/indicators/hanging_man.rs`.

## Parameters

None.

## Inputs / Outputs

`Indicator<Input = Candle, Output = f64>`.

## Warmup

`warmup_period() == 1`.

## Edge cases

- **Same as Hammer.** Wickra emits separate Hammer / HangingMan
  detectors so the caller doesn't have to context-dispatch.
- **Reset.** No state.

## Examples

### Rust

```rust
use wickra::{Candle, HangingMan, Indicator};
let mut hm = HangingMan::new();
```

### Python

```python
import wickra as ta
hm = ta.HangingMan()
```

### Node

```javascript
const ta = require('wickra');
const hm = new ta.HangingMan();
```

## Interpretation

Hanging Man in an **uptrend** = topping signal:

- The long lower wick shows sellers tried to push price down during
  the bar — an unusual event in a strong uptrend.
- A close below the Hanging Man's body on the next bar is the
  textbook confirmation.

## Common pitfalls

- **Treating Hanging Man and Hammer as the same indicator.** The
  shape is identical; the context (uptrend vs downtrend) flips the
  meaning. Wickra exposes both as separate indicators so strategy
  code can pick based on its own trend filter.
- **Trading without confirmation.** Hanging Man's solo edge is
  weak; almost all literature recommends a confirming next-bar
  close.

## References

Steve Nison, *Japanese Candlestick Charting Techniques* (1991).

## See also

- [Indicator-Hammer](Indicator-Hammer) — same shape, bullish
  context.
- [Indicator-ShootingStar](Indicator-ShootingStar) — long
  *upper*-wick bearish reversal at the top.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

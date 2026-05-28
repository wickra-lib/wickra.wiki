# Yo-Yo Exit

> Trailing stop anchored to the position's running peak (in a long)
> or trough (in a short) minus / plus `multiplier * ATR(period)`.
> Differs from [`Indicator-VoltyStop`](Indicator-VoltyStop) in
> anchoring to the high-water mark of the trade rather than the
> current close.

## Quick reference

| Item                | Value                                                                |
|---------------------|----------------------------------------------------------------------|
| Family              | Trailing Stops                                                       |
| Input type          | `Candle` (uses `high`, `low`, `close`)                              |
| Output type         | `f64` — the active stop level                                        |
| Output range        | unbounded; tracks the input price scale                              |
| Default parameters  | `atr_period = 14`, `multiplier = 2.0`                                |
| Warmup period       | `atr_period`                                                         |
| Interpretation      | High-water-mark trailing stop; flips on close crossings              |

## Formula

```
on each bar:
  atr = ATR(atr_period)
  if state == long:
      peak = max(peak, high)
      stop = peak - multiplier * atr
      if close < stop: flip to short, trough = low
  else (short):
      trough = min(trough, low)
      stop = trough + multiplier * atr
      if close > stop: flip to long, peak = high
```

The "yo-yo" name comes from the symmetry: the stop is tethered to the
*best* point of the trade so far, not the most-recent close. See
`crates/wickra-core/src/indicators/yoyo_exit.rs`.

## Parameters

| Name         | Type    | Default | Constraint            | Description |
|--------------|---------|---------|-----------------------|-------------|
| `atr_period` | `usize` | `14`    | `> 0`                 | Period for ATR. |
| `multiplier` | `f64`   | `2.0`   | finite, `> 0`         | ATR multiplier defining the stop distance from peak/trough. |

`YoyoExit::classic()` constructs the `(14, 2.0)` default.

## Inputs / Outputs

`Indicator<Input = Candle, Output = f64>`. Python: `float | None`;
Node: `number | null`.

## Warmup

`warmup_period() == atr_period`.

## Edge cases

- **Constant series.** ATR = 0, stop sits at the peak / trough; first
  non-flat bar flips state.
- **Distinction from Volty Stop.** Yo-Yo anchors to the *peak* of the
  trade; Volty Stop anchors to the *close*. Yo-Yo's stop usually sits
  further from the close in a strong trend.
- **Reset.** Clears ATR, peak/trough, stop, state.
- **NaN / infinity.** Rejected by `Candle::new` upstream.

## Examples

### Rust

```rust
use wickra::{Candle, Indicator, YoyoExit};
let mut yo = YoyoExit::classic();
```

### Python

```python
import wickra as ta
yo = ta.YoyoExit(14, 2.0)
```

### Node

```javascript
const ta = require('wickra');
const yo = new ta.YoyoExit(14, 2.0);
```

## Interpretation

Yo-Yo Exit gives you the **chandelier-exit semantic** with explicit
state-flipping baked in:

- In a long, the stop ratchets *up* with each new peak; price has to
  fall `multiplier * ATR` from the highest point of the trade to stop
  you out.
- In a short, mirror.

Preferred over Volty Stop when you want the stop to lock in
unrealised gains during impulsive moves — Volty's close-anchored
stop "follows price down" during pullbacks, Yo-Yo's peak-anchored
stop does not.

## Common pitfalls

- **Confusing Yo-Yo with Volty.** Both use `multiplier * ATR`, but
  Yo-Yo's anchor is the trade peak/trough; Volty's is the close.
  Different exit behaviour in pullbacks.
- **Using too-tight `multiplier`.** Below ~1.5 the stop trails so
  close to the high-water mark that any normal-volatility pullback
  triggers it.

## References

The peak-anchored ATR trailing stop is the textbook *Chandelier Exit*
(Charles Le Beau, *Computerized Trading Manual*, 1995). Wickra
distinguishes the bidirectional state-flipping variant as "Yo-Yo Exit"
from the no-flip [Indicator-ChandelierExit](Indicator-ChandelierExit)
to disambiguate the two.

## See also

- [Indicator-ChandelierExit](Indicator-ChandelierExit) — no-flip
  one-direction variant.
- [Indicator-VoltyStop](Indicator-VoltyStop) — close-anchored
  state-flipping variant.
- [Indicator-AtrTrailingStop](Indicator-AtrTrailingStop) — simpler
  scalar-input ATR stop.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

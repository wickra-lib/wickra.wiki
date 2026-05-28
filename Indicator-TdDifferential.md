# TD Differential

> DeMark's bar-pattern reversal signal. Compares the relative
> open-close and high-low positions of the current bar against the
> previous two bars to flag potential trend reversals. Emits a
> signed signal: positive for buy reversal, negative for sell, zero
> for no signal.

## Quick reference

| Item                | Value                                                       |
|---------------------|-------------------------------------------------------------|
| Family              | DeMark                                                      |
| Input type          | `Candle` (uses `open`, `high`, `low`, `close`)              |
| Output type         | `f64` — `+1.0` buy signal, `-1.0` sell signal, `0.0` none   |
| Output range        | `{-1, 0, +1}`                                                |
| Default parameters  | none                                                        |
| Warmup period       | `3`                                                         |
| Interpretation      | Trend-reversal candidate on bars where the OHLC mix tilts   |

## Formula

Buy Differential fires when, on three consecutive bars:

```
bar_t:    close_t < close_{t-1}   (a down-close)
bar_t-1:  close_{t-1} < close_{t-2}
plus relationships between
  (high_t - close_t) > (close_t - low_t)            -- bar tilts upper
  (close_t - low_t)  > (close_{t-1} - low_{t-1})    -- buying pressure rising
```

Sell Differential is the mirror. See
`crates/wickra-core/src/indicators/td_differential.rs` for the
exact predicate; the rule set takes ~10 lines and corresponds to
DeMark's "TD Differential" pattern.

## Parameters

None. `TdDifferential::new()` takes no arguments.

## Inputs / Outputs

`Indicator<Input = Candle, Output = f64>`. Python: `float | None`;
Node: `number | null`.

## Warmup

`warmup_period() == 3`. Need three bars to evaluate the predicate.

## Edge cases

- **Differential rarely fires.** This is by design — DeMark designed
  it as a high-conviction signal that only emits on specific
  three-bar configurations.
- **Reset.** Clears the 3-bar buffer.
- **NaN / infinity.** Rejected by `Candle::new` upstream.

## Examples

### Rust

```rust
use wickra::{Candle, Indicator, TdDifferential};
let mut td = TdDifferential::new();
if let Some(sig) = td.update(candle) {
    if sig > 0.5 { /* buy differential */ }
    if sig < -0.5 { /* sell differential */ }
}
```

### Python

```python
import wickra as ta
td = ta.TdDifferential()
```

### Node

```javascript
const ta = require('wickra');
const td = new ta.TdDifferential();
```

## Interpretation

Differential is a **bar-pattern reversal flag**:

- **+1.** The last three bars satisfy DeMark's buy-differential
  template; momentum on the current bar shifted toward buyers despite
  a down close.
- **−1.** Mirror — sell differential.
- **0.** No reversal-template match on the current bar.

Use as a confirmation overlay on TD Sequential / Combo: a Differential
of +1 on a bar near Sequential's Setup 9 / Countdown 13 strengthens
the buy case.

## Common pitfalls

- **Treating absence-of-signal as bearish.** 0 just means the bar
  did not satisfy the template; the market context is unchanged.
- **Backtesting without volume confirmation.** DeMark's published
  results consistently note Differential's edge concentrates on bars
  with above-average volume.

## References

Tom DeMark, *The New Science of Technical Analysis* (1994), Chapter 9.

## See also

- [Indicator-TdSequential](Indicator-TdSequential) — main DeMark
  exhaustion system.
- [Indicator-TdPressure](Indicator-TdPressure) — volume-aware DeMark
  oscillator.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

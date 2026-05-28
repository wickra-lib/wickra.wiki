# HiLo Activator

> Robert Krausz's two-state trailing stop. Trails the rolling
> `period`-bar high while the system is short, and the rolling
> `period`-bar low while it's long; flips state when the close
> crosses the active stop.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Trailing Stops                                                   |
| Input type          | `Candle` (uses `high`, `low`, `close`)                          |
| Output type         | `f64` — the current active stop level                            |
| Output range        | unbounded; tracks the input price scale                          |
| Default parameters  | `period = 3`                                                     |
| Warmup period       | `period`                                                         |
| Interpretation      | Stop level for the active position; flips on close crossings     |

## Formula

```
state = long | short
on each bar:
  high_n = max(high over last `period` bars)
  low_n  = min(low  over last `period` bars)

  if state == long:
      stop = low_n
      if close < stop:   state = short
  else (short):
      stop = high_n
      if close > stop:   state = long
emit stop
```

The default `period = 3` is Krausz's published value for daily-bar
trend-following. See `crates/wickra-core/src/indicators/hilo_activator.rs`.

## Parameters

| Name     | Type    | Default | Constraint | Description |
|----------|---------|---------|------------|-------------|
| `period` | `usize` | `3`     | `> 0`      | Rolling-window length for the high / low envelope. |

`HiLoActivator::classic()` constructs the 3-period default.

## Inputs / Outputs

`Indicator<Input = Candle, Output = f64>`. Python returns
`float | None`; Node returns `number | null`.

## Warmup

`warmup_period() == period`. The first emitted value comes once
`period` bars have been ingested.

## Edge cases

- **Constant series.** Stop converges to the constant price and
  state never flips.
- **Gap through stop.** A bar that gaps below the long stop flips the
  state immediately on that bar; the next bar trails the new short
  stop from the rolling high.
- **Reset.** Clears the rolling window and state cache.
- **NaN / infinity.** Rejected by `Candle::new` upstream.

## Examples

### Rust

```rust
use wickra::{Candle, HiLoActivator, Indicator};
let mut hl = HiLoActivator::classic();
for (i, (h, l, c)) in [(105.0, 100.0, 103.0), (107.0, 102.0, 106.0),
                       (108.0, 104.0, 105.0), (107.5, 103.0, 104.0)].iter().enumerate() {
    let cd = Candle::new(*c, *h, *l, *c, 1.0, i as i64).unwrap();
    if let Some(stop) = hl.update(cd) {
        println!("bar {i}: stop = {}", stop);
    }
}
```

### Python

```python
import wickra as ta
hl = ta.HiLoActivator(3)
# Drives stop levels per bar; flips on close crossings.
```

### Node

```javascript
const ta = require('wickra');
const hl = new ta.HiLoActivator(3);
```

## Interpretation

HiLo is a **regime-aware** trailing stop:

- **Long state.** Stop sits below at the rolling `period`-low. A close
  *below* the stop flips to short.
- **Short state.** Stop sits above at the rolling `period`-high. A
  close *above* flips to long.

Useful as a no-decision-needed system exit — the indicator tells you
both where the stop is and which side of the market you should be on.

## Common pitfalls

- **`period = 1`.** Stop equals the previous bar's high/low,
  flipping on every minor reversal — too tight for any real trend.
- **Comparing the stop to intrabar prices.** The state-flip uses the
  *close*; intrabar prints below the long stop don't flip the state
  until the bar closes.

## References

Robert Krausz, *A W.D. Gann Treasure Discovered* (1998) describes the
HiLo activator as part of his Gann-derived day-trading system.

## See also

- [Indicator-SuperTrend](Indicator-SuperTrend) — ATR-anchored
  alternative state-flipping trailing stop.
- [Indicator-Psar](Indicator-Psar) — acceleration-factor trailing stop.
- [Indicator-ChandelierExit](Indicator-ChandelierExit) — ATR
  trailing stop without state flips.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

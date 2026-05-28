# Donchian Stop

> Donchian-channel-based trailing stop: the long stop is the rolling
> `period`-bar low; the short stop is the rolling `period`-bar high.
> No state-flip — caller decides which side they're on and reads the
> matching field.

## Quick reference

| Item                | Value                                                              |
|---------------------|--------------------------------------------------------------------|
| Family              | Trailing Stops                                                     |
| Input type          | `Candle` (uses `high`, `low`)                                     |
| Output type         | `DonchianStopOutput { long_stop, short_stop: f64 }`                |
| Output range        | unbounded; `short_stop ≥ long_stop`                                |
| Default parameters  | `period = 10`                                                      |
| Warmup period       | `period`                                                           |
| Interpretation      | Donchian-style trailing stop for both long and short positions     |

## Formula

```
long_stop  = min(low  over last `period` bars)
short_stop = max(high over last `period` bars)
```

That's it — both stops are the simple rolling extremes. See
`crates/wickra-core/src/indicators/donchian_stop.rs`.

## Parameters

| Name     | Type    | Default | Constraint | Description |
|----------|---------|---------|------------|-------------|
| `period` | `usize` | `10`    | `> 0`      | Rolling-window length for the low / high envelope. |

`DonchianStop::classic()` constructs the 10-period default.

## Inputs / Outputs

`Indicator<Input = Candle, Output = DonchianStopOutput>`. Python: 2-tuple
`(long_stop, short_stop)` with NaN on warmup; Node:
`{ longStop, shortStop } | null`.

## Warmup

`warmup_period() == period`.

## Edge cases

- **Constant series.** Both stops collapse to the constant price.
- **Asymmetric window** — if you want a tighter stop than entry
  trigger, use a smaller `period`; if you want looser, larger.
- **Reset.** Clears the rolling window.
- **NaN / infinity.** Rejected by `Candle::new` upstream.

## Examples

### Rust

```rust
use wickra::{Candle, DonchianStop, Indicator};
let mut ds = DonchianStop::classic();
```

### Python

```python
import wickra as ta
ds = ta.DonchianStop(10)
```

### Node

```javascript
const ta = require('wickra');
const ds = new ta.DonchianStop(10);
```

## Interpretation

Donchian Stop is the **Turtle Traders' classic exit**: a long
position is stopped out on a break of the rolling 10-bar low; a
short position on a break of the rolling 10-bar high.

Unlike `HiLoActivator` and `VoltyStop`, there is no automatic
flip — the indicator is informational, and the caller picks which
side they're on. Pair with an entry signal (e.g.
`Donchian` for breakout entries, where the same channel high/low
acts as the entry trigger 20-period and the exit at 10-period).

## Common pitfalls

- **Trailing the same period for entry and exit.** The Turtles used
  a 20-bar entry channel and a 10-bar exit channel — same indicator
  used at two different lookbacks. Using the same period for both
  creates symmetric whipsaw.
- **Comparing to `Donchian` (bands).** `Donchian` emits both bands
  as upper / lower references for breakout entries. `DonchianStop`
  emits the same data but with `long_stop`/`short_stop` semantics
  for stop placement — same numbers, different mental model.

## References

Richard Dennis & William Eckhardt's *Turtle Traders* system (1983)
documented in Curtis Faith's *Way of the Turtle* (2007). 10-bar exit
channel is the original Turtle exit parameter.

## See also

- [Indicator-Donchian](Indicator-Donchian) — the same envelope as
  an entry-band indicator.
- [Indicator-HiLoActivator](Indicator-HiLoActivator) — state-flipping
  variant of the same envelope concept.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

# TD Sequential

> The full Tom DeMark Sequential indicator: a Setup count followed by
> a Countdown count. Setup runs the 9-bar momentum-exhaustion gate,
> Countdown then runs a separate 13-bar confirmation; together a
> completed Sequential is the canonical DeMark exhaustion signal.

## Quick reference

| Item                | Value                                                                                       |
|---------------------|---------------------------------------------------------------------------------------------|
| Family              | DeMark                                                                                      |
| Input type          | `Candle` (uses `high`, `low`, `close`)                                                      |
| Output type         | `TdSequentialOutput { setup, countdown: i32 }` (signed: positive = buy side, negative = sell) |
| Output range        | `setup ∈ [-setup_target, setup_target]`, `countdown ∈ [-countdown_target, countdown_target]` |
| Default parameters  | `setup_lookback=4`, `setup_target=9`, `countdown_lookback=2`, `countdown_target=13`         |
| Warmup period       | `max(setup_lookback, countdown_lookback) + 1`                                               |
| Interpretation      | Completed buy (setup=9, countdown=13) or sell (-9, -13) signals momentum exhaustion         |

## Formula

Setup phase — same as [Indicator-TdSetup](Indicator-TdSetup):

```
if close[t] < close[t - setup_lookback]:  buy_setup_streak += 1
if close[t] > close[t - setup_lookback]:  sell_setup_streak += 1
```

Once `buy_setup_streak == setup_target` (9), the Countdown phase
arms. From the next bar:

```
if close[t] <= low[t - countdown_lookback]:   buy_countdown += 1
if close[t] >= high[t - countdown_lookback]:  sell_countdown += 1
```

Countdown completes at `countdown_target` (13). See
`crates/wickra-core/src/indicators/td_sequential.rs`.

## Parameters

| Name                 | Type    | Default | Description |
|----------------------|---------|---------|-------------|
| `setup_lookback`     | `usize` | `4`     | Setup-phase close-vs-close lookback. |
| `setup_target`       | `usize` | `9`     | Setup-phase target count (Setup 9). |
| `countdown_lookback` | `usize` | `2`     | Countdown-phase close-vs-high/low lookback. |
| `countdown_target`   | `usize` | `13`    | Countdown-phase target count (Countdown 13). |

`TdSequential::classic()` constructs `(4, 9, 2, 13)`.

## Inputs / Outputs

`Indicator<Input = Candle, Output = TdSequentialOutput>`.
`TdSequentialOutput` carries `setup: i32` and `countdown: i32`,
both signed (positive = buy-side counts, negative = sell-side).
Python returns a `(setup, countdown)` 2-tuple per bar; Node returns
`{ setup, countdown } | null`.

## Warmup

`warmup_period() == max(setup_lookback, countdown_lookback) + 1` —
fundamentally the same close-buffer requirement as TD Setup, just
with both lookbacks available.

## Edge cases

- **Setup completes before Countdown can arm.** Buy Setup 9 arms Buy
  Countdown; if a sell-side momentum bar then prints, the Buy Setup
  counter doesn't reset, but Buy Countdown's bars don't increment
  either. Countdown only counts bars that satisfy its own condition.
- **Countdown interrupted.** Countdown counts can sit at a partial
  value (e.g. 7/13) across many bars while waiting for the next
  qualifying close.
- **Reset.** Clears both setup and countdown streaks.

## Examples

### Rust

```rust
use wickra::{Candle, Indicator, TdSequential};
let mut td = TdSequential::classic();
if let Some(o) = td.update(candle) {
    if o.countdown == 13 {
        // buy-side Countdown complete - exhaustion signal
    }
    if o.countdown == -13 {
        // sell-side Countdown complete
    }
}
```

### Python

```python
import wickra as ta
td = ta.TdSequential()
```

### Node

```javascript
const ta = require('wickra');
const td = new ta.TdSequential();
```

## Interpretation

DeMark's full Sequential is the **gold-standard exhaustion indicator**:

- **Buy Setup 9 → Buy Countdown 13.** Capitulation-grade oversold —
  high-conviction long mean-reversion signal.
- **Sell Setup 9 → Sell Countdown 13.** Mirror — distribution
  topping signal.
- **Setup 9 without Countdown 13.** Momentum extreme but not the
  full DeMark setup-and-cool-off pattern. Still tradable as a
  short-term reversal setup, just with lower historical hit rate.

## Common pitfalls

- **Trading on Setup 9 alone.** Setup 9 is the gate, Countdown 13 is
  the entry. Mixing them up halves the signal's edge.
- **Resetting Countdown manually on session boundaries.** Sequential
  is bar-stream agnostic; it does not need (or want) a session
  reset.

## References

Tom DeMark, *The New Science of Technical Analysis* (1994). The full
treatment with all edge-case rules (recycle, deferred countdown,
etc.) is in *DeMark on Day Trading Options* (1999).

## See also

- [Indicator-TdSetup](Indicator-TdSetup) — Setup-only variant.
- [Indicator-TdCountdown](Indicator-TdCountdown) — Countdown-only
  variant.
- [Indicator-TdCombo](Indicator-TdCombo) — faster-Countdown variant.
- [Indicator-TdLines](Indicator-TdLines) — TDST support/resistance
  lines.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

# TD Setup

> Tom DeMark's Setup count: the running streak length of consecutive
> closes below the close `lookback` bars ago (buy setup) or above
> (sell setup). Caps at `target` to mark the "completed setup" event
> — classic configuration is `(4, 9)`: today's close vs four bars
> ago, target of nine in a row.

## Quick reference

| Item                | Value                                                              |
|---------------------|--------------------------------------------------------------------|
| Family              | DeMark                                                             |
| Input type          | `Candle` (uses `close`)                                            |
| Output type         | `f64` — signed setup count (positive = buy, negative = sell, 0 = none) |
| Output range        | bounded; `-target ≤ count ≤ target`                                |
| Default parameters  | `lookback = 4`, `target = 9`                                       |
| Warmup period       | `lookback + 1`                                                     |
| Interpretation      | Capped 1-9 count of momentum-extension days; 9-bar completion is a setup signal |

## Formula

```
on each bar:
  if close[t] < close[t - lookback]:
      buy_streak  += 1; sell_streak = 0
  elif close[t] > close[t - lookback]:
      sell_streak += 1; buy_streak  = 0
  else:
      buy_streak = sell_streak = 0
  buy_streak  = min(buy_streak,  target)
  sell_streak = min(sell_streak, target)
emit: +buy_streak  if buy_streak  > 0
      -sell_streak if sell_streak > 0
      0            otherwise
```

A streak of 9 consecutive closes lower than the close 4 bars ago is
the classic *buy setup* completion. See
`crates/wickra-core/src/indicators/td_setup.rs`.

## Parameters

| Name       | Type    | Default | Constraint | Description |
|------------|---------|---------|------------|-------------|
| `lookback` | `usize` | `4`     | `> 0`      | How many bars back the close is compared against. |
| `target`   | `usize` | `9`     | `> 0`      | Streak length where the setup is considered complete (count caps here). |

`TdSetup::classic()` constructs `(4, 9)`.

## Inputs / Outputs

`Indicator<Input = Candle, Output = f64>`. Python: `float | None`; Node:
`number | null`.

## Warmup

`warmup_period() == lookback + 1`. The first comparison needs at least
`lookback + 1` closes in the buffer.

## Edge cases

- **Equal close to `lookback` ago.** Resets both streaks to 0 (a tie
  breaks the streak, matching the textbook DeMark spec).
- **Cap reached.** Once `buy_streak == target`, further qualifying
  bars hold the count at `target`; the streak only resets on a
  reversal.
- **Reset.** Clears the close buffer and both streaks.
- **NaN / infinity.** Rejected by `Candle::new` upstream.

## Examples

### Rust

```rust
use wickra::{Candle, Indicator, TdSetup};
let mut td = TdSetup::classic();
// Feed candles; setup count emits per bar.
```

### Python

```python
import wickra as ta
td = ta.TdSetup(4, 9)
```

### Node

```javascript
const ta = require('wickra');
const td = new ta.TdSetup(4, 9);
```

## Interpretation

The 9-bar Setup is DeMark's most-cited indicator:

- **Buy Setup 9 (i.e. output reaches +9).** Nine consecutive closes
  below the close 4 bars ago — a deeply oversold momentum
  exhaustion. Classic mean-reversion long.
- **Sell Setup 9 (−9).** Mirror.
- **Setup interrupted before 9.** Count resets; momentum still going.

Setup is the **gate** that opens before Countdown ([Indicator-TdSequential](Indicator-TdSequential))
can start running.

## Common pitfalls

- **Treating Setup as a tradable signal alone.** Setup is the
  pre-condition for Countdown — DeMark traders wait for Countdown
  13 to enter, not Setup 9.
- **Customising the (4, 9) defaults blindly.** Other (lookback,
  target) pairs (e.g. (4, 5) for faster signals) exist but are not
  DeMark-canonical and aren't extensively backtested in the
  literature.

## References

Tom DeMark, *The New Science of Technical Analysis* (1994), Chapter
2: TD Sequential / TD Setup.

## See also

- [Indicator-TdSequential](Indicator-TdSequential) — Setup +
  Countdown bundle.
- [Indicator-TdCountdown](Indicator-TdCountdown) — the 13-bar
  follow-up.
- [Indicator-TdCombo](Indicator-TdCombo) — alternative
  faster-Countdown variant.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

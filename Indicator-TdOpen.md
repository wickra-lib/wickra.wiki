# TD Open

> DeMark's Open Range break signal. Fires `+1` when the current
> bar's open is **below** the previous bar's low and the close
> recovers above the previous low (failed gap-down), `-1` for the
> mirror (failed gap-up), `0` otherwise. Acts as a one-bar
> reversal-from-gap signal.

## Quick reference

| Item                | Value                                                         |
|---------------------|---------------------------------------------------------------|
| Family              | DeMark                                                        |
| Input type          | `Candle` (uses `open`, `low`, `high`, `close`)                |
| Output type         | `f64` — `+1.0`, `-1.0`, or `0.0`                              |
| Output range        | `{-1, 0, +1}`                                                  |
| Default parameters  | none                                                          |
| Warmup period       | `2`                                                           |
| Interpretation      | Gap-and-recover reversal signal                               |

## Formula

```
buy_signal  = (open_t < low_{t-1})  AND (close_t > low_{t-1})
sell_signal = (open_t > high_{t-1}) AND (close_t < high_{t-1})
```

A bar that gapped against the prevailing trend and then closed back
into the previous bar's range is a *rejected gap* — DeMark's
classic single-bar reversal pattern. See
`crates/wickra-core/src/indicators/td_open.rs`.

## Parameters

None. `TdOpen::new()` takes no arguments.

## Inputs / Outputs

`Indicator<Input = Candle, Output = f64>`. Python: `float | None`;
Node: `number | null`.

## Warmup

`warmup_period() == 2`. Needs the previous bar's high / low.

## Edge cases

- **No gap.** If `open_t` is inside `[low_{t-1}, high_{t-1}]`, the
  indicator returns 0 regardless of the close.
- **Gap and continue.** A gap-down that closes below the previous
  low does *not* trigger — only failed gaps trigger.
- **Reset.** Clears the previous-bar cache.
- **NaN / infinity.** Rejected by `Candle::new` upstream.

## Examples

### Rust

```rust
use wickra::{Candle, Indicator, TdOpen};
let mut td = TdOpen::new();
```

### Python

```python
import wickra as ta
td = ta.TdOpen()
```

### Node

```javascript
const ta = require('wickra');
const td = new ta.TdOpen();
```

## Interpretation

TD Open is the **gap-failure reversal signal**:

- **+1 (buy).** Bar gapped below previous low but closed above it —
  the down-gap was rejected. Long bias for the next bar.
- **-1 (sell).** Bar gapped above previous high but closed below it
  — the up-gap was rejected. Short bias for the next bar.
- **0.** No gap, or the gap continued; neutral.

Most useful on liquid intraday markets where gaps are frequent
(opening prints, post-news bars).

## Common pitfalls

- **Treating any gap-down close as a TD Open signal.** The signal
  requires the close to *recover above* the previous low — a gap
  followed by a continuation lower does not qualify.

## References

Tom DeMark, *DeMark on Day Trading Options* (1999), Chapter 4.

## See also

- [Indicator-TdDifferential](Indicator-TdDifferential) — sibling
  bar-pattern reversal flag.
- [Indicator-TdSequential](Indicator-TdSequential) — multi-bar
  exhaustion context.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

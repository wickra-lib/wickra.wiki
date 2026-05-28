# TD Lines (TDST)

> TD Setup Trend (TDST) lines: the support and resistance levels
> formed by the *true low* below a buy setup or the *true high*
> above a sell setup. Acts as a regime trigger — price breaking
> through TDST resistance confirms a continuation of the bullish
> regime; breaking the TDST support confirms bearish continuation.

## Quick reference

| Item                | Value                                                                |
|---------------------|----------------------------------------------------------------------|
| Family              | DeMark                                                               |
| Input type          | `Candle` (uses `high`, `low`, `close`)                              |
| Output type         | `TdLinesOutput { resistance, support: f64 }` (`NaN` until first setup completes) |
| Output range        | unbounded; tracks input price scale                                  |
| Default parameters  | `lookback = 4`, `target = 9`                                         |
| Warmup period       | `lookback + 1`                                                       |
| Interpretation      | TDST resistance break = bullish continuation; TDST support break = bearish |

## Formula

```
on every completed buy setup (Setup 9):
    TDST resistance = max(true_high) of the nine setup bars
on every completed sell setup:
    TDST support    = min(true_low)  of the nine setup bars
```

Both lines are static between setup completions and persist until
the next completion of the same side. `NaN` until the first setup of
the corresponding side has completed. See
`crates/wickra-core/src/indicators/td_lines.rs`.

## Parameters

| Name       | Type    | Default | Description |
|------------|---------|---------|-------------|
| `lookback` | `usize` | `4`     | Setup-phase close-vs-close lookback. |
| `target`   | `usize` | `9`     | Setup target count. |

`TdLines::classic()` constructs `(4, 9)`.

## Inputs / Outputs

`Indicator<Input = Candle, Output = TdLinesOutput>`. Python: 2-tuple
`(resistance, support)`; Node: `{ resistance, support } | null`.

## Warmup

`warmup_period() == lookback + 1`. The first bar with non-`NaN`
output comes after the first completed setup.

## Edge cases

- **`NaN` until first setup.** Both `resistance` and `support`
  initialise to `NaN`; downstream code should mask them out.
- **Reset.** Clears the running TDST lines.

## Examples

### Rust

```rust
use wickra::{Candle, Indicator, TdLines};
let mut tdl = TdLines::classic();
let o = tdl.update(candle).unwrap();
if !o.resistance.is_nan() && candle.close > o.resistance {
    // bullish TDST break
}
```

### Python

```python
import wickra as ta
tdl = ta.TdLines()
```

### Node

```javascript
const ta = require('wickra');
const tdl = new ta.TdLines();
```

## Interpretation

TDST lines are the **regime confirmation** layer of the DeMark
toolkit:

- **Price breaks above the TDST resistance** that formed after a buy
  setup → buy-side regime continues. The Setup-9 reversal signal
  was false.
- **Price breaks below the TDST support** that formed after a sell
  setup → sell-side regime continues; the Setup-9 reversal signal
  was false.

Use TDST as a filter on TD Sequential / TD Combo exhaustion signals:
take the signal only if price is *between* the TDST lines (range
context), skip it if price has already broken through (trend
context).

## Common pitfalls

- **Treating the lines as moving.** They're snapshots at the
  setup-completion bar — static until the next setup of the same
  side completes.
- **Forgetting that resistance and support come from *different*
  side setups.** TDST resistance = buy-setup truehigh; TDST support
  = sell-setup truelow. Don't compare them as a symmetric channel.

## References

Tom DeMark, *The New Science of Technical Analysis* (1994).

## See also

- [Indicator-TdSetup](Indicator-TdSetup) — setup that creates the
  TDST lines.
- [Indicator-TdSequential](Indicator-TdSequential) — paired
  Setup+Countdown system.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

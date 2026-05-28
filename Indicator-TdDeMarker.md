# TD DeMarker

> Tom DeMark's oscillator. Compares rolling sums of "DeMax"
> (high above previous high) against "DeMin" (low below previous low)
> to produce a 0-1 bounded momentum oscillator. Conceptually similar to
> RSI but built from extreme-bar comparisons rather than close-to-close
> differences.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | DeMark                                                           |
| Input type          | `Candle` (uses `high`, `low`)                                   |
| Output type         | `f64`                                                            |
| Output range        | `[0, 1]`                                                         |
| Default parameters  | `period = 14`                                                    |
| Warmup period       | `period + 1`                                                     |
| Interpretation      | Above 0.7 = overbought; below 0.3 = oversold                     |

## Formula

```
demax_t = max(high_t - high_{t-1}, 0)
demin_t = max(low_{t-1} - low_t, 0)

DeMarker = sum(demax over period) /
           (sum(demax over period) + sum(demin over period))
```

A 0-1 bounded oscillator: 1 = pure new-high streak; 0 = pure
new-low streak; 0.5 = balanced. See
`crates/wickra-core/src/indicators/td_demarker.rs`.

## Parameters

| Name     | Type    | Default | Constraint | Description |
|----------|---------|---------|------------|-------------|
| `period` | `usize` | `14`    | `> 0`      | Rolling-sum window. |

## Inputs / Outputs

`Indicator<Input = Candle, Output = f64>`. Python: `float | None`;
Node: `number | null`.

## Warmup

`warmup_period() == period + 1`. The first `demax`/`demin`
calculation needs a previous bar; the rolling sum then needs `period`
of those.

## Edge cases

- **Both DeMax and DeMin sums zero.** Indicator returns 0.5 by
  convention (matches DeMark's published rule for the all-flat case).
- **Constant series.** `demax = demin = 0` every bar → indicator =
  0.5.
- **Reset.** Clears the high/low buffer and both rolling sums.
- **NaN / infinity.** Rejected by `Candle::new` upstream.

## Examples

### Rust

```rust
use wickra::{Candle, Indicator, TdDeMarker};
let mut td = TdDeMarker::new(14)?;
```

### Python

```python
import wickra as ta
td = ta.TdDeMarker(14)
```

### Node

```javascript
const ta = require('wickra');
const td = new ta.TdDeMarker(14);
```

## Interpretation

- **DeMarker > 0.7.** Recent action dominated by new highs —
  overbought, look for distribution.
- **DeMarker < 0.3.** Recent action dominated by new lows —
  oversold, look for accumulation.
- **Crossings of 0.5.** Trend-strength changes; less actionable than
  the extremes.

Often used together with TD Sequential — DeMarker hitting an
extreme provides oscillator confirmation for a Sequential
exhaustion signal.

## Common pitfalls

- **Confusing DeMarker with RSI.** Both are 0-1 oscillators but
  DeMarker is built on high/low extensions (extreme-bar
  comparisons), RSI on close-to-close differences. They diverge in
  high-wick markets.

## References

Tom DeMark, *The New Science of Technical Analysis* (1994), Chapter 4.

## See also

- [Indicator-Rsi](Indicator-Rsi) — close-based momentum oscillator.
- [Indicator-TdRei](Indicator-TdRei) — DeMark's Range Expansion
  Index, narrower 5-bar oscillator.
- [Indicator-TdSequential](Indicator-TdSequential) — paired
  Setup+Countdown system.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

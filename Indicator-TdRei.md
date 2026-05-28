# TD REI (Range Expansion Index)

> DeMark's Range Expansion Index. A short-window (default 5 bar)
> oscillator that conditionally weights the high/low expansions of
> each bar — bars where the high or low has not expanded relative to
> the recent baseline are zero-weighted — then normalises the signed
> expansion to a -100..+100 range.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | DeMark                                                           |
| Input type          | `Candle` (uses `high`, `low`, `close`)                          |
| Output type         | `f64`                                                            |
| Output range        | `[-100, +100]`                                                   |
| Default parameters  | `period = 5`                                                     |
| Warmup period       | `period + 7` (conditional weights need a 7-bar baseline)         |
| Interpretation      | Above +60 = overbought; below −60 = oversold; near 0 = neutral   |

## Formula

For each bar within the window:

```
condition_up = (high_t >= max(close_{t-2}, close_{t-3}))    -- expansion up
condition_dn = (low_t  <= min(close_{t-2}, close_{t-3}))    -- expansion down

w = 1 if (condition_up AND high_t >= low_{t-5} AND high_t >= low_{t-6})
    AND (condition_dn AND low_t <= high_{t-5} AND low_t <= high_{t-6})
else 0

numerator   = sum over period: w * ((high_t - high_{t-2}) + (low_t - low_{t-2}))
denominator = sum over period: w * (abs(high_t - high_{t-2}) + abs(low_t - low_{t-2}))

REI = 100 * numerator / denominator     (0 if denominator == 0)
```

The conditional weighting filters out bars that don't represent a
"genuine" range expansion. See
`crates/wickra-core/src/indicators/td_rei.rs`.

## Parameters

| Name     | Type    | Default | Constraint | Description |
|----------|---------|---------|------------|-------------|
| `period` | `usize` | `5`     | `> 0`      | Rolling-sum window. Most DeMark literature uses 5. |

`TdRei::classic()` constructs the 5-period default.

## Inputs / Outputs

`Indicator<Input = Candle, Output = f64>`. Python: `float | None`;
Node: `number | null`.

## Warmup

`warmup_period() == period + 7`. The 7-bar lag is the maximum
look-back inside the conditional-weight check (low_{t-5}, low_{t-6}
etc.).

## Edge cases

- **All weights zero.** Indicator returns 0.0 (neutral). Common in
  ranging markets where neither high nor low has expanded.
- **Pure expansion up.** All weighted differences positive → REI
  approaches +100.
- **Reset.** Clears the rolling buffers.

## Examples

### Rust

```rust
use wickra::{Candle, Indicator, TdRei};
let mut rei = TdRei::classic();
```

### Python

```python
import wickra as ta
rei = ta.TdRei(5)
```

### Node

```javascript
const ta = require('wickra');
const rei = new ta.TdRei(5);
```

## Interpretation

REI is the **short-window momentum oscillator** in the DeMark toolbox:

- **REI > +60.** Recent range expansion has been dominated by new
  highs — overbought.
- **REI < −60.** Range expansion dominated by new lows — oversold.
- **Persistent zero readings.** No genuine range expansion in
  either direction; the market is consolidating.

Some DeMark traders use REI > +45 / < −45 as a precondition for
TD Sequential signals — REI confirms the momentum context.

## Common pitfalls

- **Comparing REI to RSI thresholds.** Different scales (-100..+100
  vs 0..100) and different "neutral" points (0 vs 50).

## References

Tom DeMark, *The New Science of Technical Analysis* (1994), Chapter
4: Range Expansion Index.

## See also

- [Indicator-TdDeMarker](Indicator-TdDeMarker) — wider-window
  DeMark momentum oscillator.
- [Indicator-TdPressure](Indicator-TdPressure) — volume-aware
  DeMark momentum sibling.
- [Indicator-Rsi](Indicator-Rsi) — close-based momentum analogue.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

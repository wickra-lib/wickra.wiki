# TD Range Projection

> DeMark's projection of the next bar's high and low based on the
> previous bar's OHLC. Three classical projection formulas (TD-style)
> blended into a single high / low estimate per bar — used as
> support/resistance targets one bar ahead.

## Quick reference

| Item                | Value                                                                |
|---------------------|----------------------------------------------------------------------|
| Family              | DeMark                                                               |
| Input type          | `Candle` (uses `open`, `high`, `low`, `close`)                       |
| Output type         | `TdRangeProjectionOutput { high, low: f64 }`                         |
| Output range        | unbounded; tracks price scale                                        |
| Default parameters  | none                                                                 |
| Warmup period       | `1`                                                                  |
| Interpretation      | Next-bar high / low target derived from previous-bar OHLC            |

## Formula

For each bar `t` the indicator emits the **projected high/low for
bar t+1** based on bar `t`'s OHLC relationships. The projection
selector mirrors the [Indicator-DemarkPivots](Indicator-DemarkPivots)
conditional:

```
if close < open:   high_proj = (H + 2*L + C) / 2 - L;  low_proj = (H + 2*L + C) / 2 - H
elif close > open: high_proj = (2*H + L + C) / 2 - L;  low_proj = (2*H + L + C) / 2 - H
else:              high_proj = (H + L + 2*C) / 2 - L;  low_proj = (H + L + 2*C) / 2 - H
```

See `crates/wickra-core/src/indicators/td_range_projection.rs`.

## Parameters

None. `TdRangeProjection::new()` takes no arguments.

## Inputs / Outputs

`Indicator<Input = Candle, Output = TdRangeProjectionOutput>`. Python:
`(high, low)` tuple; Node: `{ high, low } | null`.

## Warmup

`warmup_period() == 1`. Emits a projection from the very first bar.

## Edge cases

- **Doji (`close == open`).** Uses the third branch.
- **`H == L` (single-print).** Range collapse — projection equals
  the close.
- **Reset.** Stateless beyond the cached last projection.

## Examples

### Rust

```rust
use wickra::{Candle, Indicator, TdRangeProjection};
let mut p = TdRangeProjection::new();
let bar = Candle::new(100.0, 105.0, 95.0, 102.0, 10.0, 0).unwrap();
let o = p.update(bar).unwrap();
println!("next high target: {}, low target: {}", o.high, o.low);
```

### Python

```python
import wickra as ta
p = ta.TdRangeProjection()
```

### Node

```javascript
const ta = require('wickra');
const p = new ta.TdRangeProjection();
```

## Interpretation

A simple intraday targeting tool:

- The projected high is a *reversal-zone* for upside continuation.
- The projected low is a *reversal-zone* for downside continuation.
- The direction-of-bar conditional makes the projection asymmetric —
  a strong-up close projects a higher high than a flat close on the
  same range.

Often paired with [Indicator-DemarkPivots](Indicator-DemarkPivots)
for confluence: targets near the projected high align with the R1
pivot.

## Common pitfalls

- **Treating projections as guaranteed levels.** They're statistical
  expectations from the previous bar's OHLC shape, not commitments.
  Realised bars routinely overshoot or undershoot the projection.

## References

Tom DeMark, *DeMark on Day Trading Options* (1999), Chapter 8.

## See also

- [Indicator-DemarkPivots](Indicator-DemarkPivots) — same
  conditional logic for pivot levels.
- [Indicator-TdRiskLevel](Indicator-TdRiskLevel) — Sequential-aware
  protective stop level.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

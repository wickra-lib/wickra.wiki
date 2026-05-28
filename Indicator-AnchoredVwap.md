# Anchored VWAP

> Volume-Weighted Average Price computed from a user-defined
> anchor point forward (start of session, news event, etc.). Same
> formula as cumulative VWAP, but the cumulative sums start fresh
> at the anchor rather than at the indicator's first bar.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Volume                                                           |
| Input type          | `Candle` (uses `high`, `low`, `close`, `volume`)                |
| Output type         | `f64`                                                            |
| Output range        | unbounded; tracks price scale                                    |
| Default parameters  | none — caller drives the anchor via `reset()`                    |
| Warmup period       | `1`                                                              |
| Interpretation      | VWAP since the user-defined anchor; intraday or event-anchored   |

## Formula

```
typical = (high + low + close) / 3
on each bar since anchor:
   cum_pv += typical * volume
   cum_v  += volume
   AVWAP = cum_pv / cum_v
```

The anchor is set by calling `reset()` — the caller is responsible
for driving the reset at the event-of-interest. See
`crates/wickra-core/src/indicators/anchored_vwap.rs`.

## Parameters

None.

## Inputs / Outputs

`Indicator<Input = Candle, Output = f64>`.

## Warmup

`warmup_period() == 1`.

## Edge cases

- **Zero cumulative volume.** Indicator emits `NaN` until any
  non-zero-volume bar is seen.
- **Reset.** Clears cum_pv and cum_v — the next bar becomes the
  new anchor.
- **NaN / infinity.** Rejected by `Candle::new` upstream.

## Examples

### Rust

```rust
use wickra::{AnchoredVwap, Candle, Indicator};
let mut avw = AnchoredVwap::new();
// caller resets on a session boundary, news event, etc.
avw.reset();
// feed candles after the anchor
```

### Python

```python
import wickra as ta
avw = ta.AnchoredVwap()
```

### Node

```javascript
const ta = require('wickra');
const avw = new ta.AnchoredVwap();
```

## Interpretation

Anchored VWAP is the **session-mean-price** computed from any
caller-chosen reference point:

- **Anchor at session open.** Identical to standard intraday VWAP.
- **Anchor at major news event.** AVWAP shows the volume-weighted
  average traded price since the news — a tactical "have buyers
  defended the news price?" reference.
- **Anchor at swing low / high.** Treats the swing point as the
  trade reference; price above AVWAP = buyers in control of the
  swing.

## Common pitfalls

- **Forgetting to reset.** Without an explicit anchor, AVWAP grows
  unbounded over the indicator's lifetime — same as a running
  cumulative VWAP. The whole point is the caller resets.
- **Anchoring on the *current* bar.** AVWAP is the average up to
  the current bar including the current bar; anchoring "before"
  the current move requires resetting at least one bar before.

## References

Brian Shannon, *Anchored VWAP* (2009).

## See also

- [Indicator-Vwap](Indicator-Vwap) — cumulative-from-construction
  baseline.
- [Indicator-RollingVwap](Indicator-RollingVwap) — sliding-window
  alternative.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

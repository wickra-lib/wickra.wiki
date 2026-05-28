# Rolling VWAP

> Volume-Weighted Average Price over a **rolling window**, rather
> than cumulative-from-construction. Always reflects the
> volume-weighted average of the last `period` bars.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Volume                                                           |
| Input type          | `Candle` (uses `high`, `low`, `close`, `volume`)                |
| Output type         | `f64`                                                            |
| Output range        | unbounded; tracks price scale                                    |
| Default parameters  | `period`                                                         |
| Warmup period       | `period`                                                         |
| Interpretation      | Rolling-window volume-weighted mean price                        |

## Formula

```
typical_t = (high_t + low_t + close_t) / 3
RollingVwap = Σ (typical * volume) over period  /  Σ volume over period
```

See `crates/wickra-core/src/indicators/vwap.rs` (alongside the
cumulative VWAP).

## Parameters

| Name     | Type    | Default | Constraint | Description |
|----------|---------|---------|------------|-------------|
| `period` | `usize` | none    | `> 0`      | Rolling window. |

## Inputs / Outputs

`Indicator<Input = Candle, Output = f64>`.

## Warmup

`warmup_period() == period`.

## Edge cases

- **Zero total volume in window.** Returns the previous value
  (carry) or `NaN` if no value has been emitted yet.
- **Reset.** Clears the window.

## Examples

### Rust

```rust
use wickra::{Candle, Indicator, RollingVwap};
let mut rv = RollingVwap::new(20)?;
```

### Python

```python
import wickra as ta
rv = ta.RollingVwap(20)
```

### Node

```javascript
const ta = require('wickra');
const rv = new ta.RollingVwap(20);
```

## Interpretation

Rolling VWAP is the **bounded-window** alternative to cumulative
VWAP:

- Reflects only the last `period` bars — adapts to recent
  trading regimes.
- Avoids the "ancient bar dominance" problem of
  cumulative-from-construction VWAP on multi-day series.
- Acts as dynamic support/resistance similar to a moving average
  but volume-weighted.

## Common pitfalls

- **Comparing rolling VWAP to session VWAP.** They will diverge
  during the session — rolling VWAP de-weights early bars as they
  slide out of the window; session VWAP doesn't.

## References

VWAP is a CFTC-defined institutional execution benchmark; the
rolling variant is a common practitioner adaptation.

## See also

- [Indicator-Vwap](Indicator-Vwap) — cumulative-from-construction
  baseline.
- [Indicator-AnchoredVwap](Indicator-AnchoredVwap) —
  caller-anchored variant.
- [Indicator-VwapStdDevBands](Indicator-VwapStdDevBands) — VWAP
  with stddev envelope.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

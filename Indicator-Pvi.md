# Positive Volume Index (PVI)

> Mirror of [Indicator-Nvi](Indicator-Nvi): cumulative index that
> only adjusts on **up-volume** days. Tracks the price movement
> attributable to "the crowd" — defined as the days when volume
> rises.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Volume                                                           |
| Input type          | `Candle`                                                         |
| Output type         | `f64` (cumulative index)                                          |
| Output range        | starts at 1000; ratchets with price action on up-volume bars     |
| Default parameters  | none                                                              |
| Warmup period       | `1`                                                              |
| Interpretation      | PVI vs its EMA(255) = crowd-money confirmation                    |

## Formula

```
PVI_0 = 1000
on each bar t:
  if volume_t > volume_{t-1}:
      PVI_t = PVI_{t-1} * (close_t / close_{t-1})
  else:
      PVI_t = PVI_{t-1}
```

See `crates/wickra-core/src/indicators/pvi.rs`.

## Parameters

None.

## Inputs / Outputs

`Indicator<Input = Candle, Output = f64>`.

## Warmup

`warmup_period() == 1`.

## Edge cases

- **Equal-volume bars.** Treated as "not higher" — PVI unchanged.
- **Reset.** Restarts at 1000.

## Examples

### Rust

```rust
use wickra::{Candle, Indicator, Pvi};
let mut pvi = Pvi::new();
```

### Python

```python
import wickra as ta
pvi = ta.Pvi()
```

### Node

```javascript
const ta = require('wickra');
const pvi = new ta.Pvi();
```

## Interpretation

PVI is the **opposite** of NVI:

- **PVI above its 255-day EMA.** Crowd money is bullish; consistent
  with bull-market regimes.
- **PVI below its 255-day EMA.** Crowd money is selling.

Norman Fosback's research: PVI is less reliable than NVI as a
"smart-money proxy" — high-volume days often coincide with retail
chasing rather than institutional accumulation.

## Common pitfalls

- **Treating PVI and NVI as redundant.** They emit different
  series — PVI on up-volume days, NVI on down-volume. Both
  together cover the full bar history.

## References

Paul L. Dysart (1936); Norman Fosback, *Stock Market Logic* (1976).

## See also

- [Indicator-Nvi](Indicator-Nvi) — down-volume sibling.
- [Indicator-Obv](Indicator-Obv) — all-bars cumulative volume.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

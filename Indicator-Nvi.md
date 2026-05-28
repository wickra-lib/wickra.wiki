# Negative Volume Index (NVI)

> Cumulative index that only adjusts on **down-volume** days
> (volume lower than the previous bar). Tracks the price movement
> attributable to "smart money" — defined as the trading days when
> volume drops.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Volume                                                           |
| Input type          | `Candle`                                                         |
| Output type         | `f64` (cumulative index)                                          |
| Output range        | starts at 1000 (or similar); ratchets up/down with price action   |
| Default parameters  | none                                                              |
| Warmup period       | `1`                                                              |
| Interpretation      | NVI vs its EMA(255) = smart-money confirmation                    |

## Formula

```
NVI_0 = 1000
on each bar t:
  if volume_t < volume_{t-1}:
      NVI_t = NVI_{t-1} * (close_t / close_{t-1})
  else:
      NVI_t = NVI_{t-1}
```

See `crates/wickra-core/src/indicators/nvi.rs`.

## Parameters

None.

## Inputs / Outputs

`Indicator<Input = Candle, Output = f64>`.

## Warmup

`warmup_period() == 1`.

## Edge cases

- **Equal volume bars.** Treated as "not lower" — NVI unchanged.
- **Reset.** Restarts at 1000.
- **NaN / infinity.** Rejected by `Candle::new` upstream.

## Examples

### Rust

```rust
use wickra::{Candle, Indicator, Nvi};
let mut nvi = Nvi::new();
```

### Python

```python
import wickra as ta
nvi = ta.Nvi()
```

### Node

```javascript
const ta = require('wickra');
const nvi = new ta.Nvi();
```

## Interpretation

NVI tracks **down-volume days only** — the days institutional
"smart money" supposedly accumulates / distributes:

- **NVI above its 255-day EMA.** Smart-money is bullish — bullish
  context.
- **NVI below its 255-day EMA.** Smart-money bearish.

Norman Fosback's published research suggested NVI above its
255-EMA correlated with bull markets ~95% of the time on the S&P.

## Common pitfalls

- **NVI on instruments without meaningful volume.** Crypto and FX
  index products have unreliable volume — NVI is essentially noise.

## References

Paul L. Dysart, *Wall Street's Sentiment Indicator* (1936).
Norman Fosback, *Stock Market Logic* (1976) systematised the
"NVI vs 255-EMA" rule.

## See also

- [Indicator-Pvi](Indicator-Pvi) — opposite-volume sibling.
- [Indicator-Obv](Indicator-Obv) — simpler cumulative-volume.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

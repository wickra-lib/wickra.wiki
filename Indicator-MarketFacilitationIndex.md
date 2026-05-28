# Market Facilitation Index (MFI)

> Bill Williams' Market Facilitation Index. Measures "how much
> price moved per unit of volume" — `(high - low) / volume`. Tells
> you whether volume is being absorbed efficiently (lots of price
> move per share) or wastefully (lots of shares, little move).

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Volume                                                           |
| Input type          | `Candle` (uses `high`, `low`, `volume`)                         |
| Output type         | `f64`                                                            |
| Output range        | `[0, +∞)`                                                         |
| Default parameters  | none                                                              |
| Warmup period       | `1`                                                              |
| Interpretation      | Price-per-volume — efficiency of price discovery                  |

## Formula

```
MFI = (high - low) / volume     (0 if volume == 0)
```

See `crates/wickra-core/src/indicators/market_facilitation_index.rs`.

## Parameters

None.

## Inputs / Outputs

`Indicator<Input = Candle, Output = f64>`.

## Warmup

`warmup_period() == 1`.

## Edge cases

- **Zero volume.** Returns 0 (no division-by-zero).
- **Reset.** No state.

## Examples

### Rust

```rust
use wickra::{Candle, Indicator, MarketFacilitationIndex};
let mut mfi = MarketFacilitationIndex::new();
```

### Python

```python
import wickra as ta
mfi = ta.MarketFacilitationIndex()
```

### Node

```javascript
const ta = require('wickra');
const mfi = new ta.MarketFacilitationIndex();
```

## Interpretation

Williams uses MFI in a 4-state "MFI + volume" matrix:

| Bar shape | Volume | Interpretation |
|---|---|---|
| MFI up | Volume up | "Green" — strong trend |
| MFI down | Volume up | "Fade" — heavy volume, no progress |
| MFI up | Volume down | "Fake" — low volume rally, suspect |
| MFI down | Volume down | "Squat" — low volume, market disinterest |

The classifications drive Williams' entry / exit logic in *Trading
Chaos*.

## Common pitfalls

- **Comparing MFI across assets.** Price scale and volume scale
  both matter — MFI on \$70k BTC isn't comparable to MFI on a
  \$10 stock.

## References

Bill Williams, *Trading Chaos* (1995).

## See also

- [Indicator-EaseOfMovement](Indicator-EaseOfMovement) —
  conceptually related volume-vs-range measure.
- [Indicator-Vwap](Indicator-Vwap) — volume-weighted price level.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

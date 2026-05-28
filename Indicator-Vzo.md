# Volume Zone Oscillator (VZO)

> Buff Pelz Dormeier's VZO. Normalises an EMA-smoothed "signed
> volume" by an EMA of absolute volume, returning a bounded
> oscillator on `[-100, +100]`. Visualises whether buy or sell
> volume dominates.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Volume                                                           |
| Input type          | `Candle`                                                         |
| Output type         | `f64`                                                            |
| Output range        | `[-100, +100]`                                                   |
| Default parameters  | `period` (Dormeier default 14)                                    |
| Warmup period       | `period`                                                         |
| Interpretation      | > 0 = buy-volume dominant, < 0 = sell-volume; ±60 = extreme       |

## Formula

```
signed_volume = volume_t if close_t > close_{t-1} else -volume_t
VP = EMA(signed_volume, period)
TV = EMA(volume, period)
VZO = 100 * VP / TV         (0 if TV == 0)
```

See `crates/wickra-core/src/indicators/vzo.rs`.

## Parameters

| Name     | Type    | Default | Constraint | Description |
|----------|---------|---------|------------|-------------|
| `period` | `usize` | none    | `> 0`      | EMA period. |

## Inputs / Outputs

`Indicator<Input = Candle, Output = f64>`.

## Warmup

`warmup_period() == period`.

## Edge cases

- **Flat close.** Treated as 0 (no signed volume).
- **Zero EMA(volume).** Returns 0.
- **Reset.** Clears both EMAs.

## Examples

### Rust

```rust
use wickra::{Candle, Indicator, Vzo};
let mut vzo = Vzo::new(14)?;
```

### Python

```python
import wickra as ta
vzo = ta.Vzo(14)
```

### Node

```javascript
const ta = require('wickra');
const vzo = new ta.Vzo(14);
```

## Interpretation

VZO classifies the **volume regime**:

- **VZO > +60.** Strong bullish — buy volume dominates by 60%+.
- **VZO > +40.** Bullish bias.
- **VZO between -40 and +40.** Neutral / consolidation.
- **VZO < -40.** Bearish bias.
- **VZO < -60.** Strong bearish.

Dormeier published it as a 4-quadrant trend / momentum filter to
pair with price-action signals.

## Common pitfalls

- **Treating zero crossings as instant signals.** VZO is smoothed
  with an EMA — its zero crossings lag price; pair with a faster
  trend signal.

## References

Buff Pelz Dormeier, *Investing with Volume Analysis* (2011).

## See also

- [Indicator-Obv](Indicator-Obv) — simpler cumulative-volume.
- [Indicator-VolumeOscillator](Indicator-VolumeOscillator) —
  fast-vs-slow volume MA difference.
- [Indicator-Tsv](Indicator-Tsv) — Time Segmented Volume.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

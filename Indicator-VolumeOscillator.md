# Volume Oscillator

> Percentage difference between a fast and slow moving average of
> volume. Highlights volume regime changes (spike days vs quiet
> days) independent of price.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Volume                                                           |
| Input type          | `Candle` (uses `volume`)                                         |
| Output type         | `f64`                                                            |
| Output range        | unbounded; usually `[-50, +100]` percent                          |
| Default parameters  | `fast = 5`, `slow = 10` typical                                   |
| Warmup period       | `slow`                                                           |
| Interpretation      | > 0 = volume rising vs baseline; < 0 = volume drying up           |

## Formula

```
fast_ma = SMA(volume, fast)
slow_ma = SMA(volume, slow)
VO = 100 * (fast_ma - slow_ma) / slow_ma         (0 if slow_ma == 0)
```

See `crates/wickra-core/src/indicators/volume_oscillator.rs`.

## Parameters

| Name   | Type    | Default | Constraint | Description |
|--------|---------|---------|------------|-------------|
| `fast` | `usize` | none    | `> 0`      | Fast volume MA period. |
| `slow` | `usize` | none    | `> 0`      | Slow volume MA period. Should be > `fast`. |

## Inputs / Outputs

`Indicator<Input = Candle, Output = f64>`.

## Warmup

`warmup_period() == slow`.

## Edge cases

- **Zero slow volume MA.** Returns 0 (no division-by-zero).
- **Reset.** Clears both MA buffers.

## Examples

### Rust

```rust
use wickra::{Candle, Indicator, VolumeOscillator};
let mut vo = VolumeOscillator::new(5, 10)?;
```

### Python

```python
import wickra as ta
vo = ta.VolumeOscillator(5, 10)
```

### Node

```javascript
const ta = require('wickra');
const vo = new ta.VolumeOscillator(5, 10);
```

## Interpretation

VO is the **volume-regime indicator**:

- **> 0.** Recent volume is above the longer-term baseline —
  participation increasing. Confirming for trend signals.
- **< 0.** Volume drying up — trend running on fumes.

Used as a *filter* on price-based signals: trend entries during
positive VO regimes have higher follow-through; mean-reversion
entries during negative VO regimes are higher-probability.

## Common pitfalls

- **Mismatched periods.** `fast >= slow` makes the oscillator
  ≤ 0 always or noise — pick `fast = 0.5 * slow`-ish for typical
  responsiveness.

## References

Standard volume-MA-difference oscillator; documented in
*Trading on Volume* by Jacobs (2001).

## See also

- [Indicator-Obv](Indicator-Obv) — cumulative volume sibling.
- [Indicator-Kvo](Indicator-Kvo) — price+volume composite.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

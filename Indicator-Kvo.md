# Klinger Volume Oscillator (KVO)

> Stephen Klinger's volume-momentum oscillator. Combines the trend
> direction of typical price with volume to produce a signed force
> measure; smoothed by two EMAs (fast and slow) and reported as
> their difference.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Volume                                                           |
| Input type          | `Candle`                                                         |
| Output type         | `f64`                                                            |
| Output range        | unbounded; reads relative to its own zero line                    |
| Default parameters  | `fast = 34`, `slow = 55` (canonical Klinger)                      |
| Warmup period       | `slow`                                                            |
| Interpretation      | Volume-momentum; zero crossings = trend turns; divergences = warnings |

## Formula

```
tp_t = (high + low + close) / 3
trend = +1 if tp_t > tp_{t-1} else -1
dm = high - low
cm = cm_{t-1} + dm if trend unchanged, else dm + dm_{t-1}
vf = volume * trend * abs((2 * dm / cm) - 1) * 100

KVO = EMA(vf, fast) - EMA(vf, slow)
```

See `crates/wickra-core/src/indicators/kvo.rs`.

## Parameters

| Name   | Type    | Default | Constraint | Description |
|--------|---------|---------|------------|-------------|
| `fast` | `usize` | none    | `> 0`      | Fast EMA period. |
| `slow` | `usize` | none    | `> 0`      | Slow EMA period. Should be > `fast`. |

`Kvo::classic()` constructs `(34, 55)`.

## Inputs / Outputs

`Indicator<Input = Candle, Output = f64>`.

## Warmup

`warmup_period() == slow`.

## Edge cases

- **Zero volume.** vf = 0, KVO continues smoothing prior values.
- **`cm == 0`.** Force value clamps to 0.
- **Reset.** Clears the EMA states and trend tracking.

## Examples

### Rust

```rust
use wickra::{Candle, Indicator, Kvo};
let mut k = Kvo::classic();
```

### Python

```python
import wickra as ta
k = ta.Kvo(34, 55)
```

### Node

```javascript
const ta = require('wickra');
const k = new ta.Kvo(34, 55);
```

## Interpretation

KVO is the **MACD-style** zero-line volume oscillator:

- **KVO > 0.** Volume-weighted force is bullish.
- **KVO < 0.** Bearish.
- **Zero crossings.** Trend turns confirmed by volume.
- **Divergences.** Price making new high while KVO does not → bear
  warning; mirror for bull.

## Common pitfalls

- **Without volume data.** Crypto/FX index products often have
  unreliable volume — KVO degenerates to noise. Use price-based
  alternatives.

## References

Stephen Klinger, "The Klinger Volume Oscillator", *Stocks &
Commodities* 1997.

## See also

- [Indicator-Obv](Indicator-Obv) — simpler cumulative volume.
- [Indicator-VolumeOscillator](Indicator-VolumeOscillator) —
  fast-vs-slow volume MA difference.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

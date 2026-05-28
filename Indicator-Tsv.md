# Time Segmented Volume (TSV)

> Worden Brothers' TSV. A volume-weighted close-vs-prev-close
> momentum measure summed over `period` bars. Distinguishes
> accumulation (positive TSV) from distribution (negative).

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Volume                                                           |
| Input type          | `Candle`                                                         |
| Output type         | `f64`                                                            |
| Output range        | unbounded                                                        |
| Default parameters  | `period` (Worden default 18)                                      |
| Warmup period       | `period`                                                         |
| Interpretation      | Volume-weighted close-change sum; > 0 accumulation, < 0 distribution |

## Formula

```
delta_t = close_t - close_{t-1}
flow_t  = delta_t * volume_t
TSV = Σ flow_t   over period
```

See `crates/wickra-core/src/indicators/tsv.rs`.

## Parameters

| Name     | Type    | Default | Constraint | Description |
|----------|---------|---------|------------|-------------|
| `period` | `usize` | none    | `> 0`      | Rolling sum window. Worden's published default is 18. |

## Inputs / Outputs

`Indicator<Input = Candle, Output = f64>`.

## Warmup

`warmup_period() == period`.

## Edge cases

- **Zero volume bars.** Contribute 0; don't reset the sum.
- **Reset.** Clears the rolling buffer.
- **NaN / infinity.** Rejected by `Candle::new` upstream.

## Examples

### Rust

```rust
use wickra::{Candle, Indicator, Tsv};
let mut tsv = Tsv::new(18)?;
```

### Python

```python
import wickra as ta
tsv = ta.Tsv(18)
```

### Node

```javascript
const ta = require('wickra');
const tsv = new ta.Tsv(18);
```

## Interpretation

TSV combines **close-momentum and volume**:

- **TSV > 0 and rising.** Accumulation — high-volume up-closes
  outweigh high-volume down-closes.
- **TSV < 0 and falling.** Distribution.
- **TSV ≈ 0.** No net pressure.
- **Divergences with price** are the canonical Worden signal:
  price making new highs while TSV does not = bearish warning.

Lives in proprietary TC2000 charting software as a flagship
indicator; here as an open-source streaming-first port.

## Common pitfalls

- **Mismatching period.** Worden's 18 is calibrated to daily bars
  for stocks; intraday or crypto needs re-tuning.

## References

Worden Brothers, *TeleChart 2000* documentation.

## See also

- [Indicator-Obv](Indicator-Obv) — simpler cumulative-volume.
- [Indicator-Kvo](Indicator-Kvo) — Klinger Volume Oscillator
  alternative.
- [Indicator-Vzo](Indicator-Vzo) — Volume Zone Oscillator.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

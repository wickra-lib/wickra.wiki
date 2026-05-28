# TD Pressure

> DeMark's volume-weighted momentum oscillator. Rolling
> `period`-bar accumulation of `(close - open) * volume` normalised
> by the total volume × range over the window. The volume weighting
> distinguishes momentum bars with conviction from low-volume drift.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | DeMark                                                           |
| Input type          | `Candle` (uses `open`, `high`, `low`, `close`, `volume`)        |
| Output type         | `f64`                                                            |
| Output range        | `[0, 100]`                                                       |
| Default parameters  | `period = 5`                                                     |
| Warmup period       | `period`                                                         |
| Interpretation      | Above ~70 = buying pressure dominant; below ~30 = selling        |

## Formula

```
pressure_t = ((close_t - open_t) * volume_t) / (high_t - low_t)    (clamped if h==l)

TD Pressure = 100 * (sum(pressure_t) over period) /
              (sum(volume_t) over period)
```

Bars with a strong close-vs-open move and high volume push the
indicator up; bars with low volume or a tight body contribute
little. See `crates/wickra-core/src/indicators/td_pressure.rs`.

## Parameters

| Name     | Type    | Default | Constraint | Description |
|----------|---------|---------|------------|-------------|
| `period` | `usize` | `5`     | `> 0`      | Rolling-sum window. |

## Inputs / Outputs

`Indicator<Input = Candle, Output = f64>`. Python: `float | None`;
Node: `number | null`.

## Warmup

`warmup_period() == period`.

## Edge cases

- **Doji bars (`high == low`).** Skipped (their `pressure_t`
  contribution would be undefined — the divide guard returns 0).
- **Zero-volume bars.** Contribute 0 to both numerator and
  denominator; the denominator-zero case returns 0.
- **Reset.** Clears the rolling sums.
- **NaN / infinity.** Rejected by `Candle::new` upstream.

## Examples

### Rust

```rust
use wickra::{Candle, Indicator, TdPressure};
let mut tp = TdPressure::new(5)?;
```

### Python

```python
import wickra as ta
tp = ta.TdPressure(5)
```

### Node

```javascript
const ta = require('wickra');
const tp = new ta.TdPressure(5);
```

## Interpretation

TD Pressure is the **volume-confirmed momentum oscillator**:

- **> 70.** Buying pressure dominates the window — uptrend or strong
  rally context.
- **< 30.** Selling pressure dominates — downtrend or capitulation.
- **Divergence with price.** Price making new highs but TD Pressure
  retreating from 70 toward 50 = momentum fading despite price
  advance — a divergence signal in the spirit of OBV / Chaikin
  Money Flow.

Pair with TD Sequential for full DeMark confirmation: a Sequential
exhaustion plus a TD Pressure extreme on the opposite side is a
high-conviction reversal setup.

## Common pitfalls

- **Treating it as a momentum indicator on no-volume markets.**
  Crypto and FX index products often have unreliable volume data —
  TD Pressure becomes noisy. Use `Rsi` instead on those.

## References

Tom DeMark, *DeMark on Day Trading Options* (1999), Chapter 6.

## See also

- [Indicator-TdDeMarker](Indicator-TdDeMarker) — non-volume DeMark
  oscillator.
- [Indicator-Obv](Indicator-Obv) — simpler volume-confirmation
  baseline.
- [Indicator-ChaikinMoneyFlow](Indicator-ChaikinMoneyFlow) —
  volume-weighted alternative.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

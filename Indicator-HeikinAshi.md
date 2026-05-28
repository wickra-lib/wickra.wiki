# Heikin-Ashi

> Japanese candle-smoothing transform. Each Heikin-Ashi candle's OHLC
> is a recursive average of the previous Heikin-Ashi candle and the
> current real candle, producing a smoother chart where the noise of
> single-bar reversals is filtered out.

## Quick reference

| Item                | Value                                                                       |
|---------------------|-----------------------------------------------------------------------------|
| Family              | Ichimoku & Charts                                                           |
| Input type          | `Candle` (uses `open`, `high`, `low`, `close`)                              |
| Output type         | `HeikinAshiOutput { open, high, low, close: f64 }`                          |
| Output range        | unbounded; tracks the input price scale                                     |
| Default parameters  | none — no configurable parameter                                            |
| Warmup period       | `1` (seeded from the first bar's `(open + close) / 2`)                      |
| Interpretation      | Smoothed candles; persistent series of same-direction HA candles = trend    |

## Formula

For each input candle:

```
ha_close = (open + high + low + close) / 4
ha_open  = (prev_ha_open + prev_ha_close) / 2     (first bar: (open + close) / 2)
ha_high  = max(high, ha_open, ha_close)
ha_low   = min(low,  ha_open, ha_close)
```

The recursion means each Heikin-Ashi candle "remembers" the previous
HA values, smoothing transient noise away. See
`crates/wickra-core/src/indicators/heikin_ashi.rs`.

## Parameters

None. `HeikinAshi::new()` takes no arguments.

## Inputs / Outputs

```rust
impl Indicator for HeikinAshi {
    type Input = Candle;
    type Output = HeikinAshiOutput;
}
```

`HeikinAshiOutput` carries four `f64` fields — `open`, `high`, `low`,
`close`. Python returns a 4-tuple per bar (or 2-D ndarray with four
columns in batch). Node returns
`{ open, high, low, close } | null`.

## Warmup

`warmup_period() == 1`. The very first bar produces a defined HA
candle by seeding `ha_open` from `(open + close) / 2` instead of the
recursive `(prev_ha_open + prev_ha_close) / 2`.

## Edge cases

- **First bar.** Seed convention is `ha_open = (open + close) / 2`;
  all four fields are well-defined from the very first input.
- **Constant series.** `ha_open` converges to the constant price
  geometrically; the `ha_high` / `ha_low` are clamped to the same
  price.
- **Reset.** `reset()` clears the previous HA-open / HA-close pair so
  the next bar reseeds from `(open + close) / 2` again.
- **NaN / infinity.** Rejected by `Candle::new` upstream.

## Examples

### Rust

```rust
use wickra::{Candle, HeikinAshi, Indicator};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut ha = HeikinAshi::new();
    let bars = [
        Candle::new(100.0, 102.0, 99.0, 101.0, 10.0, 0)?,
        Candle::new(101.0, 103.0, 100.0, 102.0, 10.0, 1)?,
        Candle::new(102.0, 102.5, 100.5, 101.0, 10.0, 2)?,
    ];
    for b in bars {
        let o = ha.update(b).expect("HA emits on every input");
        println!(
            "ha_open={:.2}  ha_high={:.2}  ha_low={:.2}  ha_close={:.2}",
            o.open, o.high, o.low, o.close,
        );
    }
    Ok(())
}
```

### Python

```python
import numpy as np
import wickra as ta

ha = ta.HeikinAshi()
o = np.array([100.0, 101.0, 102.0])
h = np.array([102.0, 103.0, 102.5])
l = np.array([ 99.0, 100.0, 100.5])
c = np.array([101.0, 102.0, 101.0])
print(ha.batch(o, h, l, c))   # (3, 4) ndarray
```

### Node

```javascript
const ta = require('wickra');
const ha = new ta.HeikinAshi();
const out = ha.batch(openArr, highArr, lowArr, closeArr);
// Float64Array packing 4 values per bar
```

## Interpretation

Heikin-Ashi is not a signal generator on its own — it's a chart
representation. The two patterns most traders look for:

- **Same-colour streak.** A run of green (close > open) HA candles
  with no upper wick = strong uptrend; a run of red with no lower
  wick = strong downtrend.
- **Doji / small body.** When the HA body shrinks and wicks appear on
  both sides, the trend is exhausting — common entry signal for
  reversal traders.

Because HA smooths out single-bar reversals, it lags real-candle entries
by 1-2 bars but cuts whipsaw noise dramatically. Pair with real-candle
volume (`Obv`, `Cmf`) for confirmation.

## Common pitfalls

- **Trading HA candles like real candles.** A pullback that's invisible
  on the HA chart can still stop you out in the real market — entries
  / exits must be placed against the real OHLC, not the HA OHLC.
- **Computing HA on already-smoothed data.** Feeding HA candles
  back through HA again produces over-smoothed noise that lags the
  real market by 3-5 bars.
- **Comparing across resampled timeframes.** A 1-day HA candle is
  not the daily aggregation of 5-minute HA candles — the recursion
  depends on the exact bar sequence and breaks under resampling.

## References

Heikin-Ashi (平均足, *average bar*) was developed by Munehisa Homma in
the 18th century alongside the rest of Japanese candlestick analysis
and popularised in the West by Steve Nison's *Beyond Candlesticks*
(1994).

## See also

- [Indicator-Ichimoku](Indicator-Ichimoku) — paired chart-system
  companion in the same family.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

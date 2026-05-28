# ZigZag

> Percentage-retracement swing detector. Marks confirmed swing highs
> and lows whenever the close has moved at least `threshold` (e.g.
> 5%) against the prevailing swing direction. Used as the canonical
> input to harmonic-pattern and Elliott-Wave detectors.

## Quick reference

| Item                | Value                                                                       |
|---------------------|-----------------------------------------------------------------------------|
| Family              | Pivots & S/R                                                                |
| Input type          | `Candle` (uses `close`)                                                     |
| Output type         | `ZigZagOutput { price: Option<f64>, is_high: Option<bool> }`                |
| Output range        | unbounded; emitted prices come from the swing-extreme close                 |
| Default parameters  | `threshold` is required; common values are `0.03` to `0.10`                 |
| Warmup period       | `1`                                                                         |
| Interpretation      | Swing high / swing low confirmations, used for trend structure and patterns |

## Formula

```
state = direction (up or down) + last extreme price `p_ext`
on each close c:
  if direction == up:
      if c > p_ext: p_ext = c            (extend the swing up)
      elif c < p_ext * (1 - threshold):  (retracement of threshold from p_ext)
          emit (price = p_ext, is_high = true)  -- confirm the swing high
          direction = down
          p_ext = c
  else (direction == down):
      if c < p_ext: p_ext = c
      elif c > p_ext * (1 + threshold):
          emit (price = p_ext, is_high = false)
          direction = up
          p_ext = c
```

The threshold is interpreted as a **fraction**, so `0.05` means
"reverse when the close has moved 5% against the current swing
extreme". A swing isn't confirmed until the threshold is breached on
the *retracement* side; emissions therefore lag the actual extreme by
however many bars the retracement takes. See
`crates/wickra-core/src/indicators/zig_zag.rs`.

## Parameters

| Name        | Type  | Default | Constraint               | Description |
|-------------|-------|---------|--------------------------|-------------|
| `threshold` | `f64` | none    | finite, in `(0, 1)`      | Fractional reversal threshold. `0.03` = 3% retracement triggers a new swing. Outside `(0, 1)` returns `Error::InvalidPeriod`. |

## Inputs / Outputs

```rust
impl Indicator for ZigZag {
    type Input = Candle;
    type Output = ZigZagOutput;
}
```

`ZigZagOutput` is `{ price: Option<f64>, is_high: Option<bool> }`:
both fields are `None` between confirmations, and become `Some` on
the bar where a swing is confirmed. Python returns a
`(price, is_high)` 2-tuple with NaN-on-None; Node returns
`{ price, isHigh } | null`.

## Warmup

`warmup_period() == 1`. ZigZag is in a "directionless" state until
the first bar — it seeds direction from the first move that breaches
threshold.

## Edge cases

- **Threshold too small.** Below ~0.005 (0.5%) the detector emits a
  new swing almost every bar — fractal-like noise. Use ≥ 1-3% on
  daily bars, ≥ 0.1-0.5% on intraday minute bars.
- **Threshold too large.** Above ~0.20 (20%) the detector hardly
  emits at all on day-trading timeframes. Tune to the typical bar
  range of the asset.
- **Lag.** Confirmation lags the actual extreme by however long the
  retracement takes. ZigZag is therefore inherently a *historical*
  marker, not a real-time signal.
- **Reset.** Clears the swing state; the next close re-seeds
  direction.

## Examples

### Rust

```rust
use wickra::{Candle, Indicator, ZigZag};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut zz = ZigZag::new(0.05)?;          // 5% reversal threshold
    let prices = [100.0, 102.0, 105.0, 110.0, 107.0, 104.0, 100.0, 102.0, 108.0];
    for (i, p) in prices.iter().enumerate() {
        let c = Candle::new(*p, *p, *p, *p, 1.0, i as i64)?;
        if let Some(o) = zz.update(c) {
            if let (Some(px), Some(is_high)) = (o.price, o.is_high) {
                println!("confirmed {} at {}", if is_high { "high" } else { "low" }, px);
            }
        }
    }
    Ok(())
}
```

### Python

```python
import wickra as ta
zz = ta.ZigZag(0.05)
# Drives confirmations once a 5% retracement is seen.
```

### Node

```javascript
const ta = require('wickra');
const zz = new ta.ZigZag(0.05);
// out: { price: number|null, isHigh: boolean|null }
```

## Interpretation

ZigZag points are the **canonical structure** for trend analysis and
pattern detection:

- **Higher highs + higher lows = uptrend.** Confirmed by the sequence
  of ZigZag points alternating.
- **Lower highs + lower lows = downtrend.**
- **Pattern detection.** Most harmonic patterns (Gartley, Bat,
  Butterfly, Crab, Shark, Cypher) and Elliott Wave labels are
  defined on ZigZag points, not raw bars.

Because ZigZag confirms after the fact, it's not directly tradable —
but it makes downstream pattern detectors deterministic, which raw
high/low data does not.

## Common pitfalls

- **Trying to trade ZigZag confirmations directly.** By definition
  the confirmation arrives several bars *after* the extreme — you can
  not enter at the extreme.
- **Comparing ZigZag across symbols without rescaling threshold.** A
  3% threshold is one bar's worth of normal noise on a meme stock but
  a full daily-range move on Treasury futures.
- **Recomputing ZigZag on resampled data.** ZigZag is path-dependent;
  the confirmations on a 5-minute series are not the same as on
  hourly data rolled up to 5-minute resolution.

## References

ZigZag's percentage-retracement formulation has been in TA-Lib since
its earliest releases (early 1990s); the same definition appears in
MetaStock under the name "Zigzag" and in TradingView Pine Script as
`zigzag.new()`.

## See also

- [Indicator-WilliamsFractals](Indicator-WilliamsFractals) —
  alternative fixed-look-ahead pivot detector.
- [Indicator-ClassicPivots](Indicator-ClassicPivots) — static
  intraday pivot levels.
- [Indicator-Chaining](Indicator-Chaining) — feed ZigZag points into
  downstream detectors.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

# A/D Oscillator (Williams)

> Larry Williams' Accumulation / Distribution Oscillator. Looks at
> the position of the close within the bar's range relative to the
> previous close — flags whether buyers (above prev close) or
> sellers (below prev close) dominated each bar.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Volume                                                           |
| Input type          | `Candle` (uses `high`, `low`, `close`)                          |
| Output type         | `f64`                                                            |
| Output range        | unbounded                                                        |
| Default parameters  | none                                                              |
| Warmup period       | `2`                                                              |
| Interpretation      | Per-bar buyer / seller dominance signal                          |

## Formula

```
true_high = max(high_t, close_{t-1})
true_low  = min(low_t,  close_{t-1})

if close_t > close_{t-1}:
    AD = close_t - true_low
elif close_t < close_{t-1}:
    AD = close_t - true_high
else:
    AD = 0
```

See `crates/wickra-core/src/indicators/ad_oscillator.rs`.

## Parameters

None.

## Inputs / Outputs

`Indicator<Input = Candle, Output = f64>`.

## Warmup

`warmup_period() == 2` (needs previous close).

## Edge cases

- **Flat close.** AD = 0; no signal.
- **Reset.** Clears previous-close cache.

## Examples

### Rust

```rust
use wickra::{AdOscillator, Candle, Indicator};
let mut ad = AdOscillator::new();
```

### Python

```python
import wickra as ta
ad = ta.AdOscillator()
```

### Node

```javascript
const ta = require('wickra');
const ad = new ta.AdOscillator();
```

## Interpretation

Positive AD bar = bar closed above previous close with the close
near the bar's high — strong buying. Negative AD bar = close below
previous close near the bar's low — strong selling. Sums of AD
over a window approximate cumulative accumulation/distribution.

Williams' A/D is **bar-level**; for cumulative use
[Indicator-Adl](Indicator-Adl) (Chaikin's running A/D Line).

## References

Larry Williams, *How I Made One Million Dollars Last Year Trading
Commodities* (1973).

## See also

- [Indicator-Adl](Indicator-Adl) — cumulative-volume A/D Line.
- [Indicator-Obv](Indicator-Obv) — simpler running cumulative
  volume.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

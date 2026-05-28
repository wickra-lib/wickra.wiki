# Spinning Top

> Single-bar indecision pattern with a small body and two roughly-
> equal-length wicks on top and bottom. Like a Doji but with a
> visible body — momentum is being contested in both directions.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Candlestick Patterns                                             |
| Input type          | `Candle`                                                         |
| Output type         | `f64` — `+1.0` bullish-bodied spinning top, `-1.0` bearish-bodied, `0.0` none |
| Output range        | `{-1, 0, +1}`                                                    |
| Default parameters  | none                                                             |
| Warmup period       | `1`                                                              |
| Interpretation      | Indecision; possible turn after an extended move                 |

## Formula

```
body        = abs(close - open)
range       = high - low
upper_wick  = high - max(open, close)
lower_wick  = min(open, close) - low

is_spinning =
    body / range <= moderate_body_max         -- body is small (10-30%)
    AND upper_wick >= body                    -- upper wick at least body-sized
    AND lower_wick >= body                    -- lower wick at least body-sized
    AND abs(upper_wick - lower_wick) <= 0.3 * range   -- roughly equal

emit +1.0 if is_spinning AND close > open
     -1.0 if is_spinning AND close < open
     0.0  otherwise
```

The body-size constraint distinguishes Spinning Top from Doji
(body too small) and from regular trend bars (body too large). See
`crates/wickra-core/src/indicators/spinning_top.rs`.

## Parameters

None.

## Inputs / Outputs

`Indicator<Input = Candle, Output = f64>`.

## Warmup

`warmup_period() == 1`.

## Edge cases

- **Doji-thin body.** Filtered out (body too small).
- **Strong-trend bar.** Body too large; not a spinning top.
- **Asymmetric wicks.** One wick much longer than the other → that's
  Hammer / Inverted Hammer / Shooting Star, not Spinning Top.
- **Reset.** No state.

## Examples

### Rust

```rust
use wickra::{Candle, Indicator, SpinningTop};
let mut st = SpinningTop::new();
```

### Python

```python
import wickra as ta
st = ta.SpinningTop()
```

### Node

```javascript
const ta = require('wickra');
const st = new ta.SpinningTop();
```

## Interpretation

Spinning Top after an extended trend = **momentum exhaustion**.
After a long uptrend: the long lower wick shows sellers tested the
downside; the long upper wick shows buyers couldn't hold the high;
the small body says neither side won. Reversal candidate.

In a ranging market: noise. Filter with trend context.

## Common pitfalls

- **Reading Spinning Top sign as direction-of-trade.** The body
  colour is mostly an indication of which side won by a hair on the
  current bar — direction-of-trade should come from the prevailing
  trend context, not the spinning-top body.

## References

Steve Nison, *Japanese Candlestick Charting Techniques* (1991),
Chapter 5.

## See also

- [Indicator-Doji](Indicator-Doji) — thinner-body sibling.
- [Indicator-Hammer](Indicator-Hammer) — asymmetric-wick sibling.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

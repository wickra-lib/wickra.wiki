# Doji

> Single-bar indecision pattern — body is essentially nonexistent
> compared to the bar's range. Direction-less: emits `+1.0` when a
> Doji is detected, `0.0` otherwise.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Candlestick Patterns                                             |
| Input type          | `Candle`                                                         |
| Output type         | `f64` — `+1.0` if pattern detected, `0.0` otherwise              |
| Output range        | `{0, 1}`                                                         |
| Default parameters  | none                                                             |
| Warmup period       | `1`                                                              |
| Interpretation      | Indecision bar — possible turning point                          |

## Formula

```
body = abs(close - open)
range = high - low
emit +1.0 if range > 0 AND body / range <= small_body_threshold
     0.0  otherwise
```

Wickra uses the textbook threshold (body ≤ 10% of range). See
`crates/wickra-core/src/indicators/doji.rs`.

## Parameters

None. `Doji::new()` takes no arguments.

## Inputs / Outputs

`Indicator<Input = Candle, Output = f64>`. Python: `float | None`;
Node: `number | null`.

## Warmup

`warmup_period() == 1`. Single-bar detector — emits on every input.

## Edge cases

- **`high == low`.** Range zero; pattern returns 0 (no defined body
  ratio).
- **Body exactly at threshold.** `<=` inclusive — bars at exactly
  10% body-to-range trigger.
- **Reset.** No internal state; reset is a no-op.

## Examples

### Rust

```rust
use wickra::{Candle, Doji, Indicator};
let mut d = Doji::new();
```

### Python

```python
import wickra as ta
d = ta.Doji()
```

### Node

```javascript
const ta = require('wickra');
const d = new ta.Doji();
```

## Interpretation

A Doji marks a **balance of supply and demand**:

- After an extended uptrend: possible distribution / topping.
- After an extended downtrend: possible accumulation / bottoming.
- In ranging markets: just noise; ignore.

The signal is direction-less — pair with a trend filter or context
indicator (e.g. RSI, ATR) to decide whether the Doji is bullish or
bearish.

## Common pitfalls

- **Treating Doji as a standalone reversal signal.** The pattern is
  a *possibility*, not a confirmation. The next bar's direction
  confirms whether the Doji marked a turn.

## References

Steve Nison, *Japanese Candlestick Charting Techniques* (1991).

## See also

- [Indicator-Hammer](Indicator-Hammer) — directional bottom-pattern
  cousin.
- [Indicator-SpinningTop](Indicator-SpinningTop) — wider-body
  indecision pattern.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

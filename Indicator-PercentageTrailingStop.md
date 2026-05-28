# Percentage Trailing Stop

> Simplest possible trailing stop: the long stop trails `percent`
> below the running maximum input; the short stop trails the running
> minimum + `percent` (mirror). Scalar-input, anchors to closes.

## Quick reference

| Item                | Value                                                                  |
|---------------------|------------------------------------------------------------------------|
| Family              | Trailing Stops                                                         |
| Input type          | `f64` (typically the close price)                                      |
| Output type         | `f64` — the active stop level                                          |
| Output range        | unbounded; tracks the input price scale                                |
| Default parameters  | `percent = 5.0` (= 5%)                                                  |
| Warmup period       | `1`                                                                    |
| Interpretation      | Position-side-agnostic peak-trailing stop at a fixed % gap             |

## Formula

```
on each input x:
  peak = max(peak, x)
  long_stop = peak * (1 - percent / 100)
  emit long_stop
```

Wickra exposes the **long** stop only — for a short you'd negate the
inputs or invert the indicator manually. The stop never moves down
(monotonically non-decreasing). See
`crates/wickra-core/src/indicators/percentage_trailing_stop.rs`.

## Parameters

| Name      | Type  | Default | Constraint           | Description |
|-----------|-------|---------|----------------------|-------------|
| `percent` | `f64` | `5.0`   | finite, `> 0`        | Trailing distance as a percentage (5.0 = 5%, 2.5 = 2.5%). |

`PercentageTrailingStop::classic()` constructs the 5% default.

## Inputs / Outputs

`Indicator<Input = f64, Output = f64>`. Python: `float | None`;
Node: `number | null`.

## Warmup

`warmup_period() == 1`. The first input seeds the peak and emits
the stop immediately.

## Edge cases

- **Monotonic uptrend.** Stop ratchets up tightly behind the peak,
  always `percent`% below.
- **Pullback.** Stop holds its value — never moves down. A pullback
  below the stop signals the exit.
- **Constant series.** Stop = `peak * (1 - percent/100)`; never
  retriggers.
- **Reset.** Clears `peak`; the next input becomes the new peak.
- **NaN / infinity.** Silently dropped (returns last value); does not
  advance peak.

## Examples

### Rust

```rust
use wickra::{Indicator, PercentageTrailingStop};
let mut ts = PercentageTrailingStop::classic();   // 5%
let prices = [100.0, 102.0, 105.0, 110.0, 109.0, 108.0, 105.0, 104.0];
for p in prices {
    let stop = ts.update(p).unwrap();
    println!("price={}  stop={:.2}", p, stop);
}
```

Output:

```
price=100  stop=95.00
price=102  stop=96.90
price=105  stop=99.75
price=110  stop=104.50   <- peak so far
price=109  stop=104.50   <- ratchet, no change
price=108  stop=104.50
price=105  stop=104.50
price=104  stop=104.50   <- next bar below 104.50 stops you out
```

### Python

```python
import wickra as ta
ts = ta.PercentageTrailingStop(5.0)
```

### Node

```javascript
const ta = require('wickra');
const ts = new ta.PercentageTrailingStop(5.0);
```

## Interpretation

A percentage trailing stop is the **simplest possible exit rule** —
no ATR, no rolling-window arithmetic, just "exit when price is `x`%
off the high". Pros:

- Trivial to explain to non-quants.
- Currency-agnostic — works equally well on a \$10 stock and a \$70k
  BTC.
- Always defined; no warmup beyond the first bar.

Cons:

- Doesn't adapt to volatility — too tight in volatile regimes (gets
  shaken out), too loose in quiet ones (gives back too much).
- Pair with a volatility filter (e.g. `Atr` based) if you need both
  simplicity *and* regime awareness.

## Common pitfalls

- **`percent` in fraction vs %.** Wickra takes the percent number
  (5.0 for 5%), not the fraction (0.05). Mixing them produces an
  absurdly tight 0.05% trail.
- **Reseting between trades but not between sessions.** If you
  reset only on flat-to-long transitions you'll still carry the
  peak from the very first bar — usually fine, but be aware.

## References

The percentage trailing stop is the textbook "10% rule" attributed
to Nicolas Darvas' *How I Made $2,000,000 in the Stock Market* (1960).

## See also

- [Indicator-StepTrailingStop](Indicator-StepTrailingStop) —
  fixed-step-size analogue.
- [Indicator-RenkoTrailingStop](Indicator-RenkoTrailingStop) —
  Renko-block-anchored variant.
- [Indicator-AtrTrailingStop](Indicator-AtrTrailingStop) —
  volatility-adaptive variant.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

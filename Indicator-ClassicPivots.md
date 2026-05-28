# Classic Pivots

> The textbook (Standard / Floor-trader) pivot points: central pivot
> plus three resistance levels (R1/R2/R3) and three support levels
> (S1/S2/S3) derived from the previous bar's High, Low, Close.

## Quick reference

| Item                | Value                                                           |
|---------------------|-----------------------------------------------------------------|
| Family              | Pivots & S/R                                                    |
| Input type          | `Candle` (uses `high`, `low`, `close`)                          |
| Output type         | `ClassicPivotsOutput { pivot, r1, r2, r3, s1, s2, s3: f64 }`    |
| Output range        | unbounded; tracks the input price scale                         |
| Default parameters  | none                                                            |
| Warmup period       | `1`                                                             |
| Interpretation      | Static intraday support / resistance levels for the next bar    |

## Formula

```
pivot = (H + L + C) / 3
r1    = 2 * pivot - L
s1    = 2 * pivot - H
r2    = pivot + (H - L)
s2    = pivot - (H - L)
r3    = H + 2 * (pivot - L)
s3    = L - 2 * (H - pivot)
```

Where `H`, `L`, `C` are the previous bar's high, low and close. Each new
bar produces a fresh set of levels for the *next* bar. See
`crates/wickra-core/src/indicators/classic_pivots.rs`.

## Parameters

None. `ClassicPivots::new()` takes no arguments.

## Inputs / Outputs

```rust
impl Indicator for ClassicPivots {
    type Input = Candle;
    type Output = ClassicPivotsOutput;
}
```

`ClassicPivotsOutput` carries seven `f64` fields. Python returns a
7-tuple per bar (or 2-D ndarray with seven columns). Node returns
`{ pivot, r1, r2, r3, s1, s2, s3 } | null`.

## Warmup

`warmup_period() == 1`. The first bar produces the first set of pivots
from its own high/low/close (no previous bar yet, so the current bar
is treated as the reference for the *next* bar).

## Edge cases

- **Constant series.** All seven levels collapse to the constant
  price — no range, no support/resistance spread.
- **Doji bar** (`H == L`). Range is zero, so `r1 == r2 == r3 ==
  pivot == s1 == s2 == s3`. The spread comes back the next time
  the bar prints a non-zero range.
- **Reset.** `reset()` clears the previous-candle cache; the next bar
  starts as if freshly constructed.
- **NaN / infinity.** Rejected by `Candle::new` upstream.

## Examples

### Rust

```rust
use wickra::{Candle, ClassicPivots, Indicator};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut piv = ClassicPivots::new();
    let bar = Candle::new(100.0, 105.0, 95.0, 102.0, 10.0, 0)?;
    let o = piv.update(bar).unwrap();
    println!("pivot={}  r1={}  s1={}", o.pivot, o.r1, o.s1);
    Ok(())
}
```

### Python

```python
import wickra as ta
piv = ta.ClassicPivots()
print(piv.update(105.0, 95.0, 102.0))   # (pivot, r1, r2, r3, s1, s2, s3)
```

### Node

```javascript
const ta = require('wickra');
const piv = new ta.ClassicPivots();
console.log(piv.update(105, 95, 102));
```

## Interpretation

Floor traders historically used pivots as the static reference for the
next session's bias and intraday targets:

- **Price above the pivot.** Bullish bias for the session. R1 is the
  first profit target on a long; a break above R1 opens R2 etc.
- **Price below the pivot.** Mirror — bearish bias, targets at S1/S2/S3.
- **Pivot itself.** Magnet that price often re-tests during quiet
  parts of the session.

R3/S3 are reached only on outsized-range days and often correspond to
exhaustion / reversion points.

## Common pitfalls

- **Recomputing the pivot mid-session.** Classic pivots are derived from
  the *previous* completed bar; the levels should be static across the
  whole next bar. Don't refresh them tick-by-tick.
- **Using daily pivots for intraday on illiquid symbols.** With a
  small previous-day range, the pivot levels cluster too tightly to
  generate distinct targets — switch to a weekly or monthly base.

## References

The classic pivot formula has been published in every floor-trader
manual since the 1970s. The earliest written reference is Henry
Chase's *Pivot Trading* (1932) for grain futures.

## See also

- [Indicator-FibonacciPivots](Indicator-FibonacciPivots) —
  Fibonacci-ratio-weighted spacing instead of integer multiples.
- [Indicator-Camarilla](Indicator-Camarilla) — tighter four-level
  pivot variant designed for intraday mean-reversion.
- [Indicator-WoodiePivots](Indicator-WoodiePivots) — close-weighted
  pivot variant.
- [Indicator-DemarkPivots](Indicator-DemarkPivots) —
  next-bar-conditional pivot variant.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

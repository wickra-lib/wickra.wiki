# Woodie Pivots

> Close-weighted pivot point variant — the pivot is `(H + L + 2*C) / 4`
> rather than `(H + L + C) / 3`, emphasising the previous close.
> Two-level R/S band (no R3/S3).

## Quick reference

| Item                | Value                                                       |
|---------------------|-------------------------------------------------------------|
| Family              | Pivots & S/R                                                |
| Input type          | `Candle` (uses `high`, `low`, `close`)                      |
| Output type         | `WoodiePivotsOutput { pivot, r1, r2, s1, s2: f64 }`         |
| Output range        | unbounded; tracks the input price scale                     |
| Default parameters  | none                                                        |
| Warmup period       | `1`                                                         |
| Interpretation      | Close-biased intraday support / resistance                  |

## Formula

```
pivot = (H + L + 2 * C) / 4
r1    = 2 * pivot - L
s1    = 2 * pivot - H
r2    = pivot + (H - L)
s2    = pivot - (H - L)
```

Where `H`, `L`, `C` are the previous bar's high, low and close. The
close-weighted pivot mass keeps it anchored to where the bar actually
closed, which tracks momentum better than the simple `(H+L+C)/3`. See
`crates/wickra-core/src/indicators/woodie_pivots.rs`.

## Parameters

None. `WoodiePivots::new()` takes no arguments.

## Inputs / Outputs

```rust
impl Indicator for WoodiePivots {
    type Input = Candle;
    type Output = WoodiePivotsOutput;
}
```

Python returns a 5-tuple; Node returns
`{ pivot, r1, r2, s1, s2 } | null`.

## Warmup

`warmup_period() == 1`.

## Edge cases

- **Doji bar.** Range zero → `r1 == r2 == pivot == s1 == s2`.
- **Reset.** Clears previous-candle cache.

## Examples

### Rust

```rust
use wickra::{Candle, Indicator, WoodiePivots};
let mut piv = WoodiePivots::new();
let bar = Candle::new(100.0, 105.0, 95.0, 102.0, 10.0, 0)?;
let o = piv.update(bar).unwrap();
println!("pivot={}  r1={}  s1={}", o.pivot, o.r1, o.s1);
```

### Python

```python
import wickra as ta
piv = ta.WoodiePivots()
print(piv.update(105.0, 95.0, 102.0))
```

### Node

```javascript
const ta = require('wickra');
const piv = new ta.WoodiePivots();
console.log(piv.update(105, 95, 102));
```

## Interpretation

Same intraday playbook as classic pivots — pivot as the daily bias,
R1/S1 as first targets, R2/S2 as extended targets. The close-weighted
pivot tends to be closer to the previous close than the
classic-pivot pivot, so:

- After a strong-trend close near the high, Woodie's pivot sits
  above the classic pivot → bullish bias is held longer.
- After an indecisive close near mid-range, the two pivots converge.

Traders pick Woodie over Classic when they believe the previous close
carries more information than mid-range averages — a position-trader
preference more than a scalper preference.

## Common pitfalls

- **Mixing Woodie's pivot with Classic R/S formulas.** Some libraries
  use Woodie's pivot but Classic R/S — gives a hybrid that's neither
  one. Wickra uses the standard Woodie spec for all five levels.

## References

Ken Wood's pivot formula entered TradeStation EasyLanguage code shares
in the late 1990s and is documented in his *Woodies CCI* trading
methodology.

## See also

- [Indicator-ClassicPivots](Indicator-ClassicPivots) — equal-weight
  pivot.
- [Indicator-FibonacciPivots](Indicator-FibonacciPivots) — Fibonacci
  spacing on the same pivot base.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

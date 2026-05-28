# Fibonacci Pivots

> Classic pivot point with the resistance / support levels spaced at
> the canonical Fibonacci retracements (38.2%, 61.8%, 100%) of the
> previous bar's range instead of integer multiples.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Pivots & S/R                                                     |
| Input type          | `Candle` (uses `high`, `low`, `close`)                           |
| Output type         | `FibonacciPivotsOutput { pivot, r1, r2, r3, s1, s2, s3: f64 }`   |
| Output range        | unbounded; tracks the input price scale                          |
| Default parameters  | none                                                             |
| Warmup period       | `1`                                                              |
| Interpretation      | Fibonacci-spaced intraday support / resistance for the next bar  |

## Formula

```
pivot = (H + L + C) / 3
range = H - L
r1 = pivot + 0.382 * range
r2 = pivot + 0.618 * range
r3 = pivot + 1.000 * range
s1 = pivot - 0.382 * range
s2 = pivot - 0.618 * range
s3 = pivot - 1.000 * range
```

Where `H`, `L`, `C` are the previous bar's high, low and close. The
0.382 / 0.618 / 1.000 multipliers are the canonical Fibonacci
retracement ratios; some sources extend with 1.618 for an R4/S4 — not
emitted here. See
`crates/wickra-core/src/indicators/fibonacci_pivots.rs`.

## Parameters

None. `FibonacciPivots::new()` takes no arguments.

## Inputs / Outputs

```rust
impl Indicator for FibonacciPivots {
    type Input = Candle;
    type Output = FibonacciPivotsOutput;
}
```

`FibonacciPivotsOutput` carries seven `f64` fields. Python returns a
7-tuple per bar; Node returns
`{ pivot, r1, r2, r3, s1, s2, s3 } | null`.

## Warmup

`warmup_period() == 1`.

## Edge cases

- **Doji bar** (`H == L`). Range is zero, so all six R/S levels
  collapse to the pivot. The spread returns once the next non-zero-range
  bar prints.
- **Constant series.** All seven levels equal the constant price.
- **Reset.** `reset()` clears the previous-candle cache.

## Examples

### Rust

```rust
use wickra::{Candle, FibonacciPivots, Indicator};

let mut piv = FibonacciPivots::new();
let bar = Candle::new(100.0, 105.0, 95.0, 102.0, 10.0, 0)?;
let o = piv.update(bar).unwrap();
println!("pivot={}  r1={}  r3={}", o.pivot, o.r1, o.r3);
```

### Python

```python
import wickra as ta
piv = ta.FibonacciPivots()
print(piv.update(105.0, 95.0, 102.0))
```

### Node

```javascript
const ta = require('wickra');
const piv = new ta.FibonacciPivots();
console.log(piv.update(105, 95, 102));
```

## Interpretation

Same intraday playbook as [Indicator-ClassicPivots](Indicator-ClassicPivots),
but the R1 / S1 sit closer to the pivot (38.2% of range) while R3 / S3
sit further (100% of range). Often used by traders who think the
classic pivots' integer-multiple spacing is too generous on R1/S1 and
too tight on R3/S3 for modern volatility regimes.

## Common pitfalls

- **Mixing R-level conventions between libraries.** Some libraries
  swap R2 and R3 (38.2% vs 61.8%). Wickra orders R1<R2<R3 by distance
  from pivot, which is the most common convention.
- **Treating the Fibonacci ratios as predictive.** They're spacing
  multipliers — the level itself is reactive support/resistance, not
  a guarantee of reversal.

## References

Pivot points augmented with Fibonacci retracements were popularised
in W. D. Gann's writings and later in Larry Pesavento's *Profitable
Patterns for Stock Trading*.

## See also

- [Indicator-ClassicPivots](Indicator-ClassicPivots) — integer-multiple
  spacing.
- [Indicator-Camarilla](Indicator-Camarilla) — denser intraday levels.
- [Indicator-WoodiePivots](Indicator-WoodiePivots) — close-weighted
  pivot variant.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

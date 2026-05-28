# DeMark Pivots

> Open/close-conditional pivot variant by Tom DeMark. The pivot input
> X depends on whether the previous bar closed up, down, or flat —
> producing pivots that adapt to the prevailing direction. Two levels:
> R1 and S1.

## Quick reference

| Item                | Value                                                  |
|---------------------|--------------------------------------------------------|
| Family              | Pivots & S/R                                           |
| Input type          | `Candle` (uses `open`, `high`, `low`, `close`)         |
| Output type         | `DemarkPivotsOutput { pivot, r1, s1: f64 }`            |
| Output range        | unbounded; `s1 ≤ pivot ≤ r1`                           |
| Default parameters  | none                                                   |
| Warmup period       | `1`                                                    |
| Interpretation      | Direction-adaptive intraday support / resistance       |

## Formula

```
if close < open:    X = 2*H + L + C       (bearish bar)
elif close > open:  X = H + 2*L + C       (bullish bar)
else:               X = H + L + 2*C       (doji / flat)

pivot = X / 4
r1    = X / 2 - L
s1    = X / 2 - H
```

Where `H`, `L`, `C`, `open` are the previous bar's OHLC. The X selector
flips the bias depending on the bar's direction — bullish closes push
the pivot toward the low (so the next-bar S1 sits higher); bearish
closes push it toward the high. See
`crates/wickra-core/src/indicators/demark_pivots.rs`.

## Parameters

None. `DemarkPivots::new()` takes no arguments.

## Inputs / Outputs

```rust
impl Indicator for DemarkPivots {
    type Input = Candle;
    type Output = DemarkPivotsOutput;
}
```

Python returns a 3-tuple `(pivot, r1, s1)`; Node returns
`{ pivot, r1, s1 } | null`.

## Warmup

`warmup_period() == 1`.

## Edge cases

- **`close == open` (flat bar).** Uses the doji branch `X = H + L + 2C`.
- **Doji with `H == L`.** Range zero → all three levels collapse to
  the close.
- **Reset.** Clears the cached state.

## Examples

### Rust

```rust
use wickra::{Candle, DemarkPivots, Indicator};
let mut piv = DemarkPivots::new();
let bar = Candle::new(100.0, 105.0, 95.0, 102.0, 10.0, 0)?;   // bullish (close > open)
let o = piv.update(bar).unwrap();
println!("pivot={}  r1={}  s1={}", o.pivot, o.r1, o.s1);
```

### Python

```python
import wickra as ta
piv = ta.DemarkPivots()
print(piv.update(100.0, 105.0, 95.0, 102.0))   # open, high, low, close
```

### Node

```javascript
const ta = require('wickra');
const piv = new ta.DemarkPivots();
console.log(piv.update(100, 105, 95, 102));
```

## Interpretation

The point of the open/close conditional is that an up-bar's R1/S1 are
*above* a flat-bar's R1/S1, and a down-bar's are *below* — pivots that
adapt to prevailing momentum without needing a separate trend
indicator.

- **Bullish previous bar.** S1 sits higher and provides early-support
  on the next bar; long entries on retest of S1 with stop below.
- **Bearish previous bar.** R1 sits lower and acts as early
  resistance; short entries on retest of R1.

Often combined with `TdSetup` / `TdSequential` from the same DeMark
family.

## Common pitfalls

- **Comparing R1/S1 across days that closed in different directions.**
  Because the formula switches branches based on close-vs-open, the
  levels are not directly comparable bar-to-bar — they're tactical
  per-bar references, not absolute price targets.
- **Implementing the wrong branch on flat bars.** Many libraries skip
  the doji case entirely; Wickra uses `X = H + L + 2C` which is the
  textbook DeMark spec.

## References

Tom DeMark, *The New Science of Technical Analysis* (1994), Chapter 8.

## See also

- [Indicator-ClassicPivots](Indicator-ClassicPivots) — non-conditional
  baseline.
- [Indicator-TdSequential](Indicator-TdSequential) — paired DeMark
  exhaustion counter.
- [Indicator-TdSetup](Indicator-TdSetup) — DeMark setup count.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

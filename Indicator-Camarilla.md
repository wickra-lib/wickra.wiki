# Camarilla Pivots

> Eight-level pivot variant with tight R1-R4 resistance and S1-S4
> support bands spaced by the 1.1 / 12 / 6 / 4 / 2 Camarilla
> coefficients. Designed for intraday mean-reversion rather than the
> daily-bias use of Classic Pivots.

## Quick reference

| Item                | Value                                                                                |
|---------------------|--------------------------------------------------------------------------------------|
| Family              | Pivots & S/R                                                                          |
| Input type          | `Candle` (uses `high`, `low`, `close`)                                               |
| Output type         | `CamarillaPivotsOutput { pivot, r1..r4, s1..s4: f64 }`                               |
| Output range        | unbounded; `s4 < s3 < s2 < s1 < pivot < r1 < r2 < r3 < r4` for non-zero ranges        |
| Default parameters  | none                                                                                  |
| Warmup period       | `1`                                                                                  |
| Interpretation      | Intraday mean-reversion bands; R3/S3 are the canonical breakout triggers             |

## Formula

```
range = H - L
pivot = (H + L + C) / 3             (informational, not used in R/S calcs)

r1 = C + range * 1.1 / 12
r2 = C + range * 1.1 / 6
r3 = C + range * 1.1 / 4
r4 = C + range * 1.1 / 2
s1 = C - range * 1.1 / 12
s2 = C - range * 1.1 / 6
s3 = C - range * 1.1 / 4
s4 = C - range * 1.1 / 2
```

Where `H`, `L`, `C` are the previous bar's high, low and close. Note
the Camarilla R/S levels are anchored to the *close*, not the pivot —
a deliberate departure from Classic Pivots' design. See
`crates/wickra-core/src/indicators/camarilla_pivots.rs`.

## Parameters

None. `Camarilla::new()` takes no arguments.

## Inputs / Outputs

```rust
impl Indicator for Camarilla {
    type Input = Candle;
    type Output = CamarillaPivotsOutput;
}
```

`CamarillaPivotsOutput` carries nine `f64` fields. Python returns a
9-tuple per bar; Node returns `{ pivot, r1..r4, s1..s4 } | null`.

## Warmup

`warmup_period() == 1`.

## Edge cases

- **Doji bar** (`H == L`). Range = 0, all eight R/S levels equal the
  previous close.
- **Constant series.** Same — pivot and all eight levels collapse.
- **Reset.** `reset()` clears the previous-candle cache.

## Examples

### Rust

```rust
use wickra::{Camarilla, Candle, Indicator};
let mut cam = Camarilla::new();
let bar = Candle::new(100.0, 105.0, 95.0, 102.0, 10.0, 0)?;
let o = cam.update(bar).unwrap();
println!("r3={}  s3={}  r4={}  s4={}", o.r3, o.s3, o.r4, o.s4);
```

### Python

```python
import wickra as ta
cam = ta.Camarilla()
print(cam.update(105.0, 95.0, 102.0))
```

### Node

```javascript
const ta = require('wickra');
const cam = new ta.Camarilla();
console.log(cam.update(105, 95, 102));
```

## Interpretation

The canonical Camarilla intraday playbook:

- **Price opens between S3 and R3.** Mean-revert mode. Long at S3 with
  stop below S4, target R3. Mirror on the short side. The R3/S3 levels
  are the de-facto support/resistance.
- **Open above R3 or below S3.** Breakout mode. R3/S3 flip from
  resistance to support (and vice versa); target R4/S4 with stop on
  the R3/S3 retest.
- **R4 / S4 are exhaustion targets.** Reaching them often coincides
  with a reversal — extreme bands by design.

## Common pitfalls

- **Anchoring R/S off the pivot instead of the close.** Common mistake
  when implementing Camarilla from memory — the formula above uses the
  previous close, not the pivot.
- **Sticking with the same Camarilla coefficients (1.1/12, /6, /4, /2)
  across asset classes with very different volatility profiles.** A
  Brazilian small-cap or a meme stock can blow through the entire R/S
  ladder in one bar; consider rescaling the multiplier or pairing
  Camarilla with an ATR-based filter.

## References

Camarilla equations were published by Nick Stott in the 1980s as a
proprietary intraday system; the formula entered public domain via
mid-1990s trading magazines and TradeStation EasyLanguage code shares.

## See also

- [Indicator-ClassicPivots](Indicator-ClassicPivots) — wider,
  less levels.
- [Indicator-FibonacciPivots](Indicator-FibonacciPivots) — Fibonacci
  spacing.
- [Indicator-WoodiePivots](Indicator-WoodiePivots) — close-weighted
  pivot variant.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

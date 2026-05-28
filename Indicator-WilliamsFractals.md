# Williams Fractals

> Bill Williams' five-bar fractal detector: emits an up-fractal when
> the centre bar's high is strictly the highest of a five-bar window
> (two bars on each side), and a down-fractal when the centre's low
> is strictly the lowest.

## Quick reference

| Item                | Value                                                              |
|---------------------|--------------------------------------------------------------------|
| Family              | Pivots & S/R                                                       |
| Input type          | `Candle` (uses `high`, `low`)                                     |
| Output type         | `WilliamsFractalsOutput { up: Option<f64>, down: Option<f64> }`    |
| Output range        | unbounded; emitted prices come from the centre bar of the window   |
| Default parameters  | none                                                               |
| Warmup period       | `5`                                                                |
| Interpretation      | Pivot-high / pivot-low confirmation with a 2-bar look-ahead lag    |

## Formula

```
window = last 5 candles  (centre = window[2])

up   = centre.high  if centre.high > all four neighbours' highs   else None
down = centre.low   if centre.low  < all four neighbours' lows    else None
```

The detector is **causal up to a 2-bar lag**: the fractal at bar `t-2`
is confirmed once bar `t` is in. Some libraries label fractals only
at the centre's timestamp; Wickra emits the fractal at the bar where
it is *confirmed*, i.e. at `t` after seeing `t-1` and `t-2`. See
`crates/wickra-core/src/indicators/williams_fractals.rs`.

## Parameters

None. `WilliamsFractals::new()` takes no arguments.

## Inputs / Outputs

```rust
impl Indicator for WilliamsFractals {
    type Input = Candle;
    type Output = WilliamsFractalsOutput;
}
```

`WilliamsFractalsOutput` carries two `Option<f64>` fields: `up` =
`Some(price)` if a fractal-high was just confirmed (else `None`),
`down` = `Some(price)` if a fractal-low was confirmed. Bars with no
fractal emit `WilliamsFractalsOutput { up: None, down: None }`.
Python returns a `(up, down)` 2-tuple per bar with NaN-on-None; Node
returns `{ up, down } | null`.

## Warmup

`warmup_period() == 5`. The first fractal-detection attempt happens
at bar 5 (centre = bar 3), once five bars are buffered.

## Edge cases

- **Equal-high tie.** A centre-bar high that *equals* a neighbour's
  high is *not* a fractal (`>` is strict). The pinned unit test
  `tie_does_not_qualify_as_fractal` covers this.
- **Simultaneous up + down.** Possible on a long-wick bar where both
  the centre high is the window max *and* the centre low is the
  window min. Both fields emit.
- **Reset.** Clears the 5-bar window.
- **NaN / infinity.** Rejected by `Candle::new` upstream.

## Examples

### Rust

```rust
use wickra::{Candle, Indicator, WilliamsFractals};
let mut fr = WilliamsFractals::new();
for (i, (h, l)) in [(102.0, 100.0), (103.0, 101.0), (105.0, 103.0),
                    (104.0, 102.0), (103.5, 101.5)].iter().enumerate() {
    let c = Candle::new(*l, *h, *l, *h, 1.0, i as i64).unwrap();
    if let Some(o) = fr.update(c) {
        if let Some(p) = o.up   { println!("up fractal confirmed at price {p}"); }
        if let Some(p) = o.down { println!("down fractal confirmed at price {p}"); }
    }
}
```

### Python

```python
import wickra as ta
fr = ta.WilliamsFractals()
# Walks tick by tick; output is a (up, down) tuple per bar.
```

### Node

```javascript
const ta = require('wickra');
const fr = new ta.WilliamsFractals();
const out = fr.batch(highArr, lowArr);   // Float64Array packing 2 per bar
```

## Interpretation

Fractals are the **building block** of swing-high / swing-low
detection. Common uses:

- **Confirmed pivot highs / lows.** A fractal-high at price `p` means
  the market just confirmed `p` as a 5-bar local maximum.
- **Trend filter.** A series of higher up-fractals and higher
  down-fractals = uptrend; lower of both = downtrend.
- **Stop placement.** Place trailing stops at the most recent
  down-fractal in a long, up-fractal in a short.
- **Indicator-Chaining input.** Feeding fractals into ZigZag, harmonic
  pattern detectors, or Elliott-Wave labellers.

## Common pitfalls

- **Treating the fractal as a real-time signal.** It's lagged by 2
  bars — a fractal-high "confirmed" at bar `t` happened at bar `t-2`.
- **Using `>=` instead of `>`.** Many beginner implementations let
  ties qualify; Wickra (and the original Williams definition) require
  strict comparison.

## References

Bill Williams, *Trading Chaos* (1995), Chapter 6 on fractal pivots.

## See also

- [Indicator-ZigZag](Indicator-ZigZag) — % retracement-based swing
  detector, complementary to fractal-based detection.
- [Indicator-Alligator](Indicator-Alligator) — Bill Williams' sibling
  indicator from the same book.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

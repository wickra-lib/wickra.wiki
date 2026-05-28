# Piercing Line / Dark Cloud Cover

> Two-bar partial-engulfing reversal. Piercing Line (+1): a long red
> bar followed by a green bar that opens below the red's low and
> closes above the red's midpoint. Dark Cloud Cover (-1): mirror —
> long green followed by red opening above the green's high and
> closing below its midpoint.

## Quick reference

| Item                | Value                                                              |
|---------------------|--------------------------------------------------------------------|
| Family              | Candlestick Patterns                                               |
| Input type          | `Candle`                                                           |
| Output type         | `f64` — `+1.0` Piercing, `-1.0` Dark Cloud, `0.0` none             |
| Output range        | `{-1, 0, +1}`                                                      |
| Default parameters  | none                                                               |
| Warmup period       | `2`                                                                |
| Interpretation      | Partial-engulf reversal — slightly weaker than full Engulfing      |

## Formula

```
Piercing Line (+1):
  bar_{t-1}: red, long body
  bar_t:    green, opens below bar_{t-1}'s low,
            closes above midpoint of bar_{t-1}'s body but below bar_{t-1}'s open

Dark Cloud Cover (-1): mirror — long green, red opens above prev high,
                      closes below prev midpoint, above prev open
```

The close-above-midpoint requirement is the canonical 50% threshold;
many books use this exactly. See
`crates/wickra-core/src/indicators/piercing_dark_cloud.rs`.

## Parameters

None.

## Inputs / Outputs

`Indicator<Input = Candle, Output = f64>`.

## Warmup

`warmup_period() == 2`.

## Edge cases

- **Close beyond prev open.** That's a *full* Engulfing rather than
  a partial — Piercing/Dark Cloud require the close to be inside the
  previous body's upper half but below the previous open.
- **Open inside previous body.** Disqualifies — pattern requires an
  open *outside* the previous bar's range (gap).
- **Reset.** Clears the previous-bar cache.

## Examples

### Rust

```rust
use wickra::{Candle, Indicator, PiercingDarkCloud};
let mut p = PiercingDarkCloud::new();
```

### Python

```python
import wickra as ta
p = ta.PiercingDarkCloud()
```

### Node

```javascript
const ta = require('wickra');
const p = new ta.PiercingDarkCloud();
```

## Interpretation

Piercing Line / Dark Cloud Cover are the **partial-engulf** sibling
of Engulfing — weaker signal because the reversal bar didn't fully
overwhelm the previous bar.

- **Piercing Line in a downtrend.** Recovery into the previous red
  bar suggests buying interest at lower prices. Treat as a "watch"
  signal; wait for next-bar confirmation.
- **Dark Cloud Cover in an uptrend.** Mirror.

Generally treated as 70-80% as reliable as a full Engulfing.

## Common pitfalls

- **Requiring the open to gap.** On 24/7 markets (crypto, FX) opens
  rarely gap from previous closes. Wickra's implementation accepts
  same-close-vs-open as the gap reference, not session-close-to-open.

## References

Steve Nison, *Japanese Candlestick Charting Techniques* (1991),
Chapter 6.

## See also

- [Indicator-Engulfing](Indicator-Engulfing) — full-engulf
  two-bar reversal.
- [Indicator-Harami](Indicator-Harami) — inside-bar two-bar
  reversal.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

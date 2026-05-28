# Marubozu

> Single-bar high-conviction pattern: body fills almost the entire
> bar with essentially no upper or lower wick. Bullish Marubozu
> (`+1`) on a strong-green bar; bearish (`-1`) on a strong-red bar.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Candlestick Patterns                                             |
| Input type          | `Candle`                                                         |
| Output type         | `f64` — `+1.0` bullish, `-1.0` bearish, `0.0` none               |
| Output range        | `{-1, 0, +1}`                                                    |
| Default parameters  | none                                                             |
| Warmup period       | `1`                                                              |
| Interpretation      | Strong-momentum single-bar signal — continuation in trend        |

## Formula

```
body         = abs(close - open)
range        = high - low
upper_wick   = high - max(open, close)
lower_wick   = min(open, close) - low

emit +1.0 if close > open AND body / range >= 0.95 AND upper_wick <= 0.01 * range AND lower_wick <= 0.01 * range
     -1.0 if close < open AND same wick / body constraints
     0.0  otherwise
```

The ≥ 95% body-to-range threshold and tiny-wick tolerance are
Wickra's reading of the textbook "almost no wick" Nison spec. See
`crates/wickra-core/src/indicators/marubozu.rs`.

## Parameters

None.

## Inputs / Outputs

`Indicator<Input = Candle, Output = f64>`.

## Warmup

`warmup_period() == 1`.

## Edge cases

- **Tiny wicks.** Wickra allows up to 1% of range as a wick (handles
  floating-point representation issues where open / close don't
  *exactly* match high / low even on a true Marubozu print).
- **Doji.** Range != 0 but body ≈ 0 — pattern fails the
  body/range floor.
- **Reset.** No state.

## Examples

### Rust

```rust
use wickra::{Candle, Indicator, Marubozu};
let mut m = Marubozu::new();
```

### Python

```python
import wickra as ta
m = ta.Marubozu()
```

### Node

```javascript
const ta = require('wickra');
const m = new ta.Marubozu();
```

## Interpretation

Marubozu = "shaved head" in Japanese — a bar with no upper wick
shows sellers had no chance to push price down; no lower wick
shows the opposite. Read directionally:

- **Bullish Marubozu.** Strong continuation in an uptrend; possible
  initiation off a base.
- **Bearish Marubozu.** Strong continuation in a downtrend; possible
  break-down.

## Common pitfalls

- **Treating Marubozu as a reversal.** It's a *continuation* signal —
  taking it as a reversal entry is the textbook mistake.
- **Confusing with a long-range trend bar.** A long green bar with
  small wicks is not a Marubozu unless body/range ≥ 95%. Looser
  thresholds turn Marubozu into "almost any strong bar" and dilute
  the signal.

## References

Steve Nison, *Japanese Candlestick Charting Techniques* (1991).

## See also

- [Indicator-Doji](Indicator-Doji) — opposite shape (no body).
- [Indicator-ThreeSoldiersOrCrows](Indicator-ThreeSoldiersOrCrows)
  — three Marubozu-like bars in a row.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

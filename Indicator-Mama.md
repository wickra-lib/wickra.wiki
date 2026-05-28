# MAMA

> John Ehlers' MESA Adaptive Moving Average. Emits two paired
> smoothers: MAMA (fast adaptive) and FAMA (following adaptive).
> The adaptive alpha is driven by the rate-of-change of the
> Hilbert-transform phase — fast in trending markets, slow in
> ranging.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Ehlers / Cycle (DSP)                                             |
| Input type          | `f64` (typically the close)                                      |
| Output type         | `MamaOutput { mama: f64, fama: f64 }`                            |
| Output range        | unbounded; tracks the input price scale                          |
| Default parameters  | `fast_limit = 0.5`, `slow_limit = 0.05`                          |
| Warmup period       | bounded; first non-`None` emission after ~6 inputs               |
| Interpretation      | MAMA / FAMA crossover = trend change                             |

## Formula

Conceptually: a Hilbert-transform discriminator estimates the
dominant cycle phase; the rate-of-change of that phase becomes the
adaptive `alpha`:

```
alpha = clamp(fast_limit / abs(delta_phase), slow_limit, fast_limit)
MAMA  = alpha * price + (1 - alpha) * prev_MAMA
FAMA  = 0.5 * alpha * MAMA + (1 - 0.5 * alpha) * prev_FAMA
```

When the market trends, `delta_phase` is small → `alpha` clamps to
`fast_limit` → MAMA is fast. When the market ranges, `delta_phase`
is large → `alpha` collapses to `slow_limit` → MAMA is slow. See
`crates/wickra-core/src/indicators/mama.rs`.

## Parameters

| Name         | Type  | Default | Description |
|--------------|-------|---------|-------------|
| `fast_limit` | `f64` | `0.5`   | Maximum adaptive alpha. |
| `slow_limit` | `f64` | `0.05`  | Minimum adaptive alpha. |

Both must be finite, in `(0, 1)`, and `slow_limit < fast_limit`.
`Mama::classic()` constructs the `(0.5, 0.05)` 2001 published default.

## Inputs / Outputs

`Indicator<Input = f64, Output = MamaOutput>`. Python: 2-tuple
`(mama, fama)`; Node: `{ mama, fama } | null`.

## Warmup

The Hilbert filter needs ~6 inputs to produce a meaningful discriminator;
emission starts shortly after. `warmup_period()` returns this conservative
bound.

## Edge cases

- **Constant inputs.** Both lines converge to the constant.
- **Phase wraparound.** Handled by clamping `delta_phase` to `[0, 360°]`.
- **Reset.** Clears the Hilbert-filter state and both MA values.
- **NaN / infinity.** Silently dropped.

## Examples

### Rust

```rust
use wickra::{Indicator, Mama};
let mut m = Mama::classic();
```

### Python

```python
import wickra as ta
m = ta.MAMA()
```

### Node

```javascript
const ta = require('wickra');
const m = new ta.MAMA();
```

## Interpretation

MAMA / FAMA pair is the **adaptive trend-trigger**:

- **MAMA crosses above FAMA.** Trend turning up — long signal.
- **MAMA crosses below FAMA.** Trend turning down — short signal.
- **Both flat / converging.** Ranging market — system stays out.

Ehlers designed it to be the **definitive** filter cross — only the
genuine trend changes generate crossovers, range-bound noise doesn't.

## Common pitfalls

- **Using `fast_limit = 1.0` and `slow_limit = 0.0`.** Removes the
  clamping; output reduces to a regular EMA driven by `alpha`.
- **Reading the discriminator output directly.** That's noisy
  Hilbert-filter output; only the smoothed MAMA / FAMA are tradable.

## References

John Ehlers, "MESA Adaptive Moving Averages", *Stocks & Commodities*
magazine 2001.

## See also

- [Indicator-Fama](Indicator-Fama) — same FAMA line exposed as a
  scalar indicator.
- [Indicator-Ema](Indicator-Ema) — non-adaptive baseline.
- [Indicator-Kama](Indicator-Kama) — Kaufman's adaptive analogue.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

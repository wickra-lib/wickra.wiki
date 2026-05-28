# Inverse Fisher Transform

> Applies `tanh` to a scaled input, producing a bounded oscillator
> in `[-1, +1]`. Useful for compressing unbounded indicators (like
> RSI minus 50 or LinReg slope) into a stationary cycle space.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Ehlers / Cycle (DSP)                                             |
| Input type          | `f64` (typically the output of another indicator)                |
| Output type         | `f64`                                                            |
| Output range        | `[-1, +1]`                                                       |
| Default parameters  | `scale = 1.0`                                                    |
| Warmup period       | `1`                                                              |
| Interpretation      | Saturating overbought / oversold; > 0.5 = overbought             |

## Formula

```
y = tanh(scale * x) = (exp(2 * scale * x) - 1) / (exp(2 * scale * x) + 1)
```

The `tanh` function saturates smoothly toward ±1; the `scale`
controls how aggressively. See
`crates/wickra-core/src/indicators/inverse_fisher_transform.rs`.

## Parameters

| Name    | Type  | Default | Constraint            | Description |
|---------|-------|---------|-----------------------|-------------|
| `scale` | `f64` | `1.0`   | finite, `> 0`         | Multiplier inside `tanh`; larger = sharper saturation. |

## Inputs / Outputs

`Indicator<Input = f64, Output = f64>`. Python: `float | None`;
Node: `number | null`.

## Warmup

`warmup_period() == 1`. Stateless transform.

## Edge cases

- **Very large input.** `tanh` saturates to ±1 — no NaN.
- **Zero input.** `tanh(0) = 0` — neutral.
- **Reset.** No state; no-op.

## Examples

### Rust

```rust
use wickra::{Indicator, InverseFisherTransform};
let mut ift = InverseFisherTransform::new(1.0)?;
println!("{}", ift.update(2.0).unwrap());   // ~0.9640
```

### Python

```python
import wickra as ta
ift = ta.InverseFisherTransform(1.0)
```

### Node

```javascript
const ta = require('wickra');
const ift = new ta.InverseFisherTransform(1.0);
```

## Interpretation

IFT compresses unbounded inputs into `[-1, +1]`. Typical use:

- Feed `0.1 * (RSI - 50)` → output `tanh(scale * RSI-shifted)`,
  reading > 0.5 as overbought and < -0.5 as oversold.
- Feed a normalised linear-regression slope → output stays bounded
  even on highly volatile slopes.

It does **not** add any state — `IFT` is purely a memoryless
transform. Pair with a chain that produces a sensible scaled input.

## Common pitfalls

- **Treating the output as having intrinsic meaning.** IFT is a
  compressor; the meaning comes from what you feed it.
- **Using `scale = 1.0` with raw RSI.** RSI is on `[0, 100]`;
  feeding it raw saturates IFT to +1 immediately. Pre-shift /
  pre-scale.

## References

John Ehlers, "The Inverse Fisher Transform", *Stocks & Commodities*
2004.

## See also

- [Indicator-FisherTransform](Indicator-FisherTransform) — log-based
  inverse cousin (turns Gaussian into Cauchy-like).
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

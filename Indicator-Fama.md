# FAMA

> Following Adaptive Moving Average — the second line of the
> [`Indicator-Mama`](Indicator-Mama) pair, exposed on its own as a
> scalar output for callers who only want one of the two adaptive
> lines.

## Quick reference

| Item                | Value                                                       |
|---------------------|-------------------------------------------------------------|
| Family              | Ehlers / Cycle (DSP)                                        |
| Input type          | `f64`                                                       |
| Output type         | `f64`                                                       |
| Output range        | unbounded; tracks input price scale                         |
| Default parameters  | `fast_limit = 0.5`, `slow_limit = 0.05`                     |
| Warmup period       | ~6 inputs (same as MAMA)                                    |
| Interpretation      | Slower adaptive trailing average; price closing across FAMA = trend turn |

## Formula

Same as MAMA but emits only the FAMA component:

```
FAMA = 0.5 * alpha * MAMA + (1 - 0.5 * alpha) * prev_FAMA
```

Effective smoothing factor is half MAMA's — FAMA lags MAMA, and the
two crossing is what generates the published MAMA/FAMA signal. See
`crates/wickra-core/src/indicators/fama.rs`.

## Parameters

Same as MAMA: `fast_limit = 0.5`, `slow_limit = 0.05`. `Fama::classic()`.

## Inputs / Outputs

`Indicator<Input = f64, Output = f64>`. Python: `float | None`;
Node: `number | null`.

## Warmup / Edge cases

Same as [Indicator-Mama](Indicator-Mama).

## Examples

### Rust

```rust
use wickra::{Fama, Indicator};
let mut f = Fama::classic();
```

### Python

```python
import wickra as ta
f = ta.FAMA()
```

### Node

```javascript
const ta = require('wickra');
const f = new ta.FAMA();
```

## Interpretation

FAMA on its own is most useful as a **slow trend reference**
similar to a 200-EMA — price crossing FAMA is a *trend change*
signal that already filters out short-term noise via the adaptive
alpha.

For the full MAMA/FAMA crossover system, use
[Indicator-Mama](Indicator-Mama) (which exposes both lines).

## Common pitfalls

- **Using only FAMA without MAMA.** The published Ehlers system
  trades on the *cross*, not on price-vs-FAMA. Stand-alone FAMA
  has weaker historical edge than the paired system.

## References

John Ehlers, "MESA Adaptive Moving Averages", *Stocks & Commodities*
2001.

## See also

- [Indicator-Mama](Indicator-Mama) — paired MAMA+FAMA system.
- [Indicator-Ema](Indicator-Ema) — non-adaptive baseline.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

# Empirical Mode Decomposition

> John Ehlers' simplified single-mode EMD: a bandpass filter that
> isolates one cycle component (an Intrinsic Mode Function) from
> the price. Outputs the cycle-component magnitude relative to a
> `fraction` of the rolling envelope — close to ±1 means the
> indicator is at its recent cycle extreme.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Ehlers / Cycle (DSP)                                             |
| Input type          | `f64`                                                            |
| Output type         | `f64`                                                            |
| Output range        | typically `[-1, +1]`; can exceed in regime breaks                 |
| Default parameters  | `period` and `fraction` required; common `(20, 0.5)`             |
| Warmup period       | `period`                                                         |
| Interpretation      | Cycle-extreme oscillator; > 0.5 = approaching cycle high          |

## Formula

```
BP_t = bandpass(price, period)                 -- one IMF
hi_n = max(BP over period)
lo_n = min(BP over period)
mean = (hi_n + lo_n) / 2

EMD_t = (BP_t - mean) / (fraction * (hi_n - lo_n))
```

The normalisation by `fraction * envelope` produces a stationary
oscillator: ±1 corresponds to the cycle extreme. See
`crates/wickra-core/src/indicators/empirical_mode_decomposition.rs`.

## Parameters

| Name       | Type    | Default | Constraint           | Description |
|------------|---------|---------|----------------------|-------------|
| `period`   | `usize` | none    | `>= 2`               | Cycle period the bandpass is tuned to. |
| `fraction` | `f64`   | none    | finite, in `(0, 1]`  | Envelope-fraction multiplier; smaller = signal saturates more often. |

## Inputs / Outputs

`Indicator<Input = f64, Output = f64>`. Python: `float | None`;
Node: `number | null`.

## Warmup

`warmup_period() == period`.

## Edge cases

- **Flat envelope.** `hi_n == lo_n` → division by zero, indicator
  emits previous value (carry).
- **Regime change.** A sudden large move can push output well
  beyond ±1 until the rolling envelope adapts.
- **Reset.** Clears the bandpass state and envelope window.

## Examples

### Rust

```rust
use wickra::{EmpiricalModeDecomposition, Indicator};
let mut emd = EmpiricalModeDecomposition::new(20, 0.5)?;
```

### Python

```python
import wickra as ta
emd = ta.EmpiricalModeDecomposition(20, 0.5)
```

### Node

```javascript
const ta = require('wickra');
const emd = new ta.EmpiricalModeDecomposition(20, 0.5);
```

## Interpretation

EMD is a **cycle-extreme oscillator**:

- **EMD > +0.5.** Approaching cycle high — possible short.
- **EMD < -0.5.** Approaching cycle low — possible long.
- **EMD crossings of zero.** Cycle inflection points.

Less famous than [Indicator-FisherTransform](Indicator-FisherTransform)
but with similar mean-reversion-on-extremes use case. Pair with a
trend filter so you only take cycle-trade-side trades in the
direction of the larger trend.

## Common pitfalls

- **Treating it as classical Huang EMD.** The full Huang Empirical
  Mode Decomposition isolates *all* IMFs; Ehlers' published
  simplification only isolates one. Wickra ships the latter.
- **Believing the ±1 bound is hard.** It's a rolling-envelope
  normalisation — regime breaks routinely push outside.

## References

John Ehlers, "Empirical Mode Decomposition", *Stocks & Commodities*
2009.

## See also

- [Indicator-RoofingFilter](Indicator-RoofingFilter) — bandpass
  building block.
- [Indicator-CyberneticCycle](Indicator-CyberneticCycle) — cycle
  component without the rolling-envelope normalisation.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

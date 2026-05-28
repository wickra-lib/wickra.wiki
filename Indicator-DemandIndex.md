# Demand Index

> James Sibbet's Demand Index. Combines price change and volume
> into a single momentum/volume-weighted oscillator that flags
> divergences between price and underlying buying / selling
> pressure.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Volume                                                           |
| Input type          | `Candle`                                                         |
| Output type         | `f64`                                                            |
| Output range        | unbounded; scaled to typical `[-1, +1]` ish on normal volume      |
| Default parameters  | `period`                                                         |
| Warmup period       | `period`                                                         |
| Interpretation      | Volume-weighted momentum; price-vs-DI divergences = warning      |

## Formula

The textbook recursive formulation. See
`crates/wickra-core/src/indicators/demand_index.rs` for the exact
implementation.

## Parameters

| Name     | Type    | Default | Constraint | Description |
|----------|---------|---------|------------|-------------|
| `period` | `usize` | none    | `> 0`      | Smoothing window. |

## Inputs / Outputs

`Indicator<Input = Candle, Output = f64>`.

## Warmup

`warmup_period() == period`.

## Edge cases

- **Constant series.** DI collapses to 0.
- **Reset.** Clears smoothing state.

## Examples

### Rust

```rust
use wickra::{Candle, DemandIndex, Indicator};
let mut di = DemandIndex::new(20)?;
```

### Python

```python
import wickra as ta
di = ta.DemandIndex(20)
```

### Node

```javascript
const ta = require('wickra');
const di = new ta.DemandIndex(20);
```

## Interpretation

Demand Index turns volume into a **buy / sell-pressure oscillator**:

- **DI > 0 rising while price rising.** Buying pressure confirming
  the uptrend.
- **DI falling while price rising.** Bearish divergence — buying
  pressure weakening even as price holds up; warning of a top.
- **Mirror for downtrends.**

The divergence signal is the canonical Sibbet use case.

## Common pitfalls

- **Reading absolute value.** DI is sign + divergence-driven; absolute
  level is less meaningful than the trend of DI vs price.

## References

James Sibbet, "Volume and Trading", *Stocks & Commodities* 1985.

## See also

- [Indicator-Obv](Indicator-Obv) — simpler running cumulative volume.
- [Indicator-Cmf](Indicator-ChaikinMoneyFlow) — alternative
  volume-pressure indicator.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

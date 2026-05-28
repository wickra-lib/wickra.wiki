# Spearman Correlation

> Rolling Spearman rank correlation between two synchronised
> series. Outlier-robust monotone-association measure: instead of
> correlating raw values, correlates their ranks within the window.

## Quick reference

| Item                | Value                                                            |
|---------------------|------------------------------------------------------------------|
| Family              | Price Statistics                                                  |
| Input type          | `(f64, f64)` — `(x, y)` pair per bar                              |
| Output type         | `f64`                                                            |
| Output range        | `[-1, +1]`                                                       |
| Default parameters  | `period`                                                         |
| Warmup period       | `period`                                                         |
| Interpretation      | Monotone (not linear!) co-movement; ±1 = strict monotone         |

## Formula

```
ranks_x = rank x within the window     (handles ties via averaging)
ranks_y = rank y within the window
Spearman = Pearson(ranks_x, ranks_y)
```

By replacing raw values with ranks before computing Pearson,
Spearman becomes monotone-aware and outlier-robust. See
`crates/wickra-core/src/indicators/spearman_correlation.rs`.

## Parameters

| Name     | Type    | Default | Constraint | Description |
|----------|---------|---------|------------|-------------|
| `period` | `usize` | none    | `>= 2`     | Rolling window. |

## Inputs / Outputs

`Indicator<Input = (f64, f64), Output = f64>`.

## Warmup

`warmup_period() == period`. Computation is O(period · log period)
per update due to the in-window sort for ranks.

## Edge cases

- **All-tied input.** Ranks degenerate; Spearman = 0 (or 1 if
  perfectly aligned).
- **Reset.** Clears the rolling pair window.

## Examples

### Rust

```rust
use wickra::{Indicator, SpearmanCorrelation};
let mut s = SpearmanCorrelation::new(50)?;
let v = s.update((0.01, 0.012));
```

### Python

```python
import wickra as ta
s = ta.SpearmanCorrelation(50)
```

### Node

```javascript
const ta = require('wickra');
const s = new ta.SpearmanCorrelation(50);
```

## Interpretation

Spearman catches **non-linear monotone** relationships that Pearson
misses:

- **|Spearman| > |Pearson|.** Relationship is monotone but
  non-linear (e.g. `y = log(x)` between two positive series).
- **|Spearman| < |Pearson|.** Relationship is dominated by outliers
  that Pearson is over-weighting.
- **Spearman ≈ Pearson.** Relationship is approximately linear.

Use for pair-trading on noisy / fat-tailed series where Pearson
would be misled by single ticks.

## Common pitfalls

- **Tie-handling assumptions.** Wickra uses average-ranks for
  ties (the standard convention).

## References

Charles Spearman, "The Proof and Measurement of Association between
Two Things", *American Journal of Psychology* 1904.

## See also

- [Indicator-PearsonCorrelation](Indicator-PearsonCorrelation) —
  linear analogue.
- [Indicator-Beta](Indicator-Beta) — Pearson scaled by stddev
  ratio.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

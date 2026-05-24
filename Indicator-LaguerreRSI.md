# LaguerreRSI

> John Ehlers' four-stage Laguerre polynomial filter wrapped in an
> RSI-style up/down accumulator. Single tuning parameter `gamma`.

## Quick reference

| Field | Value |
|-------|-------|
| Family | Momentum Oscillators |
| Input type | `f64` (single close) |
| Output type | `f64` |
| Output range | `[0, 100]` (clamped) |
| Default parameters | `gamma = 0.5` |
| Warmup period (`warmup_period()`) | `1` |
| Interpretation | `< 20` oversold, `> 80` overbought — both bands signal mean-reversion entries. |

## Formula

```
alpha = 1 − gamma
L0_t  = alpha · price_t + gamma · L0_{t-1}
L1_t  = −gamma · L0_t   + L0_{t-1} + gamma · L1_{t-1}
L2_t  = −gamma · L1_t   + L1_{t-1} + gamma · L2_{t-1}
L3_t  = −gamma · L2_t   + L2_{t-1} + gamma · L3_{t-1}

cu, cd = 0
for each pair (L0, L1), (L1, L2), (L2, L3):
    if upper ≥ lower: cu += upper − lower
    else            : cd += lower − upper

LRSI = 100 · cu / (cu + cd)        clamped to [0, 100]
```

`gamma` trades lag for smoothness: small `gamma` is fast and noisy,
large `gamma` is slow and smooth. Ehlers' recommendation is `0.5`.

## State seeding

All four `L_i` are seeded with the first input, so a constant input
stream produces zero up/down displacements and `LRSI` reports the
neutral `50.0`. The clamp to `[0, 100]` absorbs floating-point
rounding (the algebraic bound `cu / total ∈ [0, 1]` can be off by
1 ULP in either direction).

## Parameters

| Name    | Type  | Default | Valid range  | Description |
|---------|-------|---------|--------------|-------------|
| `gamma` | `f64` | `0.5`   | `[0.0, 1.0]` | Smoothing factor. Non-finite or out-of-range values error with `Error::InvalidPeriod`. |

## Warmup

`warmup_period() == 1`. The seed-on-first-input lets the indicator
emit immediately and a flat input series stays exactly on `50.0`.

## Reference

John F. Ehlers, *Time Warp — Without Space Travel*, 2002.

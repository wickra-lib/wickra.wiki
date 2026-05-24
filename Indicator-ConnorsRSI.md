# ConnorsRSI

> Larry Connors' 3-component aggregate oscillator: combines a fast
> close-`RSI`, a streak-`RSI`, and a percentile rank of recent
> 1-period returns. Bounded in `[0, 100]`.

## Quick reference

| Field | Value |
|-------|-------|
| Family | Momentum Oscillators |
| Input type | `f64` (single close) |
| Output type | `f64` |
| Output range | `[0, 100]` |
| Default parameters | `(period_rsi = 3, period_streak = 2, period_rank = 100)` |
| Warmup period (`warmup_period()`) | `max(period_rsi + 1, period_streak + 2, period_rank + 1)` |
| Interpretation | `< 5` oversold, `> 95` overbought (both are rare). |

## Formula

```
RSI_close_t = RSI(close, period_rsi)_t
streak_t    = run length of consecutive up/down closes (+N up, −N down, 0 on tie)
RSI_streak_t = RSI(streak, period_streak)_t
roc_t       = (close_t − close_{t-1}) / close_{t-1}
PercentRank_t = 100 · |{ i in last period_rank returns : roc_i < roc_t }| / period_rank

CRSI = (RSI_close + RSI_streak + PercentRank) / 3
```

All three components live in `[0, 100]`, so the aggregate does too.

## Parameters

| Name            | Type    | Default | Valid range | Description |
|-----------------|---------|---------|-------------|-------------|
| `period_rsi`    | `usize` | `3`     | `>= 1`      | Lookback for the close-RSI. |
| `period_streak` | `usize` | `2`     | `>= 1`      | Lookback for the streak-RSI. |
| `period_rank`   | `usize` | `100`   | `>= 1`      | Window for the percentile rank of returns. |

Any zero period errors with `Error::PeriodZero`. Non-finite inputs
are ignored (state untouched, last value returned).

## Warmup

The slowest branch dominates. For Connors' defaults (3, 2, 100):

- Close-RSI: `period_rsi + 1 = 4` prices.
- Streak-RSI: `period_streak + 2 = 4` prices (one to seed the
  previous price, then `period_streak + 1` streak values).
- Percent rank: `period_rank + 1 = 101` prices (need `period_rank`
  one-period returns).

So `warmup_period() = 101`.

## Reference

Larry Connors & Cesar Alvarez, *Short Term Trading Strategies That Work*,
2008.

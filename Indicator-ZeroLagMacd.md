# ZeroLagMACD

> Classic `MACD` topology with `ZLEMA` substituted for `EMA` everywhere.
> Faster reaction to trend changes at the cost of slightly noisier
> readings.

## Quick reference

| Field | Value |
|-------|-------|
| Family | Price Oscillators |
| Input type | `f64` (single close) |
| Output type | `ZeroLagMacdOutput { macd, signal, histogram }` — multi-output |
| Output range | unbounded around zero |
| Default parameters | `(fast = 12, slow = 26, signal = 9)` |
| Warmup period (`warmup_period()`) | `ZLEMA_warmup(slow) + ZLEMA_warmup(signal) − 1` |
| Interpretation | Same as `MACD`; the `ZLEMA` substitution makes it lead `MACD` by ~`(period − 1) / 2` bars. |

## Formula

```
macd_t      = ZLEMA(close, fast)_t − ZLEMA(close, slow)_t
signal_t    = ZLEMA(macd, signal_period)_t
histogram_t = macd_t − signal_t
```

`fast` must be strictly less than `slow`. The `ZLEMA(period)` warmup
formula is `(period − 1) / 2 + period`, so a chain of two such filters
adds twice that on top.

## Parameters

| Name     | Type    | Default | Valid range | Description |
|----------|---------|---------|-------------|-------------|
| `fast`   | `usize` | `12`    | `>= 1`, `< slow` | Fast ZLEMA period. |
| `slow`   | `usize` | `26`    | `>= 1`, `> fast` | Slow ZLEMA period. |
| `signal` | `usize` | `9`     | `>= 1`           | Signal-line ZLEMA period. |

## Reference

John Ehlers' `ZLEMA` substituted into Gerald Appel's `MACD`.

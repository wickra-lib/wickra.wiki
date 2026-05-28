# Ichimoku Kinko Hyo

> The full five-line Ichimoku cloud system. Tenkan, Kijun, Senkou Span
> A/B and Chikou Span computed from rolling high/low midpoints with
> forward / backward displacement for the cloud and lagging span.

## Quick reference

| Item                | Value                                                                                                          |
|---------------------|----------------------------------------------------------------------------------------------------------------|
| Family              | Ichimoku & Charts                                                                                              |
| Input type          | `Candle` (uses `high`, `low`, `close`)                                                                         |
| Output type         | `IchimokuOutput { tenkan, kijun, senkou_a, senkou_b, chikou: Option<f64> }`                                    |
| Output range        | unbounded; tracks price scale                                                                                  |
| Default parameters  | `tenkan_period = 9`, `kijun_period = 26`, `senkou_b_period = 52`, `displacement = 26`                          |
| Warmup period       | `max(kijun_period, senkou_b_period) + displacement` (78 for defaults — Senkou A/B visible only after the shift)|
| Interpretation      | Multi-line trend / momentum / support-resistance system; cloud direction = trend bias                          |

## Formula

Let `mid(n)` denote the midpoint of the last `n` highs and lows:
`(max(high) + min(low)) / 2`. At step *t*:

```
tenkan_t   = mid(tenkan_period)            -- 9-period midpoint
kijun_t    = mid(kijun_period)             -- 26-period midpoint
senkou_a_t = visible at t: ((tenkan + kijun) / 2) computed at step t - displacement
senkou_b_t = visible at t: mid(senkou_b_period) computed at step t - displacement
chikou_t   = close at step t - displacement
```

Senkou A/B are shifted *forward* `displacement` bars on the chart (drawn
into the future from the bar that produced them); the streaming view
exposes the value that is currently visible at bar *t*, i.e. the one
that was computed `displacement` bars ago. The two Senkou Spans
together form the **Kumo** (cloud). See
`crates/wickra-core/src/indicators/ichimoku.rs`.

## Parameters

| Name              | Type    | Default | Constraint | Description |
|-------------------|---------|---------|------------|-------------|
| `tenkan_period`   | `usize` | `9`     | `> 0`      | Window for Tenkan-sen midpoint. |
| `kijun_period`    | `usize` | `26`    | `> 0`      | Window for Kijun-sen midpoint and Senkou A base. |
| `senkou_b_period` | `usize` | `52`    | `> 0`      | Window for Senkou Span B midpoint. |
| `displacement`    | `usize` | `26`    | `> 0`      | Forward/backward chart shift for the cloud + Chikou. |

`Ichimoku::classic()` constructs the standard `(9, 26, 52, 26)`. Any
`0` parameter returns `Error::PeriodZero`.

## Inputs / Outputs

```rust
impl Indicator for Ichimoku {
    type Input = Candle;
    type Output = IchimokuOutput;
}
```

`IchimokuOutput` carries **five `Option<f64>` fields**: any field that
is not yet defined (insufficient history) is `None`. This is a
multi-output indicator — `update` returns `Some(IchimokuOutput)` once
the very first field becomes computable, but inner fields may still be
`None` until each line has enough history. Python returns a namedtuple
with the same fields; Node returns
`{ tenkan, kijun, senkouA, senkouB, chikou }` with `null` for missing
fields.

## Warmup

`warmup_period() == max(kijun_period, senkou_b_period) + displacement`
— 78 for the classic defaults. Tenkan reaches `Some` first (at bar 9
with defaults), Kijun at bar 26, Senkou A at `kijun + displacement = 52`,
Senkou B at `senkou_b + displacement = 78`, Chikou at `displacement = 26`.

## Edge cases

- **Partial readiness.** Early bars emit `Some(IchimokuOutput { … })`
  where some fields are still `None`. Callers should check each field
  individually before using it for signal generation.
- **Constant inputs.** Highs and lows equal across the window collapse
  every midpoint to that price; all five lines converge on the same
  value once their respective windows fill.
- **Reset.** `reset()` clears the rolling-window state, the Senkou
  forward buffer and the Chikou close ring; the next bar restarts the
  full 78-bar warmup.
- **NaN / infinity.** Rejected by `Candle::new` upstream.

## Examples

### Rust

```rust
use wickra::{Candle, Ichimoku, Indicator};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut ich = Ichimoku::classic();
    for i in 0..100 {
        let base = 100.0 + (f64::from(i) * 0.2).sin() * 5.0;
        let c = Candle::new(base, base + 1.0, base - 1.0, base + 0.3, 10.0, i64::from(i))?;
        if let Some(o) = ich.update(c) {
            if let (Some(t), Some(k)) = (o.tenkan, o.kijun) {
                println!("bar {i:3}  tenkan={:6.2}  kijun={:6.2}", t, k);
            }
        }
    }
    Ok(())
}
```

### Python

```python
import numpy as np
import wickra as ta

ich = ta.Ichimoku()              # classic 9 / 26 / 52 / 26 defaults
n = 200
t = np.arange(n, dtype=np.float64)
high  = 100 + np.sin(t * 0.1) * 5 + 1
low   = 100 + np.sin(t * 0.1) * 5 - 1
close = 100 + np.sin(t * 0.1) * 5
print(ich.batch(high, low, close).shape)   # (200, 5) — five columns
```

### Node

```javascript
const ta = require('wickra');
const ich = new ta.Ichimoku();
const out = ich.batch(highArr, lowArr, closeArr);
// out is a Float64Array packing 5 values per bar
```

## Interpretation

Ichimoku is a complete trading system in one indicator:

- **Cloud direction.** Senkou A above Senkou B = bullish cloud (uptrend
  context); A below B = bearish. The Kumo "twist" (A/B crossover) often
  marks a regime change.
- **Price vs cloud.** Price above the cloud = bullish; price inside =
  consolidation; price below = bearish.
- **Tenkan/Kijun crossover.** Tenkan above Kijun = short-term momentum
  up; cross down = short-term momentum down.
- **Chikou validation.** Chikou above the price from `displacement`
  bars ago = bullish confirmation; below = bearish.

All four signals confirming is the "perfect setup". Real-world signals
usually rely on three of four being aligned.

## Common pitfalls

- **Forgetting that Senkou A/B are *displaced*.** At bar *t* the
  visible Senkou values are computed from bar *t − 26* (defaults).
  Don't compare them to *bar t* highs and lows for confirmation —
  they're the cloud projected at *t* from data 26 bars ago.
- **Chikou drawn forward instead of backward.** In a chart, Chikou is
  the current close drawn `displacement` bars *back*. The streaming
  `chikou` field exposes the close from `displacement` bars ago, so
  the chart and the streaming output line up at the same bar index.
- **Using Ichimoku on too-short windows.** With the default 78-bar
  warmup, Ichimoku is meaningless on a 100-bar series. Use it on
  windows of at least 300-400 bars (a few days of intraday or a year
  of daily data).

## References

Ichimoku Kinko Hyo (一目均衡表, *one-glance equilibrium chart*) was
designed by Goichi Hosoda over the 1930s-1960s and published in his
1969 book *Ichimoku Kinko Hyo*. The English-language reference is
Manesh Patel's *Trading with Ichimoku Clouds* (2010).

## See also

- [Indicator-HeikinAshi](Indicator-HeikinAshi) — alternative
  chart-smoothing companion in the same family.
- [Indicator-Sma](Indicator-Sma) / [Indicator-Ema](Indicator-Ema) —
  simpler trend lines for comparison.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

# TD Countdown

> Standalone Countdown phase of [`Indicator-TdSequential`](Indicator-TdSequential)
> — the 13-bar close-vs-high/low confirmation that fires once a
> Setup has armed it. Exposed as its own indicator for callers who
> already have a Setup signal source.

## Quick reference

| Item                | Value                                                                              |
|---------------------|------------------------------------------------------------------------------------|
| Family              | DeMark                                                                             |
| Input type          | `Candle` (uses `high`, `low`, `close`)                                            |
| Output type         | `f64` — signed countdown (positive buy, negative sell, 0 inactive)                |
| Output range        | `[-countdown_target, countdown_target]`                                            |
| Default parameters  | `setup_lookback=4`, `setup_target=9`, `countdown_lookback=2`, `countdown_target=13`|
| Warmup period       | `max(setup_lookback, countdown_lookback) + 1`                                      |
| Interpretation      | Countdown 13 fires for buy / sell exhaustion confirmation                          |

## Formula

Internally runs the same Setup gate as
[Indicator-TdSequential](Indicator-TdSequential), but `update` only
returns the Countdown component:

```
if buy_setup completed at bar t:  buy_countdown arms from bar t+1 onward
  buy_countdown += 1 every bar where close_t <= low_{t - countdown_lookback}
sell side: mirror with close >= high_{t - countdown_lookback}
```

See `crates/wickra-core/src/indicators/td_countdown.rs`.

## Parameters

Same as TD Sequential: `setup_lookback=4`, `setup_target=9`,
`countdown_lookback=2`, `countdown_target=13`.
`TdCountdown::classic()` constructs `(4, 9, 2, 13)`.

## Inputs / Outputs

`Indicator<Input = Candle, Output = f64>`. Python: `float | None`;
Node: `number | null`.

## Warmup

`warmup_period() == max(setup_lookback, countdown_lookback) + 1`.

## Edge cases

- **Setup never completes.** Countdown stays at 0 forever.
- **Multiple buy setups before Countdown completes.** Wickra's
  implementation continues the existing Countdown across new
  Setup completions (no reset on new Setup 9 — the textbook DeMark
  spec).
- **Reset.** Clears both Setup and Countdown internals.

## Examples

### Rust

```rust
use wickra::{Candle, Indicator, TdCountdown};
let mut cd = TdCountdown::classic();
```

### Python

```python
import wickra as ta
cd = ta.TdCountdown()
```

### Node

```javascript
const ta = require('wickra');
const cd = new ta.TdCountdown();
```

## Interpretation

Countdown alone exposes only the second-half of the Sequential
pipeline:

- **Countdown 13 (+13).** Buy-side exhaustion completed; a long
  mean-reversion candidate.
- **Countdown −13.** Sell-side exhaustion; short candidate.
- **0 < |Countdown| < 13.** In progress — the system is currently
  counting toward a future signal.

Use this when you want the Countdown number as a numeric feature
in a strategy and don't need Setup as a separate output (vs
[Indicator-TdSequential](Indicator-TdSequential) which exposes
both).

## Common pitfalls

- **Treating Countdown as the gate.** Setup is the gate; Countdown
  only counts after Setup arms. Without a Setup completion, this
  indicator outputs 0.

## References

Tom DeMark, *The New Science of Technical Analysis* (1994), Chapter 2.

## See also

- [Indicator-TdSequential](Indicator-TdSequential) — both Setup +
  Countdown in one struct.
- [Indicator-TdSetup](Indicator-TdSetup) — Setup-only sibling.
- [Indicator-TdCombo](Indicator-TdCombo) — parallel-Countdown faster
  variant.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

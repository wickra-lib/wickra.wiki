# TD Combo

> Variant of [`Indicator-TdSequential`](Indicator-TdSequential) where
> the Countdown phase starts in parallel with the Setup phase rather
> than after it completes — Combo's Countdown therefore typically
> finishes faster than Sequential's.

## Quick reference

| Item                | Value                                                                                  |
|---------------------|----------------------------------------------------------------------------------------|
| Family              | DeMark                                                                                 |
| Input type          | `Candle` (uses `high`, `low`, `close`)                                                |
| Output type         | `f64` — signed combined countdown (positive buy, negative sell, 0 inactive)            |
| Output range        | `[-countdown_target, countdown_target]`                                                |
| Default parameters  | `setup_lookback=4`, `setup_target=9`, `countdown_lookback=2`, `countdown_target=13`    |
| Warmup period       | `max(setup_lookback, countdown_lookback) + 1`                                          |
| Interpretation      | Combo-13 buy / sell signal — faster, slightly noisier than Sequential                  |

## Formula

Identical conditions to TD Sequential, but Combo lets the Countdown
counter increment from bar 1 of the Setup, not bar 1 after Setup
completes. The Combo Countdown therefore counts in parallel with the
Setup count and can finish at or near the same bar as Setup 9 — much
quicker than Sequential, where Countdown only arms after Setup 9.

See `crates/wickra-core/src/indicators/td_combo.rs`.

## Parameters

| Name                 | Type    | Default | Description |
|----------------------|---------|---------|-------------|
| `setup_lookback`     | `usize` | `4`     | Setup-phase close-vs-close lookback. |
| `setup_target`       | `usize` | `9`     | Setup-phase target count. |
| `countdown_lookback` | `usize` | `2`     | Countdown-phase close-vs-high/low lookback. |
| `countdown_target`   | `usize` | `13`    | Countdown-phase target count. |

`TdCombo::classic()` constructs `(4, 9, 2, 13)`.

## Inputs / Outputs

`Indicator<Input = Candle, Output = f64>`. Python: `float | None`;
Node: `number | null`.

## Warmup

`warmup_period() == max(setup_lookback, countdown_lookback) + 1`.

## Edge cases

- **Combo 13 firing at Setup 9 or shortly after.** Common in
  fast-moving markets — that's the whole design intent.
- **No setup, no count.** Combo respects the same gate logic as
  Sequential — output is 0 until momentum aligns.
- **Reset.** Clears all internal counters.

## Examples

### Rust

```rust
use wickra::{Candle, Indicator, TdCombo};
let mut td = TdCombo::classic();
```

### Python

```python
import wickra as ta
td = ta.TdCombo()
```

### Node

```javascript
const ta = require('wickra');
const td = new ta.TdCombo();
```

## Interpretation

Combo is the **fast-but-noisy** DeMark variant:

- **Combo 13.** Same conceptual exhaustion signal as Sequential 13,
  but typically arriving 1-5 bars earlier (the Countdown started
  during Setup rather than after).
- **Trade-off vs Sequential.** Faster signals = more entries =
  higher false-positive rate. Use Combo if you're comfortable with
  earlier (less confirmed) entries.

Many DeMark traders run Sequential and Combo in parallel: Combo for
"early warning", Sequential for "final confirmation".

## Common pitfalls

- **Treating Combo and Sequential as interchangeable.** They emit
  different signal streams from the same data; backtests on one
  do not apply to the other.

## References

Tom DeMark, *DeMark on Day Trading Options* (1999), Chapter 5
introduces Combo as the faster Sequential variant.

## See also

- [Indicator-TdSequential](Indicator-TdSequential) — slower, more
  confirmed sibling.
- [Indicator-TdCountdown](Indicator-TdCountdown) — Countdown-only
  variant.
- [Indicator-TdSetup](Indicator-TdSetup) — Setup-only variant.
- [Indicators-Overview](Indicators-Overview) — full taxonomy.

# Wickra

Wickra is a streaming-first technical-indicators library. Every indicator is
implemented in Rust as an O(1) state machine that consumes one input at a
time, and the same engine is exposed through ergonomic bindings for Python,
Node.js, WebAssembly, and Rust itself. The same `update` call you write inside
a live trading loop also drives the historical backtest of that same
strategy — there is no second code path that drifts behind the streaming one.

The project ships 71 indicators across eight families — moving averages,
momentum oscillators, trend & directional, price oscillators, volatility &
bands, trailing stops, volume, and price statistics — plus a small set of
supporting types (`Candle`, `Tick`, `Chain`). The Rust core forbids `unsafe`,
so every binding inherits a
memory-safe implementation. Install is one command on every supported
platform: `pip install wickra`, `cargo add wickra`, `npm install wickra` — no
system compilers, no C dependencies, no headers.

Wickra is licensed under the **PolyForm Noncommercial 1.0.0** license.
Personal projects, research, hobby trading bots, education, non-profits, and
government use are all permitted; commercial sale of the software or of
services built around it is not. If you want to use Wickra commercially,
open an issue on GitHub to discuss a separate license.

## Published versions

| Registry  | Package        | Version |
|-----------|----------------|---------|
| crates.io | `wickra`       | 0.2.1   |
| crates.io | `wickra-core`  | 0.2.1   |
| crates.io | `wickra-data`  | 0.2.1   |
| PyPI      | `wickra`       | 0.2.1   |
| npm       | `wickra`       | 0.2.1   |
| npm       | `wickra-wasm`  | 0.2.1   |

Release notes and tagged builds:
<https://github.com/kingchenc/wickra/releases>.

## Wiki contents

- [Quickstart: Python](Quickstart-Python) — `pip install wickra`, a batch
  RSI on a NumPy array, a streaming RSI loop, and the multi-column NaN
  pattern that MACD and friends share.
- [Quickstart: Rust](Quickstart-Rust) — `cargo add wickra`, batch and
  streaming via the `Indicator` and `BatchExt` traits, and the `Chain`
  combinator.
- [Quickstart: Node](Quickstart-Node) — `npm install wickra`, basic
  `SMA` and `MACD` calls, and the install surface. Windows x64 was
  previously blocked by an npm spam filter on `wickra-win32-x64-msvc`;
  that was resolved with npm Support, and 0.2.1 is the first release in
  which `npm install wickra` works end-to-end on Windows.
- [Quickstart: WASM](Quickstart-WASM) — `npm install wickra-wasm`,
  building with `wasm-pack`, and running indicators client-side in a
  browser or bundler.
- [Data Layer](Data-Layer) — the `wickra-data` crate: the CSV reader,
  the tick-to-candle aggregator, the multi-timeframe resampler, and the
  Binance live feed.
- [Streaming vs Batch](Streaming-vs-Batch) — the conceptual difference
  between Wickra's O(1) `update` and the recompute-everything loops in
  batch-only libraries, with the benchmark numbers from the project README.
- [Warmup Periods](Warmup-Periods) — a verified table of every
  indicator's `warmup_period()`, plus the reasoning behind the off-by-one
  cases (RSI(14) needs 15 inputs because it needs 14 diffs).
- [Indicator Chaining](Indicator-Chaining) — `Chain::new(first, second)`
  and `.then(third)`, with a worked EMA(14) → RSI(7) example and the rule
  for stacked warmups.
- [Cookbook](Cookbook) — copy-paste strategy recipes built on streaming
  indicators (RSI mean reversion, MACD crossover, Bollinger breakout,
  ADX-gated trend, multi-timeframe, SuperTrend trailing stop).
- [TA-Lib Migration](TA-Lib-Migration) — function-by-function mapping
  table from TA-Lib's `talib.X(...)` calls to the equivalent Wickra
  expressions.
- [FAQ](FAQ) — quick answers to the most common questions about
  warmup, NaN handling, thread safety, and the streaming-vs-batch contract.

### Indicator reference

Start with [Indicators-Overview.md](Indicators-Overview) for the full
eight-family taxonomy and the shared `Indicator` trait surface. The
per-indicator pages below cover formulas, parameters, warmup behaviour, edge
cases, and verified Rust / Python / Node examples. They are grouped by family,
mirroring the `indicators/<family>/` directory layout.

**Moving Averages** — smooth the price series to surface direction.

- [Indicator-Sma.md](Indicator-Sma)
- [Indicator-Ema.md](Indicator-Ema)
- [Indicator-Wma.md](Indicator-Wma)
- [Indicator-Dema.md](Indicator-Dema)
- [Indicator-Tema.md](Indicator-Tema)
- [Indicator-Hma.md](Indicator-Hma)
- [Indicator-Kama.md](Indicator-Kama)
- [Indicator-Smma.md](Indicator-Smma)
- [Indicator-Trima.md](Indicator-Trima)
- [Indicator-Zlema.md](Indicator-Zlema)
- [Indicator-T3.md](Indicator-T3)
- [Indicator-Vwma.md](Indicator-Vwma)

**Momentum Oscillators** — measure the rate of price change.

- [Indicator-Rsi.md](Indicator-Rsi)
- [Indicator-Stochastic.md](Indicator-Stochastic)
- [Indicator-Cci.md](Indicator-Cci)
- [Indicator-Roc.md](Indicator-Roc)
- [Indicator-WilliamsR.md](Indicator-WilliamsR)
- [Indicator-Mfi.md](Indicator-Mfi)
- [Indicator-AwesomeOscillator.md](Indicator-AwesomeOscillator)
- [Indicator-Mom.md](Indicator-Mom)
- [Indicator-Cmo.md](Indicator-Cmo)
- [Indicator-Tsi.md](Indicator-Tsi)
- [Indicator-Pmo.md](Indicator-Pmo)
- [Indicator-StochRsi.md](Indicator-StochRsi)
- [Indicator-UltimateOscillator.md](Indicator-UltimateOscillator)

**Trend & Directional** — is there a trend, and which way?

- [Indicator-MacdIndicator.md](Indicator-MacdIndicator)
- [Indicator-Adx.md](Indicator-Adx)
- [Indicator-Aroon.md](Indicator-Aroon)
- [Indicator-Trix.md](Indicator-Trix)
- [Indicator-AroonOscillator.md](Indicator-AroonOscillator)
- [Indicator-Vortex.md](Indicator-Vortex)
- [Indicator-MassIndex.md](Indicator-MassIndex)
- [Indicator-ChoppinessIndex.md](Indicator-ChoppinessIndex)
- [Indicator-VerticalHorizontalFilter.md](Indicator-VerticalHorizontalFilter)

**Price Oscillators** — difference-of-averages momentum around zero.

- [Indicator-Ppo.md](Indicator-Ppo)
- [Indicator-Dpo.md](Indicator-Dpo)
- [Indicator-Coppock.md](Indicator-Coppock)
- [Indicator-AcceleratorOscillator.md](Indicator-AcceleratorOscillator)
- [Indicator-BalanceOfPower.md](Indicator-BalanceOfPower)

**Volatility & Bands** — dispersion measures and price envelopes.

- [Indicator-Atr.md](Indicator-Atr)
- [Indicator-BollingerBands.md](Indicator-BollingerBands)
- [Indicator-Keltner.md](Indicator-Keltner)
- [Indicator-Donchian.md](Indicator-Donchian)
- [Indicator-Natr.md](Indicator-Natr)
- [Indicator-StdDev.md](Indicator-StdDev)
- [Indicator-UlcerIndex.md](Indicator-UlcerIndex)
- [Indicator-HistoricalVolatility.md](Indicator-HistoricalVolatility)
- [Indicator-BollingerBandwidth.md](Indicator-BollingerBandwidth)
- [Indicator-PercentB.md](Indicator-PercentB)
- [Indicator-TrueRange.md](Indicator-TrueRange)
- [Indicator-ChaikinVolatility.md](Indicator-ChaikinVolatility)

**Trailing Stops** — ATR-driven stop-loss trackers.

- [Indicator-Psar.md](Indicator-Psar)
- [Indicator-SuperTrend.md](Indicator-SuperTrend)
- [Indicator-ChandelierExit.md](Indicator-ChandelierExit)
- [Indicator-ChandeKrollStop.md](Indicator-ChandeKrollStop)
- [Indicator-AtrTrailingStop.md](Indicator-AtrTrailingStop)

**Volume** — price moves weighted or confirmed by traded volume.

- [Indicator-Obv.md](Indicator-Obv)
- [Indicator-Vwap.md](Indicator-Vwap)
- [Indicator-Adl.md](Indicator-Adl)
- [Indicator-VolumePriceTrend.md](Indicator-VolumePriceTrend)
- [Indicator-ChaikinMoneyFlow.md](Indicator-ChaikinMoneyFlow)
- [Indicator-ChaikinOscillator.md](Indicator-ChaikinOscillator)
- [Indicator-ForceIndex.md](Indicator-ForceIndex)
- [Indicator-EaseOfMovement.md](Indicator-EaseOfMovement)

**Price Statistics** — per-bar transforms and rolling regressions.

- [Indicator-TypicalPrice.md](Indicator-TypicalPrice)
- [Indicator-MedianPrice.md](Indicator-MedianPrice)
- [Indicator-WeightedClose.md](Indicator-WeightedClose)
- [Indicator-LinearRegression.md](Indicator-LinearRegression)
- [Indicator-LinRegSlope.md](Indicator-LinRegSlope)
- [Indicator-ZScore.md](Indicator-ZScore)
- [Indicator-LinRegAngle.md](Indicator-LinRegAngle)

## See also

- Source code: <https://github.com/kingchenc/wickra>
- Releases: <https://github.com/kingchenc/wickra/releases>
- Issue tracker: <https://github.com/kingchenc/wickra/issues>

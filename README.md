# Trading News – ForexSB

A ForexSB-compatible backtesting and walk-forward optimisation tool for economic-news trading on FX pairs. It reads pasted economic news events, simulates a fixed-lot TP/SL grid around each event, searches train/forward window combinations, and writes the results to a multi-sheet Excel workbook with a "Next Trade" signal.

> **TODO:** Confirm the project name and the news-analysis logic against the final code. The sections below are based on `strategy_engine.py` and the pasted engine script.

## Features

- **Two trading modes**
  - `surprise`: trades pairs linked to an event currency, based on Actual vs Forecast.
  - `candle_colour`: trend or fade trades, based on the colour of the previous 1-hour candle, with an optional small-body filter (`MIN_BODY_RATIO`).
- **TP/SL grid search**: take-profit and stop-loss values from $1 to $10 (1-dollar steps) on a fixed 0.01 lot (1,000 units).
- **Walk-forward window search**: tests every train/forward window pair (1–100 bars each), ranks strategies by train performance, and scores them on the forward window.
- **Best 3×3 block selection** on the PnL heatmap, to favour stable parameter regions over single spikes.
- **Cost model**
  - $0.05 fee per trade.
  - Rollover (swap) costs from broker swap points, with a triple-rollover night (`TRIPLE_ROLLOVER_WEEKDAY`, default Wednesday).
  - Extra spread on rollover bars (`ROLLOVER_EXTRA_SPREAD_*`).
- **Exit handling**: TP, SL, same-candle hits (resolved by `SAME_CANDLE_RULE`, default `sl_first`), and a Friday-evening forced close.
- **Excel output**: one workbook per run under `results/`, with heatmaps, candidate tables, and a Next Trade report.

## Requirements

- Python **3.10+** (the code uses `bytes | None` and `list[dict]` type hints). *TODO: confirm the minimum version.*
- Python packages: `numpy`, `pandas`, and an Excel writer such as `openpyxl`. *TODO: add `requirements.txt` and confirm the exact list.*
- Historical M1/M30/H1 CSV price files in the working directory, named like `EURUSD60.csv` (see below).

## Installation

```bash
git clone https://github.com/alisardari3696/trading-news-forexsb.com.git
cd trading-news-forexsb.com
pip install numpy pandas openpyxl
```

## 1. Download Data

`download_forexsb.py` fetches Dukascopy binary data from `data.forexsb.com`, converts M30 to H1 bars, and writes tab-separated CSV files with no header (for example `EURUSD60.csv`).

```bash
python download_forexsb.py
```

*TODO: document the pairs and date range options, if any.*

## 2. Strategy Settings

Edit the constants at the top of `strategy_engine.py`:

| Setting | Default | Meaning |
|---|---|---|
| `MIN_TRAIN_WINDOW` / `MAX_TRAIN_WINDOW` | 1 / 100 | Train window range (bars) |
| `MIN_FWD_WINDOW` / `MAX_FWD_WINDOW` | 1 / 100 | Forward-test window range (bars) |
| `TOP_DELTA_CUTOFF_PCT` | 50.0 | Keep the top X% of strategies by lowest train/forward delta |
| `MIN_WIN_RATE_PCT` | 0.0 | Minimum win rate to accept a strategy |
| `MIN_BODY_RATIO` | 0.5 | Candle mode: skip if previous body < X × pair average (0 = off) |
| `BUY_ONLY` | False | If True, skip every short trade |
| `TP_VALUES` / `SL_VALUES` | $1–$10 | TP and SL grid |
| `LOT_SIZE` | 0.01 | Position size per trade |
| `INITIAL_FEE_USD` | 0.05 | Fee charged once per trade |
| `TRIPLE_ROLLOVER_WEEKDAY` | 2 (Wed) | Night that counts 3×; `None` disables |
| `SAME_CANDLE_RULE` | `"sl_first"` | How to resolve TP and SL hit in one candle |
| `ROLLOVER_SPREAD_ON` | True | Add extra spread on rollover bars |
| `OUTPUT_DIR` | `./results` | Output folder |

**Note:** `NZDUSD` and `USDCAD` appear twice in the settings dictionaries. In Python, the later entry overwrites the earlier one. *TODO: remove the duplicates or confirm which values are intended.*

**Swap values:** the swap table for `EURUSD` and `GBPUSD` still contains "fill in" placeholders. Other pairs are estimated from major currencies. Replace these with your broker's actual values before relying on rollover results.

## 3. Run

```bash
python strategy_engine.py
```

The script prompts for:

1. Trading mode (`surprise` or `candle_colour`).
2. Currency group and event currency.
3. Entry time (in the event's local timezone, converted to UTC).
4. Whether to invert the event.
5. TP/SL grid settings.
6. The pasted news data (tab-separated, with a `History` date column and `Actual`/`Forecast` columns for surprise mode).

Results are saved to `results/<GROUP>_<timestamp>_ALL_RUNS_window_grid_search.xlsx`.

## Project Structure

```
.
├── strategy_engine.py      # Backtest engine, window search, Excel output
├── download_forexsb.py     # Historical data downloader (Dukascopy → CSV)
├── LICENSE                 # MIT
└── results/                # Created at runtime
```

## Roadmap / TODO

- [ ] Add `requirements.txt`.
- [ ] Document the news input format with an example file.
- [ ] Fill in the broker swap values for EURUSD and GBPUSD.
- [ ] Remove duplicate pair keys in the settings dictionaries.
- [ ] Add unit tests for the rollover and same-candle logic.
- [ ] Add an English and Persian README.

## Disclaimer

This software is for research and education. Backtest results do not guarantee future performance. Trading leveraged products carries a high risk of loss.

## License

MIT License. Copyright (c) 2026 Ali (Abbasi) Sardari. See [LICENSE](LICENSE).

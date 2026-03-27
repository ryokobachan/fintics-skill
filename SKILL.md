---
name: fintics
description: |
  Backtest and optimize trading strategies using the fintics CLI. Downloads market data from TradingView, runs backtests with 49 built-in strategies (RSI, MACD, Bollinger Bands, Ichimoku, etc.), optimizes parameters with Optuna, and supports custom strategy creation. Use when the user wants to test, analyze, or optimize a trading strategy on historical data.
allowed-tools: Bash(fintics *)
---

# fintics

Trading bot framework for backtesting and strategy optimization.

## Prerequisites

```bash
# macOS (both required — missing libomp causes OSError: Library not loaded: @rpath/libomp.dylib)
brew install ta-lib
brew install libomp
pip install fintics

# Ubuntu/Debian
sudo apt-get install ta-lib
pip install fintics
```

## Data management

```bash
# Download data (default: 1D timeframe)
fintics data download AAPL
fintics data download BTCUSD --timeframe 1H

# List downloaded data
fintics data list

# Delete data
fintics data delete GOOGL --timeframe 1H
fintics data delete AAPL          # delete all timeframes
```

## Run backtest

```bash
fintics run <symbol> [options]

# Examples
fintics run AAPL
fintics run MSFT --strategy RsiStrategy --start 2023-01-01
fintics run GOOGL --strategy BollingerBandsStrategy --params '{"t": 20, "std": 2.5}'
fintics run AAPL --strategy RsiStrategy --plot

# Custom strategy file
fintics run AAPL --strategy-file ./MyStrategy.py --plot
```

**Options:**

| Option | Default | Description |
|--------|---------|-------------|
| `--timeframe TF` | `1D` | e.g. `1H`, `1D` |
| `--strategy NAME` | `KeepPositionStrategy` | Built-in strategy name |
| `--strategy-file PATH` | — | Path to custom `.py` file |
| `--params JSON` | `{}` | Strategy parameters |
| `--start DATE` | — | e.g. `2022-01-01` |
| `--end DATE` | — | e.g. `2025-12-31` |
| `--leverage FLOAT` | `1.0` | Leverage |
| `--spread FLOAT` | `0.0` | Spread |
| `--feerate FLOAT` | `0.0` | Fee rate |
| `--no-onlybuy` | — | Allow short positions |
| `--reverse` | — | Reverse signals |
| `--plot` | — | Show performance chart |

## Optimization

```bash
# Optimize a strategy
fintics optimize AAPL --strategy RsiStrategy
fintics optimize MSFT --strategy MacdStrategy --n_trials 200 --target sharperatio --plot

# Optimize custom strategy
fintics optimize AAPL --strategy-file ./MyStrategy.py --n_trials 100 --plot

# Optimize all built-in strategies
fintics optimize_all GOOGL --n_trials 100 --target profit
```

**Optimization targets:** `profit`, `sharperatio`, `winrate`

## Strategy management

```bash
# List all 49 built-in strategies with default params
fintics strategy list

# Create custom strategy template
fintics strategy create MyStrategy
# → generates MyStrategy.py (optimization-ready template)
```

Key built-in strategies:
`RsiStrategy`, `MacdStrategy`, `BollingerBandsStrategy`, `StochasticStrategy`, `IchimokuCloudStrategy`

## Custom strategy template

```python
from fintics.strategy import Strategy
from fintics.indicator import Indicator

class MyStrategy(Strategy):
    def __init__(self, df, rsi_period=14, trial=None, reverse=False):
        if trial:
            rsi_period = trial.suggest_int('rsi_period', 5, 30)
        rsi = Indicator.RSI(df['Close'], timeperiod=rsi_period)
        df['y'] = 0
        df.loc[rsi < 30, 'y'] = 1   # buy
        df.loc[rsi > 70, 'y'] = -1  # sell
        super().__init__(df)
```

**Rules:**
- File name must match class name (e.g. `MyStrategy.py` → `class MyStrategy`)
- Set `df['y'] = 1` (buy), `-1` (sell), `0` (hold)
- Accept `trial` parameter for Optuna optimization

## Known Issues

### MacdStrategy — pandas compatibility error
`MacdStrategy` (and similar EMA-based strategies) may crash with newer pandas versions:
```
AttributeError: 'Series' object has no attribute 'EMA'
```
**Workaround:** Use `KeepPositionStrategy` (buy-and-hold baseline) or a custom strategy
with `ta-lib` directly:
```python
import talib
ema = talib.EMA(df['Close'].values, timeperiod=12)
```
Alternatively, `RsiStrategy` and `BollingerBandsStrategy` use `ta-lib` internally and are
unaffected by this issue.

## Typical workflow

```bash
# 1. Download data
fintics data download AAPL

# 2. Explore built-in strategies
fintics strategy list

# 3. Backtest
fintics run AAPL --strategy RsiStrategy --plot

# 4. Optimize
fintics optimize AAPL --strategy RsiStrategy --n_trials 200 --target sharperatio --plot

# 5. Run with best params
fintics run AAPL --strategy RsiStrategy --params '{"t": 25}' --plot
```

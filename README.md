# fintics

Trading bot framework for backtesting and optimizing trading strategies via CLI.
49 built-in strategies, Optuna-based optimization, TradingView data integration.

**Source:** https://github.com/ryokobachan/fintics

## Structure

```
fintics/
├── SKILL.md   # LLM-facing skill definition
└── README.md
```

## Prerequisites

```bash
brew install ta-lib   # macOS (required before pip install)
pip install fintics
```

## Quick start

```bash
fintics data download AAPL
fintics run AAPL --strategy RsiStrategy --plot
fintics optimize AAPL --strategy RsiStrategy --n_trials 100 --target sharperatio --plot
```

See `SKILL.md` for full command reference.

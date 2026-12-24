# math-science

Pure quantitative mathematics, statistical state estimation, machine learning, and reinforcement learning models for multi-asset regime detection, portfolio allocation, and backtest diagnostics.

This repository contains **only** the mathematical engines, learning models, training pipelines, and quantitative evaluation tools — with all web APIs, frontends, LLM/AI news crawlers, messaging webhooks, and scraped runtime data removed.

---

## Architecture

```text
math-science/
├── config/
│   ├── tickers.json                 # Asset universe configuration
│   └── trading_settings.json        # Portfolio & risk parameter defaults
├── docs/
│   └── concept_and_model.md         # Mathematical specification & model architecture
├── models/
│   ├── hmm_model_1d.pkl             # Hidden Markov Model regime estimator
│   ├── mlp_model_*.pkl              # Per-asset / multi-horizon MLP classifiers (1D, 4H, base)
│   └── rl_agent_1d/best_model.zip   # Pre-trained PPO reinforcement learning agent
├── src/
│   ├── engines/
│   │   ├── feature_engine.py        # Rolling statistical features, MCS, MLP inference & calibration
│   │   ├── regime_ensemble.py       # Supervised regime fusion & Kalman state filter
│   │   ├── risk_engine.py           # Kelly criterion sizing, conviction edges, 100% allocation invariant
│   │   ├── trend_engine.py          # Linear regression & ATR Supertrend signals
│   │   ├── smc_engine.py            # Structural order blocks, FVG, and market structure
│   │   ├── liquidity_engine.py      # Volume imbalance & liquidity pool detection
│   │   ├── session_engine.py        # Session window & exhaustion indicators
│   │   ├── entry_engine.py          # Quantitative entry scoring
│   │   ├── opportunity_gate.py      # Regime-based conviction gate
│   │   └── rl_agent.py              # PPO inference wrapper
│   ├── training/
│   │   ├── train_models.py          # Per-asset MLP training pipeline
│   │   ├── rl_environment.py        # Gymnasium portfolio environment
│   │   └── rl_trainer.py            # Stable-Baselines3 PPO trainer
│   ├── analytics/
│   │   └── backtest_diagnostics.py  # CAPM OLS regression, Sharpe/Sortino/Calmar, VaR/CVaR, Jarque-Bera
│   ├── schemas/
│   │   └── models.py                # Pydantic mathematical state schemas
│   ├── observability/
│   │   └── logger.py                # Minimal stdlib logging
│   ├── train_models.py              # Ensemble offline training (RF, HistGB, Voting, MLP, Brier calibration)
│   ├── backtest.py                  # Core quantitative backtester
│   ├── backtest_5000h.py            # 5,000-hour multi-asset dynamic backtest
│   └── quantitative_backtester.py   # Strict allocation-invariant backtester
└── requirements.txt
```

---

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Usage

### Train Models
```bash
# Train regime ensemble & base classifiers
python3 -m src.train_models

# Train per-asset MLP models
python3 -m src.training.train_models

# Train PPO reinforcement learning agent
python3 -m src.training.rl_trainer
```

### Quantitative Backtesting & Diagnostics
```bash
# Run allocation-invariant quantitative backtest
python3 -m src.quantitative_backtester

# Run 5,000-hour 1H backtest
python3 -m src.backtest_5000h
```

## Technical Reference
See [docs/concept_and_model.md](docs/concept_and_model.md) for the mathematical formulations covering Kalman state filtering, regime ensembles, Brier score calibration, Kelly sizing, and portfolio allocation invariants.

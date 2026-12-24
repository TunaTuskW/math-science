# 5,000-Hour Training & Backtest Dataset (`training-data` branch)

This branch adds the **5,000-hour multi-asset 1H OHLCV dataset** and the freshly re-run **5,000-hour dynamic rebalance backtest** outputs alongside quantitative diagnostics, while keeping `main` strictly pure math and model code.

---

## 1. Dataset Overview (`cache_5000h_ohlcv.parquet`)

- **Format**: Apache Parquet (MultiIndex columns: `(Symbol, OHLCV)`), `2.7 MB`
- **Source**: Yahoo Finance 720-day `1h` historical OHLCV bars (pure numerical market series — zero AI/news/text crawl data)
- **Timeline**: `2024-02-12 14:30:00` to `2026-12-23 20:30:00`
- **Row Count**: `30,184` union timestamps across equity, futures, macro, and 24/7 crypto calendars (`5,011` SPX hourly bars; `4,861` active evaluation bars after the `150`-bar warmup)

| Category | Symbols Included | 1H Bar Count |
| :--- | :--- | :---: |
| **Core Equities & ETFs** | `^GSPC` (SPX), `GLD`, `NVDA`, `TSLA`, `DELL`, `SPCE` | `5,011` each |
| **24/7 Digital Assets** | `BTC-USD` | `17,071` |
| **Commodities & Futures** | `CL=F` (WTI Crude), `SI=F` (Silver) | `13,390` / `13,587` |
| **Macro Yields & Volatility** | `^TNX` (10Y), `^FVX` (5Y), `^VIX`, `DX-Y.NYB` (DXY) | `4,187` / `4,187` / `9,849` / `14,145` |

---

## 2. Re-Run 5,000-Hour Backtest Summary (`2024-03-13` to `2026-12-23`)

Executed via `python3 src/backtest_5000h.py --force-download` and evaluated via `python3 src/analytics/backtest_diagnostics.py`:

| Metric | Value | Notes |
| :--- | :---: | :--- |
| **Initial Capital** | \$10,000.00 | Starting portfolio equity |
| **Final Equity** | **\$11,382.49** | **+13.82%** total return (`4.49%` CAGR) |
| **SPX Buy-and-Hold** | \$14,250.00 | **+42.50%** total return (`12.68%` CAGR) |
| **Annualized Volatility ($\sigma$)** | `3.31%` | Hourly returns scaled by $\sqrt{252 \times 6.5}$ |
| **Sharpe Ratio** | `0.67` ($R_f=0$) / `-0.02` ($R_f=4.5\%$) | High cash buffer keeps excess return near T-bill rate |
| **Max Drawdown (MDD)** | **3.00%** | Calmar ratio `1.50`; `0` circuit breaker trips |
| **Active Win Rate / Profit Factor** | `67.37%` / `1.28` | Across `527` executed rotations (`1,186` conviction blocks) |
| **Cumulative Slippage & Fees** | \$731.67 | 5–15 bps tiered liquidity friction model |
| **CAPM Regression ($N = 4,861$)** | $\alpha = -0.05\%$/yr ($p = 0.9803$), $\beta = 0.000$ | Market-neutral behavior ($R^2 = 0.0000$) |
| **Diagnostic Integrity Probes** | **0 alerts** | Zero lookahead leaks, zero allocation invariant violations |

---

## 3. Quantitative Commentary & Key Takeaways

1. **Extreme Capital Preservation vs. Cash Drag**: The portfolio averaged **88.4% Cash** (`7.9%` SPX, `1.3%` DELL, `0.9%` GLD, `0.7%` WTI, `0.6%` TSLA, `0.1%` BTC), capping maximum drawdown at just **3.00%** (`3.31%` annualized vol) — roughly one-fifth of equity volatility. However, because cash dominates, net CAGR (`4.49%`) essentially matches the `4.5%` risk-free hurdle, yielding a near-zero excess Sharpe (`-0.02`) and trailing SPX by `-28.67%`.
2. **Regime Attribution**: Nearly all positive performance came from `LIQUIDITY_DRIVEN_RALLY` (`+10.58%` across `1,972` hours) and `DEFENSIVE_RISK_OFF` (`+1.86%` with `83.0%` win rate). `NEUTRAL_TRANSITIONAL` (`-0.51%`) was the sole net drag due to rebalance churn.
3. **Friction Drag**: \$731.67 in cumulative slippage/fees represents **53% of net PnL** (\$1,382.49). Widening the rebalance deadband from 5% to 10% during `NEUTRAL_TRANSITIONAL` regimes is the highest-leverage mathematical improvement.
4. **Tail Profile**: Strong positive right-tail skewness (`+4.485`) and leptokurtic fat tails (excess kurtosis `+116.813`, Jarque-Bera $p = 0$), with 1H $VaR_{0.95} = -0.09\%$ and $CVaR_{0.95} = -0.18\%$.

---

## 4. Files Included on This Branch

- `data/cache_5000h_ohlcv.parquet` — Raw 720-day 1H OHLCV training/backtest dataset (`13` symbols)
- `data/paper_trading/backtest_5000h_equity.parquet` — Hourly equity curve, drawdown, regime, Kalman state, and asset weights (`4,861` rows)
- `data/paper_trading/backtest_5000h_ledger.csv` — Trade-by-trade execution ledger (`527` rotations)
- `data/paper_trading/backtest_5000h_summary.json` — Machine-readable summary metrics
- `reports/5000h_backtest_audit_report.md` — Full CAPM, distribution, regime, and fragility audit report

> *Note: Quantitative backtest results are for mathematical research and algorithm evaluation only, not financial advice.*

# Financial Data Lab

A series of small, self-contained projects exploring financial and economic data with Python: yield curves, interest rates, portfolios and market data...

Each project lives in its own folder, with its code, a short write-up and instructions to reproduce the results.

## Projects

| # | Project | What it shows | Stack |
|---|---------|---------------|-------|
| 01 | [US Treasury Yield Curve, 1982 to today](01-us-yield-curve-animation/) | An animated history of the US yield curve and its inversions before recessions | Python, pandas, matplotlib, FRED API |
| 02 | [Nelson-Siegel factors of the US yield curve, 1982–2026](02-nelson-siegel-yield-curve-factors/) | Level, slope and curvature of the curve over 44 years, and where the model struggles | Python, pandas, matplotlib, Nelson-Siegel, FRED API |
| 03 | [PCA of the US yield curve vs Nelson-Siegel, 1982–2026](03-pca-yield-curve-factors/) | Whether a purely statistical method recovers the level, slope and curvature of Nelson-Siegel, on levels and monthly changes | Python, NumPy, pandas, PCA, FRED API |
| 04 | [Forecasting the US yield curve: Diebold-Li vs random walk, 1982–2026](04-yield-curve-forecasting/) | Whether the Nelson-Siegel factors forecast the curve out of sample, with a Diebold-Mariano test and a robustness check | Python, NumPy, pandas, SciPy, FRED API |
| 05 | [Bitcoin vs S&P 500: is the Sharpe ratio difference real? 2015–2026](05-asset-risk-beyond-volatility/) | Whether Bitcoin's higher Sharpe ratio is distinguishable from chance, with fat tails, a paired block bootstrap and a start-date robustness check | Python, NumPy, pandas, SciPy, yfinance, FRED API |
| 06 | [Does sector diversification survive market crises? 1999–2026](06-diversification-under-stress/) | How sector correlations change in crises, a volatility correction, a stress matrix that breaks Cholesky, and a Monte Carlo of portfolio losses | Python, NumPy, pandas, yfinance |
| 07 | [Efficient frontier and downside risk, 2015–2025](07-efficient-frontier-downside-risk/) | Is the Sharpe-optimal portfolio the least risky in a crash? Tangency vs minimum variance at equal risk, out-of-sample test, VaR/CVaR under 4 methods | Python, NumPy, pandas, SciPy, yfinance, FRED API |
| 08 | [Do stocks and safe havens crash together? 2007–2026](08-equity-safe-haven-tail-dependence/) | Whether long-term Treasuries and gold still protect in stock market crashes: fat tails, rank correlations, Gaussian vs Student, Clayton and Gumbel copulas, tail-dependence probabilities and crisis regimes (2008, 2020, 2022) | Python, NumPy, pandas, SciPy, yfinance |


More projects coming soon.

## Larger projects

Full research projects with their own repository, tested Python package and continuous integration.

| Project | What it shows | Stack |
|---------|---------------|-------|
| [Bank Fragility Audit: 2023 U.S. banking turmoil](https://github.com/mattondidier/bank-fragility-2023) | Did pre-crisis balance-sheet fragilities explain which U.S. banks the stock market punished in March 2023? Event study on 306 listed banks (survivorship-bias-free), cross-sectional regressions with robustness audit, Monte Carlo inference, out-of-sample ranking of SVB, Signature and First Republic | Python, pandas, statsmodels, scikit-learn, pytest, GitHub Actions, FDIC and SEC APIs, yfinance, Tiingo |

## Getting started

```bash
git clone https://github.com/mattondidier/financial-data-lab.git
cd financial-data-lab
python -m venv venv
venv\Scripts\activate          # Windows
# source venv/bin/activate     # macOS / Linux
pip install -r requirements.txt
```

Then follow the instructions in each project folder.

## Author

**Didier Matton** | Financial Engineer | Full-Stack Data Scientist | Python, Django, VBA, BI & LLMs | Quantitative Finance

[LinkedIn](https://www.linkedin.com/in/didier-matton-8819b52a1/) · [YouTube](https://www.youtube.com/channel/UCQ_AZUFrhvHRLfTUvMzFUrw)

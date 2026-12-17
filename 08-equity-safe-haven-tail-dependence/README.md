# Do Stocks and Safe Havens Crash Together?

**English** | [Français](README.fr.md)

Government bonds and gold are expected to protect investors when equities fall. This project tests whether that protection holds where it matters most: in the extreme tails and during crises. It moves from distributions to correlations, then to copulas and tail dependence, and finally to crisis regimes.

## Research framing

**Main question:** When the stock market falls sharply, do government bonds and gold fall too?

| | Question | Hypothesis | Result |
|---|---|---|---|
| **Q1** | Are returns normally distributed? | No: extreme losses are more frequent than under normality | **Confirmed** |
| **Q2** | Do Pearson, Spearman and Kendall tell the same story? | No: Pearson is more sensitive to extremes | **Partly** (SPY-TLT only) |
| **Q3** | Which dependence model fits best? | The Student copula, because it allows joint extremes | **Confirmed** |
| **Q4** | Does the stock / safe-haven link change in crises? | Yes | **Confirmed**, depending on the type of crisis |

## Data

| Ticker | Asset |
|---|---|
| SPY | US equities (S&P 500) |
| TLT | US Treasury bonds, 20+ years |
| GLD | Gold |

- **Source:** Yahoo Finance via the `yfinance` API (data is downloaded at run time, not redistributed)
- **Period:** January 2007 to December 2026, 5,019 daily observations per asset
- **Processing:** adjusted prices, daily log returns

## Method

1. **Distributions:** skewness, excess kurtosis, Shapiro-Wilk and Jarque-Bera tests, QQ plots; maximum-likelihood fit of the normal, Student, skew-normal and skew-t distributions, compared by AIC.
2. **Correlations:** Pearson, Spearman and Kendall, with two robustness checks (Pearson without the most extreme days, and the Pearson-equivalent of Kendall's tau through Greiner's relation).
3. **Copulas:** pseudo-observations (ranks), maximum-likelihood fit of the Gaussian, Student, Clayton and Gumbel copulas (rotated for negatively dependent pairs), compared by AIC. Copula densities are written explicitly with `scipy`.
4. **Tail risk:** tail-dependence coefficient λ, joint-crash and protection probabilities implied by the fitted Student copula at the 5% and 1% thresholds (copula CDF by numerical integration), compared with observed frequencies.
5. **Crisis regimes:** 2007-2009 financial crisis, 2020 Covid crash, 2022 rate hikes (S&P 500 peak to trough), against calm periods.

## Key results

**Returns are far from normal.** Excess kurtosis ranges from 3.2 (TLT) to 13.8 (SPY). The skew-t wins for all three assets, and most of the gain comes from fat tails rather than skewness.

![QQ plots](assets/1_qq_plots.png)

**Correlation hides tail risk.** Gold is uncorrelated with stocks on average (0.08), yet it falls with SPY on 12% to 14% of SPY's worst days. The Student copula beats the Gaussian copula by more than 220 AIC points for both pairs.

![Pseudo-observations](assets/2_pseudo_observations.png)

![Copula comparison](assets/3_comparaison_copules.png)

| Fitted Student copula | 5% threshold: model / observed | 1% threshold: model / observed | λ |
|---|---|---|---|
| SPY-GLD joint crash | 16.5% / 13.9% | 13.2% / 12% | 0.116 |
| SPY-TLT joint crash | 7.1% / 4.8% | 5.4% / 8% | 0.045 |
| TLT protection (TLT in its best days) | 24.2% / 29.5% | 20.3% / 26% | 0.183 |

**Protection depends on the type of crisis.**

| Cumulative return | SPY | TLT | GLD | Spearman SPY-TLT |
|---|---|---|---|---|
| Financial crisis 2007-2009 | −54.8% | +24.9% | +24.9% | −0.44 |
| Covid 2020 | −33.4% | +14.2% | −3.1% | −0.44 |
| Rate hikes 2022 | −24.1% | **−31.2%** | −8.8% | +0.02 |
| Calm periods | | | | −0.25 |

![Correlations by period](assets/4_correlations_par_periode.png)

## Conclusion

In general, safe havens do not fall with stocks, but protection is not guaranteed. Long-term Treasuries protect in panic-driven crises (2008, 2020) and fail in an inflation-driven one: in 2022, TLT lost more than the S&P 500. Gold is uncorrelated with stocks on average, yet its large moves still coincide with equity crashes (λ ≈ 0.12). A Gaussian copula, which sets tail dependence to zero, misses this risk entirely.

## Limitations

- Few crisis days (576, of which 24 for Covid): crisis estimates are less precise.
- Copulas are estimated on fixed windows; no time-varying dependence.
- Volatility clustering is not filtered (no GARCH step).
- TLT holds 20+ year bonds, the most rate-sensitive: effects would be smaller with 10-year bonds.

## Repository structure

```
08-equity-safe-haven-tail-dependence/
├── analyse_dependance.ipynb    # full analysis (in French)
├── assets/                     # figures
├── README.md
└── README.fr.md
```

## Reproduce

```bash
pip install yfinance pandas numpy scipy matplotlib jupyter
jupyter notebook analyse_dependance.ipynb
```

Requires `scipy` 1.11 or later (Jones-Faddy skew-t). Run all cells in order; the data is downloaded at the start.

## Tools

Python · pandas · NumPy · SciPy (statistics, optimisation, numerical integration) · Matplotlib · yfinance

---

**Didier Matton** | Financial Engineer | Full-Stack Data Scientist | Python, Django, VBA, BI & LLMs | Quantitative Finance

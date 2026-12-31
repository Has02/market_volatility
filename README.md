# Market Volatility — Archived Research Note

**Status:** Shelved (documented negative result).

## Hypothesis

Does elevated stock market volatility — including massive two-sided swings (large up days *and* large down days) — act as a reliable precursor to tumultuous economic or market periods (recessions, bear markets, major drawdowns)?

## Data & Tests

Using daily Yahoo Finance data for the S&P 500 (`^GSPC`, 1928–2026, 24,851 trading days), VIX (`^VIX`, 1990–2026, 9,316 trading days), 10Y–3M Treasury yields (`^TNX` − `^IRX`, 1962–2026), and 9 SPDR sector ETFs (`XL*`, 1998–2026), we tested 22 volatility and swing metrics across:

1. **Event studies** (`t = -126` to `+126` trading days) around all 15 NBER U.S. recessions (1929–2020) and post-1990 crises.
2. **Lead/lag cross-correlations** between volatility and S&P 500 drawdowns / 21-day losses.
3. **Out-of-crisis precursor tests** on calm days (within 10% of all-time high) and non-recession days, validated with autocorrelation-preserving circular-shift permutation tests and non-overlapping alert episodes.
4. **Strict walk-forward out-of-sample tests** (`1962–1995` train → `1996–2026` test) measuring incremental predictive power over the 10Y–3M yield curve.

## Summary of Findings

- **Volatility is mostly coincident or lagging.** Across 15 NBER recessions, median 21-day realized volatility stays near its `11.8%` non-recession baseline in the 3 months before onset (`11.2%`, Wilcoxon `p = 0.85`), then surges *after* onset (`16.5%`, `p = 0.005`). Cross-correlation with strictly forward 21-day market losses peaks at negative (trailing) lags (`r = +0.305` at lag `-30d` for `21d RV`; `r = +0.418` at lag `-21d` for `VIX`) and drops near zero (`|r| ≤ 0.03`) at `+63d`.
- **Two-sided massive swings beat plain volatility, but remain too noisy alone.** Counting both `≥ +2%` and `≤ -2%` days in a 63-day window (`sqrt(up * down)`) achieves `0.623` full-sample AUC for ≥20% bear markets within 12 months on calm days (circular-shift `p = 0.008`), roughly doubling bear-market odds (`28.6%` vs. `13.7%` base rate across 14 fresh-high episodes, catching 1929, 1987, 2000, 2007, and 2022). However, ~50% of alerts were mid-cycle false alarms, and it missed quiet-start bear markets (1962–1973) and exogenous shocks (9/11, COVID-19).
- **Zero incremental value out-of-sample.** Adding stock-swing signals to the 10Y–3M yield curve *reduced* out-of-sample (`1996–2026`) ROC-AUC across every target, and intraday range (Parkinson volatility) collapsed from `0.74–0.77` in-sample to `0.49–0.50` out-of-sample:

| Model (Walk-Forward OOS `1996–2026` AUC) | Bear ≥20% in 12m (calm days) | Any Tumult in 12m (calm days) | NBER Recession in 12m |
|---|---|---|---|
| **10Y–3M Yield Curve alone** (`^TNX − ^IRX`) | **0.720** | **0.739** | **0.864** |
| Two-Sided Whipsaw (`≥2%`) alone | 0.636 | 0.548 | 0.436 |
| Intraday Range (Parkinson `21d`) alone | 0.586 | 0.492 | 0.503 |
| Yield Curve + Whipsaw | 0.704 | 0.684 | 0.828 |
| Yield Curve + Whipsaw + Parkinson | 0.650 | 0.647 | 0.792 |

## Conclusion

Stock market volatility and two-sided daily swings are primarily reactive symptoms of stress rather than reliable standalone or incremental precursors to tumultuous times. Project shelved.

## Files

- `sp500_vix_crisis_leadlag.ipynb` — Exploratory S&P 500 & VIX event study, lead/lag cross-correlation, and out-of-crisis precursor notebook.
- `first_nb.ipynb` — Initial S&P 500 constituent and `yfinance` ingestion prototype.

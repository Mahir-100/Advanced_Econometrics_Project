# US Inflation and Growth Models in R

University econometrics project (Goldsmiths, 2025) in two parts: forecasting US inflation with time-series models, and testing what explains growth across OECD countries.

The full write-up, with code and output, is in the [PDF report](Mahir_Advanced_Econometrics_Project.pdf).

**Tools:** R (urca, vars, forecast, AER, margins, boot, ggplot2)

## Part A: US inflation and capacity utilisation

How closely does US inflation move with how hard the economy's factories are running? I used 702 monthly observations from FRED, starting in 1967.

- **Each series helps predict the other.** Granger causality tests were significant in both directions (p < 0.01).
- **The evidence for a stable long-run relationship is mixed.** The Johansen test pointed to cointegration, but the Engle-Granger test did not. I estimated a VECM on the Johansen result, so its long-run findings should be read with caution.
- **The ARIMA forecast passed its autocorrelation check.** The chosen model was ARIMA(2,0,0)(2,1,0)[12], with a Ljung-Box p-value of 0.61. The residuals were not normally distributed, so its forecast intervals may be too narrow around shocks.

## Part B: Growth across OECD countries

I used the `OECDGrowth` dataset (22 countries, 1960 to 1985) to test whether investment, schooling and population growth explain differences in growth.

- **Investment had some support, but not strong support.** It was significant in the basic OLS model (p = 0.01), but not at the 5% level once I used robust standard errors (p = 0.10). Schooling was not significant in either, and nor was population growth at the 5% level.
- **Logit and probit models gave a similar picture**, with investment close to significant and schooling not.
- With only 22 countries, these results can't settle the question.

## Files

- `Mahir_Advanced_Econometrics_Project.Rmd`: source code
- `Mahir_Advanced_Econometrics_Project.pdf`: report with all output
- `data/`: extra datasets I collected but did not use in the final report

The report downloads its data from FRED and the `AER` package, so it runs without any local files.

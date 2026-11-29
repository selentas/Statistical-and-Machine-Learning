# Heteroscedasticity Diagnostics, VIF Analysis & HC3 Robust Standard Errors

This repository contains a Jupyter Notebook (`ECON3916_Lab14.ipynb`) that diagnoses violations of classical Gauss–Markov assumptions—specifically heteroscedasticity and multicollinearity—and applies Heteroscedasticity-Consistent (`HC3`) standard errors for reliable econometric inference.

---

## Overview

When residual variance scales with predicted outcomes, Ordinary Least Squares (OLS) coefficient estimates remain unbiased, but standard errors become unreliable, invalidating $t$-statistics and $p$-values. Using 250 observations of AI infrastructure and software revenue (`Nvidia_AI_Capex_Diagnostics_2026.csv`), this lab walks through visual and statistical heteroscedasticity testing, Variance Inflation Factor (VIF) screening, and robust covariance estimation.

### Key Concepts Covered
* **Baseline OLS Modeling**: Estimating `AI_Software_Revenue ~ Hardware_Capex + Data_Center_Power_MW + Cloud_GPU_Deployments` ($R^2 = 0.972$, Condition Number $= 1,380$).
* **Visual Residual Forensics**: Plotting residuals against fitted values (`sns.scatterplot`) to detect fan-shaped dispersion indicative of non-constant error variance.
* **White's Test for Heteroscedasticity (`het_white`)**: Formally rejecting homoscedasticity with an LM statistic of **57.28** ($p < 0.001$) and an $F$-statistic of **7.93** ($p < 0.001$).
* **Multicollinearity Diagnostics (`variance_inflation_factor`)**: Computing feature-level VIF scores across predictors to pinpoint collinearity between capital expenditure, power capacity, and GPU deployments.
* **HC3 Robust Standard Errors**: Re-estimating covariance matrices using MacKinnon–White `HC3` heteroscedasticity-consistent standard errors to restore valid hypothesis testing without altering point estimates.

---

## Workflow & Methodology

1. **Data Ingestion & Baseline OLS**: Loads `Nvidia_AI_Capex_Diagnostics_2026.csv` ($N = 250$) and fits an unadjusted linear model via `smf.ols()`.
2. **Visual Forensics**: Generates a Residuals vs. Fitted Values scatter plot with a zero-error reference line to inspect variance patterns.
3. **White Test Execution**: Runs `het_white()` on the model residuals and design matrix (`baseline_model.model.exog`) to test for heteroscedasticity.
4. **VIF Calculation**: Iterates across the design matrix columns to compute individual Variance Inflation Factors.
5. **HC3 Robust Estimation**: Refits the model using `cov_type='HC3'` to produce heteroscedasticity-robust standard errors and $p$-values.

---

## Prerequisites & Installation

Ensure Python 3 is installed along with the required data analysis, statistical diagnostics, and visualization libraries:

```bash
pip install pandas numpy statsmodels matplotlib seaborn

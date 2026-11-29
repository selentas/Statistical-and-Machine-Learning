# Heteroscedasticity Diagnostics, Multicollinearity (VIF) & HC3 Robust Inference

This repository contains a Python Jupyter Notebook (`ECON3916_Lab14.ipynb`) that diagnoses violations of classical Ordinary Least Squares (OLS) assumptions—specifically heteroscedasticity and multicollinearity—and applies MacKinnon–White `HC3` heteroscedasticity-consistent standard errors for valid statistical inference.

---

## Overview

When error variance is non-constant (heteroscedastic), OLS coefficient estimates remain unbiased, but standard errors, $t$-statistics, and $p$-values become unreliable. Using a 250-observation dataset (`Nvidia_AI_Capex_Diagnostics_2026.csv`), this workflow estimates a naive baseline regression modeling `AI_Software_Revenue` as a function of `Hardware_Capex`, `Data_Center_Power_MW`, and `Cloud_GPU_Deployments`, conducts visual and formal diagnostic tests, and corrects inference via `HC3` robust covariance estimation.

### Key Findings & Diagnostic Results
* **Naive Baseline OLS Model**: Achieves $R^2 = 0.972$ ($F = 2831$, $N = 250$), with statistically significant coefficients for `Hardware_Capex` ($\hat{\beta} = 1.6894$, $p < 0.001$) and `Cloud_GPU_Deployments` ($\hat{\beta} = 4.0055$, $p < 0.001$), while `Data_Center_Power_MW` appears insignificant ($\hat{\beta} = 0.3233$, $p = 0.555$). A large condition number (`1.38e+03`) signals potential multicollinearity.
* **Visual Residual Forensics**: Plotting OLS residuals against fitted values reveals fan-shaped dispersion across predicted AI software revenue levels, indicating non-constant error variance.
* **White's Test for Heteroscedasticity (`het_white`)**: Rejects the null hypothesis of homoscedasticity with an **LM Statistic of 57.28** ($p < 0.001$) and an **$F$-Statistic of 7.93** ($p < 0.001$).
* **Multicollinearity Screening (`variance_inflation_factor`)**: Evaluates feature-level Variance Inflation Factors (VIF) across the design matrix predictors to quantify collinearity among infrastructure inputs.
* **HC3 Robust Standard Errors**: Re-estimates the covariance matrix with `cov_type='HC3'` to produce valid standard errors and confidence intervals under heteroscedasticity.

---

## Notebook Workflow

1. **Data Ingestion & Baseline OLS**: Loads `Nvidia_AI_Capex_Diagnostics_2026.csv` and estimates the unadjusted `smf.ols()` specification.
2. **Visual Residual Forensics**: Generates a Residuals vs. Fitted Values scatter plot (`sns.scatterplot`) with a horizontal zero-error reference line.
3. **White's Test Execution**: Runs `het_white(baseline_model.resid, baseline_model.model.exog)` to test for heteroscedasticity.
4. **VIF Calculation**: Iterates through the design matrix columns (`baseline_model.model.exog`) to compute VIF scores for each predictor.
5. **HC3 Robust Inference**: Refits the model using `HC3` heteroscedasticity-consistent standard errors.

---

## Prerequisites & Installation

Install Python 3 along with the required data analysis, econometric, and plotting libraries:

```bash
pip install pandas numpy statsmodels matplotlib seaborn

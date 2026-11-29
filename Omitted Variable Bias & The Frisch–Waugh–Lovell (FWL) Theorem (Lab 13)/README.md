# Omitted Variable Bias & The Frisch–Waugh–Lovell (FWL) Theorem

This repository contains a Jupyter Notebook (`ECON3916_Lab13.ipynb`) that demonstrates how Omitted Variable Bias (OVB) distorts causal estimates in econometric regression and proves the Frisch–Waugh–Lovell (FWL) Theorem computationally via residual-on-residual regression.

---

## Overview

In observational real estate datasets, failing to control for confounding spatial variables can reverse the apparent sign of a structural feature. Using 1,000 California housing observations (`Zillow_California_2026_Hedonic.csv`), this lab illustrates how omitting proximity to major employment centers (`Distance_to_Tech_Hub`) induces severe upward bias on `Property_Age`, and how the FWL Theorem isolates the exact partial effect.

### Key Concepts Covered
* **Omitted Variable Bias (OVB)**: Demonstrating how a naive bivariate regression (`Sale_Price ~ Property_Age`) yields a misleading positive age premium (**+$5,573.63/year**, $R^2 = 0.757$) because older properties tend to sit closer to established tech hubs.
* **Multivariate OLS Control**: Adding `Distance_to_Tech_Hub` resolves the confounding bias, flipping the `Property_Age` coefficient to its true structural depreciation rate of **-$2,063.13/year** ($R^2 = 0.954$) while capturing a **-$7,964.24/mile** distance penalty.
* **Frisch–Waugh–Lovell (FWL) Theorem**: Manually verifying that regressing residualized `Sale_Price` on residualized `Property_Age` (after partialling out `Distance_to_Tech_Hub` from both) reproduces the exact multivariate slope coefficient (**-2063.1292**) down to floating-point precision.

---

## Workflow & Methodology

1. **Naive Bivariate Regression**: Loads `Zillow_California_2026_Hedonic.csv` ($N = 1,000$) and estimates `Sale_Price ~ Property_Age`, exposing positive omitted variable bias.
2. **Multivariate Specification**: Estimates `Sale_Price ~ Property_Age + Distance_to_Tech_Hub` using `statsmodels.formula.api` to recover the ceteris paribus effect of property age.
3. **FWL Residualization Proof**:
   * **Step 3a**: Regresses `Sale_Price ~ Distance_to_Tech_Hub` and extracts `Price_Residuals`.
   * **Step 3b**: Regresses `Property_Age ~ Distance_to_Tech_Hub` and extracts `Age_Residuals`.
   * **Step 3c**: Fits `Price_Residuals ~ Age_Residuals - 1` (no intercept) to confirm exact numerical equivalence with the multivariate coefficient.

---

## Prerequisites & Installation

Ensure Python 3 is installed along with the required data analysis and econometrics libraries:

```bash
pip install pandas statsmodels matplotlib

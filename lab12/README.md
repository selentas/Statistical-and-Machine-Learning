# Hedonic Pricing Model & Predictive RMSE Evaluation

This repository contains a Jupyter Notebook (`ECON3916_Lab12.ipynb`) that demonstrates how to specify, estimate, and evaluate a multivariable hedonic pricing regression model using `statsmodels` R-style Patsy formulas and Root Mean Squared Error (RMSE).

---

## Overview

In real estate economics, hedonic pricing models decompose the value of a property into its underlying structural and locational characteristics. Using micro-level housing data (`Zillow_ZHVI_2026_Micro.csv`), this lab transitions from classical econometric parameter estimation to out-of-sample/in-sample predictive error evaluation.

### Key Concepts Covered
* **R-Style Formula Specification (`statsmodels.formula.api`)**: Defining linear models cleanly via Patsy syntax (`Home_Value ~ Square_Footage + Property_Age + Distance_to_Transit + School_District_Rating`).
* **Hedonic Valuation Drivers**: Estimating marginal impacts of structural attributes (`Square_Footage`, `Property_Age`) and neighborhood/locational amenities (`Distance_to_Transit`, `School_District_Rating`) on `Home_Value`.
* **Predictive Evaluation (`rmse`)**: Generating fitted predictions (`results.predict()`) and quantifying average prediction error in dollar terms using Root Mean Squared Error.

---

## Workflow & Methodology

1. **Data Ingestion**: Loads `Zillow_ZHVI_2026_Micro.csv` into a `pandas` DataFrame.
2. **Formula Definition**: Specifies the linear relationship predicting `Home_Value` from four structural and locational features.
3. **OLS Model Estimation**: Fits the model via `smf.ols()` and outputs the full statistical summary table ($R^2$, $F$-statistic, parameter estimates, and $p$-values).
4. **Prediction Generation**: Computes predicted home values (`y_pred`) across the dataset.
5. **Error Quantification**: Calculates and formats the model's predictive RMSE (`$model_rmse`) using `statsmodels.tools.eval_measures.rmse`.

---

## Prerequisites & Installation

Ensure Python 3 is installed along with the required data analysis and econometrics packages:

```bash
pip install pandas numpy statsmodels matplotlib

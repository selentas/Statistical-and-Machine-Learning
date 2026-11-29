# Macroeconomic Multicollinearity & Spurious Correlation Analysis

This repository contains a Jupyter Notebook (`ECON3916_Lab10.ipynb`) designed to demonstrate the pitfalls of analyzing non-stationary macroeconomic time series in raw levels—specifically spurious correlation and severe multicollinearity—and how to resolve them using Year-over-Year (YoY) percentage growth transformations.

---

## Overview

When working with macroeconomic indicators, raw levels often share strong upward time trends, leading to misleadingly high correlation coefficients ("The Correlation Trap") and inflated Variance Inflation Factors (VIF). This project pulls historical U.S. macroeconomic data from the Federal Reserve Economic Data (FRED) database and walks through diagnosing and correcting these structural issues.

### Indicators Analyzed (2010–2024)
* **`CPIAUCSL` (`cpi`)**: Consumer Price Index (Target variable)
* **`UNRATE` (`unrate`)**: Civilian Unemployment Rate
* **`FEDFUNDS` (`fedfunds`)**: Federal Funds Effective Rate
* **`INDPRO` (`indpro`)**: Industrial Production Index
* **`M2SL` (`m2`)**: M2 Money Supply

---

## Workflow & Methodology

1. **Data Ingestion & Normalization**: Fetches monthly macroeconomic series from FRED (`2010-01-01` to `2024-01-01`), resamples them to Month Start (`MS`) frequency, and drops missing values.
2. **Spurious Correlation Visualization**: Generates a correlation heatmap of the raw data levels to highlight artificially inflated correlations driven by shared secular trends.
3. **Multicollinearity Diagnostics (VIF)**: Sets up the predictor matrix (`unrate`, `fedfunds`, `indpro`, `m2`) with an added constant to compute Variance Inflation Factors using `statsmodels`.
4. **Stationarity Transformation (YoY Growth)**: Converts trending level variables (`cpi`, `indpro`, `m2`) into Year-over-Year percentage growth rates:
   $$\text{YoY Growth}_t = 100 \times \left(\frac{X_t}{X_{t-12}} - 1\right)$$
5. **Structurally Sound Re-evaluation**: Re-plots the correlation matrix using stationary YoY growth rates alongside stationary rate variables (`unrate`, `fedfunds`) to reveal true underlying economic relationships.

---

## Prerequisites & Installation

To run this notebook locally or in Google Colab, ensure you have Python 3 installed along with the following dependencies:

```bash
pip install pandas seaborn matplotlib statsmodels pandas_datareader

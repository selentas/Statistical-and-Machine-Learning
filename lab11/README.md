# Missing Data Forensics & Categorical Encoding in Econometrics

This repository contains a Jupyter Notebook (`ECON3916_Lab11.ipynb`) that walks through diagnosing missing data mechanisms, applying conditional imputation, avoiding the dummy variable trap in Ordinary Least Squares (OLS) regression, and handling high-cardinality categorical variables using target encoding.

---

## Overview

Real-world economic and HR datasets frequently contain non-random missing values and high-cardinality categorical features that distort statistical inference if handled improperly. Using a dataset of 3,200 employee records (`messy_hr_economics.csv`), this lab demonstrates end-to-end preprocessing and econometric modeling techniques.

### Key Concepts Covered
* **Visual Forensics (`missingno`)**: Identifying **Missing at Random (MAR)** patterns by visualizing structural alignment between missing `bonus_pay` and `performance_rating` entries.
* **Grouped Conditional Imputation**: Imputing missing `base_salary` values using department-level medians rather than global averages to preserve within-group variance structures.
* **The Dummy Variable Trap**: Demonstrating how full one-hot encoding (`drop_first=False`) combined with an intercept creates perfect multicollinearity (Condition Number $\approx 6.44 \times 10^{15}$, smallest eigenvalue $\approx 2.24 \times 10^{-27}$).
* **Reference Category Encoding ($k - 1$)**: Resolving multicollinearity by dropping the baseline category (`drop_first=True`), lowering the Condition Number to **17.2**, and interpreting coefficients relative to the Engineering reference group.
* **Target Encoding (`category_encoders`)**: Compressing 800 unique `office_zip` codes into a single continuous feature (`zip_encoded`) representing conditional average salary without exploding dimensionality.

---

## Workflow & Methodology

1. **Data Ingestion**: Loads `messy_hr_economics.csv` ($N = 3,200$) directly into a `pandas` DataFrame.
2. **Missingness Matrix**: Plots a `missingno.matrix()` diagnostic chart to inspect joint missingness across columns.
3. **Conditional Imputation**: Groups records by `department` and fills missing `base_salary` values with each department's median.
4. **OLS Multicollinearity Comparison**:
   * **Trap Model**: Fits `sm.OLS(base_salary ~ const + tenure_years + dept_Engineering + dept_Marketing + dept_Sales)`, triggering a singular design matrix warning.
   * **Safe Model**: Fits `sm.OLS(base_salary ~ const + tenure_years + dept_Marketing + dept_Sales)` with `Engineering` as the baseline intercept ($R^2 = 0.744$).
5. **High-Cardinality Encoding**: Applies `ce.TargetEncoder` on `office_zip` against `base_salary` to generate `zip_encoded`.

---

## Prerequisites & Installation

Ensure Python 3 is installed along with the required scientific computing and econometrics libraries:

```bash
pip install pandas numpy statsmodels missingno category_encoders

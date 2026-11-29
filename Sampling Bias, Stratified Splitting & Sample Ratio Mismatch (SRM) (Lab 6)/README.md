# Sampling Bias, Stratified Splitting & Sample Ratio Mismatch (SRM)

This Jupyter Notebook explores data splitting integrity, sampling variance, and experimental validation in Python using the Titanic dataset and A/B test telemetry.

## Overview of Sections

### 1. Random Sampling & Sampling Bias
* **Method:** Loads the Titanic dataset ($N = 891$, baseline survival rate `38.38%`), shuffles the indices using a fixed seed (`2026`), and performs a manual 80/20 train-test split.
* **Key Finding:** Demonstrates natural sampling variance—the resulting train (`37.36%`) and test (`42.46%`) splits exhibit a **5.10% sampling bias ($\Delta$)** in target survival rates.

### 2. Correlation Analysis
* **Method:** Computes a numeric correlation matrix (`df.corr(numeric_only=True)`) to identify key feature relationships with `survived`.
* **Key Finding:** Identifies passenger class (`pclass`, $r = -0.34$) and `adult_male` ($r = -0.56$) as strong predictors, highlighting why preserving feature distributions across splits is critical.

### 3. Stratified Train-Test Split
* **Method:** Uses `sklearn.model_selection.train_test_split` with `stratify=df['pclass']` to enforce proportional class representation across subsets.
* **Key Finding:** Eliminates distribution drift across passenger classes, maintaining identical proportions (~55.1% Class 3, ~24.3% Class 1, ~20.6% Class 2) in both training and testing sets.

### 4. Sample Ratio Mismatch (SRM) Detection
* **Method:** Applies a Chi-Square Goodness-of-Fit test (`scipy.stats.chisquare`) to evaluate an A/B experiment with an expected 50/50 split (`[500, 500]`) against observed traffic (`[450, 550]`).
* **Key Finding:** Yields $\chi^2 = 10.0000$ ($p = 0.001565 < 0.01$), flagging a **Sample Ratio Mismatch (SRM)** indicative of upstream data pipeline or load-balancing issues.

## Tech Stack
* **Python 3**
* `pandas` & `numpy` (Data manipulation & manual indexing)
* `seaborn` (Dataset ingestion)
* `scikit-learn` (Stratified splitting)
* `scipy.stats` (Chi-square hypothesis testing)

High-Dimensional GDP Growth Forecasting with Lasso and Ridge Regularization
Objective

Forecast five-year average GDP per capita growth for over 120 countries using a high-dimensional set of development indicators, demonstrating the limitations of OLS in overparameterized settings and the benefits of Lasso and Ridge regularization for robust cross-country prediction.

Methodology
Collected 36 World Development Indicators from the World Bank (2013–2019) via the wbgapi Python API, covering macroeconomics, trade, education, health, infrastructure, governance, finance, natural resources, and agriculture.
Constructed a cross-sectional dataset by averaging indicators over the 2013–2019 period, resulting in ~120 country-level observations.
Standardized features and split the data into training and test sets to evaluate out-of-sample performance.
Applied Ordinary Least Squares (OLS) to demonstrate overfitting in high-dimensional settings (p ≈ n), showing extreme variance and poor test performance.
Implemented RidgeCV and LassoCV with cross-validated λ selection to regularize coefficients and improve generalization.
Visualized the Lasso Path to assess which indicators enter the model earliest and remain robust across λ values, highlighting the strongest predictors of GDP per capita growth.
Key Findings
OLS achieved nearly perfect in-sample fit (train R² ≈ 1.0) but substantially underperformed out-of-sample, illustrating severe overfitting in high p/n contexts.
RidgeCV reduced the train–test R² gap, shrinking coefficient magnitudes uniformly without eliminating predictors.
LassoCV produced a sparse model, selecting roughly 5–10 of 30+ predictors, emphasizing the most informative development indicators.
The Lasso Path revealed which indicators consistently contributed to growth forecasts, providing insights into the relative importance of macroeconomic, governance, and social factors in cross-country growth.
Regularization provided a principled method to balance bias and variance, improving predictive accuracy and interpretability in high-dimensional economic datasets.

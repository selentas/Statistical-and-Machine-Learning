# The Polynomial Trap: Bias-Variance Tradeoff

An empirical investigation into the **bias-variance tradeoff**, model complexity, and the risks of overfitting using both controlled synthetic simulations and real-world housing data.

## Overview

In predictive modeling, increasing model complexity reduces training error, but excessive flexibility often captures random noise rather than the underlying data-generating process—leading to poor out-of-sample generalization. This Jupyter Notebook illustrates this fundamental statistical learning concept in two parts:

1. **Controlled Synthetic Simulation:** Fits polynomial regression models of varying degrees ($d \in \{1, 3, 5, 7, 10, 15\}$) to noisy sine-wave data ($n_{\text{train}} = 50$, $n_{\text{test}} = 200$) to visualize underfitting, optimal complexity, and high-variance overfitting.
2. **Real-World Empirical Validation:** Evaluates model parsimony on the **Ames Housing dataset** ($1,460$ observations, $80$ features), comparing a full "kitchen-sink" specification against a streamlined 5-feature model using K-fold cross-validation.

## Key Findings

* **Training vs. Test Error Divergence:** Higher-degree polynomials achieved near-zero training RMSE on the synthetic sine wave, while out-of-sample test RMSE minimized at **degrees 3–5** before spiking dramatically due to variance.
* **Cross-Validation Efficacy:** K-fold cross-validation accurately recovered the test-optimal polynomial degree without requiring access to the held-out test set.
* **Parsimony in Applied Modeling:** On the Ames Housing dataset, a **5-feature specification** outperformed the full 80-feature kitchen-sink model in cross-validated RMSE, demonstrating that higher in-sample $R^2$ does not guarantee superior predictive accuracy.

## Technologies & Libraries

* **Python 3**
* **NumPy & Pandas:** Data generation, manipulation, and array operations
* **scikit-learn:** `PolynomialFeatures`, `LinearRegression`, `KFold`, `cross_val_score`, `mean_squared_error`, `make_pipeline`
* **Matplotlib & Plotly:** Complexity curves, fit diagnostics, and error visualization

## Setup & Usage

1. Clone this repository or download the `.ipynb` notebook file.
2. Install the required dependencies:
   ```bash
   pip install numpy pandas matplotlib plotly scikit-learn jupyter

# California Housing Outlier & Anomaly Detection

A comparative analysis of univariate statistical outlier detection versus multivariate machine learning anomaly detection using the scikit-learn California Housing dataset (`20,640` districts).

## Overview

This notebook explores data distributions, identifies collection artifacts, and contrasts two approaches to flagging anomalous districts:
1. **Univariate Statistical Detection:** Interquartile Range (IQR) / Tukey Fences applied to Median Income (`MedInc`).
2. **Multivariate Machine Learning Detection:** Isolation Forest applied across five housing and demographic features simultaneously.

## Key Findings

* **Target Ceiling Effect (`MedHouseVal`):** Distribution analysis with KDE reveals an artificial spike at `5.0` ($500,000), caused by right-censoring/capping during original census data collection.
* **Univariate Skew (`MedInc`):** Applying the standard $1.5 \times \text{IQR}$ rule flags **681 districts** as statistical outliers, isolating the extreme upper tail of high-income neighborhoods.
* **Multivariate Anomalies:** Training an `IsolationForest` (`n_estimators=100`, `contamination=0.05`) on `MedInc`, `HouseAge`, `AveRooms`, `AveBedrms`, and `Population` flags **1,032 districts**. Unlike IQR, this captures records with unusual feature combinations (e.g., disproportionately high average room counts relative to moderate median income).

## Methodology & Structure

| Section | Technique | Description |
| :--- | :--- | :--- |
| **1. Data Ingestion** | `fetch_california_housing` | Loads dataset into Pandas and plots `MedHouseVal` histogram + KDE. |
| **2. Univariate Detection** | IQR ($Q_3 + 1.5 \times \text{IQR}$) | Custom `flag_outliers_iqr()` function isolates extreme `MedInc` values. |
| **3. Univariate Visual** | Boxplot | Horizontal Seaborn boxplot illustrating right-skew in `MedInc`. |
| **4. Multivariate Detection** | `IsolationForest` | Unsupervised tree-based anomaly scoring across 5 features. |
| **5. Multivariate Visual** | Scatter Plot | `MedInc` vs. `AveRooms` (cropped to `y ∈ [0, 20]`) colored by anomaly label. |

## Requirements

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

## Usage

1. Clone the repository and navigate to the project directory.
2. Launch Jupyter Notebook or JupyterLab:
   ```bash
   jupyter notebook
   ```
3. Run all cells sequentially to reproduce the statistical summaries and visualizations.

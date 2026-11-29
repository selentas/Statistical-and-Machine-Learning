# Causal Inference & Hypothesis Testing: LaLonde Job Training Analysis

This repository contains a Jupyter Notebook (`LaLonde_Hypothesis_Testing.ipynb`) evaluating the causal impact of a job training program on post-intervention earnings using parametric and non-parametric statistical methods.

---

## 📊 Overview & Key Concepts

The analysis uses the classic **LaLonde (`lalonde.csv`)** dataset to compare 1978 real earnings (`re78`) between individuals who received job training (`treat == 1`) and a control group (`treat == 0`).

### 1. Data Segmentation & Baseline Comparison
* **Method:** Uses boolean masking in `pandas` to partition the dataset into treatment and control cohorts and computes raw average earnings (`re78`) for each group.
* **Goal:** Establishes the baseline raw difference in average earnings (the observed "signal") prior to statistical significance testing.

### 2. Parametric Testing: Welch’s Two-Sample T-Test
* **Method:** Calculates the treatment effect ($\bar{X}_{\text{treated}} - \bar{X}_{\text{control}}$) and runs Welch’s t-test (`scipy.stats.ttest_ind(..., equal_var=False)`), which does not assume equal variance between the two groups.
* **Decision Rule:** Evaluates the resulting p-value against a significance threshold of $\alpha = 0.05$ to determine whether the earnings difference is statistically significant or attributable to random chance.

### 3. Non-Parametric Validation: Exact Permutation Test
* **Method:** Executes a two-sided independent permutation test (`scipy.stats.permutation_test`) across **10,000 resamples** using a custom `difference_in_means` statistic.
* **Goal:** Cross-validates the parametric t-test p-value without relying on normality assumptions, which is particularly important given the right-skewed nature of income data.

### 4. Earnings Distribution Visualization
* **Method:** Plots overlapping Kernel Density Estimate (KDE) curves using `seaborn` and `matplotlib` to visually compare the 1978 earnings distributions, variance, and tail behavior of the treated and control groups.

---

## 🛠️ Tech Stack & Dependencies

* **Python 3.x**
* **Pandas** – Data ingestion, boolean masking, and group aggregation
* **NumPy** – Numerical array handling
* **SciPy (`scipy.stats`)** – Welch’s t-test and Monte Carlo permutation testing
* **Matplotlib & Seaborn** – Kernel Density Estimation (KDE) distribution plotting

---

## 🚀 Getting Started

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/yourusername/your-repo-name.git](https://github.com/yourusername/your-repo-name.git)
   cd your-repo-name

# Propensity Score Matching (PSM): LaLonde Causal Inference Analysis

This repository contains a Jupyter Notebook (`LaLonde_PSM.ipynb`) demonstrating how to mitigate selection bias in observational data using **Propensity Score Matching (PSM)** and **Nearest Neighbors** on the classic LaLonde job training dataset.

---

## 📊 Overview & Key Concepts

In observational studies, comparing raw outcomes between treated and untreated groups often produces misleading results due to confounding variables. This notebook contrasts a naive baseline comparison against a matched-cohort workflow using `lalonde.csv`.

### 1. Naive Baseline Comparison
* **Method:** Computes the unadjusted difference in 1978 real earnings (`re78`) between individuals who received job training (`treat == 1`) and the unmatched control group (`treat == 0`).
* **Result:** Yields a misleading negative difference of **-\$635.03** ($p = 0.3342$), illustrating how pre-existing socioeconomic differences obscure the true treatment effect.

### 2. Propensity Score Estimation
* **Method:** Fits a Logistic Regression classifier (`LogisticRegression(solver='liblinear')`) predicting treatment assignment (`treat`) across eight baseline covariates:
  * Demographics & Education: `age`, `educ`, `black`, `hispan`, `married`, `nodegree`
  * Pre-intervention Earnings: `re74`, `re75`
* **Goal:** Condenses multi-dimensional covariate profiles into a single scalar probability (`pscore`) representing each subject's likelihood of receiving treatment.

### 3. 1-to-1 Nearest Neighbor Matching
* **Method:** Uses `NearestNeighbors(n_neighbors=1)` to pair each treated individual with the control unit having the closest propensity score (`pscore`).
* **Goal:** Constructs a balanced pseudo-randomized sample (`matched_df`) to enable an apples-to-apples estimation of the Average Treatment Effect on the Treated (ATT).

### 4. Statistical Evaluation
* **Method:** Uses `scipy.stats.ttest_ind` to evaluate the earnings differential and statistical significance across treatment and control cohorts.

---

## 🛠️ Tech Stack & Dependencies

* **Python 3.x**
* **Pandas** – Data ingestion, cohort filtering, and DataFrame concatenation
* **NumPy** – Array indexing and numerical operations
* **Scikit-Learn** – Logistic Regression (`sklearn.linear_model`) and Nearest Neighbors matching (`sklearn.neighbors`)
* **SciPy (`scipy.stats`)** – Independent two-sample t-testing

---

## 🚀 Getting Started

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/yourusername/your-repo-name.git](https://github.com/yourusername/your-repo-name.git)
   cd your-repo-name
   ```

2. **Install required packages:**
   ```bash
   pip install pandas numpy scipy scikit-learn jupyter
   ```

3. **Ensure dataset placement:**
   Place `lalonde.csv` in the root directory alongside the notebook (or upload it to your Google Colab runtime before executing Cell 1).

4. **Launch the notebook:**
   ```bash
   jupyter notebook
   ```

---

## 📝 Code Note
* **Evaluating the Matched Sample:** In Cell 5, `diff` and `stats.ttest_ind` currently reference the original unmatched `control['re78']` DataFrame rather than `matched_control['re78']`. Swapping `control` for `matched_control` in that final cell will output the post-matching ATT estimate.

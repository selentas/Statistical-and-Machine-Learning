# Statistical Foundations for Risk & Quantitative Trading

This repository contains a Jupyter Notebook (`Quant_Risk_Foundations.ipynb`) that simulates and visualizes three core statistical theorems essential for quantitative trading, algorithmic strategy evaluation, and risk management.

---

## 📊 Overview & Key Concepts

### 1. The Law of Large Numbers (LLN) & Sports Betting Vig
* **Simulation:** Models 5,000 sequential bets for a bettor with an exact 50% true win probability (`true_skill = 0.50`) against standard `-110` sportsbook odds (which require a **52.38%** win rate to break even).
* **Takeaway:** Short-term variance frequently creates the illusion of profitability. Over a large sample size ($n = 5,000$), the cumulative win rate converges to the true expected value (50%), guaranteeing a long-term loss against the house edge.

### 2. Sampling Error Audit
* **Simulation:** Draws 3 independent random samples ($n = 50$) from a normally distributed population with a known true mean ($\mu = 35.27\%$).
* **Takeaway:** Quantifies how finite sample sizes naturally deviate from the true underlying parameter ($\text{Error} = \bar{x} - \mu$), illustrating why small-sample strategy backtests or user evaluations can appear artificially strong or weak purely due to random noise.

### 3. The Central Limit Theorem (CLT)
* **Simulation:** Generates a heavily right-skewed "Crypto Universe" population of 100,000 data points using a log-normal distribution to mimic fat-tail market returns. Runs 1,000 Monte Carlo trials drawing sample sizes of $n = 1$, $n = 2$, and $n = 30$.
* **Takeaway:** Demonstrates that regardless of how skewed or chaotic the underlying asset distribution is, the distribution of sample means converges to a symmetric normal (bell-shaped) distribution as sample size increases ($n \ge 30$).

---

## 🛠️ Tech Stack & Dependencies

* **Python 3.x**
* **NumPy** – Random sampling, distributions, and cumulative calculations
* **Matplotlib** – Data visualization and multi-panel subplots
* **Seaborn** – Statistical distribution plotting (histograms and KDE curves)

---

## 🚀 Getting Started

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/yourusername/your-repo-name.git](https://github.com/yourusername/your-repo-name.git)
   cd your-repo-name

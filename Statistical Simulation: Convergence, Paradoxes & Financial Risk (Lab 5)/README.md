# Jupyter Notebook Overview

This Jupyter Notebook (`.ipynb`) contains three Python simulations demonstrating statistical concepts, along with a concluding analytical note:

## 1. Law of Large Numbers (`simulate_law_of_large_numbers`)
* **What it does:** Simulates 5,000 fair coin flips (`0` or `1`) and calculates the running cumulative average at each flip.
* **Output:** Generates a line plot showing the proportion of heads fluctuating wildly at the beginning before stabilizing and converging toward the theoretical probability of **0.5** as the sample size increases.

## 2. The Monty Hall Problem (`monty_hall_sim`)
* **What it does:** Simulates 10,000 iterations of the classic three-door game show puzzle, comparing the win rates of sticking with the initial choice versus switching doors after the host reveals a non-prize door.
* **Output:** Prints out the empirical probabilities, confirming that staying wins roughly **1/3 (~34.08%)** of the time while switching wins roughly **2/3 (~65.92%)** of the time.

## 3. SaaS Revenue Monte Carlo Risk Model (`saas_risk_model`)
* **What it does:** Runs 10,000 simulations to forecast net revenue from a $10M baseline. It models customer churn using a normal distribution (10% mean, 2% standard deviation) and incorporates extreme market shocks using a heavy-tailed Student's t-distribution (`df=3`).
* **Output & Bug Note:** Calculates the probability of revenue decline and the 95% Value at Risk (VaR), plotting a histogram of the projected outcomes.
  * *Code Note:* In the current code, `fat_tail` isn't scaled to dollars (`np.random.standard_t(df=3)` generates numbers mostly between -5 and +5, which is negligible next to $10,000,000), and `sales_sims` is commented out. Because new sales are excluded and churn is strictly positive, the simulation shows a **100.00%** probability of revenue decline, with a 95% VaR of **$8,678,893.81**.

## 4. Concluding Markdown Note
* Summarizes the practical trade-off in financial modeling: **fat-tailed distributions** better capture real-world extreme events (requiring higher capital reserves, though outliers make exact estimates noisier), whereas **normal distributions** produce cleaner, more stable reserve estimates at the cost of underestimating tail risk.

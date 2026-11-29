# The Big Mac Index: Purchasing Power Parity (PPP) & Currency Valuation

An applied economics and data analysis notebook exploring **Purchasing Power Parity (PPP)** and foreign exchange valuation using *The Economist's* Big Mac Index.

## Overview

Purchasing Power Parity (PPP) suggests that exchange rates should adjust over the long run so that an identical basket of goods—in this case, a McDonald's Big Mac—costs the same across different countries. This Jupyter Notebook implements the Big Mac Index methodology from scratch and compares results against *The Economist's* full historical dataset:

1. **Manual PPP & Valuation Calculation:** Computes USD-equivalent prices, implied PPP exchange rates, and percentage currency under/overvaluation relative to the US Dollar across 19 economies (January 2015 snapshot).
2. **Currency Valuation Visualization:** Generates a diverging horizontal bar chart ranking currencies from most undervalued to most overvalued against a 0% fair-value benchmark.
3. **Full Dataset Integration:** Connects directly to *The Economist's* official GitHub repository to load the complete historical Big Mac dataset (`big-mac-full-index.csv`), including GDP-adjusted PPP metrics.

## Methodology

For each country $i$, currency valuation relative to the US Dollar is derived in three steps:

$$\text{Dollar Price}_i = \frac{\text{Local Price}_i}{\text{Actual Exchange Rate}_i}$$

$$\text{Implied PPP}_i = \frac{\text{Local Price}_i}{\text{US Price}}$$

$$\text{Valuation (\%)}_i = \left( \frac{\text{Implied PPP}_i - \text{Actual Exchange Rate}_i}{\text{Actual Exchange Rate}_i} \right) \times 100$$

## Key Findings (January 2015 Snapshot)

* **Most Undervalued Currencies:** The Russian Ruble (**-71.6%** at $1.36), South African Rand (**-53.7%** at $2.22), and Indonesian Rupiah (**-53.2%** at $2.24) traded significantly below their implied PPP exchange rates relative to the US benchmark ($4.79).
* **Most Overvalued Currencies:** Only two economies in the sample traded above US parity—the Norwegian Krone (**+31.5%** at $6.30) and the Brazilian Real (**+8.8%** at $5.21).
* **Closest to Fair Value:** The British Pound (**-8.6%**), Australian Dollar (**-10.0%**), and Euro (**-10.7%**) sat closest to the USD fair-value threshold.

## Technologies & Libraries

* **Python 3**
* **Pandas & NumPy:** Tabular data construction, vectorized financial calculations, and remote CSV ingestion
* **Matplotlib & Seaborn:** Diverging bar plots and statistical data visualization

## Setup & Usage

1. Clone this repository or download the `.ipynb` notebook file.
2. Install the required dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter

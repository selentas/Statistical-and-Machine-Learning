# Guatemala Macroeconomic Benchmarking (2000–2024)

This repository contains a Python Jupyter Notebook designed to fetch, process, and visualize key macroeconomic indicators for **Guatemala (`GTM`)** using the World Bank API (`wbgapi`), benchmarking its economic development against **Upper Middle Income (`UMC`)** economies and the **World (`WLD`)** average.

## Overview

The notebook automates the retrieval of World Bank development indicators from 2000 to 2024, computes derived macroeconomic metrics for Guatemala, and generates comparative visualizations to assess long-term trends in standard of living and economic growth.

## Indicators Tracked

Data is pulled directly from the World Bank database across 12 core macroeconomic indicators:

| Indicator Code | Variable Name | Description |
| :--- | :--- | :--- |
| `NY.GDP.PCAP.KD` | `GDP_Per_Capita_Const` | GDP per capita (constant 2015 US$) — Standard of Living |
| `NY.GDP.MKTP.KD` | `GDP_Const` | GDP (constant 2015 US$) — Economic Size |
| `SL.TLF.CACT.ZS` | `Labor_Part_Rate` | Labor force participation rate (% of total population ages 15+) |
| `SL.UEM.TOTL.ZS` | `Unemployment_Rate` | Unemployment, total (% of total labor force) |
| `SL.TLF.TOTL.IN` | `Labor_Force_Total` | Labor force, total |
| `FP.CPI.TOTL.ZG` | `Inflation_CPI` | Inflation, consumer prices (annual %) |
| `NY.GDS.TOTL.ZS` | `Gross_Dom_Savings` | Gross domestic savings (% of GDP) |
| `NE.GDI.TOTL.ZS` | `Gross_Cap_Formation` | Gross capital formation (% of GDP) |
| `NE.EXP.GNFS.ZS` | `Exports_GDP` | Exports of goods and services (% of GDP) |
| `NE.IMP.GNFS.ZS` | `Imports_GDP` | Imports of goods and services (% of GDP) |
| `GC.TAX.TOTL.GD.ZS` | `Tax_Rev_GDP` | Tax revenue (% of GDP) |
| `NE.CON.GOVT.ZS` | `Gov_Exp_GDP` | General government final consumption expenditure (% of GDP) |

## Derived Macroeconomic Metrics

In addition to raw World Bank series, the script calculates four derived metrics specifically for Guatemala (`df_gtm`):

- **Natural Rate of Unemployment (`Natural_Rate_Unemp`)**: 5-year rolling moving average of the total unemployment rate.
- **Labor Productivity (`Productivity`)**: Real output per worker (`GDP_Const / Labor_Force_Total`).
- **Net Capital Outflow (`NCO`)**: Trade balance proxy (`Exports_GDP - Imports_GDP`).
- **Fiscal Budget Balance (`Budget_Balance`)**: Difference between tax revenue and government expenditure as a percentage of GDP (`Tax_Rev_GDP - Gov_Exp_GDP`).

## Visualizations Included

1. **Real GDP Per Capita Trend (Guatemala)**: Line plot illustrating Guatemala's standard of living trajectory in constant 2015 US dollars.
2. **Multi-Economy Benchmarking**: Comparative line chart plotting Guatemala's real GDP per capita against the Upper Middle Income (`UMC`) and World (`WLD`) averages.
3. **Side-by-Side Growth & Living Standards**: Two-panel subplot contrasting Guatemala's aggregate real GDP growth (`GDP_Const`) alongside the standard of living benchmark (`GDP_Per_Capita_Const`).

## Getting Started

### Prerequisites

Ensure you have Python 3.8+ installed along with the following dependencies:

```bash
pip install wbgapi pandas matplotlib seaborn

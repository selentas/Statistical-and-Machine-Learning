The Illusion of Growth & The Composition Effect

Deflating History with FRED

Objective

This project investigates whether rising wages in the United States represent genuine improvements in worker purchasing power or merely a statistical illusion driven by inflation and workforce composition changes. Using live data from the Federal Reserve Economic Data (FRED) API, the analysis reconstructs over 50 years of wage history in real terms and isolates distortions that emerged during the COVID-19 pandemic.

The goal is to separate true labor-market gains from measurement artifacts that can mislead policymakers, investors, and the public.

Methodology

The project was built as an end-to-end Python data pipeline using fredapi, pandas, and matplotlib.

Live Data Ingestion via FRED API
Nominal wage data (AHETPI) and consumer price inflation (CPI) were pulled directly from the Federal Reserve’s FRED database. CPI was used to deflate nominal wages, producing a long-run real wage series.

Detection of the 2020 Wage Anomaly
When wages were plotted in real terms, a sharp spike appeared in 2020—suggesting a sudden surge in worker purchasing power during the pandemic.

Composition Effect Correction with ECI
To test whether this spike reflected true wage growth or statistical distortion, the Employment Cost Index (ECIWAG) was retrieved from FRED.
Unlike standard averages, ECI holds job composition constant, allowing for a clean comparison over time.

Rebasing and Divergence Analysis
Both wage measures were rebased to a common index and plotted together, revealing how standard wage averages diverged from the composition-adjusted ECI during the pandemic.

Key Findings — The Pandemic Paradox

This analysis reveals two critical truths about modern wage data:

1. The Money Illusion
Despite large increases in nominal pay over the past half-century, real wages have remained largely flat once inflation is accounted for. Workers are earning more dollars, but not more purchasing power.

2. The Pandemic Paradox
The dramatic wage “boom” in 2020 was not driven by rising labor demand. It was caused by millions of low-wage workers losing their jobs, which mechanically raised the average wage of the remaining workforce.
The Employment Cost Index shows that true wage growth remained stable—exposing the spike as a composition effect, not a real economic gain.

Together, these results demonstrate how misleading raw averages can be and why composition-adjusted metrics are essential for understanding the real state of the labor market.

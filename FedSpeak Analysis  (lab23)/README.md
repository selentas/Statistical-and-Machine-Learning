FedSpeak Analysis — NLP on FOMC Minutes
Objective

This project applies natural language processing (NLP) techniques to Federal Open Market Committee (FOMC) meeting minutes to quantify sentiment, identify structural patterns in central bank communication, and analyze how tone has evolved across economic regimes.

Methodology
Collected and preprocessed FOMC meeting minutes spanning 20+ years
Performed text cleaning including tokenization, lemmatization, and stop-word removal
Constructed a TF-IDF document-term matrix using both unigrams and bigrams to capture semantic nuance
Computed sentiment metrics using the Loughran-McDonald financial dictionary, focusing on:
Net sentiment (positive − negative tone)
Uncertainty scores
Visualized temporal trends in sentiment and uncertainty across monetary policy cycles
Reduced dimensionality of TF-IDF features using Principal Component Analysis (PCA)
Applied K-Means clustering to identify latent thematic groupings in FOMC communications
Conducted a comparative analysis of sentiment distributions before and after the COVID-19 pandemic
Key Findings
Distinct communication regimes emerged: Clustering revealed clear groupings corresponding to periods of economic expansion, financial crisis, and recovery phases, indicating that FOMC language systematically adapts to macroeconomic conditions.
Crisis periods show elevated uncertainty: Both the 2008 financial crisis and COVID-19 era exhibited sharp increases in uncertainty scores, accompanied by more cautious and complex language.
Post-COVID communication shift: Compared to the pre-COVID period, FOMC minutes show higher dispersion in sentiment, reflecting heightened ambiguity in policy outlook and economic conditions.
Gradual normalization of tone: Following crisis spikes, sentiment trends tend to revert toward neutral levels, suggesting a stabilization in forward guidance once uncertainty subsides.

Causal ML — Double Machine Learning for 401(k) Policy Evaluation
Objective

Estimate the causal effect of 401(k) eligibility on household net financial assets using modern Double Machine Learning techniques that correct for regularization bias in high-dimensional settings.

Methodology
Regularization Bias Demonstration
Simulated a data-generating process (TRUE ATE = 5.0) to show that naïve application of LASSO shrinks the treatment effect toward zero, illustrating bias in causal contexts
Double Machine Learning (DML) Framework
Implemented a Partially Linear Regression (PLR) model within the DoubleML framework
Used Random Forest learners to flexibly estimate nuisance components (outcome and treatment models)
Cross-Fitting for Orthogonalization
Applied 5-fold cross-fitting to reduce overfitting and ensure valid causal inference via Neyman orthogonality
Empirical Application (401(k) Data)
Estimated the Average Treatment Effect (ATE) of 401(k) eligibility on net financial assets
Leveraged high-dimensional covariates to control for observed confounding
Heterogeneity Analysis (CATE)
Computed Conditional Average Treatment Effects across income quartiles
Visualized subgroup estimates with confidence intervals to assess distributional effects
Key Findings
Naïve regularization methods (e.g., LASSO) substantially attenuate the estimated treatment effect, confirming the presence of regularization bias in causal estimation settings
The DoubleML PLR approach recovers a consistent estimate of the causal effect of 401(k) eligibility on net financial assets of approximately $[YOUR_ATE_HERE], indicating a positive and economically meaningful impact
Treatment effects exhibit heterogeneity across income groups:
Lower-income households show [weaker/moderate] effects, suggesting limited capacity to utilize tax-advantaged savings
Middle-income households experience [stronger effects], consistent with binding savings incentives
Higher-income households show [the strongest/diminishing] effects, reflecting greater ability to contribute and benefit from eligibility
Overall, the results highlight that 401(k) eligibility not only increases wealth accumulation on average but does so unevenly across the income distribution, with important implications for policy targeting

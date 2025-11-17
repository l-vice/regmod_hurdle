# Regression Modeling of Promotional Effects — Hurdle and GAMLSS Framework
## Computational Finance I — Advanced Regression and Distributional Modeling Series

Objective
---------
The goal of this project is to model consumer purchase behavior under various promotional strategies using **Hurdle** and **GAMLSS** models.  
The analysis investigates how **price promotions, retail campaigns, and catalog offers** influence the number of items purchased, accounting for **zero inflation** and **distributional asymmetry**.

Full Report
------------
The complete HTML analysis report can be viewed online here:  
[View HTML Report](https://l-vice.github.io/regmod_hurdle/09092025_hurdle_model_report_LBK.html)

Methodology
------------
Model Framework:
- Data Structure: panel data with individual-level purchase counts over 24 months
- Dependent Variable: number of items purchased (`item`)
- Predictors: `pricepromo`, `retailpromo`, `catalogpromo`, `income`, `gender`, `married`,  
  plus macroeconomic controls (`gdp.pc`, `co2.pc`, `pop`, `edu`, `ci`)
- Distributions Tested:
  - Poisson, Negative Binomial, and Logarithmic (LG)
  - Zero-inflated and Hurdle versions of each
- Final Model: **Logarithmic Hurdle model (LGH)** via `gamlss`
- Diagnostics: residual analysis, overdispersion testing, AIC/BIC ranking
- Implementation: `gamlss` and `VGAM` packages in R

Key Results
------------
- The **Hurdle LG** model provided the best fit across all specifications.  
- Zero inflation was successfully handled via the Hurdle component.  
- Promotional variables (`pricepromo`, `retailpromo`, `catalogpromo`) showed significant positive effects on purchase probability.  
- Income and education increased spending propensity, while environmental and demographic factors had smaller marginal effects.  

Tools
-----
Language: R    
IDE: RStudio  
Platform: Windows 11  
Version Control: Git and GitHub  

References
----------
- Rigby, R. A., & Stasinopoulos, D. M. (2005). Generalized additive models for location, scale and shape (with discussion). *Applied Statistics*, 54, 507–554.  
- Cameron, A. C., & Trivedi, P. K. (2013). *Regression Analysis of Count Data*. Cambridge University Press.  
- Zeileis, A., Kleiber, C., & Jackman, S. (2008). Regression models for count data in R. *Journal of Statistical Software*, 27(8).  
- Hilbe, J. M. (2011). *Negative Binomial Regression*. Cambridge University Press.  

Author
------
Luka

Email: lukabojovic@gmail.com  

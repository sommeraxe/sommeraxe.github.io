---
layout: page
---
<p class="message">
  I have been involved in a a variety of projects as part of both independent research with professors and academic courses. You can find a few of them below.
</p>

## Ongoing research

### Penalized least squares framework for large-scale time series forecasting

As part of a joint project between North Carolina State University and IIT Bombay (with Prof. Sujit Ghosh), we are developing a unified penalized least squares estimator using lasso-type regularization. The framework simultaneously performs automatic lag selection for autoregressive dynamics and adaptive basis expansion for smooth trend estimation. We are conducting an empirical investigation across 100,000 heterogeneous, multi-resolution time series using rolling-origin evaluation schemes and robust, scale-free accuracy metrics.

### Sub-national malaria burden estimation in India (ICMR collaboration)

Working at the National Disease Modeling Consortium (NDMC), IIT Bombay (with Prof. Usha Ananthakumar), in collaboration with the Indian Council of Medical Research (ICMR), I use statistical models to estimate the sub-national disease burden of malaria in India and compute Disability-Adjusted Life Years (DALYs). This work also involves translating modeling findings and policy implications for stakeholders in the Indian government.

---

## Completed research

### Count data modeling and forecasting using generalized time series regression

Conducted at NDMC, IIT Bombay, this project investigated Generalized Linear Autoregressive Moving Average (GLARMA) models with a negative binomial distribution to capture overdispersion and temporal dependence in malaria incidence. To mitigate variance inflation in multi-step forecasts, I designed a stochastic Monte Carlo simulation engine using median extraction of conditional means. We demonstrated predictive stability across multiple horizons via rolling-origin cross-validation and verified distributional assumptions using Randomized Quantile Residual diagnostics.

*Manuscript under review in PLOS ONE (2026).*  [<a href="https://doi.org/10.48550/arXiv.2606.25902">Preprint</a>]

### Modeling malaria incidence using penalized zero-inflated regression

At NDMC, IIT Bombay, I applied Zero-Inflated Negative Binomial regression with an Elastic Net penalty to model highly zero-inflated malaria count data while performing simultaneous variable selection. The framework addressed severe multicollinearity among 15 land use–land cover, meteorological, and demographic covariates to produce stable coefficient estimates. Model fit and distributional assumptions were evaluated through simulation-based scaled quantile residual diagnostics using the DHARMa framework.

### Time series forecasting of malaria in Indian states

In a joint project between North Carolina State University and IIT Bombay, we developed and evaluated time series models for predicting malaria cases across eight Indian states, comparing polynomial regression with seasonal components, lagged difference models, and ARIMA. Alongside model fitting, residual analysis, and rolling forecast validation, I developed an interactive R Shiny application that allows researchers and public health officials to run these predictive models for real-time forecasting and decision-making support.

*Published in Malaria Journal (2025).*  [<a href="https://doi.org/10.1186/s12936-025-05526-z">Paper</a>] [<a href="https://github.com/sommeraxe/malaria-ts">Code</a>]

### Statistical modeling of malaria in Maharashtra

For my Master's thesis at the Koita Centre for Digital Health (KCDH), IIT Bombay (advised by Prof. Usha Ananthakumar), I applied generalized linear models to predict malaria cases across districts in Maharashtra. The study compared Poisson, negative binomial, and log-normal distributions and included an exhaustive analysis of modeling errors, alongside related statistical and machine learning modeling of malaria incidence in Mumbai.

*Presented at the 44th International Symposium on Forecasting (ISF 2024); related Mumbai study published at the AIHA Workshop, ICPR 2024.*  [<a href="https://drive.google.com/file/d/1egFzTuj1tQ7xuROspKRg-ThbP0hxKdVt/view?usp=sharing">Slides</a>]

### Transfer learning for blood cell image classification

At KCDH, IIT Bombay (with Prof. Nirmal Punjabi), I evaluated pre-trained CNN architectures—ResNet-50, VGG19, ResNet-18, VGG16, and Inception V3—for erythroblast differentiation and blood cell image classification. By pairing a pre-trained ResNet-50 feature extractor with classical machine learning classifiers (k-NN, random forest, SVM, and XGBoost), we benchmarked a classifier-enhanced framework tailored to settings with limited training data.

*Published in the Proceedings of ICPR 2024.*  [<a href="https://doi.org/10.1007/978-3-031-78122-3_2">Paper</a>] [<a href="https://arxiv.org/abs/2411.15592">Preprint</a>] [<a href="https://github.com/MicroBuddha/Erythroblast">Code</a>]

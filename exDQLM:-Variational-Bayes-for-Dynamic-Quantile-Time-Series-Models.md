# exDQLM: Fast and Flexible Dynamic Quantile Inference

## Background

Dynamic Quantile Linear Models (DQLMs) are used to model changing behavior in extreme events or time-varying quantiles in applications such as climate, finance, or hydrology. Existing tools for dynamic quantile regression either lack scalability, flexibility for real-time inference, or support for multivariate modeling. The exDQLM R package provides a Bayesian framework for univariate dynamic quantile regression, but currently relies on MCMC methods.

This project will enhance exDQLM by introducing scalable Variational Bayes (VB) inference, adding multivariate quantile support, and improving package design and computational efficiency.

## Related Work

Many packages on CRAN support quantile regression (e.g., quantreg, bayesQR, qrjoint), but most focus on static models. Packages such as dynquant implement dynamic models but are limited in Bayesian support or generality. This project fills the gap by building a fast, extensible, and scalable Bayesian framework for dynamic quantile regression.

## Details of the Coding Project

This project will:
- Implement the Coordinate Ascent Variational Inference (CAVI) algorithm for exDQLM
- Introduce Laplace/Delta approximation for intractable parameters (sigma, gamma)
- Implement VB updates for auxiliary variables and latent states using Kalman filtering
- Extend support to multivariate and high-dimensional quantile time series
- Add posterior predictive quantile synthesis (PPQS) for non-crossing quantiles
- Improve Rcpp integration for performance and CRAN readiness

Deliverables:
- Complete VB inference implementation
- Efficient C++ routines for initialization and Kalman updates
- Multivariate DQLM support
- Non-crossing quantile synthesis via PPQS
- Full documentation, tests, and a package vignette

## Expected Impact

This project will make exDQLM usable for large datasets and real-time applications. It will extend the capabilities of Bayesian quantile regression in R, enabling researchers to perform fast, scalable, and coherent dynamic quantile inference.

## Mentors

Evaluating Mentor: Raquel Barata (Penn State) – [rxb875@psu.edu](mailto:rxb875@psu.edu)
Co-Mentor: Rebecca Killick (Lancaster University) – [r.killick@lancaster.ac.uk](mailto:r.killick@lancaster.ac.uk)

## Tests

- **Easy**: Implement and validate the Extended Asymmetric Laplace (exAL) distribution in C++
- **Medium**: Implement Kalman filtering and smoothing in C++ and compare with R's dlm package
- **Hard**: Implement dynamic quantile regression using exAL and VB in R and validate posterior inference

## Contributor Contact

- Antonio Aguirre – [jaguir26@ucsc.edu](mailto:jaguir26@ucsc.edu) | [[GitHub](https://github.com/AntonioAPDL)](https://github.com/AntonioAPDL)
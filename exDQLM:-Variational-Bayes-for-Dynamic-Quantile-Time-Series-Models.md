# exDQLM: Variational Bayes for Dynamic Quantile Models

## Background

Dynamic Quantile Linear Models (DQLMs) are powerful tools for analyzing time-evolving behavior in extreme events and heterogeneous data. However, inference in these models—especially for large-scale and high-frequency time series—can be computationally demanding. The `exDQLM` R package offers a Bayesian framework to estimate quantile state-space models using MCMC, but users would benefit greatly from scalable inference alternatives.

This project enhances the `exDQLM` package by introducing Variational Bayes (VB) inference, providing faster estimation tools, improved diagnostics, and better interoperability with modern R Bayesian tools.

## Related Work

The `exDQLM` package is already available on [CRAN](https://cran.r-project.org/web/packages/exdqlm/index.html). It builds on the foundational work from [UCSC-SOE-21-10](https://tr.soe.ucsc.edu/sites/default/files/technical-reports/UCSC-SOE-21-10.pdf).

In R, dynamic models are often implemented in `dlm`, `bsts`, `KFAS`, and more recently through Bayesian interfaces like `brms` or `rstan`. However, few offer tools for quantile-based modeling with latent dynamics or support scalable variational inference. This project fills that gap.

## Details of Your Coding Project

This project will:
- Implement the full Coordinate Ascent Variational Inference (CAVI) algorithm for exDQLM models.
- Introduce auxiliary variable updates and Laplace approximations for complex parameter blocks.
- Optimize inference using Kalman filtering and smoothing algorithms in C++ (`Rcpp`).
- Support initialization and state evolution via discount-based covariance updates.
- Improve package structure, documentation, testing, and reproducibility.
- Ensure compatibility with `posterior`, `bayesplot`, and CRAN Bayesian ecosystem.

Deliverables:
- Functions for updating each VB parameter block (sigma, gamma, latent states, auxiliary variables).
- C++ implementation of Kalman filtering and initialization routines.
- Unit tests for update functions and full VB inference loop.
- A vignette demonstrating model fitting, forecasting, and diagnostics.
- Documentation aligned with `roxygen2` and CRAN requirements.

## Expected Impact

By adding variational inference to `exDQLM`, users will be able to:
- Scale up modeling to long time series.
- Perform approximate posterior inference in seconds instead of minutes.
- Use quantile-based latent models in real-time applications such as hydrology, environmental monitoring, and finance.
- Extend the framework to multivariate and structured quantile modeling over time.

The improvements make `exDQLM` more accessible, faster, and compatible with the modern R Bayesian stack.

## Mentors

- **Evaluating Mentor**: Raquel Barata, [rxb875@psu.edu](mailto:rxb875@psu.edu) — Instructor at Penn State and creator of `exDQLM`
- **Mentor**: Rebecca Killick, [r.killick@lancaster.ac.uk](mailto:r.killick@lancaster.ac.uk) — Professor at Lancaster University with extensive GSoC and time series experience

## Tests

Potential contributors are encouraged to complete one or more of the following:

- **Easy**: Implement a truncated normal sampler in R or Rcpp and compare its expected values to those from the `truncnorm` package.
- **Medium**: Write a Kalman filter function (in R or C++) for a simple local level model and return filtered means and variances.
- **Hard**: Implement a basic variational inference loop for a Normal likelihood with Inverse-Gamma prior and check convergence diagnostics.

Feel free to share your solutions in a GitHub repo and email the mentors with the link.

## Contributor Contact

- Antonio Aguirre (Contributor) – [jaguir26@ucsc.edu](mailto:jaguir26@ucsc.edu)

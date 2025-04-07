## Background

Bayesian quantile regression is gaining traction across fields like climate science, finance, and hydrology for its ability to model conditional distributions beyond the mean. However, despite its growing relevance, there is currently no efficient, fully Bayesian, and scalable R package that supports **dynamic quantile regression for time series data**.

The `exDQLM` package—based on the **Extended Asymmetric Laplace (exAL)** distribution and **Dynamic Linear Models (DLMs)**—addresses this need. Developed by Raquel Barata, `exDQLM` introduces **Bayesian time-varying quantile modeling** via state-space methods. This project aims to expand and optimize the package by incorporating **Variational Bayes (VB)** inference, **C++ acceleration**, and **multivariate support**—making `exDQLM` a go-to tool for practitioners and researchers alike.

## Related work

Bayesian quantile regression tools in R are somewhat fragmented. Packages like:

- [`[quantreg](https://cran.r-project.org/package=quantreg)`](https://CRAN.R-project.org/package=quantreg) provide robust frequentist quantile regression;
- [`[bayesQR](https://cran.r-project.org/package=bayesQR)`](https://CRAN.R-project.org/package=bayesQR) offers Bayesian quantile regression for cross-sectional data;
- [`[dynquant](https://github.com/shihchengyen/dynquant)`](https://github.com/shihchengyen/dynquant) enables fast estimation for dynamic models but lacks Bayesian inference.

None of the above supports **dynamic**, **Bayesian**, and **multivariate** quantile regression in a **scalable** and **modular** fashion.

`exDQLM` stands out by supporting sequential learning via **Kalman filter-based updates**, and it is ready to be expanded with **fast variational inference** and **parallel quantile estimation**.

## Details of your coding project

This project will extend the `exDQLM` package into a robust and modular framework for **Bayesian quantile regression** in time series settings. You'll contribute to:

- Implementing **Variational Bayes (VB)** inference via Laplace/Delta approximation (Wang & Blei, 2012) in R and C++.
- Implementing **Kalman filter and smoother algorithms** in C++ (`RcppArmadillo`) for dynamic latent state updates.
- Adding **parallel quantile estimation** using `RcppParallel`.
- Introducing a **Posterior Predictive Quantile Synthesis (PPQS)** method for **non-crossing quantiles**.
- Extending support for **multivariate time series models**.
- Designing modular APIs compatible with `rstan`, `bayesplot`, and `tidyverse`.
- Adding vignettes, unit tests, and benchmarking.

This will result in a fast, flexible, and extensible package suitable for researchers working with time-evolving distributions and uncertain environments.

## Expected impact

This project will empower the R ecosystem with a modern tool for **Bayesian time series quantile regression**, useful in areas such as:

- **Environmental modeling** (e.g., extreme rainfall, river discharge forecasting),
- **Finance** (e.g., Value-at-Risk estimation),
- **Health economics** (e.g., modeling costs and treatment outcomes).

By combining theoretical rigor, computational speed, and user-friendly design, this project will fill a gap in the Bayesian time series modeling landscape.

## Mentors

Contributors, please contact mentors below after completing at least one test.

- **EVALUATING MENTOR:** Rebecca Killick – [[r.killick@lancaster.ac.uk](mailto:r.killick@lancaster.ac.uk)](mailto:r.killick@lancaster.ac.uk), Professor at Lancaster University, R package author and long-time R-GSoC mentor.
- **MENTOR:** Raquel Barata – [[rxb875@psu.edu](mailto:rxb875@psu.edu)](mailto:rxb875@psu.edu), creator of `exDQLM`, Ph.D. in Statistics from UCSC, instructor at Penn State.

## Tests

Please complete one or more of the following tests before reaching out to mentors:

- **Easy:**  
  Implement and validate the `exAL` distribution in R or C++ (density, cdf, quantile, and sampler). You may follow Yan & Kottas (2017) for the theoretical formulation. See [[example](https://github.com/AntonioAPDL/GSoC-2025/tree/main/tasks/task_easy)](https://github.com/AntonioAPDL/GSoC-2025/tree/main/tasks/task_easy).

- **Medium:**  
  Implement a Kalman filter and smoother in C++ for a univariate DLM. Expose it to R via `RcppArmadillo` and compare with the output from the [`[dlm](https://cran.r-project.org/package=dlm)`](https://CRAN.R-project.org/package=dlm) package.

- **Hard:**  
  Implement a **Bayesian dynamic quantile regression** model via **Variational Bayes**, using the Laplace/Delta approximation for non-conjugate priors. Validate your implementation against existing models from `dynquant`, `bayesQR`, or `qrjoint`.

You may also check [[Barata et al. (2022)](https://tr.soe.ucsc.edu/sites/default/files/technical-reports/UCSC-SOE-21-10.pdf)](https://tr.soe.ucsc.edu/sites/default/files/technical-reports/UCSC-SOE-21-10.pdf) for model background.

## Solutions of tests

Please post links to your [GitHub](https://github.com/AntonioAPDL) with your test solutions here.

- Antonio Aguirre – [GitHub](https://github.com/AntonioAPDL) –  
  [[Easy Test](https://github.com/AntonioAPDL/GSoC-2025/tree/main/tasks/task_easy)](https://github.com/AntonioAPDL/GSoC-2025/tree/main/tasks/task_easy) |  
  Medium Test: Pending |  
  Hard Test: Pending

---

**More information about the package:**  
- CRAN: [[exDQLM](https://cran.r-project.org/package=exDQLM)](https://cran.r-project.org/package=exDQLM)  
- Paper: [[Technical Report UCSC-SOE-21-10 (PDF)](https://tr.soe.ucsc.edu/sites/default/files/technical-reports/UCSC-SOE-21-10.pdf)](https://tr.soe.ucsc.edu/sites/default/files/technical-reports/UCSC-SOE-21-10.pdf)  
- GitHub Repository: [https://github.com/AntonioAPDL/GSoC-2025](https://github.com/AntonioAPDL/GSoC-2025)

---

## Final Notes

This project is ideal for contributors who enjoy working at the intersection of **Bayesian statistics**, **computational methods**, and **efficient software design**. You'll gain hands-on experience in:

- **Probabilistic modeling**
- **High-performance computing**
- **Open-source development**
- **Bayesian machine learning**

We're excited to work with you. Reach out after completing at least one test and let’s enhance Bayesian quantile modeling in R together!

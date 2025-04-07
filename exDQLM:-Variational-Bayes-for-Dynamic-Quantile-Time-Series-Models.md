## Background

Time series modeling is central to climate, economics, and hydrology forecasting applications. Traditional mean-based inference methods often fail to capture dynamic behavior at the distribution tails. **Quantile regression** offers a robust alternative by modeling various points in the response distribution. However, efficient, fully Bayesian, and scalable methods for dynamic quantile regression remain limited in R.

The **exDQLM** package—leveraging the Extended Asymmetric Laplace (exAL) distribution and Dynamic Linear Models (DLMs)—provides a Bayesian framework for time-varying quantile estimation. This project will enhance exDQLM by incorporating Variational Bayes (VB) inference, C++ acceleration, and multivariate support to produce a state-of-the-art tool for dynamic quantile regression.

---

## Related Work

| Package    | Approach       | Features                                      | Limitations                                         |
|------------|----------------|-----------------------------------------------|-----------------------------------------------------|
| **quantreg**  | Frequentist  | Robust quantile regression                   | Lacks dynamic Bayesian methods                      |
| **bayesQR**   | Bayesian     | Bayesian quantile regression for cross-sectional data | Limited support for time dynamics                    |
| **dynquant**  | Frequentist      | Time-dependent quantile estimation           |  Limited modelling features and scalability issues           |

None of the existing packages fully address dynamic, Bayesian, and multivariate quantile regression in a scalable and modular fashion.

---

## Details of the Coding Project

This project will extend exDQLM into a comprehensive framework for **Bayesian dynamic quantile regression** by:

| Area of Improvement | Description |
|------------------|-------------|
| **Variational Bayes (VB) Inference** | Implement VB inference using Laplace/Delta approximations for non-conjugate priors to enable fast, scalable posterior updates. |
| **C++ Acceleration** | Use `Rcpp` and `RcppParallel` to implement core routines (e.g., Kalman filtering and smoothing) in C++ for enhanced performance. |
| **Modular Design** | Decompose the model into distinct components (trend, seasonality, regression) with individual evolution and observation matrices, then combine them into a complete state-space model. |
| **Posterior Predictive Quantile Synthesis (PPQS)** | Synthesize multiple quantile estimates into a coherent posterior predictive distribution, ensuring non-crossing quantiles. |
| **Multivariate Extensions** | Extend the framework to handle multivariate time series for joint quantile estimation. |
| **Documentation and Testing** | Provide comprehensive documentation, unit tests, and vignettes for reproducibility and ease of use. |

---

## Expected Impact

The enhanced exDQLM package will serve as a robust tool for:

- **Environmental Modeling:** Forecasting extreme weather and hydrological events.
- **Finance:** Estimating tail risks and Value-at-Risk measures.
- **Health Economics:** Modeling extremes in treatment outcomes and cost distributions.

Its combination of state-space modeling, efficient VB inference, and C++ acceleration will offer a competitive and innovative solution for Bayesian time series analysis in R.

---

## Mentors

Contributors, please contact the mentors below after completing at least one test:

| Mentor            | Role                   | Email                                    | Institution                  |
|-------------------|------------------------|------------------------------------------|------------------------------|
| **Rebecca Killick** | Evaluating Mentor      | [r.killick@lancaster.ac.uk](mailto:r.killick@lancaster.ac.uk) | Lancaster University, UK     |
| **Raquel Barata**  | Co-Mentor              | [rxb875@psu.edu](mailto:rxb875@psu.edu)                    | Penn State University, USA   |

---

## Tests

Contributors, please complete one or more of the following tests before reaching out to the mentors:

- **Easy Test:**  
  Implement a Kalman filter and smoother in C++ for a univariate DLM using `RcppArmadillo`, and compare the results with those from the [dlm package](https://CRAN.R-project.org/package=dlm) in R.
  
- **Medium Test:**  
  Implement and validate the exAL distribution functions (`dexal`, `pexal`, `qexal`, `rexal`) in R/C++ using the formulation from Yan & Kottas (2017).

- **Hard Test:**  
  Develop a Bayesian dynamic quantile regression model using Variational Bayes (VB) with Laplace/Delta approximations for non-conjugate parameters. Validate your implementation against models from `dynquant`, `bayesQR`, or `qrjoint`.

Please post links to your GitHub test results for review.

---

## Test Solutions

- **Antonio Aguirre** – [GitHub: AntonioAPDL](https://github.com/AntonioAPDL)  
  - **Easy Test:** Pending  
  - **Medium Test:** [exAL Implementation](https://github.com/AntonioAPDL/GSoC-2025/tree/main/tasks/task_medium)  
  - **Hard Test:** In-Progress

---

## Additional Information

| Resource                      | Link                                                                                  |
|-------------------------------|---------------------------------------------------------------------------------------|
| **CRAN Package:** exDQLM        | [exDQLM on CRAN](https://cran.r-project.org/package=exDQLM)                              |
| **Technical Report:** UCSC-SOE-21-10 | [UCSC-SOE-21-10 (PDF)](https://tr.soe.ucsc.edu/sites/default/files/technical-reports/UCSC-SOE-21-10.pdf) |
| **R-GSoC Official Page**      | [R GSoC 2025 Projects](https://github.com/rstats-gsoc/gsoc2025/wiki/table-of-proposed-coding-projects) |

---

## Final Comments

We invite motivated contributors to join us in refining and expanding the **exDQLM** package. If you are passionate about Bayesian statistics, time series analysis, and high-performance computing, this project is an excellent opportunity to contribute to a state-of-the-art tool.

For any questions or to express interest, please reach out directly to the mentors.

---

*Feel free to edit this page as needed. We look forward to collaborating with you!*

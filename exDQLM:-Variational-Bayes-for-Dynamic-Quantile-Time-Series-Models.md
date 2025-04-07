---

## Background

Time series modeling is at the heart of many forecasting applications, including climate, economics, and hydrology. However, traditional methods often focus on mean-based inference, which is limited in capturing dynamic behavior at the tails of the distribution. Quantile regression provides a more robust alternative, allowing users to model any part of a response distribution. Bayesian quantile regression is gaining traction across fields such as climate science, finance, and hydrology for its ability to model conditional distributions beyond the mean response. Despite its growing importance, there is limited software for efficient, fully Bayesian, and scalable dynamic quantile regression for time series data.

The `exDQLM` package—based on the Extended Asymmetric Laplace (exAL) distribution and Dynamic Linear Models (DLMs)—addresses this gap by offering a Bayesian framework for time-varying quantile modeling. This project aims to expand and optimize the package by incorporating improvements on its Variational Bayes (VB) inference, C++ acceleration, and multivariate support, making `exDQLM` a robust tool for both researchers and practitioners.

---

## Related Work

Existing R packages for quantile regression include:
- [`quantreg`](https://CRAN.R-project.org/package=quantreg), which provides robust frequentist quantile regression for tabular data,
- [`bayesQR`](https://CRAN.R-project.org/package=bayesQR), offering Bayesian quantile regression for cross-sectional data,
- [`dynquant`](https://github.com/shihchengyen/dynquant), which supports dynamic quantile estimation but does not implement a fully Bayesian framework, nor is it scalable.

None of these packages fully addresses dynamic, Bayesian, and multivariate time series quantile regression in a scalable, modular, and efficient manner.

---

## Details of the Coding Project

This project will extend the `exDQLM` package into a comprehensive framework for Bayesian dynamic quantile regression. The enhancements include:

- **Variational Bayes (VB) Inference:**  
  Implement VB inference using Laplace/Delta approximations for non-conjugate priors. This will enable fast and scalable posterior updates.
  
- **C++ Acceleration:**  
  Leverage `Rcpp` and `RcppParallel` to implement core computational routines (e.g., Kalman filtering and smoothing) in C++ for improved performance, as well as parameter updates.
  
- **Modular Design:**  
  Decompose the model into distinct, customizable components for trend, seasonality, and regression. Each component will have its own evolution and observation matrices, which are then combined into a complete state-space model.
  
- **Posterior Predictive Quantile Synthesis (PPQS):**  
  Develop a method to synthesize multiple quantile estimates into a coherent posterior predictive distribution, ensuring non-crossing quantiles.
  
- **Multivariate Extensions:**  
  Expand the framework to handle multivariate time series, enabling joint quantile estimation for multiple response variables.
  
- **Documentation and Testing:**  
  Include comprehensive documentation, unit tests, and vignettes to ensure reproducibility and ease of use.

---

## Expected Impact

The enhanced `exDQLM` package will provide an operational tool for dynamic quantile regression with applications in:

- **Environmental Modeling:** Forecasting extreme weather events and hydrological extremes.
- **Finance:** Estimating tail risk and Value-at-Risk measures for long tail behavior.
- **Health Economics:** Modeling extremes at treatment outcomes and cost distributions.

State-space modeling, efficient VB inference, and C++ acceleration would make this project deliver a competitive and innovative tool for Bayesian time series analysis in R.

---

## Mentors

Contributors, please get in touch with the mentors below after completing at least one test:

- **Evaluating Mentor:**  
  **Rebecca Killick** – [r.killick@lancaster.ac.uk](mailto:r.killick@lancaster.ac.uk)  
  Visiting Professor at Lancaster University; experienced R package developer and long-time R-GSoC mentor.

- **Co-Mentor:**  
  **Raquel Barata** – [rxb875@psu.edu](mailto:rxb875@psu.edu)  
  Creator of `exDQLM`, Ph.D. in Statistics from UCSC, and instructor at Penn State.

---

## Tests

Contributors, please complete one or more of the following tests before reaching out to the mentors:

- **Easy Test:**  
  Implement a Kalman filter and smoother in C++ for a univariate Dynamic Linear Model (DLM) using `RcppArmadillo`, and compare the results with those from the [`dlm`](https://CRAN.R-project.org/package=dlm) package in R.

- **Medium Test:**  
  Implement and validate the exAL distribution functions (`dexal`, `pexal`, `qexal`, `rexal`) in R/C++ using the theoretical formulation from Yan & Kottas (2017).  
  [Examine Task Easy on GitHub](https://github.com/AntonioAPDL/GSoC-2025/tree/main/tasks/task_easy).

- **Hard Test:**  
  Develop a Bayesian dynamic quantile regression model using Variational Bayes (VB) with Laplace/Delta approximations for non-conjugate parameters. Validate your implementation against models from `dynquant`, `bayesQR`, or `qrjoint`.

Please post links to your GitHub test results for review.

---

## Solutions of Tests

- **Antonio Aguirre** – [GitHub: AntonioAPDL](https://github.com/AntonioAPDL)  
  - **Easy Test:** Pending
  - **Medium Test:** [exAL Implementation](https://github.com/AntonioAPDL/GSoC-2025/tree/main/tasks/task_medium)    
  - **Hard Test:** In-Progress

---

## Additional Information

- **CRAN Package:** [exDQLM on CRAN](https://cran.r-project.org/package=exDQLM)
- **Technical Report:** [UCSC-SOE-21-10 (PDF)](https://tr.soe.ucsc.edu/sites/default/files/technical-reports/UCSC-SOE-21-10.pdf)

---

## Final Notes

We invite motivated contributors to join us in refining and expanding the `exDQLM` package. If you are passionate about Bayesian statistics, time series analysis, and high-performance computing, this project is an excellent opportunity to contribute to a state-of-the-art tool.

For any questions or to express interest, please get in touch with the mentors directly.

---

Feel free to edit this page as needed. We look forward to collaborating with you!

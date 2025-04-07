project_wiki = """
## Fast and Flexible Dynamic Quantile Inference: exDQLM

### Background
Time series modeling is at the heart of many forecasting applications, including climate, economics, and hydrology. However, traditional methods often focus on mean-based inference, which is limited in capturing dynamic behavior at the tails of the distribution. Quantile regression provides a more robust alternative, allowing users to model any 'distributional-quantile-attribute' of a response distribution. 

The `exDQLM` package implements Bayesian dynamic quantile regression models using state-space formulations.. This GSoC project aims to improve `exDQLM` by improving its computational efficiency, adding improved Variational Bayes (VB) for scalable and fast inference, and enabling multivariate time-series quantile modeling.

### Related Work
The foundational framework for this project is described in [Barata and Sansó (2022)](https://tr.soe.ucsc.edu/sites/default/files/technical-reports/UCSC-SOE-21-10.pdf), which introduced `exDQLM` as an R package for Bayesian Dynamic Quantile Linear Models.

Related packages include:
- [`quantreg`](https://cran.r-project.org/package=quantreg): Classical-frequentist quantile static regression.
- [`bayesQR`](https://cran.r-project.org/package=bayesQR): MCMC-based Bayesian quantile static regression.
- [`dynquant`](https://CRAN.R-project.org/package=dynquant): Simple Dynamic quantile modeling.
- [`SPQR`](https://github.com/niloyb/SPQR): Semi-parametric quantile static regression using Gaussian processes.
- [`qrjoint`](https://cran.r-project.org/web/packages/qrjoint/index.html): Joint quantile static regression models.

While these packages offer various perspectives on quantile estimation, few support dynamic updates, Bayesian inference, and multivariate forecasting simultaneously.  

### Details of your coding project
This project will:

- Implement a **Variational Bayes (VB)** inference algorithm for Bayesian dynamic quantile regression using the **Extended Asymmetric Laplace (exAL)** distribution.
- Develop **Kalman filtering and smoothing** algorithms in C++ for efficient VB updates of dynamic states.
- Add **posterior predictive quantile synthesis (PPQS)** to avoid quantile crossing and aggregate multi-quantile inference.
- Extend current models to support **multivariate time series**.
- Ensure seamless integration with `bayesplot`, `rstan`, and other Bayesian R tools found in the ecosystem.
- Improve visualization and user interface design following `tidyverse` principles.
- Optimize codebase for scalability using `Rcpp` and `RcppParallel`.

### Expected Impact
The upgraded `exDQLM` package will serve as a flexible framework for applied researchers and practitioners to build scalable, interpretable, and robust probabilistic inference and forecasting models.

Its impact includes:
- Making **Bayesian quantile modeling** more accessible and efficient.
- Providing a **fast alternative to MCMC** using VB with Laplace/Delta approximations.
- Extending inference capabilities to **multivariate and high-dimensional data**.
- Creating a robust and reproducible tool aligned with modern Bayesian practices in R.

### Mentors
- **Evaluating Mentor:** Raquel Barata (<rxb875@psu.edu>)
- **Co-Mentor:** Rebecca Killick (<r.killick@lancaster.ac.uk>) 

### Tests
Contributors should attempt one or more of the following before applying:

- **Easy:** Implement the Extended Asymmetric Laplace (exAL) distribution in C++ and validate the implementation. Code available: [exAL Task Easy Implementation](https://github.com/AntonioAPDL/GSoC-2025/tree/main/tasks/task_easy)

- **Medium:** Implement Kalman Filtering and Smoothing in C++, expose it to R via `Rcpp`, and validate it against R's `dlm` package.

- **Hard:** Implement Bayesian dynamic quantile regression in R using VB with Laplace/Delta approximation and compare results to `dynquant`.

### Test Results
| Contributor | GitHub Profile | Test |
|-------------|----------------|------|
| Antonio Aguirre | [AntonioAPDL](https://github.com/AntonioAPDL) | [Easy Test](https://github.com/AntonioAPDL/GSoC-2025/tree/main/tasks/task_easy), Medium (in progress), Hard (planned) |

### Resources & Links
- GitHub Repository: [https://github.com/AntonioAPDL/GSoC-2025](https://github.com/AntonioAPDL/GSoC-2025)
- exDQLM CRAN: [https://cran.r-project.org/package=exdqlm](https://cran.r-project.org/package=exdqlm)
- UCSC Technical Report: [https://tr.soe.ucsc.edu/sites/default/files/technical-reports/UCSC-SOE-21-10.pdf](https://tr.soe.ucsc.edu/sites/default/files/technical-reports/UCSC-SOE-21-10.pdf)
- CV: [https://antonio-aguirre.com/cv/](https://antonio-aguirre.com/cv/)

"""

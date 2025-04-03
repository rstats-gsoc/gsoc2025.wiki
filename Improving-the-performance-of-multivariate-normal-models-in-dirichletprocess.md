## Background

[dirichletprocess](https://github.com/dm13450/dirichletprocess) is a package for fitting nonparametric Bayesian models. It's all written in R and is designed to be easily adapted and modified for easy nonparametric model building. You can drop in `dirichletprocess` model objects as part of your model without having to worry about the underlying inference routines or algorithms. 

Current multivariate normal sampling in the `dirichletprocess` package is slow and doesn’t scale with large dimensions or lots of data. 
This limits how the package can be used and restricts its overall adoption. By improving the performance for multivariate normal type models the number of applications and scale of the task sit can accomplish grows significantly. This will help people use Dirichlet process type models without having to implement their own sampling schemes and instead focus on the modelling work they are most interested in. 

Dean Markwick wrote this package as part of his PhD and it has also received multiple contributions from different authors over the years. It has received some notable citations from [R Koenker](https://projecteuclid.org/journals/statistical-science/volume-34/issue-2/Comment-Minimalist-g-Modeling/10.1214/19-STS706.short) and [Chris Holmes](https://arxiv.org/pdf/2103.15671.pdf).

## Related work

Typical Dirichlet process packages require you to use their specified models and lack the flexibility in constructing custom models. They also use C++ and can be tricky to build upon, requiring more background knowledge. 

The mclust package implements EM algo with diagonal covariance matrices with several kinds of constraints (but only classical model selection, no Dirichlet process prior). M step update rules for constrained models are given in https://hal.inria.fr/inria-00074643 

## Details of your coding project

1. Try changing the imported package from `mvtnorm` to `mc2d` (function `rmultinormal` provides random normal generation vectorized on mean/covariance parameters, so it may be quicker). This requires making sure no functionality is broken after making the change and also benchmarking the difference to ensure there is an increase in performance (decrease in computation time and/or memory usage). Detailed benchmarking could also highlight other areas of potential improvement. 

The end result will provide: 
a. Robust benchmarking scripts. 
b. New methods that replace the `mvtnorm` with the `mc2d` package. 
c. Sufficient testing and checking that nothing has broken in the change over. 

2. Using a constrained covariance matrix.
This introduces a new class of models for the multivariate normal distribution to allow for a constrained covariance matrix. This will reduce the number of free parameters and speed up

The end result will provide: 
a. New class of mixture models. 
b. Tests to ensure the functionality is correct. 
c. Documentation and extension to the vignette detailing the new models. 


## Expected impact

Faster model fitting will help improve the reach of the package and make it a viable option for larger scale problems. 
Better performance also helps the environment, reducing the amount of CPU cycles needed.

## Mentors


- EVALUATING MENTOR: ???
- Other Dev: Toby Hocking <toby.hocking@r-project.org> 
- maybe mentor: Dr. Gordon Ross (co-author of the package along with Dean Markwick) who proposed a different direction for the project. Rather than focusing on the multivariate normal models, he's interested in reimplementing the core MCMC routines in C/C++/Fortran to address
performance issues.
- Maybe Mentor: Dean Markwick <dean.markwick@talk21.com>. Finance quant, experienced in Bayesian statistics. 
- IMPORTANT: Potential students would need to email Dean or one of the other authors (Gordon J. Ross [aut], Dean Markwick [aut, cre], Kees Mulder ORCID iD [ctb], Giovanni Sighinolfi [ctb], Filippo Fiocchi [ctb]) to see if one of them could be the main/evaluating mentor.

you might try asking one of the authors from the Bayesian task view, https://cran.r-project.org/web/views/Bayesian.html check their GitHub and see if there are active before emailing them or instead of email, you may just try to tag them in that issue that you created. for open-source, we prefer public communications on GitHub instead of private communications on email.

## Tests

Contributors, please do one or more of the following tests before
contacting the mentors above.

Easy 
Download the package, fit the normal mixture model to the `faithful` data set. 
Fit the multivariate normal model on the `iris` or `palmerspenguin` dataset. 
Plot the resulting distribution for both models. 

Medium
Generate some random data from a lognormal distribution mixture model. 
Fit a Dirichlet process type model to this simulated data. 
Sample new data from the posterior of the final model and summarise the 5%/95% quantiles of the simulated data. 
Explore how the prior distribution on the alpha parameter effects the number of clusters. 
Plot the alpha parameter chains after using different prior distributions to assess how long the model takes to converge. 

Hard
Write the `MixingDistribution` objects and methods to implement your own custom mixture model. 
Fit this new mixture model to some new data (real or simulated) and plot the resulting posterior distribution. 
Write out the necessary equations underlying the mixture distribution to be included in the vignette.

## Solutions of tests

Contributors, please post a link to your test results here.
- EXAMPLE CONTRIBUTOR 1 NAME, LINK TO GITHUB PROFILE, LINK TO TEST
  RESULTS.
- Vaibhav M, [GitHub](https://github.com/vai-man), [Test Results](https://github.com/Vai-Man/test-solutions-for-dirichletprocess/tree/main/easy-test)
- Priyanshu Tiwari, [GitHub](https://github.com/plato-12), [Test Results](https://github.com/plato-12/gsoc-25-tasks)
- Wenjie Lan, [GitHub](https://github.com/YancyLan), [Test Results](https://github.com/YancyLan/Test_Result_Dirichletprocess)
- Jose Calatayud Mateu, [GitHub](https://github.com/jcalataiut), [Results](https://github.com/jcalataiut/Google/tree/main/Dirichlet_process)
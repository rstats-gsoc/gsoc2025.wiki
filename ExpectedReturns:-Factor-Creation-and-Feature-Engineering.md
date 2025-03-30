# Background

In this project, you shall reproduce work related to concepts referenced in
[Expected Returns: _An Investors Guide to Harvesting Market Rewards_](https://www.wiley.com/en-us/Expected+Returns%3A+An+Investor%27s+Guide+to+Harvesting+Market+Rewards-p-9781119990727) by 
[Antti Ilmanen](https://www.aqr.com/About-Us/OurFirm/Antti-Ilmanen).
 
From the Description;

> This comprehensive reference delivers a toolkit for harvesting market rewards 
from a wide range of investments. Written by a world-renowned industry expert, 
the reference discusses how to forecast returns under different parameters. 
Expected returns of major asset classes, investment strategies, and the effects 
of underlying risk factors, such as growth, inflation, liquidity, and different 
risk perspectives, are also explained. Judging expected returns requires 
balancing historical returns with both theoretical considerations and current 
market conditions. Expected Returns provides extensive empirical evidence, 
surveys of risk-based and behavioral theories, and practical insights.

# Related work

You will use some functions found in popular `R` in finance packages such as `FactorAnalytics` and 
`PerformanceAnalytics`. While extremely helpful, these packages do not completely construct factors, variables, or features
which is the aim of this project. Making this work open source stands to help a large cross-section of those working in the industry and hobbyists who want to gain a deeper understanding of these methods. 


# Details of the `Expected Returns` project

This will be a series of functions to create a factor analysis framework researchers can use to input data, 
and construct any factor they wish.

Mentors will guide your understanding of the topic, support the learning of good 
practices in software development for quantitative finance using `R`, and 
provide quality market data for testing & validating these approaches.

Students engaged in this project will obtain a deeper understanding of:  
 
- 1. Developing R packages
- 2. Creating variables for statistical or machine learning analysis
- 3. Factor Analysis & Active Portfolio Management  
- 4. How can researchers use a factor analysis framework to input data and construct any factor they wish


# Repositories containing existing work useful for porting functions to R

[Open source cross-sectional asset pricing repository](https://github.com/OpenSourceAP/CrossSection)

[Replication Process in Finance](https://github.com/bkelly-lab/ReplicationCrisis/tree/master/Analysis)


Details of Your Coding Project

The 8-week short coding period will prioritize development in the following areas:
Core Functions

    Factor Construction: Development of functions to build widely recognized financial factors (e.g., Fama-French three-factor model) from scratch.
    Data Management: Creation of utilities for efficient data preprocessing, normalization, and alignment, particularly for financial time series data.

Documentation

    Documentation for Chen and Zimmermann's naming convention
    Documentation for multiple data providers (i.e. eodhd.com, Bloomberg) field names to Bryan Kelly's naming convention
    Vignettes with test cases with FactorAnalytics R library
    Vignettes with test cases with ExpectedReturns R library

Testing

    Comprehensive unit testing for every major function and to test factors to ensure code quality and reliability.
    Validate tests to create an R package on CRAN

Expected Impact

We aim to enhance the toolkit available for financial factor research. This project will democratize access to sophisticated factor replication methodologies, empowering a broader segment of the academic and professional finance community to conduct rigorous, reproducible research. FactorFactory is poised to set new standards for transparency and methodological rigor in financial research, fostering innovation and encouraging a deeper, more critical engagement with financial models and theories.


### Steps for this project:

* Read the texts referenced above
* Get familiar with the [ExpectedReturns project](https://github.com/JustinMShea/ExpectedReturns/tree/master/vignettes).
* Create factor constructor functions for all papers listed above, ie feature engineering in ML parlance.
* Add Unit tests using the `tinytest` R package throughout the course of creating and testing your functions.


# Mentors

- EVALUATING MENTOR [Justin M. Shea, Senior Lecturer & Prop trading member](https://www.linkedin.com/in/justinmshea/)
author of `neverhpfilter`, and `wooldridge` R packages. Contributor
to `PerformanceAnalytics` and `FactorAnalytics` packages. justin.shea@gmail.com
- [Brian Peterson](https://www.linkedin.com/in/briangpeterson/) has 
published many R packages, among the most downloaded for quantitative finance, and has been a 
GSOC administrator from 2008-present.
- [Harry He, Phd - Researcher](https://github.com/harryziyuhe) 
- [Bryan Rodriguez, Quantitative Analyst - WF](https://www.linkedin.com/in/bryan506/)


# Student-developer

## Applying and tests

Firstly, please reach out to mentors directly with questions. We would love to chat with you and gauge your interest in the project.

Next, please do one or more of the following tests before contacting the mentors above. We encourage work on Linux Debian-based 
distributions.

0. **Pre-req:** Please show show us a Github link, .R, .Rmd, or similar files which demonstrate an R project you've completed.

1. **Easy:** Begin by downloading and building the `ExpectedReturns` and 
`FactorAnalytics` packages locally. List any build errors or issues you encounter on install, and see if you can work through those and get the package to build.

```{r}
library(remotes)
install_github("JustinMShea/ExpectedReturns")
install_github("braverock/FactorAnalytics")
```

2. **Intermediate:** Check the files in the `vignettes` directory and find one that doesn't build and identify bugs.
Message the authors privately with issues you would open (don't post this publicly).

3. **Harder:** Reflect on the steps above. How do you interpret the statistical estimates of the vignettes that are working for you?
In addition, was there any repetitious code in the vignette that may be written as a function for future use? If so, please include it as an 
example.



## Solutions of tests

Students, please post a link to your GitHub here. Email us your test results and ping us on Linked!

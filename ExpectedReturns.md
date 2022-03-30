# Background

In this project, you shall explore and implement several investment strategies in `R`, as inspired by
[Expected Returns: _An Investors Guide to Harvesting Market Rewards_](https://www.wiley.com/en-us/Expected+Returns%3A+An+Investor%27s+Guide+to+Harvesting+Market+Rewards-p-9781119990727) by 
[Antti Ilmanen](https://www.aqr.com/About-Us/OurFirm/Antti-Ilmanen).

From the Description;

> This comprehensive reference delivers a toolkit for harvesting market rewards 
from a wide range of investments. Written by a world-renowned industry expert, 
the reference discusses how to forecast returns under different parameters. 
Expected returns of major asset classes, investment strategies, and the effects 
of underlying risk factors such as growth, inflation, liquidity, and different 
risk perspectives, are also explained. Judging expected returns requires 
balancing historical returns with both theoretical considerations and current 
market conditions. Expected Returns provides extensive empirical evidence, 
surveys of risk-based and behavioral theories, and practical insights.

# Related work

Your objective will be to reproduce key papers suggested by the text and test 
performance on current market conditions with `R` if possible. You will use functions found
in popular `R` in finance packages such as `FactorAnalytics`, 
`PerformanceAnalytics` and `PortfolioAnalytics`. 

In some cases, this will involve fixing issues and making PRs in those packages, 
but you will also need to write functions of your own to streamline workflows and implement solutions. 
While these packages are excellent and widely used, there are gaps in the workflows we'd like to fill.

# Details of the `Expected Returns` project

Mentors will guide your understanding of the topic, support your use of best 
practices in software development for quantitative finance using `R`, and 
provide market data for validating these approaches.

Ultimately, this work will be organized into an open source `R` package. It will 
complement the text and provide data, functions, and reproducible examples to 
guide academics, practitioners, and hobbyists in the `R` in applying 
the work to their own research or portfolio management endeavors.

Students engaged in this project will obtain a deeper understanding of:  
i) Data Science applications in finance  
ii) Factor Analysis & active portfolio management  

## Approaches to Dynamic asset weighting

Fama, E. F.; French, K. R. (1993). _Common risk factors in the returns on stocks and bonds_

Hou, Kewei and Mo, Haitao and Xue, Chen and Zhang, Lu (2016). _Which Factors?_


**Value-oriented equity selection**, chapter 12.

Asness, Clifford and Frazzini, Andrea (2012). _The devil in HML's details_

Asness, Clifford S. and Moskowitz, Tobias J. and Pedersen, Lasse Heje (2013). _Value and momentum everywhere_


**Commodity Momentum and trend following**, Chapter 14.

Moskowitz, Tobias J and Ooi, Yao Hua and Pedersen, Lasse Heje (2012). _Time Series Momentum_

Balts, Kosowski (2012). _Demystifying Time-Series Momentum Strategies: Volatility Estimators, Trading Rules and Pairwise Correlations_

Balts, Kosowski (2013). _Momentum Strategies in Futures Marketsand Trend-Following Funds_

Ari Levine, Yao Hua Ooi, Matthew P. Richardson, Caroline Sasseville (2016).
_Commodities for the Long Run_

***...and more!***

### Steps for this project:

* Read the texts referenced above
* Get familiar with the [ExpectedReturns project](https://github.com/JustinMShea/ExpectedReturns/tree/master/vignettes).
* Refactor, document, and unify existing functions, adding new ones as needed.
* Check data parsers and port them to existing functions
* Refactor case studies in existing vignettes and unify them with the 
`FactorAnalytics` R package functions  such as `fitTsfm` and `Fitffm`.
* Add Unit tests using the `tinytest` R package, throughout the course of refactoring and testing your work.
* Submit PRs for finished vignettes for inclusion in the FactorAnalytics package


# Mentors

- EVALUATING MENTOR [Justin M. Shea, Executive Director & Assistant Teaching Prof.](https://www.linkedin.com/in/justinmshea/)
author of `neverhpfilter`, `wooldridge`, and `phoenixdown` R packages. Contributor
to `PerformanceAnalytics` and `FactorAnalytics` packages. This will be his 4th
year mentoring at GSoC. jshea@roosevelt.edu
- [Brian Peterson](https://www.linkedin.com/in/briangpeterson/) has 
developed numerous popular R packages for quantitative finance, and has been a 
GSOC administrator from 2008-2021.
- [Erol Biceroglu, Manager - Investment Policy](https://www.linkedin.com/in/erolbiceroglu/)
- [Peter Carl, Portfolio Manager](https://www.linkedin.com/in/peter-carl-59160/)
- [Soumya Kalra, Senior Analytics Manager](https://www.linkedin.com/in/soumyakalra/)
- [Jasen Mackie, Data Science Team Lead](https://www.linkedin.com/in/jasenmackie/)

# Student-developer

## Applying and tests

Firstly, please reach out to mentors directly with questions. We would love to chat with you and gauge your interest in the project.

Next, please do one or more of the following tests before contacting the mentors above. We encourage work on Linux Debian-based 
distributions.

1. **Easy:** Begin by downloading and building the `ExpectedReturns` and 
`FactorAnalytics` packages locally. List any build errors or issues you encounter on install, and see if you can work through those and get the package to build.

```{r}
library(remotes)
install_github("JustinMShea/ExpectedReturns")
install_github("braverock/FactorAnalytics")
```

2. **Intermediate:** Check the files in the `vignettes` directory and find one that doesn't build and identify bugs.
Message the authors privately with issues you would open (don't post this in public).

3. **Harder:** Reflect on the steps above. How do you interpret the statistical estimates of the vignettes that are working for you?
In addition, was there any repetitious code in the vignette that may be written as a function for future use? If so please include it as an 
example.


## Solutions of tests

Students, please post a link to your test results here.

- EXAMPLE STUDENT 1 NAME, LINK TO GITHUB PROFILE (DO NOT POST YOUR RESULTS IN PUBLIC, PLEASE EMAIL MENTORS)


[Ilmanen, Anti. 2011. “Expected Returns.” John Wiley & Sons Ltd. ISBN: 978-1-119-99072-7](https://www.wiley.com/en-us/Expected+Returns%3A+An+Investor%27s+Guide+to+Harvesting+Market+Rewards-p-9781119990727)
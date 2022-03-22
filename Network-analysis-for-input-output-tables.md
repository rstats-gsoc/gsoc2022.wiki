## Background

An input-output table records the transactions among the regions/sectors in an economy. It defines a special kind of weighted directed network. Regional, national or multi-national input-out tables are challenging to produce, but in recent years, many have become publicly available (references to be added). Such tables are important subjects of study for economists, environmentalists, and governments, among others. Advances in social network analytics 


## Related work

[comment]: <> (What other R packages with similar functionality already exist? Why aren't they good enough?)

There are two R packages that handle input-output tables. Package [iotables](https://CRAN.R-project.org/package=iotables) provides pre-processing and basic analytical tools related to working with Eurostat's symmetric input-output tables as well as basic input-output economics calculations. Package [ioanalysis](https://CRAN.R-project.org/package=ioanalysis) provides fundamental input-output matrix calculations, rankings, coefficients analysis, impact analysis, and other table operators. The analyses from the two packages are mostly from the traditional economic perspective instead of the social network perspective.

Many network analysis packages are available. Some are comprehensive such as [igraph](https://CRAN.R-project.org/package=igraph), [network](https://CRAN.R-project.org/package=network), [statnet](https://CRAN.R-project.org/package=statnet), and [sna](https://CRAN.R-project.org/package=sna). Some focus on special problems such as [fastnet](https://CRAN.R-project.org/package=fastnet) for larget network analysis and [qgraph](https://CRAN.R-project.org/package=qgraph). Some specialize on certain network measures; e.g., packages [centiserve](https://CRAN.R-project.org/package=centiserve), [CINNA](https://CRAN.R-project.org/package=CINNA), [influenceR](https://CRAN.R-project.org/package=influenceR), [keyplayer](https://CRAN.R-project.org/package=keyplayer), and [ranknetr](https://CRAN.R-project.org/package=ranknetr) all focus on network centrality measures. Given the special structure of input-output networks, the generic network analysis tools could be customized with recent advances in methodology.


## Details of your coding project

[comment]: <> (What exactly do you want your contributor to code in the 10-week coding period? What functions? What do they do? Docs? Tests? Vignettes?)

This project aims to develop an R package `ionet` with network functionalities specialized for input-output networks. The function modules include

+ access interfaces to publicly available input-output databases;
+ conversion the tables to weighted, directed network data structure supported by `igraph`;
+ streamlined network analysis demonstrations;
+ new network methodologies for input-output tables (e.g., centrality measures with prior information).

[comment]: <> (may develop a cran task view for network analysis)

## Expected impact

[comment]: <> (Mentors, please explain how this project will produce a useful package
for the R community.)

The package will benefit researchers working on input-output tables as well as researchers working on network analysis.

## Mentors

[comment]: <> (
MENTORS: fill in this part. each project needs 2 mentors. One should
be an expert R programmer with previous package development
experience, and the other can be a domain expert in some other field
or application area (optimization, bioinformatics, machine learning,
data viz, etc). Ideally one of the two mentors should have previous
experience with GSOC (either as a contributor or mentor). Please provide
contact info for each mentor, along with qualifications.

IMPORTANT: you MUST write "EVALUATING" for one mentor, who will be
required to do the three evaluations of the contributor during the
summer. In previous years we have had issues with mentors who do not
fill in evaluations, and when this happens R project is penalized
(money is taken away), although contributors are not penalized (contributors
are passed by default if no mentor eval is submitted). Therefore one
mentor must take responsibility for doing the evaluations, and you
must indicate that here, and your contributor must indicate that as well
in the application. If it is not clear which mentor will be the
EVALUATING mentor then your project will not be accepted. Example:

Contributors, please contact mentors below after completing at least one
of the tests below.
)

- EVALUATING MENTOR: Jun Yan <jun.yan@uconn.edu> is a co-developer of R packages [copula](https://CRAN.R-project.org/package=copula), [geepack](https://CRAN.R-project.org/package=geepack), and [splines2](https://CRAN.R-project.org/package=splines2), among others. He was a GSOC-R mentor in 2018.
- Panpan Zhang <other.dev@gmail.com> is an expert in applied probability and network analysis. He is a co-developer of the R package [wdnet](https://gitlab.com/wdnetwork/wdnet).


## Tests

Contributors, please do one or more of the following tests before
contacting the mentors above.

- Easy: install packages `iotables` and `ioanalysis`; take one
  table from `iotables` as an example and run the economic analysis
  available in `ioanalysis`; install package `igraph` and use it to
  obtain the centrality measures for the network from this example table.
- Medium: set up a GitHub repo with a new R package; use
  [r-lib/actions](https://github.com/r-lib/actions) to automatically
  check the package after every commit; play with the GitHub
  action so that some test functions are run.
- Hard: implement [Dijkstra's algorithm](https://en.wikipedia.org/wiki/Dijkstra's_algorithm)
  with C++ with an Rcpp interface in your package. Run the test on the
  Wiki page.


## Solutions of tests

Contributors, please post a link to your test results here.
- EXAMPLE CONTRIBUTOR 1 NAME, LINK TO GITHUB PROFILE, LINK TO TEST
  RESULTS.

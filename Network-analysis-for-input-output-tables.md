## Background

An input-output table records the transactions among the business sectors in an economy. It defines a special kind of weighted directed network. Regional, national or multi-national input-out tables are challenging to produce, but in recent years, many have become [publicly available](https://www.iioa.org/news/io-data.html). Such tables are important subjects to study for economists, environmentalists, and government officials, among others, where advanced social network analytics have become powerful tools for providing novel insights into these tables as well as for uncovering their distinct properties.  


## Related work

[comment]: <> (What other R packages with similar functionality already exist? Why aren't they good enough?)

There are two R packages that handle input-output tables. Package [iotables](https://CRAN.R-project.org/package=iotables) provides pre-processing and basic analytical tools related to working with Eurostat's symmetric input-output tables as well as basic input-output economics calculations. Package [ioanalysis](https://CRAN.R-project.org/package=ioanalysis) provides fundamental input-output matrix calculations, rankings, coefficient analysis, impact analysis, and other table operators. The analyses from the two packages are mostly from the traditional economic perspective instead of the social network perspective.

Many network analysis packages are available. Some are comprehensive such as [igraph](https://CRAN.R-project.org/package=igraph), [network](https://CRAN.R-project.org/package=network), [statnet](https://CRAN.R-project.org/package=statnet), and [sna](https://CRAN.R-project.org/package=sna). Some focus on special problems such as [fastnet](https://CRAN.R-project.org/package=fastnet) for larget network analysis and [qgraph](https://CRAN.R-project.org/package=qgraph). Some specialize on certain network measures; e.g., packages [centiserve](https://CRAN.R-project.org/package=centiserve), [CINNA](https://CRAN.R-project.org/package=CINNA), [influenceR](https://CRAN.R-project.org/package=influenceR), [keyplayer](https://CRAN.R-project.org/package=keyplayer), and [ranknetr](https://CRAN.R-project.org/package=ranknetr) all focus on network centrality measures. Given the special structure of input-output networks, the generic network analysis tools could be customized with recent advances in methodology.


## Details of your coding project

[comment]: <> (What exactly do you want your contributor to code in the 10-week coding period? What functions? What do they do? Docs? Tests? Vignettes?)

This project aims to develop an R package `ionet` with network functionalities specialized for those generated from input-output tables. The function modules include

+ access interfaces to publicly available input-output databases;
+ conversion the tables to weighted directed network data structure supported by `igraph`;
+ streamlined network analysis demonstrations;
+ new network methodologies for input-output tables (e.g., centrality measures with prior information).

[comment]: <> (may develop a cran task view for network analysis)

## Expected impact

[comment]: <> (Mentors, please explain how this project will produce a useful package
for the R community.)

The package will benefit researchers working on input-output tables as well as researchers with working on network analysis.

## Mentors

- EVALUATING MENTOR: [Jun Yan](http://merlot.stat.uconn.edu/~jyan/) <jun.yan@uconn.edu> is a co-developer of R packages [copula](https://CRAN.R-project.org/package=copula), [geepack](https://CRAN.R-project.org/package=geepack), and [splines2](https://CRAN.R-project.org/package=splines2), among others. He was a GSOC-R mentor in 2018.
- [Panpan Zhang](https://panpanzhang99299.github.io) <panpan.zhang@pennmedicine.upenn.edu> is an expert in network analysis and applications. He is a co-developer of the R package [wdnet](https://gitlab.com/wdnetwork/wdnet).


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

**We have identified a student contributor. Please consider [other projects](https://github.com/rstats-gsoc/gsoc2022/wiki/table-of-proposed-coding-projects).**
Contributors, please post a link to your test results here.
- EXAMPLE CONTRIBUTOR 1 NAME, LINK TO GITHUB PROFILE, LINK TO TEST
  RESULTS.
- Shiying Xiao, [GitHub Profile](https://github.com/Carol-seven), [Easy Test](https://github.com/Carol-seven/gsoc2022Easy), [Medium Test](https://github.com/Carol-seven/IOcoef), [Hard Test](https://github.com/Carol-seven/dijkstraR).
- Fabrizio Sandri,  [GitHub profile](https://github.com/FabrizioSandri),  [Easy tests](https://github.com/FabrizioSandri/Gsoc-R-easy) and  [Medium-Hard tests](https://github.com/FabrizioSandri/Gsoc-R) 
- Mechkak youcef amine [GitHub Profile](https://github.com/youcefMchkk), [Easy Test](https://github.com/youcefMchkk/easy_GSOC), [Medium-Hard test](https://github.com/youcefMchkk/MedHardGSOC)
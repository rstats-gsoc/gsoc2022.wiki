## Background

Delaunay triangulation can be useful in the fitting of bivariate surfaces over non-convex regions, and solving of closest node and shortest path problems in the presence of physical barriers (e.g., the shortest water route from Athens to Liverpool or the optimai path of a robot making its mail delivery route on the floor of a business establishment).

## Related work

The R package [tripack](https://cran.r-project.org/web/packages/tripack/index.html) is used by numerous other packages, but it is based on legacy FORTRAN code. The algorithm is documented in [Cline and Rena (1990)](https://www.jstor.org/stable/pdf/2157806.pdf), and it would be helpful for many other people's work to have it natively coded in R.

## Details of your coding project

The task for this project is to write an R package, that implements the constrained Delaunay triangulation, that can be used to substitute for the existing tripack package. The package needs to be CRAN-ready and have its own pkgdown site, with a short vignette.

## Expected impact

This package will help the alphahull package to remove the dependency on the FORTRAN code, and thus allow it to have a non-ACM license (which is discouraged by CRAN). The new [cassowaryr](https://numbats.github.io/cassowaryr/) package, for finding unusual shapes in scatterplots, might then be acceptable for CRAN because it will not require the ACM license.

## Mentors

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

- EVALUATING MENTOR: Di Cook <dicook@monash.edu> is a developer of the cassowaryr package, and maintainer/author of numerous R packages. She has also co-mentored approximately 10 GSoC projects.
- MENTOR: .


## Tests

Contributors, please do one or more of the following tests before
contacting the mentors above.

MENTORS: write several tests that potential contributors can do to
demonstrate their capabilities for this particular project.  Ask some
hard questions that will give you insight about how the contributors write
code to solve problems. You'll see that the harder the questions that
you ask, the easier it will be for you to choose between the contributors
that apply for your project!  Please modify the suggestions below to
make them specific for your project.

- Easy: something that any useR should be able to do, e.g. download
  some existing package listed in the Related Work, and run it on some
  example data.
- Medium: something a bit more complicated. You can encourage contributors
  to write a script or some functions that show their R coding
  abilities.
- Hard: Can the contributor write a package with Rd files, tests, and
  vignettes? If your package interfaces with non-R code, can the
  contributor write in that other language?

## Solutions of tests

Contributors, please post a link to your test results here.
- EXAMPLE CONTRIBUTOR 1 NAME, LINK TO GITHUB PROFILE, LINK TO TEST
  RESULTS.
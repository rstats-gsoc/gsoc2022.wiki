## Background

Testing performance (speed, memory usage) is important for many R packages.
[Rperform](https://github.com/analyticalmonk/Rperform) is an R package
which attempts to make it easy to performance test R packages which
use testthat and git.

## Related work

TODO

## Details of your coding project

The main goal of this project will be to get Rperform working and easy
to use with GitHub actions.

- Start with main code here https://github.com/analyticalmonk/Rperform
- Maybe use new commits from here https://github.com/LooDaHu/Rperform
- create a GitHub action which makes it easy to run Rperform on any R
  package in a GitHub repo.
- get Rperform on CRAN? 

## Expected impact

This project will make Rperform much more easy to use.

## Mentors

Contributors, please contact mentors below after completing at least one
of the tests below.

- EVALUATING MENTOR: Toby Hocking <toby.hocking@r-project.org> is the
  author of numerous R packages, and was the PI on the [R consortium
  RcppDeepState
  grant](https://www.r-consortium.org/projects/awarded-projects/2019-group-2#rcppdeepstate,+a+simple+way+to+fuzz+test+compiled+code+in+r+packages).
- TODO <other.dev@gmail.com> is an expert in machine learning,
  and has previous GSOC experience with
  NAME_OF_OPEN_SOURCE_ORGANIZATION in 2015-2016.

## Tests

Contributors, please do one or more of the following tests before
contacting the mentors above.

- Easy: setup a GitHub repo with an R package, and use
  [r-lib/actions](https://github.com/r-lib/actions) to automatically
  check the package after every commit. Modify your repo's github
  action so it does something different / non-standard. (maybe print
  out something that is not usually printed?)
- Medium: create a new github repo for your Easy action, maybe call it
  custom-check, and use that new github action on your R package
  github repo.
- Hard: download Rperform and run it on an R package which uses
  testthat, is on GitHub, and has several branches/PRs. For example
  - https://github.com/tdhock/nc/pulls?q=is%3Apr+
  - https://github.com/tdhock/PeakSegDisk/pulls?q=is%3Apr

## Solutions of tests

Contributors, please post a link to your test results here.
- EXAMPLE CONTRIBUTOR 1 NAME, LINK TO GITHUB PROFILE, LINK TO TEST
  RESULTS.
- Akshat Mittal, [GitHub Profile](https://github.com/akshat-max), [Test Results](https://github.com/akshat-max/PowerR), [Hard](https://github.com/akshat-max/Rperform-Hard-gsoc2022)

# StochOptim - an R wrapper for stochastic and global optimization tools

## Background

R has a number of tools for what is termed <b>optimization</b>.
This is the process of finding the minimum (or maximum) of a function
of a vector parameters, b, and exogenous data, Y, by varying the 
values of the elements of b to attain the least (or greatest) value
of the function. There may be other conditions, or <b>constraints</b>
imposed. Note that we can maximize a function by minimizing (-1) times
that function, and we will generally <b>minimize</b>.

Many of the R optimization tools, either in the base distribution or in 
<b>packages</b>, particularly those in the official CRAN (https://cran.r-project.org)
or other collections, are for functions that have just one optimum in a region. 
Other tools try to find the best of several <b>multiple minima</b> or the <b>global
minimum</b>. Most of these tools use stochastic methods.

Many programmers have contributed over better than half a century to the development
of optimization tools. This has led to a wide variety of ways in which the tools are
invoked. In R, a wide variety of <b>calling sequences</b> exist for the different 
methods. This is burdensome for users. If they have prepared a function to minimize,
they must learn and code a different call for each method.

To ease this burden, wrapper programs can be prepared that are invoked by a 
standard syntax within which a single argument (possibly augmented by some control
parameters) selects one of a set of optimization solvers. This is the case for
the package <a href="https://cran.r-project.org/web/packages/optimx/index.html">
<b>optimx</b></a>  for a number of optimization solvers that deal
with finding a local minimum, possibly subject to lower and upper bounds on the 
objective function parameters. Moreover, there is the facility to use the "opm()"
function to try several solvers in a single call and generate a comparison table
of results.

For stochastic/global optimization solvers, there is no such wrapper as yet. The
creation of such a wrapper is the goal of this proposal.
Homepage
================

Welcome to the `domir` wiki!

This wiki will be used as a supplement to the `{domir}` package’s
vignettes. This wiki will illustrate how to use the features of the
`domir()` function and will include examples that apply `domir()` to
different predictive modeling functions.

If you have not already done so, I recommend you read over the
[Conceptal Introduction to Dominance
Analysis](https://cran.r-project.org/web/packages/domir/vignettes/domir_basics.html)
vignette. This vignette provides examples of dominance statistic
computations and interpretation as well as a broad overview of the
computations involved in what dominance analysis.

The `domir()` function works by:

1.  taking a `stats::formula()` (or `domir::formula_list()`) as input
    and parsing it to obtain names.
2.  obtaining all requested combinations of names given the input and
    arguments changing parsing rules described on the
    [Features](https://github.com/jluchman/domir/wiki/Features) page.
3.  submitting all combinations of names, in the original input format
    (e.g., as a `formula()` or `formula_list()`) to the function.
4.  collecting the returned values from running the function on all
    combinations of names.
5.  using all collected returned values to compute dominance statistics
    and designations for each name.

This very general structure makes `domir()` applicable to a wide variety
of predictive modeling functions. So long as the predictive modeling
function accepts a `formula` or `formula_list`—or can be adapted to use
them with a wrapper function—and returns a scalar-valued numeric result,
the function can be dominance analyzed using `domir()`.

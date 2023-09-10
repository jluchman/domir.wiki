Homepage
================

Welcome to the `domir` wiki!

This wiki will be used as a supplement to the *domir* package’s
vignettes. The wiki will illustrate how to use the features of the
primary `domin()` function and will be a repository for suggestions for
how to apply the `domir()` function to different predictive modeling
functions through providing examples.

If you have not already done so, I recommend you read over the
[Conceptal Introduction to Dominance
Analysis](https://cran.r-project.org/web/packages/domir/vignettes/domir_basics.html)
vignette. This vignette provides an example of dominance statistic
computations and interpretation as well as a broad overview of what
dominance analysis is doing in the background. This vignette also
suggests how dominance analysis is implemented in terms of the API that
functions in the *domir* package use.

Broadly, the `domir()` and `domin()` functions work by:

1.  taking a `stats::formula()` (or `domir::formula_list()`) as input
    and parse each of them in a structured way to obtain names.
2.  obtaining all requested combinations of names given the input and
    arguments changing parsing rules described in the
    [Features](https://github.com/jluchman/domir/wiki/Features) page.
3.  submitting all combinations of independent variable names, in the
    original input format (e.g., as a `formula()`) to the predictive
    modeling function.
4.  collecting the returned values from running the predictive modeling
    function for all combinations of independent variable names.
5.  using all collected returned values to compute dominance statisics
    and designations.

This very general structure makes these functions applicable to a wide
variety of R functions. So long as the function accepts a `formula` or
`formula_list`—or can be adapted to use information in either for
selecting independent variables—and returns a scalar valued number, the
function can be dominance analyzed using `domir()`.

<!-- # Changing the Defaults when Parsing the Name List -->
<!-- Dominance analysis, and the Shapley value decomposition method that produces general dominance statisitcs, are methods that have a high computational load when implemented in their classic form. This is because dominance analysis will, by default, compute the values returned by all possible combinations of independent variable names from the name list. -->
<!-- An effective way to reduce the computational load, when it is conceptually reasonable to do so, is to change the way in which independent variable names are parsed from the list  -->
<!-- as they require the computation of all possible combinations of the names from the list included and excluded from the  -->
<!-- The below is a toy example intended to illustrate how `domir` changes the way in which the name list from the `formula` is parsed. This example parses the focal formula `~ a + b + c + d + e` into components but changes their behavior using several of `domir`s features. Specifically, an adjustment is made for a non-0 returned value with no predictors, two of the names are grouped, and one of the names is included in all subsets. The function used is intended only to print the formula submitted to `.fct` in the console and returns a 1 for dominance computations. Those computations are returned invisibly and not reported as the focus of this function is to report on the name list subsets. -->
<!-- ```{r examp} -->
<!-- domir( -->
<!--   ~ a + b + c + d + e, -->
<!--   \(fml) { -->
<!--     fml |> as.character() |> paste(collapse = " ") |> print() -->
<!--     1 -->
<!--   }, -->
<!--   .set = list(~ a + d), -->
<!--   .all = ~ e, -->
<!--   .adj = TRUE -->
<!-- ) |>  -->
<!--   invisible() -->
<!-- ``` -->
<!-- The five names in the `formula` would have produced 32 different name list subsets if all the names were given equal priority in the subsets. Because *a* and *d* have been grouped into a set and *e* has been determined to be in all subsets, there are only 8 models---plus an additional one to adjust for the non-0 intercept-only model. -->
<!-- # Points of note -->
<!-- The first `formula` returned is the full formula including all of the names in the name list. It happens to be the case that this is the `formula` that is submitted to `.fct` to ensure that they will work together. -->
<!-- The second `formula` (i.e., `~1`) reflects the `.adj = TRUE` argument that will adjust the returned value for a non-0 result given an intercept-only model. -->
<!-- The third `formula` (i.e., `~e + 1`) reflects increased priority of *e*. By putting *e* in `.all`, you can see that it is included in all eight models except -->
<!-- ... more later ... -->
<!-- #  -->
<!-- ```{r} -->
<!-- domir( -->
<!--   formula_list(x ~ a + b + c, y ~ d + e), -->
<!--   \(fml) { -->
<!--     c(fml[[1]], fml[[2]]) |> as.character() |> paste(collapse = " \\ ") |> print() -->
<!--     1 -->
<!--   }, -->
<!--   .set = list(formula_list(x~a, y~d)), -->
<!--   .all = formula_list(y~e), -->
<!--   .adj = TRUE -->
<!-- ) |>  -->
<!--   invisible() -->
<!-- ``` -->

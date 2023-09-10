Homepage
================

Welcome to the `domir` wiki!

<<<<<<< HEAD
This wiki will be used as a supplement to the *domir* package’s
vignettes. The wiki will illustrate how to use the features of the
primary `domin()` function and will be a repository for suggestions for
how to apply the `domir()` function to different predictive modeling
functions through providing examples.

If you have not already done so, I recommend you read over the
[Conceptal Introduction to Dominance
=======
This wiki will be used as a more flexible supplement to `domir`s
vignettes to illustrate how to use its features and as a place to
provide examples of `domir` applied to data.

This page will focus on discussing how the `domir()` function was
designed. I hope that by explaining its design details, users might be
able to debug their functions more easily. If you have not already done
so, I recommend you read over the [Conceptal Introduction to Dominance
>>>>>>> master
Analysis](https://cran.r-project.org/web/packages/domir/vignettes/domir_basics.html)
vignette. This vignette provides an example of dominance statistic
computations and interpretation as well as a broad overview of what
dominance analysis is doing in the background.

<<<<<<< HEAD
# Changing the Defaults when Parsing the Name List

Dominance analysis, and the Shapley value decomposition method that
produces general dominance statisitcs, are methods that have a high
computational load when implemented in their classic form. This is
because dominance analysis will, by default, compute the values returned
by all possible combinations of independent variable names from the name
list.

as they require the computation of all possible combinations of the
names from the list included and excluded from the

=======
>>>>>>> master
The below is a toy example intended to illustrate how `domir` changes
the way in which the name list from the `formula` is parsed. This
example parses the focal formula `~ a + b + c + d + e` into components
but changes their behavior using several of `domir`s features.
Specifically, an adjustment is made for a non-0 returned value with no
predictors, two of the names are grouped, and one of the names is
included in all subsets. The function used is intended only to print the
formula submitted to `.fct` in the console and returns a 1 for dominance
computations. Those computations are returned invisibly and not reported
as the focus of this function is to report on the name list subsets.

``` r
domir(
  ~ a + b + c + d + e,
  \(fml) {
<<<<<<< HEAD
    fml |> as.character() |> paste(collapse = " ") |> print()
=======
    fml |> as.character() |> paste(collapse = "") |> print()
>>>>>>> master
    1
  },
  .set = list(~ a + d),
  .all = ~ e,
  .adj = TRUE
) |> 
  invisible()
```

<<<<<<< HEAD
    ## [1] "~ a + b + c + d + e"
    ## [1] "~ 1"
    ## [1] "~ e + 1"
    ## [1] "~ b + e + 1"
    ## [1] "~ c + e + 1"
    ## [1] "~ b + c + e + 1"
    ## [1] "~ a + d + e + 1"
    ## [1] "~ b + a + d + e + 1"
    ## [1] "~ c + a + d + e + 1"
=======
    ## [1] "~a + b + c + d + e"
    ## [1] "~1"
    ## [1] "~e + 1"
    ## [1] "~b + e + 1"
    ## [1] "~c + e + 1"
    ## [1] "~b + c + e + 1"
    ## [1] "~a + d + e + 1"
    ## [1] "~b + a + d + e + 1"
    ## [1] "~c + a + d + e + 1"
>>>>>>> master

The five names in the `formula` would have produced 32 different name
list subsets if all the names were given equal priority in the subsets.
Because *a* and *d* have been grouped into a set and *e* has been
determined to be in all subsets, there are only 8 models—plus an
additional one to adjust for the non-0 intercept-only model.

<<<<<<< HEAD
# Points of note

The first `formula` returned is the full formula including all of the
names in the name list. It happens to be the case that this is the
`formula` that is submitted to `.fct` to ensure that they will work
together.

The second `formula` (i.e., `~1`) reflects the `.adj = TRUE` argument
that will adjust the returned value for a non-0 result given an
intercept-only model.

The third `formula` (i.e., `~e + 1`) reflects increased priority of *e*.
By putting *e* in `.all`, you can see that it is included in all eight
models except

=======
… more later …

<!-- ... things to note ... -->
<!-- The first `formula` returned is the full formula including all of the names in the name list. It happens to be the case that this is the `formula` that is submitted to `.fct` to ensure that they will work together. -->
<!-- The second `formula` (i.e., `~1`) reflects the `.adj = TRUE` argument that will adjust the returned value for a non-0 result given an intercept-only model. -->
<!-- The third `formula` (i.e., `~e + 1`) reflects increased priority of *e*. By putting *e* in `.all`, you can see that it is included in all eight models except  -->
>>>>>>> master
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

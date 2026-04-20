Features
================

By default, `domir()` will use all the names parsed from the `formula`
or `formula_list` as separate ‘value generating names’. This means that
each name in the list is ascribed its own component of the returned
value and this value will be adjusted for the overlap the name has with
other names. In practice when applied to a predictive model, this means
that an independent variable (i.e., value generating name) is ascribed a
component of the fit metric associated with the final model and that the
value ascribed the independent variable is adjusted for covariance with
other independent variables in the model.

The default method associated with `domir()` is illustrated in the
linear model-based dominance analysis below. This analysis compares the
sale price of two indexes of house size (*First_Flr_SF* and
*Second_Flr_SF*) with two indexes of the wear and tear of the house
(*Year_Built* and *Overall_Cond*) with one index noting the design of
the house (*House_Style*).

``` r
domir(
  Sale_Price ~ First_Flr_SF + Second_Flr_SF + Year_Built + Overall_Cond + House_Style,
  \(fml) {
    lm(fml, data = modeldata::ames) |>
      performance::r2() |>
      _[[1]]
  }
) |>
  print(.cdl = FALSE, .cpt = FALSE)
```

    ## 
    ## Overall Value:      0.7187646 
    ## 
    ## General Dominance Values:
    ##               General Dominance Standardized Ranks
    ## First_Flr_SF         0.33707532   0.46896486     1
    ## Second_Flr_SF        0.07858055   0.10932724     3
    ## Year_Built           0.17628733   0.24526437     2
    ## Overall_Cond         0.06582123   0.09157550     4
    ## House_Style          0.06100013   0.08486803     5

In the above analysis, all five value generating names/independent
variables receive their own component of the $R^2$. It is also important
to note that this dominance analysis involved the computation of
$2^{5} = 32$ calls to the anonymous function that fit an `lm()` and
extracted the $R^2$.

There are several features of `domir()` that change this default
behavior and produce a ‘constrained dominance analysis’ (Azen & Budescu,
2003) where a component of the dominance analysis is altered such that
specific names are no longer compared to the other names in the same
way.

# High Priority Covariates

One way in which a user can estimate a constrained dominance analysis is
using the `.all` argument. This option changes the manner in which the
formula names are parsed such that names put into the `.all` argument
are given priority for being ascribed the value returned by the
function.

The process of increasing the priority of one or more names in the
formula results in those increased priority names’ value being captured
in a separate sub-model with none of the other names from the formula.
In this way, the high priority names are not adjusted for overlap with
one another (if multiple names are included in `.all`) or other names in
the formula not included in `.all`.

Considering again the Ames housing example, we might not want a factor
like the year the house was built to be ‘in competition’ with the other
factors in the model as it wouldn’t make sense to include in the model
after any of the other factors conceptually for the research question.
Thus, we are interested in evaluating what the other factors’ dominance
results are when giving the year the house was built high priority in
the model.

``` r
domir(
  Sale_Price ~ First_Flr_SF + Second_Flr_SF + Year_Built + Overall_Cond + House_Style,
  \(fml) {
    lm(fml, data = modeldata::ames) |>
      performance::r2() |>
      _[[1]]
  }, 
  .all = ~ Year_Built
) |>
  print(.cdl = FALSE, .cpt = FALSE)
```

    ## 
    ## Overall Value:      0.7187646 
    ## All Subset Value:   0.3118397 
    ## 
    ## General Dominance Values:
    ##               General Dominance Standardized Ranks
    ## First_Flr_SF         0.26532070   0.65201401     1
    ## Second_Flr_SF        0.07214273   0.17728761     2
    ## Overall_Cond         0.02347367   0.05768551     4
    ## House_Style          0.04598774   0.11301287     3

When used as a high-priority name, *Year_Built* is removed from the
generation of all combinations of names when creating all sub-models
which results in a total of $2^4 + 1 = 17$ sub-models estimated where
the added 1 is the sub-model associated with *Year_Built* (i.e., the
names in `.all`).

When including high priority names in `.all`, the dominance analysis is
constrained as these names are included in *all* other sub-models but
the value associated with each of those sub-models is adjusted such that
the value associated with the high priority names is subtracted from it.
Note here that the $R^2$ value from the model
`lm(Sale_Price ~ Year_Built, data = modeldata::ames)` is 0.3118397 or
the all subset value.

The dominance statistics produced when using a high-priority name are
also adjusted for the all subset value and, as can be seen with the
**Standardized** result vector, no longer sum to 1 as a component of the
overall value is ascribed to the all subset value.

The use of high priority names in `.all` then very literally ‘gives
priority’ to these names by including them first in the model and not
adjusting the value they obtain for any other names–but all other names’
values are adjusted for the high-priority names’ value.

# Equal Priority Unions/Groups

Another way in which dominance analysis can be constrained is in using
the `.set` argument. This option, like `.all`, changes the manner in
which the formula names are parsed. `.set` differs from `.all` as `.set`
takes a list of separate formulas and binds the names in the separate
formulas together to form a union or group of those names.

The process of generating unions of names is that all the names in the
union are given equal priority and are always included together in a
sub-model. This results in there being no adjustments for overlap
between the names within a union but these names are adjusted for
overlap with other names or name unions.

In the Ames housing example, we might reconsider the role of
*Year_Built* by giving it equal priority with *Overall_Cond* as
indicators of the condition of the home. Similarly, we might give the
two square footage variables equal priority as indicators of the size of
the home. In making unions of these variables, we are effectively using
them as though they are a single name in the dominance analysis. In
fact, by naming the formulas in the list, they will literally have a
shared name in the analysis.

``` r
domir(
  Sale_Price ~ First_Flr_SF + Second_Flr_SF + Year_Built + Overall_Cond + House_Style,
  \(fml) {
    lm(fml, data = modeldata::ames) |>
      performance::r2() |>
      _[[1]]
  }, 
  .set = 
    list(size = ~ First_Flr_SF + Second_Flr_SF, condit = ~ Year_Built + Overall_Cond)
) |>
  print(.cdl = FALSE, .cpt = FALSE)
```

    ## 
    ## Overall Value:      0.7187646 
    ## 
    ## General Dominance Values:
    ##             General Dominance Standardized Ranks
    ## House_Style        0.03713255   0.05166163     3
    ## size               0.45649084   0.63510484     1
    ## condit             0.22514116   0.31323353     2

When unionizing, the combinations of names needed to create all
sub-models is the number of individual names and unions of names or
$2^3 = 6$ sub-models. Combining names in this way then can substantially
reduce the number of sub-models required to compute dominance statistics
and make dominance designations.

Comparing these results to the first dominance analysis with no name
unions, the results tend to be somewhat consistent with what would be
expected if we were to sum the general dominance statistics in that
*First_Flr_SF* and *Second_Flr_SF* would have had the highest value when
summed, followed by the sum of *Year_Built* and *Overall_Cond*, and then
*House_Style*. The value that was obtained by the *size* union in the
unionized dominance analysis is larger than would be expected given the
separate values obtained by each of the names that comprise it.
Correspondingly, the value obtained by the *condit* union and
*House_Style* were smaller than in the non-unionized analysis.

The differences between these unionized and non-unionized results extend
from how the equal prioritization given several of the variables affects
the overall extent of overlap between names and name unions. The key
point to note is that names placed into a union are not adjusted for
overlap between one another. Ignoring overlap between names is more
impactful when the names are more strongly correlated.

# Evaluating Within Unions/Groups

In addition to constraining dominance analysis to give all members of a
union or group the same priority, the `.wst` argument extends on the
results of `.set` by allowing the members of each union to have equal
priority when considered in the context of other unions or names, but to
allow the members within each union to have different priority. The
format of `.wst` is identical to `.set` in terms of the requirements for
the setup of the argument.

Evaluating names within a union differs from using the unions alone in
that all members of other name unions must be present in sub-models that
include subsets of names from the focal union. This results in there
being adjustments for overlap between the names both within and between
unions but the between union adjustments require all members or no
members of other unions to be present when some, but not all, of the
focal union are included in a sub-model.

The Ames housing example with unions is revisited below adjusting the
unions to evaluate results within a union.

``` r
domir(
  Sale_Price ~ First_Flr_SF + Second_Flr_SF + Year_Built + Overall_Cond + House_Style,
  \(fml) {
    lm(fml, data = modeldata::ames) |>
      performance::r2() |>
      _[[1]]
  }, 
  .wst = 
    list(~ First_Flr_SF + Second_Flr_SF, ~ Year_Built + Overall_Cond)
) |>
  print(.cdl = FALSE, .cpt = FALSE)
```

    ## 
    ## Overall Value:      0.7187646 
    ## 
    ## General Dominance Values:
    ##               General Dominance Standardized Ranks
    ## House_Style          0.03713255   0.05166163     5
    ## First_Flr_SF         0.36221384   0.50393948     1
    ## Second_Flr_SF        0.09427701   0.13116535     3
    ## Year_Built           0.16798660   0.23371575     2
    ## Overall_Cond         0.05715456   0.07951778     4

When evaluating results within a union, the combinations of names needed
to create all sub-models is the number of individual names and unions of
names and all possible combinations of names within a union times the
number of combinations of individual names (less two; when all or none
are included) and unions of names not including the focal union or or
$2^3 + 2^{2} \cdot (2^{2} - 2) + 2^{2} \cdot (2^{2} - 2) = 24$
sub-models. Hence, the number of sub-models extends directly on the
number required for unions but is always less than the number of
sub-models required without any unionization.

The only difference between the results within a union and those using
the unions is that the value ascribed to each union in the previous
method is now divided divided into the union’s value as ascribed to each
name within the union. For instance, the value ascribed to the *size*
union was 0.4565. One component in the results above, 0.3622, was
ascribed to *First_Flr_SF* and the other component, 0.0943, was ascribed
to *Second_Flr_SF*. Note that the sum of the values ascribed to the
members of the *size* union sum to the value for the union (i.e.,
$0.3622 + 0.0943 = 0.4565$).

<!-- # Changing the Defaults when Parsing the Name List -->

<!-- Dominance analysis, and the Shapley value decomposition method that produces general dominance statistics, are methods that have a high computational load when implemented in their classic form. This is because dominance analysis will, by default, compute the values returned by all possible combinations of independent variable names from the name list. -->

<!-- An effective way to reduce the computational load, when it is conceptually reasonable to do so, is to change the way in which independent variable names are parsed from the list -->

<!-- as they require the computation of all possible combinations of the names from the list included and excluded from the -->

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

<!-- ## How `{domir}` Extends on Previous Packages -->

<!-- The intention of `{domir}` is to extend relative importance analysis to new data analytic situations the user might encounter where a decomposition-based relative importance method such as dominance analysis could be valuable. -->

<!-- The sections below outline some pertinent examples that the `domir` function can accommodate that cannot be r -->

<!-- ### Linear Model Revisited -->

<!-- Given that the user supplies the analysis pipeline, one component of `domir`'s flexibility is in allowing the user to apply any applicable fit statistic as a returned value for the purposes of relative importance analysis. -->

<!-- In the example below, the explained variance $R^2$ is swapped with an alternative, but nonetheless applicable, fit statistic: the McFadden pseudo-$R^2$ as implemented by the `{pscl}` package. -->

<!-- The example below is more complex than the previous `domir` call as the analysis pipeline is submitted as an anonymous function with a single argument (*fml*). In part, this approach is taken to show that the user *can* submit the function to `domir` in this way. In addition, note that the `data` argument submitted to the `lm` function is built-into the analysis pipeline instead of passed as an argument; both are valid methods of setting arguments to predictive analyses. -->

<!-- ```{r lm_w_mcf} -->

<!-- # domir(mpg ~ am + vs + cyl,  -->

<!-- #       \(fml) -->

<!-- #       {(result <-  -->

<!-- #           lm(fml, data = mtcars) |>  -->

<!-- #           pscl::pR2() -->

<!-- #       ) |> capture.output() -->

<!-- #         return(result[["McFadden"]]) -->

<!-- #       }) -->

<!-- ``` -->

<!-- The use of the McFadden pseudo-$R^2$ has produced effectively the same answers, in terms of qualitative importance inferences about the independent variables, as that of the dominance analysis using the explained variance $R^2$. -->

<!-- It is also worth noting that the use `capture.output` in the anonymous function was not not strictly necessary. If not used, `domir` will print far more output than is needed as `pscl::pR2` is a rather verbose function and will print a message for each model fitted. -->

<!-- ### Ordered Logistic Regression -->

<!-- The user-defined analysis pipeline also allows for extending predictive modeling to effectively any predictive model (that the user can adapt the formula input to accommodate). The example below is applied to the `polr` function from the `{MASS}` package using `peformance::r2`'s result as a returned value. -->

<!-- ```{r da_polr} -->

<!-- domir( -->

<!--   carb ~ am + vs + mpg,  -->

<!--   \(fml) {  -->

<!--     MASS::polr(fml,  -->

<!--                data = mtcars |>  -->

<!--                  transform(carb = as.ordered(carb))) |> -->

<!--       performance::r2() |> _[[1]] -->

<!--   } -->

<!-- ) -->

<!-- ``` -->

<!-- ### Random Forest -->

<!-- `domir` can also work with predictive models that do not produce model coefficients like `randomForest::randomForest`. The dominance analysis approach's results differ from the built-in variable importance method plotted below (which is arguably better suited for model selection) but can, and in the case of many of the variables do, agree on which independent variables are important. -->

<!-- The dominance analysis here is based on a squared correlation of the predicted values with the dependent variable (i.e., the explained variance $R^2$). -->

<!-- ```{r da_rpart} -->

<!-- # set.seed(5621) -->

<!-- #  -->

<!-- # rf_model <-  -->

<!-- #   randomForest::randomForest(mpg ~ am + qsec + cyl, data = mtcars,  -->

<!-- #                              importance = TRUE) -->

<!-- #  -->

<!-- # data.frame(`%IncMSE` = rf_model$importance[,1], `RankIncMSE` = rank(rf_model$importance[,1]*-1), `IncNodePurity` = rf_model$importance[,2], `RankIncPurity` = rank(rf_model$importance[,2]*-1),check.names = FALSE) -->

<!-- #  -->

<!-- # cor(predict(rf_model), mtcars$mpg)^2 -->

<!-- #  -->

<!-- # domir(mpg ~ am + qsec + cyl,  -->

<!-- #       \(fml) { -->

<!-- #         set.seed(5621) -->

<!-- #         result <-  -->

<!-- #           randomForest::randomForest(fml, data = mtcars,  -->

<!-- #                              importance = TRUE) -->

<!-- #         cor <- cor(predict(result), mtcars$mpg) -->

<!-- #         return(cor^2) -->

<!-- #       } -->

<!-- # ) -->

<!-- ``` -->

<!-- Note the use of `set.seed` prior to all calls to `randomForest`. These ensure that the random processes within the `randomForest` function result in a reproducible set of predicted values (and $R^2$ metric). The calls to individual `randomForest`s also had to use the `importance = TRUE` argument (though they are not used) to ensure matching with the original result as they affect the state of the random number generator. -->

<!-- ### Zero-Inflated Poisson -->

<!-- One distinct advantage of having the level of flexibility in the analytic pipeline that `domir` offers is that this that it can work directly with modeling functions that are more complex. The example below uses the `zeroinfl` model from the package `{pscl}` that accepts a `Formula::Formula` object (i.e., a multi-equation formula) instead of a standard R formula. -->

<!-- The below example uses the entries in the formula to plug into the `Formula` object that will be submitted to the `zeroinfl` model. -->

<!-- ```{r da_zip} -->

<!-- # library(Formula) -->

<!-- #  -->

<!-- # domir(~ fem + mar + kid5,  -->

<!-- #       \(fml) { -->

<!-- #         result <-  -->

<!-- #           as.Formula(fml, fml) |>  -->

<!-- #           update(art ~ .) |> -->

<!-- #           pscl::zeroinfl(data = pscl::bioChemists) |> -->

<!-- #           performance::r2() -->

<!-- #         return(result[["R2"]]) -->

<!-- #       }) -->

<!-- ``` -->

<!-- In this example, note the absence of a dependent variable in the model formula. `domir` does not require a left hand side/dependent variable to accommodate situations like the one here where it is added later in the analysis pipeline. Also, note that the *fml* passed to the pipeline is repeated in the Poisson and inflation model equations and then adapted to a `Formula` object before submitting to `zeroinfl`. -->

<!-- # Further Examples -->

Features
================

To be populated…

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

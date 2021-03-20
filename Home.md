Welcome to the `domir` wiki!

This page currently only describes planned improvements to `domir`.

This may be moved to a separate page later to outline more extensive examples and the ideas behind this package as they extend from work on the Stata version of `domin`.

# working improvements planned

- `summary` method that computes strongest dominance designations
- `consmodel` or `basemodel` to accommodate non-0 `fitstat` values
    - customizable `basemodel`
- extensive documentation improvements 
    - vignette for standard usage
    - vignette for "custom" functions
    - README updates
- `parallel`-ization (Michael Siebel's suggestions)
- improved combination computation beyond `utils::combn`
- pre-allocated list containers (avoid `append`-ing)
- `domme` function to incorporate more possible models/parameter est RI
- "Pratt"-like (e.g., from `relaimpo`) approach to RI
- better complete/conditional computation approach (not loop-based)
- model averaging of coefficients/predictions
    - `miinc`/`MuMIN`-like approach?
- offer saving individual model results for later access
- test multiple imputation compatibility
- test bootstrap compatibility
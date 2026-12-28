# Diagnose Sampling Bias in Occurrence Data

Plots occurrence points over a sampling effort proxy surface and
calculates a "Bias Correlation Score" to quantify how much the data is
skewed toward human infrastructure.

## Usage

``` r
diagnose_sampling_bias(occurrences, effort_surface)
```

## Arguments

- occurrences:

  An sf object containing occurrence points.

- effort_surface:

  A SpatRaster of sampling effort.

## Value

A list containing the bias score (percentage) and a diagnostic message.

## Examples

``` r
# \donttest{
  try({
    effort <- generate_effort_surface("Luxembourg", resolution = 10000)
    bg_points <- sample_bias_aware_background(effort, n_points = 10)
    diagnose_sampling_bias(bg_points, effort)
  })
#> Downloading border for Luxembourg...
#> Downloading major road network (this may take a minute)...
#> Creating raster grid...
#> Rasterizing roads...
#> Calculating distance to nearest road...
#> Warning: GDAL Message 1: Pixels not square, distances will be inaccurate.
#> Done! Effort surface generated.
#> Sampling 10 bias-aware background points...
#> Warning: [spatSample] fewer cells returned than requested
#> Warning: no non-missing arguments to min; returning Inf
#> Warning: no non-missing arguments to min; returning Inf
#> Warning: no non-missing arguments to max; returning -Inf
#> Warning: no non-missing arguments to max; returning -Inf
#> Sampling complete.
#> Extracting effort values at occurrence points...
#> Warning: [SpatVector from sf] empty SpatVector
#> DIAGNOSTIC: NaN% of points fall in top 25% most accessible areas.
#> Error in if (bias_score > 75) { : missing value where TRUE/FALSE needed
# }
```

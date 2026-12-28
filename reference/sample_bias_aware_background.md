# Sample Bias-Aware Background Points

Draws background points from a sampling effort proxy surface, ensuring
that background points are sampled in proportion to the estimated
sampling effort.

## Usage

``` r
sample_bias_aware_background(effort_surface, n_points = 100)
```

## Arguments

- effort_surface:

  A SpatRaster of sampling effort.

- n_points:

  Integer. Number of background points to sample.

## Value

An sf object containing the sampled background points.

## Examples

``` r
# \donttest{
  try({
    effort <- generate_effort_surface("Luxembourg", resolution = 10000)
    bg_points <- sample_bias_aware_background(effort, n_points = 10)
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
# }
```

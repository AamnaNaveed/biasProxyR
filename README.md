# biasProxyR

<!-- badges: start -->
[![R-CMD-check](https://github.com/AamnaNaveed/biasProxyR/actions/workflows/R-CMD-check.yaml/badge.svg)](https://github.com/AamnaNaveed/biasProxyR/actions/workflows/R-CMD-check.yaml)
[![CRAN status](https://www.r-pkg.org/badges/version/biasProxyR)](https://CRAN.R-project.org/package=biasProxyR)
[![CRAN downloads](https://cranlogs.r-pkg.org/badges/grand-total/biasProxyR)](https://CRAN.R-project.org/package=biasProxyR)
[![DOI](https://img.shields.io/badge/DOI-10.32614%2FCRAN.package.biasProxyR-blue)](https://doi.org/10.32614/CRAN.package.biasProxyR)
<!-- badges: end -->

**Generating Sampling Effort Proxies for Species Distribution Modeling in Data-Poor Regions.**

Documentation: [aamnanaveed.github.io/biasProxyR](https://aamnanaveed.github.io/biasProxyR/)

## The Problem

When building Species Distribution Models (SDMs) like MaxNet or Random Forest, researchers need "background" points to represent the available environment. In the Global North, researchers often use "target-group backgrounds" to cancel out sampling bias.

In many data-poor regions (e.g., Pakistan, parts of Sub-Saharan Africa and South America), target-group backgrounds often **do not exist** because baseline biodiversity records are too sparse. Sampling background points randomly across a country risks teaching the model where roads and cities are rather than where the species actually grows.

For example, in Pakistan, approximately 75% of GBIF plant records are concentrated in a single province (Punjab), leaving regions like Balochistan as severe data deserts.

## The Solution

`biasProxyR` uses open infrastructure data to map a proxy for human sampling effort. Researchers can then sample background points proportionally to that proxy surface to reduce geographic sampling bias when target-group data are unavailable.

## Core Functions

- `generate_effort_surface()`: Downloads road network data via OpenStreetMap (`osmdata`) for a given country and builds a raster representing relative human sampling effort.
- `sample_bias_aware_background()`: Samples background points for SDMs proportionally to the effort surface.
- `diagnose_sampling_bias()`: Plots occurrence points over the effort surface and calculates a bias correlation score to flag severe sampling skew.

## Installation

Install the released version from CRAN:

    install.packages("biasProxyR")

Or install the development version from GitHub:

    # install.packages("devtools")
    devtools::install_github("AamnaNaveed/biasProxyR")

## Visualizing the Output

Here is what the package produces for Luxembourg. Notice how the sampling effort (and bias-aware background points) clusters around major highway networks and cities, reflecting real-world human sampling behavior.

**Sampling Effort Proxy Surface:**
![Sampling Effort Proxy - Luxembourg](luxembourg_map.png)

**Bias-Aware Background Points (Red Dots):**
![Bias-Aware Background Points](bias_aware_bg_points.png)

**Sampling Bias Diagnostic:**
![Sampling Bias Diagnostic](diagnostic_plot.png)

## Why This Matters

`biasProxyR` grew out of independent research on biodiversity data gaps in Pakistan, built for researchers, conservationists, and students working in data-poor regions.

Currently built on **OpenStreetMap** infrastructure via `osmdata`, with **SRTM** elevation and **NASA VIIRS** night-light integration planned for `v0.2.0`.

## Citation

If you use `biasProxyR` in your research, please cite it via:

    citation("biasProxyR")

Or use the CRAN DOI: `10.32614/CRAN.package.biasProxyR`.

## License

MIT © Aamna Naveed

## Contact

- **Author:** Aamna Naveed ([ORCID](https://orcid.org/0009-0001-3371-1066))
- **Email:** naamna588@gmail.com
- **GitHub:** [AamnaNaveed](https://github.com/AamnaNaveed)
- **ResearchGate:** [Aamna Naveed](https://www.researchgate.net/profile/Aamna-Naveed)

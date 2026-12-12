
<!-- README.md is generated from README.Rmd. Please edit that file -->

# DLMtool <img src='man/figures/logo.png' align="right" height="139" />

<!-- badges: start -->

[![CRAN
status](https://www.r-pkg.org/badges/version/DLMtool)](https://CRAN.R-project.org/package=DLMtool)
[![R build
status](https://github.com/Blue-Matter/DLMtool/workflows/R-CMD-check/badge.svg)](https://github.com/Blue-Matter/DLMtool/actions)
[![devel
version](https://img.shields.io/github/r-package/v/Blue-Matter/DLMtool/master?label=devel%20version&color=blue)](https://github.com/Blue-Matter/DLMtool)
[![part of openMSE](man/figures/openMSE-badge.svg)](https://openMSE.com)
<!-- badges: end -->

The Data-Limited Methods toolkit (`DLMtool`) is a library of over 100
data-limited management procedures (MPs) for use in fisheries management
strategy evaluation (MSE). It is part of the
[openMSE](https://openMSE.com) collection of R packages.

## Key Features

- **Large MP library**: output control (TAC), input control (effort,
  size limits, spatial closures), and mixed-control MPs, ranging from
  simple catch-based rules to model-based estimators
- **Works with `openMSE 2.0` `om`/`data` engine**: MPs are written
  against the legacy `Data` and `Rec` classes, and run directly against
  `data`-class objects produced by `MSEtool`’s current simulation engine
  via automatic object conversion (`MSEtool::Convert()`)
- **Works with the legacy engine**: MPs remain fully compatible with the
  original `OM`/`Data` classes for existing workflows
- **Plain R functions**: every MP is a function that accepts a `Data`
  object and returns a `Rec` (recommendation) object, so new MPs are
  easy to write and test
- **Diagnostic tools**: functions for checking MP behaviour and data
  requirements before running a full MSE

## Installation

You can install the released version of DLMtool from
[CRAN](https://CRAN.R-project.org) with:

``` r
install.packages("DLMtool")
```

`DLMtool` is also installed with the other core
[openMSE](https://openMSE.com) packages:

``` r
install.packages("openMSE")
```

And the development version from [GitHub](https://github.com/) with:

``` r
# install.packages("pak")
pak::pak("Blue-Matter/DLMtool")
```

## Documentation

- **[openMSE.com](https://openMSE.com)**: general information about the
  openMSE framework
- **[docs.openMSE.com](https://docs.openMSE.com)**: technical manual
  with worked examples covering operating model construction,
  simulation, and MSE analysis
- **[dlmtool.openmse.com](https://dlmtool.openmse.com)**: full function
  reference for `DLMtool`
- **[msetool.openmse.com](https://msetool.openmse.com)**: function
  reference for `MSEtool`, the core package providing the new
  `om`/`data` simulation engine

## About

<a href="https://www.bluematterscience.com"><img src="man/figures/bluematter.png" align="right" height="70" alt="Blue Matter Science" /></a>
`DLMtool` is developed and maintained by [Blue Matter
Science](https://www.bluematterscience.com), a consultancy that provides
quantitative fisheries science, stock assessment and management strategy
evaluation (MSE) services. Blue Matter also develops the other
[openMSE](https://openMSE.com) packages and
[Slick](https://slick.bluematterscience.com/).

## Note to CRAN Maintainers

Resubmission to fix incorrect URL.

Major release (7.0.0), part of the coordinated openMSE 2.0 release.

This version requires MSEtool (>= 4.0.0), which has just been accepted on
CRAN. It adds compatibility with MSEtool's new `om`/`data` simulation engine.

## Test environments
* local - Windows, R 4.6.1
* GitHub Actions - windows-latest (release)
* GitHub Actions - macOS-latest (release)
* GitHub Actions - ubuntu-latest (release)
* GitHub Actions - ubuntu-latest (devel)
* GitHub Actions - ubuntu-latest (oldrel-1)

## R CMD check results
0 ERRORs | 0 WARNINGs | 0 NOTEs

## Reverse Dependencies
There is one reverse dependency on CRAN: openMSE. It is maintained by
the same team, and an updated version (openMSE 2.0) that works with this
release of DLMtool and MSEtool 4.0.0 will be submitted immediately after
this package is accepted.

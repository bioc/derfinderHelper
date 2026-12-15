# derfinderHelper 1.48.3

INTERNAL

* Wrote each `roxygen2` import tag on its own line. `roxygen2` 8 ignores
unindented continuation lines of a multi-line `@importMethodsFrom` tag, which
had dropped `importMethodsFrom(IRanges, unlist)` from the `NAMESPACE` in
version 1.48.2. Nothing broke because the package also imports all of
`IRanges`, but this restores the `NAMESPACE` and prevents future losses.

# derfinderHelper 1.48.2

SIGNIFICANT USER-VISIBLE CHANGES

* Added Nicholas J. Eagles (@Nick-Eagles) as a contributor (`ctb`). Nick
helps maintain `derfinderHelper`.

# derfinderHelper 1.48.1

* This release version now has the same code as the development version
1.49.2, with the changes listed below for versions 1.49.1 to 1.49.2.

# derfinderHelper 1.49.2

SIGNIFICANT USER-VISIBLE CHANGES

* `derfinderHelper` now uses `cli` and `rlang` for its error, warning, and other
messages, following the tidyverse style, as done in `biocthis` for
<https://github.com/lcolladotor/biocthis/issues/47>. The warnings of
`fstats.apply()` now give the number of samples and a hint on how to avoid them.

# derfinderHelper 1.49.1

MINOR IMPROVEMENTS

* Updated the GitHub Actions workflow with `biocthis::use_bioc_github_action()`
from `biocthis` version 1.25.24, keeping the lines specific to `derfinderHelper`.
* Added the R-universe GitHub Actions workflow with
`biocthis::use_bioc_runiverse_action()`. It runs the same build, check, and
`BiocCheck` steps that R-universe runs for Bioconductor packages. The `README`
now has two R-universe badges: one for the Bioconductor R-universe checks at
<https://bioc.r-universe.dev/derfinderHelper> and one for the results of this workflow.
* The `URL` field of `DESCRIPTION` and `_pkgdown.yml` now include the URL of
the documentation website, as `pkgdown::check_pkgdown()` requires. `BugReports`
and the links to the Bioconductor support site now use the
`https://support.bioconductor.org/tag/derfinderHelper` format.

# derfinderHelper 1.21.1

SIGNIFICANT USER-VISIBLE CHANGES

* Documentation website is now available at
http://leekgroup.github.io/derfinderHelper/. It gets updated with every commit on
the master branch (bioc-devel) using GitHub Actions and pkgdown.

# derfinderHelper 1.19.3

NEW FEATURES

* Added a `NEWS.md` file to track changes to the package.

# derfinderHelper 1.17.3

NEW FEATURES

* Add ORCID's following changes at
http://bioconductor.org/developers/package-guidelines/#description

# derfinderHelper 1.17.2

BUG FIXES

* Use R's random seeds from version 3.5.0 for the test
thanks to https://twitter.com/StrictlyStat/status/1103303028751372289

# derfinderHelper 1.15.1

SIGNIFICANT USER-VISIBLE CHANGES

* Use BiocManager

# derfinderHelper 1.11.2

SIGNIFICANT USER-VISIBLE CHANGES

* Vignette now uses the new `BiocStyle::html_document()` that was recently
released.

# derfinderHelper 1.3.1

NEW FEATURES

* https://github.com/leekgroup/derfinderHelper is now in synch with the new
Bioconductor mirror for it. That is:
https://github.com/Bioconductor-mirror/derfinderHelper

# derfinderHelper 0.99.0

NEW FEATURES

* Preparing to submit to Bioconductor.
* Added tests and vignette.

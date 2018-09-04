# TESTING WITH R PACKAGES

An example of testing can be found at `TCpredictionbands/tests/testthat/test-examples.R`

### Where do I write the tests?

In order to add tests for specific functions in the R package, tests need to be added in `TCpredictionbands/tests/testthat/` in one of the existing file or in a new file.

**NOTE**: The file needs to be starting with `test-`, otherwise it would not be picked up automatically during the test phase.

### How do I write the tests?

Tests use the `testthat` package syntax - a good intro is http://r-pkgs.had.co.nz/tests.html .
Once you have created your test file in `TCpredictionbands/tests/testthat/`, remember to include a `context()` call in the beginning, in which you include a string briefly summarizing which tests are included in this folder. The reason behind it is that, when all the tests are run, they will be grouped by the string you have put in the `context()` - which is nice to immediately see where things are running smoothly and where they are not.

### How do I run the package tests?

If you want to run *all* the tests in the test, set your working directory in the main package folder - in this case `TCpredictionbands/` - then run the `devtools` command `devtools::test()`.

## Functions which need testing

Please include a tick mark close to the one you have already written tests for so that this list can stay updated.

* ggplot_visual_function.R
    1. data_plot_paths_basic




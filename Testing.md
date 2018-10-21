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

Please include a tick mark close to the one you have already written tests for so that this list can stay updated. **Assignments are temporary**

* ggplot_visual_function.R  **NIC** [**DONE**]
    1. data_plot_paths_basic
    2. contour_list_to_df

* bubble_functions.R **BEN**
    1. rearrange_dflist_bubble
    2. check_points_in_bubbleCI (? very involved)

* convex_hull.R **NIC** [**DONE**]
    1. points_in_spatial_polygon (has example, so it should be decently easy to use that as test) 

* delta_ball.R **BEN**
    1. get_delta (does there exist an easy case?)
    2. get_box_points (checking dim of the output)
    3. remove_duplicates_func (easy case again?)

* kde_functions.R **NIC** [**DONE**]
    1. flatten_tc_list
    2. extract_countour (look at example)
    3. kde_contour_area (look at example)
    4. points_in_contour (look at example)

* path_functions.R **NIC**
    1. swap2DfCols (very easy)

* read_data_source.R **ROBIN**
    1. convert_lat (easy example only)
    2. convert_long (easy example only, same as above)
    3. pull_data (maybe just a check of the names of the columns or dim, something like that)

* regression_functions.R **ROBIN**
    1. shift (very easy)
    2. get_east_west (very easy)
    3. round_curve (very easy)
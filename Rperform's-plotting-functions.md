# Plotting metrics with Rperform
------------------------------

Note: _The visualization/plotting functionalities of Rperform will be improved and expanded upon over the next few weeks. Keep checking back to stay updated._

---------------------------------------

**Rperform** currently has two class of functions for plotting package metrics. They respectively deal with:
* [Commits on a single branch](https://github.com/analyticalmonk/Rperform/wiki/Rperform%27s-plotting-functions/#commits-on-a-single-branch)
* [Commits across two branches](https://github.com/analyticalmonk/Rperform/wiki/Rperform%27s-plotting-functions/#commits-across-two-branches)

The plotting functions, like most of the other Rperform functions, are designed to work in harmony with [hadley](https://github.com/hadley)'s [testthat](https://github.com/hadley/testthat) package. However, they will work fine with the packages not employing testthat as well. Read on for further explanation.

## Commits on a single branch

_Go straight to the examples if you want to skip the theoretical details. However, going through the below detail would be helpful towards grasping the plotting functions completely._

***

Before diving into the specific functions, one bit of information might be helpful. The parameter key to using the functions effectively is _metric_. There are four options the metric parameter in any function of this class will accept:
* time - Deals with and plots the runtime metric for all the tests contained in testfile as well as for the file itself. All the tests contained within a single testfile (as in the case of testthat blocks) are plotted as a single plot.
* memory - Deals with and plots the memory metrics (swap memory and memory leaked during execution) for all the tests contained in testfile as well as the file itself. All the tests contained within a single testfile (as in the case of testthat blocks) are plotted as a single plot.
* memtime - Deals with and plots both the metrics mentioned before. However, it deals with them separately and plots as if the function in question was called twice, each time with one of the parameters.
* testMetrics - This function plots both the parameters on a single plot for each test contained in a single testfile. Each test file as a whole also gets a single plot. _For example_, let's assume that a testfile in question contains two testthat blocks. Then for that particular testfile, three plots will be generated with each plot containing information about three metrics (two memory metrics and one runtime).

***

### Examples

**Note:** _For each individual commit, three values of a particular metric are measured and plotted. Hence, the multiple values for a single commit exist on the plots. Many a times the values simply overlap._

-> The most basic function of this class is the `plot_metrics()` function. We will use the package [stringr](https://github.com/hadley/stringr) for demonstration purposes.

    ## Warning: Always set the current directory to be the root directory of the package you intend to test.

    setwd("path/to/stringr")

    library(Rperform)
    Rperform::plot_metrics(test_path = "tests/testthat/test-extract.r", metric = "time", num_commits = 10, save_data = F, save_plots = F)

_*Setting save_plots to TRUE will result in the generated plots being stored in the 'Rperform_Data' directory in the root of the repo rather than being printed on the screen. Similary setting save_data to TRUE will result in the data-frame containing the metrics information being stored in the 'Rperform_Data' directory the root of the repo._

[[images/stringr_plottime.jpeg]]

    Rperform::plot_metrics(test_path = "tests/testthat/test-extract.r", metric = "memory", num_commits = 10, save_data = F, save_plots = F)

[[images/stringr_plotmemory.jpeg]]

    Rperform::plot_metrics(test_path = "tests/testthat/test-extract.r", metric = "testMetrics", num_commits = 5, save_data = F, save_plots = T)

[[images/stringr_plottestMetrics1.png]]

[[images/stringr_plottestMetrics2.png]]

[[images/stringr_plottestMetrics3.png]]


-> The next two functions in this category provide the same functionality as `plot_metrics()` but for the entire directory of test files rather than just a single one. They are: `plot_directory()` and `plot_webpage()`.

`plot_directory()`: Given a directory path, plot the memory and time usage statistics of all files in the directory against the commit message summaries of the specified number of commits in the current git repository.

_Usage_    
    
    plot_directory(test_directory, metric = "testMetrics", num_commits = 5, save_data = FALSE, save_plots = TRUE)


`plot_webpage()`: Plots specified metrics for all the tests present in the specified directory of the current git repository on a webpage.

_Usage_

    plot_webpage(test_directory = "tests/testthat", metric = "testMetrics", output_name = "index")


## Commits across two branches

_SOON TO BE UPDATED_
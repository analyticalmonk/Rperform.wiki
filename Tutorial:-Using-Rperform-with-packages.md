#### *In this tutorial, we will use a dummy package to get familiar with Rperform's capabilities.*

---

### Setup:

- Fork the dummy package, RperformTestPackage, from [here](https://github.com/analyticalmonk/RperformTestPackage).

- [Clone](https://help.github.com/articles/cloning-a-repository/) the forked repository on to on your local machine.

- Use an IDE, such as [Rstudio](https://www.rstudio.com/), or a text-editor to view files in the package repo.

- Install the **Rperform** package from Github. Instructions for doing the same using _command line_ or _devtools_ can be found [here](https://github.com/analyticalmonk/rperform/#installation).

- You will also need to install the [testthat](https://github.com/hadley/testthat) package for following this tutorial.

---

### Obtaining runtime performance:

- Check out [timeCheck.R](https://github.com/analyticalmonk/RperformTestPackage/blob/master/R/timeCheck.R) in R/ and [testTime.R](https://github.com/analyticalmonk/RperformTestPackage/blob/master/tests/testthat/testTime.R) in tests/testtha

- timeCheck.R contains function definitions for `justTimeIt()` and `justTimeIt2()`. Each of these functions contains a line where `Sys.sleep(time = *number of seconds to pause*)` is being called. This is the key portion of the code since the number being passed into _Sys.sleep()_ differs across the 8 commits.

- testTime.R contains 2 trivial [testthat](https://github.com/hadley/testthat) code blocks. Each of these simply make sure that _justTimeIt()_ and _justTimeIt2()_ are returning the correct values when called. However, our concern is not the correctness of the code but the runtime performance. The real purpose of these code blocks is simply calling the two functions.

- *Make sure that you are in the home directory of the package,* **i.e. RperformTestPackage/**

- Load _Rperform_ and then call the function `plot_metrics()` as shown below:

```
library("Rperform")
plot_metrics(test_path = "tests/testthat/testTime.R", metric = "time", num_commits = 8)
```
The below plot should get generated:

[[images/testPackage_timeplot1.png]]

- What `plot_metrics()` did was run the contents of the file across the last 8 commits. It did so by taking a snapshot of the file from the most recent version and running it after checking out to each previous version one by one. While running these, it measured the runtime values and subsequently, plotted them.

- When run on a file containing testthat code blocks, it measures the performance metrics for each block as well in addition to the file itself. This is what we can see on the plot.

- If you wanted to work directly with the runtime performance data, you can obtain it as follows:
```
time_compare(test_path = "tests/testthat/testTime.R", num_commits = 8)
```


***
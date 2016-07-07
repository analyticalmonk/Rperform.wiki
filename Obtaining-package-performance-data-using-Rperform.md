***

**Rperform** provides functions which can be used to obtain data containing information about a package's performance. Currently, there are two classes of functions which return performance data. They respectively deal with:
* [Commits on a single branch]()
* [Commits across two branches]()

These functions, like most of the other Rperform functions, are designed to work in harmony with [hadley](https://github.com/hadley)'s [testthat](https://github.com/hadley/testthat) package. However, they will work fine with the packages not employing testthat as well. Read on for further explanation.

*** 

## Commits on a single branch

### Examples

**Note:** _For each individual commit, three values of a particular metric are measured. Hence, the multiple values for a single commit exist in the dataframes. Many a times the values simply overlap._

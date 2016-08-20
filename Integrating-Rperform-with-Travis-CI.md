## Integrating Rperform with Travis-CI

_Note: Check out the documentation for using Travis build system with R: [Building an R project](http://docs.travis-ci.com/user/languages/r/). In case you are new to Travis CI, go through their [Getting Started](https://docs.travis-ci.com/user/getting-started/) page and other introductory docs._ 

---

### Overview:

Rperform can be used to [obtain](https://github.com/analyticalmonk/Rperform/wiki/Obtaining-package-performance-data-using-Rperform) and [visualize](https://github.com/analyticalmonk/Rperform/wiki/Plotting-package-metrics-with-Rperform) package performance metrics. It can also be integrated into a package's Travis-CI workflow in order to obtain (changes in) performance metrics with each Travis build. The results can be generated in the form of a static webpage and pushed to the package's gh-pages branch.  
We can use Rperform with both regular as well as PR (pull request) builds on Travis. In case of regular builds, any Rperform function can be used to generate performance plots or data, just as on a local machine. In case of PR builds, [functions exclusive to the PR case](https://github.com/analyticalmonk/Rperform/blob/master/R/travisPR_metrics.R) will have to be used. 

---

### Generate an OAuth token:

You will need to generate an access token that will be used to allow you to push a webpage containing Rperform's results to your GitHub repo's gh-page branch. This will be some really long alphanumeric string. You can generate one by going to ```settings -> personal access tokens -> generate new token```. Since we are working with a public repo, selecting only the *public_repo* option under scope would do. Make sure to copy this into a file that is not under version control.

You will also need to install the travis ruby framework.

```gem install travis```

After installing, navigate to your git repo for the project you want to enable automatic pushing of content for, and then login to travis-ci and secure the GitHub token.

```travis login```  
```travis encrypt GH_TOKEN="yourgithubtoken"```

This will generate output that should be copied to your .travis.yml file in a subsequent step. We will refer to this output as _yoursecurestring_. Essentially we have created an environment variable GH_TOKEN with your actual GitHub token, that is encrypted on the travis-ci servers. So this way you don't expose your actual GitHub token to anyone who looks at your .travis.yml file.

---



### References

* http://sleepycoders.blogspot.ca/2013/03/sharing-travis-ci-generated-files.html
* http://rmflight.github.io/posts/2014/11/travis_ci_gh_pages.html

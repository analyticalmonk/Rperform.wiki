# Welcome to the Rperform wiki!

### **Check out the [README](https://github.com/da-ta-vinci21/Rperform/blob/master/README.Rmd) for getting started with Rperform.**


## Integrating Rperform with Travis-CI

_Note: Before proceeding any further, make sure you have a github pages (gh-pages) branch set up for the concerned repository and you are already using the Travis-CI build system for your repository._  
_Check out the documentation at the following link for instructions regarding setting up a gh-pages branch for your repo: [Creating Github project pages manually](https://help.github.com/articles/creating-project-pages-manually/)._  
_Check out the documentation for using Travis build system with R: [Building an R project](http://docs.travis-ci.com/user/languages/r/)_

### Obtain an OAuth Github token

To start, you will need to generate an OAUTH token on GitHub that will be used to allow you to push back to your GitHub repo. This will be some really long alphanumeric string. You can generate one by going to ```settings -> personal access tokens -> generate new token```. Make sure to copy this into a file that is not under version control.

You will also need to install the travis ruby framework.

```gem install travis```

After installing, navigate to your git repo for the project you want to enable automatic pushing of content for, and then login to travis-ci and secure the GitHub token.

```travis login```  
```travis encrypt GH_TOKEN="yourgithubtoken"```

This will generate output that should be copied to your .travis.yml file in a subsequent step. We will refer to this output as _yoursecurestring_. Essentially we have created an environment variable GH_TOKEN with your actual GitHub token, that is encrypted on the travis-ci servers. So this way you don't expose your actual GitHub token to anyone who looks at your .travis.yml file. 

### Bash script for pushing from travis

We also need a bash script that will actually push the content for us. A sample script can be found at the given link: [Sample push_gh_pages.sh](https://github.com/da-ta-vinci21/Rperform/blob/master/sample_push_gh_pages.sh)  
Copy the content of the script and save it in your repository under the name: _.push_gh_pages.sh_  
You are required to make some minor edits in the script to make it work: 
- In the two lines beginning with ```git clone...```, replace ```"{your_repo_here}"``` with the address of your git repository. For example, if it were to be tested with the animint package, the lines would look something like this:  
```git clone --quiet --branch=gh-pages https://${GH_TOKEN}@github.com/tdhock/animint  gh-pages > /dev/null```  
```git clone --quiet --branch=master https://${GH_TOKEN}@github.com/tdhock/animint  master > /dev/null```  
- In the line beginning with ```echo "Rperform..."```, make sure the test_directory is set correctly. For example, if the path of the test directory of your package were ```tests/testthat```:  
```echo "Rperform::plot_webpage(test_directory = \"./tests/testthat\")" >> temp_Rperform.R```  
We will run this bash script on the travis machine as mentioned in the next step.

### Customizing the .travis.yml file

We need to add three lines to the .travis.yml file. They are:  
- Adding the GH_TOKEN to the global environment variables  

```# under env:  global:```  
         ```- secure: "yoursecurestring"```  
- Making the deploy script executable

```# under before_install:```  
  ```- chmod 755 ./.push_gh_pages.sh```  
- Adding the running of the deploy script after_success, so only when build and check and tests run successfully

```# under after_success:```  
  ```- ./.push_gh_pages.sh```  

_Note: Make sure you have added the required github packages as given under the ```r_github_packages``` section in the sample travis file in your travis.yml file._  
A sample travis.yml file can be found at: [Sample travis file](https://github.com/da-ta-vinci21/Rperform/blob/master/sample_travis.yml).



After performing the above steps, you are good to go. Push a commit and subsequently obtain the Rperform results (in case of a successful build) on your repo's github page.


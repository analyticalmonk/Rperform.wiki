#### *In this tutorial, we will use a dummy package to get familiar with Rperform's capabilities.*

---

### Setup:

- [Fork](https://help.github.com/articles/fork-a-repo/) the dummy package, RperformTestPackage, from [here](https://github.com/analyticalmonk/RperformTestPackage).

- [Clone](https://help.github.com/articles/cloning-a-repository/) the forked repository on to on your local machine.

- Create and checkout into an orphan gh-pages branch in the RperformTestPackage directory.
```
cd RperformTestPackage
git checkout --orphan gh-pages
git rm -rf .
```

- Make an Rperform directory and create an empty *index.html* file inside it.
```
mkdir Rperform
touch Rperform/index.html
```

- Commit and push the changes. Then, checkout into the master branch.
```
git add Rperform/index.html
git commit -m "First commit"
git push origin gh-pages
git checkout master
```

---

### Generate an OAuth token:

You will need to generate an OAUTH token on GitHub that will be used to allow you to push back to your GitHub repo. This will be some really long alphanumeric string. You can generate one by going to ```settings -> personal access tokens -> generate new token```. Since we are working with a public repo, selecting only the *public_repo* option under scope would do. Make sure to copy this into a file that is not under version control.

You will also need to install the travis ruby framework.

```gem install travis```

After installing, navigate to your git repo for the project you want to enable automatic pushing of content for, and then login to travis-ci and secure the GitHub token.

```travis login```  
```travis encrypt GH_TOKEN="yourgithubtoken"```

This will generate output that should be copied to your .travis.yml file in a subsequent step. We will refer to this output as _yoursecurestring_. Essentially we have created an environment variable GH_TOKEN with your actual GitHub token, that is encrypted on the travis-ci servers. So this way you don't expose your actual GitHub token to anyone who looks at your .travis.yml file.

---

### Updating the .travis.yml file:

- For a sample .travis.yml file configured to work with Rperform, look [here](https://github.com/analyticalmonk/Rperform/blob/master/SampleFiles_TravisPR/sample_travis.yml). We will use this sample file as our reference.

- Add the package names given under *r_packages:* and *r_github_packages:* in the sample file to your .travis.yml file under the respective sections.
```
r_packages:
  - microbenchmark
  - roxygen2
  - rmarkdown

r_github_packages:
  - analyticalmonk/Rperform
```

- Add the command given under *before_script:* in the sample file to your .travis.yml file.
```
before_script:
- travis_wait 30 source `Rscript -e "cat(find.package(\"Rperform\"))"`/push_gh_pages.sh
```

- 

***
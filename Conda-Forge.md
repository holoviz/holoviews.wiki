# Building Holoviews for conda

Conda-forge https://github.com/conda-forge provides a github organisation for sharing conda recipes, and a conda channel for handling the built artifacts.

It's pretty neat 

https://conda-forge.github.io/#add_recipe provides instructions on adding recipes 

Conda forge uses travis and appveyor to manage builds

This means that I can set up my fork to use the same tests, and make use of the testing infrastructure to test prior to putting up PRs.
So, I can test a pre-release commit before cutting the release, to make sure it builds usefully

travis is a service and appveyor is a webhook.  you need to log in (using github ID) to each and tell them that you want them to be useful.
appveyor gives you a URL to ping, travis needs to have the repo turned on

once you've done this, you can pr a branch against your own master and see the test builds running, e.g.
https://github.com/marqh/staged-recipes/pull/1

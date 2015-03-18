Work in progress
================

* Shields we want to put in the README eventually:

![Downloads](https://pypip.in/download/holoviews/badge.svg?style=flat)

* Check that the pickles for notebooks on the release version can be loaded without problems.
* JL: Fix obscure bug when compositors (undocumented!) are used with ``%%opts``

* PR: Integrate ``constant_dimensions`` properly and allow constant_dimensions to be 
set with string keys instead of dimension objects (for consistency with how we handle 
other specified dimensions).
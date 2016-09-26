
# PyPI

PyPI is very unforgiving of mistakes when uploading a release, even if you attempt to rectify your mistakes quickly. It will insist on picking a new filename for the next upload so beware!


**MAKE SURE TO PUSH ANNOTATED TAGS \*THEN\* MARK AS A RELEASE ON GITHUB \*AFTERWARDS\*!**

e.g 

```bash
git tag -a v1.2 -m 'Version 1.2'
git push --tags
```

If you don't do that then the 'release' on GitHub an annotated tag *isn't* generated which means it won't work properly with ``param.Version``

Instructions
============

1. Populate the fake pseudo-packages ``assets`` and ``notebooks`` and ``tests`` inside ``holoviews``.
2. The first time you want to upload a package you need ``python setup.py register``
3. You need a ~/.pypirc to upload credentials to PyPI.
4. To build the compressed archive (make sure to check it!):```HOLOVIEWS_RELEASE=True python setup.py sdist --formats=zip```
5. Finally, once you are sure it is all perfectly documented, no typos at all etc and contains vaguely the correct files you can use ```HOLOVIEWS_RELEASE=True python setup.py sdist --formats=zip upload```
6. Make sure to grep the documentation for the old version number and update it as appropriate.


# Conda

## Don't forget to build for Python 3 versions!

Run this first:

```
conda build --python 3.4 .
```

## DEVELOPMENT VERSIONS

1. Something like this:

```python
__version__ = param.Version(release=(1,5,0), fpath=__file__,
                            commit="2f6bbca", reponame='holoviews')
__version__._commit_count=87
```

**NOTE: The commit should be an actually commit as the version and git describe add a 'g' prefix to the SHA!**

2. The corresponding meta.yaml should be marked with the bumped version. In this case ``1.5.1dev1``.

## Tips

On linux:

```
pyclean .
```

In file roller, delete cruft with ``*.pyc`` and ``*DS*Store``.

## For PyPI uploads

* First the usual sdist process. e.g:

```bash
HOLOVIEWS_RELEASE=True python setup.py sdist
```

* Then after ``conda install binstar`` (if necessary):

```bash
binstar upload dist/holoviews-1.2.0.tar.gz
```

Here is the very rough script I use to help automate the dev process. Note, this isn't production quality so use at your own risk!

```bash
#!/bin/bash
echo
echo "1. Make sure you are signed in to the right anaconda account"
echo "   anaconda login"
echo
echo "3. Make sure to specify the version to this script e.g 1.5.1dev2"
DEV_VERSION=$1

echo "3. Make sure that the commit SHA and commit number is set in __version__:"

echo """
__version__ = param.Version(release=(1,5,0), fpath=__file__,
                             commit='22ed445', reponame='holoviews')"""
echo "__version__._commit_count=121"
echo
echo "4. Remember to update meta.yaml. E.g:"
echo
# Could grep to ensure match here....
echo "version: $DEV_VERSION"
echo
echo "5. It might be helpful to clear the conda-bld directory in miniconda.."
echo

read -p "Continue (y/n)? " -n 1 -r
echo    # (optional) move to a new line
if [[ $REPLY =~ ^[Yy]$ ]]
then
cp -r $(pwd) ../holoviews-dev
cd ../holoviews-dev

echo "Moving to directory:"
echo $(pwd)

echo "Removing unwanted .DS_Store files"
# Remove .DS_Store files
find . -name '*.DS_Store' -type f -delete
# Remove __pycache__, *.pyc and checkpoint folders
echo "Removing .pyc files, .ipynb_checkpoints and __pycache__ directories"
find . | \
  grep -E "(__pycache__|\.pyc$|.ipynb_checkpoints)" | \
  xargs rm -rf

echo "Cleaning doc directory"
rm -Rf doc/_build/
rm -Rf doc/nbpublisher
rm -Rf doc/builder
rm -Rf doc/test_data

echo "Building Python 2 version"
conda build --python 2.7 .
echo "Building Python 3.4 version"
conda build --python 3.4 .
echo "Building Python 3.5 version"
conda build --python 3.5 .


cd /Users/jstevens/miniconda/conda-bld/
echo "Moving to directory:"
echo $(pwd)

echo
echo "Delete *.pyc files and __pycache__ files"
echo
read -p "Conda convert (y/n)? " -n 1 -r
echo    # (optional) move to a new line
if [[ $REPLY =~ ^[Yy]$ ]]
then
    conda convert -p all osx-64/holoviews-$DEV_VERSION-py27_0.tar.bz2
    conda convert -p all osx-64/holoviews-$DEV_VERSION-py34_0.tar.bz2
    conda convert -p all osx-64/holoviews-$DEV_VERSION-py35_0.tar.bz2
fi

read -p "Upload (y/n)? " -n 1 -r
echo    # (optional) move to a new line
if [[ $REPLY =~ ^[Yy]$ ]]
then
    echo "Uploading"
    # Python 2.7
    anaconda upload -l dev osx-64/holoviews-$DEV_VERSION-py27_0.tar.bz2
    anaconda upload -l dev win-64/holoviews-$DEV_VERSION-py27_0.tar.bz2
    anaconda upload -l dev win-32/holoviews-$DEV_VERSION-py27_0.tar.bz2
    anaconda upload -l dev linux-64/holoviews-$DEV_VERSION-py27_0.tar.bz2
    anaconda upload -l dev linux-32/holoviews-$DEV_VERSION-py27_0.tar.bz2
    # Python 3.4
    anaconda upload -l dev osx-64/holoviews-$DEV_VERSION-py34_0.tar.bz2
    anaconda upload -l dev win-64/holoviews-$DEV_VERSION-py34_0.tar.bz2
    anaconda upload -l dev win-32/holoviews-$DEV_VERSION-py34_0.tar.bz2
    anaconda upload -l dev linux-64/holoviews-$DEV_VERSION-py34_0.tar.bz2
    anaconda upload -l dev linux-32/holoviews-$DEV_VERSION-py34_0.tar.bz2
    # Python 3.5
    anaconda upload -l dev osx-64/holoviews-$DEV_VERSION-py35_0.tar.bz2
    anaconda upload -l dev win-64/holoviews-$DEV_VERSION-py35_0.tar.bz2
    anaconda upload -l dev win-32/holoviews-$DEV_VERSION-py35_0.tar.bz2
    anaconda upload -l dev linux-64/holoviews-$DEV_VERSION-py35_0.tar.bz2
    anaconda upload -l dev linux-32/holoviews-$DEV_VERSION-py35_0.tar.bz2
fi

echo "Done"
fi

```

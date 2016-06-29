Run this first:

## Don't forget to build for Python 3 versions!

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


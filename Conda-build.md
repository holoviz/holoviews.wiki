Run this first:

***NOTE: DOn't forget to build for Python 3 versions!**

```
conda build --python 3.4 .
```

```
pyclean .
```

These two files are needed:

meta.yaml

```bash
package:
  name: holoviews
  version: 1.3.0

source:
  path: .

requirements:
  build:
    - python
    - param
    - numpy
    - setuptools
  run:
    - python
    - param
    - numpy
    - matplotlib
    - ipython-notebook
    - lancet

about:
  home: www.holoviews.org
  summary: Composable, declarative data structures for building complex visualizations easily.
  license: BSD
```

Note that the build dependencies are needed otherwise ``conda build .`` complains.

build.sh

```bash
#!/bin/bash

$PYTHON setup.py install
```

* Then you can do ``conda build .`` in the top-level directory.

* Then you need to do ``conda install binstar``

* You can edit the following archive before running the following command to upload:

```
binstar upload /home/user/miniconda/conda-bld/linux-64/lancet-0.9.0-py27_0.tar.bz2
```

## For PyPI uploads

* First the usual sdist process. e.g:

```bash
HOLOVIEWS_RELEASE=True python setup.py sdist
```

* Then after ``conda install binstar`` (if necessary):

```bash
binstar upload dist/holoviews-1.2.0.tar.gz
```


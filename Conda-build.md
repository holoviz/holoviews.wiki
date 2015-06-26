meta.yaml

```bash
package:
  name: holoviews
  version: 1.2.0

source:
  git_url: https://github.com/ioam/holoviews.git
  git_tag: v1.2.0

requirements:
  build:
    - python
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

build.sh

```bash
#!/bin/bash

$PYTHON setup.py install
```
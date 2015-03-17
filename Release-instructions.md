
PyPI is very unforgiving of mistakes when releasing even if you try to rectify them quickly. It will insist on picking a new filename so beware!

Instructions
============

1. Populate the fake pseudo-packages ``assets`` and ``notebooks`` inside ``holoviews``.
2. The first time you want to upload a package you need ``python setup.py register``
3. You need a ~/.pypirc for the upload credentials to PyPI.
4. To build the compressed archive (make sure to check it!):```python setup.py sdist --formats=zip```
5. Finally, once you are sure it is all perfectly documented, no typos at all etc and contains vaguely the correct files you can use ```python setup.py sdist --formats=zip upload```
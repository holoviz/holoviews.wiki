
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

Next release
============

* Remember to update the FAQ item regarding ``from_values`` for ``Layout`` and ``Overlay``.
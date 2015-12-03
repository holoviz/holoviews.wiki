A circular crop (807x807) of this:

```python
%%output size=200
%%opts Contours (color='w' linewidth=5)
data = np.load('mandelbrot.npy')
operation.contours(Image(data), levels=[0.1])
```

Passed through [this website](http://realfavicongenerator.net/) then use the ``.ico`` file.
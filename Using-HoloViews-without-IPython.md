
Although IPython is a well-supported means of working with HoloViews, HoloViews does not depend on IPython.

Here is an example of using HoloViews in vanilla Python, setting styles in the same way that the ``%%opts`` cell magic would be used in a Notebook. The objects are constructed, customized and then saved  to disk as SVGs:

```python
import numpy as np
from holoviews.plotting import PlotRenderer
from holoviews import set_options, Options
from holoviews import Image, Curve

x,y = np.mgrid[-50:51, -50:51] * 0.1
image = Image(np.sin(x**2+y**2)) 

coords = [(0.1*i, np.sin(0.1*i)) for i in range(100)]
curve = Curve(coords)

layout = image + curve

# Create a renderer that will save to SVG
renderer = PlotRenderer.instance(fig='svg')

# Example I: Set the style of the Image object
set_options(layout, {'Image':[Options('style', cmap='jet'), 
                              Options('plot', size=150)]})
renderer.save(layout, 'exampleI')

# Example II: Setting the style using the %opts magic syntax 
#             without IPython (requires pyparsing)
from holoviews.ipython.parser import OptsSpec
set_options(layout, OptsSpec.parse("Image (cmap='Blues')"))
renderer.save(layout, 'exampleII')
```
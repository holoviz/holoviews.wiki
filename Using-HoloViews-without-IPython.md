
Although IPython is a well-supported means of working with HoloViews, HoloViews does not depend on IPython.

Here is an example of using HoloViews in vanilla Python, setting styles in the same way that the ``%%opts`` cell magic would be used in a Notebook. The objects are constructed, customized and then saved  to disk as SVGs:


#### Style I: Applying your chosen options while saving

```python
import numpy as np
from holoviews import Image, Curve, Store

x,y = np.mgrid[-50:51, -50:51] * 0.1
image = Image(np.sin(x**2+y**2)) 

coords = [(0.1*i, np.sin(0.1*i)) for i in range(100)]
curve = Curve(coords)

layout = image + curve

# Create a renderer that will save to SVG
renderer = Store.renderer.instance(fig='svg')

# Example I: Specify the style of the Image object
renderer.save(layout, 'example_I', style=dict(Image={'cmap':'jet'}))

# Example II: Specify the style and plot options of the Image object
renderer.save(layout, 'example_II', style=dict(Image={'cmap':'Blues'}),
                                    plot= dict(Image={'size':150}))

# Example III: Specify the style and plot options of the Image object
renderer.save(layout, 'example_III', 
              options={'Image': {'plot':  dict(size=150), 
                                 'style': dict(cmap='jet')}})

# Example IV: Specify the style using the %opts magic syntax 
#             without IPython (requires pyparsing)
from holoviews.ipython.parser import OptsSpec
renderer.save(layout, 'example_IV', 
                      options=OptsSpec.parse("Image (cmap='gray')"))
```

#### Style II: Creating objects with specific styles

```python
import numpy as np
from holoviews import Image, Curve, Store

x,y = np.mgrid[-50:51, -50:51] * 0.1
image = Image(np.sin(x**2+y**2)) 

coords = [(0.1*i, np.sin(0.1*i)) for i in range(100)]
curve = Curve(coords)

layout = image + curve

# Create a renderer that will save to PNG
renderer = Store.renderer.instance(fig='png')

# Example I: Save the default Layout
renderer.save(layout, 'default_layout')

# Example II: Create a new Layout with a new, customized Image
renderer.save(image(style={'cmap':'Blues'}) + curve, 'default_layout')

# Note that the original layout and image are untouched.
```



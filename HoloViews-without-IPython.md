
Although IPython is a well-supported means of working with HoloViews, HoloViews does not depend on IPython.

Here is an example of using HoloViews in vanilla Python, setting styles in the same way that the ``%%opts`` cell magic would be used in a Notebook. The objects are constructed, customized and then saved  to disk as SVGs:

Note: This page was last updated just prior to the release of version 1.3.0.


#### Style I: Applying your chosen options while saving

```python
import numpy as np
from holoviews import Image, Curve, HoloMap, Store
from holoviews.plotting.mpl import MPLRenderer

x,y = np.mgrid[-50:51, -50:51] * 0.1
image = Image(np.sin(x**2+y**2)) 

coords = [(0.1*i, np.sin(0.1*i)) for i in range(100)]
curve = Curve(coords)

curves = {phase:Curve([(0.1*i, np.sin(phase+0.1*i)) for i in range(100)])
                             for phase in [0, np.pi/2, np.pi, np.pi*3/2]}
waves = HoloMap(curves)

# Static layout
layout = image + curve

# Create a renderer that will save to SVG
renderer = MPLRenderer.instance(fig='svg', holomap='gif')

# Example I: Specify the style of the Image object
renderer.save(layout, 'example_I', style=dict(Image={'cmap':'jet'}))

# Example II: Specify the style and plot options of the Image object
renderer.save(layout, 'example_II', style=dict(Image={'cmap':'Blues'}),
                                    plot= dict(Image={'fig_size':150}))

# Example III: Specify the style and plot options of the Image object
renderer.save(layout, 'example_III', 
              options={'Image': {'plot':  dict(fig_size=150), 
                                 'style': dict(cmap='jet')}})

# Example IV: Specify the style and plot options of the Image object
renderer.save(layout, 'example_IV', 
              options={'Image': {'plot':  dict(fig_size=150), 
                                 'style': dict(cmap='jet')}})

# Example V: Specify the style using the %opts magic syntax 
#             without IPython (requires pyparsing)
from holoviews.ipython.parser import OptsSpec
renderer.save(image + waves, 'example_V', 
                      options=OptsSpec.parse("Image (cmap='gray')"))
```

#### Style II: Creating objects with specific styles

```python
import numpy as np
from holoviews import Image, Curve, HoloMap, Store
from holoviews.plotting.mpl import MPLRenderer

x,y = np.mgrid[-50:51, -50:51] * 0.1
image = Image(np.sin(x**2+y**2)) 

coords = [(0.1*i, np.sin(0.1*i)) for i in range(100)]
curve = Curve(coords)

curves = {phase:Curve([(0.1*i, np.sin(phase+0.1*i)) for i in range(100)])
                             for phase in [0, np.pi/2, np.pi, np.pi*3/2]}
waves = HoloMap(curves)

layout = image + curve

# Create a renderer that will save to PNG
renderer = MPLRenderer.instance(fig='png')

# Example I: Save the default Layout
renderer.save(layout, 'initial_layout')

# Example II: Explicitly build a new Layout with a new, customized Image
renderer.save(image(style={'cmap':'Blues'}) + curve, 'recomposed_layout')

# Example III:  Note that the original layout and image are untouched.
renderer.save(layout, 'original_layout')

# Example IV: New Layout with elements customized as desired
renderer.save(layout(options={'Image':{'style':{'cmap':'Reds'}}}), 'new_customized_layout')

# Example IV: Request a new Layout with elements customized as desired
wave_layout = image + curve
renderer.save(wave_layout(options={'Image':{'style':{'cmap':'Reds'}}}), 
                         'new_customized_animation')

# Note that __call__ returns a *new* object: your original 
# objects image and curve are unchanged.
```

#### Style III: Directly interfacing with the Plot classes

Note that this style is of interest to developers and makes uses the interface to ``MPLPlot`` instances used ``MPLRenderer``.

```python
import numpy as np
from holoviews import Image, Curve, HoloMap
from holoviews.plotting.mpl import LayoutPlot, RasterPlot

x,y = np.mgrid[-50:51, -50:51] * 0.1
image = Image(np.sin(x**2+y**2)) 

coords = [(0.1*i, np.sin(0.1*i)) for i in range(100)]
curve = Curve(coords)

curves = {phase:Curve([(0.1*i, np.sin(phase+0.1*i)) for i in range(100)])
                             for phase in [0, np.pi/2, np.pi, np.pi*3/2]}
waves = HoloMap(curves)

# Example I: Calling RasterPlot directly
raster_plot = RasterPlot(image)
raster_plot.update(0)
print type(raster_plot.state)     # <class 'matplotlib.figure.Figure'>
raster_plot.state.savefig('savefig_I', format='png')

# Example I: Calling RasterPlot directly with a customized Image
raster_plot = RasterPlot(image(style={'cmap':'Blues'}))
raster_plot.update(0)
raster_plot.state.savefig('savefig_II', format='png')


# Example III: Calling LayoutPlot directly with a customized layout
raster_plot = LayoutPlot(image(style={'cmap':'Blues'}) + curve)
raster_plot.update(0)
raster_plot.state.savefig('savefig_III', format='png')

# Example III: Calling LayoutPlot to generated a customized layout animation
raster_plot = LayoutPlot(image(style={'cmap':'Blues'}) + waves)
matplotlib_animation = raster_plot.anim()
print type(matplotlib_animation)     # <class 'matplotlib.animation.FuncAnimation'>
matplotlib_animation.save('test.mp4', fps=5)

# Example IV: Frame access for animations
raster_plot = LayoutPlot(image(style={'cmap':'Blues'}) + waves)
matplotlib_figure = raster_plot[3] # integer frame number
# or matplotlib_figure = raster_plot[2.0,] # continuous coordinate dimension value
print type(matplotlib_figure)     # <class 'matplotlib.figure.Figure'>
matplotlib_figure.savefig('test', format='png')
```



* ``Stream`` baseclass.

Classmethods
============

* ``registry`` dictionary. uuid -> stream instance
* Instantiating a Stream object, sets a ``uuid`` attribute.

Stream instance methods
=======================


* ``update(event)`` where event is appropriate to the stream type. Might just update parameter (dictionary format).

* All stream instances will have a .value which is the last event value. They can *also* have parameters which are components of .value e.g x and y parameters, but .value is the same dictionary as passed to update.

* Reading streams is just looking at .value or individual parameters.

* Update method IS to be used by the user. E.g calling update with {x:30,y:40} could update crosshairs on a plot.

* In addition to the uuid attribute, streams has a list of callables that are invoked in order when update is called. The event dictionary is passed through. These are USER callables.

* There is also a hidden _plotting_callback (or list of plots) set by the plotting code. Always processed last.

* CHANGE: Plotting classes need a refresh method -> like update, without a key (current key stays the same)

* Matplotlib backend needs a mechanism to dynamically update plots in the browser via custom comms as opposed to standard display machinery (specifically for widget live mode/dynamic maps). Independent of streams (but will be used by it).

* Backend independent mechanism to establish custom comms. I.e a backend independent way to allow any particular backend to update data on the client side (in the browser). Idea is generic comms code e.g DimensionedPlot implemented as a number of methods that are optional (i.e if IPython not available). Then a collection of subclassed methods at the backend-specific plotting base classes.


PR PLANS (Philipp)
========

* PR1: Add refresh method to plotting classes (like update with key)

* PR2: Abstracted comms across plotting classes and implement the Bokeh part.

* PR3 (optional can happen later): Implement this comms functionality for matplotlib.

PR PLANS (JL)
========

streams.py at the top level
 
* PR1: Implement Streams baseclass/registry/uuid/hidden_plot_callback/kwargs. Attribute called 'target' that has some holoviews datastructure on it.

NOTE: The update method does NOT just set its argument to .value as the kwarg names may be from defaults. Therefore when non-default, a dictionary remapping is needed.

update(dict) and  Streams.trigger([s1,s2,s3]) s1...s3 are uuid strings or stream instances.

Streams have a find classmethod that returns the set of streams that have a specific target object. Returns a set.


* PR2: Implement subclasses e.g MouseX, MouseY, MouseXY completely generic. E.g Parameterized -> Stream -> hv.core.streams.MouseX -> hv.plotting.bokeh.streams.MouseX. Alternatively, backends somehow register their specific hooks/code to make the generic streams concrete.

E.g MouseX.implementation('bokeh', bokeh_code) 
E.g MouseX.implementation('matplotlib', mpl_code)

In principle, we both prefer the latter approach.

* PR3: DynamicMap init. Process list of streams parameter, registering self (i.e the DynamicMap instance) to the streams if not set.

* PR4: DynamicMap collects all the parameters from all the streams to pass to the callback kwargs.

* PR5: Consider disabling caching on DynamicMap when streams are set.

FINAL PR: Hook it up by deciding of this backend registration (implementation method idea above).














    


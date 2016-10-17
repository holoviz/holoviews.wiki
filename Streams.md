

Definitions
===========

* Stream: A continuous sequence of events triggered on the client side conveying information to Python.
          Used like a pipe typically from Javascript to Python. Streams have names indicating what
          information is listened to (see below) e.g MouseXY. PlotBounds. Streams convey information about  
          events.

* Event: Point in spacetime where something happens, typically triggering computation on the Python side 
         via a stream.

* Listening (client side): Declaring that Javascript events on the client side are communicated to Python
                           via a stream. Includes knowing which bit of the bokeh plot you are listening to.
      
* Listening (server side): Calling a Python callable with event information.

* Attaching: Supplying a HoloViews object as an argument to the stream object.

* Client-side interaction: Streams can optionally define behaviors to occur client-side only. E.g cross-hair following the mouse as the (x,y) tuples are generated. Involves BokehJS written to manipulate the plot (i.e glyphs) client-side.

* InteractiveMap: A DynamicMap with streams specified. This might imply two things (1) event information is supplying as keyword arguments to the callable, to inform the creation of new elements (2) If the stream is not attached it is automatically attached to the element created by the DynamicMap.

Use cases
=========

* Self-attached: Move the mouse to convey (x,y) positions to update an Image element. Would involve a DynamicMap.

* Externally-attached: Stream attached to static plot/element to generate events updating a DynamicMap. E.g a static image in a layout, where the box select information updates a DynamicMap next to it.

* Plot-to-Python: A stream of javascript events (ie. either of the two cases above) used to call arbitrary Python code (i.e nothing necessarily to do with HoloViews). I.e listen to Bokeh events which can mean two things 1. the Python can query the state 2. specified Python code can be called when the state changes.

* Raw: Generate streams in Python to use in Python elsewhere (like a pipe).


Container structure
===================

[[http://assets.holoviews.org/nesting-diagram.png]]

Data Space Streams (current Bokeh only)
====================

Screen-space: MouseX, MouseY, MouseXY (tuple), AxisRangeX, AxisRangeY, AxisRangeXY (tuple), BoxSelection, Keyboard, MouseEvent.

Default kwarg name: 'x', 'y', 'xy', 'xrange', 'yrange', 'xyrange', 'box' [Can be overridden i.e via string argument to stream.]

Syntax: MouseX() [defaults to 'x'] MouseY('y2') [explicit] FancyMultiStream({'x':'x3', 'y':'y3'})

Constraints: Screenspace streams can be attached anywhere in the hierarchy from HoloMaps down.


Object Space Streams
====================

``ElementSelector``, ``DataSelector``

Default kwarg name: 'selection', 'selection' (NdOverlay subselection for ElementSelector, element slice for ``DataSelector``)


Constraints: ElementSelector can only apply to NdOverlays. DataSelector only applies to naked elements.


Event processing
================

* Python is generally called in response to events in Javascript.

* Throttling is handled automatically. All asynchronous.

Technical details
=================

* Plotting code is aware of streams because streams maintains a registry. This registry is essentially a mapping from object to stream (including DynamicMap). This is an 'attachment registry'.

* Plotting code sets up listening on the client side, based on the type of event (stream type) and the corresponding Bokeh visual objects (JS). Open JS-> Stream communication. The plotting code may need to set up an association (i.e a way of getting a handle on the stream object) to set up communication. This is also the point, client-side (i.e pure BokehJS) interaction could be set up.

* JS in Bokeh does two things: (1) update all streams with new values (2) tell the plot(s) to update.

Where does the Javascript go?
=============================

In ascending preference order:

* Option 1: Strings in Python (*shudder*) associated with each Stream class.

* Option 2: Separate folder full of templates.

* Option 3: Single template file? E.g if only a little code is needed each time.

* Option 4: Maybe at least 2 files, one for stream information, client-side interaction should be separate

* Option 5: Use Bokeh model knowledge to know what to update and avoid Javascript.

* Option 6: Option 5 and Bokeh have their own system for adding interaction.

Plan
====


* Philipp and JL: Decide on Stream API (baseclass) and how DynamicMap handles streams (JL can write that). Monday.

* JL: Write Stream that are outside of bokeh subpackage.

* JL: Stream example that is JS independent.

* JL: Write unit tests for Streams as pure Python objects. i.e for baseclass that is JS independent.

* JL: Test and write notebooks based on this system.

* Philipp: BokehJS stuff and plotting code. Abstract out as much as possible to plotting/util as possible.

* Philipp: The code in Javascript that calls kernel.execute to update streams. Can a chunk of this be generic Javascript that isn't Bokeh related? i.e generic stream updating code in JS? Even has an mini API?

* Future work: Get rid of plotting callback system?

* Plotting code can warn/automatically enable a Bokeh tool if it finds a stream that needs it.

Mini-example
=============


A plot that has a VLine at the mouse x position.

```python
hv.DynamicMap(lambda xpos: hv.VLine(xpos), kdims=[], streams=[hv.plotting.bokeh.streams.MouseX('xpos')])
```

A collection of points that when selected results in an HLine at the mean value.

```python
points = hv.Points(np.random.rand(10,2))
stream = DataSelector(target=points)
points * hv.DynamicMap(lambda selection: hv.HLine(selection['y'].mean()), kdims=[], streams=[stream])
```



Future Work
===========

Currently MouseX, MouseY, MouseXY isn't entirely straighforward. Maybe button events?

# Implementation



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


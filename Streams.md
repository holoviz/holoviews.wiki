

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

Possible Streams
================






[x,y,boxselection, axis ranges] - subfigure


objectselector - [Selection of elements or data within elements]

return selector

--------








button events?


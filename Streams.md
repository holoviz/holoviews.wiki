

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

* InteractiveMap: A DynamicMap with streams specified. This might imply two things (1) event information is supplying as keyword arguments to the callable, to inform the creation of new elements (2) If the stream is not attached it is automatically attached to the element created by the DynamicMap.


Container structure
===================

[[http://assets.holoviews.org/nesting-diagram.png]]

Streams
=======




[x,y,boxselection, axis ranges] - subfigure


objectselector - [Selection of elements or data within elements]

return selector

--------








button events?


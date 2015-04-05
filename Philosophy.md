It is quite difficult to express what HoloViews is to newcomers.

HoloViews isn't a plotting library and it isn't an analysis library. It could be called
 a 'visualization library' which, although partially correct, fails to convey the core idea. 
Calling HoloViews a 'visualization library' undersell the core concept. 

This issue is because HoloViews defies easy categorization: it is a different and fundamentally more powerful way of working with data. This isn't because HoloViews is fundamentally a radically new idea but because HoloViews extends the way we think about simple data types (e.g scalar and string literals)
to the sorts of data relevant to research.

The classic model
=================

The process of either plotting or visualizing data has historically been seen as a separate process from the actual generation or acquisition of the data itself. Here is a simplified view of the classic pipeline:


    +----------------+                                              
    |  Initial data  |    +-------------------+     +--------------+
    |  generation or +----+Processing/Analysis+-----+Visualization |
    |  acquisition   |    +-------------------+     +--------------+
    +----------------+                                              

Although more interactive workflows as exemplified by the IPython Notebook are becoming
more common, these artificial distinctions persist. Fundamentally, the philosophy
behind HoloViews is that data without a visualization is meaningless, and that 
a visualization that does not contain the corresponding data is impoverished and unsuitable
for research.

Representation is everything
============================

In themselves, bytes on disk or in memory have no intrinsic value. In order to work with
any data, you need a handle on it, some way of viewing it if you are to ever find
out what those bytes represent. Invariably this means presenting something on a screen,
whether as a simple string or as a complex visualization.

As a simple illustration, the only reason you may be aware of a file on disk 
is because you have rendered a filename string to screen. Alternatively, the quickest way
to learn about what a Python variable in memory corresponds to (say the variable `a`) 
is to examine its printed representation, rendered to screen:

```python
>>> a
array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9])
```

What you are looking at isn't the array itself but an impoverished representation of it. This can be illustrated as follows:

```python
>>> np.set_printoptions(threshold=3)
>>> a
array([0, 1, 2, ..., 7, 8, 9])
```

The purpose of this representation is not necessarily to allow us to recreate
array `a` but to give us some idea of how it is structured and what it contains.
What we need is enough information to be able to work with this data productively.

The key point here is that for this simple data structure, we don't think of the 
printed representation as a 'visualization' of `a` even though a string
has been rendered to screen. For simple literals, we don't normally consider
the visual representation of the data separate from the data itself.
It is natural (although incorrect on a technical level) to think of the 
printed representation *as* the data.

This is what HoloViews is trying to achieve for more complex data structures.

Note that even in our trivial example of printing the array `a`, the pipeline model of
``data acquisition -> processing-> visualization``


 shown above is incorrect, just that 
Visualization is representation
===============================










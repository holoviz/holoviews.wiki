It is quite difficult to express what HoloViews is to newcomers.

HoloViews isn't a plotting library and it isn't an analysis library either. It could be called a 'visualization library' which, although partially correct,  fails to convey the core idea and undersell the core concept. 

This issue is because HoloViews defies categorization: it is a new, different and fundamentally more powerful way of thinking about data. This isn't because HoloViews is fundamentally a radically new idea but because HoloViews extends the way we have been working with simple data (e.g scalar and string literals) to the sort of data used in real research.

The classic model
=================

The process of either plotting or visualizing data has historically been seen as a separate process from the actual generation or acquisition of the data itself. Here is a simplified view of the classic pipeline:


    +----------------+                                              
    |  Initial data  |    +-------------------+     +--------------+
    |  generation or +----+Processing/Analysis+-----+Visualization |
    |  acquisition   |    +-------------------+     +--------------+
    +----------------+                                              

Although more interactive workflows as illustrated by the IPython Notebook are now
more common, these basic, somewhat artificial distinctions persist. The basic philosophy
of HoloViews is that data without a visualization is meaningless, and that a visualization 
without the corresponding underlying data is vastly impoverished.

Representation is everything
============================

In themselves, bytes on disk or in memory have no intrinsic value. In order to work with
any data, you need a handle on it and some way of finding out what it represents. This
handle must be converted to a visualization for you to even be aware of its existence.

As a simple illustration, perhaps the only reason you may be aware of a data file on disk 
is because you have printed a filename string to screen. Alternatively, the quickest way
to learn about that a Python variable in memory represents (say the variable `a`) is to 
look at its printed representation:

```python
>>> a
array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9])
```

This isn't the array itself but an impoverished representation of it. This can be illustrated as follows:

```python
>>> np.set_printoptions(threshold=3)
>>> a
array([0, 1, 2, ..., 7, 8, 9])
```

The purpose of this representation is not to capture every detail of array `a` but to give us some
idea of its structure and what it contains. What we need is enough information to be able to work with this data productively.









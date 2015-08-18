
Current problems
================

* ``.data`` is typically a numpy array and therefore not something that can be dynamically resolved. This is an issue when working with large datasets.

* ``.data`` only has a single dtype as record arrays are not supported. This means multiple value dimensions with varying types are *not* currently respected.

Observations
============

* We already have easy conversion from any element types to and from tables (former via ``.to`` property, latter via table method).

* A ``Table`` element in a ``NdMapping`` with a visualization. Or more fundamentally, a ``Table`` is an ``OrderedDict`` with ``Dimensions`` labelling the columns. ``NdMapping`` has no issue with heterogeneous types.

* We need to continue supporting numpy arrays for ``.data`` for backwards compatibility/pickling purposes. However, we can imagine ``.data`` being some other object that is general but *not* a numpy array.

* As there are many possible options for the fundamental data input (e.g Xray, DFrames, HDF5, DB+SQL) what is needed is an an API that allows data to be loaded dynamically if needed.

* As shown by the table conversion utilities, a ``Table`` can contain the data necessary to support all the element types. A ``Table`` could then be a HoloViews native element that can be viewed directly *and* act as the ``.data`` for other elements. Different types of table could interface with all the different sorts of data stores previously mentioned. This can also eliminate the current constraint on homogeneous types.

* ``Table`` should be moved to become a core element and the existing ``DFrame`` element could be made more like it (see existing issue on this topic [LINK] ). ``DFrame`` would then be the first implementation of the proposed API outside of ``Table`` itself.

* When given a table in the constructor, the element can match its declared key/value dimensions to the dimensions of the tabular data. This means a single large table could be supplied to a set of different elements which would then visualize multiple aspects of the same data source. 

General implementation issues
=============================

* Are the new custom tabular types allowed to have arbitrary extensions to the core tabular API that are HDF5/pandas/SQL etc specific? I assume so - all that matters is that the core API is obeyed.

* We have generally *not* expected .data to be mutated without the creation of a new element. If you have a 'shared' table, is re-rendering of stale data an issue or not? I think that if the data is stale because you haven't re-rendered it, that is your own fault.

* How will ``TableConversion`` be made general to handle all table types?

* What mechanism will allow you to pick the default tabular class to use (e.g if you want pandas ``DataFrames`` to be used by default inside of the ``NdMapping`` class that is part of the core?

Specific implementation issues
==============================

* Chart types fit naturally into the tabular scheme but some elements are not so obvious:

  + Raster types should have a single tabular cell in a column, one for each value dimensions (i.e RGB as three arrays?) with no key dimensions. This is a special case as the key dimensions are implicit in the array and you don't want to expand out a table for each value in the array. This is not ideal so maybe Raster types should not support tabular data at all? Maybe they can support an equivalent for array like data at a later date? Does it make much sense for raster to actually be interchangeable with tabular types in practice (``HeatMap`` being an exception)? 

  This is a priority to consider as Raster types are what we are using quite heavily at this time.

  + Histograms currently have a confusing ``(edges, values)`` tuple where edges is one longer in length than the values. Instead, the tabular version should have the key dimensions as column labels where the values are tuples expressing each value bin. For instance:

  ```
  X          | Frequency |
  (0,0.75)   | 5         |
  (0.8,0.9)  | 7         |
  ```

  Although slightly redundant, I feel this representation is less confusing.

 + How should ``Path`` and ``Contours`` be represented in tabular form? This relates to the existing issue [LINK] on improving how path and contours operate. This issue may relate to the notion of 'multi-indexing' i.e  for a given contour value, here is a list of ``(x,y)`` points without repeating the contour value. This comes down to an optimisation of storage by avoiding repeats of unchanging values. Maybe you could use pandas DataFrame with multi-indexing as the tabular .data if you want efficiency, otherwise you need to accept that the data-structure is storage inefficient?

* Philipp says that ``Bars`` should be reimplemented to not be an NdElement. Will need to think of how we can keep the old implementation for backwards compatibility while implementing something better.

* Current ``Table`` elements do not allow duplicate keys as they are ``NdMappings``. In the case of no key dimensions, this is handled by the ``Row`` dimension that is automatically handled. However, a generalized table will allow duplicate keys with multiple possible values (i.e no guaranteed 1-to-1 correspondence).

* All the tabular types will need a few accesses to populate the rich display with values. However, will there be any visual cues to tell the different tabular types apart?

General code structure
======================

* Numpy arrays must be supported for backwards compatibility. This means some sort of conditional logic is needed to process tabular types. Here are some approaches:

  + A consistent API (called ``Tabular`` replacing the current base class?) would help smooth things over between storage backends.
  + Conditional logic may be needed everywhere ``.data`` is accessed/used. This could be made easier with a utility to convert tabular types to numpy arrays (which the existing code expects) as long as *the numpy array is not lossy when heterogeneous dimension types as employed*. If this condition is violated, it might be best to 
  + Apart from these separate tabular to array utilities, the new API should fundamentally be about tables and not arrays (i.e focus on the dimensions).

Proposed class hierarchy
========================

* If ``Bars`` is refactored, there may be no more need for ``NdElement``.

* Maybe ``Tabular`` will be the base-class that defines the necessary API for the storage mechanism?

* Initially ``Table`` and ``DFrame`` can be the first concrete instances of ``Tabular``.

Further suggestions
===================

* Numpy arrays could always be up-converted to a tabular format as the former is a impoverished source of data. Then ``.data`` could always be tabular. Arrays could still be accepted in the constructor and pickling could still work by up-converting elements where .data is in the form of numpy arrays. Would probably still want to have utilities to turn tables into arrays to make porting operations easier.

Minimal necessary API
=====================

* A means to get all the values along a dimension (i.e ``dimension_values``). Values need to returned as either a list or a numpy array as necessary.

* A means to elect values from value dimensions by slicing/selecting on key dimensions. This includes indexing all the key dimensions and picking one or more value dimensions. Again, a numpy array or list could be returned.

* In other words, this means supporting the existing semantics of ``Table.__getitem__`` in any new tabular type.

* For tabular representation, the current methods of ``Tabular`` need to be supported: ``cell_type``, ``rows``, ``cols``, ``pprint_cell``.



Misc. suggestions (no longer favoured)
======================================

* The concept of 'virtual' dimensions which make a tabular object look like it has additional columns when the values are actually dynamically computed (e.g via a function).

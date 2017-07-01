*Building Composite Objects* 
============================

## Nesting hierarchy

* mostly the same as start of current composing data tutorial

## Deep indexing and selecting.

* Link to other user guide but just show that things like select work in a 'deep' way.

## Traversing the hierarchy

* Show map/traverse etc to go through the hierarchy.


*Live Data*
===========

* Introduce DynamicMap as a way to dynamically declare and process data which can come from anywhere 

### Defining callbacks

* Discuss how to define a DynamicMap callback and how kdims and streams map to arguments
* Example: Declare a function returning an element parameterized by multiple key dimensions

### Annotating dynamic data

* Use redim to easily declare the parameter space
* Use redim and relabel to modify labels and setting axis ranges as normal
* Discuss normalization in this context

### Sampling a parameter space

* Indexing/Selecting: Sampling, select, indexing DynamicMap

### Faceting dynamic data

* Demonstrate faceting as shown in Dimensioned Containers

### Converting between DynamicMaps and HoloMaps 

* Converting to and from HoloMap: HoloMap -> DynamicMap and reverse conversions

### Other features

* Load lazy dataset from disk and use ``.to`` to facet data allowing dynamical exploration
* Applying of operations and building pipelines
* Responding to events
* Building dashboards and apps



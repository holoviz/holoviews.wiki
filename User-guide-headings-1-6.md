*Annotating your Data* 
=======================

## Specifying dimensionality

* Intro paragraph

### A simple example

* Show a curve element with string kdims. Show that kdims promoted to dimension objects.

* Mention mapping from dims to labels, explain that it is used in methods such as select as keywords (can link to getting started introduction).

### Dimension properties

* Description list of what parameters dimensions have. label, unit, range etc.

### Setting properties with redim

* Example of redim to change dimension name.
* Example of redim.label and redim.range. Explain the other parameters can be set this way too.

### Declaring Dimension objects

* Can explicitly supply rich dimension objects.

### Dimension formatters

* Show example of formatters.

## Organizing your elements

* Intro paragraph to group/label system.

### Element group and label

* Declare two elements with group and label.
* Use them with + and point forward to next guide (composition).
* Use them with * and customize with opts and point forward to composition/customizing plots.


Composing Elements
==================

## Composing collections of data

* Composition is about putting heterogeneous data into a collection with both a visual representation and a way to group and access your data.

### Composition operators (+ and *)

* Introduce * and + (maybe <<) as ways of quickly composing Elements into Overlays and Layouts

### Accessing and naming your data

* Accessing data on collections and giving them names by defining group, label

### Working with Overlays

* Overview of Overlay API: creating from list, using .get to get layer

### Working with Layouts

* Overview of Layout API: construct from list, introduce .cols


*Customizing Plots*
===================

## Core concepts

* Intro paragraph. Separation of presentation/content. Option trees.
* Renderers control output. utilities to control settings described shortly.

## Visual options and styling

* Intro paragraph explaining 3 types of option.
  + plot options
  + style options
  + normalization options

### Option specification syntax

* Intro to idea of two formats and group/label specificity.

#### Dictionary format.

#### String format.

### %opts

* %opts as a way of specifying things globally.
* Simple example

### %%opts

* Simple example with group/label. Show that 1. styling local to that cell display 2. changes persist.

### hv.opts

* string format or dict format.

### Option trees

* All these mechanisms affect option trees which can be used directly typically at the library level.

## Customizing output

Plot sizes, backends, output formats and saving to file. There are multiple ways to control these things.

### %output

### %%output

### hv.output


*Dimensioned Containers*
========================

### Exploring parameter spaces

* Discuss exploring multi-dimensional parameter spaces and faceting of data

### Declaring n-dimensional collections

* HoloMaps: Introduce HoloMap as general nd-dimensional space (also mention DynamicMap)
* Explain keys and key dimensions and using select and indexing
* Explain semantics of the widgets and point forward to streams+custom widgets

### Visual grouping

* Introduce NdOverlay, NdLayout, GridSpace by casting between the containers
* Example faceting using 2D HoloMap

### Grouping and faceting

* Explain ``.overlay``, ``.layout``, ``.grid`` on HoloMap to facet multi-dimensional space
* Example using 4D HoloMap

## Large parameter spaces

* DynamicMap: Link to dynamic guide and say that we can do all this dynamically/lazily too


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



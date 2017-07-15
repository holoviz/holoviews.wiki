
# Terminology

Edges: dataframe of connectivity information. Abstract. Self-visualizing.
Nodes: Element associating indices to positions and other information. Self-visualizing.
Graph: Element that *may* or may not visualize itself.

- Can be abstract.
- Can be visualized by a bokeh layout algorithm as a plot option.
- Can be visualized with straight line connections if given nodes.
- Can be visualized with arbitrary paths if given 

NodePaths(data) - subclass of Paths, multi-interface.

*data*: Dataframe with edge info e.g paths. May or may not have connection info.

[ dfs ]

df: [x,y] potentially constant columns/scalars

label?

Nodes(data)

*data*: x,y positions + labels + anything else
*kdims*: [x,y]
*vdims*: [anything else] 
label? 

|index|x|y|weight|

Graph((nodes, edges), kdims=['start','end']) # Optionally edge_labels

*abstract*: Graph(connections) connection is adjacency matrix.

Graph((connections, nodes))


edges

optional edge_label, otherwise ordering is what links nodepaths to edges.

| start | end | edge_label |

## Constructors

Graph(edges)  - Abstract.
Graph((edges, nodes)), kdims=['start','end']) - edges has 'start' and 'end'
Graph((edges, nodes, nodepaths))

Possibly:
Graph((edges, nodepaths))

## Data format.

(edges, node, nodepaths) - Everything except edges can be None.


Graph is the first example of a dimensioned, heterogenous composite element.

CompositeElement: .data is a nice format and some API to grab the sub-elements.


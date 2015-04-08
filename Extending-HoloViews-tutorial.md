```python
def add_arrow(plot, element):
axis = plot.handles['axis']
   axis.annotate("", xy=(1.2, 1.2), xycoords='data',
      xytext=(1.8, 1.8), textcoords='data',
      arrowprops=dict(arrowstyle="->", color='k',
      connectionstyle="arc3"))
```

This code gets the axis from the plot.handles and then adds the custom Arrow annotation. You can then apply this function as follows:

```python
%%opts Curve [finalize_hooks=[add_arrow]]
Curve(zip([0,1,2], [1,2,3]))
```
 
Or of course via the call method:

```python
Curve(zip([0,1,2], [1,2,3]))(style={'finalize_hooks': [add_arrow]})
```
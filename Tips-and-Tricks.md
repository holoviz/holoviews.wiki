# Tips and Tricks

A collection of tips/tricks/notes about holoviews that could eventually become tutorial material:

### Trick 1

To generate files for the nesting diagram (Containers tutorial), I used this trick:

Cell 1:
```python
val = 0.25
formatter = "fig='svg' filename='./nesting/export/holomap%.2f'" 
magic_line = formatter % (val+0.25)
```
Cell 2:
```python
%%output $magic_line
val += 0.25
magic_line = formatter % (val+0.25);
layout.GridSpace.I[0.5, 1].select(Frequency=val)
```
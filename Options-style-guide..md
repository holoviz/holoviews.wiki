
* The `.opts()` method call should normally be used immediately before the object is displayed. In a notebook this means it should appear only at the end of a cell, in a script it might mean it should appear just before rendering. One valid exception to this rule is when the contents of .options varies over a list/dict or set comprehension.


* If the contents of .options does not fit comfortably in a single line, add a line break immediately afterwards and list the contents with a single extra indent.

```python
(density_grid * point_grid).options(opts.Bivariate(bandwidth=0.5, cmap='Blues'), 
                                                          opts.Points(size=2, tools=['box_select']))
```

Should be:

```python
(density_grid * point_grid).options(
    opts.Bivariate(bandwidth=0.5, cmap='Blues'), 
    opts.Points(size=2, tools=['box_select']))
```

* Options should be specified using .options once, immediately before display, where feasible. There are situations where delaying option setting in this way is not reasonable and you would have to use groups or cycles to disambiguate collections of the same element type. In such situations, the recommendation is to associate the .options call as closely as possible to the element when it is created.

For example, you can use the template `styled_element = hv.Element(data, ...).options(...)` where the goal is to keep the declaration before `.options` as short and as readable as possible (e.g `data` should already be defined as a handle). You should not declare these custom style elements inside larger compositional expressions involving `+` or `*` (or containers such as HoloMap).

* (exception) You can inline a single simple `.opts` call in a composition if the composition is made up of handles. E.g this is okay `penguins * bounds.opts(color='orange', linewidth=6)` but `foo.opts(..) * bar.opts(..)` is not . The `.opts` call is not considered 'simple' if you use the opts utility or if there are more than three or four keywords.

* Use `title` plot option instead of defining groups just to set a title.

* (optional) In `.options(...)` try to list element names in alphanumeric order (e.g opts.Curve before opts.HLine)

* (recommendation) List container type options last (if present) with ``opts.Overlay`` appearing before ``opts.Layout``.

* (optional) Try to list keywords in alphanumeric order.

* (recommendation) List normalization keywords last (`axiswise` before `framewise`). This is an exception to tha above alphanumeric sort when used.

## When should I use inline keywords instead of the `opts` utility?

* If as an author you know the keywords offhand you can inline.
* If the keywords are commonly known (e.g height, width, color, cmap, fig_size, title , colorbar, alpha, line_width, size, marker) and there are no more than 3 or 4 of them at once. A keyword can always be considered common if it is mentioned in the immediately surrounding markdown text.

* If you are at all unsure about the keywords, use the `opts` utility. It will help with tab-completion and it is easier to remove it later.

* The reason *not* to use the `opts` utility is for readability e.g for one or two simple keywords.





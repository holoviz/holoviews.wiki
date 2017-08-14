As beautiful ascii art:


```
   [Layout manager]
                |
             (optional)
                 |                                         - [Backend dependent plot updating code] -> [Update plot]
    [Widget system with simple API ] -> [Widget Manager] -|
                                                           -  [Talk to Python (comms)] OR [ Drive Holomap display]
```


* Widget system simply renders widgets in the browser, supplying key:value pairs. GUI dependent (e.g JQueryUI).

* Widget manager mediates between three things:

  (1) Python via Comms OR driving holomaps directly.

  (2) Rendered widgets that supply values 

  (3) the backend dependent code that updates plots. 

  The widget manager is plotting backend AND widget library independent. Should be pure JS but may need to know about Jupyter Comms for instance.

* Backend-dependent plotting code is used by widget manager to update the plots appropriately. E.g bokehJS.

* Layout manager is an optional idea to work with things such as widget placement.

The widget manager possibly declares what types of values it needs from the widget system which builds the sliders/dropdowns etc to supply those values.

Perhaps there is also a DataSource that plugs into the widget manager which may be a CommsDataSource of a StaticDataSource (base64 for holomaps)or JSON data for bokeh.
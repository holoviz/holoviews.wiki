* Factor out key matching code (currently in ``__mul__`` of Stack) into Operation
* Similar operation could be used to standardize keys in GridLayout
* BinaryOperation to apply +, -, /, * etc. between overlays in a SheetStack
* Statistical operations such as taking overlaid Curve objects and returning a mean curve (and potentially statistics, e.g. std)
* Collapse operations 
* Introduce error bars on Curve and different plotopts for them (e.g. filled area, bars etc.)
* Introduce new View called Scatter
* Configure Travis to run the testmagic.py and other IPython related unittests
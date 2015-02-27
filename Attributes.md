The *Attributes* file contains a list of all the controlled vocabulary used in the farm budgets.  Predominantly, these include costs and tasks used for the cost and return studies, but they also include certain other controlled vocabulary.  Every column in every csv in the database should have a corresponding value within this table. 

Each entry includes the attribute name, the class of attribute, the units, and a description. 

Units must conform to the specification in the standard [Units of Measure][UOM], with the following additions:
* US Dollars are represented as ```$```
* US Dollars for a particularly year are represented as ```$(2007)```

Classes are not yet identified.

[UOM]: http://unitsofmeasure.org/
# Sources and Destinations
Usually, single buildings or other infrastructure (e.g. public transport halts) are used as sources and destinations for computing accessibility measures when using UrMoAC. You may, for example, think about computing the accessibility to the next public transport halt. In this case, you would have single buildings as sources and public transport halts as destinations.

A source or destination is represented using the following attributes:

| Attribute | Type | Purpose | Mandatory | default column name |
| ---- | ---- | ---- | ---- | ---- | 
| ID | int/long | Names the object | X | rid |
| Geometry/Position | PostGIS-Geometry | Defines the object's position in space | X | the_geom |
| Value | double | Weights the object | | N/A (optional) |



UrMoAC reads information about the sources, destination, aggregation areas, the road network, the public transport system, as well as the entrainment options from a database. Below, you may find the definition of the data formats used for these data types.

# Sources and Destinations
Usually, single buildings or other infrastructure (e.g. public transport halts) are used as sources and destinations for computing accessibility measures when using UrMoAC. You may, for example, think about computing the accessibility to the next public transport halt. In this case, you would have single buildings as sources and public transport halts as destinations.

A source or destination is represented using the following attributes:

| Attribute | Type | Purpose | Mandatory | default column name |
| ---- | ---- | ---- | ---- | ---- | 
| ID | int/long | Names the object | X | gid |
| Geometry/Position | PostGIS-Geometry | Defines the object's position in space | X | the_geom |
| Value | double | Weights the object | | N/A (optional) |

Please note that currently, UrMoAC uses the centroid of a given geometry as the repectively starting / ending position. This means, you the geometry of a source or destination may be any kind of geometry as long as it can be converted into a point using the PostGIS-function "ST_Centroid".

# Aggregation Areas
UrMoAC can aggregate the results by variable areas that are read from the database. The aggregation can be applied for the sources, the destinations, or both.

An aggregation area is represented using the following attributes:

| Attribute | Type | Purpose | Mandatory | default column name |
| ---- | ---- | ---- | ---- | ---- | 
| ID | int/long | Names the area | X | gid |
| Geometry | PostGIS-Polygon | Defines the area's shape | X | the_geom |

# Road Network
!!!.

An aggregation area is represented using the following attributes:

| Column Name | Type | Purpose | 
| ---- | ---- | ---- |
| oid | String | The name of the road | 
| the_geom | PostGIS MultiLineString | The shape of the road | 
| nodefrom | Long | The ID of the node the road starts at | 
| nodeto | Long | The ID of the node the road ends at | 
| mode_walk | Boolean | Whether the road can be used by the mode "walking"/"foot" | 
| mode_bike | Boolean | Whether the road can be used by the mode "bicycling"/"bike" | 
| mode_mit | Boolean | Whether the road can be used by the mode "motorised individual traffic"/"passenger"/"car" | 
| vmax| Double | The maximum speed allowed on this road in km/h | 
| length | Double | The length of this road | 



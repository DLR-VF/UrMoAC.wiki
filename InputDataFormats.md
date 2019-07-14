UrMoAC reads information about the sources, destination, aggregation areas, the road network, the public transport system, as well as the entrainment options from a database. Below, you may find the definition of the data formats used for these data types.

# Sources and Destinations
Usually, single buildings or other infrastructure (e.g. public transport halts) are used as sources and destinations for computing accessibility measures when using UrMoAC. You may, for example, think about computing the accessibility to the next public transport halt. In this case, you would have single buildings as sources and public transport halts as destinations.

A source or destination is represented using the following attributes:

| Default Column Name | Type | Purpose |
| ---- | ---- | ---- |
| gid | int/long | Names the object |
| the_geom | PostGIS-Geometry | Defines the object's position in space |
| N/A (optional) | double | Weights the object |

Please note that currently, UrMoAC uses the centroid of a given geometry as the repectively starting / ending position. This means, you the geometry of a source or destination may be any kind of geometry as long as it can be converted into a point using the PostGIS-function "ST_Centroid".

# Aggregation Areas
UrMoAC can aggregate the results by variable areas that are read from the database. The aggregation can be applied for the sources, the destinations, or both.

An aggregation area is represented using the following attributes:

| Default Column Name | Type | Purpose |
| ---- | ---- | ---- | 
| gid | int/long | Names the area |
| the_geom | PostGIS-Polygon | Defines the area's shape |

# Road Network
The road network is used to route between sources and destinations, taking into regard the maximum allowed speed as well as mode-related restrictions. UrMoAC uses an own road network database representation.

A road network is defined by the roads it consists of, and each road is represented using the following attributes:

| Column Name | Type | Purpose | 
| ---- | ---- | ---- |
| oid | String | The name of the road | 
| the_geom | PostGIS MultiLineString | The shape of the road | 
| nodefrom | long | The ID of the node the road starts at | 
| nodeto | long | The ID of the node the road ends at | 
| mode_walk | boolean | Whether the road can be used by the mode "walking"/"foot" | 
| mode_bike | boolean | Whether the road can be used by the mode "bicycling"/"bike" | 
| mode_mit | boolean | Whether the road can be used by the mode "motorised individual traffic"/"passenger"/"car" | 
| vmax | double | The maximum speed allowed on this road in km/h | 
| length | double | The length of this road | 

We usually use road networks from [OpenStreetMap](http://www.openstreetmap.org). A tool for importing them is supported.


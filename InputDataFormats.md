# Input Data Formats

UrMoAC reads information about the sources, destinations, aggregation areas, the road network, the public transport system, as well as entrainment options from a database or from .csv-files. Below, you may find the definitions of the data formats used for these data types.



## Sources and Destinations

Usually, single buildings or other infrastructure (e.g., shops, work places, public transport halts) are used as sources and as destinations for computing accessibility measures when using UrMoAC. You may, for example, think about computing the accessibility to the next public transport halt. In this case, you would have single buildings as sources and public transport halts as destinations.

The following options are used in combination with this data type:

* --from <SOURCES>
* --to <DESTINATIONS>

### File (.csv) Format

You may load sources / destinations from .csv-files. The first line contains a comment, starting with a '#'. It usually contains a description of the columns:

```#id;x;y;[var]```

The origins / destinations are stored in each line individually. They should consist of an ID, followed by the x- and the y-coordinate of the location's position or centroid in meters. The following example defines a source / destination with the ID 2000, x-position -200 and y-position 0:

```2000;-200;0```

Please note that no projection is applied to locations stored in .csv files, thereby you should set --epsg 0.

### Database Format

A source or destination is represented using the following attributes in the database:

| Default Column Name | Type | Purpose |
| ---- | ---- | ---- |
| gid | int/long | Names the object |
| the_geom | PostGIS-Geometry | Defines the object's position in space |
| N/A (optional) | double | Weights the object |

Please note that currently, UrMoAC uses the centroid of a given geometry as the respectively starting / ending position. This means, the geometry of a source or destination is arbitrary as long as it can be converted into a point using the PostGIS-function "ST_Centroid".



## Aggregation Areas

UrMoAC can aggregate the results by variable areas that are read from the database. The aggregation can be applied for the sources, the destinations, or both.

The following options are used in combination with this data type:

* --from-agg <SOURCES_AGGREGATION_AREAS>
* --to-agg <DESTINATIONS_AGGREGATION_AREAS>

### File (.csv) Format

You may load aggregaton areas from .csv-files. The first line contains a comment, starting with a '#'. It usually contains a description of the columns:

```#id;x1;y1;...;xn;yn```

Aggregaton areas are stored in each line individually. The geometry must be a polygon, defined by subsequent x- and y-coordinates in meters. It is not necessary to close the polygon. The following example defines an aggregation area with ID "1000" having a box shape between -200;-200 and 200;200:

```1000;-200;-200;200;-200;200;200;-200;200```

Please note that no projection is applied to aggregation areas stored in .csv files, thereby you should set --epsg 0.

### Database Format

An aggregation area is represented using the following attributes in a database:

| Default Column Name | Type | Purpose |
| ---- | ---- | ---- | 
| gid | int/long | Names the area |
| the_geom | PostGIS-Polygon | Defines the area's shape |



## Road Network

The road network is used to route between sources and destinations, taking into regard the maximum allowed speed as well as mode-related restrictions. UrMoAC uses an own road network database representation.

The following options are used in combination with this data type:

* --net <NETWORK>

### File (.csv) Format

You may load networks from .csv-files. The first line contains a comment, starting with a '#'. It usually contains a description of the columns:

```#id;fromNode;toNode;foot;bicycle;passenger;speed;length;x1;y1;...;xn;yn```

Within a network .csv-file, every road is stored in a single line. The following attributes describe a road:

* ID: the ID of the road
* from node: the ID of the node (intersection) the road starts at
* to node: the ID of the node (intersection) the road ends at
* foot: whether pedestrians may use this road
* bicycle: whether bicyclists may use this road
* passenger: whether motorised vehicles may use this road
* speed: the maximum velocity allowed on this road in km/h
* length: the length of this road in meters
* x1;y1;...;xn;yn: a line strip defining this road's geometry in x-/y-positions in meters

The following example defines a road with the ID "10000" connecting nodes 0 and 1, where all modes are allowed. The maximum velocity is 50 km/h, the length is 500 m. The geometry simply spans between the connected nodes.

```10000;0;1;true;true;true;50;500;-250;0;250;0```

Please note that no projection is applied to aggregation areas stored in .csv files, thereby you should set --epsg 0.

### Database Format

A road network is defined by the roads it consists of, and each road is represented using the following attributes in a database:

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

We usually use road networks from [OpenStreetMap](http://www.openstreetmap.org). A [tool for importing them](ImportScripts) into a database is supported.



## Speed Time Lines

The average travel time when riding a vehicle depends on the current situation on the roads. Thereby, it is not sufficient to use the maximum allowed velocity. Instead, one should as well load speed time lines. Each entry in this data describes the average/current/maximum velocity at a road for a certain time span.

The following options are used in combination with this data type:

* --traveltimes <TRAVEL_TIMES>

### File (.csv) Format

Speed time lines can be read from .csv files. The first line contains a comment, starting with a '#'. It usually contains a description of the columns:

```#id;t_begin;t_end;speed```

Speed information for a specific time span and edge is stored in as single line. The time span has to be defined in seconds, the speed in km/h. The following example defines a speed restriction for edge 10000 between 7:00am and 8:00am of 20 km/h:

```10000;25200;28800;20```

### Database Format

A speed time line entry consists of the following data in the database:

| Column Name | Type | Purpose | 
| ---- | ---- | ---- |
| ibegin | float | The begin of the time interval in s | 
| iend | float | The end of the time interval in s | 
| eid | String| The name of the road as defined in the "oid" field of the road network | 
| speed | float | The average/current/maximum speed at this road | 

We use the [edge-based traffic measures](https://sumo.dlr.de/wiki/Simulation/Output/Lane-_or_Edge-based_Traffic_Measures) output from [SUMO](http://sumo.dlr.de) for obtaining the speed time lines of a road network. A [tool for importing them](ImportScripts) into the database is supported.


## O/D-connections

UrMoAC may route between a given set of explicit origin/destination-tuples. The table to read these connections from includes, row by row, the ID of the source and the ID of the destination. The sources / destinations themselves must be loaded first.

The following options are used in combination with this data type:

* --od-connections <OD_CONNECTIONS>

### File (.csv) Format

You may load OD-connections .csv-files. The first line contains a comment, starting with a '#'. It usually contains a description of the columns:

```#origin;destination```

The OD-connections are stored in each line individually. The following example a connection between an origin with ID=100 and a destination with ID=200:

```100;200```

### Database Format

An od-connection is represented using the following attributes in the database:

| Default Column Name | Type | Purpose |
| ---- | ---- | ---- |
| origin | long | ID of the origin as loaded using --from |
| destination | long | ID of the origin as loaded using --to|



## Entrainment Definitions

There are different rules for entraining own mobility options within public transport. E.g., it is allowed to take a bike on board of a city rail (S-Bahn) and metro (U-Bahn) as well as of a tram in Berlin, but not allowed to take it into a bus. The entrainment table contains entrainment possibilities.

The following options are used in combination with this data type:

* --od-connections <OD_CONNECTIONS>

### File (.csv) Format

You may load entrainment definitions from .csv-files. The first line contains a comment, starting with a '#'. It usually contains a description of the columns:

```#carrier;subtype_carrier;carried```

The entrainment definitions are stored in a single line individually. The following example defines that a bike may be taken on board of a pt subcarrier 400 (e.g. city rail):

```pt;400;bicycle```

### Database Format

The definition of an entrainment possibility consists of the following data in a database:

| Column Name | Type | Purpose | 
| ---- | ---- | ---- |
| carrier | string | The major mode name | 
| carrier_subtype | string | The subtype as defined in GTFS | 
| carried | string | The name of the entrained mode, e.g. "bike" | 

Please note that we do not have much experience in using the entrainment table.


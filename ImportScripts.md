Please notice that at first, you need a running PostgreSQL database with PostGIS extensions.

## Importing Shapefiles
Importing shapefiles is done using the tools brought by PostgreSQL:

```shp2pgsql -s <SRID> -W <ENCODING> <SHAPEFILE> | psql -h <HOST> -d <DBNAME> -U <USERNAME>```

## Exporting from [OpenStreetMap](http://www.openstreetmap.org)

To obtain a given map section, use the export function integrated in OpenStreetMap. If export area's size is bigger than 
supported by OSM, select the export-option "Overpass API". But keep in mind that UrMoAC takes significantly more time calculating big areas.

Make sure you save the generated file in the XML file format, since are file formats are currently not supported. 
To save the file as XML, rename it and add the file-extension ".xml" at the end.

## Importing [OpenStreetMap](http://www.openstreetmap.org)
After downloading the XML file for the selected area, the first step is to write it into a database. 
This is done using the script [osm2db.py](https://github.com/DLR-VF/UrMoAC/blob/master/tools/osm/osm2db.py). 
Then, you probably want to build a road network from this data. This is done using the script [osmdb_buildWays.py](https://github.com/DLR-VF/UrMoAC/blob/master/tools/osm/osmdb_buildWays.py).

### Importing [OpenStreetMap](http://www.openstreetmap.org) into the database
The purpose of the [osm2db.py](https://github.com/DLR-VF/UrMoAC/blob/master/tools/osm/osm2db.py) tool is to store the contents of a given OSM XML file into a PostGIS-enabled PostgreSQL database.

The [osm2db.py](https://github.com/DLR-VF/UrMoAC/blob/master/tools/osm/osm2db.py) tool gets two parameter on the command line:

* The definition of the database and the access to it that shall be used to store the data
* The OSM XML file to get the data from

Consequently, the call is:

```python osm2db.py db;<HOST>;<DB>;<SCHEMA>.<PREFIX>;<USER>;<PASSWD> <FILE>```

Where:

* _&lt;HOST&gt;_: the name of your database server
* _&lt;DB&gt;_: the name of your database
* _&lt;SCHEMA&gt;_: the database schema to store the database tables at
* _&lt;PREFIX&gt;_: a prefix for the database tables
* _&lt;USER&gt;_: the name of the user who has access (can generate tables and write into them) the database
* _&lt;PASSWD&gt;_: the password of the user
* _&lt;FILE&gt;_: the name of the OSM XML file that shall be imported.

The tool reads the OSM nodes, ways, and relations and stores them into generated database tables. The generated database tables are:

* <i>&lt;PREFIX&gt;</i>_member: an OSM relation member (rid - relation id, elemid - the element id, type - the element's type as text, role - the element's role as text, idx - the element's index)
* <i>&lt;PREFIX&gt;</i>_node: an OSM node (id, pos - the position in WGS84)
* <i>&lt;PREFIX&gt;</i>_ntag: a node attribute (id, k - key as text, v - value as text)
* <i>&lt;PREFIX&gt;</i>_rel: an OSM relation (id)
* <i>&lt;PREFIX&gt;</i>_rtag: a relation attribute (id, k - key as text, v - value as text)
* <i>&lt;PREFIX&gt;</i>_way: an OSM way (id, refs - list of geometry node ids)
* <i>&lt;PREFIX&gt;</i>_wtag: a way attribute (id, k - key as text, v - value as text)

### Building the road network from [OpenStreetMap](http://www.openstreetmap.org) data
After inserting the data into the database using [osm2db.py](https://github.com/DLR-VF/UrMoAC/blob/master/tools/osm/osm2db.py), you may extract/build the transport network using this data. This is done using the [osmdb_buildWays.py](https://github.com/DLR-VF/UrMoAC/blob/master/tools/osm/osmdb_buildWays.py) script. It reads the imported OSM data and builds a database table that matches the road network representation used by UrMoAC. The generated database table is called "&lt;PREFIX&gt;_network".

The call is:

```python osmdb_buildWays.py db;<HOST>;<DB>;<SCHEMA>.<PREFIX>;<USER>;<PASSWD>```

Where:

* _&lt;HOST&gt;_: the name of your database server
* _&lt;DB&gt;_: the name of your database
* _&lt;SCHEMA&gt;_: the database schema to store the database tables at
* _&lt;PREFIX&gt;_: a prefix for the database tables
* _&lt;USER&gt;_: the name of the user who has access (can generate tables and write into them) the database
* _&lt;PASSWD&gt;_: the password of the user

### Using [OpenStreetMap](http://www.openstreetmap.org) data to build tables of certain structures
The script [osmdb_buildStructures.py](https://github.com/DLR-VF/UrMoAC/blob/master/tools/osm/osmdb_buildStructures.py) builds a database table that can be used to read sources / destinations from by parsing the contents of an OSM representation imported using [osm2db.py](https://github.com/DLR-VF/UrMoAC/blob/master/tools/osm/osm2db.py).

Some structures can be represented in different ways within [OpenStreetMap](http://www.openstreetmap.org). The script [osmdb_buildStructures.py](https://github.com/DLR-VF/UrMoAC/blob/master/tools/osm/osmdb_buildStructures.py) tries to offer a simple way to gather the information about all instances of specific structures and store them into a single table, independent to their original representation within [OpenStreetMap](http://www.openstreetmap.org).

For this purpose, [osmdb_buildStructures.py](https://github.com/DLR-VF/UrMoAC/blob/master/tools/osm/osmdb_buildStructures.py) reads a definition file that describes which nodes, ways, or relations, defined by their tags, belong to a specific kind of structures. This is done by reading a definitions file. The format of the definitions file is:

```
[<OSM_DATATYPE>]
<FILTER>
...
<FILTER>
```

The _&lt;OSM_DATATYPE&gt;_ is one of "node", "way", and "relation". After this data type definition, the filtering options are given that describe which elements of this data type shall be included. Each line describes a single set and the sets will be merged. A _&lt;FILTER&gt;_ includes one or more key/value pairs. If more than one is given, they are divided by a '&'. An element needs to match all of the key/value pairs within a line for being included.

Some examples:

```
[node]
public_transport=stop_position
```

All [OpenStreetMap](http://www.openstreetmap.org) nodes that have the combination key='public_transport' and value='stop_position' - all public transport stops - are included.


```
[node]
public_transport=stop_position&bus=yes
```

All [OpenStreetMap](http://www.openstreetmap.org) nodes that have the combination ```key='public_transport'``` and ```value='stop_position'``` and the combination ```key='bus'``` and ```value='yes'``` - all public transport stops where busses stop - are included.

Currently, the following definition files are available:

* [def_pt_halts.txt](https://github.com/DLR-VF/UrMoAC/blob/master/tools/osm/structure_defs/def_pt_halts.txt): imports all public transport halts
* [def_buildings.txt](https://github.com/DLR-VF/UrMoAC/blob/master/tools/osm/structure_defs/def_buildings.txt): imports all buildings

[osmdb_buildStructures.py](https://github.com/DLR-VF/UrMoAC/blob/master/tools/osm/osmdb_buildStructures.py) is currently under development and experimental.

## Importing [GTFS](https://developers.google.com/transit/gtfs/)
If accessibilities for using public transport shall be computed, UrMoAC requires the representation of the public transport offer within the region in form of [GTFS](https://developers.google.com/transit/gtfs/) data. [GTFS](https://developers.google.com/transit/gtfs/) data comes as text files. For using it with UrMoAC, it has to be imported into the database. The script [importGTFS.py](https://github.com/DLR-VF/UrMoAC/blob/master/tools/importGTFS.py) does this.

[importGTFS.py](https://github.com/DLR-VF/UrMoAC/blob/master/tools/importGTFS.py) is called like the other UrMoAC import scripts:
```python importGTFS.py <INPUT_PATH> <HOST>;<DB>;<SCHEMA>.<PREFIX>;<USER>;<PASSWD>```
Where:

* _&lt;INPUT_PATH&gt;_: the path to the folder the GTFS files are located within
* _&lt;HOST&gt;_: the name of your database server
* _&lt;DB&gt;_: the name of your database
* _&lt;SCHEMA&gt;_: the database schema to store the database tables at
* _&lt;PREFIX&gt;_: a prefix for the database tables
* _&lt;USER&gt;_: the name of the user who has access (can generate tables and write into them) the database
* _&lt;PASSWD&gt;_: the password of the user

Please notice that [importGTFS.py](https://github.com/DLR-VF/UrMoAC/blob/master/tools/importGTFS.py) only imports those parts of GTFS tables that are required by UrMoAC.

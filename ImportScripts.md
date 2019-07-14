# Importing [OpenStreetMap](http://www.openstreetmap.org)
We assume you have downloaded the area of your interest as a plain OSM XML file. Other formats are currently not supported.

In a first step, you have to write this data into a database. This is done using the script "osm2db". Then, you probably want to build a road network from this data. This is done using the script "osmdb_buildWays.py".

## Importing [OpenStreetMap](http://www.openstreetmap.org) into the database
The purpose of the osm2db tool is to store the contents of a given OSM XML file into a PostGIS-enabled PostgreSQL database.

The osm2db tool gets two parameter on the command line:
* The definition of the database and the access to it that shall be used to store the data
* The OSM XML file to get the data from

Consequently, the call is:

```python osm2db.py <HOST>;<DB>;<SCHEMA>.<PREFIX>;<USER>;<PASSWD> <FILE>```

Where:
* <HOST>: the name of your database server
* <DB>: the name of your database
* <SCHEMA>: the database schema to store the database tables at
* <PREFIX>: a prefix for the database tables
* <USER>: the name of the user who has access (can generate tables and write into them) the database
* <PASSWD>: the password of the user
* <FILE>: the name of the OSM XML file that shall be imported.

The tool reads the OSM nodes, ways, and relations and stores them into generated database tables. The generated database tables are: !!!

## Building the road network from [OpenStreetMap](http://www.openstreetmap.org) data
After inserting the data into the database using "osm2db", you may extract/build the transport network using this data. This is done using the "osmdb_buildWays.py" script. It reads the imported OSM data and builds a database table that matches the road network representation used by UrMoAC. The generated database table is called "<PREFIX>_network".

The call is:

```python osmdb_buildWays.py <HOST>;<DB>;<SCHEMA>.<PREFIX>;<USER>;<PASSWD>```

Where:
* <HOST>: the name of your database server
* <DB>: the name of your database
* <SCHEMA>: the database schema to store the database tables at
* <PREFIX>: a prefix for the database tables
* <USER>: the name of the user who has access (can generate tables and write into them) the database
* <PASSWD>: the password of the user







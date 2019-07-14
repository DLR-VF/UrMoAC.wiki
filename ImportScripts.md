# Importing [OpenStreetMap](http://www.openstreetmap.org)
We assume you have downloaded the area of your interest as a plain OSM XML file. Other formats are currently not supported.

In a first step, you have to write this data into a database. This is done using the script "osm2db".

## Importing [OpenStreetMap](http://www.openstreetmap.org) into the database
The osm2db tool gets two parameter on the command line:
* The definition of the database and the access to it that shall be used to store the data
* The OSM XML file to get the data from

Consequently, the call is:
```osm2db <HOST>;<DB>;<SCHEMA>.<PREFIX>;<USER>;<PASSWD> <FILE>```

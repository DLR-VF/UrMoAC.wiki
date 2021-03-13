# Task
Computing the access to the next public transport halt within a region is a very common use case for UrMoAC. Within this tutorial, a basic usage of the tool for this purpose is described and discussed. This tutorial shows as well how to apply a spatial aggregation of the results.

# Prerequisites
For the first, you will need:
* tools and applications: UrMoAC, [Java](https://java.com/), [Python](https://www.python.org/), [PostgreSQL](https://www.postgresql.org/) with [PostGIS](https://postgis.net/) extensions
* data: the sources (buildings) and destinations (public transport halts) and the road network

# Basic Computation
## Step 1: get the data
Download an area you are interested in from [OpenStreetMap](http://www.openstreetmap.org). We will use a representation of the city of Berlin for our examples. This data already contains buildings, public transport halts, and a road network. Please note that the quality of [OpenStreetMap](http://www.openstreetmap.org) differs between regions. For Germany, the data is quite complete and up-to-date.

As said, we will use the city of Berlin as an example. We use a data set available on [Geofabrik](https://download.geofabrik.de/). the one we used was generated on the 10<sup>th</sup> of March 2021. It looks like this:

[[https://github.com/DLR-VF/UrMoAC/blob/master/images/scr_berlin.png|alt=berlin]]
Fig. 1: The used Berlin data set (see the external article about [Generating scalable maps with OSM and SUMO](http://www.krajzewicz.de/blog/sumo-scalable-osm-maps.php) for more information)

## Step 2: import the data into a database
### Step 2.1: import OSM data
UrMoAC comes with a Python help script for importing [OpenStreetMap](http://www.openstreetmap.org) data into a database. My call for importing the downloaded and extracted OSM-file into my local database is as following:

```...\tools>python osm2db.py localhost;urmoac_tests;berlin.osm20181028;postgres;<PASSWD> E:\data\OpenStreetMap\berlin201810280052.osm```

Please note that you need the PostGis extensions to be installed. If not, use:

```CREATE EXTENSION postgis;```

As described in the section about [import scripts](ImportScripts), osmdb get the definition of the database to generate as the first, and about the file to parse as the second parameter. The format of the first (see [import scripts](ImportScripts) ) is &lt;HOST&gt;;&lt;DB&gt;;&lt;SCHEMA&gt;.&lt;PREFIX&gt;;&lt;USER&gt;;&lt;PASSWD&gt;.

The tool builds the tables as given in [import scripts](ImportScripts) and report about inserting nodes, ways, and relations. It takes some time, for Berlin, with 7.5Mio nodes, 1.2Mio ways, and 20k relations, my computer needed about 25 minutes.

### Step 2.2: prepare the road network
As described in [import scripts](ImportScripts), you may use the [osmdb_buildWays.py](https://github.com/DLR-VF/UrMoAC/blob/master/tools/osmdb_buildWays.py) script to build your road network from a previously imported OSM data. In our case, the call is: 

```...\tools>python osmdb_buildWays.py localhost;urmoac_tests;berlin.osm20181028;postgres;<PASSWD>```

You may note that the tool reports about unknown highway or railway tags. Usually, these are yet unbuilt or even erased roads. For importing the road network of Berlin (about 1Mio edges), the tool needed about six minutes.

### Step 2.3: prepare the buildings (sources)
Use the tool [osmdb_buildStructures.py](https://github.com/DLR-VF/UrMoAC/blob/master/tools/osmdb_buildStructures.py) (see [import scripts](ImportScripts) ) to import buildings by calling:

```...\tools>python osmdb_buildStructures.py localhost;urmoac_tests;berlin.osm20181028;postgres;<PASSWD> structure_defs/defs_buildings.txt localhost;urmoac_tests;berlin.osm20181028_buildings;postgres;<PASSWD>```

You will obtain a table named "osm20181028_buildings" that includes the buildings.

### Step 2.4: prepare the destinations (public transport halts)
Again, you may use [osmdb_buildStructures.py](https://github.com/DLR-VF/UrMoAC/blob/master/tools/osmdb_buildStructures.py) (see [import scripts](ImportScripts) ) to import public transport halts. The call is:

```...\tools>python osmdb_buildStructures.py localhost;urmoac_tests;berlin.osm20181028;postgres;<PASSWD> structure_defs/def_pt_halts.txt localhost;urmoac_tests;berlin.osm20181028_pthalts;postgres;<PASSWD>```

You will obtain a table named "osm20181028_pthalts" that includes the public transport halts.

## Step 3: compute the accessibility
After having imported our data, we can simply run UrMoAC for computing the access to the next public transport halt.
!!!

## Step 4: display the results
!!!

## Discussion
Ok, we can show the accessibilities, but the map representation showing single buildings can be only badly investigated. What would be nice is an aggregation of areas. We'll do this in the next step.

# Aggregating the results



Below, you may find an explanation about how to use UrMoAC.

## Outline

* UrMoAC is run on the [command line](https://en.wikipedia.org/wiki/Command-line_interface). This means, on Windows, you have to open cmd.exe. You should know how to open a terminal if you are working on Linux.
* UrMoAC is written in [Java](https://java.com/). You need at least a [Java](https://java.com/) interpreter (JRE - Java Runtime Environment) to run it.
* Some of the supporting [import scripts](ImportScripts) are written in [Python](https://www.python.org/). You need [Python](https://www.python.org/) in version 3 to run them.
* The tool reads data from files or a [PostGIS](https://postgis.net/)-enabled SQL-database. We usually use [PostgreSQL](https://www.postgresql.org/) with [PostGIS](https://postgis.net/) extensions.
* The tool requires at least the following information: 
  a) a list of (at least one) origin, read from a database, 
  b) a list of (at least one) destination, read from a database, 
  c) a road network, read from a database, 
  d) the mode of transport to use, defined on the command line, 
  e) the routing time, defined on the command line, 
  f) the map projection, defined on the command line.
* There are other [options](Options) that control the behaviour.
* Of course, the tool assumes specific [input data formats](InputDataFormats) for defining sources, destinations, the road network, and, if used, the public transport network. There are some [import tools](ImportTools), e.g. for importing OpenStreetMap networks or importing GTFS public transport definitions.
* You may as well find some [visualisation tools](VisualisationTools) that help you in generating views of the generated data.

## Tutorials
You may find some tutorials

* [Computing the accessibility to the next public transport halt](TutorialNextPTHalt)
* [Using QGIS to visualise UrMoAC results](TutorialQGISVisualisation)




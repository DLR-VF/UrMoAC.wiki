UrMoAC is run on the [command line](https://en.wikipedia.org/wiki/Command-line_interface). Below, You may find an explanation about how to use it.

# Prerequisites
Currently, the tool reads data from a [PostGIS](https://postgis.net/)-enabled SQL-database. We usually use [PostgreSQL](https://www.postgresql.org/) with [PostGIS](https://postgis.net/) extensions.

# Basic usage
The tool requires at least the following information:
* a list of (at least one) origin, read from a database
* a list of (at least one) destination, read from a database
* a road network, read from a database
* the mode of transport to use, defined on the command line
* the routing time, defined on the command line
* the projection, defined on the command line



## master
* [issue #25](https://github.com/DLR-VF/UrMoAC/issues/25) solved: source weights are not used when no aggregation area is given
* initial file support (all but GTFS)
  * **Attention! to load data from the database, you now have to add "db;" at the begin of the database definition**
* improved (faster) subnets removal
* output
  * [issue #14](https://github.com/DLR-VF/UrMoAC/issues/14) solved: mapping is sorted by edges, then by objects
* added od-connections option which allows to specifiy a table with explicit origin/destination-tuples to route between
* 22.04.2021: reorganised tools, tools are sorted by source type (osm, gtfs, sumo)
* [issue #1](https://github.com/DLR-VF/UrMoAC/issues/1) solved: the tool reports when an edge with a velocity or a length of 0 is loaded, as well when an edge id is used more than once


## 0.4
* added static documentation
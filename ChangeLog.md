# Change Log

## master
### Channels and links
* added [discussions](https://github.com/DLR-VF/UrMoAC/discussions) about the project


### New Features
* initial file support (all but GTFS)
  * **Attention! option --from-filter was renamed to --from.filter**
  * **Attention! option --to-filter was renamed to --to.filter**
* added --od-connections option which allows to specifiy a table with explicit origin/destination-tuples to route between
* [issue #17](https://github.com/DLR-VF/UrMoAC/issues/17) added the possibility to save current command line options to a configuration file, to read configuration file
* added the possibility to save an options template
* [issue #20](https://github.com/DLR-VF/UrMoAC/issues/20) added a custom mode
* [issue #28](https://github.com/DLR-VF/UrMoAC/issues/28) the precision of floating point values in output can be changed using the --precision <INT> option (default: 2)
* [issue #38](https://github.com/DLR-VF/UrMoAC/issues/38) mapping of objects to edges is now multithreaded (controlled by the --threads option)

### Debugging and Improvements
* We had a degradation between August 2021 and February 2022 that made public transport routing impossible; it's patched
* We had a degradation between August 2021 and February 2022 that reinserted user password into db comments; it's patched, and comments are only generated when **--comment** is set
* [issue #25](https://github.com/DLR-VF/UrMoAC/issues/25) solved: source weights are not used when no aggregation area is given
* improved (faster) subnets removal
* output
    * [issue #14](https://github.com/DLR-VF/UrMoAC/issues/14) solved: mapping is sorted by edges, then by objects
* improved mapping of objects to the network; it seems like we've had a glitch which allocated some locations (<1 % in urban areas) to the wrong edge

### Tools
* reorganised tools, tools are sorted by source type (osm, gtfs, sumo)
* [issue #1](https://github.com/DLR-VF/UrMoAC/issues/1) solved: the tool reports when an edge with a velocity or a length of 0 is loaded, as well when an edge id is used more than once
* [issue #3](https://github.com/DLR-VF/UrMoAC/issues/31) solved: **the outputs do not include the access/egress distaces and traveltimes from/to the buildings to/from the road; we assume that this makes the outputs more standard compliant; the access/egress distances are still a part of the [https://github.com/DLR-VF/UrMoAC/wiki/OutputFormats](nm-ext-output)**
* [issue #6](https://github.com/DLR-VF/UrMoAC/issues/6) solved: **Moved to Python 3.x**


## 0.4
* added static documentation
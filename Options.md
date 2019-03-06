Below, you may find the command line options the tool uses, sorted by their scope.

Please note that some options may be defined using an abbreviation; non-abbreviated option names start with '--`'; abbreviated option names are only one character long and start with '-'.

# Input Options
## Basic Definitions
| Option  | Default | Explanation |
| ---- | ---- | ---- |
| --from _&lt;OBJECT_SOURCE&gt;_<br>-f _&lt;OBJECT_SOURCE&gt;_ | N/A (mandatory) | Defines the source of origins |
| --to _&lt;OBJECT_SOURCE&gt;_<br>-t _&lt;OBJECT_SOURCE&gt;_ | N/A (mandatory) | Defines the source of destinations |
| --net _&lt;NET_TABLE&gt;_<br>-n _&lt;NET_TABLE&gt;_ | N/A (mandatory) | Defines the road network to load |
| --from-agg _&lt;OBJECT_SOURCE&gt;_ | N/A (optional) | Defines the source of origin aggregation areas |
| --to-agg _&lt;OBJECT_SOURCE&gt;_ | N/A (optional) | Defines the source of destination aggregation areas |
| --pt _&lt;GTFS_TABLES_PREFIX&gt;_ | N/A (optional) | Defines the GTFS-based public transport representation |
| --time _&lt;TIMES&gt;_ | N/A (!!!) | Defines the begin time of routing |
## Fields Adaptation
| Option  | Default | Explanation |
| ---- | ---- | ---- |
| !!! | N/A (optional) | !!! |
| !!! | N/A (optional) | !!! |
## Filtering Origins and Destinations
| Option  | Default | Explanation |
| ---- | ---- | ---- |
| --from-filter _&lt;FILTER&gt;_<br>-F _&lt;FILTER&gt;_ | N/A (optional) | Defines which origins shall be loaded |
| --to-filter _&lt;FILTER&gt;_<br>-T _&lt;FILTER&gt;_ | N/A (optional) | Defines which destinations shall be loaded |

# Routing Options
| Option  | Default | Explanation |
| ---- | ---- | ---- |
| --mode _[!!!]_ | N/A (mandatory) | !!! |
| --max-number _&lt;INTEGER&gt;_ | N/A (optional) | !!! |
| --max-distance _&lt;DOUBLE&gt;_ | N/A (optional) | !!! |
| --max-tt _&lt;DOUBLE&gt;_ | N/A (optional) | !!! |
| --max-variable-sum _&lt;DOUBLE&gt;_ | N/A (optional) | !!! |
| --shortest | N/A (optional) | !!! |

# Reporting Options
| Option  | Default | Explanation |
| ---- | ---- | ---- |
| --verbose<br>-v | N/A (optional) | !!! |
| --help<br>-? | N/A (optional) | !!! |





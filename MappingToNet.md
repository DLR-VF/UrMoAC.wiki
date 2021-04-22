# Mapping objects to the network
## Subtask description
UrMoAC routes between distinct sources and destinations. Most often, sources and destinations are buildings. They are allocated at roads, with some distances to these. For routing over the road network, we have to determine at which road a building / structure is allocated. This is what we understand as "mapping objects to the network".

## Issues and solutions
### Allocating along bidirectional roads

### Speed-ups and issues
Of course, we try to get the tool as fast as possible. Thereby, given an object to map, we do not compute the distance to all edges to the network but use an R-Tree to get the nearest edges. The R-Tree implementation we use (!!!) needs a range to search within. As we do not know the range a prior, we start with 10 meters and double it as long as no "nearest" (see below) edge has been found. Fine so far.

Here, the issue occured that, given a searching distance, the R-Tree does not search within a circle, but rather in a box.
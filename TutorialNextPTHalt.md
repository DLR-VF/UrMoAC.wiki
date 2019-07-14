# Task
Computing the access to the next public transport halt within a region is a very common use case for UrMoAC. Within this tutorial, a basic usage of the tool for this purpose is described and discussed. This tutorial shows as well how to apply a spatial aggregation of the results.

# Prerequisites
For the first, you will need:
* tools and applications: UrMoAC, Java, Python
* data: the sources (buildings) and destinations (public transport halts) and the road network

# Basic Computation
## Step 1: get the data
Download an area you are interested in from [OpenStreetMap](http://www.openstreetmap.org). We will use a representation of the city of Berlin for our examples. This data already contains buildings, public transport halts, and a road network. Please note that the quality of [OpenStreetMap](http://www.openstreetmap.org) differs between regions. For Germany, the data is quite complete and up-to-date.

## Step 2: import the data into a database
UrMoAC comes with a Python help script for importing [OpenStreetMap](http://www.openstreetmap.org) data into a database.
!!!

## Step 3: compute the accessibility
After having imported our data, we can simply run UrMoAC for computing the access to the next public transport halt.
!!!

## Step 4: display the results
!!!

## Discussion
Ok, we can show the accessibilities, but the map representation showing single buildings can be only badly investigated. What would be nice is an aggregation of areas. We'll do this in the next step.

# Aggregating the results



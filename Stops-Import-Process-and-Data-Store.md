# Stop Import Process and Data Store

In order to correctly display transit arrivals, we need to understand which transit lines serve which stops. This data is used by both the configuration tool, to allow selection of stops and lines, and by the display application itself, to understand which lines are available at a stop and to display information like the name of the stop.

Currently we support stop data for two agencies, TriMet and the PCC Shuttle. The PCC data is manually maintained (hand edited JSON). The TriMet data is updated daily from GTFS data sources published by TriMet. There are a number of consistency checks in the process (currently a Perl script run as a cron job). If any checks fail, the process stops. The general philosophy is that it's better to have slightly dated information rather then invalid information.

Since TriMet publishes changes much less frequently than daily, there was no imperative to retry more frequently than daily.

Since individual display configurations can potentially reference a stop that is no longer serviced, we do not delete stops. Instead we simply store data for the stop that indicates that no lines service the stop.

Currently the stop data store is in CouchDB, with a copy of the data written out to a file system with each update, so we have redundant points from which to retrieve the data. We would like to replace CouchDB with another database. Optimally, a replacement would support bounding box geoqueries since the configuration tool needs to load all stops for a given map view.
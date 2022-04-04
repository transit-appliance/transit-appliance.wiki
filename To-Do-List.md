# To Do List

* Move to https everywhere?
   * This will need to include a strategy for maintaining some legacy devices which do not have TLS (or do not have TLS 1.2/1.3 support) on http
   * TLS upgrades will in general be a challenge, as upgrades under our current design would require replacement of SD cards on-site
   * [IN PROGRESS] All our applications have been updated to run under https and version 5.1.x of our Raspberry Pi stack now supports https everywhere. However, 5.1.x will not run on the original Raspberry Pi B model, and we still have about 10 of those running that will need to be replaced with new hardware. We'll also need to provide new microSD cards for dozens of units running old Pi software.
* [DONE! now in Firebase] Move stops database out of CouchDB
   * To support the configuration management tool, we need to support a bounding box geoquery
* Move configuration management application out of CouchApp to something more broadly supported
   * Needs to include a user management component
   * [DONE!] configuration management is now running in Firebase using Google user authentication
* Replace weather API. Currently we use the Dark Sky API, which is no longer accepting new API key requests, and which we expect will eventually be deprecated. We'd like to find an alternative that can be long-lived.
* Update health heartbeat tools to use an appropriate time series data store, perhaps something like InfluxDB
* Add some kind of display of availability of eScooters, perhaps on a map?
* Investigate wireless data for locations that do not have access to a local network
* Investigate better/more modern display designs/frameworks
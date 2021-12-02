# To Do List

* Move to https everywhere?
   * This will need to include a strategy for maintaining some legacy devices which do not have TLS (or do not have TLS 1.2/1.3 support) on http
   * TLS upgrades will in general be a challenge, as upgrades under our current design would require replacement of SD cards on-site
* [DONE! now in Firebase] Move stops database out of CouchDB
   * To support the configuration management tool, we need to support a bounding box geoquery
* Move configuration management application out of CouchApp to something more broadly supported
   * Needs to include a user management component
   * Ideally would support a nested configuration to support the multi-page displays (manually managed today)
* Replace weather API. Currently we use the Dark Sky API, which is no longer accepting new API key requests, and which we expect will eventually be deprecated. We'd like to find an alternative that can be long-lived.
* Update health heartbeat tools to use an appropriate time series data store, perhaps something like InfluxDB
* Add some kind of display of availability of eScooters, perhaps on a map?
* Investigate wireless data for locations that do not have access to a local network
* Investigate better/more modern display designs/frameworks
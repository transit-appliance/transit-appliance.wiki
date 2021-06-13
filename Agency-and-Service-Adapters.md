# Agency and Service Adapters

The generic [[Arrivals Queue Manager]] makes periodic calls to get arrivals information. These calls are passed through a two-level architecture, first to an Agency Adapter, which determines which service adapter to pass to (based on logic specific to that agency) since some agencies may have more than one arrivals service (for example, in the past TriMet had its own arrivals service for buses and MAX, but it was necessary to call NextBus to get Streetcar arrivals at the same stops).

The responsibility of the Service Adapters is to fetch the arrivals for a set of stop/line combinations and return them in the standardized format used by the [[Arrivals Queue Manager]].
The Agencies data store tracks key information about the transit agencies whose stops we provide services for.

The key piece of information is mapping to what web services are used for a given agency (there may be multiples). This tells us what service adapter(s) to load.

There are currently two replicated copies of the agency store, one in CouchDB and the other in an S3 bucket. There is no maintenance tool, the JSON data is hand edited.

Currently we only support two agencies: TriMet and the PCC Shuttle service. Given the very slow rate of change for this data, a reasonable optimization might be to hard code this data structure into the agencies JavaScript module.

Update 5/18/21 - The TriMet and PCC agency definitions have been pre-cached in the JavaScript module so they do not require a network access.
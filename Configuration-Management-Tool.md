# Configuration Management Tool

The core purpose of the tool is to specify what transit lines (at which stops) to display. The tool is deployed as a CouchApp, which includes a user management table. It currently runs on the Cloudant implementation of CouchDB on the IBM Cloud (freemium tier). Mapping is handled with Google Maps.

The tool uses an accordion UI, with the following pages:

* List of appliance configurations 'owned' by this user
* Registration page with key configuration identifiers
   * MAC Address or other unique identifier
   * Street address
   * Nickname (human readable name)
   * Time Zone (all configurations are currently in Pacific Time)
![registration page](https://github.com/transit-appliance/transit-appliance/blob/main/registration.png?raw=true)
* Transit Stops and Lines
![Editing stops and lines](https://github.com/transit-appliance/transit-appliance/blob/main/stops.png?raw=true)
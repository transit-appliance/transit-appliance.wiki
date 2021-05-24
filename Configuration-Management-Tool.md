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

  This page is a Google Maps application which allows selection of transit stops to include in the display. Once a stop is selected you have the option of restricting which lines at that stop are includes. A parallel list of the selected lines is also presented, including an indication of which direction service is in (there's no way to tell what the direction is, but this at least let's you see if you have two stops with service in the same direction).

![Editing stops and lines](https://github.com/transit-appliance/transit-appliance/blob/main/stops.png?raw=true)

* Application selection

  Make the choice of which display application to use. There are typically two choices per application, one for the development tier and one for the production tier

* Choose Display Options

  Provides application-specific options to customize the display

* Try the Configuration

  Displays a URL that will launch the configuration in a new window
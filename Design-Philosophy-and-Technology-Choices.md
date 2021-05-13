# Design Philosophy and Technology Choices

A major goal of the project was to keep unit cost low so cost would not be a consideration blocking widespread deployment of displays. At the same time since the project is volunteer-driven one, reliability is paramount. There is no resource to address any significant frequency of maintenance issues. This combination led to the following design principles:

* Use low-cost hardware - Raspberry Pi Processors and commodity LED TVs as displays
* Rely on donated, free or very low-cost cloud resources (run on freemium level where possible)
* Rely on service provider (e.g., transit agency) web services wherever possible
* Design in redundancy at every level so an individual provider outage does not create a single point of failure
* Design for auto-recovery from interruptions of service like power outages or Internet outages

The display application technology is JavaScript with selected libraries (including jQuery). The supporting web services and data structures are almost entirely JSON (over HTTP/REST).

The major 'back end' system is the configuration management application, which allows configuration of which transit lines at which stops will show on a given screen. This system was built in CouchApp, the application layer for the CouchDB database. CouchApp is no longer a popular tool and one project goal is to migrate to a more modern and mainstream tool for configuration management.

There are two major data stores in the project, a list of transit stops (derived and updated daily from agency data) and the store of screen configurations (stored by the MAC address of the processor for that screen). Both are in CouchDB. A near-term project is to move the stops database to another technology.

The Raspberry Pi processors are configured as a web kiosk by use of a script that launches the Chromium browser at startup, passing the MAC address of the device to a JavaScript bootloader script that queries a set of redundant configuration data stores to determine an application URL to load.

To preserve SD card life, the Raspberry Pi filesystem is configured read-only. This was done in earlier versions of the Raspbian OS (based on Debian Wheezy and Jessie) with a series of customizations. In the latest Raspberry Pi OS (Debian Buster), this is done with the Overlay filesystem.
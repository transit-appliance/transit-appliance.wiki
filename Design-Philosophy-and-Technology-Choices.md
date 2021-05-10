# Design Philosophy and Technology Choices

A major goal of the project was to keep unit cost low so cost would not be a consideration blocking widespread deployment of displays. At the same time since the project is volunteer-driven one, reliability is paramount. There is no resource to address any significant frequency of maintenance issues. This combination led to the following design principles:

* Use low-cost hardware - Raspberry Pi Processors and commodity LED TVs as displays
* Rely on donated, free or very low-cost cloud resources (run on freemium level where possible)
* Rely on service provider (e.g., transit agency) web services wherever possible
* Design in redundancy at every level so an individual provider outage does not create a single point of failure
* Design for auto-recovery from interruptions of service like power outages or Internet outages
# Health Reporting and Remote or Recovery Restart

The [[Arrivals Queue Manager]] sends a heartbeat signal at the start of the application and again periodically. Currently a server-side application stores these in a file system for analysis and reporting. The heartbeat report also contains metadata, including the type of processor, application identifier, version information for the application and Arrivals Queue Manager as well as window dimensions for the application.

A similar heartbeat is sent by an operating system cron job, so we have reporting of health at multiple levels.

The call to the server returns a boolean response, weather or not to reboot the application or processor. This can be triggered in two ways:

* A flag is manually set from the operational [[Dashboard Application]]
* The heartbeat data is queried and if the application has not reported in the last two hours a restart is requested
# Error Reporting

We use the tracekit.js library to trap JavaScript errors. We are currently flowing that data to Bugsnag via its REST API for storage and reporting. At some point it will probably make sense to use Bugsnag's capture library instead of tracekit.

Most errors result from failures in service providers' web services, e.g., TriMet's arrivals service does not return a result because of issues at the server or due to network connectivity failures.
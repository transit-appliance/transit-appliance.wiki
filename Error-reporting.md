# Error Reporting

We use the tracekit.js library to trap JavaScript errors. We are currently flowing that data to Bugsnag via its REST API for storage and reporting. At some point it will probably make sense to use Bugsnag's capture library instead of tracekit.
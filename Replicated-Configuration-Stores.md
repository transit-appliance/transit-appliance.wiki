# Replicated Configuration Stores

The JavaScript bootloader will check up to four configuration repositories repository1.transitappliance.com through repository4.transitappliance.com.

These repositories are intentionally implemented in different technologies with different hosts to ensure the likelihood that any failures will be uncorrelated. Repository1 is the CouchDB store into which the initial configuration changes are stored. Storage transactions generate a flag that tells a batch process to periodically replicate to the redundant stores, which currently include a mySQL database and an AWS S3 bucket.
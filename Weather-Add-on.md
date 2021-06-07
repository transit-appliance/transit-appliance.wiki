# Weather Add on

We provide the option to show current temperature and a one-hour forecast along with the transit arrivals. The intent is to allow someone starting a trip to consider what kind of outerwear or perhaps and umbrella they might want to bring on their trip.

We currently use the Dark Sky API to provide this. Dark Sky has been purchased by Apple and is no longer accepting API key requests. We anticipate that they API will eventually be deprecated and we hope to replay this with another API.

The general strategy has been to stay under the freemium cap for the weather API. Generally this requires that each display have its own API key. We ask the host location to sign up for a key and provide it to us. Each key generally requires a unique email address.
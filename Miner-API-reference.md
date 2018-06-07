Miner now contains simple api. Upon start, it will listen on `localhost:42000`, port can be modified in configuration file . This base url will be used for future web client bundled with miner. JSON-REST API can be found at path `/api/v0`.

Currently, this api only provides 2 calls:

`GET /api/v0/hashrates` - Returns last reported hashrates for each (device,coin) pair.

`GET /api/v0/platforms` - Returns all OpenCL platforms, and their devices available to the miner.

This version of the API should be considered extremely unstable, as it will change in future.
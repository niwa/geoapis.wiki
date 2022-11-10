# Required Software
See the `environment.yml` root for a list of package dependencies.

# Required Credentials
Some of the source locations from which `geoapis` supports pulling data from require API keys. You will need to create your own API key before you will be able to pull data from that source using `geoapis` and before you can run the `geoapis` tests locally. In each case you will need to create a login then create an API. Links for each data source requiring an API key are below.

You will need various API keys to pull data from various sources and to run tests associated with those sources. 

This will need to be a `manual` API key with all scope options selected if you are downloading **raster data**. All scope options may not be required but I haven't worked out which ones are required so have just selected all.

* LINZ - [LINZ login](https://data.linz.govt.nz/). Navigate to [LINZ API](https://data.linz.govt.nz/my/api/) to create an API once you have created your login.
* LRIS - [Koordinates login](https://id.koordinates.com/login/). Navigate to [LRIS API](https://lris.scinfo.org.nz/my/api/) to create an API once you have created your login.
* Stats NZ - [Koordinates login](https://id.koordinates.com/login/). Navigate to [Stats NZ API](https://datafinder.stats.govt.nz/my/api/) to create an API once you have created your login.
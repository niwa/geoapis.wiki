Welcome to the geoapis wiki!

# Introduction
**_geoapis_** is a Python package for simply downloading publicly available web-hosted geo-spatial data. 

It currently supports downloading LiDAR data from [OpenTopography](https://opentopography.org/), and vector and raster data from the [LINZ](https://data.linz.govt.nz/), [LRIS](https://lris.scinfo.org.nz/data/) and [Stats NZ](https://datafinder.stats.govt.nz/) Data Portals. 

The `lidar` module takes care of downloading LiDAR datasets from a source (i.e. OpenTopography) either within a search polygon, by name, or both. All tiles to be downloaded (either in the search region, the named dataset or both) are downloaded to the specified cache_path. 

The `vector` module takes care of downloading vector datasets from a source (i.e. LDS, LRIS Portal, or Stats NZ datafinder). The vector layer to be downloaded must be specified. A polygon can also be specified if the user is only interested in the vector layer features overlapping that polygon.

More information about using the `lidar`, `raster` and `vector` modules can be found at the wiki page [Basic Usage](https://github.com/niwa/geoapis/wiki/Basic-Usage).

# Wiki pages
* [Package Requirements](https://github.com/niwa/geoapis/wiki/Package-Requirements)
* [Package Install Instructions](https://github.com/niwa/geoapis/wiki/Package-Install-Instructions)
* [Basic Usage](https://github.com/niwa/geoapis/wiki/Basic-Usage)
* [API documentation](https://niwa.github.io/geoapis/)
* [Testing](https://github.com/niwa/geoapis/wiki/Testing)
* [Updating the Published Package](https://github.com/niwa/geoapis/wiki/Updating-the-Published-Package)

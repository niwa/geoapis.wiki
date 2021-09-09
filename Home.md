Welcome to the geoapis wiki!

# Introduction
**_geoapis_** is a Python package for simply downloading publicly available web-hosted geo-spatial data. 

It currently supports downloading LiDAR data from [OpenTopography](https://opentopography.org/), and vector data from the [LINZ](https://data.linz.govt.nz/), [LRIS](https://lris.scinfo.org.nz/data/) and [Stats NZ](https://datafinder.stats.govt.nz/) Data Portals. 

The `lidar` modules takes care of downloading LiDAR datasets from a source (i.e. OpenTopography) within a polygon. Specifically, it will locate all datasets within that polygon, and then download all tiles from each dataset that overlap the polygon region. 

The `vector` module takes care of downloading vector datasets from a source (i.e. LDS, LRIS Portal, or Stats NZ datafinder). The vector layer to be downloaded must be specified. A polygon can also be specified if the user is only interested in the vector layer features overlapping that polygon.

Information about using the `lidar` and `vector` modules of `geoapis` can be found at the wiki page [Basic Usage](https://github.com/niwa/geoapis/wiki/Basic-Usage).

# Wiki pages
* [Package Requirements](https://github.com/niwa/geoapis/wiki/Package-Requirements)
* [Package Install Instructions](https://github.com/niwa/geoapis/wiki/Package-Install-Instructions)
* [Basic Usage](https://github.com/niwa/geoapis/wiki/Basic-Usage)
* [Testing](https://github.com/niwa/geoapis/wiki/Testing)

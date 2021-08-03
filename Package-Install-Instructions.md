# Import using pip install git+
You can use this package by using pip to install the package and dependencies. The following commands show how to do this in a conda terminal using the `environment.yml` in the repository root.
```
conda env create -f environment_[windows|linux].yml
conda activate geofabrics
pip install git+https://github.com/rosepearson/GeoFabrics
```

# Check out the repository
Alternatively, you can checkout the repository and run from source.

1. Checkout the repository
2. Set up a virtual environment (i.e. conda) using the `environment.yml` in the repository root to run from
3. Ensure the required credentials are setup. See [Package Requirements](https://github.com/niwa/geoapis/wiki/Package-Requirements) for instructions.
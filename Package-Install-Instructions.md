# Import using pip install git+
You can use this package by using pip to install the package and dependencies. The following commands show how to do this in a conda terminal using the `environment.yml` in the repository root.

`conda env create -f environment.yml `

Equally within any existing environment - as long as it has the required packages you can run `pip install git+https://github.com/niwa/geoapis` to install the latest `main` version of geoapis.

# Check out the repository
Alternatively, you can checkout the repository and run from source.

1. Checkout the repository
2. Set up a virtual environment (i.e. conda) using the `environment.yml` in the repository root to run from
3. Ensure the required credentials are setup. See [Package Requirements](https://github.com/niwa/geoapis/wiki/Package-Requirements) for instructions.
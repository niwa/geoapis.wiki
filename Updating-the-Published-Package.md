`geoapis` is distributed on [PyPI](https://pypi.org/project/geoapis/) and [conda-forge](https://anaconda.org/conda-forge/geoapis). This page details how to update the published packages.

# PyPI
1. Create a conda environment to build for uploading wheels
```
conda create -n pypi python=3.9 pip
conda activate pypi
python -m pip install build twine
```
2. Create wheels (in the `geoapis` root folder)
```
python -m build
twine check dist/*
```
   * It can be a good idea to unzip and check the contents are as expected
3. Upload to PyPI test
```
twine upload -r testpypi dist/*
```
   a. Username and password from Chrome settings passwords
   b. View at the listed URL
4. Optional - try install from PyPI test - will likely give a Geopandas error
```
python -m pip install -i https://test.pypi.org/simple package-name
```
5. Upload  to PyPI
```
twine upload dist/*`
```
   a. Username and password from Chrome settings passwords
   b. View at the listed URL

These instructions are based off the [tutorial](https://realpython.com/pypi-publish-python-package/#publish-your-package-to-pypi)

# conda-forge
There is already a conda-forge feedstock for geoapis at [conda-forge/geoapis-feedstock](https://github.com/conda-forge/geoapis-feedstock)

Weather Warning Verification

This repository contains a Python workflow for evaluating short-term weather warnings using weather radar reflectivity data.

The methodology:

Reads warning polygons from an input dataset.
Identifies candidate weather radars based on geographic proximity.
Retrieves radar observations during the warning validity period.
Grids radar volumes using Py-ART.
Computes vertical maximum reflectivity within a specified altitude layer.
Estimates the fraction of the warning area affected by significant radar echoes.

The project was developed as part of operational meteorological verification work and focuses on objective, reproducible assessment of warning coverage.

Technologies: Python, NumPy, Pandas, Shapely, Py-ART, NetCDF.

Radar datasets and operational data sources are not included in this repository.

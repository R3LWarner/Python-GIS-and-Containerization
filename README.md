# Python GIS and Containerization

**Student:** Rebecca Warner  
**Course:** GIST 604B – Open Source GIS  
**Module:** Module 3 - Python GIS and Containerization  
**University of Arizona**  

## Project Description
This project focused on developing Python-based workflows for geospatial data processing and analysis using pandas, GeoPandas, and Rasterio. Through a series of guided Jupyter notebooks and Python programming exercises, I worked with tabular, vector, and raster datasets, implementing reusable functions, validating code with automated tests, and completing a remote sensing analysis workflow. The project also introduced reproducible development practices using GitHub Codespaces, Docker, and containerized Python environments.

## Tools and Technologies
- Python
- pandas
- GeoPandas
- Rasterio
- Jupyter Notebooks
- pytest
- STAC Catalogs
- Cloud-Optimized GeoTIFFs (COGs)
- Docker / Dev COntainers

## What I Did
- Tabular Data Analysis (pandas): Developed Python functions to load and explore GIS-related CSV datasets, filter environmental data, calculate weather station statistics, and join tabular datasets. Implemented functions in src/pandas_basics.py and validated them using pytest.

- Vector Spatial Analysis (GeoPandas): Worked with GeoJSON vector datasets to explore spatial properties, inspect geometry types and coordinate reference systems, transform spatial data, and perform geometry operations such as buffers, centroids, and area calculations.

- Spatial Relationships and Analysis (GeoPandas): Evaluated spatial relationships between geographic features, performed spatial joins, and completed overlay analysis and visualization. Implemented reusable functions in src/geopandas_basics.py and validated them with automated tests.

- Raster Processing and Remote Sensing (Rasterio): Completed a remote sensing workflow involving satellite imagery discovery through STAC catalogs, reading Cloud-Optimized GeoTIFFs, performing windowed raster reads, calculating the Normalized Difference Vegetation Index (NDVI), masking raster data with vector geometries, and building and visualizing a time series.

- Reproducible Development and Testing: Configured and worked within a containerized Python development environment using GitHub Codespaces and Docker. Used Git and GitHub for version control, maintained assignment progress through incremental commits, and ran automated tests using pytest.

## How to View / Run
- Browse the notebooks/ directory in the repository.

- Open the notebooks (.ipynb files) to review the Python code, explanations, data exploration, and analysis workflows.

- Navigate to the src/ directory to explore the reusable Python functions developed for the pandas and GeoPandas assignments.

- Browse the tests/ directory to review the automated tests used to validate the Python implementations.

## Repository Structure

    .
    ├── README.md
    ├── .devcontainer
    │   ├── devcontainer.json
    │   ├── Dockerfile
    ├── data/
    │   ├── neighborhood_samples.geojson
    │   ├── temperature_readings.csv
    │   └── weather_stations.csv
    ├── notebooks/
    │   ├── pandas/
    │   ├── geopandas/
    │   └── rasterio/
    ├── src/
    │   ├── pandas_basics.py
    │   ├── geopandas_basics.py
    │   └── download_real_data.py
    ├── tests/
    │   ├── test_pandas_basics.py
    │   └── test_geopandas_basics.py
    ├── pyproject.toml
    └── uv.lock

## Notes

- Notebooks are for exploration and learning.
- Final implementations are in `src/`.
- Tests validate pandas and GeoPandas functionality.
- Rasterio work is completed entirely in the notebook.

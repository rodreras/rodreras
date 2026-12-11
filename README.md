# Rodrigo Brust Santos

I’m a geospatial data engineer with a background in geology and remote sensing. I build pipelines for satellite imagery, LiDAR, and environmental data. At Enline Energy, I lead technical development for vegetation management and cut a LiDAR and raster processing workflow from two days to three hours. At CEiiA, I automated satellite image calibration and geolocation.

[LinkedIn](https://www.linkedin.com/in/rodrigobrust/) · [Portfolio](https://rodreras.github.io/) · [Medium](https://rodreras.medium.com)

## What I work with

- **Data engineering** — Python and SQL for ETL, Airflow and Docker for orchestration and deployment, and Dask and PyArrow for batch processing.
- **Earth observation** — LiDAR, multispectral imagery, and Sentinel-1 radar. I process rasters with GDAL, Rasterio, and xarray, and use GeoPandas and QGIS for vector analysis and mapping.
- **Spatial databases and cloud publishing** — DuckDB Spatial and PostGIS for spatial queries, STAC for cataloging, GeoParquet for analysis, and PMTiles and MapLibre for web maps. I publish geospatial datasets on Google Cloud Storage.

## Projects and libraries

- **FIRMS AI** — A command-line prototype for asking questions about South American active-fire detections. Maritaca selects a Python tool, and DuckDB Spatial queries the published GeoParquet files to calculate counts, trends, and rankings. [firms-ai](https://github.com/rodreras/firms-ai)
- **FIRMS South America pipeline** — Publishes NASA MODIS and VIIRS detections as annual GeoParquet files, with H3 summaries, PMTiles, and a public STAC catalog on Google Cloud Storage. [firms-pipeline](https://github.com/rodreras/firms-pipeline)
- **rockbands** — A Python library for calculating mineral exploration band ratios and RGB composites from ASTER, Landsat, and Sentinel-2 imagery. [rockbands](https://github.com/rodreras/rockbands)
- **Awesome Mining Band Ratio** — A reference for published band ratios and mineral spectral signatures used in remote sensing for mineral exploration. [awesome-mining-band-ratio](https://github.com/rodreras/awesome-mining-band-ratio)
- **Protected Areas ETL** — An Airflow pipeline that turns Sentinel-1 radar observations into time series for monitoring deforestation risk in Brazilian Indigenous territories. It reads imagery from Microsoft Planetary Computer and stores results in PostGIS. [protected_areas_etl](https://github.com/rodreras/protected_areas_etl)

## Open-source contributions

I’ve contributed to [Awesome Spectral Indices](https://github.com/awesome-spectral-indices/awesome-spectral-indices), [Portolan](https://github.com/portolan-sdi), and [Orthority](https://github.com/leftfield-geospatial/orthority).

## 2025 study roadmap

- [Remote sensing and Google Earth Engine](https://github.com/rodreras/remote-sensing-studies)
- [Machine learning and deep learning](https://github.com/rodreras/machine-deep-learning-studies)

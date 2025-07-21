# KNEL-SwEng-Platform-ETL-GIS-Inbox

The purpose of this repository is to contain:

devcontainer.json
Dockerfile
Bash/python scripts

meant to run in a docker container, orchestrated by Jenkins or Apache Airflow or similiar type tooling which will download data from NASA/USGS for use in planning coverage for wireless internet service providers.

Specifically it will need to be given a geo boundary in some format (kmz/geojson etc) and pull SRTM files from NASA.
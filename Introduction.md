# Raster Types

[ArcGIS Raster Type](http://desktop.arcgis.com/en/arcmap/latest/manage-data/raster-and-images/what-is-a-raster-type.htm) provides a framework that allows consuming data using a unified data model within ArcGIS. A raster type identifies metadata information such as band wavelengths, processing templates and other relevant metadata information that can aide in performing advanced image analysis operations on the data.

Typically satellite data, such as [Landsat](https://landsat.usgs.gov), is delivered with a metadata file containing information such as Sensor name, acquisition date, WRS path and row information etc. The metadata file also contains pointers to tif files, with each tif file containing data corresponding to the spectral wavelength of the data. A raster type enhances the experience of working with such data, by combining the different tif files into a single composite, thus representing the data as a single raster dataset.

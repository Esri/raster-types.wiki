# Raster Types

[ArcGIS Raster Type](http://desktop.arcgis.com/en/arcmap/latest/manage-data/raster-and-images/what-is-a-raster-type.htm) provides a framework that allows consuming data using a unified data model within ArcGIS. A raster type identifies metadata information such as band wavelengths, processing templates and other relevant metadata information that can aide in performing advanced image analysis operations on the data.

Typically satellite data, such as [Landsat](https://landsat.usgs.gov), is delivered with a metadata file containing information such as sensor name, acquisition date, WRS path and row information etc. The metadata file also contains pointers to tif files, with each tif file containing data corresponding to the spectral wavelength of the data. A raster type enhances the experience of working with such data, by combining the different tif files into a single composite, thus representing the data as a [Raster Product](http://desktop.arcgis.com/en/arcmap/latest/manage-data/raster-and-images/what-is-a-raster-product.htm). 

ArcGIS comes with dozens of built-in raster types that allows users to work with various types of data. 

- [Files, tables, and web services raster types](http://desktop.arcgis.com/en/arcmap/latest/manage-data/raster-and-images/files-tables-and-web-services-raster-types.htm)
- [Satellite sensor raster types](http://desktop.arcgis.com/en/arcmap/latest/manage-data/raster-and-images/satellite-sensor-raster-types.htm)
- [Aerial imagery raster types](http://desktop.arcgis.com/en/arcmap/latest/manage-data/raster-and-images/aerial-imagery-raster-types.htm)
- [Multidimensional raster types](http://desktop.arcgis.com/en/arcmap/latest/manage-data/raster-and-images/multidimensional-raster-types.htm)

# The Python Raster Types

Python raster type framework provides Python developers to implement custom raster types using the Python programming language. Python was chosen as the language for creating custom raster types because of its familiarity to the ArcGIS user community. Implementing custom raster types has its advantages. Even though ArcGIS supports a lot of out-of-the-box raster types, if the raster type you need doesn’t come with ArcGIS, you can develop one using this framework. We hope that, over time, this repository will grow and contain Python raster types for lot of various types of data. 


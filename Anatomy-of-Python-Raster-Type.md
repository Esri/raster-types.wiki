In this chapter, the details of implementing a raster type in a [Python module](https://docs.python.org/3/tutorial/modules.html) are described. A [Raster Type](http://desktop.arcgis.com/en/arcmap/latest/manage-data/raster-and-images/what-is-a-raster-type.htm) is a layer that facilitates the interaction with the application on aspects of the data as described in the [introduction](../wiki/Introduction). Raster types are also core to adding rasters to a mosaic dataset (using the [_Add Rasters to a Mosaic Dataset_](http://desktop.arcgis.com/en/arcmap/latest/tools/data-management-toolbox/add-rasters-to-mosaic-dataset.htm) Geoprocessing tool).

The ArcGIS framework identifies raster types by using the well-known Factory pattern. A _Raster Type Factory_ holds a collection of raster types - the collection can be organized based on a specific criteria or it can just be a container that holds all raster types.

The components of a Python Raster Type are:

- [RasterTypeFactory API](../wiki/RasterTypeFactory-API)
- [Builder API](../wiki/Builder-API) 
- [Crawler API](../wiki/Crawler-API) (_optional_)

The basic architecture of implementing a raster type in python is straightforward:

- ArcGIS provides a _Python Raster Type_ adapter that interfaces with the ArcGIS system and the python module for the raster type implementation.
- The adapter loads the python module and looks for [_RasterTypeFactory_](../wiki/Factory-API) to identify the participating raster types within this module.
 - The [_RasterTypeFactory_](../wiki/Factory-API) must contain atleast one public function, _getRasterTypesInfo_, which returns information about all the Raster types within the factory.
 - _getRasterTypesInfo_ returns a dictionary of _RasterTypeDefinitions_
 - The adapter then retrieves information about the _RasterTypes_ and treats the python based raster types just like any other raster types that are in-built in ArcGIS
 - The ArcGIS framework then interacts with the Raster Type using the Python Raster Type using the [_Builder API_](../wiki/Builder-API) and the [_Crawler API_](../wiki/Crawler-API)


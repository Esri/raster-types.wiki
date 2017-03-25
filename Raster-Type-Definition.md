## Raster Type Definition

A _Raster Type Definition_, returned as a [dictionary](https://docs.python.org/3/tutorial/datastructures.html#dictionaries) item from _getRasterTypesInfo_, contains the properties of the raster type, some of which are required and some are optional. The properties of the raster type are described below:

### Required properties of a raster type

* #### rasterTypeName

    > `String`

    Name of the raster type.

* #### builderName

    > `String`

    Name of the python class that is responsible for building the item; for more information about this class, refer to the [Builder API](../wiki/Builder-API).

* #### dataSourceType

    > `Integer`

    This property represents the data source type supported by the raster type. Typically, a raster type would support File and Folder data source types. This allows the user to select the appropriate data source type to choose from when interacting with browse dialog in ArcGIS applications (for example, the [Add Rasters To Mosaic Dataset](http://desktop.arcgis.com/en/arcmap/latest/tools/data-management-toolbox/add-rasters-to-mosaic-dataset.htm) GP tool).

    Currently, the following data source types are supported:

    | Value | Data Source Type |
    | ----- | ---------------- |
    1| File
    2| Folder
    4| String

    Multiple data source types can be combined using the bitwise OR (|) operator. 

***

### Optional properties of a raster type

* #### description

    > `String`

    User-friendly description of the raster type.

    Default value is an empty string.

* #### supportsOrthorectification 

    > `Boolean`

     Indicates whether the raster type can create ortho-rectified products. If the return value is `True`, the [Builder](../wiki/Builder-API) receives user-specified rectification parameters such as Constant Z/DEM/Geoid etc. 

     Default is False

* #### enableClipToFootprint

    > `Boolean`
     
      This flag indicates whether the items returned by the builder should be clipped to their footprint when mosaic'ing with other items in a mosaic dataset. This flag is not applicable when viewing the item as a [raster product](https://desktop.arcgis.com/en/arcmap/10.3/manage-data/raster-and-images/what-is-a-raster-product.htm). When adding items to a mosaic dataset using the raster type, the mosaic dataset level property "Always Clip the Raster to its Footprint" is set to "Yes" **if** the `enableClipToFootprint` property is set to `True`. The mosaic dataset level property is not altered if this property is `False`.

      See the help topic [Mosaic dataset footprints](http://desktop.arcgis.com/en/arcmap/latest/manage-data/raster-and-images/mosaic-dataset-footprints.htm) to learn more about working with footprints in a mosaic dataset.

      Default is `False`.

* #### dataSourceFilter

    > `String`
     
      A filter for the data that is supported by this raster type. When browsing data in ArcGIS (catalog window of ArcMap for example), only files that match the _dataSoruceFilter_ pattern are given to the raster builder's `canOpen` function. If the _dataSourceFilter_ is not specified, the `canOpen` function of the builder class will be called with every file path and folder name - making the browsing process expensive. 

      Any PERL regular expression can also be specified as a _dataSourceFilter_.  Specifying an expression will cause the canOpen to be called only on items that match the criteria specified in this filter. The expression can be a simple expression that filters files based on extension (*.tif for example), or it can be a complex PERL regular expression pattern.

* #### crawlerName

    > `String`

      Name of the python class that is responsible for crawling the input data source. If there is no crawler name specified ArcGIS does the crawling; for more information about this class, refer to the [Crawler API](../wiki/Crawler-API)

* #### productDefinitionName

    > `String`

      Name of the product definition. The _productDefinitionName_ property defines the template properties of a mosaic dataset for using this type of imagery.

* #### processingTemplates

    > `List of dictionaries`

      This is a list of dictionary items containing the properties specific to the processing template that should be applied on the item returned by the `build` method of the builder class. 
      
      The following properties must be defined for every processing template dictionary item
      - `name` - Name of the processing template; Data type is `String`. 
      - `enabled` - Default 'enabled' status of the processing template. Multiple templates can be enabled at the same time. The raster product browsing experience within ArcGIS is not affected by this flag. However, when multiple templates are enabled, an item corresponding to each template will be added to a mosaic dataset during the [Add Rasters To Mosaic Dataset](http://desktop.arcgis.com/en/arcmap/latest/tools/data-management-toolbox/add-rasters-to-mosaic-dataset.htm) operation. Conversely, if no template is enabled, then the [Add Rasters To Mosaic Dataset](http://desktop.arcgis.com/en/arcmap/latest/tools/data-management-toolbox/add-rasters-to-mosaic-dataset.htm) operation does not add any item to a mosaic dataset. Data type is `Boolean`.
      - `isProductTemplate` - This flag is used to indicate whether the template will be used to construct a raster product; if this is `False`, the processing template will not be used to construct any Raster products; however, this template can still be used to add rasters to a mosaic dataset. Data type is `Boolean` 
      - `primaryInputDatasetTag` - For processing templates that combine two or more built datasets (eg - the Pansharpen template can be used to combine the MS and Pan datasets), this represents the dataset from which properties like the footprint should be used in the final derived dataset; Data type is `String`. 
      - `outputDatasetTag` - This tag is written to the mosaic dataset attribute table when the processing template is used to perform an add rasters operation; Data type is `String`. 
      - `functionTemplate` - This is the path to the Raster Function template that should be applied for this selected processing template. If no template is provided, a 'Default' item template is added by ArcGIS. Data type is `String`. 

* #### bandProperties

    > `List of dictionaries`
    
      Define the band properties of the data products of this raster type. This is a list of [dictionary](https://docs.python.org/3/tutorial/datastructures.html#dictionaries) items, with each dictionary representing one band. The following properties should be present in the dictionary item:

      - `bandName` - `Required`. Name of the band. Data type is `String`.
      - `bandIndex` - `Required`. Index of the band in the data as distributed by the data vendor. Data type is `short`.
      - `wavelengthMin` - `Optional`. Minimum wavelength, in nanometers, Data type is `float`. 
      - `wavelengthMax` - `Optional`. Maximum wavelength, in nanometers, Data type is `float`.
      - `solarIrradiance` - `Optional`. Solar spectral irradiance value for the band, in watts/(m^2 µm). Data type is `float`.
      - `datasetTag` - `Optional`. The band dataset tags are used to define the product definition of a mosaic dataset. All bands whose datasetTag is "MS" participate in the Product Band Definition. If none of the bands have a "MS" dataset tag, the raster type name doesn't appear in the Product Definition dropdown in the [Create Mosaic Dataset](http://desktop.arcgis.com/en/arcmap/latest/tools/data-management-toolbox/create-mosaic-dataset.htm)  Geoprocessing tool. Data type is `String`.

* #### isRasterProduct

    > `Boolean`

      Specifies whether the raster type should be used to build [raster products](http://desktop.arcgis.com/en/arcmap/latest/manage-data/raster-and-images/what-is-a-raster-product.htm) or not. When set to false, the raster products are not visible in ArcGIS when browsing for raster datasets. However, data will still get added to a mosaic dataset when this raster type is used to add data to a mosaic dataset using the [Add Rasters To Mosaic Dataset](http://desktop.arcgis.com/en/arcmap/latest/tools/data-management-toolbox/add-rasters-to-mosaic-dataset.htm) Geoprocessing tool. 

      Default is `False`.

* #### supportedURIFilters

    > `List of dictionaries`

      The URI filters can be thought of as filters that are related to the different processing levels of a data product as distributed by the data vendor. The URI filters are used to filter the type of products to be added to a mosaic dataset.  

      For example, Landsat data products are [Standard Level-1](https://landsat.usgs.gov/landsat-level-1-standard-data-products), [Landsat Surface Reflectance](https://landsat.usgs.gov/landsat-surface-reflectance-high-level-data-products) and [Surface Reflectance-Derived Spectral Indices](https://landsat.usgs.gov/sites/default/files/documents/si_product_guide.pdf). The different data products of Landsat are represented as a URI filter for each data product in the builtin Landsat raster types. In general, each data product can become a URI filter, or many products can also be combined into a single URI filter. This is left up to the implementation of the raster type.

      A URI filter is represented as a python dictionary and contains the following attributes
      - `name` - Name of the URI filter. `String`.
      - `allowedProducts` - `List`. This is a list of product types that can be added to a mosaic dataset using this URI filter. Multiple products can be part of a URI filter. For example, the _Level1_ product type of builtin Landsat 8 raster type supports L1T, L1Gt and L1G processing levels. (For more information on Landsat processing levels, please visit https://landsat.usgs.gov/geometry).
      - `supportsOrthorectification` - `Boolean`.
      - `supportedTemplates` - `List`. The names of the supported templates must match the names of the templates defined in `processingTemplates` dictionary.

* #### allowSimplification

    > `Boolean `

      Default is set to False. If it's True, the builder item's function raster dataset is simplified (removes redundant raster functions).

* #### fields 

    > `List containing arcpy.Field() objects`

      These fields will be added to the mosaic dataset attribute table as part of Add Rasters operation. The values for these fields will be read from the builder item's keyProperties dictionary. 

* #### auxiliaryInputs 

    > `Dictionary`

     Name value pair of the auxiliary inputs for the raster type. The auxiliary input key names are visible in the Add Rasters GP tool in the Auxiliary Inputs section. The default value of the aux input can be overwritten in Add Rasters.


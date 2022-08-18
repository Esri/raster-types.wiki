## Python raster type deployment

Deploying and distributing custom raster types can now be performed seamlessly by placing any Python raster types (.py) and their associated processing templates (aka raster function template files *.rft.xml) in the well-known home folder. This folder exists on all ArcGIS products, including ArcGIS Pro. As a developer, you will need to set up this folder once and replicate it in the respective ArcGIS installation directories. Then all your custom raster types that exist in these folders will be recognized across the platform.

When deploying custom python raster types, the developer must ensure that the third-party libraries required by the custom raster type are also installed on the target system. The third-party libraries must correspond to the version of Python present on the target system. The Python version can be determined by typing the following into the Python window: sys.version_info.

### ArcGIS Desktop

Distributing Python raster types to other ArcGIS desktop users requires that they install any 3rd party Python libraries used by that particular raster type. Make sure you install the library associated with the proper python version.  For any ArcGIS 10.5.1 version the Python version is 2.7.13.

As a user, you will need to copy the Python script and the associated processing template files (*.rft.xml) and place them into the “well-known home folder” in your ArcGIS Desktop install location. The custom raster type should reference the processing templates using relative paths, relative to the python script. The “well-known home folder” is located at:

`\Program Files (x86)\ArcGIS\Desktop10.5\Resources\Raster\Types`

Python raster types distributed with ArcGIS installations are located in the System folder of the "well-known home folder". Do not install your custom functions into the System folder within the “well-known home folder” as it is reserved for system raster types. You will need to create a sibling folder. For example: 

`\Program Files (x86)\ArcGIS\Desktop10.5\Resources\Raster\Types\custom1`

`\Program Files (x86)\ArcGIS\Desktop10.5\Resources\Raster\Types\custom2`

The python scripts, along with processing template files should be installed in the custom folders.  

### ArcGIS Pro

Distributing Python raster types to other ArcGIS Pro users requires that they install any 3rd party Python libraries used by that particular raster type. Make sure you install the library associated with the proper python version. For ArcGIS Pro the Python version is 3.x. 

As a user, you will need to copy the Python script and the associated processing template files (*.rft.xml) and place them into the “well-known home folder” in your ArcGIS Desktop install location. The custom raster type should reference the processing templates using relative paths, relative to the python script. The “well-known home folder” is located at:

`\Program Files\ArcGIS\Pro\Resources\Raster\Types`

Python raster types distributed with ArcGIS installations are located in the System folder of the "well-known home folder". Do not install your custom raster types into the System folder within the “well-known home folder” as it is reserved for system raster types. You will need to create a sibling folder. For example: 

`\Program Files\ArcGIS\Pro\Resources\Raster\Types\custom1`

`\Program Files\ArcGIS\Pro\Resources\Raster\Types\custom2`

The python scripts, along with processing template files should be installed in the custom folders. 

For Pro, the following file also needs to be edited to add an entry for the custom python raster type - `Program Files\ArcGIS\Pro\bin\RasterProductID.dat`

For example, 
`<e name="PlanetScope" filter="*metadata.xml" search="planetscope"/>`

In the above example, `name` represents the name of the PRT, `filter` represents the metadata file name structure and `search` represents the search string in the metadata file which will help us establish that the given file is a raster product container in the Catalog pane.

### ArcGIS Enterprise

**Python raster types are disabled when running Enterprise version 11.X.**

(Note for supporting older versions of enterprise:

Deploying a Python raster type on ArcGIS Enterprise requires similar setup to that of ArcGIS Desktop, with the only difference being the "well-known home folder", which is 

`\Program Files\ArcGIS\Server\Resources\Raster\Types\`

When installing the libraries associated with a particular Python Raster type the Python version will be the same (2.7.13), however, you will need to ensure that you install the **_64 bit_** versions of the libraries.
If you wish to use the 11X runtime on 10X enterprise copy the python raster type scripts + rfts to the following folder: `\Program Files\ArcGIS\Server\framework\runtime\ArcGIS\Resources\Raster\Types\`)


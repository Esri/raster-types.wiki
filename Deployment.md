## Python raster type deployment

Deploying and distributing custom raster types can now be performed seamlessly by placing any Python raster types (.py) and their associated processing templates (aka raster function template files *.rft.xml) in the well-known home folder. This folder exists on all ArcGIS products, including ArcGIS Pro. As a developer, you will need to set up this folder once and replicate it in the respective ArcGIS installation directories. Then all your custom raster types that exist in these folders will be recognized across the platform.

When deploying custom python raster types, the developer must ensure that the third-party libraries required by the custom raster type are also installed on the target system. The third-party libraries must correspond to the version of Python present on the target system. The Python version can be determined by typing the following into the Python window: sys.version_info.

### ArcGIS Desktop

Distributing Python raster types to other ArcGIS desktop users requires that they install any 3rd party Python libraries used by that particular raster type. Make sure you install the library associated with the proper python version.  For any ArcGIS 10.5.1 version the Python version is 2.7.13.

As a user, you will need to copy the Python script and the associated processing template files (*.rft.xml) and place them into the “well-known home folder” in your ArcGIS Desktop install location. The custom raster type should reference the processing templates using relative paths, relative to the python script. The “well-known home folder” is located at:

\Program Files (x86)\ArcGIS\Desktop10.5.1\Resources\Raster\Types

Python raster types distributed with ArcGIS installations are located in the System folder of the "well-known home folder". Do not install your custom functions into the System folder within the “well-known home folder” as it is reserved for system raster types. You will need to create a sibling folder. For example: 

\Program Files (x86)\ArcGIS\Desktop10.5\Resources\Raster\Types\custom1
\Program Files (x86)\ArcGIS\Desktop10.5\Resources\Raster\Types\custom2

The python scripts, along with processing template files should be installed in the custom folders.  

### ArcGIS Pro

Distributing Python raster functions to other ArcGIS Pro users requires that they install any 3rd party Python libraries used by that particular function. Make sure you install the library associated with the proper python version. For ArcGIS Pro the Python version is 3.5.2. 

As a user, you will need to copy the Python script and the associated processing template files (*.rft.xml) and place them into the “well-known home folder” in your ArcGIS Desktop install location. The custom raster type should reference the processing templates using relative paths, relative to the python script. The “well-known home folder” is located at:

\Program Files\ArcGIS\Pro\Resources\Raster\Types

Python raster types distributed with ArcGIS installations are located in the System folder of the "well-known home folder". Do not install your custom functions into the System folder within the “well-known home folder” as it is reserved for system raster types. You will need to create a sibling folder. For example: 

\Program Files\ArcGIS\Pro\Resources\Raster\Types\custom1
\Program Files\ArcGIS\Pro\Resources\Raster\Types\custom2

The python scripts, along with processing template files should be installed in the custom folders. 

### ArcGIS Server

Deploying a Python raster type with an image service on ArcGIS server requires similar setup to that of ArcGIS desktop.  When installing the libraries associated with a particular Python Raster function the Python version will be the same (2.7.13), however, you will need to ensure that you install the 64 bit version of the libraries.   
Prior to publishing the service with the associated Python raster you need to make sure that the user that is logged into your ArcGIS service has access to folder containing the Python files. This service can be accessed through ‘control panel > administrative tools > services’.  

If a Python raster function is being pushed to the server from the client side as a standalone raster function template or a template attached to a mosaic dataset the Python script will not be sent with it. This was done in order to prevent potentially malicious code from being published to a server.  As a server administrator you will need to acquire the Python script associated with the template and place it into the “well-known home folder” on the server.  When the template is published ArcGIS server will automatically look in this location for the associated Python script. The “well-known home folder” is located at:

installdir\Program Files\ArcGIS\Server\Resources\Raster\Functions

Do not install your custom functions into the system folder within the “well-known home folder”. This is reserved for system functions. You will need to create a sibling folder. For example: 

installdir\Program Files\ArcGIS\Server\Resources\Raster\Functions\MyCustomFunctions

# Overview
When the program starts, you will see a user interface consisting of buttons and a section for statistics and help.

<img width="600" align=middle src="images/mesa_desktop_overview.png">
<br><br>

# Logging of activities
Most of the processing results are written to the screen in the "Log output"-window. Keep an eye on the information in this window as it will provide you with insights to the current processing. In some cases you may also find information about when processing can be expected to be ready.<br>

<img width="400" align=middle src="images/log_example_import.png">
<br><br>

# Importing data
You will need assets and geocodes to run the program. This means the `assets` and `geocodes` folders in the data directory must contain the necessary files.

<img width="400" align=middle src="images/opening_import.png">
<br><br>

## Assets
import_folder_assets
<img width="300" align=right src="images/import_folder_geocodes.png">
The import assets button will import all shapefiles and geopackage files in the input/asset-folder. A more in depth background about assets is available [here](https://github.com/ragnvald/mesa/wiki/5-Definitions#assets).

## Geocodes

The Import geocodes-button will import all shapefiles and geopackage files in the input/geocodes-folder. More information about geocodes [here](https://github.com/ragnvald/mesa/wiki/5-Definitions#geocodes).

## Lines

The Import lines-button will import all shapefiles and geopackage files in the input/lines-folder. More information about the lines [here](https://github.com/ragnvald/mesa/wiki/5-Definitions#lines).

# Statistics and help
Once you have imported data and closed the interface, you will notice that the statistics and help section is updated with traffic signs and other indicators of your progress towards processing the sensitivity of an area. The circeled `i` icons will direct you to further information about the related steps. In fact, they will bring you to this page.

<img width="600" align=middle src="images/updated_desktop_after_imports.png">
<br><br>

# Setting up parameters
Running the MESA geoprocessing requires you to register both asset values and susceptibility values.

When you register values for susceptibility and importance, the MESA tool will calculate the product and the associated sensitivity values. If you enter an invalid value (e.g., a number above 35), the sensitivity value and category will not compute. Occasionally, even if your values are valid, the sensitivity value and code might not update. In this case, place your cursor in the susceptibility cell and press `Tab`. This should refresh the value.

New now is that you can export your setup data to an excel file. USe the **Save to Excel**-button. The exported file will be named settings.xlsx. Next time you need your setup data you can load data from the same file using the **Load from Excel*-button. Make sure you store your data to the geopackage file.

You can also edit the excel file using Excel and then save the new values to the file. After this you will have to import the new values using the **Load fro Excel**-button. Make sure you use the **Save to GeoPackage**-button before you exit this page.

<img width="600" align=middle src="images/setting_up_parameters.png">
<br><br>

# Processing
This is where initiate the processing. Just press the Process-button. The processing is dependent on the size of your asset and geocode data. Yor computers memory and processing capacity is also relevant. The processing could take anything from some seconds to well above 10 minutes.

Remember that if your geocode size is below 1x1km the time it takes to process will increase - a lot! Going from 1x1 km to 100x100 m will increase the time needed for processing by a factor of 100.

<img width="600" align=center src="images/opening_processing.png">
<br><br>

# Lines and segments

Line segmentation based on length and width definitions is crucial for developing detailed coastal sensitivity atlases and analyzing the impact of roads on the environment. In creating these atlases, coaslines, lines representing roads or pipelines are first buffered, converting them into polygons that can be analyzed similarly to geocoded areas. This transformation allows for a detailed linear analysis of environmental sensitivity, which is essential in understanding and mitigating potential impacts.

The process begins with segmenting lines by length and width, defining the buffer zone around each segment.  By overlaying these buffered segments with assets, such as habitat maps and socio-economic data, the analysis results in a sensitivity value for each segment, where each segment's importance and susceptibility to various pressures are ranked.

# Other settings

Although you can get by with the default settings your results might be more aligned with your requirements if you take time to set up some of your processing parameters.

<img width="600" align=center src="images/other_settings.png">
<br><br>

## Edit assets
The Assets you have imported will be adjusted to conform with the data model being used by MESA. This means all asset data is placed in one table. We will still try to keep some of your metadata.

In this user interface you can adjust the layer filename used when you imported your data and a title. We suggest the title is a less technical one. 

<img width="600" align=center src="images/edit_assets.png">
<br><br>

## Edit geocodes
The geocodes are polygons where your data will be aggregating. HEre you can adjust import file name, title and also add a descriptive text for future reference.

<img width="600" align=center src="images/edit_geocodes.png">
<br><br>

## Edit lines
The lines you have imported will default to a title aligning with the internam name, usually line_01, line_02 etc. Feel free to replace the title with a more meaningfull name like "Main coastline", "Green island coastline", "Northern pipeline" etc.

The lines are subject to segmentation. They will be bufferend and the buffered line will be split into chunks. HEre you can set the buffer distancce from the line and the desired length of the line segments.

The description contains metadata from the orignially imported line for your reference. We suggest you replace this information wth a detailed account of your line.

<img width="600" align=center src="images/edit_lines.png">
<br><br>

## Edit atlas
An atlas in the context of this tool is a set of polygons which will be used to highlight areas within the dataset. To help produce an atlas we are using QGIS. By entering relevant data in the form the user can present specific information about his/her maps. Embeded images could be logos or images which are relevant for the processed area.

<img width="600" align=center src="images/edit_atlas.png">
<br><br>

# Registration
We have set up a reporting system for the use of MESA. We can collect two types of data. Both are optional:
* Installation ID: All installs of the MESA tool are given a unique ID. Together with information about which user interfaces are used the unique ID will give us an idea bout what parts of the ystem are used and which parts are used less.
* Name and email: IF you opt to enter your name and email this infomration will be connected to the unique installation ID. This means we will both be able to see whic user intefaces you are using. We will also use this information to contact you about updates and bugfixes

The registration is voluntary. Just keep the boxes unchecked and no information will be collected.

<img width="600" align=center src="images/registration.png">
This quick-start guide provides step-by-step instructions on how to run the sensitivity analysis tool 4. The guide is based on sample data provided for testing purposes. The sample area covers Zanzibar and is part of the download package.

For an extensive overview of the MESA tool please open the User interface-page.

## The Mesa Method

<img width="240" align=right src="images/sensitivity_table.png">
The MESA methodology combines the ecological and socioeconomic importance of an asset with the susceptibility of that asset to a defined pressure, to determine the overall Sensitivity of a given area. Whilst MESA was developed initially for pressures related to oil and gas, it can be applied to a variety of pressures (e.g., habitat loss, flooding). The sensitivity of an area is the product of asset importance and asset susceptibility.

To learn more about the process of determining Importance, Susceptibility, and Sensitivity, please see the MESA guidance document. The short version:

* **Asset importance:** An asset’s value is based on its rarity, significance, functional and intrinsic value. The importance is quantified with a value from 1 to 5.
* **Asset susceptibility:** The degree to which an asset will be affected by a pressure is based on the predicted severity of the impact and the asset’s ability to recover once the pressure has ceased. The sensitivity is quantified with a value from 1 to 5.

## The MESA tool

MESA tool allows the user to do perform complex and sophisticated geoprocessing within a couple of minutes. Environmental officers with a minimum of GIS training can do their own analysis and create basic maps.

The tool is considered a digital public good and access is thus available to all.

<img width="900" src="images/mesaworkflow.png">

## Getting ready

To run MESA 4 software you will need Windows 10 or 11, QGIS software. Data for testing the system is included in the downlaod package.


| Data set          | Description                                                                        | Required                |
|--------------------|------------------------------------------------------------------------------------------------------------------|-------------------------|
| Environmental Asset| Natural or anthropogenic entities that provide ecological functions or services, social, cultural, economic or political value which nay or may not have a quantifiable monetary value. | Yes                     |
| Spatial grid       | Spatial grids are used to display Sensitivity based on intersecting assets. The default for MESA is currently based on the Quarter Degree Grid Cell standard. This standard has global coverage and enables the use of differently sized grid cells. Alternatively, users can upload their own grids. | Yes (default available) |
| Atlas template     | An atlas file is a collection of polygons which are relevant for producing several maps. A polygon could be a region, municipality or an area of interest. QGIS uses this file to pan through the full map – one polygon at a time. | No                      |

## Importing data

The first part of using Mesa is to set up the data so that it can be prepared for processing. To do this you will have to place your data in the asset-folder.

## Setting up tje processing

Open the set up and enter your asset importance and susceptibility levels.

## Processing steps

1. ![The processing step form](Mesa processing.png){: .right .width="300"} [Open the processing step](https://sensitivityatlas-norkart.fmecloud.com/fmeserver/apps/SensitivityAtlasProcessing)
2. Upload the completed excel file 
3. For large areas, an atlas (set of map plates) may be required to best interpret results. Upload pre-selected atlas files (zipped shapefile/geopackage) OR select an atlas layout from the drop-down menu 
4. Click “OK”.
5. The sensitivity atlas files will be delivered via the email address provided.

## Using the output data

1. You will receive a data package containing a QGIS project file. Open this file in QGIS software
2. The QGIS file will give you enough context for basic interpretation of the results.

## Sample outputs

Create maps with high detail using the atlas functionality in QGIS. Using labels you can also add useful data to your map helping you to describe the land use complexity in higher detail.

![Sample Output 01](Mesa sample 01.png){: .center .width="500"}
![Sample Output 02](Mesa sample 02.png){: .center .width="500"}

# Getting ready
<img width="100" align=right src="images/mesa_folders_files.png">To start MESA, you will first need to download the zip file and unpack it to a folder of your choice. Once the software has been unpacked, you can begin using it. Along with the program, you will also find a collection of folders with which the program interacts.

To the right, you will find an image of the folder and its contents.

> [!TIP]
> Helpful advice for doing things better or more easily.

# Overview
When the program starts, you will see a user interface consisting of buttons and a section for statistics and help.

<img width="600" align=middle src="images/mesa_desktop_overview.png">
<br><br>

# Importing data
You will need assets and geocodes to run the program. This means the `assets` and `geocodes` folders in the data directory must contain the necessary files.

<img width="600" align=middle src="images/opening_import.png">
<br><br>

# Statistics and help
Once you have imported data and closed the interface, you will notice that the statistics and help section is updated with traffic signs and other indicators of your progress towards processing the sensitivity of an area. The circeled `i` icons will direct you to further information about the related steps. In fact, they will bring you to this page.

<img width="600" align=middle src="images/updated_desktop_after_imports.png">
<br><br>

# Setting up parameters
Running the MESA geoprocessing requires you to register both asset values and susceptibility values.

When you register values for susceptibility and importance, the MESA tool will calculate the product and the associated sensitivity values. If you enter an invalid value (e.g., a number above 35), the sensitivity value and category will not compute. Occasionally, even if your values are valid, the sensitivity value and code might not update. In this case, place your cursor in the susceptibility cell and press `Tab`. This should refresh the value.


<img width="600" align=middle src="images/setting_up_parameters.png">
<br><br>

# Processing
This is where initiate the processing. Just press the Process-button. The processing is dependent on the size of your asset and geocode data. Yor computers memory and processing capacity is also relevant. The processing could take anything from some seconds to well above 10 minutes.

<img width="600" align=center src="images/opening_processing.png">
<br><br>

# Other settings

Although you can get by with the default settings your results might be more aligned with your requirements if you take time to set up some of your processing parameters.

<img width="600" align=center src="images/other_Settings.png">
<br><br>
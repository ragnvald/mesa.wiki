This quick-start guide shows how to run the MESA 5.0 workflow on the bundled Zanzibar sample data. Follow these steps to ingest assets, run the processor, and review the outputs.

For a detailed walkthrough of each view and dialog, also see [[User interface]].

## The MESA tool

MESA (Mapping Environmentally Sensitive Assets) is operated from the `mesa.exe` dashboard. From this launcher you can open the parameter setup, run the processing pipeline, build tiles, and start the Maps Overview viewer without touching individual helper executables. Environmental officers with minimal GIS training can complete the workflow in minutes once inputs are organized. The complete codebase is available on GitHub (https://github.com/ragnvald/mesa) if you need to inspect or extend the scripts.

<img width="900" src="images/process_overview.png">
<br><br>

## Getting ready

1. **System** – Windows 11, 16 GB RAM (recommended), and optional QGIS for atlas authoring. (Developers can clone the GitHub repo to run the Python sources, but this is not required for the packaged distribution.)
2. **Download** – unzip the latest MESA release. A “Zanzibar” sample workspace is provided under `input/` for test runs.
3. **Disk space** – plan for ~5 GB free space to hold GeoParquet, MBTiles, and atlas outputs.

| Data set | Description | Required |
| --- | --- | --- |
| Environmental assets | Natural or anthropogenic entities that provide ecological, socio-cultural, economic, or political value. Store each dataset (GeoPackage, Shapefile, etc.) under `input/asset/<collection>`. | Yes |
| Geocode layer | Spatial grids/polygons that aggregate sensitivity. Default projects include H3 hexagons; you may drop in Quarter Degree Grid Cells, municipalities, or any non-overlapping polygons under `input/geocode/`. | Yes (default provided) |
| Atlas template | Optional boundary layer for QGIS atlas exports (`qgis/atlas_polygons.gpkg`). | No |

## Importing data

1. Copy your asset datasets into `input/asset/` (one folder per theme). Supported formats include GeoPackage, ESRI Shapefile, and CSV with WKT.
2. Copy geocode layers into `input/geocode/`. If you need an H3 grid, use the built-in generator documented in [[3 Data Preparation]].
3. Place line datasets (pipelines, roads, coastlines) under `input/lines/` when you need segment-level sensitivity.
4. Update `system/config.ini` with layer names, CRS, and processing parameters.

## Setting up the processing

1. From the `mesa.exe` dashboard, open **Parameter setup** (`parametres_setup.exe`).
2. For each asset group, enter the agreed importance (1–5) and susceptibility (1–5). The app writes the values back to the shared GeoParquet store so `mesa.exe` can consume them.
3. Save and close when all groups are configured.

## Processing steps

1. In the dashboard, click **Process data** to run the full pipeline (equivalent to `mesa.py`). The console highlights which assets and geocodes are detected.
2. Wait for the run to finish writing `output/geoparquet/tbl_flat.parquet`, `tbl_segment_flat.parquet`, and supporting tables.
3. Click **Build tiles** to generate MBTiles per geocode group; the launcher passes the correct paths so you don’t need to invoke helper executables manually.
4. Open **Maps Overview** directly from the dashboard when you’re ready to inspect the results.

Processing time depends on asset count and geocode resolution, but the sample dataset completes in a few minutes on a modern laptop.

## Using the output data

You now have multiple ways to explore the results:

* **Maps Overview** – launch the viewer from the `mesa.exe` dashboard to explore MBTiles/GeoJSON layers with layer toggles, opacity control, and PNG export.
* **QGIS project** – open `qgis/mesa.qgz` to inspect the preconfigured map layouts and Atlas templates.
* **GeoParquet data** – load the tables from `output/geoparquet/` into pandas, GeoPandas, or cloud warehouses for deeper analysis.

## Sample outputs

* Generate printable maps via the QGIS Atlas linked to `qgis/atlas_polygons.gpkg`.
* Use Maps Overview screenshots (e.g., Importance index layer) in presentations—capture new screenshots whenever the UI or color ramps change.
* Share MBTiles or GeoJSON with partners who want to host the layers in their own viewers.

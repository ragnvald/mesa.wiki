This quick-start guide shows how to run the MESA 5 workflow end-to-end: prepare inputs, configure parameters, run processing, and review outputs.

For a detailed walkthrough of each view and dialog, see [[User-interface]].

## The MESA tool

MESA (Mapping Environmentally Sensitive Assets) is operated from the desktop launcher:

- Packaged distribution: start `mesa.exe`
- Running from source: start `python mesa.py`

From the launcher you can import data, configure parameters, run processing, open interactive map viewers, and export reports.

<a href="images/process_overview.png"><img src="images/process_overview.png" style="max-height:340px; width:auto;"></a>
<br><br>

## Getting ready

1. **System** – Windows 11, minimum 16 GB RAM, minimum 8 CPU cores, and optional QGIS for atlas authoring. (Developers can clone the GitHub repo to run the Python sources, but this is not required for the packaged distribution.)
2. **Workspace** – unzip the latest MESA release (packaged) or clone the repository (source). Keep the folder structure intact.
3. **Disk space** – plan for several GB free space to hold GeoParquet, MBTiles, logs, and report outputs.

| Data set | Description | Required |
| --- | --- | --- |
| Environmental assets | Natural or anthropogenic entities that provide ecological, socio-cultural, economic, or political value. Store each dataset (GeoPackage, Shapefile, etc.) under `input/asset/<collection>`. | Yes |
| Geocode layer | Spatial grids/polygons that aggregate sensitivity. You may use H3 hexagons, Quarter Degree Grid Cells, municipalities, or any non-overlapping polygons under `input/geocode/`. | Yes |
| Atlas tiles | Optional tile polygons used for QGIS atlas exports and report rendering (created via **Define atlas tiles**, stored under `output/geoparquet/`). | No |

## Importing data

1. Copy your asset datasets into `input/asset/` (one folder per theme). Supported formats include GeoPackage, ESRI Shapefile, and CSV with WKT.
2. Copy geocode layers into `input/geocode/`.
3. Place line datasets (pipelines, roads, coastlines) under `input/lines/` when you need segment-level sensitivity.
4. Review `config.ini` (in the workspace root) if you need to adjust projections, tile zoom levels, buffers, or performance knobs.

Then, use the **Workflows → Prepare data (step 1)** actions:

- **Area assets** imports asset datasets from `input/asset/` into the shared GeoParquet store.
- **Geocodes** imports geocode layers from `input/geocode/` (and can also generate/refresh grids).
- **Line assets** opens the line admin/editor tool for importing line datasets from `input/lines/` and tweaking segmentation parameters.

## Setting up the processing

1. In the launcher, open **Workflows → Configure processing (step 2) → Area processing parameters**.
2. For each asset group, enter the agreed importance (1–5) and susceptibility (1–5).
3. Save to persist the settings back to the shared GeoParquet store in `output/geoparquet/`.

## Processing steps

1. In the launcher, open **Workflows → Run processing (step 3) → Process**.
2. In the processing window, leave **Area** enabled (and enable **Lines** / **Analysis** when needed).
3. Wait for the run to finish writing `output/geoparquet/tbl_flat.parquet` and supporting tables.
4. MBTiles are generated automatically at the end of the **Area** step.
5. Open **Workflows → Review & publish (step 4) → Analysis map** to inspect the results.

Processing time depends on asset count, geocode resolution, and machine resources.

## Using the output data

You now have multiple ways to explore the results:

* **Analysis map** – launch from the desktop to explore MBTiles and processed layers.
* **QGIS project** – open `qgis/mesa.qgz` to inspect the preconfigured map layouts and Atlas templates.
* **GeoParquet data** – load the tables from `output/geoparquet/` into pandas, GeoPandas, or cloud warehouses for deeper analysis.

## Exporting reports (Word)

Use **Workflows → Review & publish → Report engine** to generate a ready-to-share Word report.

- Output location: `output/reports/` (for example `MESA-report_YYYY-MM-DD_HHMM.docx`)
- The report is built from the most recent processing results in `output/geoparquet/` and `output/mbtiles/`.

Report structure (high level):

- Other maps (basic_mosaic) and index statistics (if selected)
- Line overview (summary across all lines)
- Lines & segments (per-line context + segments maps, distributions, and ribbons)
- Atlas maps (optional; only included when atlas tiles exist and atlas export is selected)

## Sample outputs

* Generate printable maps via the QGIS project and atlas layers.
* Use Analysis map screenshots (e.g., Importance index layer) in presentations—capture new screenshots whenever the UI or color ramps change.
* Share MBTiles or GeoJSON with partners who want to host the layers in their own viewers.

## Troubleshooting (quick checks)

- If you don’t see any layers in viewers/QGIS, run **Process** with **Area** enabled at least once so `output/geoparquet/` and `output/mbtiles/` are populated.
- If your data lives outside the MESA folder, set `MESA_BASE_DIR` before starting MESA (see [[Advanced]]).
- For map viewer issues and performance notes, see [[Troubleshooting]].

## Backup and restore

Use **Settings → Backup / restore** to create a ZIP backup of `input/`, `output/`, and `config.ini`, or to restore a previous backup. Restoring is destructive (it replaces current data), so ensure no MESA tools are actively using the project folder.

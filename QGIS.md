# Preparing to use QGIS

MESA ships with a QGIS project template (`qgis/mesa.qgz`). The project is configured to load:

- GeoParquet tables from `output/geoparquet/` (analysis outputs)
- MBTiles from `output/mbtiles/` (fast rendering layers)

The paths are relative to the `qgis/` folder, so keep the standard MESA folder structure.

Prerequisites:

- Run MESA processing at least once so the `output/` folders exist and contain data.
- Install QGIS 3.36 or newer (the project is authored with QGIS 3.44).

Open QGIS by double-clicking `qgis/mesa.qgz`.

# QGIS opened

When QGIS opens, the project can optionally pan/zoom to your data. This behavior depends on QGIS macros:

- If you see a prompt about macros in the top-right corner, enable them to allow the project to run its startup logic.
- If you prefer not to enable macros, you can still use the project; just zoom to your layers manually.

If layers appear broken or empty, confirm that `output/geoparquet/` and `output/mbtiles/` were created by a successful MESA run.

<a href="images/qgis_default.png"><img src="images/qgis_default.png" style="max-height:340px; width:auto;"></a>
<br><br>

# Segments

The **Segments** group visualizes results for processed line assets (roads, rivers, coastlines, pipelines, etc.). These layers are backed by GeoParquet tables under `output/geoparquet/`.

<a href="images/qgis_segments.png"><img src="images/qgis_segments.png" style="max-height:340px; width:auto;"></a>
<br><br>

# Importance

The **Importance** layers show the calculated importance index and/or categorical outputs. They are typically driven by `tbl_flat.parquet` (polygons) and related tables.

<a href="images/qgis_importance.png"><img src="images/qgis_importance.png" style="max-height:340px; width:auto;"></a>
<br><br>

# Segmentation and Classification

From MESA 5.5 the template also carries the **Classification** result (sensitivity-pattern *types*; see [[Segmentation-and-clustering]]) as both a **raster** and a **vector** layer, plus the Segment **signatures**. The layers point at a stable `*_segmv_latest` (and `*_segmv_latest_cert` for certainty) alias, so QGIS always tracks the **newest** classification run without you having to re-point the layer after each processing run. If these layers are empty, run processing with Classification enabled (**Configure → Classification**) at least once — it is part of the normal pipeline, so a standard run produces them.

# Assets

The **Assets** group shows imported assets (often with multiple geometry types) loaded from the GeoParquet store. Use these layers to QA imports and to understand which datasets contribute to hotspots.

<a href="images/qgis_assets.png"><img src="images/qgis_assets.png" style="max-height:340px; width:auto;"></a>
<br><br>
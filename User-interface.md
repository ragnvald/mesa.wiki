# MESA 5 desktop overview
Version 5 introduces a reorganised desktop that opens directly to **Workflows** and keeps the monitoring tools in the **Status** tab. Registration has been retired, the hardware guidance has been tightened, and most helper windows now share the same ttkbootstrap theme to feel consistent.

<a href="images/ui_mesa_desktop.png"><img src="images/ui_mesa_desktop.png" style="max-height:380px; width:auto;"></a>

This screenshot shows the main desktop on the **Workflows** tab, where users start the end-to-end processing flow.

<a href="images/ui_mesa_desktop_tab2.png"><img src="images/ui_mesa_desktop_tab2.png" style="max-height:320px; width:auto;"></a>

This screenshot shows the **Status** tab with project status indicators and recent activity information.

<a href="images/ui_mesa_desktop_tab3.png"><img src="images/ui_mesa_desktop_tab3.png" style="max-height:320px; width:auto;"></a>

This screenshot shows the **Config** tab, where `config.ini` is edited directly.

<a href="images/ui_mesa_desktop_tab4.png"><img src="images/ui_mesa_desktop_tab4.png" style="max-height:320px; width:auto;"></a>

This screenshot shows the **Tune processing** tab with current-versus-advised comparison and commit controls.

<a href="images/ui_mesa_desktop_tab5.png"><img src="images/ui_mesa_desktop_tab5.png" style="max-height:320px; width:auto;"></a>

This screenshot shows the **Manage MESA data** tab for backup/restore and output cleanup.

<a href="images/ui_mesa_desktop_tab6.png"><img src="images/ui_mesa_desktop_tab6.png" style="max-height:320px; width:auto;"></a>

This screenshot shows the **About** tab with application context and system capability details.

The desktop opens on the **Workflows** tab. Use the workflow cards top-to-bottom:

1) **Prepare data** – import/refresh source datasets

2) **Configure processing** – review processing parameters and project metadata

3) **Run processing** – run the unified processing tool to generate outputs (area, lines, analysis)

4) **Review & publish** – inspect results and export the report

## Screenshot gallery (desktop + helpers)
> Screenshots in this page were refreshed on 2026-02-15 and are shown in context below.

## Layout at a glance
- **Header band** – explains the recommended flow (“Run jobs → check Status”) and now hosts the Exit button for quicker access.
- **Notebook tabs** – Workflows, Status, Config, Tune processing, Manage MESA data, About (Register tab removed; UUID handling is automatic).
- **Responsive canvas** – the window defaults to a 5:3 layout but resizes freely, with text wrapping adjusted to fit.

# Workflows tab
Workflows is now the default tab. Buttons are grouped by phase and each card contains short guidance.

### Prepare data
Use these actions when you have new or updated source data in the `input/` folders.

<a href="images/overview_prepare_data.png"><img src="images/overview_prepare_data.png" style="max-height:340px; width:auto;"></a>

- **Area assets** – imports asset datasets from `input/asset/` into the shared GeoParquet store.
  - Use when: you add/replace files in `input/asset/`.
  - What it does: reads the configured asset sources and writes merged/cleaned tables under `output/geoparquet/`.
  - After running: check **Status** for updated counters, then proceed to **Process** (leave **Area** enabled).

<a href="images/ui_asset_manage.png"><img src="images/ui_asset_manage.png" style="max-height:320px; width:auto;"></a>

This screenshot shows the asset management helper used to import and curate area-asset data.

- **Geocodes** – creates or refreshes the grids used by analysis and reporting.
  - Use when: you change geocode inputs in `input/geocode/`, or you need to regenerate the configured grids.
  - What it does: generates/updates geocode layers (for example hexagon/tile grids) so processing can attach results to consistent cells.
  - After running: you typically re-run **Process** (leave **Area** enabled).

<a href="images/ui_geocode_create.png"><img src="images/ui_geocode_create.png" style="max-height:320px; width:auto;"></a>

This screenshot shows the geocode creation helper used to generate and refresh analysis grids.

- **Line assets** – imports and prepares line assets used for segmentation.
  - Use when: you add/replace files in `input/lines/`, or need to tweak segmentation parameters.
  - What it does: opens the lines admin tool where you can adjust buffer width, segment length, and other line-specific settings.
  - After running: proceed to **Process** and enable **Lines** to build segmented outputs.

<a href="images/ui_line_manage.png"><img src="images/ui_line_manage.png" style="max-height:320px; width:auto;"></a>

This screenshot shows the line-management helper used for line import and segmentation settings.

- **Analysis design** – define study areas and analysis groups.
  - Use when: you need named study polygons/groups (for dashboards and analysis outputs).
  - What it does: lets you create/edit analysis groups and the polygons that define them.
  - After running: run **Process** and enable **Analysis** to generate analysis GeoParquet tables.

<a href="images/ui_analysis_setup.png"><img src="images/ui_analysis_setup.png" style="max-height:320px; width:auto;"></a>

This screenshot shows the analysis setup helper where study areas and analysis groups are configured.

### Configure processing
These tools define *how* processing is performed and *what* gets analysed.

<a href="images/overview_configure_analysis.png"><img src="images/overview_configure_analysis.png" style="max-height:340px; width:auto;"></a>

- **Area processing parameters** – adjust weights, thresholds, and sensitivity categories.
  - Use when: you want to change classification rules or tune sensitivity behaviour.
  - What it does: edits processing parameters (with Excel import/export support via `settings.xlsx`).
  - After running: re-run **Process** (enable **Area**, and enable **Lines** if line scoring depends on updated rules).

<a href="images/ui_processing_setup.png"><img src="images/ui_processing_setup.png" style="max-height:320px; width:auto;"></a>

This screenshot shows the processing-setup helper used to edit parameters and rules before execution.

- **Atlas** – generates atlas polygons used in the QGIS atlas and by the report tool.
  - Use when: you maintain atlas tiles or want per-tile outputs in the report.
  - What it does: imports atlas polygons from `input/atlas/` (Shapefile/GeoPackage/GeoParquet) and/or generates a tile grid from the current data extent, then writes `output/geoparquet/tbl_atlas.parquet` (used later for atlas map pages).
  - After running: optional; atlas is only needed if you use QGIS atlas layouts or include atlas pages in reports.

<a href="images/ui_atlas_manage.png"><img src="images/ui_atlas_manage.png" style="max-height:320px; width:auto;"></a>

This screenshot shows the atlas-management helper used to import/create atlas polygons and metadata.

- **Edit assets** – add titles and short descriptions to imported area assets.
  - Use when: you want clearer labels in maps and reports.
  - What it does: edits metadata stored alongside the GeoParquet assets.

- **Edit atlas** – update atlas tile titles/metadata after importing or creating atlas tiles.
  - Use when: you want to adjust atlas labels used in map pages or reports.
  - What it does: edits atlas metadata in `output/geoparquet/tbl_atlas.parquet`.

### Run processing
These actions perform the “heavy lifting” and produce fresh outputs.

<a href="images/overview_run_processing.png"><img src="images/overview_run_processing.png" style="max-height:340px; width:auto;"></a>

- **Process** – opens the unified processing tool (`process_all`).
  - What it does: lets you run **Area**, **Tiles**, **Lines**, and **Analysis** processing from one window.
  - How it works:
    - Each step is a checkbox (auto-disabled when required inputs are missing).
    - Steps that can run are pre-selected by default.
    - You can run just one step by unchecking the others.
    - The optional **Split MultiPolygons in tbl_flat** setting explodes MultiPolygons into single polygons before downstream processing.
  - Outputs:
    - **Area**: refreshes GeoParquet outputs (for example `tbl_flat.parquet`).
    - **Tiles**: builds MBTiles under `output/mbtiles/` (can run on existing `tbl_flat.parquet`).
    - **Lines**: buffers and segments line assets into analysis-ready tables used in maps and reports.
    - **Analysis**: computes study-area/group tables used by the dashboard and reporting.
  - Notes: runtime scales with geometry count, grid resolution, and machine resources.

<a href="images/ui_processing_pipeline_run.png"><img src="images/ui_processing_pipeline_run.png" style="max-height:320px; width:auto;"></a>

This screenshot shows the unified processing runner where Area, Tiles, Lines, and Analysis can be launched.

- **Progress map** – opens a live minimap to preview processing status.
  - Requires: WebView2 Runtime (see Troubleshooting if the map does not open).

### Review & publish
Use these tools after processing to inspect results and export deliverables.

<a href="images/overview_review_and_report.png"><img src="images/overview_review_and_report.png" style="max-height:340px; width:auto;"></a>

- **Asset map** – opens the interactive asset layer viewer.
  - Use when: you want to inspect layers and quickly iterate on styling.

<a href="images/ui_asset_map_view.png"><img src="images/ui_asset_map_view.png" style="max-height:320px; width:auto;"></a>

This screenshot shows the asset-map viewer for interactive inspection of asset layers.

- **Results map** – opens the maps overview.
  - Use when: you want to review basemaps/background layers together with processed outputs.

<a href="images/ui_map_overview.png"><img src="images/ui_map_overview.png" style="max-height:320px; width:auto;"></a>

This screenshot shows the results-map overview used to review processed layers and map background context.

- **Compare study areas** – opens the study-group dashboard.
  - Use when: you want a side-by-side view of analysis groups and their summary metrics.
  - Requires: **Analysis design** + **Process** (with **Analysis** enabled).

<a href="images/ui_analysis_present.png"><img src="images/ui_analysis_present.png" style="max-height:320px; width:auto;"></a>

This screenshot shows the analysis comparison helper used to compare selected study areas side-by-side.

- **Report engine** – opens the report tool.
  - Use when: you want a shareable document based on the latest processed outputs.
  - What it does: lets you select report sections and exports a Word report (`.docx`) into `output/reports/`.

<a href="images/ui_report_generate.png"><img src="images/ui_report_generate.png" style="max-height:320px; width:auto;"></a>

This screenshot shows the report generator where report sections are selected before export to Word.

# Status tab
The Status tab replaces the old “Statistics and help” screen. It now only shows live counters, timestamps, and quick links. Every workflow action updates the counters automatically.

<a href="images/ui_mesa_desktop_tab2.png"><img src="images/ui_mesa_desktop_tab2.png" style="max-height:340px; width:auto;"></a>

- **Traffic-light counters** – show import status per data type.
- **Last run timestamps** – reflect processing events written to `config.ini`.
- **Helper links** – the circled `i` icons still send you to the relevant wiki page (this document, Quickstart, etc.).

# Config + tuning + data management tabs
Use these tabs whenever global settings, processing tuning, backup/restore, or cleanup actions are needed.

<a href="images/ui_mesa_desktop_tab3.png"><img src="images/ui_mesa_desktop_tab3.png" style="max-height:340px; width:auto;"></a>

| Action | Purpose |
| --- | --- |
| **Edit config** | Launches `config.ini` editor (global switches, default theme, logging). |
| **Tune processing** | Evaluates current processing keys against hardware-based advice and lets you commit suggested changes. |
| **Backup / restore** | Create a ZIP backup of `input/`, `output/`, and `config.ini`, or restore from a previous backup (Manage MESA data tab). |
| **Edit geocodes** | Rename grid layers, add documentation text per area set. |

<a href="images/ui_config_edit.png"><img src="images/ui_config_edit.png" style="max-height:320px; width:auto;"></a>

This screenshot shows the config editor for adjusting global project and runtime settings.

### Tune processing (evaluate first, then commit)

Use **Tune processing** when you want safer, guided tuning of processing parameters.

<a href="images/ui_mesa_desktop_tab4.png"><img src="images/ui_mesa_desktop_tab4.png" style="max-height:340px; width:auto;"></a>

- Press **Evaluate** to compare values only (no file write yet).
- The comparison shows **Current settings** on the left and **Advised settings** on the right.
- Rows with suggested changes are highlighted and marked as suggested.
- Press **Commit changes** to write advised values to `config.ini`.
- **Commit changes** stays disabled until evaluation is complete and at least one change is suggested.
- Use **Restore previous tuning** to roll back to the values saved in the latest tuning backup.

<a href="images/ui_backup_restore.png"><img src="images/ui_backup_restore.png" style="max-height:320px; width:auto;"></a>

This screenshot shows the backup/restore helper for creating snapshots and restoring prior project states.

<a href="images/ui_geocode_group_edit.png"><img src="images/ui_geocode_group_edit.png" style="max-height:320px; width:auto;"></a>

This screenshot shows the geocode-group editor used to maintain geocode labels and descriptions.

<a href="images/ui_mesa_desktop_tab5.png"><img src="images/ui_mesa_desktop_tab5.png" style="max-height:340px; width:auto;"></a>

This screenshot shows the **Manage MESA data** tab where backup/restore and clear-output actions are launched.

Asset and atlas metadata editing lives under **Workflows → Configure processing (step 2)** (**Edit assets** / **Edit atlas**).

# About tab
The About tab is split into **About MESA** and **About your system**. The system pane shows a hardware/profile snapshot pulled from `output/geoparquet/tbl_system_capabilities.parquet` (created automatically on first run).

<a href="images/ui_mesa_desktop_tab6.png"><img src="images/ui_mesa_desktop_tab6.png" style="max-height:340px; width:auto;"></a>

# Logging of activities
The background console (“Log output”) remains the main place to follow progress. It highlights the helper tool being launched and writes de-duplicated messages into `log.txt`.

<a href="images/placeholder_log_output.png"><img src="images/placeholder_log_output.png" style="max-height:340px; width:auto;"></a>

Tips:
- Read the console when a workflow appears idle; imports and processing will stream status lines there before Status tab updates.
- Errors and progress messages are written to `log.txt` in the workspace folder.

# Parameter setup (Sensitivity & Index)
The parameters UI now groups both sensitivity and index design in one place, with Excel round-tripping standard for all tables.

### Sensitivity parameters
Use the sensitivity grid to control how assets contribute to per-cell and per-segment sensitivity.

<a href="images/placeholder_parameters_sensitivity.png"><img src="images/placeholder_parameters_sensitivity.png" style="max-height:340px; width:auto;"></a>

- **Categories**: define named sensitivity classes (e.g., Low/Medium/High) and thresholds.
- **Weights**: adjust per-asset weights to tune influence on the aggregated sensitivity.
- **Visibility**: enable/disable assets for sensitivity calculations without removing data.

### Index parameters
Index design controls how the composite index is assembled from component metrics.

<a href="images/placeholder_parameters_index.png"><img src="images/placeholder_parameters_index.png" style="max-height:340px; width:auto;"></a>

- **Components**: list and document index inputs (e.g., exposure, value, condition).
- **Normalisation**: choose scaling method (min–max, z-score) before weighting.
- **Weights**: set per-component weights; the UI shows the resulting contribution.

### Excel round-tripping
- **Save all to Excel** exports sensitivity and index tables to an `.xlsx` workbook.
- **Load all from Excel** imports updated values from an `.xlsx` workbook.
- After loading from Excel, use Save in the window to persist values to the shared GeoParquet store under `output/geoparquet/`.

# Processing
Processing runs from the unified **Process** tool inside Workflows. Runtime depends on:
- Geometry count (assets, grids, line segments).
- Machine specs (CPU, available RAM ≥16 GB recommended).
- Grid resolution (100×100 m is 100× heavier than 1×1 km).

<a href="images/process.png"><img src="images/process.png" style="max-height:340px; width:auto;"></a>

# Line segmentation workflow
The line workflow buffers imported lines and splits them into analysis-ready segments. Buffers and segment lengths are configured in **Workflows → Prepare data → Line assets** before running **Workflows → Run processing → Process** with **Lines** enabled. The resulting polygons are combined with assets to compute sensitivity per segment (useful for coastlines, pipelines, and transport corridors).

<a href="images/segments.png"><img src="images/segments.png" style="max-height:340px; width:auto;"></a>

# Deprecated / removed screens
- **Register tab** – removed in MESA 5.
- **Legacy import wizards** – replaced by the grouped Workflows buttons that launch the same steps directly.
- **Old screenshots** – retained where still accurate; helper gallery above contains fresh captures from 2026-02-15.
# MESA 5 desktop overview

The MESA 5 desktop launcher opens on **Workflows** and organizes the project into four practical phases: prepare data, configure the project, run processing, and review results. The desktop and the embedded helper windows share a PySide6-based visual style.

> **Screenshots are being refreshed.** The captions describe the current build; some images may temporarily show the previous tab layout while new captures are produced.

The launcher has five tabs:

- **Workflows** - launch the per-phase tools
- **Status** - read project counters, recent activity, and headline metrics
- **Manage data** - back up, restore, clear output, publish to GeoNode
- **Config** - edit `config.ini` directly; also opens the **Tune processing** popup
- **About** - build information and system profile

<a href="images/ui_workflows.png"><img src="images/ui_workflows.png" style="max-height:380px; width:auto;"></a>

This screenshot shows the main desktop on the **Workflows** tab.

<a href="images/ui_status.png"><img src="images/ui_status.png" style="max-height:320px; width:auto;"></a>

This screenshot shows the **Status** tab.

<a href="images/ui_manage.png"><img src="images/ui_manage.png" style="max-height:320px; width:auto;"></a>

This screenshot shows the **Manage data** tab.

<a href="images/ui_config.png"><img src="images/ui_config.png" style="max-height:320px; width:auto;"></a>

This screenshot shows the **Config** tab.

<a href="images/ui_about.png"><img src="images/ui_about.png" style="max-height:320px; width:auto;"></a>

This screenshot shows the **About** tab.

## Workflows tab

The launcher opens on **Workflows**. Buttons are grouped by project phase.

### Prepare data (step 1)

Use these actions when source data has changed or must be created.

<a href="images/overview_prepare_data.png"><img src="images/overview_prepare_data.png" style="max-height:340px; width:auto;"></a>

- **Assets** - import area assets from `input/asset/` and maintain asset-group metadata. The Import tab has two convenience options on by default: **Dissolve adjacent polygons** (merges touching polygons that share identical attributes, removing source-grid moiré) and automatic buffering of point and line inputs using `default_point_buffer_m` / `default_line_buffer_m` so zero-area features still contribute to processing.
- **Geocodes** - import geocode layers or generate supported grids used by analysis and reporting.
- **Atlas** - import or create atlas polygons and maintain atlas page metadata. The helper now surfaces existing atlas state on open, asks before overwriting, and includes a **Delete** action for the current atlas.

<a href="images/ui_asset_manage.png"><img src="images/ui_asset_manage.png" style="max-height:320px; width:auto;"></a>

<a href="images/ui_geocode_create.png"><img src="images/ui_geocode_create.png" style="max-height:320px; width:auto;"></a>

<a href="images/ui_atlas_manage.png"><img src="images/ui_atlas_manage.png" style="max-height:320px; width:auto;"></a>

### Configure (step 2)

Use these tools before heavy runs.

<a href="images/overview_configure_analysis.png"><img src="images/overview_configure_analysis.png" style="max-height:340px; width:auto;"></a>

- **Parameters** - adjust processing rules such as weights, thresholds, and related setup values.
- **Lines** - import and edit line datasets such as transport, rivers, utilities, or coastlines. Lines are configuration-stage rather than prep-stage because they only matter when the line analysis is enabled.
- **Analysis** - define study-area polygons and named analysis groups.

<a href="images/ui_processing_setup.png"><img src="images/ui_processing_setup.png" style="max-height:320px; width:auto;"></a>

<a href="images/ui_processing_setup_indexes.png"><img src="images/ui_processing_setup_indexes.png" style="max-height:320px; width:auto;"></a>

<a href="images/ui_line_manage.png"><img src="images/ui_line_manage.png" style="max-height:320px; width:auto;"></a>

<a href="images/ui_analysis_setup.png"><img src="images/ui_analysis_setup.png" style="max-height:320px; width:auto;"></a>

### Process (step 3)

Use **Process** to run heavy computation and refresh outputs.

<a href="images/overview_run_processing.png"><img src="images/overview_run_processing.png" style="max-height:340px; width:auto;"></a>

- **Process** opens the unified processing runner.
- The runner can execute, in order:
  1. **Data processing** - prep, intersect, flatten, and **backfill** as independent numbered sub-stages
  2. **Tiles processing**
  3. **Lines processing**
  4. **Analysis processing**
- Each materially-costly stage has its own checkbox in the run grid, so any one of them can be re-run without forcing the others to repeat. The intended workflow is to run the full pipeline once and then switch to **Advanced** for selective re-runs after parameter changes — see [[Advanced#iterative-workflow-full-run-first-then-re-run-only-what-changed|Advanced → Iterative workflow]] for the per-stage cookbook.
- A **Normal / Advanced** toggle at the top of the runner keeps the default view simple. Switch to **Advanced** to expose per-stage selectors, the directional run-order header row, and the sliver-cleanup option.
- Status text shows numbered stage progress and includes rerun guidance when individual stages have already completed.
- **Progress map** is launched from inside the processing runner, not from the main Workflows tab.
- Worker counts for each stage are decided at runtime by the auto-tune step (see the `[auto-tune]` block at the top of the run log) unless you have set explicit values in `config.ini`.

<a href="images/ui_processing_pipeline_run.png"><img src="images/ui_processing_pipeline_run.png" style="max-height:320px; width:auto;"></a>

### Results (step 4)

Use these tools after processing.

<a href="images/overview_review_and_report.png"><img src="images/overview_review_and_report.png" style="max-height:340px; width:auto;"></a>

- **Asset map** - inspect asset layers and supporting data.
- **Results map** - review processed outputs together with basemaps/background layers.
- **Compare study areas** - compare analysis groups side by side.
- **Report engine** - create a Word report from the latest results. Index maps now include legends, area maps are scaled down with explanatory text per section, atlas tile maps show the full atlas grid as context, and each atlas tile heading begins on a fresh page. *First run on a new AOI is noticeably slower because basemap tiles are downloaded from OpenStreetMap and cached under `output/tile_cache/`; later runs over the same area are much quicker — see [[Advanced]] for the cache lifetime and tips.*

<a href="images/ui_asset_map_view.png"><img src="images/ui_asset_map_view.png" style="max-height:320px; width:auto;"></a>

<a href="images/ui_map_overview.png"><img src="images/ui_map_overview.png" style="max-height:320px; width:auto;"></a>

<a href="images/ui_analysis_present.png"><img src="images/ui_analysis_present.png" style="max-height:320px; width:auto;"></a>

<a href="images/ui_report_generate.png"><img src="images/ui_report_generate.png" style="max-height:320px; width:auto;"></a>

## Status tab

The **Status** tab is the lightweight monitoring view. The top row pairs **Status and help** (a checklist of project gaps and next-step hints) with **Recent activity** (the last few pipeline events with their durations and timestamps). The bottom row holds four metrics boxes:

- **Objects per geocode** - feature counts per geocode layer
- **Assets overview** - imported assets, their total area, and group counts
- **Lines** - imported line counts and total length
- **Results metrics** - row counts for `tbl_stacked` (analysis) and `tbl_flat` (presentation)

<a href="images/ui_status.png"><img src="images/ui_status.png" style="max-height:340px; width:auto;"></a>

## Manage data tab

Use **Manage data** for project-state operations and external publication.

<a href="images/ui_manage.png"><img src="images/ui_manage.png" style="max-height:340px; width:auto;"></a>

- **Backup and restore**
  - **Create backup** saves `input/`, `output/`, and `config.ini` into one ZIP archive. The save dialog suggests a timestamped filename but lets you change folder and filename before writing.
  - **Restore backup** replaces the current project state with a selected backup ZIP.
- **Clear generated data**
  - **Clear output** removes everything in `output/` while keeping source inputs and configuration intact.
- **Publish to GeoNode**
  - **Publish** opens a popup that publishes selected MESA layers (sensitivity geocode layers and supporting tables) to a GeoNode 5 server using OAuth2. The popup detects pre-existing layer names and lets you replace or skip per layer; partial runs and cancellation are supported.

<a href="images/ui_backup_restore.png"><img src="images/ui_backup_restore.png" style="max-height:320px; width:auto;"></a>

<a href="images/ui_geonode_publish_popup.png"><img src="images/ui_geonode_publish_popup.png" style="max-height:320px; width:auto;"></a>

## Config tab

The **Config** tab is a direct text editor for `config.ini`.

- **Reload** reloads the file from disk.
- **Save** writes the edited text back to `config.ini`.
- **Tune processing…** opens a popup that compares current processing settings against values derived from this computer's CPU and RAM, and lets you commit the recommended values to `config.ini`. Tune processing was previously a top-level tab; it now lives behind a deliberate click so the worker / RAM / batch settings it mutates aren't encountered casually while reading the regular config.

<a href="images/ui_config.png"><img src="images/ui_config.png" style="max-height:320px; width:auto;"></a>

### Tune processing popup

<a href="images/ui_tune_processing_popup.png"><img src="images/ui_tune_processing_popup.png" style="max-height:340px; width:auto;"></a>

- **Evaluate** compares current values with advised values based on detected CPU and RAM.
- **Commit changes** writes the advised values into `config.ini`.
- **Restore previous tuning** restores the last saved pre-tuning values.

The comparison table shows current values, advised values, and whether a change is suggested.

## About tab

The launcher itself simply reads **MESA 5**. The **About** tab is where the full build picture lives:

- **Build context** - for packaged distributions this includes the build timestamp and related metadata; when running from source the launcher additionally appends a short Git SHA (`MESA 5 (dev abcdef0)`) so it is obvious which checkout is in use.
- **Your system** - a system profile populated from `output/geoparquet/tbl_system_capabilities.parquet` or live-collected on first launch. The platform line uses friendly names — Windows 11 hosts read as "Windows 11 build NNNNN" rather than the kernel-level "Windows-10".

<a href="images/ui_about.png"><img src="images/ui_about.png" style="max-height:340px; width:auto;"></a>

## Logging and progress

MESA writes operational messages to `log.txt` in the workspace folder.

- The processing runner also shows live log output in its own window.
- Longer runs can be followed with the **Progress map** launched from the process runner.
- Errors and warnings are written to `log.txt` even when a helper window is closed.

<a href="images/placeholder_log_output.png"><img src="images/placeholder_log_output.png" style="max-height:340px; width:auto;"></a>

## Parameters helper

The **Parameters** helper combines the main sensitivity and index-weight setup used by processing. It opens with two tabs: **Sensitivity** (per-asset-group importance and susceptibility) and **Index weights** (per-class importance weights and per-product sensitivity weights).

<a href="images/ui_processing_setup.png"><img src="images/ui_processing_setup.png" style="max-height:340px; width:auto;"></a>

<a href="images/ui_processing_setup_indexes.png"><img src="images/ui_processing_setup_indexes.png" style="max-height:340px; width:auto;"></a>

Typical tasks there include:

- maintaining importance and susceptibility per asset group on the **Sensitivity** tab
- tuning the per-class importance weights and per-product sensitivity weights on the **Index weights** tab — each frame carries an **(i)** icon that links to the matching section of the [[Indexes]] wiki page
- importing/exporting parameter tables through Excel where supported by the helper

The **Index weights** tab also includes a **Tuning tips** callout (set a weight to 0 to filter, raise one to emphasise, keep flat to defer to the input class numbers) and an **OWA index — no tunable input** explainer so users do not expect to find OWA controls. OWA is computed automatically from the same sensitivity counts using a precautionary "worst-first" rule.

## Deprecated or removed screens

- The old **Register** tab is gone in MESA 5.
- **Tune processing** is no longer a top-level tab — it is a popup launched from the **Config** tab.
- **Publish to GeoNode** is no longer a top-level tab — it is a popup launched from the **Manage data** tab.
- The old launcher naming/documentation around `mesa_qt.py` is obsolete; the canonical launcher is `mesa.py`.
- Older Tk/ttkbootstrap wording may still appear in historical notes, but the current desktop is PySide6-based.

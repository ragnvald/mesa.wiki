# MESA 5 desktop overview

The current MESA 5 desktop opens on **Workflows** and organizes the project into four practical phases: prepare data, configure the project, run processing, and review results. The text in this page reflects the current launcher and helper layout. Screenshot files are refreshed separately.

The desktop and the embedded helper windows now use a shared PySide6-based visual style. The launcher tabs are:

- **Workflows**
- **Status**
- **Config**
- **Tune processing**
- **Manage MESA data**
- **About**

<a href="images/ui_mesa_desktop.png"><img src="images/ui_mesa_desktop.png" style="max-height:380px; width:auto;"></a>

This screenshot shows the main desktop on the **Workflows** tab.

<a href="images/ui_mesa_desktop_tab2.png"><img src="images/ui_mesa_desktop_tab2.png" style="max-height:320px; width:auto;"></a>

This screenshot shows the **Status** tab.

<a href="images/ui_mesa_desktop_tab3.png"><img src="images/ui_mesa_desktop_tab3.png" style="max-height:320px; width:auto;"></a>

This screenshot shows the **Config** tab.

<a href="images/ui_mesa_desktop_tab4.png"><img src="images/ui_mesa_desktop_tab4.png" style="max-height:320px; width:auto;"></a>

This screenshot shows the **Tune processing** tab.

<a href="images/ui_mesa_desktop_tab5.png"><img src="images/ui_mesa_desktop_tab5.png" style="max-height:320px; width:auto;"></a>

This screenshot shows the **Manage MESA data** tab.

<a href="images/ui_mesa_desktop_tab6.png"><img src="images/ui_mesa_desktop_tab6.png" style="max-height:320px; width:auto;"></a>

This screenshot shows the **About** tab.

## Workflows tab

The launcher opens on **Workflows**. Buttons are grouped by project phase.

### Prepare data (step 1)

Use these actions when source data has changed or must be created.

<a href="images/overview_prepare_data.png"><img src="images/overview_prepare_data.png" style="max-height:340px; width:auto;"></a>

- **Assets** - import area assets from `input/asset/` and maintain asset-group metadata. The Import tab has two convenience options on by default: **Dissolve adjacent polygons** (merges touching polygons that share identical attributes, removing source-grid moiré) and automatic buffering of point and line inputs using `default_point_buffer_m` / `default_line_buffer_m` so zero-area features still contribute to processing.
- **Geocodes** - import geocode layers or generate supported grids used by analysis and reporting.
- **Lines** - import and edit line datasets such as transport, rivers, utilities, or coastlines.
- **Atlas** - import or create atlas polygons and maintain atlas page metadata.

<a href="images/ui_asset_manage.png"><img src="images/ui_asset_manage.png" style="max-height:320px; width:auto;"></a>

<a href="images/ui_geocode_create.png"><img src="images/ui_geocode_create.png" style="max-height:320px; width:auto;"></a>

<a href="images/ui_line_manage.png"><img src="images/ui_line_manage.png" style="max-height:320px; width:auto;"></a>

<a href="images/ui_atlas_manage.png"><img src="images/ui_atlas_manage.png" style="max-height:320px; width:auto;"></a>

### Configure (step 2)

Use these tools before heavy runs.

<a href="images/overview_configure_analysis.png"><img src="images/overview_configure_analysis.png" style="max-height:340px; width:auto;"></a>

- **Parameters** - adjust processing rules such as weights, thresholds, and related setup values.
- **Analysis** - define study-area polygons and named analysis groups.

<a href="images/ui_processing_setup.png"><img src="images/ui_processing_setup.png" style="max-height:320px; width:auto;"></a>

<a href="images/ui_analysis_setup.png"><img src="images/ui_analysis_setup.png" style="max-height:320px; width:auto;"></a>

### Process (step 3)

Use **Process** to run heavy computation and refresh outputs.

<a href="images/overview_run_processing.png"><img src="images/overview_run_processing.png" style="max-height:340px; width:auto;"></a>

- **Process** opens the unified processing runner.
- The runner can execute:
  - **Data processing** (Prep / Intersect / Flatten as independent sub-stages)
  - **Tiles processing**
  - **Lines processing**
  - **Analysis processing**
- A **Normal / Advanced** toggle at the top of the runner keeps the default view simple. Switch to **Advanced** to expose per-stage selectors and the sliver-cleanup option.
- **Progress map** is launched from inside the processing runner, not from the main Workflows tab.
- Worker counts for each stage are decided at runtime by the new auto-tune step (see the `[auto-tune]` block at the top of the run log) unless you have set explicit values in `config.ini`.

<a href="images/ui_processing_pipeline_run.png"><img src="images/ui_processing_pipeline_run.png" style="max-height:320px; width:auto;"></a>

### Results (step 4)

Use these tools after processing.

<a href="images/overview_review_and_report.png"><img src="images/overview_review_and_report.png" style="max-height:340px; width:auto;"></a>

- **Asset map** - inspect asset layers and supporting data.
- **Results map** - review processed outputs together with basemaps/background layers.
- **Compare study areas** - compare analysis groups side by side.
- **Report engine** - create a Word report from the latest results.

<a href="images/ui_asset_map_view.png"><img src="images/ui_asset_map_view.png" style="max-height:320px; width:auto;"></a>

<a href="images/ui_map_overview.png"><img src="images/ui_map_overview.png" style="max-height:320px; width:auto;"></a>

<a href="images/ui_analysis_present.png"><img src="images/ui_analysis_present.png" style="max-height:320px; width:auto;"></a>

<a href="images/ui_report_generate.png"><img src="images/ui_report_generate.png" style="max-height:320px; width:auto;"></a>

## Status tab

The **Status** tab is the lightweight monitoring view. It shows:

- project counters
- recent timestamps
- quick links
- summary information derived from current outputs

<a href="images/ui_mesa_desktop_tab2.png"><img src="images/ui_mesa_desktop_tab2.png" style="max-height:340px; width:auto;"></a>

## Config tab

The **Config** tab is a direct editor for `config.ini`.

- **Reload** reloads the file from disk
- **Save** writes the edited text back to `config.ini`

<a href="images/ui_config_edit.png"><img src="images/ui_config_edit.png" style="max-height:320px; width:auto;"></a>

## Tune processing tab

Use **Tune processing** when you want guided tuning of performance-related processing settings.

<a href="images/ui_mesa_desktop_tab4.png"><img src="images/ui_mesa_desktop_tab4.png" style="max-height:340px; width:auto;"></a>

- **Evaluate** compares current values with advised values based on detected CPU and RAM
- **Commit changes** writes the advised values into `config.ini`
- **Restore previous tuning** restores the last saved pre-tuning values

The comparison table shows current values, advised values, and whether a change is suggested.

## Manage MESA data tab

Use **Manage MESA data** for project-state operations.

<a href="images/ui_mesa_desktop_tab5.png"><img src="images/ui_mesa_desktop_tab5.png" style="max-height:340px; width:auto;"></a>

- **Create backup** saves `input/`, `output/`, and `config.ini` into one ZIP archive
- **Restore backup** replaces the current project state with a selected backup ZIP
- **Clear output** removes generated output data while keeping source inputs and configuration

<a href="images/ui_backup_restore.png"><img src="images/ui_backup_restore.png" style="max-height:320px; width:auto;"></a>

## About tab

The **About** tab has two main purposes:

- describe the current MESA build (the version banner shows `5.0 Build YYYY-MM-DD HH:MM` for packaged distributions)
- show a system profile under **Your system**, populated from `output/geoparquet/tbl_system_capabilities.parquet` or live-collected on first launch

The platform line uses friendly names — Windows 11 hosts read as "Windows 11 build NNNNN" rather than the kernel-level "Windows-10".

<a href="images/ui_mesa_desktop_tab6.png"><img src="images/ui_mesa_desktop_tab6.png" style="max-height:340px; width:auto;"></a>

## Logging and progress

MESA writes operational messages to `log.txt` in the workspace folder.

- The processing runner also shows live log output in its own window.
- Longer runs can be followed with the **Progress map** launched from the process runner.
- Errors and warnings are written to `log.txt` even when a helper window is closed.

<a href="images/placeholder_log_output.png"><img src="images/placeholder_log_output.png" style="max-height:340px; width:auto;"></a>

## Parameters helper

The **Parameters** helper combines the main sensitivity and index-weight setup used by processing.

<a href="images/placeholder_parameters_sensitivity.png"><img src="images/placeholder_parameters_sensitivity.png" style="max-height:340px; width:auto;"></a>

<a href="images/placeholder_parameters_index.png"><img src="images/placeholder_parameters_index.png" style="max-height:340px; width:auto;"></a>

Typical tasks there include:

- maintaining sensitivity values
- maintaining index-weight values
- importing/exporting parameter tables through Excel where supported by the helper

## Deprecated or removed screens

- The old **Register** tab is gone in MESA 5.
- The old launcher naming/documentation around `mesa_qt.py` is obsolete; the canonical launcher is `mesa.py`.
- Older Tk/ttkbootstrap wording may still appear in historical notes, but the current desktop is PySide6-based.

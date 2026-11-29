# MESA 5 desktop overview

The MESA 5 desktop launcher opens on **Workflows** and organizes the project into four practical phases: prepare data, configure the project, run processing, and review results. The desktop and the embedded helper windows share a PySide6-based visual style.

> **Screenshots were refreshed for MESA 5.7.** A few images that cannot be captured automatically are marked as pending; the text describes the current build.

The launcher has six tabs (Welcome was added in MESA 5.1):

- **Welcome** - project name and short description form; first thing a fresh checkout sees
- **Workflows** - launch the per-phase tools
- **Status** - read project counters, recent activity, and headline metrics
- **Manage data** - store and restore packages, clear output, delete all data, publish to GeoNode
- **Config** - edit `config.ini` directly; also opens the **Tune processing** popup
- **About** - build information, system profile, and the **Credits…** dialog

<a href="images/ui_welcome.png"><img src="images/ui_welcome.png" style="max-height:380px; width:auto;"></a>

This screenshot shows the main desktop on the **Welcome** tab (the first tab a fresh launcher opens on).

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

## Behaviour shared by all windows

A few things work the same way everywhere, from MESA 5.7:

- **Exit is in the top-right corner** of every window — in the tab bar where a window has tabs, otherwise on a row at the top.
- **Unsaved changes are never dropped silently.** If you close a window, press Reload, or start something that would replace what you are editing, MESA asks **Save / Discard / Cancel**. Cancel is the default, so Enter keeps you where you are.
- **One highlighted button per window** marks the main action (Process, Create report, Save). Buttons that delete or replace data are tinted red and ask for confirmation, with the safe answer as the default.
- **A job that is running cannot be started again.** Its buttons are greyed out until it finishes.

<!-- ui_unsaved_changes_dialog.png — the Save / Discard / Cancel prompt. -->
<a href="images/ui_unsaved_changes_dialog.png"><img src="images/ui_unsaved_changes_dialog.png" style="max-height:200px; width:auto;"></a>

## Welcome tab

The launcher opens on **Welcome** the first time you start MESA against a fresh workspace. It contains two things:

- a short paragraph explaining what MESA does and that all processing is local
- a **This project** form with a **Project name** and an **About this project** text area

Saving writes the values into `output/geoparquet/tbl_project_info.parquet` (created automatically) alongside a `last saved` timestamp, and reveals a **Continue to Workflows →** button so the form does not need to be visited again. The same parquet also stores asset-import provenance (path / UTC / layer count), which the **Assets** helper reads and writes; the Welcome save merges existing fields rather than clobbering them.

<a href="images/ui_welcome.png"><img src="images/ui_welcome.png" style="max-height:340px; width:auto;"></a>

## Workflows tab

The launcher opens on **Workflows** in subsequent sessions. Buttons are grouped by project phase.

### Prepare data (step 1)

Use these actions when source data has changed or must be created.

<a href="images/overview_prepare_data.png"><img src="images/overview_prepare_data.png" style="max-height:340px; width:auto;"></a>

- **Assets** - import area assets from `input/asset/` and maintain asset-group metadata. The Import tab has two convenience options on by default: **Dissolve adjacent polygons** (merges touching polygons that share identical attributes, removing source-grid moiré) and automatic buffering of point and line inputs using `default_point_buffer_m` / `default_line_buffer_m` so zero-area features still contribute to processing. The **Edit** tab shows a provenance line above the form (`Imported from: <path> · <utc> · N layer(s)`) so it is always clear which `input/asset/` folder the current parameter rows came from after multiple re-imports. From 5.7 **Upload assets** copies `.gpkg`, `.shp` or `.parquet` files from anywhere on disk into the asset folder and offers to import them (the folder import is now labelled **Import assets from folder**), and **Delete asset** on the Edit tab removes one asset group and its objects from the project while leaving the source file in place.
- **Geocodes** - import geocode layers or generate supported grids used by analysis and reporting. **Suggest H3** / **Suggest QDGC** take a min/max cell size in metres and list the levels that match. From 5.6 each matching level arrives as its own **checkbox**, all ticked; untick the ones you do not want and **Generate** builds only the rest. A wide range matches many levels — 50 m to 50 km spans R4 to R10 — so this is usually a trim rather than a pick. Unticking everything disables Generate. Generated grids are named with a two-digit level — `H3_R07`, `QDGC_L06`, `H3_R10` — so they list in level order *(5.7)*.
- **Atlas** - import or create atlas polygons and maintain atlas page metadata. The helper now surfaces existing atlas state on open, asks before overwriting, and includes a **Delete** action for the current atlas.

<a href="images/ui_asset_manage.png"><img src="images/ui_asset_manage.png" style="max-height:320px; width:auto;"></a>

<a href="images/ui_geocode_create.png"><img src="images/ui_geocode_create.png" style="max-height:320px; width:auto;"></a>

<a href="images/ui_atlas_manage.png"><img src="images/ui_atlas_manage.png" style="max-height:320px; width:auto;"></a>

### Configure (step 2)

Use these tools before heavy runs.

<a href="images/overview_configure_analysis.png"><img src="images/overview_configure_analysis.png" style="max-height:340px; width:auto;"></a>

- **Parameters** - adjust processing rules such as weights, thresholds, and related setup values.
- **Lines** - import and edit line datasets such as transport, rivers, utilities, or coastlines. Lines are configuration-stage rather than prep-stage because they only matter when the line analysis is enabled.
- **Study areas** (the *Analysis* setup) - define named study areas, each made up of one or more polygons, for the Analysis stage and the report.
- **Classification** - decide whether Classification runs as part of Process, and with which settings. The window opens with a tick box, **Run Classification as part of Process**, which is **off by default** *(5.7)*: Classification is the slowest stage MESA has, so it only joins a run when you ask for it. The settings below the tick grey out while it is off but keep their values. See [Classification](Segmentation-and-clustering#3-classification-segmentation_runpy).

<!-- ui_segmentation_setup.png — Configure → Classification, showing the opt-in tick box. -->
<a href="images/ui_segmentation_setup.png"><img src="images/ui_segmentation_setup.png" style="max-height:320px; width:auto;"></a>

Lines and study areas open in the **Special focus** window, as the tabs **Lines** and **Study areas**. From 5.7 the two tabs work the same way:

- **Toolbar:** Home, **Save**, **Discard**, Import. Nothing is written until you click **Save**; **Discard** goes back to what was last saved. Finishing a new line or pressing **Apply shape** changes the item in the editor only. While there is something to save, the Save button is highlighted and reads **Save changes**, a *Not saved yet* badge shows beside it, and closing the window or switching tab asks what to do with the changes.
- **Left:** the list of lines (or of the polygons in the chosen study area), the buttons **New**, **Edit shape** and **Delete**, and the form for the selected item. Click an item in the list or on the map to select it; everything stays visible and the selected item is drawn heavier.
- **Adding:** click **New line** / **New polygon** (or the drawing icon on the map), click the points on the map, and finish with **Enter** or a double-click; **Esc** cancels. A banner on the map shows this while you draw. The new item is selected and the cursor is in its title.
- **Changing a shape:** select the item, click **Edit shape**, drag the points, then **Apply shape** or **Cancel shape**.

**Process and the report use saved data only.** If you edit a study area after the Analysis stage has run, the tab, the report and *Compare study areas* all say that it was edited after its last run; run Process (Analysis) again to bring the figures in line.

On the Study areas tab a *study area* is the named group you choose at the top, and its *polygons* are listed below it. Deleting a polygon or a study area also removes its results when you save.

On the Lines tab, **Import** replaces all lines with the files in `input/lines` — like every other change it only takes effect when you save. A line saved without a segment length or width gets the configured defaults, since the Lines stage would otherwise skip it.

The maps on both tabs behave consistently: each opens zoomed to the **geocode area** — the extent of your geocode layer, not the drawn lines — and draws a light **bounding box** around that area so you always see where the data sits. The Analysis area box is faint so map detail and features underneath stay readable, and the **Home** button re-frames the geocode area at any time.

<a href="images/ui_processing_setup.png"><img src="images/ui_processing_setup.png" style="max-height:320px; width:auto;"></a>

<a href="images/ui_line_manage.png"><img src="images/ui_line_manage.png" style="max-height:320px; width:auto;"></a>

<a href="images/ui_analysis_setup.png"><img src="images/ui_analysis_setup.png" style="max-height:320px; width:auto;"></a>

### Process (step 3)

Use **Process** to run heavy computation and refresh outputs.

<a href="images/overview_run_processing.png"><img src="images/overview_run_processing.png" style="max-height:340px; width:auto;"></a>

- **Process** opens the unified processing runner.
- The runner can execute, in order, nine numbered stages *(5.7 numbering)*:
  1. **Prep** - workspace and status
  2. **Intersect** - builds the analysis table `tbl_stacked`
  3. **Flatten** - builds the presentation table `tbl_flat`
  4. **Segment** - builds `tbl_segmentation`
  5. **Classification** - only when switched on under Configure → Classification
  6. **Tiles** - the MBTiles the Maps window shows
  7. **QGIS project** - writes `qgis/mesa_results.qgz`; needs only `tbl_flat`, so it can run without Tiles *(new in 5.7)*
  8. **Lines**
  9. **Analysis** - study areas

  The **Backfill** stage of earlier versions is gone: cell area is no longer copied into every row of the analysis table (see [[Mesa-changelog-overview]]).
- **Segment** (stage 4) builds a per-geocode-layer segmentation of the analysis result into `tbl_segmentation`: an **overlap-signature typology** — cells are grouped by the *set* of sensitivity codes A–E that co-occur in them (e.g. `B+C+D+E`). This is the only Segment mode; it is deterministic and tuning-free. The former algorithmic clustering was **retired and replaced by the [Classification tool](Segmentation-and-clustering#3-classification-segmentation_runpy)** (Configure → Classification, shown on the **Classifications** tab in Maps). A geocode-group multi-select chooses which layers to segment (default `basic_mosaic`); the results show on the **Segmentation** tab of the **Maps** window and in the report engine. Segment is on by default when data is available — see [[Mesa-changelog-overview]]. The mathematics of both facilities is in [[Segmentation-and-clustering]].
- Each materially-costly stage has its own checkbox in the run grid, so any one of them can be re-run without forcing the others to repeat. The intended workflow is to run the full pipeline once and then switch to **Advanced** for selective re-runs after parameter changes — see [Advanced → Iterative workflow](Advanced#iterative-workflow-full-run-first-then-re-run-only-what-changed) for the per-stage cookbook.
- A **Normal / Advanced** toggle at the top of the runner keeps the default view simple. Switch to **Advanced** to expose per-stage selectors, the directional run-order header row, and the sliver-cleanup option.
- Status text shows numbered stage progress and includes rerun guidance when individual stages have already completed.
- **Progress map** is launched from inside the processing runner, not from the main Workflows tab.
- Worker counts for each stage are decided at runtime by the auto-tune step (see the `[auto-tune]` block at the top of the run log) unless you have set explicit values in `config.ini`.
- **Cancel** stops the run mid-stage, after asking for confirmation *(5.7)* because the run so far is discarded. A watchdog terminates the active subprocess within ~2 seconds, the inter-stage gates prevent follow-on stages from starting, and the runner finishes on a distinct **RUN CANCELLED** marker rather than sitting at "Cancelling…".
- **Single-instance lock.** Each project holds an exclusive `output/.pipeline.lock` while a run is active. Trying to start a second run on the same project produces a clear "another run is already in progress" message instead of two pipelines silently interleaving in `log.txt`. Different MESA projects can still run in parallel on the same host. Stale locks left by a hard crash are reclaimed automatically.
- **Tiles cleanup when unchecked.** Un-ticking **Tiles** for a re-run deletes existing `.mbtiles` at run start so they cannot silently misalign with the new processing results; the checkbox label surfaces this so the deletion is not a surprise.
- **Self-calibrating progress weights.** The bar's allocation between Data / Tiles / Lines / Analysis is the moving mean of the last five clean completions per stage, stored in `output/geoparquet/tbl_stage_runtime.parquet`. Cancelled and errored runs are filtered out; first-run defaults are still reasonable.

<a href="images/ui_processing_pipeline_run.png"><img src="images/ui_processing_pipeline_run.png" style="max-height:320px; width:auto;"></a>

<!-- ui_processing_pipeline_run_advanced.png — the runner in Advanced mode with the nine numbered stages. -->
<a href="images/ui_processing_pipeline_run_advanced.png"><img src="images/ui_processing_pipeline_run_advanced.png" style="max-height:340px; width:auto;"></a>

### Results (step 4)

Use these tools after processing.

<a href="images/overview_review_and_report.png"><img src="images/overview_review_and_report.png" style="max-height:340px; width:auto;"></a>

- **Maps** - one tabbed window (replacing the former separate *Asset map* and *Results map* viewers) with four tabs:
  - **Overview** - the index / sensitivity MBTiles layers over a basemap, with a small per-class area bar chart. Click a cell to identify it: the popup gives the OWA index, the number of asset groups and objects, the area, and the sensitivity / importance / susceptibility figures. From 5.6 it also lists **which** asset groups the cell contains, by their readable names, under *Asset details* — previously you got the counts but had to leave the map to find out what was actually there.
  - **Segmentation** - the signature zones produced by the Segment stage; empty until a project has a segmentation partition. The **Mode** selector offers **Signatures** — the only live mode, colouring cells by the set of A–E codes they carry — and a legacy **Clusters** option that appears *only* for older projects that still hold algorithmic-cluster results (retired; use the Classifications tab instead). The **Zones** table (bottom-right) is **sortable**: it opens sorted by **Sens** (sensitivity), highest first. Click a column header (Zone, Area km², Cells, Sens, Assets) to sort by it, click again to reverse; an up/down arrow marks the active column, and numeric columns start largest-first. The colour legend follows the table sort, so the legend and the table always read in the same order.
  - **Classifications** - the **types** of sensitivity pattern produced by the [Classification tool](Segmentation-and-clustering#3-classification-segmentation_runpy). Pick a **run**, then **Colour by** *Types* (the categorical type map) or *Certainty* (`p_max`, how firmly each cell belongs to its type). Click a polygon to identify its type, certainty, coverage, top importance×susceptibility bins and, from 5.7, the type's main asset groups. Empty until a Classification run exists.
  - **Assets** - imported asset layers, loaded lazily (none selected at first) so the window opens quickly; AI cartography assigns colours when you turn a group on.

  Shared controls: **Link zoom & pan** keeps all maps framed on the same area as you switch tabs (switching layer within a tab never resets the view), plus an **opacity** slider, a **basemap** selector, floating **layer controls**, and **Export PNG** for the active tab.
- **Compare study areas** - compare analysis groups side by side.
- **Report engine** - create a Word report from the latest results. Tick what the report should contain and press **Create report**. One report is written at a time: pressing the button while one is running shows a message saying so and when it started, and opening the window again brings the existing one forward.
  - **Progress** *(5.7)*: a status line under the bar says which map is being drawn, how many background tiles are being downloaded and roughly how much time is left, for example *Map 14 of 36 (atlas tile), downloading basemap tiles 57 of 212, about 6 min left*. The estimate is rough during the first half minute and settles after that. The first report of a project downloads its background maps and needs a network connection; later reports reuse them.
  - **Content** *(5.7)*: maps fill the width of the page and have colour keys, a heading stays on the page of its map, the table of geocode groups shows the average and total cell area, and the Classification section has a table of the sensitivity types and a figure for each type with an explanation of how to read it. Example lines that Process drew for a project without lines are left out.

<a href="images/ui_combined_map.png"><img src="images/ui_combined_map.png" style="max-height:320px; width:auto;"></a>

<!-- ui_combined_map_segmentation.png — Maps window on the Segmentation tab with
     the Zones table pre-sorted. Refresh via:
     capture_ui_active_batch.py --skip-desktop --skip-popups --helpers combined_map_segmentation
     (uses the combined_map devtools hook MESA_DEVTOOLS_MAP=seg:sens_mean; needs a
     project with a segmentation partition). -->
<a href="images/ui_combined_map_segmentation.png"><img src="images/ui_combined_map_segmentation.png" style="max-height:320px; width:auto;"></a>

<a href="images/ui_analysis_present.png"><img src="images/ui_analysis_present.png" style="max-height:320px; width:auto;"></a>

### Classifications map

The unified Maps window has a **Classifications** tab that shows the output of **Classification** (sensitivity *generalisation*): every geocode cell is grouped into one of a handful of **types** by the *shape* of its importance/susceptibility pattern — answering "what kind of sensitivity pattern is this place part of?", complementary to the A–E "how sensitive is this place?" view. Classification runs as a stage in the processing pipeline when **Run Classification as part of Process** is ticked under **Configure → Classification** (off by default from 5.7), and one run can cover a single geocode layer, a list, or all of them — each appears as its own entry in the **Run** selector. The legend and a per-type table (cells, area, mean importance/susceptibility, top asset groups) appear alongside.

How a layer is drawn depends on its size:

- **Small geocode layers** are drawn as **vectors** — click any cell to identify it (type, certainty, coverage, top imp×sus bins, top asset groups).
- **Large geocode layers** (for example the fine `basic_mosaic`, with millions of cells) are drawn as a **raster** image instead. These could previously not be displayed at all ("too many polygons"); the raster is generated by the **Tiles** stage. Because Classification now runs as part of the processing pipeline (before Tiles), a normal full run produces these rasters automatically — you only need to re-run Tiles if you classify separately afterwards. On the raster, hovering over a cell identifies it in a readout pinned to the map, with the same fields.

**Colour by** switches between two views:

- **Types** - one colour per cluster (the default).
- **Certainty (p_max)** - the model's confidence in each cell's type. The clustering is near-deterministic, so p_max sits very close to 1.0 almost everywhere; the ramp is therefore **contrast-stretched to 0.95–1.0**, meaning it visualises only *marginal* differences right at the top of the confidence range (mostly cluster-boundary cells), not a full 0–1 scale. Cells with **no data** (no asset overlap, hence no type) are shown in **grey**.

The **Link zoom & pan** toggle in the header keeps all map tabs (Overview, Segmentation, Classifications, Assets) showing the same area, so you can flip between them without losing your place.

<a href="images/ui_class_map_types.png"><img src="images/ui_class_map_types.png" style="max-height:320px; width:auto;"></a>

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

- **Store and restore data**
  - **Store data** saves `input/`, `output/`, and `config.ini` into one MESA package — a single ZIP holding exactly one project. The save dialog suggests a timestamped filename but lets you change folder and filename before writing. A small **Options** dialog appears before the zip starts and lets you decide whether to include MBTiles (on by default) and whether to use **DEFLATE** (the default, openable by Windows Explorer Extract) or **LZMA** (~30–40 % smaller packages, but Windows Explorer cannot open them — most other tools can; a hint warns you).
  - **Restore data** replaces the current project state with a selected MESA package. The button is tinted red and the confirmation defaults to **No**.
  - **Packages made by an older MESA are handled explicitly (5.6).** If the package records an earlier version than the one you are running, MESA asks how to open it rather than guessing. **Re-import from inputs** (recommended) restores the source data, skips the stored results and marks them current — you run Process afterwards, so the numbers reflect this version's fixes. **Upgrade in place** keeps the stored results and marks them current: fast, but those values were computed by the older version. A package holding inputs only takes the re-import path automatically, since there is nothing to keep. Either way the restore replaces `input/`, `output/` and `config.ini`.
  - Both run on a daemon worker thread so the launcher stays responsive while the package grows. A dedicated **progress** dialog shows per-file progress, blocks close while the zip is in flight (so you cannot dismiss it mid-write), and flips to an enabled **OK** button only after the worker finishes.
- **Clear generated data**
  - **Clear output** removes everything in `output/`: the tables MESA made when it imported your files, and all results. Source files in `input/` and your settings are kept. Afterwards the assets must be imported again under **Workflows → Assets** before Process can run.
  - **Delete all data** *(5.7)* empties `output/` **and** the four source folders (`input/asset`, `input/geocode`, `input/lines`, `input/images`), for starting a project over. `config.ini`, `input/settings.xlsx` and the `readme.txt` notes in the source folders are kept. It cannot be undone, so use **Store data** first if you may need the project again. The message afterwards points to the two ways on, with a button for each: **Restore a package…**, or **Go to Assets** to add your own files.
- **Publish to GeoNode**
  - **Publish** opens a window with two tabs under a shared connection box.
  - **Publish** tab: choose which layers to publish to a GeoNode 5 server — geocode groups, segmentation levels, assets and supporting tables. Each geocode group becomes one dataset and one **map** with Sensitivity, OWA index, Importance, number of asset groups and number of asset objects as switchable layers, coloured as in the MESA Maps window. With the dashboard option ticked (the default) each group and segmentation level also gets a **dashboard** with a map, key figures and charts. Every dataset, map and dashboard has an editable title. Layers that already exist on the server can be replaced or skipped one by one; partial runs and cancellation are supported.
  - **Manage server** tab *(5.7)*: lists the datasets, maps and dashboards on the server, with a type filter, a text filter and quick selection of everything MESA published, and deletes the ones you tick after a confirmation.

<a href="images/ui_geonode_publish_popup.png"><img src="images/ui_geonode_publish_popup.png" style="max-height:320px; width:auto;"></a>

<!-- ui_geonode_manage_server.png — Publish to GeoNode window on the Manage server tab. -->
<a href="images/ui_geonode_manage_server.png"><img src="images/ui_geonode_manage_server.png" style="max-height:320px; width:auto;"></a>

## Config tab

The **Config** tab presents the settings you are expected to touch as labelled fields with a short explanation under each, rather than as raw text. The underlying file is still `config.ini`, and the full file is one click away.

- **Workspace (data location)**: shows where MESA keeps your `input/`, `output/`, settings and reports: the *data folder*, deliberately separate from the program folder so that upgrading never touches your data. A packaged build asks where it should be on the first start *(5.7)* and proposes `Documents\MESA`, or a folder outside OneDrive when your Documents are synchronised. The same location is shown at the bottom of the main window. **Open folder** opens it in Explorer. **Move workspace…** moves all MESA data somewhere else: it asks for confirmation showing the from and to locations, and MESA closes afterwards so that it starts in the new place.
- **AI connection** — the optional backend used for plain-language descriptions (see [Classification](Segmentation-and-clustering#3-classification-segmentation_runpy)). The access token is stored in `secrets/`, never in `config.ini`.
- **Setting groups** — Buffers, Tile zoom and Lines, each field with its own one-line explanation of what it changes and what it costs.
- **Tune processing…** opens a popup that compares current processing settings against values derived from this computer's CPU and RAM, and lets you commit the recommended values to `config.ini`. Tune processing was previously a top-level tab; it now lives behind a deliberate click so the worker / RAM / batch settings it mutates aren't encountered casually while reading the regular config.
- **Open settings file (advanced)…** opens `config.ini` in your system's text editor, for the keys this tab does not surface.
- **Reload** re-reads the file, asking first if you have unsaved edits; **Save all** applies every edited value. Closing MESA with unsaved edits on this tab, the Welcome tab or the AI connection asks whether to save them *(5.7)*.

<a href="images/ui_config.png"><img src="images/ui_config.png" style="max-height:320px; width:auto;"></a>

### Tune processing popup

<a href="images/ui_tune_processing_popup.png"><img src="images/ui_tune_processing_popup.png" style="max-height:340px; width:auto;"></a>

- **Evaluate** compares current values with advised values based on detected CPU and RAM.
- **Commit changes** writes the advised values into `config.ini`. The Config tab shows them at once, so a later **Save all** keeps them.
- **Restore previous tuning** restores the last saved pre-tuning values.

The comparison table shows current values, advised values, and whether a change is suggested.

### AI connection

The **Config** tab also has an **AI connection** panel that points MESA at an optional AI backend:

- **Provider** — **OpenAI** (paste an API token) or **Ollama** (a local model server; give its URL and model name).
- The token is masked in the UI and stored in `secrets/ai_connection.parquet` — **not** in `config.ini`. It survives **Clear generated data** and stays out of the default package (a package can opt to include it via a checkbox).

This one connection powers three **optional** features, each of which falls back to a deterministic result when no AI is configured:

- plain-language **descriptions** of classification types,
- interpretive **prose** in the Word report,
- **title-aware map colours** in the Assets and Classifications maps.

AI is **off by default**. MESA does all of its analysis locally; nothing is sent to an AI provider unless you configure a connection and enable one of these features.

## About tab

The launcher window title reads the active version from `config.ini` (e.g. `5.8.0`); when running from a packaged build the launcher banner adds the build timestamp (`5.8.0 Build 2026-XX-XX HH:MM`). The **About** tab is where the full picture lives:

- **About MESA** - version line plus a short description of what the system does.
- **How it works** - the four-phase workflow at a glance (Prepare → Configure → Process → Review).
- **What's new** - a short list of what changed in the version you are running, with a link to the [[Mesa-changelog-overview]] (from 5.8.0).
- **Resources** - link to the online documentation, the lead developer's profile, and a **Credits…** button that opens a modal dialog acknowledging the open-source libraries MESA leans on most directly (PySide6, GDAL, GEOS, PROJ, geopandas, shapely, pyproj, numpy, pandas, pyarrow, matplotlib, Pillow, pywebview, Leaflet, contextily, python-docx, h3, psutil, requests, OpenStreetMap, and others). The dialog is a scrollable three-column table — Library / Purpose in MESA / License.
- **Your system** - a live host profile (OS, platform, CPU, cores, RAM, GPU + driver + VRAM, disk, Python, MESA version). The platform line uses friendly names — Windows 11 hosts read as "Windows 11" rather than the kernel-level "Windows-10". The MESA line always reflects the running config (was previously read from a one-time snapshot and could lag the running build). GPU VRAM is read from the GPU class registry's 64-bit `qwMemorySize` instead of the 32-bit `Win32_VideoController.AdapterRAM` field, so cards with ≥ 4 GB VRAM no longer show as a truncated or doubled-up "4.0 GB". A copy of the latest profile is also kept under `output/geoparquet/tbl_system_capabilities.parquet` for audit.

<a href="images/ui_about.png"><img src="images/ui_about.png" style="max-height:340px; width:auto;"></a>

## Logging and progress

MESA writes operational messages to `log.txt` in the workspace folder.

- The processing runner also shows live log output in its own window.
- Longer runs can be followed with the **Progress map** launched from the process runner.
- Errors and warnings are written to `log.txt` even when a helper window is closed.

<a href="images/placeholder_log_output.png"><img src="images/placeholder_log_output.png" style="max-height:340px; width:auto;"></a>

## Parameters helper

The **Parameters** helper holds the sensitivity setup used by processing on a single **Sensitivity** tab: per-asset-group importance and susceptibility (sensitivity is computed automatically as importance × susceptibility).

<a href="images/ui_processing_setup.png"><img src="images/ui_processing_setup.png" style="max-height:340px; width:auto;"></a>

Typical tasks there include:

- maintaining importance and susceptibility per asset group on the **Sensitivity** tab
- importing/exporting parameter tables through Excel where supported by the helper

From 5.7 the helper no longer saves by itself when it closes: press **Save**, or answer the prompt that appears if you close it with unsaved values. **Load from Excel** asks before it replaces the current values, because they are saved straight away. Saving writes only the importance and susceptibility values, so titles or descriptions edited in the **Assets** window while Parameters was open are kept.

The **OWA index** is computed automatically from the sensitivity counts using a precautionary "worst-first" rule — there are no tunable index weights to set. (The former **Index weights** tab and the *Importance index* / *Sensitivity index* it fed were removed in MESA 5.2; see [[Indexes]].)

## Deprecated or removed screens

- The old **Register** tab is gone in MESA 5.
- **Tune processing** is no longer a top-level tab — it is a popup launched from the **Config** tab.
- **Publish to GeoNode** is no longer a top-level tab — it is a popup launched from the **Manage data** tab.
- The old launcher naming/documentation around `mesa_qt.py` is obsolete; the canonical launcher is `mesa.py`.
- Older Tk/ttkbootstrap wording may still appear in historical notes, but the current desktop is PySide6-based.

# MESA 5 desktop overview
Version 5 introduces a reorganised desktop that opens directly to **Workflows** and keeps the monitoring tools in the **Status** tab. Registration has been retired, the hardware guidance has been tightened, and most helper windows now share the same ttkbootstrap theme to feel consistent.

> **Screenshot placeholder** – `images/placeholder_desktop_overview.png`
> _Add a capture of the full MESA 5 desktop showing the highlighted header, Workflows tab, and two-column group layout._

## Layout at a glance
- **Header band** – explains the recommended flow (“Run jobs → check Status”) and now hosts the Exit button for quicker access.
- **Notebook tabs** – Workflows, Status, Settings, About (Register tab removed; UUID handling is automatic).
- **Responsive canvas** – the window keeps a 5:3 aspect ratio, but the Workflows grid can drop to a single column on smaller monitors.

# Workflows tab
Workflows is now the default tab. Buttons are grouped by phase and each card contains short guidance. Two of the groups (“Prepare data” and “Review & publish”) display their actions in two columns so the entire pipeline fits above the fold.

> **Screenshot placeholder** – `images/placeholder_workflows.png`
> _Show the Workflows tab with grouped cards and responsive two-column sections._

### Prepare data
1. **Data** – imports asset datasets from `input/asset/` into the shared GeoParquet store.
2. **Geocodes** – imports geocode layers from `input/geocode/` (and can also generate/refresh grids).
3. **Lines** – imports line datasets from `input/lines/` and opens the line editor for adjusting segment/buffer parameters.
4. **Atlas** – prepares atlas tiles for the QGIS project.

### Configure analysis
1. **Processing settings** – adjust weights, thresholds, and sensitivity categories. Supports Excel import/export (`settings.xlsx`).
2. **Define study areas** – open the area analysis setup UI to create study groups before processing.

### Run processing
1. **Run area processing** – refreshes GeoParquet, MBTiles, and Status counters. Runs noticeably slower for grids finer than 1×1 km.
2. **Run line processing** – buffers and segments line assets (coastlines, pipelines, roads) before calculating sensitivity.

### Review & publish
1. **Asset map studio** – open the AI-styled asset viewer for rapid styling tweaks.
2. **Analysis map studio** – launch the interactive map viewer for background layers and processed assets.
3. **Compare study areas** – inspect the dashboard that summarises study groups.
4. **Export reports** – build a ready-to-share Word report (`.docx`) using the latest data. The report can also include optional atlas pages if atlas tiles exist.

# Status tab
The Status tab replaces the old “Statistics and help” screen. It now only shows live counters, timestamps, and quick links. Every workflow action updates the counters automatically.

> **Screenshot placeholder** – `images/placeholder_status.png`
> _Capture the refreshed Status tab with updated labels (“Status and help”)._

- **Traffic-light counters** – show import status per data type.
- **Last run timestamps** – reflect processing events written to `config.ini`.
- **Helper links** – the circled `i` icons still send you to the relevant wiki page (this document, Quickstart, etc.).

# Settings tab
Use Settings whenever titles, descriptions, or segment parameters need a human touch after bulk imports.

> **Screenshot placeholder** – `images/placeholder_settings.png`
> _Show the Settings tab with the blue primary buttons in the new layout._

| Action | Purpose |
| --- | --- |
| **Edit config** | Launches `config.ini` editor (global switches, default theme, logging). |
| **Edit assets** | Update friendly titles and descriptions for merged asset layers. |
| **Edit geocodes** | Rename grid layers, add documentation text per area set. |
| **Edit map tiles** | Maintain atlas polygons that QGIS will consume for layouting. |

# About tab
Contains the current release notes, contributors, and links to the wiki.

> **Screenshot placeholder** – `images/placeholder_about.png`
> _Add a crop of the About dialog to show the text-only presentation._

# Logging of activities
The background console (“Log output”) remains the main place to follow progress. It highlights the helper tool being launched and writes de-duplicated messages into `log.txt`.

> **Screenshot placeholder** – `images/placeholder_log_output.png`
> _Replace the old log example with a capture from MESA 5 running a workflow._

Tips:
- Read the console when a workflow appears idle; imports and processing will stream status lines there before Status tab updates.
- Errors and progress messages are written to `log.txt` in the workspace folder.

# Parameter setup (Processing settings)
The parameters UI received only minor styling changes, but Excel round-tripping is now standard.

> **Screenshot placeholder** – `images/placeholder_parameters.png`
> _Include Save/Load Excel buttons and the sensitivity grid._

- **Save all to Excel** exports the current tables to an `.xlsx` workbook.
- **Load all from Excel** imports updated values from an `.xlsx` workbook.
- After loading from Excel, use the Save action in the window to persist the updated values back to the shared GeoParquet store under `output/geoparquet/`.

# Processing
Processing remains a single click inside the Workflows tab. Runtime depends on:
- Geometry count (assets, grids, line segments).
- Machine specs (CPU, available RAM ≥11 GB recommended).
- Grid resolution (100×100 m is 100× heavier than 1×1 km).

> **Screenshot placeholder** – `images/placeholder_processing.png`
> _Show the Process dialog or console output from a recent run._

# Line segmentation workflow
The `Run line processing` action buffers imported lines and splits them into analysis-ready segments. Buffers and segment lengths are configured in **Workflows → Prepare data → Lines** before running the workflow. The resulting polygons are combined with assets to compute sensitivity per segment (useful for coastlines, pipelines, and transport corridors).

> **Screenshot placeholder** – `images/placeholder_line_segments.png`
> _Add a depiction of segmented lines from the current UI or resulting map._

# Deprecated / removed screens
- **Register tab** – removed in MESA 5. UUIDs are still created automatically in `config.ini` for anonymous usage statistics, but no name/email entry is collected.
- **Legacy import wizards** – replaced by the grouped Workflows buttons that launch the same steps directly.
- **Old screenshots** – all earlier captures referenced in this page are placeholders now; replace them with fresh captures from the production desktop app once the visuals stabilise.
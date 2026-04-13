# What's new in MESA 5.0

MESA 5.0 (beta) is a usability-, packaging-, and reliability-focused update of the Windows desktop workflow. The current direction is a clearer end-to-end pipeline, fewer obsolete screens, more consistent helper behavior, and faster day-to-day processing on real project data.

This page summarizes the most important user-visible changes in the current build line.

## Highlights

### Clearer launcher structure

The desktop launcher now centers the work around six tabs:

- **Workflows**
- **Status**
- **Config**
- **Tune processing**
- **Manage MESA data**
- **About**

The **Workflows** tab groups actions into four phases:

- **Prepare data (step 1)**
- **Configure (step 2)**
- **Process (step 3)**
- **Results (step 4)**

This replaces older layouts where actions were split across legacy tabs or older helper naming schemes.

### Updated desktop interface

The launcher and the main helper windows have been updated to provide a clearer and more consistent user interface.

### Wiki screenshots refreshed

The desktop and helper screenshots in the wiki have been recreated from the current MESA 5.0 beta build.

- `User-interface` now shows the current launcher tabs and helper windows instead of older mixed or placeholder captures.
- The workflow panel crops, processing/log examples, and parameter screenshots now match the current PySide6-based interface more closely.

### Current helper model is cleaner

The packaged launcher no longer relies on every helper being a separate executable.

- Several Qt helpers are embedded and launched in-process from `mesa.exe`.
- Standalone tools are kept where that still makes sense, especially pywebview-based helpers and raster-tile generation.
- This reduces mismatch between source runs and packaged runs and improves reliability of helper startup.

### Unified processing runner

The **Process** helper remains the center of heavy computation, but the current runner is more explicit and easier to control.

- It can run **Data processing**, **Tiles processing**, **Lines processing**, and **Analysis processing** in one place.
- It exposes a **Progress map** from inside the runner window.
- It can regenerate MBTiles separately when `tbl_flat.parquet` already exists.
- It can optionally split MultiPolygons in `tbl_flat` before downstream use.

### Faster processing in common data runs

Recent processing updates reduced avoidable temp-I/O and chunk-planning overhead in the data stage.

- The data pipeline now avoids more unnecessary temporary write/read cycles than before.
- Chunk planning and flattening paths have been tightened.
- On larger projects this can materially shorten processing time and reduce the feeling that runs are "stuck" in I/O-heavy phases.

Exact improvement depends on dataset size, geometry complexity, disk speed, and hardware.

### Tune processing is safer

The **Tune processing** tool follows an evaluate-before-commit pattern:

- **Evaluate** shows current versus advised values first
- **Commit changes** is separate
- **Restore previous tuning** rolls back the last committed tune set

This makes performance tuning easier to review and less error-prone.

### Backup / restore moved into dedicated data management

Backup and cleanup are now grouped under **Manage MESA data** instead of being treated like ordinary configuration.

- **Create backup** saves `input/`, `output/`, and `config.ini`
- **Restore backup** replaces the current project state with a selected archive
- **Clear output** removes generated output while keeping source inputs and configuration

### About tab now shows system profile

The **About** tab includes a system profile pane showing key hardware and runtime details such as CPU, RAM, GPU, disk, and Python/build context. The profile is generated automatically and helps when diagnosing performance or compatibility issues.

### GeoParquet-first workflow remains the backbone

MESA 5.0 continues the move toward canonical GeoParquet outputs:

- core outputs live under `output/geoparquet/`
- MBTiles are generated under `output/mbtiles/`
- reports are generated under `output/reports/`

This keeps the data model more consistent across processing, comparison, reporting, and QGIS use.

### Reporting stays Word-first

The report engine continues to focus on `.docx` output:

- Word reports are built from the latest GeoParquet and MBTiles outputs
- line reporting and atlas-aware reporting remain part of the same report workflow
- QGIS is still the preferred route when you need manually composed printable map layouts

## Related pages

- [[Quickstart]] - run an end-to-end workflow
- [[User-interface]] - what each tab and workflow step does
- [[Technical]] - architecture, folders, build model, and outputs

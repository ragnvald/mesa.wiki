# What's new in MESA 5.0

MESA 5.0 is a usability-, packaging-, and reliability-focused update of the Windows desktop workflow. The current direction is a clearer end-to-end pipeline, fewer obsolete screens, more consistent helper behavior, and faster, safer processing on real project data.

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

The desktop and helper screenshots in the wiki have been recreated from the current MESA 5.0 build.

- `User-interface` now shows the current launcher tabs and helper windows instead of older mixed or placeholder captures.
- The workflow panel crops, processing/log examples, and parameter screenshots match the current PySide6-based interface.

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

### Runtime auto-tuning of worker counts

A new `auto_tune` module runs at the start of every processing pipeline and derives values for performance-sensitive worker keys (`max_workers`, `flatten_max_workers`, `flatten_small_max_workers`, `flatten_huge_partition_mb`, `tiles_max_workers`, `backfill_max_workers`) from the current host fingerprint and the project's data fingerprint.

- It respects explicit overrides: any non-zero value in `config.ini` is honoured exactly as set, and logged as `user-set; auto-tune skipped`.
- A single `[auto-tune]` block at the top of the run summarises the platform, hardware, data fingerprint, and per-key decisions, so operators can audit at a glance instead of grepping scattered log lines.
- The heuristic is platform-aware: Apple Silicon hosts use a tighter memory budget because unified memory is shared with the GPU; Windows / Linux / Intel Mac hosts use a wider budget.

This complements **Tune processing** rather than replacing it. Tune writes a persistent snapshot of advised values to `config.ini`; `auto_tune` derives the worker counts at runtime from whatever is in the file plus the live RAM and CPU situation.

### Memory safety nets in the processing pipeline

Several layers protect long-running pipeline jobs from runaway memory use, after a 140+ GB peak-RSS swap stall on a 64 GB host taught us where the existing budgets were too optimistic.

- **Pre-flight RAM/swap check** before the flatten stage starts. If host RAM use is already high or swap residue from a previous run is large, the stage aborts cleanly with a clear message instead of entering swap-death.
- **Per-pool memory panic watchdog** runs alongside every multiprocessing pool (intersect / flatten-large / flatten-small / backfill). If RAM use crosses a configurable threshold and stays there past a grace period, the pool is terminated cleanly with an actionable error.
- **Process-lifetime sentinel watchdog** as a last-resort backstop covering parent-side work between pools.
- **Three-phase flatten split** — huge / large / small partitions run with progressively wider parallelism and progressively smaller per-worker memory budgets, so a few skewed partitions do not cap the rest of the run.
- **Sliver cleanup** drops zero-area precision artifacts from `tbl_flat` after polygonisation; cutoff is configurable and can be turned off per run.

### Per-stage Process selectors and Normal/Advanced view

The **Process** runner now exposes the data sub-stages as independent toggles (Prep / Intersect / Flatten) under a tristate master "Process" checkbox.

- A **Normal / Advanced** radio toggle keeps the default view simple and reveals the per-stage controls only when needed.
- New CLI flags (`--no-prep`, `--no-intersect`, `--no-flatten`, `--no-cleanup-slivers`) mirror the GUI controls for headless runs.

### Smarter asset import

`Assets` import now has two new options on the Import tab:

- **Dissolve adjacent polygons** (default on) merges touching polygons that share identical attribute values, eliminating the source-grid moiré pattern produced by raster-derived layers.
- **Buffer points and lines** at import time, using `default_point_buffer_m` and `default_line_buffer_m`, so zero-area features actually contribute to `tbl_flat` instead of being silently filtered out by polygon-only intersect logic.

Per-layer progress and a final import summary make it visible exactly what was merged or buffered.

### Cleaner version banner and populated About system panel

- The launcher header shows a single line `5.0 Build YYYY-MM-DD HH:MM` when running the packaged build, replacing the previous two-line `version` + `Build` block.
- **About → Your system** is populated from the first launch (previously could appear blank because the snapshot was written on a background thread). A friendly platform string renders Windows 11 as "Windows 11" rather than the kernel-level "Windows-10".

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

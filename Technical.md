# Technical notes (for developers / IT)

> This page is for developers, GIS administrators, and IT support.
> If you only want to run MESA and produce results, use [[Quickstart]] and [[User-interface]] instead.

MESA 5.0 is beta software. The method is still evolving, and the implementation is still being refined around that method.

## System requirements (minimum)

- Windows 11
- 16 GB RAM
- 8 CPU cores

## Current runtime model

MESA has two normal runtime modes:

- **Packaged** - start `mesa.exe`
- **Source** - start `python mesa.py`

Both modes use the same workspace layout (`input/`, `output/`, `qgis/`, `config.ini`) and the same logical workflows. The launcher is now PySide6-based in both modes.

## High-level architecture

```mermaid
flowchart TB
  Launcher["mesa.py / mesa.exe\nPySide6 desktop launcher"]

  subgraph Embedded["Embedded Qt helpers (launched in-process)"]
    Geocodes["geocode_manage"]
    Assets["asset_manage"]
    Atlas["atlas_manage"]
    Params["processing_setup"]
    Runner["processing_pipeline_run"]
    Compare["analysis_present"]
    Report["report_generate"]
  end

  subgraph Standalone["Standalone helpers / tools"]
    AnalysisSetup["analysis_setup"]
    Lines["line_manage"]
    AssetMap["asset_map_view"]
    ResultsMap["map_overview"]
    Tiles["tiles_create_raster"]
  end

  subgraph Data["Project data"]
    Config["config.ini"]
    GeoP["output/geoparquet"]
    MB["output/mbtiles"]
    Reports["output/reports"]
    QGIS["qgis/mesa.qgz"]
    Log["log.txt"]
  end

  Launcher --> Geocodes
  Launcher --> Assets
  Launcher --> Atlas
  Launcher --> Params
  Launcher --> Runner
  Launcher --> Compare
  Launcher --> Report
  Launcher --> AnalysisSetup
  Launcher --> Lines
  Launcher --> AssetMap
  Launcher --> ResultsMap

  Runner --> GeoP
  Runner --> MB
  Runner --> Log
  Runner --> Tiles

  Geocodes --> GeoP
  Assets --> GeoP
  Atlas --> GeoP
  Params --> Config
  Compare --> GeoP
  Report --> GeoP
  Report --> MB
  Report --> Reports
  ResultsMap --> MB
  QGIS --> GeoP
  QGIS --> MB
```

## Packaged distribution (`mesa.exe`)

The packaged build is the normal delivery for analysts.

- Start with `mesa.exe` in the extracted MESA folder.
- Keep the standard folder layout intact: `input/`, `output/`, `qgis/`, `system_resources/`, `config.ini`.
- The launcher writes runtime messages to `log.txt` in the workspace root.

### Current packaged helper split

Some tools are embedded inside `mesa.exe` and launched in-process. Others remain standalone executables under `tools/`.

**Embedded Qt helpers**

- `geocode_manage`
- `asset_manage`
- `atlas_manage`
- `processing_setup`
- `processing_pipeline_run`
- `analysis_present`
- `report_generate`

**Standalone tools**

- `analysis_setup.exe`
- `line_manage.exe`
- `asset_map_view.exe`
- `map_overview.exe`
- `tiles_create_raster.exe`

This split is intentional:

- embedded PySide6 helpers start faster and integrate better with the launcher
- pywebview-based tools remain standalone
- raster-tile generation remains a separate helper process

## Running from source

Running from source is mainly for development and debugging.

Typical workflow:

1. Create and activate a virtual environment.
2. Install dependencies from the intended requirements file.
3. Launch `python mesa.py`.

On Windows, `mesa.py` also self-corrects to the repo's `.venv` during source runs if it was started from the wrong interpreter.

## Repository / workspace structure

Important paths in the current repo:

- `mesa.py` - canonical desktop launcher
- `code/` - helper modules and processing logic
- `devtools/` - build scripts and screenshot/capture tooling
- `config.ini` - project configuration
- `input/` - user-supplied inputs
- `output/` - generated outputs
- `qgis/` - QGIS project and related assets
- `system_resources/` - icons and other packaged UI assets

Important paths in a packaged distribution:

- `mesa.exe` - packaged launcher
- `tools/` - standalone helper executables
- `config.ini`, `input/`, `output/`, `qgis/`, `system_resources/` - project workspace alongside the launcher

## Main workflows and helper mapping

Launcher button labels map to helpers as follows:

| Launcher action | Current helper/runtime |
| --- | --- |
| Assets | `asset_manage` |
| Geocodes | `geocode_manage` |
| Lines | `line_manage` |
| Atlas | `atlas_manage` |
| Parameters | `processing_setup` |
| Analysis | `analysis_setup` |
| Process | `processing_pipeline_run` -> `processing_internal` |
| Asset map | `asset_map_view` |
| Results map | `map_overview` |
| Compare study areas | `analysis_present` |
| Report engine | `report_generate` |

## Processing pipeline overview

The heavy processing path is:

- launcher opens `processing_pipeline_run`
- runner decides which steps are available
- runner calls into `processing_internal` for the main data/lines/analysis work
- runner starts `tiles_create_raster` as a separate helper when tile generation is selected

The process runner can execute:

- data processing
- tiles processing
- lines processing
- analysis processing

Core outputs are written under:

- `output/geoparquet/`
- `output/mbtiles/`
- `output/reports/`

## Outputs

What the current system produces:

- canonical GeoParquet tables under `output/geoparquet/`
- MBTiles under `output/mbtiles/`
- reports under `output/reports/`
- system capability snapshots under `output/geoparquet/tbl_system_capabilities.parquet`
- a QGIS project under `qgis/mesa.qgz`

## Build model

The canonical Windows build entrypoint is:

- `devtools/compile_win_11.bat`

That script calls:

- `devtools/build_all.py`

Current build behavior:

- builds the launcher as `mesa.exe`
- builds the standalone helper executables that still belong in `tools/`
- embeds selected Qt helpers into `mesa.exe` as hidden imports
- copies runtime folders like `input/`, `output/`, `qgis/`, and `system_resources/`
- writes `build_info.json` into the packaged distribution

### Python environment for builds

`compile_win_11.bat` currently resolves Python in this order:

1. `MESA_COMPILE_PYTHON`
2. `.venv_compile`
3. `.venv`
4. `python` from `PATH`

That means builds still work even if `.venv_compile` has not been created yet.

### Locked executable caveat

If `dist\mesa\mesa.exe` is still running, the final flatten/copy stage can fail because the target file is locked. Stop running packaged instances before rebuilding.

## Base directory override (`MESA_BASE_DIR`)

By default, MESA uses:

- the folder containing `mesa.py` in source runs, or
- the folder containing `mesa.exe` in packaged runs

If you want the application code in one place and the workspace data elsewhere, set:

- `MESA_BASE_DIR=<path to workspace root>`

When set, MESA reads `config.ini` and writes `output/` under that folder.

## System profile snapshot

On first run, MESA writes a lightweight host capability snapshot to:

- `output/geoparquet/tbl_system_capabilities.parquet`

The **About** tab reads the latest row and shows CPU, RAM, GPU, disk, Python, and launcher/build details. This is useful for troubleshooting performance or environment issues.

## Performance-related configuration

Most users should leave `config.ini` alone, but some projects benefit from tuning.

Common processing knobs include:

- `max_workers`
- `auto_workers_min`
- `auto_workers_max`
- `approx_gb_per_worker`
- `mem_target_frac`
- `chunk_size`
- `cell_size`
- `target_geocodes_per_chunk`
- `geocode_soft_limit`
- `asset_soft_limit`
- `heartbeat_secs`

Related tile settings include:

- `tiles_minzoom`
- `tiles_maxzoom`
- `tiles_progress_every`

The launcher also provides a **Tune processing** tab that evaluates current settings against detected CPU/RAM and then lets the user commit or restore changes.

### Practical tuning guidance

- Lower worker counts and smaller chunks reduce peak RAM at the cost of runtime.
- Higher zoom levels increase MBTiles build time and output size sharply.
- More frequent heartbeats or progress updates improve observability but add some overhead.
- When diagnosing instability, change one knob at a time and keep notes.

## Where to look when troubleshooting

- `log.txt` - primary runtime log for launcher and helpers
- `output/geoparquet/` - canonical processing outputs
- `output/mbtiles/` - generated tile packages
- `output/reports/` - generated Word reports
- `qgis/mesa.qgz` - QGIS project using the current outputs

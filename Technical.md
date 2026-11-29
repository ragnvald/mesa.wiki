# Technical notes (for developers / IT)

> This page is for developers, GIS administrators, and IT support.
> If you only want to run MESA and produce results, use [[Quickstart]] and [[User-interface]] instead.

MESA 5.7 is the current release line, and 5.8 is on its way. The method continues to evolve, and the implementation is still being refined around that method.

## System requirements (minimum)

- Windows 11, or macOS on Apple Silicon (the macOS build is arm64-only)
- 16 GB RAM
- 8 CPU cores

## Current runtime model

MESA has two normal runtime modes:

- **Packaged** - start `mesa.exe` (Windows) or the MESA application (macOS)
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
    Maps["combined_map"]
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
  Launcher --> Maps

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
  Maps --> MB
  Maps --> GeoP
  QGIS --> GeoP
  QGIS --> MB
```

## Packaged distribution (`mesa.exe`)

The packaged build is the normal delivery for analysts.

- On Windows the installer (from 5.8.0) puts the program in `%LocalAppData%\Programs\MESA`; start MESA from the Start menu. A 5.7.1 archive is started with `mesa.exe` in the unzipped folder. On macOS the application is in Applications. See [[Installation]].
- Keep `mesa.exe`, `tools/` and `_internal/` together. `input/`, `output/`, `qgis/` and `config.ini` live in the data folder, not beside the program.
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
- `combined_map.exe`
- `tiles_create_raster.exe`

This split is intentional:

- embedded PySide6 helpers start faster and integrate better with the launcher
- pywebview-based tools remain standalone (the unified **Maps** window, `combined_map`, replaces the two former map viewers `asset_map_view` + `map_overview`)
- raster-tile generation remains a separate helper process

## Running from source

Running from source is mainly for development and debugging.

From MESA 5.5 the tool targets **Python 3.14** on both Windows and macOS (up from 3.11), with a refreshed scientific stack — numpy 2, pandas 3, shapely 2.1, pyogrio (replacing fiona, which has no Python 3.14 wheel), PySide6, and scikit-learn. Pinned sets live in the repository's `requirements_*` files. If you maintain your own environment, note that `pyogrio ≥ 0.8` and `openpyxl ≥ 3.1.5` are hard requirements on this stack. This change is invisible in the packaged build — it matters only when running from source.

Typical workflow:

1. Create and activate a Python 3.14 virtual environment.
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
| Maps | `combined_map` |
| Compare study areas | `analysis_present` |
| Report engine | `report_generate` |

## Processing pipeline overview

The heavy processing path is:

- launcher opens `processing_pipeline_run`
- runner decides which steps are available
- `auto_tune` (in `code/auto_tune.py`) probes the host and the project data fingerprint, derives worker counts and partition thresholds, and writes them into the in-memory cfg before the first pool spawns
- runner calls into `processing_internal` for the main data/lines/analysis work
- the **Segment** sub-stage calls `code/segmentation.py`, which reads `tbl_stacked` partition-by-partition (pyarrow filter on `name_gis_geocodegroup`, one layer in memory at a time) and writes the slim, geometry-free `tbl_segmentation/<layer>.parquet` + `tbl_segmentation_profiles.parquet`. It is **signatures-only** (deterministic typology, pandas/pyarrow). The heavy clustering stack now lives in the separate **Classification** tool (`code/segmentation_run.py`; sklearn/scipy, spawned by the `segmentation_setup` config helper), which lazy-imports it so it stays out of the map helper. See learning.md "Parent-side memory in the pipeline".
- runner starts `tiles_create_raster` as a separate helper when tile generation is selected; when a segmentation partition exists it also renders `<group>_seg_signatures.mbtiles`

The process runner can execute (eight numbered stages):

- data processing (Prep / Intersect / Flatten / **Segment** as independent sub-stages, with sliver cleanup as an option; the Backfill sub-stage was removed in 5.7)
- tiles processing
- lines processing
- analysis processing

Memory-safety layers running alongside the pools include a two-tier per-pool RAM watchdog (soft throttle → drain and restart with half the workers; hard panic → terminate and abort), a process-lifetime sentinel, a flatten pre-flight RAM/swap check, and a three-phase flatten split (huge / large / small) so that memory-skewed partitions do not constrain the rest of the run.

Concurrency and resumption guarantees added in MESA 5.1:

- **Single-instance pipeline lock** — a per-project `output/.pipeline.lock` (PID + timestamp) is taken at run start. A second run on the same project is refused with an "already in progress" message; stale locks left by a hard crash are reclaimed via `os.kill(pid, 0)`. Different projects (different workspace folders) can still run in parallel.
- **Mid-stage cancel** — a watchdog polls the cancel flag every 500 ms and terminates the active subprocess (`terminate()` then `kill()` after a 2 s grace). Inter-stage gates raise `ProcessingCancelled` between stages so follow-on stages do not start after a cancel. The terminal state is a distinct **RUN CANCELLED** marker, not a hung "Cancelling…".
- **Self-calibrating progress weights** — the run's progress allocation across Data / Tiles / Lines / Analysis is read from `output/geoparquet/tbl_stage_runtime.parquet` (mean of the last five clean completions per stage, errored/cancelled rows filtered). First-run defaults are used until the table has data.

Core outputs are written under:

- `output/geoparquet/`
- `output/mbtiles/`
- `output/reports/`

All pipeline `to_parquet` sites use `compression="zstd", compression_level=3` from MESA 5.1 onward (previously SNAPPY). The read path is unchanged — `pyarrow` decodes both transparently — so a partially-mixed dataset during the transition reads fine. Existing partitions stay SNAPPY until the next `prep+intersect` rewrites them. On large `tbl_stacked` partitions the on-disk size drops by roughly 2×.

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

- `max_workers`, `flatten_max_workers`, `flatten_small_max_workers`, `flatten_huge_partition_mb`, `tiles_max_workers` — keep these at `0` to delegate runtime sizing to `auto_tune`. Set a positive integer to override exactly.
- `auto_workers_min`, `auto_workers_max`
- `approx_gb_per_worker`, `flatten_approx_gb_per_worker`, `tiles_approx_gb_per_worker`
- `mem_target_frac` (0.70 on Apple Silicon, 0.85 elsewhere)
- `chunk_size`, `cell_size`
- `target_geocodes_per_chunk`, `geocode_soft_limit`, `asset_soft_limit`
- `heartbeat_secs`

Memory-safety thresholds (rarely changed):

- `mem_soft_throttle_percent` / `mem_soft_throttle_grace_secs` — soft tier added in MESA 5.1; on trip, the active pool is drained and restarted with half the workers. Set the percent to `0` to disable. Defaults `65` / `5`.
- `mem_panic_percent` / `mem_panic_grace_secs` — per-pool RAM panic watchdog (hard tier; on trip, the pool is terminated and the run aborts). Defaults `85` / `10`.
- `mem_lifetime_panic_percent` / `mem_lifetime_panic_grace_secs` — process-lifetime backstop covering parent-side work between pools.
- `flatten_preflight_max_vm_percent` / `flatten_preflight_max_swap_gb` — pre-flight refusal thresholds.
- `flatten_sliver_min_area_m2` — minimum cell area kept in `tbl_flat`.

Mosaic-stage knobs (basic_mosaic boundary extraction):

- `mosaic_auto_worker_fraction`, `mosaic_auto_worker_max`
- `mosaic_extract_chunk_size`
- `mosaic_coverage_union_batch`, `mosaic_line_union_max_partials` — control the GEOS unary_union reduction stage; on hosts with ample RAM, larger batches and a higher partials ceiling cut total time substantially

Related tile settings:

- `tiles_minzoom`, `tiles_maxzoom`, `tiles_progress_every`

The launcher also provides a **Tune processing** tab that evaluates current settings against detected CPU/RAM and then lets the user commit or restore changes. `auto_tune` complements this by deriving the runtime worker counts at every pipeline start.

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

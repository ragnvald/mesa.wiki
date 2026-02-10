# Technical notes (for developers / IT)

> This page is intended for technical users (developers, GIS administrators, and IT support).
> If you only want to run MESA and produce results, use [[Quickstart]] and [[User-interface]] instead.

MESA 5.0 is beta software. The method is still evolving, and continued method development will guide future tool development.

## System requirements (minimum)

- Windows 11
- 16 GB RAM
- 8 CPU cores

## System overview (Mermaid)

If the Mermaid block below does not render in your GitHub view, use this rendered diagram instead:

<a href="https://mermaid.ink/svg/Zmxvd2NoYXJ0IFRCDQogICUlIE1FU0Egc3lzdGVtIG92ZXJ2aWV3IChoaWdoIGxldmVsKQ0KDQogIHN1YmdyYXBoIFVJW0Rlc2t0b3AgYXBwbGljYXRpb25dDQogICAgTWVzYVtNZXNhIGRlc2t0b3AgLSBUa2ludGVyLCB0dGtib290c3RyYXBdDQogICAgRGF0YVtEYXRhXQ0KICAgIEdlb2NvZGVzW0dlb2NvZGVzXQ0KICAgIExpbmVzW0xpbmVzXQ0KICAgIFNldHVwW1NldCB1cF0NCiAgICBQcm9jZXNzW1Byb2Nlc3NdDQogICAgU2VnbWVudHNbU2VnbWVudHNdDQogICAgQXRsYXNbQXRsYXNdDQogICAgTWFwc1tNYXBzIG92ZXJ2aWV3IC0gTGVhZmxldCwgcHl3ZWJ2aWV3XQ0KICAgIEFuYWx5c2lzU2V0dXBbQW5hbHlzaXMgc2V0dXBdDQogICAgQW5hbHlzaXNQcmVzZW50YXRpb25bQW5hbHlzaXMgcHJlc2VudGF0aW9uXQ0KICAgIFJlcG9ydFtSZXBvcnQgZW5naW5lXQ0KICBlbmQNCg0KICBzdWJncmFwaCBQaXBlbGluZVtQcm9jZXNzaW5nIHBpcGVsaW5lXQ0KICAgIFByb2Nlc3NBbGxbInByb2Nlc3NfYWxsIHBpcGVsaW5lIC0gYXJlYSwgdGlsZXMsIGxpbmUgc2VnbWVudGF0aW9uLCBhbmFseXNpcyJdDQogIGVuZA0KDQogIHN1YmdyYXBoIFN0b3Jlc1tQcm9qZWN0IHN0b3Jlc10NCiAgICBHZW9QWyJHZW9QYXJxdWV0IHN0b3JlIC0gb3V0cHV0L2dlb3BhcnF1ZXQgLSB0YmxfKi5wYXJxdWV0Il0NCiAgICBNQlsiTUJUaWxlcyBzdG9yZSAoU1FMaXRlKSAtIG91dHB1dC9tYnRpbGVzIC0gZ3JvdXBfa2luZC5tYnRpbGVzIl0NCiAgZW5kDQoNCiAgc3ViZ3JhcGggRXh0ZXJuYWxbRXh0ZXJuYWwgc2VydmljZXNdDQogICAgQmFzZW1hcHNbRXh0ZXJuYWwgYmFzZW1hcHMgLSBPU00sIE9wZW5Ub3BvLCBFc3JpLCBCaW5nXQ0KICBlbmQNCg0KICBzdWJncmFwaCBDYWNoZVtDYWNoZV0NCiAgICBUaWxlQ2FjaGVbQmFzZW1hcCB0aWxlIGNhY2hlIC0gb3V0cHV0L3RpbGVfY2FjaGVdDQogIGVuZA0KDQogIHN1YmdyYXBoIE9wc1tDb25maWcgYW5kIG9ic2VydmFiaWxpdHldDQogICAgQ29uZmlnWyJQcm9qZWN0IGNvbmZpZ3VyYXRpb24gYW5kIGxvZ3MgLSBjb25maWcuaW5pLCBsb2cudHh0IChvcHRpb25hbCBzZWNyZXRzLyBmb3IgbG9jYWwga2V5cykiXQ0KICBlbmQNCg0KICBzdWJncmFwaCBPdXRwdXRzW0RlbGl2ZXJhYmxlc10NCiAgICBEZWxpdmVyW0RlbGl2ZXJhYmxlcyAtIHJlcG9ydHMsIGFyZWFfc3RhdHMuanNvbiwgTUJUaWxlcywgYXRsYXMgYXJ0aWZhY3RzXQ0KICBlbmQNCg0KICAlJSBDb3JlIGZsb3dzDQogIE1lc2EgLS0+IERhdGENCiAgTWVzYSAtLT4gR2VvY29kZXMNCiAgTWVzYSAtLT4gTGluZXMNCiAgTWVzYSAtLT4gU2V0dXANCiAgTWVzYSAtLT4gUHJvY2Vzcw0KICBNZXNhIC0tPiBTZWdtZW50cw0KICBNZXNhIC0tPiBBdGxhcw0KICBNZXNhIC0tPiBNYXBzDQogIE1lc2EgLS0+IEFuYWx5c2lzU2V0dXANCiAgTWVzYSAtLT4gQW5hbHlzaXNQcmVzZW50YXRpb24NCiAgTWVzYSAtLT4gUmVwb3J0DQoNCiAgRGF0YSAtLT4gR2VvUA0KICBHZW9jb2RlcyAtLT4gR2VvUA0KICBMaW5lcyAtLT4gR2VvUA0KICBQcm9jZXNzIC0tPiBQcm9jZXNzQWxsDQogIFByb2Nlc3NBbGwgLS0+IEdlb1ANCiAgUHJvY2Vzc0FsbCAtLT4gUmFzdGVyDQogIFByb2Nlc3NBbGwgLS0+IFNlZ21lbnRzDQogIFNlZ21lbnRzIC0tPiBHZW9QDQoNCiAgJSUgVGlsZSBnZW5lcmF0aW9uDQogIEdlb1AgLS0+IFJhc3RlcltSYXN0ZXIgdGlsZSBidWlsZGVyIC0gY3JlYXRlX3Jhc3Rlcl90aWxlcy5weS8uZXhlXQ0KICBSYXN0ZXIgLS0+IE1CDQoNCiAgJSUgVmlld2luZw0KICBNQiAtLT4gTWFwcw0KICBNYXBzIC0tPiBCYXNlbWFwcw0KDQogICUlIEJhc2VtYXAgY2FjaGluZyBmb3IgdGlsZS1idWlsZGluZw0KICBCYXNlbWFwcyAtLT4gVGlsZUNhY2hlDQogIFRpbGVDYWNoZSAtLT4gUmFzdGVyDQoNCiAgJSUgT3V0cHV0cw0KICBSZXBvcnQgLS0+IERlbGl2ZXINCiAgR2VvUCAtLT4gRGVsaXZlcg0KICBNQiAtLT4gRGVsaXZlcg0KDQogICUlIFNoYXJlZCBjb25maWcvbG9ncw0KICBDb25maWcgLS0+IE1lc2E=?theme=neutral">
  <img src="https://mermaid.ink/svg/Zmxvd2NoYXJ0IFRCDQogICUlIE1FU0Egc3lzdGVtIG92ZXJ2aWV3IChoaWdoIGxldmVsKQ0KDQogIHN1YmdyYXBoIFVJW0Rlc2t0b3AgYXBwbGljYXRpb25dDQogICAgTWVzYVtNZXNhIGRlc2t0b3AgLSBUa2ludGVyLCB0dGtib290c3RyYXBdDQogICAgRGF0YVtEYXRhXQ0KICAgIEdlb2NvZGVzW0dlb2NvZGVzXQ0KICAgIExpbmVzW0xpbmVzXQ0KICAgIFNldHVwW1NldCB1cF0NCiAgICBQcm9jZXNzW1Byb2Nlc3NdDQogICAgU2VnbWVudHNbU2VnbWVudHNdDQogICAgQXRsYXNbQXRsYXNdDQogICAgTWFwc1tNYXBzIG92ZXJ2aWV3IC0gTGVhZmxldCwgcHl3ZWJ2aWV3XQ0KICAgIEFuYWx5c2lzU2V0dXBbQW5hbHlzaXMgc2V0dXBdDQogICAgQW5hbHlzaXNQcmVzZW50YXRpb25bQW5hbHlzaXMgcHJlc2VudGF0aW9uXQ0KICAgIFJlcG9ydFtSZXBvcnQgZW5naW5lXQ0KICBlbmQNCg0KICBzdWJncmFwaCBQaXBlbGluZVtQcm9jZXNzaW5nIHBpcGVsaW5lXQ0KICAgIFByb2Nlc3NBbGxbInByb2Nlc3NfYWxsIHBpcGVsaW5lIC0gYXJlYSwgdGlsZXMsIGxpbmUgc2VnbWVudGF0aW9uLCBhbmFseXNpcyJdDQogIGVuZA0KDQogIHN1YmdyYXBoIFN0b3Jlc1tQcm9qZWN0IHN0b3Jlc10NCiAgICBHZW9QWyJHZW9QYXJxdWV0IHN0b3JlIC0gb3V0cHV0L2dlb3BhcnF1ZXQgLSB0YmxfKi5wYXJxdWV0Il0NCiAgICBNQlsiTUJUaWxlcyBzdG9yZSAoU1FMaXRlKSAtIG91dHB1dC9tYnRpbGVzIC0gZ3JvdXBfa2luZC5tYnRpbGVzIl0NCiAgZW5kDQoNCiAgc3ViZ3JhcGggRXh0ZXJuYWxbRXh0ZXJuYWwgc2VydmljZXNdDQogICAgQmFzZW1hcHNbRXh0ZXJuYWwgYmFzZW1hcHMgLSBPU00sIE9wZW5Ub3BvLCBFc3JpLCBCaW5nXQ0KICBlbmQNCg0KICBzdWJncmFwaCBDYWNoZVtDYWNoZV0NCiAgICBUaWxlQ2FjaGVbQmFzZW1hcCB0aWxlIGNhY2hlIC0gb3V0cHV0L3RpbGVfY2FjaGVdDQogIGVuZA0KDQogIHN1YmdyYXBoIE9wc1tDb25maWcgYW5kIG9ic2VydmFiaWxpdHldDQogICAgQ29uZmlnWyJQcm9qZWN0IGNvbmZpZ3VyYXRpb24gYW5kIGxvZ3MgLSBjb25maWcuaW5pLCBsb2cudHh0IChvcHRpb25hbCBzZWNyZXRzLyBmb3IgbG9jYWwga2V5cykiXQ0KICBlbmQNCg0KICBzdWJncmFwaCBPdXRwdXRzW0RlbGl2ZXJhYmxlc10NCiAgICBEZWxpdmVyW0RlbGl2ZXJhYmxlcyAtIHJlcG9ydHMsIGFyZWFfc3RhdHMuanNvbiwgTUJUaWxlcywgYXRsYXMgYXJ0aWZhY3RzXQ0KICBlbmQNCg0KICAlJSBDb3JlIGZsb3dzDQogIE1lc2EgLS0+IERhdGENCiAgTWVzYSAtLT4gR2VvY29kZXMNCiAgTWVzYSAtLT4gTGluZXMNCiAgTWVzYSAtLT4gU2V0dXANCiAgTWVzYSAtLT4gUHJvY2Vzcw0KICBNZXNhIC0tPiBTZWdtZW50cw0KICBNZXNhIC0tPiBBdGxhcw0KICBNZXNhIC0tPiBNYXBzDQogIE1lc2EgLS0+IEFuYWx5c2lzU2V0dXANCiAgTWVzYSAtLT4gQW5hbHlzaXNQcmVzZW50YXRpb24NCiAgTWVzYSAtLT4gUmVwb3J0DQoNCiAgRGF0YSAtLT4gR2VvUA0KICBHZW9jb2RlcyAtLT4gR2VvUA0KICBMaW5lcyAtLT4gR2VvUA0KICBQcm9jZXNzIC0tPiBQcm9jZXNzQWxsDQogIFByb2Nlc3NBbGwgLS0+IEdlb1ANCiAgUHJvY2Vzc0FsbCAtLT4gUmFzdGVyDQogIFByb2Nlc3NBbGwgLS0+IFNlZ21lbnRzDQogIFNlZ21lbnRzIC0tPiBHZW9QDQoNCiAgJSUgVGlsZSBnZW5lcmF0aW9uDQogIEdlb1AgLS0+IFJhc3RlcltSYXN0ZXIgdGlsZSBidWlsZGVyIC0gY3JlYXRlX3Jhc3Rlcl90aWxlcy5weS8uZXhlXQ0KICBSYXN0ZXIgLS0+IE1CDQoNCiAgJSUgVmlld2luZw0KICBNQiAtLT4gTWFwcw0KICBNYXBzIC0tPiBCYXNlbWFwcw0KDQogICUlIEJhc2VtYXAgY2FjaGluZyBmb3IgdGlsZS1idWlsZGluZw0KICBCYXNlbWFwcyAtLT4gVGlsZUNhY2hlDQogIFRpbGVDYWNoZSAtLT4gUmFzdGVyDQoNCiAgJSUgT3V0cHV0cw0KICBSZXBvcnQgLS0+IERlbGl2ZXINCiAgR2VvUCAtLT4gRGVsaXZlcg0KICBNQiAtLT4gRGVsaXZlcg0KDQogICUlIFNoYXJlZCBjb25maWcvbG9ncw0KICBDb25maWcgLS0+IE1lc2E=?theme=neutral" alt="MESA system overview" style="max-height:420px; width:auto;" />
</a>


```mermaid
flowchart TB
  %% MESA system overview (high level)

  subgraph UI[Desktop application]
    Mesa[Mesa desktop - Tkinter, ttkbootstrap]
    Data[Data]
    Geocodes[Geocodes]
    Lines[Lines]
    Setup[Set up]
    Process[Process]
    Segments[Segments]
    Atlas[Atlas]
    Maps[Maps overview - Leaflet, pywebview]
    AnalysisSetup[Analysis setup]
    AnalysisPresentation[Analysis presentation]
    Report[Report engine]
  end

  subgraph Pipeline[Processing pipeline]
    ProcessAll["process_all pipeline - area, tiles, line segmentation, analysis"]
  end

  subgraph Stores[Project stores]
    GeoP["GeoParquet store - output/geoparquet - tbl_*.parquet"]
    MB["MBTiles store (SQLite) - output/mbtiles - group_kind.mbtiles"]
  end

  subgraph External[External services]
    Basemaps[External basemaps - OSM, OpenTopo, Esri, Bing]
  end

  subgraph Cache[Cache]
    TileCache[Basemap tile cache - output/tile_cache]
  end

  subgraph Ops[Config and observability]
    Config["Project configuration and logs - config.ini, log.txt (optional secrets/ for local keys)"]
  end

  subgraph Outputs[Deliverables]
    Deliver[Deliverables - reports, area_stats.json, MBTiles, atlas artifacts]
  end

  %% Core flows
  Mesa --> Data
  Mesa --> Geocodes
  Mesa --> Lines
  Mesa --> Setup
  Mesa --> Process
  Mesa --> Segments
  Mesa --> Atlas
  Mesa --> Maps
  Mesa --> AnalysisSetup
  Mesa --> AnalysisPresentation
  Mesa --> Report

  Data --> GeoP
  Geocodes --> GeoP
  Lines --> GeoP
  Process --> ProcessAll
  ProcessAll --> GeoP
  ProcessAll --> Raster
  ProcessAll --> Segments
  Segments --> GeoP

  %% Tile generation
  GeoP --> Raster[Raster tile builder - create_raster_tiles.py/.exe]
  Raster --> MB

  %% Viewing
  MB --> Maps
  Maps --> Basemaps

  %% Basemap caching for tile-building
  Basemaps --> TileCache
  TileCache --> Raster

  %% Outputs
  Report --> Deliver
  GeoP --> Deliver
  MB --> Deliver

  %% Shared config/logs
  Config --> Mesa
```

## Packaged distribution (.exe)

The packaged build is the normal delivery for analysts:

- Start the tool by running `mesa.exe` in the extracted MESA folder.
- The helper tools are shipped as separate executables under `tools/` and are launched by `mesa.exe`.
- Keep the standard folder layout intact (`input/`, `output/`, `qgis/`, `config.ini`).
- The launcher triggers the processing helpers and writes logs to `log.txt` in the workspace.

What the packaged tool produces:

- Canonical analysis tables under `output/geoparquet/`
- Fast map layers under `output/mbtiles/`
- A QGIS project template under `qgis/mesa.qgz`

## Running from source (Python)

This is only needed if you want to modify or debug the code.

Typical workflow:

1. Create and activate a virtual environment.
2. Install dependencies from `requirements_all.txt`.
3. Launch the desktop UI with `python mesa.py`.

The UI is designed to behave similarly whether it is running from source or as a packaged executable.

## Repository / workspace structure

In the repository, the top-level folders are also the “workspace” folders used by the packaged build:

- `mesa.py` – desktop launcher (Tk/ttkbootstrap)
- `code/` – helper tools used by the launcher when running from source
- `tools/` – helper executables used by the launcher in the packaged build
- `config.ini` – global configuration read by the launcher and helpers
- `input/` – user-provided inputs (assets, geocodes, lines, etc.)
- `output/` – generated outputs (GeoParquet, MBTiles, reports, caches)
- `qgis/` – QGIS project template
- `system_resources/` – bundled UI/HTML assets for packaged builds

## Main entry points and helpers

The launcher starts helpers either as `.exe` (packaged) or as `.py` scripts (source). The exact launch strategy depends on what files exist in the current installation.

Common helpers (names may appear in logs):

- `parametres_setup` – processing settings (importance/susceptibility setup)
- `data_import` – import of assets (geocodes/lines are handled in dedicated tools)
- `geocodes_create` – import geocodes and/or generate geocode grids
- `lines_admin` – import and edit lines (used by line processing)
- `process_all` – unified processing tool (area, tiles, line segmentation, and analysis; includes the progress map/minimap)
- `create_raster_tiles` – MBTiles generation
- `maps_overview` – the map viewer used by **Analysis map**
- `map_assets` – the viewer used by **Asset map**
- `data_report` – report generation
- `atlas_create` / `atlas_edit` – atlas tile creation/editing
- `assetgroup_edit` – edit imported asset metadata (titles/descriptions)
- `geocodegroup_edit` – edit geocode metadata (names/descriptions)
- `backup_restore` – ZIP backup/restore tool for `input/`, `output/`, and `config.ini`

## System profile snapshot

On first run, MESA writes a lightweight system capability snapshot to:

- `output/geoparquet/tbl_system_capabilities.parquet`

The About tab reads the most recent row and displays it in the **About your system** pane. This is useful when troubleshooting performance or environment issues.

## Base directory override (MESA_BASE_DIR)

By default, MESA uses the folder containing `mesa.py` (source) or the folder containing `mesa.exe` (packaged) as the workspace root.

If you want the application code in one location and the workspace data elsewhere, set:

- `MESA_BASE_DIR` = path to the workspace root

When set, MESA reads `config.ini` and writes `output/` under that folder.

## Configuration tuning (config.ini “knobs”)

MESA is designed to run with default settings, and most users should not need to edit `config.ini`.
However, some projects can benefit from “knobs” that control parallelism, chunking, memory pressure, and how often long-running operations report progress.

This section focuses on the performance-related settings under:

- **Performance knobs** (global)
- **Basic mosaic (basic_mosaic) performance knobs** (Create geocodes → mosaic)
- **Processing (process_all) performance knobs** (Process → area pipeline)

### General principles

The knobs mostly trade off:

- **Speed vs memory:** more parallel workers and larger chunks tend to run faster but use more RAM.
- **Responsiveness vs throughput:** more frequent progress/log updates make the UI feel “alive” but can add overhead.
- **Load balance:** smaller chunks (or better ordering) reduce “long tail” stalls near the end of parallel work.

If you only change one thing, change it **one knob at a time** and keep notes.

### Processing knobs (area step)

These settings affect the main area-processing pipeline (intersections, chunking, flattening, and related heavy steps). The pipeline is launched via `process_all`.

Common knobs:

- `max_workers`:
  - `0` means “auto”. MESA will choose a worker count based on CPU and a RAM budget.
  - If you set a number, you override auto-sizing.
- `approx_gb_per_worker` and `mem_target_frac`:
  - Used by the auto-sizing logic when `max_workers = 0`.
  - Lower `mem_target_frac` or higher `approx_gb_per_worker` ⇒ fewer workers ⇒ lower peak RAM.
- `chunk_size`:
  - Base per-chunk feature count.
  - Smaller chunks lower peak RAM but increase overhead.
- `cell_size`:
  - Spatial partition grid size.
  - Smaller can reduce peak RAM (more partitions), but may increase total runtime.
- `geocode_soft_limit` / `asset_soft_limit`:
  - Soft caps that trigger extra splitting when a chunk becomes “too dense”.
  - Lowering them reduces peak RAM and avoids out-of-memory errors, at the cost of more sub-tasks.
- `heartbeat_secs`:
  - How often long-running steps print “still working” messages.
  - Lower values increase log activity and can help diagnose whether the process is alive.
- `tiles_progress_every`:
  - How often tile generation updates progress.
  - Lower values make progress smoother but can slow tiling slightly.

Performance-related but not in the “knobs” section:

- `tiles_minzoom` / `tiles_maxzoom`: Higher max zoom can dramatically increase MBTiles build time and output size.

### Mosaic knobs (Create geocodes → mosaic)

The mosaic build has its own parallel boundary extraction stage that can show a “long tail” (most chunks finish fast, a few heavy ones take much longer).

Key knobs:

- `mosaic_workers`:
  - `0` means “auto”.
  - Set `1..N` to force a specific worker count.
- `mosaic_force_serial`:
  - Forces single-process execution (lower RAM; slower; sometimes useful for debugging stability issues).
- `mosaic_extract_chunk_size`:
  - Smaller ⇒ better load balancing (less long-tail), but more overhead.
- `mosaic_task_order`:
  - `heavy_first` reduces the chance of “stuck at the end” feelings.
  - `interleave` can keep progress steadier.
- `mosaic_extract_pool_chunksize`:
  - Pool dispatch chunk size; `1` is typically best for load balancing.
- `mosaic_extract_maxtasksperchild`:
  - Worker recycle interval. Lower values can prevent gradual memory growth on Windows.

### Recommended scenarios and advised settings

These are starting points. Real optimum depends on: AOI size/complexity, number of assets, geometry complexity, and how much RAM is available.

#### Scenario 1: “My laptop has limited RAM (8–16 GB) and processing crashes”

Goal: reduce peak memory, accept slower runtimes.

- `max_workers = 0` (keep auto) or set a low fixed value like `max_workers = 1` or `2`
- `mem_target_frac = 0.75` to `0.85`
- `approx_gb_per_worker = 6.0` to `10.0` (fewer workers chosen)
- `chunk_size = 10000` (or smaller if still unstable)
- `geocode_soft_limit = 200` to `300`
- `asset_soft_limit = 20000` to `40000`

For mosaic-specific crashes:

- `mosaic_workers = 1` (or `mosaic_force_serial = true`)
- `mosaic_extract_maxtasksperchild = 10` to `20`

#### Scenario 2: “Workstation, plenty of CPU/RAM (32–64+ GB), want faster processing”

Goal: maximize throughput while staying stable.

- Keep `max_workers = 0` (auto) and leave `mem_target_frac` near default
- If CPU is underutilized: consider setting `max_workers` explicitly (e.g., `max_workers = 8` or `12`)
- If memory is plentiful, you can raise `chunk_size` moderately (e.g., `chunk_size = 30000`)

For tiling speed:

- Increase `tiles_progress_every` (e.g., `2000`–`5000`) to reduce progress-update overhead

#### Scenario 3: “Mosaic looks stuck near the end (CPU low at ~90–99%)”

This is often a load-balancing issue (“straggler tail”) rather than a hang.

Try, in order:

- `mosaic_task_order = heavy_first` (usually the best first knob)
- `mosaic_extract_chunk_size = 500` (or `250` if still tail-heavy)
- Keep `mosaic_extract_pool_chunksize = 1`

If it still looks inactive, lower `heartbeat_secs` temporarily (e.g., `30`) to get more liveness logging.

#### Scenario 4: “I need better observability while diagnosing a slow step”

Goal: more frequent logs/progress so you can tell it’s alive.

- `heartbeat_secs = 30` (temporarily)
- `tiles_progress_every = 250`–`500`

After diagnosis, you can revert to larger values to reduce overhead.

#### Scenario 5: “MBTiles generation is too slow / output is too large”

Most of the time this is dominated by zoom range.

- Reduce `tiles_maxzoom` (for example, `12 → 11` can be a large win)
- Consider raising `tiles_minzoom` if you do not need overview tiles

If you want help tuning, capture:

- Total RAM, CPU core count
- AOI size, number of geocodes, number of assets
- The section of `log.txt` from the slowest step

## Where to look when troubleshooting

- `log.txt` (workspace root) – primary runtime log for the launcher and helpers
- `output/geoparquet/` – check for the presence of key tables after processing
- `output/mbtiles/` – check for MBTiles after area processing
- `output/reports/` – generated Word reports (`MESA-report_*.docx`) created by the report engine
- `qgis/mesa.qgz` – QGIS project expects relative paths to `../output/...`

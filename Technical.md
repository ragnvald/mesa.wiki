# Technical notes (for developers / IT)

> This page is intended for technical users (developers, GIS administrators, and IT support).
> If you only want to run MESA and produce results, use [[Quickstart]] and [[User-interface]] instead.

## System overview (Mermaid)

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

  subgraph Stores[Project stores]
    GeoP[GeoParquet store - output/geoparquet - tbl_*.parquet]
    MB[MBTiles store (SQLite) - output/mbtiles - group_kind.mbtiles]
  end

  subgraph External[External services]
    Basemaps[External basemaps - OSM, OpenTopo, Esri, Bing]
  end

  subgraph Cache[Cache]
    TileCache[Basemap tile cache - output/tile_cache]
  end

  subgraph Ops[Config and observability]
    Config[Project configuration and logs - config.ini, secrets, log.txt]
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
  Process --> GeoP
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
- `code/` – helper tools used by the launcher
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
- `data_process` – area processing pipeline
- `lines_process` – line buffering/segmentation processing
- `create_raster_tiles` – MBTiles generation
- `maps_overview` – the map viewer used by “Analysis map studio”
- `data_report` – report generation
- `atlas_create` / `atlas_edit` – atlas tile creation/editing

## Base directory override (MESA_BASE_DIR)

By default, MESA uses the folder containing `mesa.py` (source) or the folder containing `mesa.exe` (packaged) as the workspace root.

If you want the application code in one location and the workspace data elsewhere, set:

- `MESA_BASE_DIR` = path to the workspace root

When set, MESA reads `config.ini` and writes `output/` under that folder.

## Where to look when troubleshooting

- `log.txt` (workspace root) – primary runtime log for the launcher and helpers
- `output/geoparquet/` – check for the presence of key tables after processing
- `output/mbtiles/` – check for MBTiles after area processing
- `qgis/mesa.qgz` – QGIS project expects relative paths to `../output/...`

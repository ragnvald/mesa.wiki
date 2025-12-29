# Technical notes (for developers / IT)

> This page is intended for technical users (developers, GIS administrators, and IT support).
> If you only want to run MESA and produce results, use [[Quickstart]] and [[User-interface]] instead.

## System overview (Mermaid)

If the Mermaid block below does not render in your GitHub view, use this rendered diagram instead:

<a href="https://mermaid.ink/svg/Zmxvd2NoYXJ0IFRCDQogICUlIE1FU0Egc3lzdGVtIG92ZXJ2aWV3IChoaWdoIGxldmVsKQ0KDQogIHN1YmdyYXBoIFVJW0Rlc2t0b3AgYXBwbGljYXRpb25dDQogICAgTWVzYVtNZXNhIGRlc2t0b3AgLSBUa2ludGVyLCB0dGtib290c3RyYXBdDQogICAgRGF0YVtEYXRhXQ0KICAgIEdlb2NvZGVzW0dlb2NvZGVzXQ0KICAgIExpbmVzW0xpbmVzXQ0KICAgIFNldHVwW1NldCB1cF0NCiAgICBQcm9jZXNzW1Byb2Nlc3NdDQogICAgU2VnbWVudHNbU2VnbWVudHNdDQogICAgQXRsYXNbQXRsYXNdDQogICAgTWFwc1tNYXBzIG92ZXJ2aWV3IC0gTGVhZmxldCwgcHl3ZWJ2aWV3XQ0KICAgIEFuYWx5c2lzU2V0dXBbQW5hbHlzaXMgc2V0dXBdDQogICAgQW5hbHlzaXNQcmVzZW50YXRpb25bQW5hbHlzaXMgcHJlc2VudGF0aW9uXQ0KICAgIFJlcG9ydFtSZXBvcnQgZW5naW5lXQ0KICBlbmQNCg0KICBzdWJncmFwaCBTdG9yZXNbUHJvamVjdCBzdG9yZXNdDQogICAgR2VvUFtHZW9QYXJxdWV0IHN0b3JlIC0gb3V0cHV0L2dlb3BhcnF1ZXQgLSB0YmxfKi5wYXJxdWV0XQ0KICAgIE1CW01CVGlsZXMgc3RvcmUgKFNRTGl0ZSkgLSBvdXRwdXQvbWJ0aWxlcyAtIGdyb3VwX2tpbmQubWJ0aWxlc10NCiAgZW5kDQoNCiAgc3ViZ3JhcGggRXh0ZXJuYWxbRXh0ZXJuYWwgc2VydmljZXNdDQogICAgQmFzZW1hcHNbRXh0ZXJuYWwgYmFzZW1hcHMgLSBPU00sIE9wZW5Ub3BvLCBFc3JpLCBCaW5nXQ0KICBlbmQNCg0KICBzdWJncmFwaCBDYWNoZVtDYWNoZV0NCiAgICBUaWxlQ2FjaGVbQmFzZW1hcCB0aWxlIGNhY2hlIC0gb3V0cHV0L3RpbGVfY2FjaGVdDQogIGVuZA0KDQogIHN1YmdyYXBoIE9wc1tDb25maWcgYW5kIG9ic2VydmFiaWxpdHldDQogICAgQ29uZmlnW1Byb2plY3QgY29uZmlndXJhdGlvbiBhbmQgbG9ncyAtIGNvbmZpZy5pbmksIHNlY3JldHMsIGxvZy50eHRdDQogIGVuZA0KDQogIHN1YmdyYXBoIE91dHB1dHNbRGVsaXZlcmFibGVzXQ0KICAgIERlbGl2ZXJbRGVsaXZlcmFibGVzIC0gcmVwb3J0cywgYXJlYV9zdGF0cy5qc29uLCBNQlRpbGVzLCBhdGxhcyBhcnRpZmFjdHNdDQogIGVuZA0KDQogICUlIENvcmUgZmxvd3MNCiAgTWVzYSAtLT4gRGF0YQ0KICBNZXNhIC0tPiBHZW9jb2Rlcw0KICBNZXNhIC0tPiBMaW5lcw0KICBNZXNhIC0tPiBTZXR1cA0KICBNZXNhIC0tPiBQcm9jZXNzDQogIE1lc2EgLS0-IFNlZ21lbnRzDQogIE1lc2EgLS0-IEF0bGFzDQogIE1lc2EgLS0-IE1hcHMNCiAgTWVzYSAtLT4gQW5hbHlzaXNTZXR1cA0KICBNZXNhIC0tPiBBbmFseXNpc1ByZXNlbnRhdGlvbg0KICBNZXNhIC0tPiBSZXBvcnQNCg0KICBEYXRhIC0tPiBHZW9QDQogIEdlb2NvZGVzIC0tPiBHZW9QDQogIExpbmVzIC0tPiBHZW9QDQogIFByb2Nlc3MgLS0-IEdlb1ANCiAgU2VnbWVudHMgLS0-IEdlb1ANCg0KICAlJSBUaWxlIGdlbmVyYXRpb24NCiAgR2VvUCAtLT4gUmFzdGVyW1Jhc3RlciB0aWxlIGJ1aWxkZXIgLSBjcmVhdGVfcmFzdGVyX3RpbGVzLnB5Ly5leGVdDQogIFJhc3RlciAtLT4gTUINCg0KICAlJSBWaWV3aW5nDQogIE1CIC0tPiBNYXBzDQogIE1hcHMgLS0-IEJhc2VtYXBzDQoNCiAgJSUgQmFzZW1hcCBjYWNoaW5nIGZvciB0aWxlLWJ1aWxkaW5nDQogIEJhc2VtYXBzIC0tPiBUaWxlQ2FjaGUNCiAgVGlsZUNhY2hlIC0tPiBSYXN0ZXINCg0KICAlJSBPdXRwdXRzDQogIFJlcG9ydCAtLT4gRGVsaXZlcg0KICBHZW9QIC0tPiBEZWxpdmVyDQogIE1CIC0tPiBEZWxpdmVyDQoNCiAgJSUgU2hhcmVkIGNvbmZpZy9sb2dzDQogIENvbmZpZyAtLT4gTWVzYQ0K)">
  <img src="https://mermaid.ink/svg/Zmxvd2NoYXJ0IFRCDQogICUlIE1FU0Egc3lzdGVtIG92ZXJ2aWV3IChoaWdoIGxldmVsKQ0KDQogIHN1YmdyYXBoIFVJW0Rlc2t0b3AgYXBwbGljYXRpb25dDQogICAgTWVzYVtNZXNhIGRlc2t0b3AgLSBUa2ludGVyLCB0dGtib290c3RyYXBdDQogICAgRGF0YVtEYXRhXQ0KICAgIEdlb2NvZGVzW0dlb2NvZGVzXQ0KICAgIExpbmVzW0xpbmVzXQ0KICAgIFNldHVwW1NldCB1cF0NCiAgICBQcm9jZXNzW1Byb2Nlc3NdDQogICAgU2VnbWVudHNbU2VnbWVudHNdDQogICAgQXRsYXNbQXRsYXNdDQogICAgTWFwc1tNYXBzIG92ZXJ2aWV3IC0gTGVhZmxldCwgcHl3ZWJ2aWV3XQ0KICAgIEFuYWx5c2lzU2V0dXBbQW5hbHlzaXMgc2V0dXBdDQogICAgQW5hbHlzaXNQcmVzZW50YXRpb25bQW5hbHlzaXMgcHJlc2VudGF0aW9uXQ0KICAgIFJlcG9ydFtSZXBvcnQgZW5naW5lXQ0KICBlbmQNCg0KICBzdWJncmFwaCBTdG9yZXNbUHJvamVjdCBzdG9yZXNdDQogICAgR2VvUFtHZW9QYXJxdWV0IHN0b3JlIC0gb3V0cHV0L2dlb3BhcnF1ZXQgLSB0YmxfKi5wYXJxdWV0XQ0KICAgIE1CW01CVGlsZXMgc3RvcmUgKFNRTGl0ZSkgLSBvdXRwdXQvbWJ0aWxlcyAtIGdyb3VwX2tpbmQubWJ0aWxlc10NCiAgZW5kDQoNCiAgc3ViZ3JhcGggRXh0ZXJuYWxbRXh0ZXJuYWwgc2VydmljZXNdDQogICAgQmFzZW1hcHNbRXh0ZXJuYWwgYmFzZW1hcHMgLSBPU00sIE9wZW5Ub3BvLCBFc3JpLCBCaW5nXQ0KICBlbmQNCg0KICBzdWJncmFwaCBDYWNoZVtDYWNoZV0NCiAgICBUaWxlQ2FjaGVbQmFzZW1hcCB0aWxlIGNhY2hlIC0gb3V0cHV0L3RpbGVfY2FjaGVdDQogIGVuZA0KDQogIHN1YmdyYXBoIE9wc1tDb25maWcgYW5kIG9ic2VydmFiaWxpdHldDQogICAgQ29uZmlnW1Byb2plY3QgY29uZmlndXJhdGlvbiBhbmQgbG9ncyAtIGNvbmZpZy5pbmksIHNlY3JldHMsIGxvZy50eHRdDQogIGVuZA0KDQogIHN1YmdyYXBoIE91dHB1dHNbRGVsaXZlcmFibGVzXQ0KICAgIERlbGl2ZXJbRGVsaXZlcmFibGVzIC0gcmVwb3J0cywgYXJlYV9zdGF0cy5qc29uLCBNQlRpbGVzLCBhdGxhcyBhcnRpZmFjdHNdDQogIGVuZA0KDQogICUlIENvcmUgZmxvd3MNCiAgTWVzYSAtLT4gRGF0YQ0KICBNZXNhIC0tPiBHZW9jb2Rlcw0KICBNZXNhIC0tPiBMaW5lcw0KICBNZXNhIC0tPiBTZXR1cA0KICBNZXNhIC0tPiBQcm9jZXNzDQogIE1lc2EgLS0-IFNlZ21lbnRzDQogIE1lc2EgLS0-IEF0bGFzDQogIE1lc2EgLS0-IE1hcHMNCiAgTWVzYSAtLT4gQW5hbHlzaXNTZXR1cA0KICBNZXNhIC0tPiBBbmFseXNpc1ByZXNlbnRhdGlvbg0KICBNZXNhIC0tPiBSZXBvcnQNCg0KICBEYXRhIC0tPiBHZW9QDQogIEdlb2NvZGVzIC0tPiBHZW9QDQogIExpbmVzIC0tPiBHZW9QDQogIFByb2Nlc3MgLS0-IEdlb1ANCiAgU2VnbWVudHMgLS0-IEdlb1ANCg0KICAlJSBUaWxlIGdlbmVyYXRpb24NCiAgR2VvUCAtLT4gUmFzdGVyW1Jhc3RlciB0aWxlIGJ1aWxkZXIgLSBjcmVhdGVfcmFzdGVyX3RpbGVzLnB5Ly5leGVdDQogIFJhc3RlciAtLT4gTUINCg0KICAlJSBWaWV3aW5nDQogIE1CIC0tPiBNYXBzDQogIE1hcHMgLS0-IEJhc2VtYXBzDQoNCiAgJSUgQmFzZW1hcCBjYWNoaW5nIGZvciB0aWxlLWJ1aWxkaW5nDQogIEJhc2VtYXBzIC0tPiBUaWxlQ2FjaGUNCiAgVGlsZUNhY2hlIC0tPiBSYXN0ZXINCg0KICAlJSBPdXRwdXRzDQogIFJlcG9ydCAtLT4gRGVsaXZlcg0KICBHZW9QIC0tPiBEZWxpdmVyDQogIE1CIC0tPiBEZWxpdmVyDQoNCiAgJSUgU2hhcmVkIGNvbmZpZy9sb2dzDQogIENvbmZpZyAtLT4gTWVzYQ0K)" alt="MESA system overview" style="max-height:340px; width:auto;" />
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
    Config[Project configuration and logs - config.ini, log.txt (optional secrets/ for local keys)]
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
- `data_process` – area processing pipeline
- `lines_process` – line buffering/segmentation processing
- `create_raster_tiles` – MBTiles generation
- `maps_overview` – the map viewer used by **Analysis map**
- `map_assets` – the viewer used by **Asset map**
- `data_report` – report generation
- `atlas_create` / `atlas_edit` – atlas tile creation/editing
- `assetgroup_edit` – edit imported asset metadata (titles/descriptions)
- `geocodegroup_edit` – edit geocode metadata (names/descriptions)
- `backup_restore` – ZIP backup/restore tool for `input/`, `output/`, and `config.ini`

## Base directory override (MESA_BASE_DIR)

By default, MESA uses the folder containing `mesa.py` (source) or the folder containing `mesa.exe` (packaged) as the workspace root.

If you want the application code in one location and the workspace data elsewhere, set:

- `MESA_BASE_DIR` = path to the workspace root

When set, MESA reads `config.ini` and writes `output/` under that folder.

## Where to look when troubleshooting

- `log.txt` (workspace root) – primary runtime log for the launcher and helpers
- `output/geoparquet/` – check for the presence of key tables after processing
- `output/mbtiles/` – check for MBTiles after area processing
- `output/reports/` – generated Word reports (`MESA-report_*.docx`) created by the report engine
- `qgis/mesa.qgz` – QGIS project expects relative paths to `../output/...`

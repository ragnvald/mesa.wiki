In this chapter we cover a few advanced themes for power users.

For developer and IT details (scripts, executables, and running from source), see [[7 Technical]].

## Workspace location overrides (`MESA_BASE_DIR`)

By default, MESA assumes the workspace folders (`input/`, `output/`, `qgis/`, `config.ini`) live next to `mesa.py` (source) or next to `mesa.exe` (packaged).

If you want to keep the application code in one folder but your data workspace somewhere else, set an environment variable before launching:

- `MESA_BASE_DIR` = path to the workspace root

When set, MESA reads `config.ini` and writes `output/` under that folder.

## Performance knobs (config.ini)

Most performance-related switches live in `config.ini` under `[DEFAULT]`. Common ones:

- `chunk_size` – processing chunk size for heavy spatial operations
- `method` / `max_workers` – controls parallel strategy (depends on environment)
- `h3_max_cells` – safeguard for extremely fine H3 resolutions
- `tiles_minzoom` / `tiles_maxzoom` – output MBTiles zoom range
- `mem_target_frac` / `approx_gb_per_worker` – memory targeting for safer parallel runs

If processing becomes unstable on a machine with limited RAM, start by lowering parallelism and/or using coarser geocodes.

## Basemap and tile caching

Report map rendering can use a cached XYZ tile downloader. The mode is configured by `report_basemap_mode`:

- `xyz` – use the built-in downloader with persistent cache under `output/tile_cache/`
- `contextily` – use contextily if installed
- `auto` – prefer contextily, fall back to xyz

## Common pitfalls

- **QGIS opens but layers are missing**: run **Run area processing** first so `output/geoparquet/` and `output/mbtiles/` exist (see [[4 QGIS]]).
- **Paths break after moving folders**: keep the standard layout, or use `MESA_BASE_DIR`.
- **File locks**: close QGIS and map viewers before rerunning processing, especially when regenerating MBTiles.
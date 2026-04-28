In this chapter we cover a few advanced themes for power users.

For developer and IT details (scripts, executables, and running from source), see [[Technical]].

## Workspace location overrides (`MESA_BASE_DIR`)

By default, MESA assumes the workspace folders (`input/`, `output/`, `qgis/`, `config.ini`) live next to `mesa.py` (source) or next to `mesa.exe` (packaged).

If you want to keep the application code in one folder but your data workspace somewhere else, set an environment variable before launching:

- `MESA_BASE_DIR` = path to the workspace root

When set, MESA reads `config.ini` and writes `output/` under that folder.

## Performance knobs (config.ini)

Most performance-related switches live in `config.ini` under `[DEFAULT]`. Common ones:

- `chunk_size` – processing chunk size for heavy spatial operations
- `max_workers`, `flatten_max_workers`, `flatten_small_max_workers`, `tiles_max_workers`, `backfill_max_workers` – per-stage worker caps. Leave at `0` to let `auto_tune` decide at runtime; set a positive integer to override exactly.
- `h3_max_cells` – safeguard for extremely fine H3 resolutions
- `tiles_minzoom` / `tiles_maxzoom` – output MBTiles zoom range
- `mem_target_frac` / `approx_gb_per_worker` – memory targeting for the auto-tuner

If processing becomes unstable on a machine with limited RAM, start by lowering parallelism and/or using coarser geocodes.

## Memory safety nets

The processing pipeline runs three layers of memory protection by default:

- **Pre-flight check** before flatten — if host RAM use is already above `flatten_preflight_max_vm_percent` or pagefile/swap is above `flatten_preflight_max_swap_gb`, the stage refuses to start and writes a clear abort message instead of swap-storming.
- **Per-pool panic watchdog** (`mem_panic_percent` / `mem_panic_grace_secs`) — if RAM use crosses the threshold and stays there past the grace period, the active multiprocessing pool is terminated cleanly with an actionable error.
- **Process-lifetime sentinel** (`mem_lifetime_panic_percent` / `mem_lifetime_panic_grace_secs`) — last-resort backstop covering parent-side work between pools; on trip, the entire run is killed.

These are usually fine at their defaults. Lower `mem_panic_percent` if you share the host with other heavy workloads; raise it on dedicated workstations.

## Mosaic union batching

The basic_mosaic build's "Reducing coverage" stage runs single-threaded GEOS unions. On hosts with ample RAM, larger batches and a higher partials ceiling cut total time substantially:

- `mosaic_coverage_union_batch` — bigger batches (~2000-4000 on 64+ GB hosts) produce fewer, larger intermediate unions
- `mosaic_line_union_max_partials` — higher cap (32-64) means fewer reduction rounds
- `mosaic_coverage_union = false` — escape hatch that skips the coverage-reduction stage entirely and falls back to STRtree filtering (slower per-face filtering, but no hours-long single-threaded merge tail)

The **Tune processing** tab populates these for your host based on RAM tier and CPU count.

## Basemap and tile caching

Report map rendering can use a cached XYZ tile downloader. The mode is configured by `report_basemap_mode`:

- `xyz` – use the built-in downloader with persistent cache under `output/tile_cache/`
- `contextily` – use contextily if installed
- `auto` – prefer contextily, fall back to xyz

## Common pitfalls

- **QGIS opens but layers are missing**: run **Run area processing** first so `output/geoparquet/` and `output/mbtiles/` exist (see [[QGIS]]).
- **Paths break after moving folders**: keep the standard layout, or use `MESA_BASE_DIR`.
- **File locks**: close QGIS and map viewers before rerunning processing, especially when regenerating MBTiles.
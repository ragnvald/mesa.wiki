In this chapter we cover a few advanced themes for power users.

For developer and IT details (scripts, executables, and running from source), see [[Technical]].

## Iterative workflow: full run first, then re-run only what changed

The processing pipeline is a chain of stages, each reading the previous stage's parquet output from disk and writing its own. That on-disk hand-off is what makes selective re-runs possible — once a stage has finished, you can change parameters that only affect a downstream stage and rerun **just that stage** without redoing the heavy work upstream.

The intended workflow is therefore:

1. **First time:** run the entire pipeline end-to-end so every stage has a valid output.
2. **Iterate:** change the parameter you want to explore, then in the **Process** runner switch to **Advanced**, untick everything except the affected stage and the ones downstream from it, and rerun.

### What each stage reads and writes

| Stage | Reads | Writes | Re-run cost |
| --- | --- | --- | --- |
| **Prep** | input parquet metadata, asset/geocode counts | workspace status files | seconds |
| **Intersect** | `tbl_asset_object`, `tbl_geocode_object` | `tbl_stacked/` (partitioned dataset) | minutes to hours; the heaviest stage |
| **Flatten** | `tbl_stacked`, sensitivity classification from `config.ini` | `tbl_flat.parquet` | seconds to minutes; scales with `tbl_stacked` size |
| **Segment** | `tbl_flat` | `tbl_segmentation` | seconds to minutes |
| **Classification** | `tbl_stacked`, `tbl_geocode_object` | `tbl_seg_mv`, `tbl_seg_mv_profile` | minutes to hours; the slowest stage, and only run when switched on under Configure → Classification |
| **Tiles** | `tbl_flat` | `output/mbtiles/*.mbtiles` | minutes; depends on zoom range and bounding box |
| **QGIS project** | `tbl_flat`, the shipped `qgis/mesa.qgz` | `qgis/mesa_results.qgz` | seconds; independent of Tiles from 5.7 |
| **Lines** | line inputs, `tbl_flat` | `tbl_lines_buffered`, `tbl_segments`, `tbl_segment_flat` | seconds to minutes; small datasets only |
| **Analysis** | `tbl_flat`, `tbl_stacked`, analysis polygons | `tbl_analysis_*` outputs and JSON summaries | seconds per study area |

A stage's checkbox is greyed out when its required input is missing on disk. That is the safety net — the runner refuses to run Tiles without `tbl_flat`, refuses to build the QGIS project without `tbl_flat`, and so on. Up to 5.6 there was also a **Backfill** stage between Flatten and Segment; it was removed in 5.7 and nothing replaces it.

### Where the per-stage checkboxes live

In the **Process (step 3) → Process** runner, the toggle at the top right switches between **Normal** and **Advanced**. Normal runs everything that has valid inputs. Advanced exposes a per-stage grid: tick exactly the stages you want this run to touch.

The stages are listed in run order in one numbered column: **1 Prep**, **2 Intersect**, **3 Flatten**, **4 Segment**, **5 Classification**, **6 Tiles**, **7 QGIS project**, **8 Lines**, **9 Analysis**.

The runner's status text shows numbered progress per stage, so you can confirm afterwards that only the stages you ticked actually ran.

### Visual: full run vs. selective re-runs

The diagram below puts the seven pipeline stages along a shared timeline (Prep → Analysis). Each row is a scenario; the bars show which stages actually run in that scenario. Stages that don't appear in a row are skipped because they would only redo work the parameter change didn't invalidate. Bar lengths roughly reflect typical relative cost, not absolute time.

<a href="images/efficient_workflow.png"><img src="images/efficient_workflow.png" style="max-width:100%; height:auto;"></a>

> Stage 6 (asset re-import / new geocode resolution) is the most expensive iteration after Stage 1 because it invalidates `tbl_stacked` and forces Intersect to rerun. Stages 3, 4, and 5 are the cheapest iterations because they touch a single, downstream table.

### Cookbook: what changed → which stage to re-run

The first column lists the parameter or input you changed; the second lists the **minimum** stage set you need to tick in Advanced mode. "Plus downstream" means anything to the right of that stage in the table above which produces an output you still want refreshed (Tiles map, Analysis report, etc.).

| If you changed… | Re-run from… | Notes |
| --- | --- | --- |
| Importance / susceptibility per asset group (Parameters helper) | **Flatten** (plus Tiles / Analysis) | Intersect output is unchanged; only `tbl_flat` recomputes. This is the cheapest meaningful iteration loop. |
| Sliver cleanup toggle (`flatten_sliver_min_area_m2`, the runner checkbox) | **Flatten** (plus Tiles / Analysis) | Sliver removal is part of flatten. |
| `tiles_minzoom` / `tiles_maxzoom` | **Tiles** only | `tbl_flat` is unchanged; only MBTiles regenerate. |
| Line buffer / segmentation parameters, line geometry edits | **Lines** only | Line outputs are independent of the geocode pipeline. |
| Analysis polygons / study-area definitions | **Analysis** only | Reads existing `tbl_flat` and `tbl_stacked`. |
| `cell_size`, `chunk_size`, `geocode_soft_limit`, `asset_soft_limit` | **Intersect + Flatten** (plus downstream) | These shape `tbl_stacked` itself. |
| Added a new H3 resolution or a new custom geocode group | **Intersect + Flatten** (plus downstream) | New geocode IDs appear in `tbl_stacked`, so flatten and everything after must rerun. |
| Re-imported assets (Workflows → Prepare data → Assets) | **Intersect + Flatten** (plus downstream) | New asset rows in `tbl_asset_object` invalidate the existing intersection. |
| Re-imported or regenerated geocodes | **Intersect + Flatten** (plus downstream) | Same reason — `tbl_geocode_object` changed. |
| `mosaic_coverage_union_batch`, `mosaic_line_union_max_partials`, `mosaic_coverage_union` | Re-publish `basic_mosaic` from **Geocodes**, then **Intersect + Flatten** (plus downstream) | These tune the mosaic build. The mosaic is a geocode group, so changes propagate from intersect onwards. |
| Worker counts (`max_workers`, `flatten_*_workers`, `tiles_max_workers`) | Whatever stage is next | These don't change *outputs*, only *how the next run executes*. Override what you need, rerun the affected stage. |
| `report_basemap_mode`, report-level layout / styling | Re-run **Report engine** (Workflows → Results) | Reports read existing parquet/MBTiles. Processing stages do not need to rerun. |

### Practical tips

- Read the **`[auto-tune]`** block at the top of every run log to verify the runner picked the worker counts you expected. If you've just set `flatten_max_workers = 4` in `config.ini` but the log shows `flatten_max_workers = 1`, auto-tune was constrained by available RAM — close other apps or raise `mem_target_frac` and rerun.
- The pre-flight at the start of Flatten checks both system-wide RAM use and a dataset-aware peak estimate (see [Memory safety nets](#memory-safety-nets) below). It will let small datasets through on busy desktops; if it ever blocks you incorrectly, the abort message names the two operator knobs to relax.
- Use **Manage data → Store data** before exploratory parameter sweeps. Reverting is one click; figuring out what changed three iterations later is not.
- The **Status** tab shows row counts for `tbl_stacked` and `tbl_flat`. If you tick "Flatten only" and rerun, watch the `tbl_flat` row count change; `tbl_stacked` should stay the same.
- For pure parameter sweeps (importance / susceptibility only), tick just **Flatten**. Tiles and Analysis can wait until you've settled on a parameter set worth rendering.

## Workspace location overrides (`MESA_BASE_DIR`)

The workspace folders (`input/`, `output/`, `qgis/`, `config.ini`) live in the data folder of a packaged build, or next to `mesa.py` when running from source. From 5.7 a packaged build asks where the data folder should be on the first start; it proposes `<Documents>\MESA`, or a folder outside OneDrive when your Documents are synchronised, and shows the location at the bottom of the main window.

If you want to keep the application code in one folder but your data workspace somewhere else, set an environment variable before launching:

- `MESA_BASE_DIR` = path to the workspace root

When set, MESA reads `config.ini` and writes `output/` under that folder.

## Performance knobs (config.ini)

Most performance-related switches live in `config.ini` under `[DEFAULT]`. Common ones:

- `chunk_size` – processing chunk size for heavy spatial operations
- `max_workers`, `flatten_max_workers`, `flatten_small_max_workers`, `tiles_max_workers` – per-stage worker caps. Leave at `0` to let `auto_tune` decide at runtime; set a positive integer to override exactly.
- `h3_max_cells` – safeguard for extremely fine H3 resolutions
- `tiles_minzoom` / `tiles_maxzoom` – output MBTiles zoom range
- `mem_target_frac` / `approx_gb_per_worker` – memory targeting for the auto-tuner

If processing becomes unstable on a machine with limited RAM, start by lowering parallelism and/or using coarser geocodes.

## Memory safety nets

The processing pipeline runs four layers of memory protection by default:

- **Pre-flight check** before flatten — if host RAM use is already above `flatten_preflight_max_vm_percent` or pagefile/swap is above `flatten_preflight_max_swap_gb`, the stage refuses to start and writes a clear abort message instead of swap-storming.
- **Per-pool soft throttle** (`mem_soft_throttle_percent` / `mem_soft_throttle_grace_secs`, added in MESA 5.1) — if RAM use crosses the soft threshold for the grace period, the active multiprocessing pool is drained and restarted with **half the workers**. The run continues, just slower. Set the percent to `0` to disable the soft tier.
- **Per-pool panic watchdog** (`mem_panic_percent` / `mem_panic_grace_secs`) — last-resort tier above the throttle. If pressure keeps climbing past this threshold, the pool is terminated cleanly with an actionable error and the run aborts.
- **Process-lifetime sentinel** (`mem_lifetime_panic_percent` / `mem_lifetime_panic_grace_secs`) — covers parent-side work between pools; on trip, the entire run is killed.

These are usually fine at their defaults (`65 / 5` soft, `85 / 10` hard, `90 / 5` lifetime). Lower the soft and panic percents if you share the host with other heavy workloads; raise them on dedicated workstations. The soft tier is wired into flatten (large and small phases); intersect reads the threshold but only acts on the hard tier.

## GeoParquet compression (ZSTD)

From MESA 5.1, every `to_parquet` write in the processing pipeline uses `compression="zstd", compression_level=3` rather than the previous SNAPPY default. On large `tbl_stacked` partitions this halves on-disk size; small partitions see a more modest gain. The read path is unchanged — `pyarrow` decodes both transparently — so a partially-mixed dataset during the transition (some SNAPPY partitions from a previous run, some new ZSTD ones) reads fine. Existing SNAPPY partitions stay SNAPPY until the next `prep+intersect` rewrites them; force a full rewrite if you want a uniformly ZSTD dataset.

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

### First-run cost

The **first** report run on a new AOI (or after the local cache has expired) must download every basemap tile the report touches from `tile.openstreetmap.org`. With each map covering several hundred tiles across multiple zoom levels, this can add **minutes to tens of minutes** to the run depending on report scope, network speed, and OSM tile-server response time. Subsequent runs that touch the same area read from `output/tile_cache/` and complete much faster.

Tiles are cached for **30 days** (`TILE_CACHE_MAX_AGE_DAYS` in `code/report_generate.py`). Older tiles are re-fetched the next time they are needed. The cache is keyed by `zoom/x/y`, so entries are reusable across atlases and reports that cover overlapping areas.

Practical tips:

- Run the report once on a representative AOI before a workshop or live demo so the cache is warm.
- The cache is portable: copying `output/tile_cache/` between machines (or between projects covering the same area) skips the download phase entirely.
- If you regenerate reports frequently and tile-server response is slow, prefer a single wide first run that covers the eventual report extent over running narrow then expanding.
- Be respectful of the OSM tile-server [usage policy](https://operations.osmfoundation.org/policies/tiles/) — the cache is there partly for that reason.

## Common pitfalls

- **QGIS opens but layers are missing**: run **Run area processing** first so `output/geoparquet/` and `output/mbtiles/` exist (see [[QGIS]]).
- **Paths break after moving folders**: keep the standard layout, or use `MESA_BASE_DIR`.
- **File locks**: close QGIS and map viewers before rerunning processing, especially when regenerating MBTiles.
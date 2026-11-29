# Data and data quality

Most MESA results trace back to the quality of the inputs. Two layers with the same geographic extent and the same sensitivity values can produce very different mosaics depending on how their geometry was prepared and what attributes survive into MESA's processing tables. This page is the practical guide.

It covers:

- where MESA reads inputs from and what file formats it accepts
- coordinate systems and projections
- how to prepare your data so MESA's import does the right thing
- what MESA does to your data at import and during processing
- the canonical output tables and what each one contains
- common data quality issues and how to spot or avoid them

If you want to know which buttons to click rather than what is happening underneath, see [[Quickstart]] and [[User-interface]].

## Input data folders

MESA reads inputs from a fixed folder layout inside the workspace. For a packaged build that is the data folder you chose on the first start (MESA proposes `<Documents>\MESA`, or a folder outside OneDrive when your Documents are synchronised); when running from source it is the repository folder. The folder with `mesa.exe` holds only the program, and nothing you put there is read:

<p align="center"><a href="images/data_folders.png"><img src="images/data_folders.png" alt="MESA input data and folder layout" style="max-height:400px; width:auto;"></a></p>

<p align="center"><sub><em>Figure generated with ChatGPT.</em></sub></p>

<details>
<summary>Same information as a table (for search and machine readability)</summary>

| Folder | Contents | Required |
| --- | --- | --- |
| `input/asset/` | Area-asset datasets, organised into one subfolder per asset group. | Yes |
| `input/geocode/` | Geocode layers (analysis grids / polygons). | Yes (or generate inside MESA) |
| `input/lines/` | Line datasets — pipelines, rivers, roads, transmission lines. | Optional |
| `input/atlas/` | Atlas-tile polygons used by QGIS atlas layouts. | Optional |
| `input/images/` | Project imagery referenced by reports. | Optional |
| `input/evaluate_landuse/` | Land-use classification inputs (advanced). | Optional |

</details>

### Supported file formats

MESA reads inputs through GeoPandas and Fiona/PyOGRIO, so common vector formats work: GeoPackage (`.gpkg`), Shapefile (`.shp` + sidecars), GeoParquet (`.parquet`), and a few others.

In practice:

- **GeoPackage is the safest input format**. It preserves long attribute names, long string values, and a clear schema in one file.
- **Shapefile works but truncates**. Column names are silently shortened to 10 characters, string values longer than 254 characters are clipped, and field types may be downgraded. If two columns share the first 10 characters, the second one becomes `<name>_2` — confusing during attribute classification.
- **GeoParquet** is fine for inputs but is mostly used by MESA for its own working tables.

If a layer carries critical attribute information, deliver it as GeoPackage where possible.

### Folder hygiene

A few practical rules that prevent silent confusion at import:

- One asset group per subfolder under `input/asset/`. The subfolder name becomes the group name.
- Don't mix shapefile sidecars from a previous version with a freshly exported `.gpkg` in the same folder. Either format alone is fine; mixed folders force MESA to pick one and skip the other.
- A `.gpkg` may contain multiple layers — MESA reads each layer in turn. Empty layers and 0-feature layers are skipped.
- Empty subfolders are ignored, but tools like search indexers can leave hidden temp files behind. If imports behave oddly, list the folder and look for stray `.tmp` or `.lock` files.

## Coordinate systems and projections

MESA distinguishes three projections in `config.ini`:

- `working_projection_epsg` (default `4326`) — the projection MESA uses for fast spatial work in lat/lon.
- `area_projection_epsg` (default `3035` for Europe) — an equal-area projection used when MESA needs to compute areas in m². Choose an equal-area projection appropriate to your study region (e.g. `3035` ETRS89-LAEA Europe, `5070` Albers Conical for North America, a UTM zone for a country-scale study).
- `output_projection_epsg` (default `4326`) — the projection MESA writes outputs in.

Inputs in any projection are read; MESA reprojects them into the working projection on read. If inputs are missing a CRS entirely (some old shapefiles), MESA cannot guess — fix that with `Set CRS` in QGIS before importing.

When you change `area_projection_epsg`, area-based numbers in `tbl_flat` (cell area in m²) and reports change accordingly. Pick the projection once, document it in your project notes, and stick with it.

## Preparing your data

This is the section that most affects results. The recommendations come from the team's experience, not the tool's defaults.

### Ecological / organic asset polygons work best

Wetland outlines, settlement footprints, river polygons, protected-area boundaries, atlas pages — anything where the polygon shape carries real geographic information. `basic_mosaic` subdivides on those boundaries, so each mosaic face represents a meaningful "what overlaps here" region. The mosaic stays compact and the result map reads as discrete sensitivity zones.

### Gridded / raster-derived asset layers are the failure mode

"Every-pixel-is-a-polygon" datasets — typically the result of running `r.to.vect` or `raster_to_polygon` on a classification raster without a follow-up dissolve — produce two distinct problems in MESA:

- **Per-cell visual moire**. The mosaic visualisation paints each individual cell, and the source grid pattern shows through. This is a local cosmetic problem and is the deliberate tradeoff MESA accepts when no honest classifier attribute exists.
- **Mosaic-face collapse if the cells form large continuous coverage AND the layer has no honest classifier column**. With nothing to key the dissolve on, every polygon ends up in the same group. After dissolve and explode, the layer collapses to a few mega-faces that cover its natural extent. Where multiple such layers overlap, the mosaic can produce single faces tens of thousands of square kilometres in size, mechanically attributing the maximum sensitivity of any contributor across enormous regions. To avoid that outcome, MESA now skips the dissolve when no uniform classifying attribute exists, accepting per-cell moire instead.

The takeaway: raster-derived asset layers without a classifying attribute are a known hazard. MESA handles them conservatively (no dissolve → moire), but the right fix is upstream.

<p align="center"><a href="images/artefacts.png"><img src="images/artefacts.png" alt="How gridded vector data creates map artefacts" style="max-height:400px; width:auto;"></a></p>

<p align="center"><sub><em>Figure generated with ChatGPT.</em></sub></p>

### Operator recommendations

- **Vectorise-and-classify before import.** In QGIS: `r.to.vect` to convert raster to polygons, then `Dissolve` keyed on the cell value. The result is a layer with N polygons (one per class region) and a meaningful classifying column the dissolve can honestly key on. Importing into MESA is then trivial.
- **One file per sensitivity bin** is the simpler workaround when full vectorisation is impractical. MESA already supports the convention `<theme>_<bin>.shp` (e.g. `SpeciesRichness2010_0-5.shp` / `_6-10.shp` / `_11-15.shp`). Each file's importance/susceptibility is set per asset group in **Parameters**, so within a file the attributes are uniform and the dissolve has something to key on. The downside is more files; the upside is clean dissolve behaviour.
- **Any layer with millions of polygons at sub-100 m resolution** should be considered a data-prep candidate. If you cannot reduce the polygon count, expect moire visual cost, but at least no quantitative bleed.

### Attribute hygiene

A few attribute-side rules that affect what survives import:

- Use a single, consistent classifier column per layer (e.g. `class`, `category`, `code`). Mixed classifiers in one file confuse the smart-key dissolve.
- Avoid mixing `null`, empty string, and `0` to mean "unknown". Pick one and use it consistently — otherwise MESA treats them as three distinct dissolve groups.
- Per-pixel measurements, FIDs, and cell IDs are useful for raster QA but should be **dropped before MESA import**. They have a unique value per row, which makes the dissolve see every row as its own group.

### Pre-check in QGIS

Open new inputs in QGIS before importing to MESA. Five-minute checks catch most of the issues:

- Feature count: a layer with 2 million features at country scale is a red flag.
- CRS line in the layer properties dialog: empty or "unknown" CRS needs `Set CRS` before import.
- One feature symbology coloured by the proposed classifier column: gives a visual sanity check on the bins.
- Geometry validity: QGIS's `Check Validity` algorithm finds invalid rings and self-intersections before MESA has to.

## What MESA does at import

The `Assets` import (and the other importers under **Workflows → Prepare data**) runs three things in order:

1. **Geometry validation.** Every geometry passes through `make_valid()` with a `buffer(0)` fallback before further work. This is always-on, regardless of the "Validate geometries" checkbox state, because the dissolve step downstream is sensitive to invalid rings (a real-world example: an unclosed `LinearRing` in `ChimpanzeeCombined.shp` previously crashed `unary_union` with `IllegalArgumentException`).
2. **Smart-key dissolve** (default on, can be disabled per-import via **Dissolve adjacent polygons (recommended)** on the Import tab). Classifies each attribute column as **uniform** (single value across all rows in the layer — a real classifier worth keeping) or **diverging** (per-row noise like cell IDs / FIDs / per-pixel measurements). Diverging columns are dropped from the working frame so they do not block the dissolve. The dissolve then merges touching polygons that share the same uniform-attribute values, and explode splits the result back into single-part features.
3. **Buffer points and lines** (always on for non-polygon inputs). Raw Points and LineStrings have zero area, so their intersection with any geocode polygon contributes nothing to `tbl_stacked`. MESA buffers them in `EPSG:3857` using `default_point_buffer_m` and `default_line_buffer_m` from `config.ini` (default 30 m each), then projects back. Polygon inputs pass through untouched.

A per-layer progress log and a final import summary make it visible exactly what was merged, buffered, or skipped:

```
Cultural_sites: checking dissolve potential on 1,847 polygons (by 4 attribute columns)...
Cultural_sites: dissolving...
Cultural_sites: dissolved 1,847 -> 23 polygons.
Wetlands_AGEMP: no uniform attribute column to key on; skipping dissolve, keeping 2,612,084 original polygons.
[...]
Import summary: 14 layers, 2,841,396 polygons before, 2,613,712 after dissolve. 9 layers reduced, 1 layer skipped (no_uniform_key).
```

The "skipped" line is the conservative behaviour described above. It is not a bug; it is MESA refusing to mass-collapse a layer that has no honest classifying attribute, accepting per-cell moire instead.

## Data quality during processing

The processing pipeline applies several defensive layers that affect data quality:

- **Three-phase flatten** runs huge / large / small partitions with progressively wider parallelism. This affects throughput, not correctness, but it means a few skewed partitions cannot block the rest of the run.
- **Sliver cleanup** removes cells from `tbl_flat` whose computed area falls below `flatten_sliver_min_area_m2` (default 1 m²). These are precision artifacts from polygonising asset edges — geometric noise, not real cells. The threshold is configurable, and an Advanced UI checkbox lets you disable it per-run.
- **Pre-flight RAM/swap check** before flatten. If host memory is already near the configured ceilings, the stage aborts cleanly instead of producing partial outputs under swap pressure. See [[Troubleshooting]] for the recovery procedure.
- **Memory panic watchdog** runs alongside every multiprocessing pool. Crossing a configurable RAM threshold for too long terminates the active pool cleanly and keeps the rest of the project state intact.

## Output data tables

MESA writes its canonical analysis store to `output/geoparquet/`. The most important tables are:

| Table | Contents |
| --- | --- |
| `tbl_asset_group` | One row per asset group (subfolder under `input/asset/`). Importance, susceptibility, sensitivity values are set per group via **Parameters**. |
| `tbl_asset_object` | One row per imported asset polygon, with attributes plus a serialised "attributes" string for traceability. Geometry is in `working_projection_epsg`. |
| `tbl_geocode_group` | One row per geocode group (e.g. `basic_mosaic`, `H3_R07`, `QDGC_L06`). Generated grids carry a two-digit level from 5.7; older projects are renamed on first start. |
| `tbl_geocode_object` | One row per geocode cell, with the parent group reference. |
| `tbl_stacked` | The "where assets touch geocodes" intersection result. Multi-part: one row per (asset, geocode) pair. Used by flatten to compute per-cell sensitivity. |
| `tbl_flat` | The flattened analysis result: one row per geocode cell with its summary sensitivity (max, mean, count, codes, area_m²). The primary input to maps and reports. |
| `tbl_system_capabilities` | Host fingerprint snapshot used by the **About** tab and `auto_tune`. |

Lines processing produces parallel tables (`tbl_segment_*`) when enabled.

## Common data quality issues

Symptoms and where to look first:

- **Mosaic shows a visible grid pattern overlay.** The cause is a raster-derived asset layer with no uniform classifier. Either accept the moire as cosmetic, or redo the data prep with vectorise-and-classify (see above).
- **A handful of mosaic cells are very large and dominate the report.** Likely a layer was collapsed to a mega-face because nothing classifying could key its dissolve. Current MESA versions skip the dissolve in that case — verify by checking the import summary log for `no_uniform_key` skips. If a mega-face exists in current outputs, regenerate `basic_mosaic` after re-importing assets.
- **`tbl_flat` has many cells with `area_m² ≈ 0`.** If they total < 1 m², they are precision slivers and the sliver-cleanup step should drop them. If many cells are above the threshold but still tiny, your input geometry has very fine detail that survived buffer/intersect.
- **Imported layer is silently empty in MESA.** Check (1) projection — if a layer has no CRS, MESA cannot reproject it; (2) geometry validity — a layer that fails `make_valid` with no salvageable geometry will be skipped; (3) format — for shapefiles, confirm `.shx` and `.dbf` sidecars accompany the `.shp`.
- **Two runs of the same input produce different `tbl_flat` row counts.** Double-check that import dissolve was on in both, that the same `default_*_buffer_m` values were used, and that the same projection was active.
- **Report numbers do not match QGIS-loaded `tbl_flat`.** Confirm both are reading the latest `output/geoparquet/`, that you have not regenerated MBTiles between QGIS rendering and report generation, and that QGIS is using the same `output_projection_epsg`.

## Storing data and reproducibility

A few habits that pay off when revisiting a project later:

- **Store your data** (Manage MESA data → Store data) before regenerating heavy outputs on changed inputs. The **Options** dialog lets you choose what to include, organised by category:
  - **Input data** (`input/` + `config.ini`) is *always* included — it is the source of the project.
  - **Output data** is selectable per category, each on by default:
    - **Processed databases** — `output/geoparquet/` and segmentation results (small, but the analytical core of the project).
    - **Tiles** — `output/mbtiles/`. Large (often gigabytes) and regenerable from `tbl_flat`; untick for a small package.
    - **Reports** — generated Word/Excel reports under `output/reports/`.
  - The downloaded **basemap cache** (`output/cache/`) is *never* included — it is just cached web tiles and only bloats the archive.
  - Optionally include the **AI token** (`secrets/`, off by default) and pick **compression** (Compatible ZIP/DEFLATE, or Smaller ZIP/LZMA for ~30–40 % less on text and parquet). A full package (input + all output) is enough to restore the exact pre-change state.
- Keep a `README.txt` next to each `input/asset/<group>/` folder describing the data source, date, and any prep steps. The note is invaluable when re-running 6 months later.
- The build/version banner in the launcher (`5.8.0 Build YYYY-MM-DD HH:MM` for packaged distributions) appears in the **About** tab and lets you tie an output back to a specific MESA build.

## Related pages

- [[Quickstart]] — end-to-end workflow walkthrough
- [[User-interface]] — what each tab and helper does
- [[Troubleshooting]] — what to do when imports fail or processing aborts
- [[Advanced]] — performance and memory tuning
- [[Method]] — the MESA assessment method itself

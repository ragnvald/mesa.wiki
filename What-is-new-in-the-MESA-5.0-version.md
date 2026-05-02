# What's new in MESA 5.0

MESA 5.0 is a usability-, packaging-, and reliability-focused update of the desktop workflow. The headline gains are **faster processing on real project data** and **a much lower crash rate on long runs**, both driven by smarter memory and CPU balancing inside the pipeline. Around those two, the launcher has been simplified, screens have been deprecated or moved, and the report engine has had a substantial polish pass.

This page summarises the most important user-visible changes in the current build line.

## Headline gains

### Substantially faster processing

Recent work in the data pipeline cuts avoidable temp-I/O, re-plans chunks more carefully, and tightens the flatten path. On larger projects this materially shortens processing time and reduces the feeling that runs are "stuck" in I/O-heavy phases. Exact improvement depends on dataset size, geometry complexity, disk speed, and hardware.

### Far fewer crashes on long runs

A 140+ GB peak-RSS swap stall on a 64 GB host showed where the previous memory budgets were too optimistic. Several layers now protect long-running jobs:

- **Runtime auto-tuning of worker counts.** A new `auto_tune` step at the start of every run derives values for performance-sensitive worker keys (`max_workers`, `flatten_max_workers`, `flatten_small_max_workers`, `flatten_huge_partition_mb`, `tiles_max_workers`, `backfill_max_workers`) from the live host fingerprint and the project's data fingerprint. Any non-zero value in `config.ini` is honoured exactly as set and logged as `user-set; auto-tune skipped`.
- **Platform-aware memory budgets.** Apple Silicon hosts use a tighter budget because unified memory is shared with the GPU; Windows / Linux / Intel Mac hosts use a wider budget.
- **Pre-flight RAM/swap check** before the flatten stage. If host RAM use is already high, or if there is large swap residue from a previous run, the stage aborts cleanly with a clear message instead of entering swap-death.
- **Per-pool memory panic watchdog** for every multiprocessing pool (intersect / flatten-large / flatten-small / backfill). Crossing a configurable threshold for too long terminates the pool cleanly with an actionable error.
- **Process-lifetime sentinel watchdog** as a last-resort backstop covering parent-side work between pools.
- **Three-phase flatten split** - huge / large / small partitions run with progressively wider parallelism and progressively smaller per-worker memory budgets, so a few skewed partitions do not cap the rest of the run.
- **Sliver cleanup** drops zero-area precision artifacts from `tbl_flat` after polygonisation; cutoff is configurable and can be turned off per run.

A single `[auto-tune]` block at the top of each run log summarises the platform, hardware, data fingerprint, and per-key decisions, so operators can audit at a glance instead of grepping scattered log lines.

## Launcher and workflow

### Simpler tab structure

The desktop launcher now has **five tabs** (down from the earlier six):

- **Workflows** - launch the per-phase tools
- **Status** - project counters, recent activity, and headline metrics
- **Manage data** - backup, restore, clear output, and **Publish to GeoNode**
- **Config** - direct `config.ini` editor; also opens the **Tune processing** popup
- **About** - build banner and system profile

Two former top-level tabs were extracted into popups so the launcher stays focused on day-to-day work:

- **Tune processing** is now a popup launched from the **Config** tab.
- **Publish to GeoNode** is now a popup launched from the **Manage data** tab.

The **Workflows** tab still groups actions into four phases (Prepare / Configure / Process / Results), but **Lines** has moved from "Prepare data" to "Configure", reflecting that lines only matter once the line analysis is enabled.

### Unified processing runner with numbered stages

The **Process** helper remains the centre of heavy computation, but the runner is more explicit and easier to control:

- **Numbered stages** in both the run grid and the live status text, with rerun guidance when individual stages have already completed.
- **Backfill** is its own pipeline stage with its own checkbox alongside Prep / Intersect / Flatten, instead of being folded into flatten.
- **Normal / Advanced** toggle hides per-stage selectors and the sliver-cleanup option behind a deliberate click.
- **Directional headers** in the Advanced grid show stage order at a glance.
- **Progress map** is launched from inside the runner window.
- **CLI flags** (`--no-prep`, `--no-intersect`, `--no-flatten`, `--no-cleanup-slivers`) mirror the GUI controls for headless runs.

### Tune processing is safer

Tune processing follows an evaluate-before-commit pattern:

- **Evaluate** shows current versus advised values first
- **Commit changes** is separate
- **Restore previous tuning** rolls back the last committed tune set

It complements `auto_tune` rather than replacing it: Tune writes a persistent snapshot of advised values to `config.ini`, while `auto_tune` derives the actual worker counts at runtime from whatever is in the file plus the live RAM and CPU situation.

## Authoring and reporting

### Smarter asset import

`Assets` import now has two convenience options on the Import tab, both on by default:

- **Dissolve adjacent polygons** merges touching polygons that share identical attribute values, eliminating the source-grid moiré pattern produced by raster-derived layers.
- **Buffer points and lines** at import time, using `default_point_buffer_m` and `default_line_buffer_m`, so zero-area features actually contribute to `tbl_flat` instead of being silently filtered out by polygon-only intersect logic.

Per-layer progress and a final import summary make it visible exactly what was merged or buffered.

### Atlas helper surfaces existing state

The atlas helper now reads existing atlas state on open, asks before overwriting, and includes a **Delete** action for the current atlas. Re-running the helper no longer silently replaces work-in-progress.

### Report engine polish

The Word report engine has had a layout pass:

- **Index maps** include legends.
- **Area maps** are scaled down to leave room for explanatory text per section.
- **Atlas tile maps** show the full atlas grid as context with the current tile highlighted.
- **Each atlas tile heading** begins on a fresh page.
- **Progress bar** in the report engine expands with the window.

### Clearer index labels and inline documentation

Several map-viewer and Parameters labels were tightened, and an in-product link to the wiki was added so analysts can read the underlying definitions without leaving the app:

- The **Results map** layer toggle list now collapses behind a **Layers** header, freeing screen space, and each layer carries an **(i)** info icon that opens the matching section of the [[Indexes]] wiki page.
- Layer labels were renamed for precision: **Groups total** is now **# asset groups**, **Assets total** is now **# asset objects**, and the bare **Importance** toggle is now **Importance (max)** to mirror the popup field.
- **Parameters → Index weights** grew an **(i)** icon for each weight frame, a **Tuning tips** callout (filter via 0, emphasise via boost, flat by default), and an **OWA index — no tunable input** explainer so users no longer expect to find OWA controls. The misleading "(OWA)" subtitle on the sensitivity-weight block was also dropped.
- The [[Indexes]] wiki page now documents the four supplementary per-cell indicators (`sensitivity_max`, `importance_max`, `asset_groups_total`, `assets_overlap_total`) alongside the three normalised indices, with comparison tables that distinguish each raw layer from its weighted counterpart.

## Foundations

### Cleaner helper model

The packaged launcher no longer relies on every helper being a separate executable. Several Qt helpers are embedded and launched in-process from `mesa.exe`. Standalone tools are kept where that still makes sense, especially pywebview-based helpers and raster-tile generation. The result is fewer mismatches between source runs and packaged runs and more reliable helper startup.

### Cleaner version banner and populated About system panel

- The launcher now reads simply **MESA 5**. The packaged build timestamp and other build metadata have moved out of the header and into the **About** tab, where they sit alongside the rest of the build context.
- **About → Your system** is populated from the first launch (previously could appear blank because the snapshot was written on a background thread). A friendly platform string renders Windows 11 as "Windows 11" rather than the kernel-level "Windows-10".

### GeoParquet-first workflow

MESA 5.0 continues the move toward canonical GeoParquet outputs:

- core outputs live under `output/geoparquet/`
- MBTiles are generated under `output/mbtiles/`
- reports are generated under `output/reports/`

This keeps the data model consistent across processing, comparison, reporting, and QGIS use.

### Reporting stays Word-first

The report engine continues to focus on `.docx` output. Word reports are built from the latest GeoParquet and MBTiles outputs; line reporting and atlas-aware reporting remain part of the same report workflow. QGIS is still the preferred route when you need manually composed printable map layouts.

### Wiki refreshed

The wiki text and screenshots have been refreshed against the current build, including the new launcher structure, popup-based Tune and GeoNode flows, numbered processing stages, and the report engine layout changes.

## Related pages

- [[Quickstart]] - run an end-to-end workflow
- [[User-interface]] - what each tab and workflow step does
- [[Technical]] - architecture, folders, build model, and outputs

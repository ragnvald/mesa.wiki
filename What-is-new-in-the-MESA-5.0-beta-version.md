# What’s new in MESA 5.0

MESA 5.0 (beta) is a usability and reliability-focused update of the Windows desktop workflow. The main theme is a clearer end-to-end pipeline (Workflows → Status → deliverables), fewer “modes”, and safer day-to-day operations for teams.

This page summarises the user-visible changes that landed during 2025 development.

## Highlights

### A clearer launcher workflow

The desktop launcher now organises tasks into four phases on the **Workflows** tab:

- **Prepare data (step 1)** – bring inputs into the project (area assets, geocodes, line assets, atlas tiles)
- **Configure processing (step 2)** – adjust processing parameters and project metadata (processing parameters, analysis design, edit assets, edit atlas)
- **Run processing (step 3)** – run the heavy computation (process area, process line, process area analysis, optional raster tiles)
- **Review & publish (step 4)** – open viewers and export deliverables (asset map, analysis map, compare study areas, report engine)

This replaces older layouts where important tools were split across Settings or duplicated across multiple entry points.

### Unified processing with tiles + progress map

The **Process** tool now includes a dedicated **Tiles** step and a built-in **Progress map**:

- **Tiles processing (MBTiles)** can run on an existing `tbl_flat.parquet`, so you can regenerate MBTiles without re-running full area processing.
- **Progress map** opens a minimap that updates during long runs, giving a quick sense of live progress.
- An optional **Split MultiPolygons in tbl_flat** setting lets you explode MultiPolygon rows into individual polygons before downstream analysis.

### Better maps for review (integral maps)

MESA 5.0 improves the built-in map tools used for day-to-day review and QA:

- **Asset map** - quickly inspect and validate input assets and supporting layers.
- **Analysis map** - review analysis results directly from the processed outputs.

The goal is faster iteration: import -> process -> open maps -> spot issues early -> adjust and rerun.

### Side-by-side study area comparison

The **Compare study areas** tool makes it easier to compare outcomes between runs or between alternative configurations.

- View two selections side-by-side to understand *what changed*.
- Useful for QA, sensitivity checks, and stakeholder discussions.
- Complements the QGIS project when you want a quick comparison without doing cartography.

### Report engine: Word-first and simpler

The report engine now focuses on exporting a Word report (`.docx`) under `output/reports/`.

- PDF export from the report engine has been removed.
- Reporting is aligned around a single geocode basis (`basic_mosaic`) to reduce configuration complexity.
- Line reporting has been strengthened (overview + per-line detail pages) with improved map layout so figures stay on one page.
- Inset maps use consistent styling (border/shadow), and the styling knobs are configurable via `config.ini`.

In practice, this means the report output is:

- **More consistent** (fewer switches and special cases)
- **More readable** (maps and figures are laid out to fit cleanly)
- **Easier to share** (a single `.docx` deliverable is often the most practical format for teams)

If you need printable map layouts, the recommended route is still the QGIS project under `qgis/`.

### Backup / restore utility

A dedicated **Backup / restore** tool is available from the **Settings** tab.

- Creates a ZIP backup of `input/`, `output/`, and `config.ini`.
- Lists existing backups and restores from a selected ZIP.
- Restore is explicitly destructive (current data are replaced), with a clear warning and progress indication.

### Safer packaging

Build/packaging logic has been tightened so that sensitive material is not shipped by accident:

- The `secrets/` folder is not copied into compiled distributions.

### Status and monitoring

The **Status** tab is designed for lightweight monitoring (counters, timestamps, links) and avoids heavy IO during startup. It refreshes when selected so opening the app stays fast.

### Safer processing tuning workflow

The **Tune processing** tool in **Settings** now follows an evaluate-before-commit pattern:

- **Evaluate** shows a side-by-side comparison of current versus advised values.
- Suggested changes are highlighted so users can see exactly what would change.
- **Commit changes** is a separate button and only becomes available after evaluation finds at least one change.

This reduces accidental config edits and makes tuning decisions easier to review.

### About tab now shows system profile

The **About** tab includes a system profile pane showing key hardware and environment details (CPU, RAM, GPU, disk, Python). The profile is generated automatically and helps when diagnosing performance or compatibility issues.

### Faster and more robust day-to-day runs

MESA 5.0 is noticeably faster and more stable in common workflows.

- Core tables and outputs are now handled through **GeoParquet**, replacing older GeoPackage-centric workflows.
- This improves responsiveness when reading/writing larger datasets and helps keep runs predictable.
- Alongside this, several processing and reporting paths have been tuned to reduce unnecessary work.

## Related pages

- [[Quickstart]] - run an end-to-end workflow
- [[User-interface]] - what each tab and workflow step does
- [[Technical]] - architecture, folders, and outputs

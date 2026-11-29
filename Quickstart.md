This quick-start guide shows how to run the current MESA 5 workflow end-to-end: prepare inputs, configure parameters, run processing, and review outputs.

For a detailed walkthrough of each view and dialog, see [[User-interface]].

## The MESA tool

MESA is operated from the desktop launcher:

- Packaged distribution: start `mesa.exe` on Windows, or the MESA application on macOS
- Running from source: start `python mesa.py`

From the launcher you can import data, configure parameters, run processing, open interactive viewers, and export reports.

<a href="images/process_overview.png"><img src="images/process_overview.png" style="max-height:340px; width:auto;"></a>
<br><br>

## Getting ready

1. **System** - Windows 11 or macOS on Apple Silicon, minimum 16 GB RAM, minimum 8 CPU cores, and optional QGIS for atlas authoring.
2. **Program** - on Windows, run the MESA installer (from 5.8.0), or unzip the 5.7.1 archive into a folder of its own and start `mesa.exe`. On macOS, open the disk image and drag MESA to Applications. [[Installation]] has the steps. Or clone the repository (source).
   - **Which version on which platform.** MESA 5.7.1 is the newest published build, for Windows 11 and macOS. 5.8.0 is not published yet (see the [[Mesa-changelog-overview]]).
   - **A packaged build keeps your data separately from the program.** On Windows the program folder holds only the program, its license texts and a `READ ME FIRST.txt`, and nothing you put there is read. On macOS the application bundle holds only the program.
   - **On the first start MESA asks where to keep your data.** It proposes `Documents\MESA` on Windows. If your Documents are synchronised by OneDrive or a similar service it proposes a folder outside the synchronised area, because a project is often several gigabytes of files that change while MESA runs. `input/`, `output/`, `config.ini`, `log.txt` and `qgis/` all live in the folder you choose.
   - **The data folder is shown at the bottom of the main window**, with a button that opens it. You can move it under the **Config** tab.
   - **Upgrading:** on Windows, run the new installer. On macOS, replace MESA in Applications with the new one. With a zip archive, unzip it into a new folder. If your data folder was last used with another version, MESA asks whether to continue with that data or to start with an empty project. Starting empty renames the old folder and keeps it.
3. **Disk space** - plan for several GB free space for GeoParquet, MBTiles, logs, reports, and temporary processing files.
4. **No data of your own yet?** Download a demonstration package from Zenodo: [synthetic test data](https://doi.org/10.5281/zenodo.21744039) (small, the right first choice) or [open data from Uganda, Kenya and Ghana](https://doi.org/10.5281/zenodo.21744272). Load it under **Manage data → Restore data**, then import the assets (**Assets → Import assets from folder**), load `input/settings.xlsx` under **Parameters → Load from Excel**, build the mosaic under **Geocodes**, and run **Process**. See [[Home]] for the packages.

| Data set | Description | Required |
| --- | --- | --- |
| Environmental assets | Natural or anthropogenic entities that provide ecological, socio-cultural, economic, or political value. Store each dataset under `input/asset/<collection>`. | Yes |
| Geocode layer | Spatial grids or polygons that aggregate sensitivity. These may be H3 hexagons, quarter-degree grid cells, municipalities, or other non-overlapping polygons under `input/geocode/`. | Yes |
| Line data | Roads, pipelines, coastlines, rivers, or similar linear assets stored under `input/lines/`. | No |
| Atlas tiles | Optional atlas polygons for QGIS atlas exports and report rendering. These can be created inside MESA or imported from `input/atlas/`. | No |
| Analysis areas | Optional study areas/groups used for side-by-side comparison and analysis outputs. | No |

## Importing data

1. Copy asset datasets into `input/asset/`.
2. Copy geocode layers into `input/geocode/`.
3. Copy line datasets into `input/lines/` when you need segment-level sensitivity.
4. Review `config.ini` if you need to adjust projections, tile zoom levels, buffers, or performance knobs.

Then use **Workflows -> Prepare data (step 1)**:

- **Assets** imports asset datasets and lets you maintain asset-group metadata.
- **Geocodes** imports geocode layers and can also generate or refresh supported grids.
- **Lines** imports and edits line data plus segmentation settings.
- **Atlas** imports or creates atlas polygons when you need atlas pages later.

## Configuring the project

Use **Workflows -> Configure (step 2)** before heavy runs:

- **Parameters** edits processing rules such as sensitivity weights, thresholds, and related settings.
- **Analysis** defines optional study-area polygons and named analysis groups.

The launcher also has three supporting tabs:

- **Config** - direct editor for `config.ini`
- **Tune processing** - evaluate current processing settings against hardware-based advice, then commit if wanted
- **Manage MESA data** - store your data as a package, restore one, or clear generated outputs

## Running processing

1. Open **Workflows -> Process (step 3) -> Process**.
2. In the process runner, select the steps you want:
   - **Data processing** (Prep / Intersect / Flatten / **Segment** as sub-stages)
   - **Tiles processing**
   - **Lines processing**
   - **Analysis processing**
3. Leave **Data processing** enabled at minimum for a first full run.
4. Enable **Tiles processing** if you want MBTiles in the same run.
5. Enable **Lines processing** and/or **Analysis processing** when those datasets have been prepared.
6. Use **Progress map** inside the process runner if you want a live minimap during longer runs.
7. Use the **Normal / Advanced** toggle at the top of the runner to expose per-stage selectors and the sliver-cleanup option when you need them; the default **Normal** view runs everything available.

Core outputs are written under:

- `output/geoparquet/`
- `output/mbtiles/`
- `output/reports/`

Processing time depends on asset count, geocode resolution, geometry complexity, and machine resources.

### Iterating without redoing the heavy work

After the first end-to-end run, every stage's output sits on disk and downstream stages can be re-run on their own. This is the intended way to explore parameter changes:

1. Run the full pipeline once so all the parquet outputs exist.
2. Change the parameter you want to try (typically importance or susceptibility in the **Parameters** helper).
3. In the **Process** runner switch to **Advanced** and tick **only** the stages affected by your change — for sensitivity tweaks that is **Flatten**, then **Tiles** if you want the map layers refreshed and **Analysis** if you want the comparison outputs refreshed.

The full mapping from "what I changed" to "which stages I need to rerun" lives in [Advanced → Iterative workflow](Advanced#iterative-workflow-full-run-first-then-re-run-only-what-changed). It covers weight changes, mosaic-tuning changes, geocode additions, asset re-imports, and tile / line / analysis adjustments.

## Reviewing results

After processing, use **Workflows -> Results (step 4)**:

- **Maps** - one tabbed window with **Overview** (index/sensitivity layers), **Segmentation** (segment-stage output), and **Assets** (imported asset layers); linked zoom & pan, opacity, basemap selector, and PNG export
- **Compare study areas** - compare analysis groups side by side
- **Report engine** - create a Word report from the latest outputs

You can also:

- open `qgis/mesa.qgz` in QGIS for map production
- load `output/geoparquet/` into pandas or GeoPandas
- distribute `output/mbtiles/` or exported report files to collaborators

## Exporting reports

Use **Workflows -> Results -> Report engine** to generate a Word report.

- Output location: `output/reports/`
- Format: `.docx`
- Source data: the latest results from `output/geoparquet/` and `output/mbtiles/`

Typical report sections include:

- overview maps and index summaries
- line overview and per-line detail pages
- optional atlas pages when atlas tiles exist

## Store and restore data

Use the **Manage MESA data** tab in the launcher:

- **Store data** saves `input/`, `output/`, and `config.ini` into one MESA package
- **Restore data** replaces the current `input/`, `output/`, and `config.ini` with the selected package
- **Clear output** removes generated outputs while keeping inputs and configuration

Restore is destructive. Make sure no MESA windows are actively using the project folder before restoring.

## Troubleshooting (quick checks)

- If viewers or QGIS show no results, run **Process** with **Data processing** enabled at least once.
- If `Compare study areas` is empty, define study areas in **Analysis** and run **Analysis processing**.
- If data lives outside the MESA folder, set `MESA_BASE_DIR` before starting MESA (see [[Technical]]).
- For viewer issues or performance problems, see [[Troubleshooting]].

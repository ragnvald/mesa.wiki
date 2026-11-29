# MESA changelog — what's new

This page summarises the user-visible changes in each MESA release, newest first. The current release line is **MESA 5.8**; older release notes are kept underneath as the baseline so the page is self-contained.

---

## New in 5.8

MESA 5.8 adds a **Windows installer**, **two new ways of handing on the results** and a round of **security updates**. If you use an earlier version, upgrade.

*Platforms.* MESA 5.8.0 is out for Windows 11 and for macOS 15 or newer on Apple Silicon (macOS 27 recommended).

### A Windows installer

`MESA-5.8.0-setup.exe` is digitally signed and installs MESA for your own user account, without administrator rights, in `%LocalAppData%\Programs\MESA`, with a Start menu shortcut. A later installer replaces the program. Your data folder is not touched, neither by an upgrade nor by uninstalling. From 5.8.0 the installer is the only Windows download; there is no zip archive. See [[Installation]].

### Security

MESA 5.8.0 closes security weaknesses in earlier versions, in the map windows and in libraries MESA is built with. Text from project data is always shown as text, Python and the GIS and image libraries are newer, a web engine MESA did not use is no longer included, and pictures such as map tiles are read only as PNG or JPEG. Treat a data package received from others with the same care as any other file from outside.

### Results you can hand on

The stage **7. QGIS, ArcGIS and web map** writes, besides the QGIS project:

- **A 3D web map** in `output/distributable_map`. Double-click `view.html` and the sensitivity mosaic opens in a web browser, without MESA, QGIS or an internet connection. Share the whole folder. Titles and texts are edited in `data/settings.js`, which MESA keeps. A mosaic with more than 300 000 cells is left out.
- **An export for ArcGIS Pro** in `output/arcgis`: a file geodatabase with the results, a map file and two 3D scene files. This is a **first version**, written from Esri's published file specification and **not yet opened in ArcGIS**. [Tell us how it works](https://github.com/ragnvald/mesa/issues). Layers with more than two million cells are left out, and backups do not include the folder.
- The **3D views in the QGIS project** have matt lighting and columns three times as high.

### Line results differ slightly

A newer projection library computes the corridors around lines more accurately. In our test their areas came out 0.07 to 0.17 percent larger, and the number of segments changed a little. The new figures are the correct ones. Tables for areas and cells were the same as before. Run the **Lines** stage again for line results that match 5.8.

### Fixes and smaller changes

- **Compare study areas** stays open. In earlier versions the window could close as soon as it had opened.
- The map preview in the atlas editor shows OpenStreetMap again, in place of "Access blocked" tiles.
- **Exit** in Special focus asks about unsaved edits again. In 5.7.0 and 5.7.1 it closed without asking.
- Large windows, such as the report window, can no longer open outside every screen on computers with several screens.
- Columns in the QGIS 3D views keep their tops in QGIS 4.4.
- A data folder kept from an earlier version receives the settings newer versions have added to `config.ini`. Your own values are kept.
- The **license** is stated on the About tab, in `LICENSE.txt` in the program folder and in the user guide, and the license texts of the libraries MESA is built with come along in the `licenses` folder.
- The **About** tab has a **What's new** box with a short list of the changes.

### Upgrading

On Windows, run the installer. On a Mac, replace MESA in Applications with the new one. MESA asks whether to continue with your existing data: answer that you continue. Run **Process** with the QGIS stage ticked to get the web map, the ArcGIS export and the new 3D views.

---

## New in 5.7

MESA 5.7 is a release about **scale and safety**. Projects take far less disk and memory, map tiles render faster, and one data-loss bug that affected every earlier MESA 5 release is fixed. Around that, the interface was gone through window by window: MESA now asks before unsaved edits are lost, destructive actions are harder to trigger by accident, and the QGIS project, GeoNode publishing and the asset tools all gained functionality.

If you only read one section, read the first one.

*Platforms.* MESA 5.7 is available for Windows 11 and, from 5.7.1, for macOS on Apple Silicon.

### Important: generating H3 or QDGC could delete your mosaic

**If you added an H3 or QDGC level to a project with a large `basic_mosaic`, check that the mosaic is still there.** In every MESA 5 release up to and including 5.6 it could be deleted without any message, and any processing run afterwards silently excluded it.

What happened: generating a grid level read the whole geocode table into memory in order to add the new layer to it. On a large project that read could fail — one real project has 17.9 million mosaic faces, which is 23 GB once loaded — and a failed read was treated as *"there were no geocodes yet"*. The new grid was then written on its own, over everything else. The `basic_mosaic` entry stayed in the geocode list, so the project still looked complete; only the cells were gone.

How to check: open **Geocodes** and look at the object count next to `basic_mosaic`. A group listed with **0 objects** is one this bug emptied. Results computed while it was empty do not include the mosaic and should be re-processed once it is restored.

The fix has two parts. A geocode table that cannot be read now stops the operation with an error instead of being treated as absent, so the failure can no longer look like an empty project. And adding grid levels no longer loads the table at all — it streams through it, which removed the size limit that caused the failure in the first place: the merge that needed 23 GB now peaks at 0.5 GB and takes 15 seconds on a 19.4-million-cell table.

Small projects were never affected. The read only failed once the mosaic grew past what memory allowed, which is why this went unnoticed through several releases.

### Results: importance, sensitivity and susceptibility figures could be empty

In some projects the numbers for importance, sensitivity and susceptibility (the minimum and the maximum in each cell) were written empty, while the A to E classes beside them were filled. The **Importance (max)** layer in the map window was then blank, and the QGIS project and the GeoNode export lacked those figures. It happened in projects where the rows of a geocode were spread over several files, which depends on the size and shape of the project, and it has been possible since 5.0.

The A to E sensitivity classes, the OWA index and the counts were not affected.

**What to do:** run **Process** again in 5.7 with **Flatten** and **Tiles** ticked. To check a project first, open **Maps**, choose **Importance (max)** on the Overview tab, and see whether anything is drawn.

### 3D landscapes in the QGIS export, in two flavours

The generated `qgis/mesa_results.qgz` carries interactive 3D views, and every geocode layer now gets two of them:

- **Asset overlap** — column height follows the number of overlapping asset groups.
- **Sensitivity** — column height follows the A–E sensitivity code, A tallest, E short but still visible, coloured with the same palette as the 2D sensitivity map.

Columns used to be sized from the extent of the whole project, which meant every layer got the same height regardless of how big its cells are. On a fine grid that produced columns thirty times taller than the cell is wide — they read as pipes, and from any normal viewing angle you saw only their sides. Height is now proportioned to the cell, so a landscape looks like a landscape at every grid level.

`basic_mosaic` gets the same treatment, with one addition: its cells follow the assets they were cut from, so a project can contain a handful of enormous ones. In one project a single cell covers 186 km², a third of the mosaic, and at full height it formed a lid over everything else. Cells far larger than their layer's typical cell now render semi-transparent, keeping the detail underneath visible without dropping anything from the map.

### Projects are much smaller on disk, and one processing step is gone

The analysis table that Intersect produces holds one row for every combination of a grid cell and an asset that touches it. Each of those rows also carried a full copy of the cell's outline — so a cell overlapped by forty assets stored its outline forty times, and a single complicated mosaic cell could carry two megabytes of outline in every one of them.

Measured on real projects, those repeated outlines were between 72% and 83% of the whole table. One package had a 30.4 GB analysis table where the same outlines, stored once, take 2.15 GB.

Cell outlines are now stored once, in the geocode table where they always lived, and looked up when something needs them. A few other columns that repeated the same value on every row of a cell went with them. Running the same project through both versions produced the identical 65,541 rows with the identical values, in an analysis table **92.8% smaller**.

What this does *not* change is how long processing takes: the same comparison ran in 495 seconds against 505. The intersection work that dominates a run is untouched. What you gain is disk space, and the memory headroom that lets very large projects finish at all.

Two things follow that you will see:

- **The Backfill step is gone.** It existed only to copy each cell's area into every one of that cell's rows, which meant reading and rewriting the entire analysis table to add eight bytes per row. Area is a property of the cell, so it now stays with the cell. The processing stage list is numbered 1–9 without it.
- **Study areas work on large projects.** Analysing against a study-area polygon used to load the whole analysis table into memory first, which on a large project could not complete at all. It now reads only the cells the polygon actually touches.

If you have projects processed with an earlier version, they keep working — nothing needs converting. Re-running Process is what shrinks them.

### Faster map tiles, and overview tiles now show the highest value

Tile rendering was rebuilt around how the work actually scales. On a real project the tile stage went from 63.3 to 37.3 seconds, and the drawing core itself — the part that grows with the number of cells — is 3.1× faster. On large projects the difference is larger still, and more importantly the memory ceiling that made very large mosaics fail to render is gone: the cell outlines are now shared between the worker processes instead of copied into each one.

There is one visible change, and it is worth knowing about. On a zoomed-out tile a single pixel can cover hundreds of cells. Until now, whichever cell happened to be drawn last won that pixel — an arbitrary outcome that could differ between two runs of the same data. **The highest value now wins.**

For the sensitivity and importance maps that is the precautionary reading, and it matches what those layers already mean: they show a maximum. For the two count layers — overlapping assets and asset groups — it means an overview pixel shows *the busiest cell underneath it*, not a typical one. Zooming in always resolves it to the real per-cell values.

Tiles now record which rule was used, so a viewer can say so rather than leave you to assume.

### Classification is now something you ask for

Classification joined every Process run as soon as a geocode layer had been configured, and it is by
some distance the most expensive thing MESA does: it fits a Gaussian Mixture for every number of
classes in the search range and picks the best, over every cell in the chosen layer, and it does
that again on every run. A range of 2–15 means fourteen fits. On a large `basic_mosaic` that is the
difference between a processing run you can wait for and one you leave overnight.

**Configure → Classification** now opens with a tick box, off by default: *Run Classification as
part of Process*. Alongside it is a short note on what the stage costs, so the choice is an informed
one rather than a guess. The settings below it grey out while it is off — a configuration you made
earlier is still visible and still saved, it simply is not used.

With it off, Process skips Classification in both modes: in normal mode the stage does not run, and
in advanced mode its checkbox is greyed out with the reason shown when you hover it. Nothing else in
the pipeline depends on it, so everything else finishes as before. Running the classification tool
directly is unaffected — the tick box governs whether the stage joins a Process run, not whether you
are allowed to run one.

If you use Classification regularly, tick it once and it stays ticked.

### The classification popup names the asset groups

Clicking a cell on the **Classifications** map showed its type, certainty, overlap count and the top
importance × susceptibility bins — everything about *how* sensitive the type is, and nothing about
*what it is made of*. The popup now also lists the type's main asset groups, the same text the
Classifications table shows in its "Top asset groups" column, for example *Minor road corridor
(30 m buffer), Shrubland, Grassland*.

Both views of the map do this: the vector view on smaller layers and the raster view used for large
ones.

### Grid levels are named with two digits

Generated grids are now named with a two-digit level: **`H3_R07`** instead of `H3_R7`, and
**`QDGC_L06`** instead of `QDGC_L6`. Levels 10 and above keep their names (`H3_R10`, `QDGC_L11`).

The reason is order. Lists of geocode groups — among them the report's map selection and the maps —
sorted the names as text, so `H3_R10` came before `H3_R7` and the finest grid appeared first. With two digits, alphabetical order is level order: `H3_R07`, `H3_R08`,
`H3_R09`, `H3_R10`.

The same ordering decided which grid MESA falls back to when a project has no `basic_mosaic`. That
fallback is meant to be the coarsest H3 grid, but with `H3_R10` sorted first it picked the finest —
the one with the most cells and the slowest to work with. It now picks the coarsest, as intended.

**Existing projects are renamed automatically.** The first time MESA 5.7 starts on a project, and
whenever you restore a package made by an older MESA, it renames the grids everywhere they are
stored: the geocode and result tables, the map tile files, and grid names in `config.ini` settings
such as `segment_geocode_layer`. It takes well under a second on an ordinary project, and you do
not need to run Process again. Only the *name* of the grid changes — the H3 cell indexes and QDGC
cell codes inside it are exactly as before.

If you refer to grid names outside MESA — in your own scripts, QGIS styles or notes — update them to
the two-digit form.

### The QGIS project is its own processing stage

`qgis/mesa_results.qgz` used to be produced only as a by-product of the Tiles stage. If you skipped Tiles, or it could not run, you got no QGIS project even though the results it is built from were ready.

It is now **stage 7, QGIS project**, with its own checkbox in Advanced mode. It needs only the flattened results (`tbl_flat`), so it can be run or re-run on its own. In Normal mode it runs whenever those results exist or are being produced in the same run. The stage list is: **1 Prep · 2 Intersect · 3 Flatten · 4 Segment · 5 Classification · 6 Tiles · 7 QGIS project · 8 Lines · 9 Analysis**.

<!-- ui_processing_pipeline_run_advanced.png — Process runner in Advanced mode, showing the
     nine numbered stages including "7. QGIS project". -->
<a href="images/ui_processing_pipeline_run_advanced.png"><img src="images/ui_processing_pipeline_run_advanced.png" style="max-height:340px; width:auto;"></a>

### MESA asks before your edits are lost

Until now, no MESA window kept track of whether you had changed something without saving it. Closing a window, pressing Reload, or in the Atlas editor simply moving to the next page, discarded what you had typed without a word.

Every window with editable fields now notices unsaved changes and asks **Save / Discard / Cancel** before they would be lost. Cancel is the default, so pressing Enter never throws work away.

<!-- ui_unsaved_changes_dialog.png — the Save / Discard / Cancel prompt. -->
<a href="images/ui_unsaved_changes_dialog.png"><img src="images/ui_unsaved_changes_dialog.png" style="max-height:200px; width:auto;"></a>

Where you will meet it:

- **Assets, Geocodes and Atlas editors** — on close and on Reload. In the Atlas editor also on Previous / Next, where edits used to disappear.
- **Before a job that rewrites what you are editing** — an asset import, building the mosaic, generating H3 or QDGC, importing geocodes, or deleting a group. Asking afterwards would be too late.
- **Classification setup** and the main window's **Config**, **Welcome** and **AI connection** sections — on close. The main window asks once and names the sections that have changes.
- **Parameters** — see below.

Two related problems were found while doing this, and both are fixed:

- **Parameters could overwrite work done in Assets.** The Parameters window saved the whole asset-group table every time it closed, from the copy it loaded when it opened. A title, purpose or style you had saved in the Assets window in the meantime was silently replaced with the old value. Parameters now saves only the importance and susceptibility values, into the table as it is on disk at that moment. It also no longer saves by itself on close: like every other window it asks, and only when something has changed.
- **Tune processing could be undone by "Save all".** After you committed a tuning, the Config tab kept showing the old values, so pressing **Save all** there wrote them back. The Config tab now shows the tuned values immediately.

### Lines and study areas are edited the same way

The two tabs of the **Special focus** window — Lines and Analysis — followed different logics. Lines kept your changes until you saved; Analysis wrote every change straight away, with no way back. Adding something was easy to get wrong in both: the hint said *Enter* finished a line but it did not, a polygon drawn with the map's own drawing icon simply disappeared, and "area" meant both the group and a polygon in it.

Both tabs now work the same way:

- **Save and Discard on both.** Nothing is written until you click **Save**, and **Discard** takes you back to what was last saved — so a deletion or a wrongly drawn shape can be undone. Closing the window with unsaved changes asks first.
- **The same layout:** a toolbar, a list of items with **New**, **Edit shape** and **Delete**, the form for the selected item, and the map. Everything stays visible on the map; the selected item is highlighted.
- **Adding works as the screen says.** *Enter* or a double-click finishes a line or polygon, a banner on the map explains it while you draw, and the map icon and the button do the same thing.
- **One word for one thing.** The second tab is called **Study areas**. A *study area* is the named group; its *polygons* are listed under it.

If you are used to the Analysis tab saving by itself: it no longer does. Click **Save**.

Three things that affected the figures were fixed at the same time:

- **A study area you had only drawn a polygon for could be invisible to Process and the report.** One of its two tables was not written until you renamed or added a group. Save now always writes both.
- **Deleted polygons stayed in the totals.** Results for a deleted polygon or study area were never removed. They are now removed when you save.
- **Nothing told you the figures were older than the shapes.** The report shows the polygons as they are now, but the sensitivity figures from the last Analysis run. If a study area was edited after that run, the tab, the report and *Compare study areas* now say so.

On the Lines tab, **Import** no longer overwrites your lines the moment you click it — it is a change like any other until you save — and a line without a segment length or width gets the defaults instead of being silently left out of processing.

### Buttons: one place for Exit, and harder to do damage by accident

- **Exit is top-right in every window.** It sat at the bottom in several of them, in different places.
- **Destructive buttons look destructive** — Restore data, Delete token, Delete current atlas and Delete selected on the GeoNode server are marked in the same muted red as the other delete actions.
- **Enter no longer confirms a deletion.** In the confirmation for Clear output, Restore, Move workspace and deleting geocode groups, the safe answer is now the default one.
- **Three actions that acted at once now ask first:** deleting the AI token, **Cancel** in the Process runner (it discards the run so far), and **Load from Excel** in Parameters (it replaces the current values and saves them straight away).
- **A running job cannot be started twice.** The buttons that start a mosaic build, a grid generation, a geocode or atlas import are locked while the job runs and come back when it finishes. A double-click used to start two jobs writing the same files.
- **The main action stands out.** Each window has one highlighted button for what the window is for — Process, Create report, Save. A button that cannot be used now looks greyed out; some looked clickable when they were not.

### Publish to GeoNode: maps, styles, segmentation and dashboards

Publishing to a GeoNode server now produces something that looks like the MESA Maps window rather than a set of grey layers.

- **One map per geocode group**, with Sensitivity, OWA index, Importance, number of asset groups and number of asset objects as switchable layers. Each group is uploaded once; the layers are styles on the same dataset, coloured as in MESA.
- **Assets are published in the MESA map's colours**, one legend entry per asset group.
- **Segmentation levels can be published**, styled by signature and, where clustering exists, by cluster.
- **Dashboards** *(new)*: with *Create a GeoNode dashboard per geocode group and segmentation level* ticked — it is by default — MESA builds a dashboard for each one: a map, key figures and charts such as area per sensitivity class, which follow the map as you zoom and pan.
- **Your own titles.** Each dataset, map and dashboard has a title field, pre-filled with a default, so what GeoNode shows reads as your project.
- **Manage server** *(new tab)*: list the datasets, maps and dashboards on the server, filter them, and delete what is no longer needed — including a quick selection of everything MESA published.

<!-- ui_geonode_manage_server.png — Publish to GeoNode window on the Manage server tab. -->
<a href="images/ui_geonode_manage_server.png"><img src="images/ui_geonode_manage_server.png" style="max-height:340px; width:auto;"></a>

<!-- geonode_dashboard_example.png — a published MESA dashboard in GeoNode (map, counters,
     A–E area chart). Browser screenshot; cannot be produced by the capture tool. -->
<a href="images/geonode_dashboard_example.png"><img src="images/geonode_dashboard_example.png" style="max-height:340px; width:auto;"></a>

### Assets: upload files and delete a group from inside MESA

- **Upload assets** picks `.gpkg`, `.shp` or `.parquet` files anywhere on disk, copies them into the asset folder and offers to import them straight away. A shapefile brings its companion files with it, and MESA tells you before anything already in the folder is overwritten. The existing button is now called **Import assets from folder**, so the two routes are easy to tell apart.
- **Delete asset** on the Edit tab removes one asset group and its objects from the project. The source file is left where it is — importing the folder again brings the group back — and the confirmation says so. Results already computed still refer to the group until you run Process again.
- **Delete all data** on the Manage data tab empties both the results and the four source folders, for starting a project over. Your settings (`config.ini` and `input/settings.xlsx`) are kept.

### The program folder is only the program, and the first start asks

*Windows.* The folder you unzip now holds only `mesa.exe`, its tools and a `READ ME FIRST.txt`. The `input`, `output` and `config.ini` that used to lie beside `mesa.exe` are gone from there: since 5.6 nothing put in them was read, but they looked like the place to put data.

- **The first start asks where your data goes**, before anything is written. MESA proposes `Documents\MESA`. If your Documents are synchronised by OneDrive or a similar service it proposes a folder outside the synchronised area and says why: a project is often several gigabytes of files that change while MESA runs. You can choose another folder, and a folder that already holds other files gets a `MESA` subfolder.
- **Data from another version.** If the data folder was last used with another MESA version, MESA asks whether to continue with that data or to start with an empty project. Starting empty renames the old folder (its name, the version and the date) and keeps it. Nothing is deleted.
- **The data folder is always in view.** It is shown at the bottom of the main window with an **Open folder** button, and with a note when it lies in a synchronised folder. Moving it is still done under **Config**.

*macOS.* The application bundle has always held only the program. The first-start question, the question about data from another version and the data folder line come with the macOS build of 5.7; on a Mac the proposed folder is `~/Documents/MESA`.

### The Word report: wider maps, colour keys, and a progress line you can trust

- **Maps** are wider and have a margin around the data, so they fill the page instead of standing as narrow strips. Study-area maps, which came out a few centimetres wide, now fill the panel.
- **Page flow.** A heading, its introduction, the map, the credit line and the legend stay together on one page. Table rows no longer split across pages. Blank and nearly empty pages are gone; a test report went from 60 pages to 50.
- **Colour keys** under the four "Other maps" and under every atlas tile.
- **Geocode groups** are listed with the average and the total area of their cells.
- **Classification** lists the sensitivity types in a table, and draws each type as a grid of importance against susceptibility with the share in each square, together with an explanation of how to read it.
- **Progress.** A status line under the bar says which map is being drawn, how many background tiles are being downloaded and roughly how much time is left. The bar follows the work that is actually done instead of fixed percentages, so it no longer sits still for most of a long run.
- **Background maps download about five times faster.** A first report of a project still needs a network connection, but takes minutes where it could take an hour.
- **Example lines stay out.** When a project has no lines, Process draws three example lines. They are no longer shown in the report. Reshape one under **Special focus → Lines** and it counts as your own.
- Area figures read `4,182 km²` instead of `4181.8031 km²`.

### Reports: one window, and a clear message when a report is already running

Starting a second report while the first was still being written could produce a Word file that would not open. MESA now allows one report run at a time. If you press **Create report** while one is running, a message tells you so and when the running one started. Opening the report window a second time brings the existing window forward instead of opening another.

### Maps: "Link zoom & pan" holds the view again

**Link zoom & pan** had stopped keeping the same area in view when you switched between the map tabs; it does so again. Switching layer on the Overview tab also no longer resets the zoom — the view only re-frames when you choose a different geocode group.

### Smaller fixes

- **Windows opened from the workflow buttons come up in front.** They could open behind the main window.
- **Tabs look like tabs.** The tabs in the map window and in Special focus are drawn like the tabs in the other windows, not as buttons.
- **Lines: no ghost lines.** A reshaped or deleted line could stay on the map as a fainter copy, also after Save. While there is something unsaved, the Save button is highlighted and reads **Save changes**.
- **Tiles in a synchronised folder.** With the project inside OneDrive, the tile stage could stop with "Invalid argument". Its temporary file is now written outside the synchronised folder.
- **The Process bar does not jump.** After a cancelled or failed run, the next run's bar and percentage went up and down at the start.
- **After Delete all data**, the message says what was kept and where to go next, with a button for each way. The notes in the source folders (`readme.txt`) are no longer deleted with the data.
- **After Restore**, MESA lists what a project with input data only needs before Process: import the assets, load the parameters, build the mosaic.
- **The legend in the progress map is visible again.** It was drawn underneath the map tiles.
- **The Status tab counts the lines you have now**, not the ones from the last import.
- **The progress map shows what is actually computed.** Areas turn light green when intersected and dark green when their results are written. It used to colour areas by count rather than by which ones had finished, and turned everything green before the sensitivity values existed.
- **Projects with an incomplete geocode file open normally.** A geocode table written by an early 5.7 development build could stop processing with an error about a missing coordinate system, and hide the Classification rasters. MESA now reads such files correctly; nothing needs regenerating.
- **Saving in the Assets editor no longer breaks atlas generation.** Each save had stripped the spatial metadata from the asset-group table, after which creating an atlas failed.
- **macOS** (in the macOS build of 5.7): the Tiles and Classification stages run in the packaged app. In 5.6.0 they failed with "Missing helper" while the data stages ran.

---

## New in 5.6

MESA 5.6 is a **housekeeping and correctness** release. Where your data lives is now separate from where the program lives, several values that were quietly wrong are fixed, and the words the interface uses for storing a project have settled.

### Your data lives in your Documents folder

A packaged MESA now keeps everything it writes under **`<Documents>\MESA`** (on macOS `~/Documents/MESA`): `input/`, `output/`, `config.ini`, `log.txt` and `qgis/`. The program folder holds only the application.

This matters in practice: put your source files under `<Documents>\MESA\input\...`, and look for results there. Upgrading MESA no longer risks your project, because the two are in different places — and MESA can be installed somewhere the operating system does not let programs write to, which the earlier layout ruled out.

Running from source is unchanged: the repository folder is the workspace.

The program folder also ships **no project data**. `input/` and `output/` contain the folder tree and short `readme.txt` notes, nothing else. Load a MESA package under **Manage data → Restore data**, or import your own files.

### Opening a package made by an older MESA

Restoring a package that records an earlier version no longer guesses. MESA asks:

- **Re-import from inputs** (recommended) — restores the source data, skips the stored results, marks the project current. You run Process afterwards, so the numbers reflect this version's fixes.
- **Upgrade in place** — keeps the stored results and marks them current. Fast, but those values were computed by the older version and predate any corrections since.

A package holding inputs only takes the re-import path automatically; there is nothing to keep.

### Storing data: one word for one thing

The interface used three words for the same ZIP — backup, archive, package. It now uses one. A **MESA package** is a single ZIP holding exactly one project; you **Store** and **Restore** it. **Manage data → Store data** replaces *Create backup*, and the options dialog is simply **Options**. New packages are named `mesa_package_<timestamp>.zip`.

### Choose which grid levels to generate

**Geocodes → Suggest H3** and **Suggest QDGC** used to list the matching levels and then build all of them — and a wide size range matches many levels, so 50 m to 50 km meant seven grids whether you wanted them or not. Each matching level is now its own checkbox, all ticked; untick what you do not need and **Generate** builds the rest.

### The map popup names the assets

Clicking a cell in **Maps → Overview** gave the number of asset groups and objects but not which ones. The popup now lists them by name under *Asset details*, so identifying what a cell actually contains no longer means leaving the map.

### Corrections to published values

Two numbers written into `tbl_flat` were wrong in every project, and both are fixed. **Re-run Process to pick up the corrected values** — existing outputs are not rewritten retroactively.

- **Importance and susceptibility categories.** The A–E letters for these two columns were the letter **E** in every row of every project. The A–E bands in `config.ini` describe *sensitivity*, which runs 1–25 as importance × susceptibility; those same bands were being applied to the 1–5 factors, so every value fell inside E's range. They now use bands derived from the project's own valid input scale, so 5 → A and 1 → E. The QGIS Importance layer, which is keyed on this column, had been rendering one class for everything.
- **The OWA index on unassessed data.** The index is built from a histogram of sensitivity scores, and scores were clipped into the 1–25 range before counting — so a `0`, which is what an asset group carries before anyone has valued it, became a real lowest-bin observation. On a project where nothing had been assessed, the index still produced a plausible 17–100 spread, ranking cells by how many assets overlapped them while presenting it as sensitivity. Unassessed values are now excluded, and such a project yields an index of 0, which is what "nothing to rank" should look like.

### Parameters from Excel match on layer name

**Parameters → Load from Excel** matched rows on the `id` column. An id is only meaningful inside the project that generated it, so a sheet that had been sorted, reused, or exported from elsewhere silently applied each layer's values to a different layer. Matching is now on `name_original`, the layer's own name, with `id` kept only as a fallback for older sheets that carry no name. Rows that match nothing are reported in both directions instead of passing quietly, and values outside the valid scale are refused rather than rounded into range. Groups that have not been assessed export as blank cells rather than `0`.

### MESA on macOS

MESA 5.6.0 is the first release with a macOS build: an application for Apple Silicon (arm64), signed with a Developer ID and notarised by Apple, delivered as a `.dmg` beside the Windows build. Open the disk image and drag MESA to Applications. It keeps its data in `~/Documents/MESA`.

In 5.6.0 on macOS the Tiles and Classification stages stop with "Missing helper"; the data stages, the maps and the report work. This is fixed for the macOS build of 5.7.

---

## New in 5.5

MESA 5.5 is a **performance, platform and integration** release. The classification engine that arrived in 5.2 is now woven into the rest of the tool; the core of processing is measurably faster; and the whole stack moves to Python 3.14.

### Classification is now part of the pipeline

In 5.2 the **Classification** tool was something you ran by hand after processing, and its results stayed in that one window. In 5.5 it is a first-class part of the workflow:

- **It runs inside Process.** Classification is now a stage in the processing runner (after Segment, before Tiles), so a normal run produces it — no separate manual pass. Its setup lives under **Configure → Classification**.
- **It spans several geocode layers.** One run can classify a single layer, a chosen list, or **all** generated geocode layers (`basic_mosaic`, H3/QDGC levels, uploaded admin layers) under one shared run. Each layer is a separate result you can pick in the Maps window.
- **It exports to QGIS.** The shipped `qgis/mesa.qgz` now carries the classification result as both a **raster** and a **vector** layer, with a stable `*_segmv_latest` alias so QGIS always tracks the newest run. See [[QGIS]].
- **It reads on the map and in the report.** The **Classifications** map tab shows Types and Certainty with hover-identify, no-data drawn grey; the Word report has a selectable classification section with per-type area charts and, optionally, plain-language descriptions.

> **Grid-layer area note.** For H3/QDGC layers the area shown is the grid-*cell* area, which generalises the true asset footprint; the Maps stats panel flags this. `basic_mosaic` and uploaded polygon layers report exact area. See [[Segmentation-and-clustering]].

### A configurable AI connection

A new **AI connection** panel (Config tab) lets you point MESA at an AI backend — an **OpenAI** token or a local **Ollama** endpoint (provider, masked token, URL/model). The token is stored in `secrets/ai_connection.parquet`; it survives **Clear generated data** and stays out of the default backup set (a backup can opt to include it). This one connection powers three optional features, each with a deterministic fallback when no AI is configured:

- plain-language **descriptions** of classification types,
- interpretive **prose** in the Word report,
- **title-aware map colours** (colours derived from a layer's title rather than a fixed index).

AI is **off by default**; nothing leaves your machine unless you configure and enable it.

### Faster processing — intersect ~3× on a large project

**Intersect** is the core of processing, and it no longer ships the full asset layer to every worker — the parent sends each worker only the assets its chunk needs. On a full pipeline run over a 3.5-million-asset project this cut per-worker memory roughly **21×** (5.76 GB → ~0.27 GB), which let the run use far more workers and brought intersect wall-clock from **9.6 hours down to 3.02 hours (~3×)**. The output is identical to before, down to the row — the change is purely how the work is fed to the workers.

### basic_mosaic — graceful limits instead of out-of-memory crashes

Building `basic_mosaic` over a very large asset set is memory-heavy. A new **pre-flight memory gate** estimates the peak and, if it would not fit, **skips the mosaic with a clear message** instead of crashing the run partway through. It scales with the host — high-RAM machines are never held back. Rough ceilings: ~1.3M assets on 16 GB, ~3M on 32 GB, ~6M on 64 GB, ~11M on 128 GB; beyond that, use H3 or QDGC grids for the largest areas. See [[Advanced]] and [[Troubleshooting]].

### Loading data is no longer just "restore backup"

**Manage data → Restore data** (renamed from *Restore backup*) loads any MESA project ZIP — one of your own backups, a **demo-data package**, or a project shared by a colleague. Demo-data packages now carry a short description of themselves (data sources, the credits they require, and how the sample is built); after you load one, the completion dialog offers an **Open description** button. An ordinary project has no such file, so nothing extra appears for a normal restore.

### Fixes that prevented data loss

5.5 closes several ways a project could quietly lose work:

- Importing geocodes could silently delete every *other* geocode group; imports now merge, and import is a separate tab from manage so delete no longer sits beside it.
- Restoring data deleted `config.ini` even when the loaded ZIP had none to put back, leaving MESA unable to start.
- A lines- or analysis-only run wiped every map tile.
- Two "Process all" windows could run against one project at once, racing their outputs.
- `basic_mosaic` could appear to hang indefinitely on some hosts.

Plus fixes to settings that were silently ignored (an inline `#` comment made some values unparseable), a report section that was always skipped, and map ramps dominated by a single outlier cell.

### Python 3.11 → 3.14

MESA now runs on **Python 3.14** on both Windows and macOS, with a refreshed, security-current scientific stack (numpy 2, pandas 3, shapely 2.1, pyogrio, PySide6, scikit-learn). This is invisible in day-to-day use; it matters if you run from source or maintain your own environment. See [[Technical]].

---

## New in 5.2

### Unified "Maps" window

The **Results** step now has a single **Maps** button (was two: *Asset map* and *Results map*). It opens one window with four tabs:

- **Overview** — the index / sensitivity MBTiles layers over a basemap, with a small area bar chart, as the old *Results map* had.
- **Segmentation** — the signature zones produced by the Segment stage (see below). The tab is empty until a project has a segmentation partition.
- **Classifications** — the *types* of sensitivity pattern produced by the new Classification tool (see below). Pick a run, then colour by **Types** or **Certainty**. Small geocode layers draw as clickable vectors; large ones (e.g. `basic_mosaic`, millions of cells) draw as a **raster** generated by the Tiles stage — previously these could not be shown at all. Empty until a Classification run exists.
- **Assets** — the imported asset layers. Layers load **lazily** (none selected at first) so the window opens quickly even on asset-heavy projects; AI cartography assigns sensible colours when you turn a group on.

Shared controls live in the window header and a floating panel:

- **Link zoom & pan** keeps all four map tabs framed on the same area as you navigate.
- An **opacity** slider, a **basemap** selector, and **floating layer controls** apply to the active tab.
- **Export PNG** saves the current map view to an image.

Behind the scenes this is one pywebview app backed by a loopback tile server, shipped as a single `combined_map` helper in place of the two old viewers. The old `map_overview` / `asset_map_view` viewers and their two launcher buttons are gone.

### Segmentation (new "Segment" processing stage)

The data pipeline gains a fifth sub-stage, **Segment**, which builds `tbl_segmentation` from `tbl_stacked`. It runs **on by default** when data is available and produces one deterministic view per geocode layer:

- **Signatures** — a typology: each polygon is labelled by the *set* of MESA sensitivity codes (A–E) its overlapping assets carry, e.g. `B+C+D+E`. No tuning, fully reproducible, and cheap. This is the only Segment mode.

Algorithmic clustering was a second Segment method in early 5.2 development; it has been **retired and replaced by the Classification tool** (next section), which clusters on information the A–E codes discard. (The Maps Segmentation tab keeps a legacy **Clusters** option that only appears for older projects still holding cluster results.)

A geocode-group multi-select on the runner controls which layers are segmented (default `basic_mosaic`). Outputs are slim, geometry-free tables (`tbl_segmentation/<layer>.parquet` + a tiny `tbl_segmentation_profiles.parquet`), joined to geocode geometry only at render time. When a segmentation partition exists, the tile generator also renders `<group>_seg_signatures.mbtiles`, which the Maps **Segmentation** tab shows.

### Classification (new tool — sensitivity-pattern types)

A new **Classification** tool (Configure → **Classification**; results on the Maps **Classifications** tab) groups geocode cells into **types** of sensitivity pattern. Where the A–E code is the *product* importance × susceptibility — so an (importance 5, susceptibility 1) cell and an (importance 1, susceptibility 5) cell get the same code — Classification builds each cell's joint **(importance, susceptibility) histogram** and clusters on its *shape*, so importance-driven and susceptibility-driven places separate even when their sensitivity class is identical.

- The number of types is chosen **automatically** by BIC over a configurable range, fitting a Gaussian Mixture; no need to guess a cluster count.
- A per-cell **certainty** (`p_max`) is kept and shown on the **Certainty** map. The mixture is near-deterministic, so p_max saturates close to 1.0 almost everywhere; the ramp is therefore **contrast-stretched to 0.95–1.0**, highlighting only the *marginal* differences at the very top of the confidence range (mostly cells sitting between types). Cells with no data (no asset overlap) are shown in grey.
- Results are validated against the deterministic signatures (ARI / NMI) and written as `tbl_seg_mv` / `tbl_seg_mv_profile`, with optional AI-generated plain-language type descriptions (off by default).
- Runs are reproducible (fixed seed + `run_id`) and the report engine renders each type's mean **fingerprint** heatmap.

The full mathematics is in [[Segmentation-and-clustering]].

The Maps **Segmentation** tab also shows a **Zones** summary table (bottom-right). Its columns — Zone, Area km², Cells, Sens, Assets — are **sortable**: click a header to sort, click again to reverse, with an up/down arrow on the active column. Numeric columns sort largest-first when selected; the colour legend follows the table sort, so the legend and the table always read in the same order.

### Report engine: segmentation and per-method tables

The Word report engine picks up the segmentation outputs:

- Per-method sub-tables with a **Total area km²** column, sorted by area.
- Report-time multi-selects for the geocode groups and segmentation levels to include.
- Platform-aware "open output folder" after a report is generated.

### Removed: Importance index and Sensitivity index

The two normalised 0–100 indices *Importance index* (`index_importance`) and *Sensitivity index* (`index_sensitivity`) have been removed — they confused more than they informed (the within-geocode-group rescaling made values look absolute when they were only relative). With them go the Parameters **Index weights** tab and the `index_importance_weights` / `index_sensitivity_weights` config keys. What remains: the raw per-cell **Sensitivity** (A–E worst-case) and **Importance (max)** layers for absolute readings, and the **OWA index** for precautionary ranking. See [[Indexes]].

### Processing-runner stages renumbered

With Segment added, the runner's stage list is now eight numbered stages: **1 Prep · 2 Intersect · 3 Flatten · 4 Backfill · 5 Segment · 6 Tiles · 7 Lines · 8 Analysis**. The flatten pre-flight swap check was also made dataset-aware, so it no longer falsely aborts on stale swap residue when there is ample free RAM.

---

## New in 5.1

### Soft memory throttle (in addition to the existing hard panic)

The per-pool memory watchdog now has **two tiers**:

- **Soft throttle.** When RAM use crosses the soft threshold for `mem_soft_throttle_grace_secs` seconds, the active pool is asked to drain and is restarted with **half the workers**. The run continues with reduced parallelism. This catches the common case where `auto_tune` picked too many workers for an unusually large dataset.
- **Hard panic.** Unchanged in spirit — if pressure keeps building past `mem_panic_percent` for `mem_panic_grace_secs`, the pool is terminated and the run aborts cleanly. This is the last line of defence before swap-death.

Defaults are `mem_soft_throttle_percent = 65` / `mem_soft_throttle_grace_secs = 5` and `mem_panic_percent = 85` / `mem_panic_grace_secs = 10`. Set `mem_soft_throttle_percent = 0` to disable the soft tier. Soft throttle is wired into flatten (both large and small phases) and backfill; intersect reads the threshold but only acts on the hard tier.

### Cancel actually fires mid-stage

The **Cancel** button on the processing runner now interrupts a running stage rather than waiting for the stage to finish.

- A daemon watchdog polls the cancel flag every 500 ms and terminates the subprocess on flip (with a 2 s grace before `kill`).
- Inter-stage gates raise `ProcessingCancelled` between every stage, so follow-on stages do not start after a cancel.
- The terminal state is now a distinct **RUN CANCELLED** marker line and progress reset, instead of "Cancelling…" sitting forever.
- Misleading "ERROR" lines that used to appear for the cancel propagation are gone.

### Single-instance pipeline lock

Each project now holds an exclusive `output/.pipeline.lock` (PID + timestamp) for the duration of a processing run. Trying to start a second run on the same project while the first is active produces a clear "another run is already in progress" message instead of two pipelines silently interleaving in `log.txt` (which previously made it look as if tile activity continued past `ALL SELECTED PROCESSING COMPLETED`). Stale locks left by a hard crash are reclaimed automatically. The lock is per-project, so different MESA projects can still run in parallel on the same host.

### Self-calibrating progress weights

The progress-bar allocation between Data / Tiles / Lines / Analysis is now learned from `output/geoparquet/tbl_stage_runtime.parquet` — the moving mean of the last five clean completions per stage. Cancelled and errored runs are filtered out. On real datasets, Tiles is typically the heaviest stage; the previous static weights misranked it as the lightest. First-run defaults are still reasonable; the bar self-corrects after a couple of completed runs.

### ZSTD-3 GeoParquet writes

All processing-pipeline `to_parquet` sites now write `compression="zstd", compression_level=3` instead of the previous SNAPPY default. On large `tbl_stacked` partitions the on-disk size drops by roughly 2× (smaller savings on small partitions). The read path is unchanged — `pyarrow` decodes both formats transparently — so a partially-mixed dataset during the transition reads fine. Existing partitions stay SNAPPY until the next `prep+intersect` rewrites them.

### Threaded backup with a proper progress dialog

**Manage data → Create backup / Restore backup** now run the zip on a daemon worker thread instead of the GUI thread. The previous behaviour blocked the launcher (and froze Explorer / Finder previews of the growing zip). The new archive progress dialog:

- Shows per-file progress as the archive grows.
- Disables its close button during the zip so the operator cannot dismiss the dialog mid-archive.
- Flips its button from "Exporting…" / "Importing…" to a primary-styled "OK" when the work finishes; only then can the dialog be closed.

A backup **options** dialog now lets you choose:

- **Include MBTiles** (on by default). Turn off if you only need a parameter-and-input archive and have lots of regenerated tiles you do not want to copy.
- **DEFLATE** (the default — compatible with Windows Explorer Extract) or **LZMA** (~30–40 % smaller archives; Windows Explorer cannot open these, but 7-Zip and most other tools can — a hint in the dialog warns you).

### Tiles cleanup when unchecked

When you uncheck **Tiles** in the runner and re-run, the existing `.mbtiles` are deleted at run start so they cannot silently misalign with the new processing results. A warning label on the unchecked checkbox surfaces the deletion so it is not a surprise.

### Asset-import provenance

Asset import now records `last_parameter_import_path`, `last_parameter_import_utc`, and `last_parameter_import_groups` to the per-project `output/geoparquet/tbl_project_info.parquet`. The Edit-assets view in the **Assets** helper shows the provenance line above the form (`Imported from: <path> · <utc> · N layer(s)`), so when editing parameter rows you can tell which `input/asset/` folder they came from after multiple re-imports.

### Welcome tab

A new **Welcome** tab opens as the launcher's first screen. It explains in two sentences what MESA does, that all processing is local, and provides a `Project name` and `About this project` form that writes to `tbl_project_info.parquet`. Once saved, a `Continue to Workflows →` button moves you on. Field values survive across sessions and are merged with the asset-import provenance row rather than clobbering it.

### Credits dialog (About tab)

The **About** tab's **Resources** panel now has a **Credits…** button that opens a modal dialog listing the open-source libraries MESA leans on most directly — for spatial data handling, interactive maps, reports, and the desktop UI. The dialog is a scrollable three-column table (Library / Purpose in MESA / License) with an acknowledgement paragraph at the top.

### Your system: corrected GPU RAM and live MESA version

Two small fixes to the **Your system** panel on About:

- **GPU RAM** now reads the dedicated VRAM from the GPU class registry (`HardwareInformation.qwMemorySize`, a 64-bit value) instead of `Win32_VideoController.AdapterRAM` (a 32-bit field capped near 4 GB). On cards with ≥ 4 GB VRAM this means a single correct figure instead of a truncated or doubled-up value. Microsoft Basic Display Adapter / remote-render adapters are filtered out.
- **MESA version** always reflects the running config, not whatever was recorded the first time the snapshot was written.

### Refreshed dependency baseline

5.1 ships with security-patched versions of three transitive dependencies (Mako 1.3.12, urllib3 2.7.0, idna 3.11), all patch/minor bumps with no API changes.

---

## 5.0 baseline (carried forward in 5.1)

The 5.0 changes below are still in effect in 5.1; this section is preserved so the page is self-contained.

### Substantially faster processing

Pipeline work cuts avoidable temp-I/O, re-plans chunks more carefully, and tightens the flatten path. On larger projects this materially shortens processing time and reduces the feeling that runs are "stuck" in I/O-heavy phases. Exact improvement depends on dataset size, geometry complexity, disk speed, and hardware.

### Far fewer crashes on long runs

A 140+ GB peak-RSS swap stall on a 64 GB host showed where the previous memory budgets were too optimistic. The 5.0 work added several protection layers, all still present:

- **Runtime auto-tuning of worker counts.** An `auto_tune` step at the start of every run derives values for performance-sensitive worker keys (`max_workers`, `flatten_max_workers`, `flatten_small_max_workers`, `flatten_huge_partition_mb`, `tiles_max_workers`, `backfill_max_workers`) from the live host fingerprint and the project's data fingerprint. Any non-zero value in `config.ini` is honoured exactly as set and logged as `user-set; auto-tune skipped`.
- **Platform-aware memory budgets.** Apple Silicon hosts use a tighter budget because unified memory is shared with the GPU; Windows / Linux / Intel Mac hosts use a wider budget.
- **Pre-flight RAM/swap check** before the flatten stage. If host RAM use is already high, or if there is large swap residue from a previous run, the stage aborts cleanly with a clear message instead of entering swap-death.
- **Per-pool memory panic watchdog** for every multiprocessing pool (intersect / flatten-large / flatten-small / backfill). 5.1 added the soft-throttle tier on top of this; the hard tier from 5.0 is unchanged.
- **Process-lifetime sentinel watchdog** as a last-resort backstop covering parent-side work between pools.
- **Three-phase flatten split** — huge / large / small partitions run with progressively wider parallelism and progressively smaller per-worker memory budgets, so a few skewed partitions do not cap the rest of the run.
- **Sliver cleanup** drops zero-area precision artifacts from `tbl_flat` after polygonisation; cutoff is configurable and can be turned off per run.

A single `[auto-tune]` block at the top of each run log summarises the platform, hardware, data fingerprint, and per-key decisions, so operators can audit at a glance instead of grepping scattered log lines.

### Launcher and workflow

The desktop launcher now has **six tabs** (Welcome was added in 5.1):

- **Welcome** — project name and "about" form (5.1)
- **Workflows** — launch the per-phase tools
- **Status** — project counters, recent activity, and headline metrics
- **Manage data** — backup, restore, clear output, and **Publish to GeoNode**
- **Config** — direct `config.ini` editor; also opens the **Tune processing** popup
- **About** — build banner, system profile, and the new **Credits…** dialog

Two former top-level tabs were extracted into popups so the launcher stays focused on day-to-day work:

- **Tune processing** is a popup launched from the **Config** tab.
- **Publish to GeoNode** is a popup launched from the **Manage data** tab.

The **Workflows** tab groups actions into four phases (Prepare / Configure / Process / Results). **Lines** lives in "Configure", reflecting that lines only matter once the line analysis is enabled.

### Unified processing runner with numbered stages

- **Numbered stages** in both the run grid and the live status text, with rerun guidance when individual stages have already completed.
- **Backfill** is its own pipeline stage with its own checkbox alongside Prep / Intersect / Flatten.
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

### Smarter asset import

`Assets` import has two convenience options on the Import tab, both on by default:

- **Dissolve adjacent polygons** merges touching polygons that share identical attribute values, eliminating the source-grid moiré pattern produced by raster-derived layers.
- **Buffer points and lines** at import time, using `default_point_buffer_m` and `default_line_buffer_m`, so zero-area features actually contribute to `tbl_flat` instead of being silently filtered out by polygon-only intersect logic.

Per-layer progress and a final import summary make it visible exactly what was merged or buffered. 5.1 added the provenance line above the parameter editor (see [New in 5.1 → Asset-import provenance](#asset-import-provenance)).

### Atlas helper surfaces existing state

The atlas helper reads existing atlas state on open, asks before overwriting, and includes a **Delete** action for the current atlas. Re-running the helper does not silently replace work-in-progress.

### Report engine polish

The Word report engine had a layout pass in 5.0:

- **Index maps** include legends.
- **Area maps** are scaled down to leave room for explanatory text per section.
- **Atlas tile maps** show the full atlas grid as context with the current tile highlighted.
- **Each atlas tile heading** begins on a fresh page.
- **Progress bar** in the report engine expands with the window.

### Clearer index labels and inline documentation

- The **Results map** layer toggle list collapses behind a **Layers** header, freeing screen space, and each layer carries an **(i)** info icon that opens the matching section of the [[Indexes]] wiki page.
- Layer labels were renamed for precision: **Groups total** is now **# asset groups**, **Assets total** is now **# asset objects**, and the bare **Importance** toggle is now **Importance (max)** to mirror the popup field.
- **Parameters → Index weights** grew an **(i)** icon for each weight frame, a **Tuning tips** callout, and an **OWA index — no tunable input** explainer. The misleading "(OWA)" subtitle on the sensitivity-weight block was dropped.
- The [[Indexes]] wiki page documents the four supplementary per-cell indicators (`sensitivity_max`, `importance_max`, `asset_groups_total`, `assets_overlap_total`) alongside the three normalised indices.

### Cleaner helper model

The packaged launcher does not rely on every helper being a separate executable. Several Qt helpers are embedded and launched in-process from `mesa.exe`. Standalone tools are kept where that still makes sense, especially pywebview-based helpers and raster-tile generation.

### GeoParquet-first workflow

5.1 continues the 5.0 move toward canonical GeoParquet outputs:

- core outputs live under `output/geoparquet/`
- MBTiles are generated under `output/mbtiles/`
- reports are generated under `output/reports/`

5.1 makes those parquet files smaller via ZSTD (see [New in 5.1 → ZSTD-3 GeoParquet writes](#zstd-3-geoparquet-writes)).

### Reporting stays Word-first

The report engine continues to focus on `.docx` output. Word reports are built from the latest GeoParquet and MBTiles outputs; line reporting and atlas-aware reporting remain part of the same report workflow. QGIS is still the preferred route when you need manually composed printable map layouts.

## Related pages

- [[Quickstart]] — run an end-to-end workflow
- [[User-interface]] — what each tab and workflow step does
- [[Troubleshooting]] — soft-throttle log lines, single-instance lock messages, common issues
- [[Advanced]] — soft/hard memory thresholds, ZSTD note, mosaic tuning
- [[Technical]] — architecture, folders, build model, and outputs

This page collects common issues when running the MESA desktop tool (packaged `mesa.exe` or from source) and how to resolve them.

## First: what “slow” is normal?

MESA works with large geospatial datasets (GeoParquet/MBTiles) and uses a Python stack (GeoPandas/Shapely/PyProj/Arrow) that can take time to import and warm up.

**Normal behaviour (even on fast machines):**

- **Startup/loading can feel slow** (tens of seconds is not unusual).
- The first time you open heavy tools (processing, map viewers, report engine) may be slower.
- Once loaded, the UI and map interaction are usually responsive and stable.

**Why it’s slow:**

- Many geospatial libraries are large native dependencies.
- Reading GeoParquet and MBTiles can involve heavy I/O.
- On fresh Windows installs, Windows Defender/antivirus may scan newly downloaded EXEs and data.

**Practical tips:**

- Prefer an **SSD** and keep the MESA workspace on a **local disk**.
- Avoid running from **network drives** or highly synced folders (e.g. OneDrive) if performance is poor.
- If your organization allows it, consider adding the MESA workspace folder to antivirus exclusions.

## Maps: window does not open / opens blank

MESA’s built-in map viewers use **pywebview** with **WebView2 (Edge Chromium)**.

### WebView2 is required

WebView2 is **not** Google Chrome, and does **not** depend on Chrome being installed.

On many Windows 11 machines it is already present, but on some (especially brand new installs) it may be missing or incomplete until Windows Update finishes.

**Check:**

- Windows Settings → Apps → Installed apps → look for **Microsoft Edge WebView2 Runtime**.

**Fix:**

- Run Windows Update fully (including optional updates) and reboot.
- If still missing, install the Evergreen WebView2 Runtime (or via `winget install Microsoft.WebView2Runtime`).

### The map opens but shows no layers

The analysis map renders overlays from MBTiles under:

- `output/mbtiles/`

If this folder is empty, the map can open but will have nothing to display.

**Fix:**

- Run **Workflows → Run processing (step 3) → Process** with **Area** enabled.
- Verify MBTiles exist (files ending in `.mbtiles` in `output/mbtiles/`).

### Firewall / security software

The analysis map serves tiles from a local loopback URL (`http://127.0.0.1:<port>`). Some endpoint security products can interfere with local loopback traffic.

**Symptoms:** blank map tiles, partial loads, intermittent failures.

**Fix:**

- Temporarily disable the blocking product (if permitted) or add an allow-rule for the MESA installation folder.
- Re-test after reboot.

## “Nothing happens” when clicking a map button

In the packaged app, some helper tools are launched in-process and others are started as separate processes from `tools/`. Standard output/error is not shown in the main UI.

**What to do:**

- Open PowerShell in the MESA folder and run the standalone helper directly (so you can see errors):
  - `tools\map_overview.exe`
  - `tools\asset_map_view.exe`
  - `tools\analysis_setup.exe`
  - `tools\line_manage.exe`
  - `tools\tiles_create_raster.exe`

If the helper shows an explicit missing dependency/runtime error, that message is the clue.

## Common Windows setup pitfalls

- **Running from a protected folder** (e.g. `C:\\Program Files`) can prevent MESA from writing `output/` and logs. Prefer a user-writable workspace folder.
- **Unzipping “partial” releases**: keep the shipped folder structure intact (`input/`, `output/`, `tools/`, `system_resources/`, `qgis/`, `config.ini`).
- **Fresh Windows installs**: maps may fail until all Windows updates and runtimes (including WebView2) are in place.

## Processing aborts at flatten with a "PRE-FLIGHT ABORT" message

The flatten stage refuses to start if the host already looks too memory-pressured to finish safely. The log line names the threshold that tripped it (e.g. `vm.percent 78.4% > 60%` or `swap_used 7.3 GB > 5.0 GB`).

**What to do:**

- Close other heavy applications and wait a minute for swap to drain.
- Restart the MESA launcher to release any residue from a previous run.
- Once the host is calmer, rerun `Process` (or use `--no-prep --no-intersect` from the command line to skip the rebuild and re-enter directly at flatten).
- If pre-flight keeps tripping on a host that has plenty of free RAM, raise `flatten_preflight_max_vm_percent` and/or `flatten_preflight_max_swap_gb` in `config.ini`.

## "Reducing coverage" looks stuck for a long time

Basic_mosaic's coverage-reduction stage runs single-threaded GEOS unions. On larger projects this can take hours, and the heartbeat goes silent during a single very-large union call (no progress logged inside one call).

**Symptoms:**

- Long stretches with no log lines while CPU stays at ~85% on a single core.
- Last log line says `Reducing coverage: round N/M ... merge X/Y`.

**What to do:**

- Confirm the process is alive: open Task Manager and check that `python` / `mesa.exe` is still consuming CPU. If yes, it is grinding, not deadlocked.
- For long-term improvement, run `Tune processing` → `Evaluate` → `Commit changes`. The advised values for `mosaic_coverage_union_batch` and `mosaic_line_union_max_partials` scale with the host's RAM tier and dramatically reduce the number of reduction rounds on hosts with ample RAM.
- For an extreme dataset, set `mosaic_coverage_union = false` in `config.ini` to skip the coverage-reduction stage entirely (slower per-face filtering instead, but no hours-long single-threaded merge tail).

## Still stuck?

When reporting a problem, include:

- Windows version (Home/Pro + build)
- Whether you run **packaged** or **from source**
- Whether **Microsoft Edge WebView2 Runtime** is installed
- Whether `output/mbtiles` contains `.mbtiles` files
- The newest lines from `log.txt` in the MESA folder

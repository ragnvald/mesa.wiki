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

In the packaged app, helper tools are started as separate processes and standard output/error is not shown in the main UI.

**What to do:**

- Open PowerShell in the MESA folder and run the helper directly (so you can see errors):
  - `system\\maps_overview.exe`
  - `system\\map_assets.exe`

If the helper shows an explicit missing dependency/runtime error, that message is the clue.

## Common Windows setup pitfalls

- **Running from a protected folder** (e.g. `C:\\Program Files`) can prevent MESA from writing `output/` and logs. Prefer a user-writable workspace folder.
- **Unzipping “partial” releases**: keep the shipped folder structure intact (`input/`, `output/`, `system/`, `system_resources/`, `qgis/`, `config.ini`).
- **Fresh Windows installs**: maps may fail until all Windows updates and runtimes (including WebView2) are in place.

## Still stuck?

When reporting a problem, include:

- Windows version (Home/Pro + build)
- Whether you run **packaged** or **from source**
- Whether **Microsoft Edge WebView2 Runtime** is installed
- Whether `output/mbtiles` contains `.mbtiles` files
- The newest lines from `log.txt` in the MESA folder

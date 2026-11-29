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
  - `tools\combined_map.exe`
  - `tools\analysis_setup.exe`
  - `tools\line_manage.exe`
  - `tools\tiles_create_raster.exe`

If the helper shows an explicit missing dependency/runtime error, that message is the clue.

## Common Windows setup pitfalls

- **Running from a protected folder** (e.g. `C:\\Program Files`) can prevent MESA from writing `output/` and logs. Prefer a user-writable workspace folder.
- **Incomplete program folder**: `mesa.exe`, the `tools` folder and the `_internal` folder must stay together. If something is missing, install MESA again (see [[Installation]]).
- **Fresh Windows installs**: maps may fail until all Windows updates and runtimes (including WebView2) are in place.

## Processing aborts at flatten with a "PRE-FLIGHT ABORT" message

The flatten stage refuses to start if the host already looks too memory-pressured to finish safely. The log line names the threshold that tripped it (e.g. `vm.percent 78.4% > 60%` or `swap_used 7.3 GB > 5.0 GB`).

**What to do:**

- Close other heavy applications and wait a minute for swap to drain.
- Restart the MESA launcher to release any residue from a previous run.
- Once the host is calmer, rerun `Process` (or use `--no-prep --no-intersect` from the command line to skip the rebuild and re-enter directly at flatten).
- If pre-flight keeps tripping on a host that has plenty of free RAM, raise `flatten_preflight_max_vm_percent` and/or `flatten_preflight_max_swap_gb` in `config.ini`.

## Run slows down mid-stage with a "soft throttle" log line

The MESA 5.1 memory watchdog has two tiers. When RAM use crosses the soft threshold (default `mem_soft_throttle_percent = 65`) for the grace period (default `mem_soft_throttle_grace_secs = 5`), the active pool is drained and restarted with **half the workers**. The run continues, just slower. A log line names the pool that was throttled and the new worker count.

**This is the watchdog working as intended** — it usually means the dataset is larger than auto-tune expected and the pipeline is auto-correcting. No operator action is required.

If you want to avoid the throttle entirely on a host with plenty of free RAM:

- Raise `mem_soft_throttle_percent` (or set it to `0` to disable the soft tier, leaving only the hard panic at `mem_panic_percent = 85`).
- Or override `flatten_max_workers` / `flatten_small_max_workers` to a lower number in `config.ini` so the run starts from a sustainable parallelism instead of being throttled down.

If pressure keeps climbing past `mem_panic_percent` for `mem_panic_grace_secs`, the pool is terminated and the run aborts cleanly. See [Advanced → Memory safety nets](Advanced#memory-safety-nets) for the full ladder.

## "Another run is already in progress" when starting processing

Each project holds an exclusive `output/.pipeline.lock` for the duration of a processing run. If you try to start a second run on the same project while the first is active, the runner refuses and tells you which PID currently owns the lock.

**What to do:**

- If the other run is genuinely active, wait for it to finish or cancel it from its runner window.
- If MESA crashed hard last time and left a stale lock, the runner will reclaim it automatically (it checks whether the recorded PID is still alive). If you see the message but Task Manager shows no MESA process, restart the launcher — the next run will see a stale lock and clear it.
- Different MESA projects (different workspace folders) can still run in parallel on the same host; the lock is per-project, not per-host.

## Storing or restoring looks frozen at 100 %

From MESA 5.1 the store/restore worker runs on a daemon thread and reports per-file progress through a **progress** dialog. The window's close button is intentionally disabled while the worker is running so the dialog cannot be dismissed mid-write. When the zip finishes, the button at the bottom flips from "Exporting…" / "Importing…" to a primary-styled **OK** — that is when the dialog can be closed.

If the dialog seems stuck:

- Confirm the worker is actually still busy — large `output/mbtiles/` folders take a while to zip. Open Task Manager and look for high disk I/O from the MESA process.
- For very large packages, try **Manage data → Store data → Options** and turn **Include MBTiles** off (a parameter-and-input package is much faster) or switch the codec to **LZMA** for smaller files at the cost of CPU time.
- If the worker has truly died (process gone, no disk I/O), close the dialog — the dialog allows close once it detects the worker thread has exited, even without a final signal.

## "Reducing coverage" looks stuck for a long time

Basic_mosaic's coverage-reduction stage runs single-threaded GEOS unions. On larger projects this can take hours, and the heartbeat goes silent during a single very-large union call (no progress logged inside one call).

**Symptoms:**

- Long stretches with no log lines while CPU stays at ~85% on a single core.
- Last log line says `Reducing coverage: round N/M ... merge X/Y`.

**What to do:**

- Confirm the process is alive: open Task Manager and check that `python` / `mesa.exe` is still consuming CPU. If yes, it is grinding, not deadlocked.
- For long-term improvement, run `Tune processing` → `Evaluate` → `Commit changes`. The advised values for `mosaic_coverage_union_batch` and `mosaic_line_union_max_partials` scale with the host's RAM tier and dramatically reduce the number of reduction rounds on hosts with ample RAM.
- For an extreme dataset, set `mosaic_coverage_union = false` in `config.ini` to skip the coverage-reduction stage entirely (slower per-face filtering instead, but no hours-long single-threaded merge tail).

## basic_mosaic was skipped with a memory message

From MESA 5.5, `basic_mosaic` runs a **pre-flight memory check** before it starts. If the estimated peak memory would not fit in the host's available RAM, MESA **skips the mosaic** with a clear message rather than crashing partway through a long run.

**What to do:**

- This is expected on a large asset set relative to the machine's RAM. Rough ceilings are ~1.3M assets on 16 GB, ~3M on 32 GB, ~6M on 64 GB, ~11M on 128 GB. For areas beyond your host's ceiling, use an **H3** or **QDGC** grid geocode layer instead of `basic_mosaic` — these tessellate the area without the single global union.
- On a host with genuinely ample free RAM that is still being blocked, the gate can be tuned or overridden via the `mosaic_preflight_*` keys in `config.ini` (see [[Advanced]]) — raise the safety fraction or, as a last resort, allow oversized runs at the risk of an out-of-memory crash.

## basic_mosaic is listed with 0 objects

Open **Geocodes** and look at the object count next to `basic_mosaic`. If it says **0 objects**, the mosaic was emptied by a bug present in every MESA 5 release up to and including 5.6: generating an H3 or QDGC level on a project with a very large mosaic could overwrite the geocode table with the new grid alone, without any message.

- Rebuild the mosaic (**Geocodes → Build mosaic**) in MESA 5.7 or later, then re-run **Process**. Results computed while the mosaic was empty do not include it.
- MESA 5.7 cannot cause this: a geocode table that cannot be read stops the operation with an error, and adding grid levels no longer loads the table into memory.

See [[Mesa-changelog-overview]] for the background.

## "Importance (max)" shows nothing in the map window

The layer is empty when the importance figures are missing from the results. In MESA 5.0 to 5.6 that could happen in projects where the rows of a geocode were spread over several files; the A to E classes were written but the numbers beside them were not. Run **Process** again in 5.7 with **Flatten** and **Tiles** ticked.

## The project is in OneDrive or another synchronised folder

A MESA project is often several gigabytes of files that change while MESA runs. A sync client uploads all of it and can hold files open while MESA writes them, which is slow and can interrupt processing. The main window shows *Synchronised by OneDrive* beside the data folder when this is the case. Move the data folder to a place outside the synchronised area with **Config → Move workspace…**. From 5.7 the tile stage no longer fails with "Invalid argument" in such a folder, and a new installation proposes a folder outside it.

## A black command-line window appears and closes during processing

In MESA 5.7.0 a console window can flash by during processing, typically in the Classification stage. It is harmless: a library asks Windows for the number of processor cores. It is fixed in the source code and goes out with the next build.

## Where is my data? / I put files beside mesa.exe and nothing happens

The folder with `mesa.exe` is only the program. Your project is in the data folder, which is shown at the bottom of the main window with an **Open folder** button. Put source files under `input\asset`, `input\geocode`, `input\lines` and `input\images` there. See the `READ ME FIRST.txt` beside `mesa.exe`.

## Classification did not run

From MESA 5.7 Classification is **off by default**. Open **Configure → Classification** and tick **Run Classification as part of Process**, then run Process again. In the Process runner's Advanced mode, a greyed-out *5. Classification* shows the reason when you hover it.

## "A report is already being generated"

Only one report is written at a time. If you press **Create report** while one is running, MESA says so and tells you when the running one started — wait for it to finish (the first run on a new area downloads basemap tiles and can take several minutes). Opening the report window again brings the existing window forward rather than opening a second one.

## MESA asks about unsaved changes when I close a window

From 5.7 every window with editable fields asks **Save / Discard / Cancel** before changes would be lost. **Cancel** returns you to the window. If you see the prompt in **Parameters** although you expected it to save by itself: it no longer does — press **Save**, or answer the prompt.

## Still stuck?

When reporting a problem, include:

- Windows version (Home/Pro + build)
- Whether you run **packaged** or **from source**
- Whether **Microsoft Edge WebView2 Runtime** is installed
- Whether `output/mbtiles` contains `.mbtiles` files
- The newest lines from `log.txt` in the MESA folder

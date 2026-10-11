<a href="images/top_intro.png"><img src="images/top_intro.png" align="center"></a>

The MESA method identifies and evaluates key environmental factors such as ecological significance, biodiversity, species abundance, habitat quality, and the presence of sensitive or protected areas. By combining these factors, the method supports a structured assessment of how pollution incidents may affect the environment.

Complementing the method, the MESA tool provides a desktop workflow — for Windows and macOS — for conducting environmental sensitivity assessments and producing map- and report-ready outputs. The current MESA 5.7 build produces:

- GeoParquet tables under `output/geoparquet/` as the canonical analysis store
- MBTiles under `output/mbtiles/` for fast map viewing
- A ready-to-open QGIS project under `qgis/` for cartographic production
- Word reports under `output/reports/`

If you use the packaged distribution, start with `mesa.exe` on Windows or the MESA application on macOS. If you are running from source, start with `python mesa.py`.

MESA 5.7 is the current release line. The method continues to evolve, and ongoing method development will guide future tool development.

## Download and citation

The compiled builds are published on Zenodo — a Windows 11 archive and a macOS disk image for Apple Silicon:

- **Current release (5.6.0):** https://doi.org/10.5281/zenodo.21745481
- **All versions / cite MESA:** https://doi.org/10.5281/zenodo.10775727

### Demonstration data

The download contains no project data: `input/` holds four empty folders and `output/` is empty. Demonstration projects are published as their own records on Zenodo. Download one and load it under **Manage data → Restore data**:

- **Open data from Uganda, Kenya and Ghana:** https://doi.org/10.5281/zenodo.21744272. Projects built from ESA WorldCover, OpenStreetMap and the Allen Coral Atlas.
- **Synthetic test data:** https://doi.org/10.5281/zenodo.21744039. Projects with invented geometry and deliberately overlapping asset layers, made to exercise segmentation and classification.

Both sets hold input data only, so run **Process** after restoring one. Restore replaces the `input/`, `output/` and `config.ini` of the project you restore into. Each record includes a guide, and every package carries `docs/readme_demodata.txt` with its sources and credits. The two links always lead to the newest version of the data.

The second link is a *concept DOI* — it always resolves to the newest release, so it is the one to use in citations and in documents that should not go stale. Use the version DOI (`10.5281/zenodo.21745481`) when you need to state exactly which build produced a result.

## System requirements (minimum)

- Windows 11, or macOS on Apple Silicon
- 16 GB RAM
- 8 CPU cores

Together, the MESA method and tool support better pollution preparedness, response planning, and environmental management. By systematically assessing and mapping environmental sensitivities, stakeholders can make better-informed decisions, prioritize mitigation, and improve coordination across teams.

<a href="images/Conflicting_interests.png"><img src="images/Conflicting_interests.png" align="left" style="max-height:340px; width:auto;"></a>

## Where to start

- What's new in this version: [[Mesa-changelog-overview]]
- Desktop overview and helper windows: [[User-interface]]
- New to the tool: [[Quickstart]]
- Producing maps in QGIS: [[QGIS]]
- Method background: [[Method]]
- Terminology: [[Definitions]]
- Technical system overview: [[Technical]]

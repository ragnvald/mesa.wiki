<a href="images/top_intro.png"><img src="images/top_intro.png" align="center"></a>

The MESA method identifies and evaluates key environmental factors such as ecological significance, biodiversity, species abundance, habitat quality, and the presence of sensitive or protected areas. By combining these factors, the method supports a structured assessment of how pollution incidents may affect the environment.

Complementing the method, the MESA tool provides a desktop workflow — for Windows and macOS — for conducting environmental sensitivity assessments and producing map- and report-ready outputs. The current MESA build produces:

- GeoParquet tables under `output/geoparquet/` as the canonical analysis store
- MBTiles under `output/mbtiles/` for fast map viewing
- A ready-to-open QGIS project under `qgis/` for cartographic production
- Word reports under `output/reports/`

If you use the packaged distribution, start with `mesa.exe` on Windows or the MESA application on macOS. If you are running from source, start with `python mesa.py`.

MESA 5.7 is the current release line, and 5.8 is on its way. The method continues to evolve, and ongoing method development will guide future tool development.

## Download and citation

The compiled builds are published on Zenodo, for Windows 11 and for macOS on Apple Silicon. The newest published release is MESA 5.7.1, for both. MESA 5.8.0 is not published yet; the [[Mesa-changelog-overview]] tells what it brings, among other things a Windows installer.

- **Current release (5.7.1):** https://doi.org/10.5281/zenodo.23481060
- **All versions / cite MESA:** https://doi.org/10.5281/zenodo.10775727

### Demonstration data

The download contains no project data. Demonstration projects are published as their own records on Zenodo, and each record includes a guide.

**Synthetic test data:** https://doi.org/10.5281/zenodo.21744039. Four small projects with invented geometry and deliberately overlapping asset layers. Process takes 12 to 15 seconds, so these are the right first choice. The geometry says nothing about the place it is drawn on.

| Package | Content |
| --- | --- |
| `coastal_zone` | Invented coastal zone in the Zanzibar Channel, Tanzania, 8 asset groups |
| `river_system` | Invented river system at Rufiji, Tanzania, 10 asset groups |
| `mountain_area` | Invented mountain area in Jotunheimen, Norway, 10 asset groups |
| `mount_kenya` | Invented mountain area at Mount Kenya, Kenya, 10 asset groups |

**Open data from Uganda, Kenya and Ghana:** https://doi.org/10.5281/zenodo.21744272. Five projects built from ESA WorldCover, OpenStreetMap and the Allen Coral Atlas.

| Package | Content |
| --- | --- |
| `my_area` | A small area near Jinja, Uganda: ESA WorldCover and OpenStreetMap, 15 asset groups. Quick to run. |
| `volta_delta` | The Volta Delta, Ghana: ESA WorldCover and OpenStreetMap, 16 asset groups |
| `zirimiti_sample` | Zirimiti Forest Reserve south to Lake Victoria in Mukono, Uganda: ESA WorldCover and OpenStreetMap, 16 asset groups. The largest package of open data only. |
| `mombasa_reef` | The coast at Mombasa, Kenya: coral reef habitat from the Allen Coral Atlas and OpenStreetMap, with invented use zones on the reef. 21 asset groups, a mix of real and synthetic data. |
| `rwenzori` | The Rwenzori Mountains, Uganda: OpenStreetMap and ESA WorldCover, with invented alpine themes. 23 asset groups, two imported geocode layers and lines. The largest package, and the only one with lines and its own geocodes. |

The packages hold input data only. To get from a package to results:

1. **Manage data → Restore data** and pick the `.zip`. Restore replaces the `input/`, `output/` and `config.ini` of the project you restore into.
2. **Assets → Import assets from folder.**
3. **Parameters → Load from Excel**, which reads importance and susceptibility from `input/settings.xlsx`. Without this step Process stops in its check before it starts.
4. **Geocodes → Build mosaic.**
5. **Process.**

Classification is switched off in the packages; tick it under **Configure → Classification** if you want it. The first report of a project needs a network connection and takes a few minutes, because the background maps are downloaded. Every package carries `docs/readme_demodata.txt` with its sources and credits. The two links above always lead to the newest version of the data.

The second link is a *concept DOI* — it always resolves to the newest release, so it is the one to use in citations and in documents that should not go stale. Use the version DOI (`10.5281/zenodo.23481060` for 5.7.1) when you need to state exactly which build produced a result.

## System requirements (minimum)

- Windows 11, or macOS on Apple Silicon
- 16 GB RAM
- 8 CPU cores

Together, the MESA method and tool support better pollution preparedness, response planning, and environmental management. By systematically assessing and mapping environmental sensitivities, stakeholders can make better-informed decisions, prioritize mitigation, and improve coordination across teams.

<a href="images/Conflicting_interests.png"><img src="images/Conflicting_interests.png" align="left" style="max-height:340px; width:auto;"></a>

## License

MESA is free software under the [GNU General Public License, version 3 or later](https://github.com/ragnvald/mesa/blob/main/LICENSE) (`GPL-3.0-or-later`), and comes with no warranty. Copyright (C) 2023-2026 Ragnvald Larsen. You may use it, study it, change it and pass it on under the terms of that license. The [source code](https://github.com/ragnvald/mesa) is public. The libraries MESA is built with have licenses of their own; from 5.8.0 their texts come with the program, in the `licenses` folder. Your data and the results you produce remain yours.

## Where to start

- What's new in this version: [[Mesa-changelog-overview]]
- Installing, upgrading and removing MESA: [[Installation]]
- Desktop overview and helper windows: [[User-interface]]
- New to the tool: [[Quickstart]]
- Producing maps in QGIS: [[QGIS]]
- Method background: [[Method]]
- Terminology: [[Definitions]]
- Technical system overview: [[Technical]]

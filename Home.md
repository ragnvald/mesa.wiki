<a href="images/top_intro.png"><img src="images/top_intro.png" align="center"></a>

The MESA method identifies and evaluates key environmental factors such as ecological significance, biodiversity, species abundance, habitat quality, and the presence of sensitive or protected areas. By combining these factors, the method supports a structured assessment of how pollution incidents may affect the environment.

Complementing the method, the MESA tool provides a Windows desktop workflow for conducting environmental sensitivity assessments and producing map- and report-ready outputs. The current MESA 5.6 build produces:

- GeoParquet tables under `output/geoparquet/` as the canonical analysis store
- MBTiles under `output/mbtiles/` for fast map viewing
- A ready-to-open QGIS project under `qgis/` for cartographic production
- Word reports under `output/reports/`

If you use the packaged distribution, start with `mesa.exe`. If you are running from source, start with `python mesa.py`.

MESA 5.6 is the current release line. The method continues to evolve, and ongoing method development will guide future tool development.

## Download and citation

The compiled Windows build is published on Zenodo, together with a ready-to-explore demonstration project:

- **Current release (5.5.0):** https://zenodo.org/records/21455341
- **All versions / cite MESA:** https://doi.org/10.5281/zenodo.10775727

The second link is a *concept DOI* — it always resolves to the newest release, so it is the one to use in citations and in documents that should not go stale. Use the version DOI (`10.5281/zenodo.21455341`) when you need to state exactly which build produced a result.

## System requirements (minimum)

- Windows 11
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

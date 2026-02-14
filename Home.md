<a href="images/top_intro.png"><img src="images/top_intro.png" align="center"></a>
The MESA method primarily **identifies** and evaluates key environmental factors such as ecological significance, biodiversity, species abundance, habitat quality, and the presence of sensitive or protected areas. By integrating these factors, this method facilitates a comprehensive assessment of the potential impacts that pollution incidents may have on the environment.

Complementing the MESA method, the MESA tool provides a Windows desktop workflow (MESA 5.0 beta) for conducting environmental sensitivity assessments and creating sensitivity atlases. It leverages geospatial processing to produce:

- GeoParquet tables under `output/geoparquet/` (canonical analysis store)
- MBTiles under `output/mbtiles/` (fast map viewing)
- A ready-to-open QGIS project under `qgis/` (map production)
- Word reports under `output/reports/` (summary report, line overview + line details, optional atlas pages)

If you use the packaged distribution, start with `mesa.exe`. If you are running from source, start with `python mesa.py`.

MESA 5.0 is beta software. The method is still evolving, and continued method development will guide future tool development.

## System requirements (minimum)

- Windows 11
- 16 GB RAM
- 8 CPU cores


Together, the MESA method and tool are valuable resources for improving pollution preparedness, response, and cooperative efforts in the petroleum industry. <a href="images/Conflicting_interests.png"><img src="images/Conflicting_interests.png" align="left" style="max-height:340px; width:auto;"></a> By systematically assessing and mapping environmental sensitivities, stakeholders can make well-informed decisions, implement proactive measures, and devise effective strategies to reduce and manage the environmental impacts of pollution incidents. The MESA approach also supports sustainable environmental management by prioritizing the protection and preservation of critical environmental assets and promoting responsible practices within the industry.

## Where to start

- What’s new in this version: [[What-is-new-in-the-MESA-5.0-beta-version]]
- Refreshed UI screenshot gallery (mesa desktop + helper windows): [[User-interface#screenshot-gallery-desktop--helpers]]
- New to the tool: [[Quickstart]]
- Desktop workflow buttons and tabs: [[User-interface]]
- Producing maps in QGIS: [[QGIS]]
- Method background: [[Method]]
- Terminology: [[Definitions]]
- Technical system overview (architecture): [[Technical]]
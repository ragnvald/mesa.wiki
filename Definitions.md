This page provides definitions and explanations for core MESA terms.

## Sensitivity mapping
Sensitivity mapping is a structured, anticipatory method for integrating environmental, social, and cultural considerations into spatial decision-making. At its core, the method identifies assets that society values—such as habitats, species, ecosystem  functions, cultural heritage, or livelihoods—and evaluates their sensitivity to specific pressures or interventions. By systematically compiling, ranking, and combining these sensitivities in a spatial framework, the method provides an overview of where activities are likely to create high conflict, where impacts can be managed, and where development or intervention is more robust to uncertainty.

Sensitivity mapping is explicitly designed for early-stage planning and screening: it does not replace detailed impact assessments, but instead supports strategic choices by making trade-offs visible, highlighting cumulative pressures, and clarifying where precaution or avoidance is warranted.

In practice, “sensitivity” is conditional. It depends on how you define the activity and its most relevant pressures (and when/how those pressures occur). Many sensitivity atlases have historically focused on coastal emergency response and acute pollution (e.g. oil spill preparedness), but the same logic can be applied more broadly to understanding a prospective area of interest by relating it to assets through an explicit framing of **activity → pressure → pathway → asset**. In some projects, sensitivity is a useful summary metric; in others, it should be interpreted alongside (or supported by) separate views of importance, susceptibility, exposure, seasonality, or operational scenarios.


## Assets
While identifying all features that meet the broad definition of ecological assets is ideal, there is a need to find a pragmatic starting point that captures key biodiversity values and limits processing time at the outset. In the current MESA workflow, each asset dataset is imported individually (see [[Quickstart]]), stored in the shared GeoParquet store (`output/geoparquet/tbl_flat.parquet`), and given weighting inputs via the Processing settings step. Some recommended ecological assets include:

* Areas with protected status;
* Areas with biodiversity designations (e.g. Key Biodiversity Areas, KBA, or Alliance for Zero Extinction sites, AZE);
* Critical Habitats according to International Finance Corporation’s (IFC) Performance Standard 6;
* Areas known to support protected or Threatened Species[1];
* Habitats known to support high biodiversity and ecosystem services (including mangroves, forests, coral reefs); and
* Other assets which are deemed ecologically important.

The identification of assets is to be conducted as part of a multi-stakeholder engagement process involving government institutions, local communities, NGOs and academia.

Asset data need to be spatially referenced, with discrete boundaries, to be included in the environmental sensitivity atlas. These data should follow the data standards outlined in Annex I.

Because MESA processes each asset dataset separately, overlapping geometries are handled without manual intervention. During preprocessing the tool keeps the original geometries, computes per-asset importance and susceptibility scores, and aggregates them per geocode/segment before exporting GeoParquet, MBTiles, and QGIS-ready outputs.

Technical details about scripts/executables are documented in [[Technical]].

## Geocodes
In MESA, **geocodes** — also called **analytical units** — are the polygon layers MESA uses as the common reference units for aggregating results (indices, counts, summaries). A good geocode makes outputs comparable across runs and easier to communicate in maps, dashboards, and reports.

When you open the **Geocodes** popup, the **Strategy** tab is where you decide which kinds of analytical units this project will use:

* **Build basic_mosaic** — recommended when you want results to follow asset boundaries (most precise area totals).
* **Skip basic_mosaic** — use only H3 hex grids and any polygon sets you import. Faster setup, but per-class area totals become approximations because the geocode cells do not follow asset boundaries.

You can change the strategy later and re-run; the choice only controls whether the basic_mosaic build runs.

### The built-in geocode: `basic_mosaic`
`basic_mosaic` is itself a geocode produced from the asset geometry: it is a non-overlapping polygon mosaic created from the combined footprint of all imported asset objects. Each polygon represents an area where one or more assets are present (including overlaps), so areas with no assets are not part of the mosaic. Because it is always available and reflects where assets actually occur, it is the default basis used by the report engine and for quick QA.

<center><a href="images/method_mosaic_creation.png"><img src="images/method_mosaic_creation.png" style="max-height:420px; width:auto;"></a></center>

*How the basic mosaic is created, shown on constructed data. Overlapping asset polygons (a) are reduced to their combined boundary lines (b), which partition the area into non-overlapping mosaic units (c). Each unit then carries the number of overlapping assets (d) and, after processing, a sensitivity value such as the maximum (e).*


Because `basic_mosaic` is derived directly from the asset footprint, it is the most logical (and, for exact asset-covered area totals, effectively the only strictly “true”) geocode for calculating areas. Other geocodes (administrative units, QDGC, H3, etc.) are still useful for reporting and communication, but they inevitably introduce aggregation choices.

### Other geocodes you can use
You can add your own geocode layers as polygons in `input/geocode/`, and MESA will detect and use them in processing.

Common examples include:

* **Quarter Degree Grid Cells (QDGC)**: Popular in African biodiversity studies, QDGC divides regions into quarter-degree grid cells. It is especially useful for sharing generalized location data while protecting sensitive information. You may download country specific sets here: https://zenodo.org/communities/qdgc/
* **Administrative boundaries** (municipal, district, province): Useful when results need to align with governance and planning units.
* **H3 hexagons**: The open-source, hierarchical grid (https://h3geo.org) offers hexagonal cells at multiple resolutions. H3 is well suited for tiling coastal or offshore areas; export polygons and drop them into `input/geocode/`.
* **Custom project polygons**: Any polygon set can be used, as long as it is intended as a set of analysis zones (ideally non-overlapping).

UTM-based grids can also be used, but they are not a focus in the current workflow compared with `basic_mosaic`, administrative units, and H3/QDGC-style tiling.

Your feedback is valuable! Please visit our GitHub repository to share your thoughts or contribute.

## Lines
Lines in MESA are used to analyze sensitivity along linear features (rivers, roads, coastlines, power lines, pipelines, etc.). To represent their footprint or risk area, MESA buffers the input lines before analysis. Buffer width is configurable in `config.ini`. Lines can also be split into segments so results vary along the feature; MESA stores per-segment metrics in `output/geoparquet/tbl_segment_flat.parquet`. For hydrology-related pressures, this is often a practical way to represent river reaches affected by changed water levels or flow regimes, and to compare scenarios (e.g. high-water vs low-water periods).

<center><a href="images/segments.png"><img src="images/segments.png" style="max-height:340px; width:auto;"></a></center>
<br><br>

## Segmentation
Segmentation groups the polygons of a geocode layer into a smaller number of **zones** that share a similar sensitivity profile, so a dense result map can be read as a handful of distinct area types instead of thousands of individual cells. It is produced by the **Segment** stage of the processing runner (it reads `tbl_stacked` and writes `output/geoparquet/tbl_segmentation/`), and the resulting zones are shown on the **Segmentation** tab of the **Maps** window and summarised in the report engine.

The **Segment** stage produces one deterministic method:

* **Signatures** — a *typology*: each polygon is labelled by the **set** of sensitivity codes (A–E) carried by the assets overlapping it, e.g. `B+C+D+E`. It needs no tuning and is fully reproducible: the same data always yields the same zones. It answers "which combinations of sensitivity occur, and where".

Algorithmic clustering used to be a second Segment method; it has been **retired and replaced by the [[Segmentation-and-clustering|Classification tool]]** (Configure → Classification), which groups cells by the *shape* of their (importance, susceptibility) histogram — separating places that share the same A–E class but differ in character — and is shown on the **Classifications** tab of the **Maps** window. See [[Segmentation-and-clustering]] for the mathematics of both.

By default segmentation runs on the `basic_mosaic` geocode, but a multi-select on the runner lets you segment any combination of geocode layers. The output tables are slim and carry no geometry — they join back to the geocode polygons on `code` at render time.

## Atlas
In the context of MESA, the QGIS atlas functionality is a powerful tool for creating detailed maps that visualize spatial data effectively. This feature allows users to automate the creation of map series based on a given layout and data, making it ideal for presenting comprehensive spatial analyses and reports. By using the QGIS atlas, MESA users can generate multiple maps from a single template, each focusing on different segments of their study area, which is crucial for thorough sensitivity analysis as prescribed by the MESA method.

The MESA method involves importing spatial data, setting up processing parameters, and analyzing the data for sensitivities and susceptibilities. The QGIS atlas functionality complements this workflow by enabling users to create tailored maps that highlight these aspects across different regions or data segments. This helps in visualizing and communicating the results of the analysis more effectively.

Similarly, ESRI's ArcGIS Pro offers comparable functionality through its Map Series tool, which allows for the automation of map production and the creation of series based on the same layout template. Both QGIS and ArcGIS Pro streamline the process of generating consistent and professional-quality maps, which is essential for the detailed spatial analysis required in MESA.

By integrating the QGIS atlas functionality with MESA, users can efficiently produce a series of maps that align with the MESA method, facilitating better visualization and decision-making in conservation planning and resource management.

## Other definitions

* Environmental Sensitivity Atlas: a collection of maps and supporting narrative text presenting spatial data on the sensitivity of ecological and/or socio-economic assets to a specific pressure.*
* Environmental Sensitivity: a combination of susceptibility and importance of affected asset that signifies the potential impact of a given pressure.
* Pressure (stressor): the source of potential impact from an activity (e.g. habitat loss, disturbance, pollution, altered water levels). Pressures should be defined explicitly because sensitivity scores are only meaningful with respect to a specified pressure and scenario.
* Environmental asset: a collective term for ecological and socio-economic assets.
* Ecological Asset: naturally occurring entities that provide ecological “functions” or services….including those which have no economic values, but bring indirect uses benefits, options and bequest benefits or simply existence benefits which cannot be translated into a present day monetary value[1].
* Socio-Economic Asset: natural or anthropogenic entities that provide social, cultural, economic or political value which may or may not have a quantifiable monetary value.*
* Importance: An asset’s value either at a global, national, or local scale in relation to its rarity, significance, functional and intrinsic value.*
* Susceptibility: The degree to which an asset will be affected by a pressure, based on the predicted severity of the impact and the asset’s ability to recover once the pressure has ceased.*
* Sensitivity: Overall rating of the consequences of allowing an impact to occur. This combines both the importance and susceptibility of an asset to a given pressure. *
* Functional Value: the contribution a species’ traits (unique behavioural or physical characteristics of a species) make to the maintenance of an ecosystems health and resilience)[2].
* Intact Forest Landscape: a seamless mosaic of forest and naturally treeless ecosystems within the zone of current forest extent, which exhibit no remotely detected signs of human activity or habitat fragmentation and is large enough to maintain all native biological diversity, including viable populations of wide-ranging species[3].
* Ecologically Viable Forest: area of forest in which canopy cover is maintained above 60%[4].

### Data pipeline glossary

* **GeoParquet store** – canonical output of MESA processing; look in `output/geoparquet` for `tbl_flat.parquet`, `tbl_segment_flat.parquet`, etc.
* **MBTiles** – rasterized layers per geocode group created automatically during processing and consumed by the desktop viewer and QGIS.
* **Helper tools** – internal utilities invoked by the desktop launcher (details: [[Technical]]).
* **Configuration** – global settings in `config.ini` (workspace root), covering projections, buffer widths, tile zoom levels, caching modes, and performance knobs.
* **Maps window** – the unified desktop map viewer (`combined_map`) with **Overview**, **Segmentation**, and **Assets** tabs; prefers MBTiles, offers layer controls and linked zoom & pan, and supports PNG export. Replaces the former separate *Asset map* and *Results map* viewers.
* **H3 support** – optional hierarchies of hexagonal polygons (https://h3geo.org) that can be imported like any other geocode layer; useful when uniform tessellation is preferred over administrative boundaries.

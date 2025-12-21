This page provides definitions and explanations for core MESA terms.

## Sensitivity mapping
Sensitivity mapping is a structured, anticipatory method for integrating environmental, social, and cultural considerations into spatial decision-making. At its core, the method identifies assets that society values—such as habitats, species, ecosystem functions, cultural heritage, or livelihoods—and evaluates their sensitivity to specific pressures or interventions. By systematically compiling, ranking, and combining these sensitivities in a spatial framework, the method provides an overview of where activities are likely to create high conflict, where impacts can be managed, and where development or intervention is more robust to uncertainty.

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
Geocoding involves converting physical addresses or descriptions into geographic coordinates or polygon objects. This is essential for managing and analyzing spatial data in GIS. Geocodes allow for the aggregation of information, facilitating sophisticated spatial analysis and visualization.

Several geocoding systems are possible to use in MESA, each offering unique benefits:

* Quarter Degree Grid Cells (QDGC): Popular in African biodiversity studies, QDGC divides regions into quarter-degree grid cells, enabling standardized geographic references. It is especially useful for sharing generalized location data while protecting sensitive information. You may download country specific sets of QDGC here: https://zenodo.org/communities/qdgc/
* Universal Transverse Mercator (UTM) Grids: UTM divides the world into longitudinal zones, providing precise location data ideal for local and small-scale mapping.
* Municipal Boundaries: Geocoding based on municipal boundaries is useful for urban planning and resource management, referencing locations according to predefined administrative areas.
* H3 Hexagons: The open-source, hierarchical grid developed by Uber (see https://h3geo.org) offers hexagonal cells at multiple resolutions. H3 is well suited for tiling coastal or offshore areas; drop the exported polygon set into `input/geocode/` and MESA treats each hex as a standard geocode.
* Other geocodes could be really any sets of polygons which preferably are not overlapping.

In practice, you place the chosen polygon layers in `input/geocode/`, and MESA automatically detects them when running the desktop workflow. The processed results land in `output/geoparquet` and are rendered as per-group MBTiles automatically during processing. Geocoding in MESA enhances data management by organizing and retrieving spatial data accurately, improves analysis by identifying patterns and trends, and facilitates data sharing across platforms. Utilizing systems like QDGC, UTM, and municipal boundaries allows MESA users to handle spatial data efficiently for various applications in conservation and urban planning.

Your feedback is valuable! Please visit our GitHub repository to share your thoughts or contribute.

## Lines
Lines in MESA are used to analyze sensitivity along linear features (rivers, roads, coastlines, power lines, pipelines, etc.). To represent their footprint or risk area, MESA buffers the input lines before analysis. Buffer width is configurable in `config.ini`. Lines can also be split into segments so results vary along the feature; MESA stores per-segment metrics in `output/geoparquet/tbl_segment_flat.parquet`. For hydrology-related pressures, this is often a practical way to represent river reaches affected by changed water levels or flow regimes, and to compare scenarios (e.g. high-water vs low-water periods).

<center><img width="400" src="images/segments.png"></center>
<br><br>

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
* Importance index: A normalized (1–100) score summarising an asset group’s weighted importance across all overlapping assets. MESA exports it as `index_importance`, renders MBTiles, and exposes it in the desktop viewer.
* Sensitivity index: A normalized (1–100) score combining importance and susceptibility per geocode group. Stored as `index_sensitivity`, it is used for MBTiles, the viewer, and tabular reporting.
* Functional Value: the contribution a species’ traits (unique behavioural or physical characteristics of a species) make to the maintenance of an ecosystems health and resilience)[2].
* Intact Forest Landscape: a seamless mosaic of forest and naturally treeless ecosystems within the zone of current forest extent, which exhibit no remotely detected signs of human activity or habitat fragmentation and is large enough to maintain all native biological diversity, including viable populations of wide-ranging species[3].
* Ecologically Viable Forest: area of forest in which canopy cover is maintained above 60%[4].

### Data pipeline glossary

* **GeoParquet store** – canonical output of MESA processing; look in `output/geoparquet` for `tbl_flat.parquet`, `tbl_segment_flat.parquet`, etc.
* **MBTiles** – rasterized layers per geocode group created automatically during processing and consumed by the desktop viewer and QGIS.
* **Helper tools** – internal utilities invoked by the desktop launcher (details: [[Technical]]).
* **Configuration** – global settings in `config.ini` (workspace root), covering projections, buffer widths, tile zoom levels, caching modes, and performance knobs.
* **Analysis map studio** – the desktop map viewer that prefers MBTiles, offers layer controls, and supports exports.
* **H3 support** – optional hierarchies of hexagonal polygons (https://h3geo.org) that can be imported like any other geocode layer; useful when uniform tessellation is preferred over administrative boundaries.
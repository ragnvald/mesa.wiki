# Indexes

## What is an index?

In scientific and policy-oriented analysis, an *index* is a function that maps one or more measured or derived variables to a single summary value, with the intent of making comparison, ranking, and communication easier. Formally, an index can be understood as a mapping

$$
I: \mathcal{X} \to \mathbb{R},
$$

where $\mathcal{X}$ is a space of observations or feature vectors (often multi-dimensional), and $I$ returns a scalar score. Index construction typically involves (i) selecting variables, (ii) transforming them into a common scale (normalisation), (iii) applying weights (explicitly or implicitly), and (iv) aggregating them into a single value. Indices are widely used because they reduce complexity, but they also introduce modelling choices: weighting, scaling, and aggregation rules can substantially affect interpretation and ranking.[^oecd]

A practical distinction is important in geospatial systems: *index* can also mean a *database index* (a data structure for accelerating queries). This page uses the term *index* exclusively in the *summary-score* sense (a derived indicator), not the database sense.

## Indexes in MESA

MESA (Mapping Environmentally Sensitive Assets) produces a set of indices that summarise the intensity and composition of overlapping assets within each spatial reporting unit (a *geocode* polygon, and in some workflows also along buffered/segmented lines). The indices exist to support:

- Visual exploration in the desktop map viewer (as dedicated map overlays)
- Screening and prioritisation (e.g., where to focus detailed review)
- Consistent reporting across geocode groups and runs

In the processing pipeline, MESA first computes raw overlap summaries per spatial unit (counts of overlapping assets, and raw weighted scores). It then normalises these raw scores onto a common $0$–$100$ scale, so that the largest value maps to $100$ and absence maps to $0$. This makes indices legible for mapping, while keeping the underlying raw metrics available in exported tables. Note that the normalisation population is the **whole project**, not each geocode group separately — see [How it is computed](#how-it-is-computed-in-mesa) below, which matters for how the values may be read.

For map presentation, it is important to note that an index value of **0** indicates the absence of relevant overlaps (i.e., no contributing score). Such units are **not symbolised** in the index overlays and therefore **remain blank** in map outputs.

### The normalised MESA index

MESA exposes one normalised composite index as a primary overlay and report field:

1. **OWA index** (`index_owa`) — “precautionary addition”

The index is stored in the canonical outputs (notably `output/geoparquet/tbl_flat.parquet`) and rendered into MBTiles for the viewer.

> **Note (MESA 5.2).** Earlier releases also produced an *Importance index* and a *Sensitivity index* (both 0–100, weighted via `index_importance_weights` / `index_sensitivity_weights`). These were removed because the within-group rescaling confused more than it informed; use the raw per-cell **Sensitivity** and **Importance (max)** indicators below for absolute readings, and the OWA index for precautionary ranking.

<center><a href="images/index_pipeline.svg"><img src="images/index_pipeline.svg" style="max-height:340px; width:auto;"></a></center>

### Four supplementary per-cell indicators

In addition to the OWA index, MESA renders four simpler per-cell layers that summarise the overlap stack without rescaling to 0–100:

1. **Sensitivity** (`sensitivity_max`) — single highest sensitivity overlap
2. **Importance** (`importance_max`) — single highest importance class
3. **Asset groups** (`asset_groups_total`) — diversity of overlapping groups
4. **Asset objects** (`assets_overlap_total`) — density of overlapping objects

These are the *raw* counterpart to the normalised indices and are documented in [Per-cell summary indicators](#per-cell-summary-indicators-non-normalised) below. Read raw and normalised together: the index reflects ranking, the raw layer reflects observed magnitude or count.

## OWA index (index_owa)

### Conceptual meaning

OWA in MESA is used as a precautionary ranking device: locations that contain any *very high* sensitivity overlaps are prioritised ahead of locations that merely contain many moderate overlaps.

This corresponds to a lexicographic (dictionary-order) comparison of the *count-vector* of sensitivity classes, examined from highest to lowest class.

### Provenance, and why the name is misleading

The rule implemented here is the **precautionary addition** method, contributed to MESA with a method note by **Calum Maney** (2024) and a reference implementation in R.[^precaution] It is *not* an Ordered Weighted Averaging operator in Yager's sense.[^yager]

The distinction is not pedantic. A Yager OWA sorts the criteria values and returns a **weighted average** of them; the weight vector encodes the decision attitude, and any non-degenerate weighting is **compensatory** — enough moderate values can outweigh one high value. The method implemented here is deliberately the opposite. As its method note puts it: an area containing a feature of higher sensitivity always outranks one with lower-sensitivity features, *however many* of them there are. That is a lexicographic (leximax-style) **ordering**, obtainable from OWA only as a degenerate limiting case, and it produces a rank rather than an aggregate.

Yager therefore supplies the closest formal analogue for the ordering step, and nothing at all for the rescaling step in the next section — OWA has no rank-normalisation in it. Read `index_owa` as *"precautionary lexicographic rank"*; the field name is historical.

### How it is computed in MESA

For each spatial unit, MESA constructs a vector of overlap counts:

$$
\mathbf{n}(u) = (n_{25}(u), n_{24}(u), \ldots, n_{1}(u)),
$$

where $n_k(u)$ is the number of overlaps whose (rounded and clipped) sensitivity equals $k$.

Across the whole project — **every geocode group pooled into one population** — MESA then:

1. Orders units by lexicographic comparison of $\mathbf{n}(u)$ (from $25$ down to $1$).
2. Assigns a dense rank to that ordering, i.e. one rank step per *distinct* count-vector, however many units share it.
3. Scales the rank to an integer $1$–$100$ range (with $0$ reserved for the all-zero case).

> **The ranking population spans all geocode groups at once**, not each group separately. Two
> consequences worth knowing before reading the layer:
>
> - A cell's index depends on which *other* geocode layers are in the project. Add a coarse
>   grid to a project and the values in every other layer shift.
> - Coarse cells overlap more assets, so they carry larger count-vectors and rank higher for
>   reasons of cell size rather than sensitivity. On a mixed project the top of the 1–100 scale
>   tends to be occupied by the coarsest grid.
>
> Comparisons **within** one geocode layer are unaffected — the ordering of cells inside a layer
> is correct. Comparisons *between* layers, and absolute readings of the 1–100 value, are not
> meaningful.

<center><a href="images/owa_lexicographic.svg"><img src="images/owa_lexicographic.svg" style="max-height:340px; width:auto;"></a></center>

### Interpretation notes

- OWA index is intentionally **non-compensatory**: a small number of high-sensitivity overlaps can dominate the ranking.
- **The scale is strongly bottom-weighted.** Because step 2 ranks *distinct count-vectors* rather than cells, a vector shared by thousands of cells consumes a single rank step. On a project with one fine-grained layer and several coarse ones, the majority of cells in the finest layer can land in the lowest few points of the 1–100 range, and the layer will render as a near-empty map. This is expected behaviour, not a data problem — but it means the value should be read as an ordering, never as a proportion or a percentile.
- An index value of **0** indicates the all-zero case and is not rendered in the map overlays (shown as blank). Cells present in `tbl_flat.parquet` always have at least one overlap, so in practice the observed range starts at 1.
- The index is therefore well suited for precautionary screening, but it should be paired with contextual reporting (which assets drive the high sensitivity) before taking management decisions.

## Per-cell summary indicators (non-normalised)

The four indicators in this section are direct readings — maxima and counts — and are exposed both as fields in `tbl_flat.parquet` and as map overlays in the desktop viewer. They are the *raw* counterpart to the three normalised indices: useful for ground-truthing what the indices summarise, and for cases where stakeholders need an absolute reading rather than a within-group ranking.

### Sensitivity (sensitivity_max)

#### Conceptual meaning

The single highest sensitivity *value* present in the overlap stack of a spatial unit. Recall that sensitivity per overlap is the product of importance and susceptibility (typically in $\{1, 2, 3, \ldots, 25\}$); this layer reports the worst-case overlap.

It answers:

> *What is the highest sensitivity present in this cell, regardless of how many other overlaps share it?*

#### How it is computed

For each spatial unit:

1. Collect the sensitivity value of every overlapping asset.
2. Round, clip to $\{1..25\}$, and take the maximum.
3. Store as an integer in `tbl_flat.parquet` field `sensitivity_max`.

#### Sensitivity vs OWA index

These layers answer different questions on the same data: **Sensitivity (max)** reports the single highest sensitivity overlap per cell (no stacking, no weights), while the **OWA index** is a project-relative precautionary ranking that lets a single very-high overlap dominate. Read them together: a cell can show **Sensitivity = 25** while its OWA rank depends on how it compares with every other cell in the project across the whole count-vector — see the OWA section above.

### Importance (importance_max)

#### Conceptual meaning

The maximum importance *class* among the overlapping assets in a spatial unit. Importance classes are typically integers in $\{1..5\}$.

It answers:

> *What is the highest-importance asset class present in this cell?*

#### How it is computed

For each spatial unit:

1. Collect importance class values from every overlap.
2. Take the maximum, clipped to $\{1..5\}$.
3. Store as an integer in `tbl_flat.parquet` field `importance_max`.

### Asset groups (asset_groups_total)

#### Conceptual meaning

The number of *distinct asset groups* whose footprints overlap a spatial unit. An asset group is a logical category of features (e.g. *wetlands*, *industrial sites*); multiple objects from the same group count as one.

This layer is a **diversity** indicator: high values mark cells where many *kinds* of features coincide (a multi-themed hotspot), independent of how many individual objects are involved.

#### How it is computed

1. For each cell, collect the `ref_asset_group` of every overlapping asset object.
2. Count distinct group references.
3. Store in `tbl_flat.parquet` as `asset_groups_total`; the names of the groups are kept in `asset_group_names`.

### Asset objects (assets_overlap_total)

#### Conceptual meaning

The total number of *individual asset objects* (polygons, lines, points) overlapping a spatial unit. Two objects from the same asset group both count.

This layer is a **density** indicator: high values mark cells where many features are stacked, regardless of group diversity.

#### How it is computed

1. For each cell, count overlapping asset object identifiers.
2. Store in `tbl_flat.parquet` as `assets_overlap_total`.

#### Asset groups vs asset objects

| Layer            | What it shows                              |
| ---------------- | ------------------------------------------ |
| Asset groups     | How many *kinds* of features coincide      |
| Asset objects    | How many *individual features* stack       |

A cell with 1 asset group but 50 asset objects reads as *“lots of one thing”*; a cell with 5 asset groups and 5 asset objects reads as *“diverse mix, but thin”*. Pair these two layers when reading the indices: the indices conflate diversity and density into a single number, while these counts preserve the distinction.

## Where to find the indices and indicators in outputs

- The primary geocode table is `output/geoparquet/tbl_flat.parquet`. It includes the OWA index (`index_owa`) and the four per-cell indicators (`importance_max`, `sensitivity_max`, `asset_groups_total`, `assets_overlap_total`), plus descriptive maxima/minima fields and asset-group names.
- The desktop viewer renders all five as map overlays, grouped under a collapsible **Layers** header. Click the **(i)** icon next to any layer name to jump to the relevant section above.

---
[^oecd]: OECD (2008). *Handbook on Constructing Composite Indicators: Methodology and User Guide*. https://www.oecd.org/sdd/42495745.pdf

[^precaution]: Maney, C. (2024). *A precautionary addition method for sensitivity analysis where data quality is high.* Method note and reference implementation in R. **Attribution pending confirmation with the authors — the R sources indicate further co-authors not named in the files.**

[^yager]: Yager, R. R. (1988). “On ordered weighted averaging aggregation operators in multicriteria decisionmaking.” *IEEE Transactions on Systems, Man, and Cybernetics*, 18(1), 183–190. https://doi.org/10.1109/21.87068

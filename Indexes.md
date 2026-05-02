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

In the processing pipeline, MESA first computes raw overlap summaries per spatial unit (counts of overlapping assets, and raw weighted scores). It then normalises these raw scores onto a common $0$–$100$ scale **within each geocode group**, so that the largest value in a group maps to $100$ and absence maps to $0$. This makes indices legible for mapping, while keeping the underlying raw metrics available in exported tables.

For map presentation, it is important to note that an index value of **0** indicates the absence of relevant overlaps (i.e., no contributing score). Such units are **not symbolised** in the index overlays and therefore **remain blank** in map outputs.

### The three normalised MESA indices

MESA exposes three normalised indices as primary overlays and report fields:

1. **Importance index** (`index_importance`)
2. **Sensitivity index** (`index_sensitivity`)
3. **OWA index** (`index_owa`) — “precautionary addition”

The indices are stored in the canonical outputs (notably `output/geoparquet/tbl_flat.parquet`) and rendered into MBTiles for the viewer.

<center><a href="images/index_pipeline.svg"><img src="images/index_pipeline.svg" style="max-height:340px; width:auto;"></a></center>

### Four supplementary per-cell indicators

In addition to the three normalised indices, MESA renders four simpler per-cell layers that summarise the overlap stack without rescaling to 0–100:

1. **Sensitivity** (`sensitivity_max`) — single highest sensitivity overlap
2. **Importance** (`importance_max`) — single highest importance class
3. **Asset groups** (`asset_groups_total`) — diversity of overlapping groups
4. **Asset objects** (`assets_overlap_total`) — density of overlapping objects

These are the *raw* counterpart to the normalised indices and are documented in [Per-cell summary indicators](#per-cell-summary-indicators-non-normalised) below. Read raw and normalised together: the index reflects ranking, the raw layer reflects observed magnitude or count.

## Importance index (index_importance)

### Conceptual meaning

The importance index is an aggregate indicator of how “important” the overlapping assets are within a spatial unit, according to the importance classes and weighting choices specified in the MESA configuration. Conceptually, it answers:

> *If we ignore susceptibility and focus only on asset importance, how strongly does this location concentrate important assets compared to other locations in the same geocode group?*

### How it is computed in MESA

1. Each overlapping asset contributes an *importance class* (typically an integer in $\{1,2,3,4,5\}$).
2. For each spatial unit, MESA counts overlaps per importance class.
3. These counts are converted into a **raw importance score** by applying a user-configurable weight per importance class (configured via `index_importance_weights` in `config.ini`).
4. The raw score is normalised to $0$–$100$ within each geocode group.

The normalisation used is effectively:

$$
\mathrm{index\_importance}(u)=\begin{cases}
0, & s(u)=0 \\
\max\bigl(1, \mathrm{round}(100\cdot s(u)/\max_{v\in G}s(v))\bigr), & s(u)>0
\end{cases}
$$

where $u$ is a spatial unit, $s(u)$ is its raw score, and $G$ is the set of units within the same geocode group.

### Interpretation notes

- The scale is **relative to the selected geocode group**: a value of 80 in one geocode group is not guaranteed to represent the same absolute overlap intensity as 80 in another group, because each group is normalised against its own maximum.
- An index value of **0** indicates absence and is not rendered in the map overlays (shown as blank).
- The index is **not a probability** and should not be interpreted as a linear “twice as important” scale.
- It is designed for ranking and screening, and should be complemented with the underlying fields (e.g., maxima and descriptive fields) during expert review.

## Sensitivity index (index_sensitivity)

### Conceptual meaning

The sensitivity index summarises the degree to which overlapping assets in a spatial unit are sensitive to a specified pressure, taking both importance and susceptibility into account. In the MESA method, sensitivity is typically conceptualised as the product of importance and susceptibility scores.

As an index, it answers:

> *Relative to other units in the same geocode group, how strongly does this unit concentrate sensitive assets (given the configured weighting of sensitivity levels)?*

### How it is computed in MESA

1. Each overlap contributes a sensitivity value (commonly an importance–susceptibility product).
2. MESA groups the observed sensitivity values into the allowed product set (e.g., $\{1,2,3,4,5,6,8,9,10,12,15,16,20,25\}$).
3. Each product value is mapped to a user-configurable weight (configured via `index_sensitivity_weights` in `config.ini`).
4. For each spatial unit, a **raw sensitivity score** is computed as the weighted sum of counts across sensitivity product values.
5. The raw score is normalised to $0$–$100$ within the geocode group, using the same max-based scaling scheme as for the importance index.

### Interpretation notes

- Like the importance index, this is a **relative** within-group indicator.
- An index value of **0** indicates absence and is not rendered in the map overlays (shown as blank).
- Because the raw score depends on the configured weights, the index is best viewed as a transparent expression of stakeholder choices rather than an objective “ground truth” measure.[^oecd]
- Sensitivity index is often complementary to “max sensitivity” overlays: max highlights *the single highest class present*, while the index highlights *accumulated* weighted overlap.

## OWA index (index_owa)

### Conceptual meaning

OWA in MESA is used as a precautionary ranking device: locations that contain any *very high* sensitivity overlaps are prioritised ahead of locations that merely contain many moderate overlaps.

This corresponds to a lexicographic (dictionary-order) comparison of the *count-vector* of sensitivity classes, examined from highest to lowest class. This is closely related to Ordered Weighted Averaging (OWA) ideas in multi-criteria aggregation, where ordering and weighting can be used to encode decision attitudes (e.g., optimistic vs precautionary).[^yager]

### How it is computed in MESA

For each spatial unit, MESA constructs a vector of overlap counts:

$$
\mathbf{n}(u) = (n_{25}(u), n_{24}(u), \ldots, n_{1}(u)),
$$

where $n_k(u)$ is the number of overlaps whose (rounded and clipped) sensitivity equals $k$.

Within each geocode group, MESA then:

1. Orders units by lexicographic comparison of $\mathbf{n}(u)$ (from $25$ down to $1$).
2. Assigns a dense rank to that ordering.
3. Scales the rank to an integer $1$–$100$ range (with $0$ reserved for the all-zero case).

<center><a href="images/owa_lexicographic.svg"><img src="images/owa_lexicographic.svg" style="max-height:340px; width:auto;"></a></center>

### Interpretation notes

- OWA index is intentionally **non-compensatory**: a small number of high-sensitivity overlaps can dominate the ranking.
- An index value of **0** indicates the all-zero case and is not rendered in the map overlays (shown as blank).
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

#### Sensitivity vs Sensitivity index

These layers answer different questions on the same data:

| Layer                | What it shows                               | Stacking matters? | Tunable weights?                  |
| -------------------- | ------------------------------------------- | ----------------- | --------------------------------- |
| Sensitivity (max)    | Single highest sensitivity overlap          | No                | No                                |
| Sensitivity index    | Group-relative weighted accumulation, 0–100 | Yes               | Yes (`index_sensitivity_weights`) |

Read them together: a cell can show **Sensitivity = 25** with a low **Sensitivity index** (one extreme overlap in an otherwise sparse cell), or **Sensitivity = 6** with a high **Sensitivity index** (many mid-class overlaps stacked). The OWA index is a third lens on the same underlying data — see above.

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

#### Importance vs Importance index

| Layer              | What it shows                               | Stacking matters? | Tunable weights?                 |
| ------------------ | ------------------------------------------- | ----------------- | -------------------------------- |
| Importance (max)   | Single highest importance class             | No                | No                               |
| Importance index   | Group-relative weighted accumulation, 0–100 | Yes               | Yes (`index_importance_weights`) |

A cell can show **Importance = 5** with a low **Importance index** (single standout asset in a sparse cell), or **Importance = 3** with a high **Importance index** (many mid-class assets stacked).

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

- The primary geocode table is `output/geoparquet/tbl_flat.parquet`. It includes the three normalised indices (`index_importance`, `index_sensitivity`, `index_owa`) and the four per-cell indicators (`importance_max`, `sensitivity_max`, `asset_groups_total`, `assets_overlap_total`), plus descriptive maxima/minima fields and asset-group names.
- The desktop viewer renders all seven as map overlays, grouped under a collapsible **Layers** header. Click the **(i)** icon next to any layer name to jump to the relevant section above.

---
[^oecd]: OECD (2008). *Handbook on Constructing Composite Indicators: Methodology and User Guide*. https://www.oecd.org/sdd/42495745.pdf

[^yager]: Yager, R. R. (1988). “On ordered weighted averaging aggregation operators in multicriteria decisionmaking.” *IEEE Transactions on Systems, Man, and Cybernetics*, 18(1), 183–190. https://doi.org/10.1109/21.87068

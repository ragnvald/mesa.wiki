# Segmentation and clustering

This page is the **mathematical and systematic reference** for the two clustering
facilities in MESA. Both turn the per‑cell sensitivity stack (`tbl_stacked`) into a
small number of **zones** — groups of geocode cells that belong together — but they
answer different questions and run in different places:

| | **Segment** sub‑stage | **Classification** (sensitivity generalisation) |
|---|---|---|
| Question | *“Which sensitivity codes co‑occur here?”* | *“What kind of sensitivity pattern is this place part of?”* |
| Code | `code/segmentation.py` | `code/segmentation_run.py` |
| Runs as | a sub‑stage of the processing pipeline | a standalone tool (Configure → **Classification**) |
| Default | deterministic **signatures** | **KMeans** on a multivariate feature vector |
| Output tables | `tbl_segmentation`, `tbl_segmentation_profiles` | `tbl_seg_mv`, `tbl_seg_mv_profile` |
| Touches the other? | no | no — fully additive, separate namespace |

Both read `tbl_stacked` **one geocode layer at a time** with a pyarrow filter on
`name_gis_geocodegroup`, and both write **geometry‑free** tables that join back to
`tbl_geocode_object` on `code` at render time. See [[Method]] for where the stack
comes from and [[Technical]] for the storage/runtime details.

---

## 1. Common notation

Let a **geocode layer** contain polygons (cells) indexed by $i = 1,\dots,N$, each with
a stable `code`. Stage 2 (*Intersect*) has already produced `tbl_stacked`: one row per
**(cell, overlapping asset)** pair. For cell $i$ write its stacked rows as

$$
S_i = \{\, s_{i1}, s_{i2}, \dots, s_{in_i} \,\},
$$

where $s_{ij}\in\mathbb{R}$ is the **sensitivity value** of the $j$‑th overlapping
asset and $n_i = |S_i|$ is the **stack depth** (number of overlaps). Each row also
carries a discrete **sensitivity code** $c_{ij}\in\{A,B,C,D,E\}$ and an **asset‑group**
id $g_{ij}\in\mathcal{G}$. Cells with $n_i = 0$ (no overlapping asset) are
**`no_data`** and are excluded from every fit.

Areas are computed in the global equal‑area projection **EPSG:6933** so that km²
figures are honest regardless of the source CRS.

---

## 2. Segment sub‑stage (`segmentation.py`)

### 2.1 Signatures (deterministic, the default)

The signature of cell $i$ is the **ordered set of distinct sensitivity codes** present
in its stack. With the canonical order $A \prec B \prec C \prec D \prec E$,

$$
\mathrm{sig}(i) \;=\; \big\langle\, c : c \in \{c_{i1},\dots,c_{in_i}\} \,\big\rangle_{\prec}
\qquad\text{rendered as e.g. } \texttt{B+C+D+E}.
$$

This is a **typology**, not a clustering: no distance, no tuning, no randomness. Two
cells share a zone **iff** they carry exactly the same code set. Each cell also records
its asset count (`n_assets` $= n_i$) and its mean sensitivity (`sens_mean`):

$$
\overline{s}_i = \frac{1}{n_i}\sum_{j=1}^{n_i} s_{ij}.
$$

Because it is a pure function of the stack, signatures are **fully reproducible** and
cheap — this is why they are the default mode.

### 2.2 Clusters (algorithmic, optional)

When mode is `clusters` (or `both`), each cell is given a **7‑dimensional feature
vector** built from the signature statistics — the asset count $a_i$ (`n_assets`), the
mean sensitivity $\overline{s}_i$ (`sens_mean`), and one presence indicator per code:

$$
x_i = \big(\, a_i,\; \overline{s}_i,\;
\mathbb{1}[A\in i],\, \mathbb{1}[B\in i],\, \mathbb{1}[C\in i],\,
\mathbb{1}[D\in i],\, \mathbb{1}[E\in i] \,\big),
$$

where $\mathbb{1}[c\in i]$ is $1$ if code $c$ appears in cell $i$'s signature. Features
are **z‑score standardised** (Section 4.1). The number of zones is clamped to

$$
k = \min\!\big(\max(k_\text{req},\,2),\; N\big),\qquad k_\text{req}=8 \text{ if unset.}
$$

Two algorithms are available:

- **`agglomerative`** (spatially contiguous, preferred): **Ward** hierarchical
  clustering constrained by a **Queen contiguity** graph (Section 4.4), so every
  resulting zone is a connected patch on the map.
- **`kmeans`** (attribute‑only fallback, used when geometry/`libpysal` is
  unavailable): standard KMeans with `n_init = 10`, `random_state = 42`.

The output `tbl_segmentation/<layer>.parquet` carries
`code, signature, n_assets, cluster_id, cluster_method, sens_mean`, and a tiny
`tbl_segmentation_profiles` table holds one row per zone (area, polygon count, mean
sensitivity). The report renders signatures as a **Marimekko mosaic** (column width =
frequency, internal stack = codes present).

---

## 3. Classification / sensitivity generalisation (`segmentation_run.py`)

This is the richer, multivariate engine. It describes **how** sensitive a place is and
**from what composition**, then groups cells with similar *profiles* — even when their
A–E code sets are identical.

### 3.1 Feature matrix

For cell $i$ the engine aggregates its stack $S_i$ into a fixed‑length vector. The
operator selects any subset of these features (default: all but *dominant*):

| Feature key | Symbol | Definition |
|---|---|---|
| `sum` | $\sum_j s_{ij}$ | total sensitivity in the cell |
| `mean` | $\bar s_i = \tfrac{1}{n_i}\sum_j s_{ij}$ | mean per overlap |
| `max` | $\max_j s_{ij}$ | peak sensitivity |
| `std` | $\sqrt{\tfrac{1}{n_i-1}\sum_j (s_{ij}-\bar s_i)^2}$ | spread (0 when $n_i\le1$) |
| `depth` | $n_i$ | number of overlapping assets |
| `group_sums` | $\big(\sum_{j:\,g_{ij}=g} s_{ij}\big)_{g\in\mathcal{G}}$ | per‑asset‑group sensitivity sums (one column per group) |
| `dominant` | one‑hot of $\arg\max_g \sum_{j:\,g_{ij}=g} s_{ij}$ | which asset group dominates the cell |

`group_sums` is what lets two cells that are both, say, “B+C” separate into different
**types** when one is dominated by *fisheries* sensitivity and the other by *seabird*
sensitivity. Stacking these columns gives the raw matrix $X \in \mathbb{R}^{N\times d}$.

### 3.2 Methods

The `method` parameter selects the estimator(s):

- **`attribute`** — KMeans on the standardised features (Section 4.2). Reported with
  the **silhouette** score and **inertia**.
- **`spatial`** — attribute *and* geography together (Section 4.5): **SKATER** when the
  cell count is tractable, otherwise **KMeans + contiguity repair**.
- **`both`** — run attribute and spatial and write both.

An optional **HDBSCAN** pass (Section 4.3) estimates an *emergent* cluster count when
you don't want to fix $k$ a priori.

### 3.3 Multiple cluster counts

`n_clusters` may be a **list** (e.g. `4,8,16`). The engine fits **one model per
$(\text{method}\times k)$ pair** and writes them all, tagged by `method` and
`n_clusters`, so you can compare granularities in one run. The silhouette score
(Section 4.2) is the natural criterion for picking among them.

### 3.4 Pre‑ and post‑processing

- **Min‑area filter** — cells with area below the `min_area_m2` threshold are dropped
  *before* fitting (removes basic‑mosaic slivers).
- **`no_data` handling** — empty‑stack cells never enter the fit; in the output their
  `cluster_id` is null and `cluster_label` is `no_data`.
- **Labels** — cluster $m$ is surfaced to users as `type (m+1)`; HDBSCAN noise
  ($-1$) is labelled `noise`.
- **Reproducibility** — a fixed `seed = 42` and a `run_id` make a run round‑trip to
  **identical** assignments; the full parameter set is written to `params.json` and
  `summary.md`. Re‑running with the same `run_id` reproduces the same `cluster_id`s.

Outputs: `tbl_seg_mv.parquet` (per‑cell assignments, all runs co‑exist by `run_id`),
`tbl_seg_mv_profile.parquet` (per‑zone profiles), a GeoPackage, `summary.md`, and an
optional per‑method PNG map.

---

## 4. The mathematics in detail

### 4.1 Standardisation

Every algorithm operates on **z‑scored** features so that a high‑variance column
(e.g. `sum`) cannot dominate a low‑variance one (e.g. a binary indicator). For feature
$f$ with sample mean $\mu_f$ and sample standard deviation $\sigma_f$,

$$
z_{if} = \frac{x_{if} - \mu_f}{\sigma_f}.
$$

(`StandardScaler`; columns with $\sigma_f = 0$ collapse to $0$.)

### 4.2 KMeans and its quality scores

KMeans partitions the $N$ standardised vectors $\{z_i\}$ into $k$ clusters
$\{C_1,\dots,C_k\}$ with centroids $\mu_m$ to minimise the **within‑cluster sum of
squares** (this is the reported `inertia`):

$$
J = \sum_{m=1}^{k}\ \sum_{i \in C_m} \lVert z_i - \mu_m \rVert_2^{2},
\qquad
\mu_m = \frac{1}{|C_m|}\sum_{i\in C_m} z_i .
$$

It is run with **10 random restarts** (`n_init = 10`) keeping the lowest‑$J$ solution,
seeded for reproducibility. Cluster cohesion/separation is summarised by the
**silhouette** coefficient: with $a(i)$ the mean distance from $i$ to the rest of its
cluster and $b(i)$ the mean distance to the nearest *other* cluster,

$$
s(i) = \frac{b(i) - a(i)}{\max\{a(i),\, b(i)\}}\in[-1,1],
\qquad
\bar s = \frac{1}{N}\sum_i s(i).
$$

Values near $1$ mean tight, well‑separated clusters; near $0$ means overlapping
clusters. Use $\bar s$ to compare different $k$.

### 4.3 HDBSCAN (emergent count)

HDBSCAN finds clusters as **dense regions** in feature space without a fixed $k$. It
needs only a minimum cluster size (`min_cluster_size`), here

$$
m_{\min} = \max\!\Big(5,\ \big\lfloor N/200 \big\rfloor\Big),
$$

and assigns low‑density points to **noise** ($-1$). The number of non‑noise clusters
is whatever the density structure supports.

### 4.4 Queen contiguity and Ward linkage

The **Queen contiguity** graph $W$ connects two cells when their polygons share an
edge **or** a single vertex:

$$
W_{ij} = \begin{cases}
1 & \text{if } \partial P_i \cap \partial P_j \neq \varnothing,\\
0 & \text{otherwise.}
\end{cases}
$$

**Ward** agglomerative clustering merges, at each step, the two (adjacency‑allowed)
clusters whose union increases the total within‑cluster variance the least. The merge
cost for clusters $u,v$ is

$$
\Delta(u,v) = \frac{|C_u|\,|C_v|}{|C_u| + |C_v|}\,\lVert \mu_u - \mu_v \rVert_2^{2}.
$$

Restricting merges to edges of $W$ guarantees every zone is **spatially connected**.

### 4.5 Spatial regionalisation (SKATER and the fallback)

**SKATER** (Spatial ‘K’luster Analysis by Tree Edge Removal) treats regionalisation as
a graph problem on the contiguity graph $W$ with edge weights equal to attribute
dissimilarity $d(i,j) = \lVert z_i - z_j \rVert_2$:

1. build the **minimum spanning tree** (MST) of $(W, d)$;
2. remove $k-1$ edges so the resulting $k$ subtrees minimise total within‑region
   deviation, each region staying connected.

SKATER runs only when the layer is tractable — when the cell count $N$ is at most the
`segmv_skater_max_polys` ceiling:

$$
N \le N_{\max}\qquad(N_{\max} = 50{,}000 \text{ by default}),
$$

because its MST/edge‑pruning is super‑linear and `basic_mosaic` can reach millions of
cells (see [[Method]]). Above the threshold the engine logs the decision and falls
back to **KMeans + contiguity repair**: cluster on attributes, then for each label keep
its largest connected component and **reassign every stray fragment to the majority
label among its Queen neighbours**, so the result is still contiguous.

Both spatial paths are scored by the same **within‑cluster sum of squared deviations**
on standardised features (lower = tighter, comparable across methods):

$$
\Phi = \sum_{m}\ \sum_{i \in C_m} \big\lVert z_i - \bar z_m \big\rVert_2^{2},
\qquad
\bar z_m = \frac{1}{|C_m|}\sum_{i\in C_m} z_i .
$$

---

## 5. Parameters (Classification)

All keys live in `config.ini` under `[DEFAULT]` and are set from the **Classification**
setup window; explicit CLI/API overrides win over config.

| Config key | Meaning | Default |
|---|---|---|
| `segmv_geocode_layer` | layer to segment (blank → `basic_mosaic`, else first) | *(blank)* |
| `segmv_n_clusters` | $k$, or a comma/semicolon list (`4,8,16`) | `8` |
| `segmv_method` | `attribute` \| `spatial` \| `both` | `attribute` |
| `segmv_features` | subset of `sum,mean,max,std,depth,group_sums,dominant` | `sum,mean,max,std,depth,group_sums` |
| `segmv_pressure` | pressure filter (blank/`all` = aggregate) | *(blank)* |
| `segmv_min_area_m2` | drop cells smaller than this before fitting | `0` |
| `segmv_skater_max_polys` | SKATER cell‑count ceiling (above → KMeans+contiguity) | `50000` |
| `segmv_make_png` | also render per‑method PNG maps | `0` |
| `segmv_ai_enabled` / `segmv_ollama_*` | optional LLM zone descriptions (off by default) | `0` |

The random seed is fixed at `42` (not a config key) to keep runs reproducible.

> **Pressure filter:** the canonical MESA stack has no pressure column, so the setup
> window hides that control unless `tbl_stacked` actually carries one — there is
> nothing to choose between when only the aggregate exists.

---

## 6. Choosing a facility

- Want a **fast, reproducible, tuning‑free** map of which sensitivity codes co‑occur?
  Use the **Segment** sub‑stage in `signatures` mode — it runs as part of normal
  processing.
- Want to discover **types of sensitivity pattern** (composition, intensity,
  dominant driver) and control granularity / spatial contiguity? Use
  **Classification**, pick your features and $k$ (or a list of $k$), and read the
  silhouette score to judge the result.

See also: [[Method]] · [[Indexes]] · [[Definitions]] · [[Technical]]

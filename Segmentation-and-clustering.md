# Segmentation and clustering

This page is the **mathematical and systematic reference** for the two facilities in
MESA that turn the per‑cell sensitivity stack (`tbl_stacked`) into a small number of
**zones** — groups of geocode cells that belong together. They answer different
questions and run in different places:

| | **Segment** sub‑stage | **Classification** |
|---|---|---|
| Question | *“Which sensitivity codes co‑occur here?”* | *“What kind of sensitivity pattern is this place part of?”* |
| Code | `code/segmentation.py` | `code/segmentation_run.py` |
| Runs as | a sub‑stage of the processing pipeline | a stage of the processing pipeline, **off by default from 5.7** — tick *Run Classification as part of Process* under Configure → **Classification** |
| Method | deterministic **signatures** | **Gaussian Mixture** on the (importance, susceptibility) histogram |
| Output tables | `tbl_segmentation`, `tbl_segmentation_profiles` | `tbl_seg_mv`, `tbl_seg_mv_profile` |
| Touches the other? | no | no — but is **validated against** signatures (ARI/NMI) |

Both read `tbl_stacked` **one geocode layer at a time** with a pyarrow filter on
`name_gis_geocodegroup`, and both write **geometry‑free** tables that join back to
`tbl_geocode_object` on `code` at render time. See [[Method]] for where the stack
comes from and [[Technical]] for the storage/runtime details.

> **Why not just cluster on the A–E codes?** The sensitivity code is the product
> $\text{importance} \times \text{susceptibility}$. A cell holding an
> (importance 5, susceptibility 1) asset and one holding (importance 1,
> susceptibility 5) get the **same** product — and the same A–E code — yet describe
> very different places. Classification clusters in the (importance, susceptibility)
> plane, so it can tell them apart.

---

## 1. Common notation

Let a **geocode layer** contain cells indexed by $i = 1,\dots,N$, each with a stable
`code`. Stage 2 (*Intersect*) has produced `tbl_stacked`: one row per **(cell,
overlapping asset)** pair. For cell $i$ write its stacked rows as
$S_i = \{1,\dots,n_i\}$, where $n_i$ is the **stack depth** (number of overlaps). Each
row $j$ carries an **importance** $u_{ij}$ and a **susceptibility** $v_{ij}$ on an
integer valuation scale (normally $1\dots5$), a discrete **sensitivity code**
$c_{ij}\in\{A,B,C,D,E\}$, and an **asset‑group** id. Cells with $n_i = 0$ are
**`no_data`** and never enter a fit.

Areas are computed in the equal‑area projection **EPSG:6933** so km² figures are
honest regardless of the source CRS.

---

## 2. Segment sub‑stage — signatures (`segmentation.py`)

The signature of cell $i$ is the **ordered set of distinct sensitivity codes** present
in its stack. With the canonical order $A \prec B \prec C \prec D \prec E$,

$$
\mathrm{sig}(i) \;=\; \big\langle\, c : c \in \{c_{i1},\dots,c_{in_i}\} \,\big\rangle_{\prec}
\qquad\text{rendered as e.g. } \texttt{B+C+D+E}.
$$

This is a **typology**, not a clustering: no distance, no tuning, no randomness. Two
cells share a zone **iff** they carry exactly the same code set. Each cell also records
its asset count (`n_assets` $= n_i$) and its mean sensitivity (`sens_mean`). Because it
is a pure function of the stack, signatures are **fully reproducible** and cheap — this
is why they are the only Segment mode, and why Classification uses them as the
**reference** to validate against (Section 4.5). The report renders signatures as a
**Marimekko mosaic** (column width = frequency, internal stack = codes present).

Algorithmic clustering used to live in this sub‑stage too; it has been retired in
favour of Classification, which clusters on information signatures deliberately discard.

---

## 3. Classification (`segmentation_run.py`)

**In plain words, before the formulas.** Imagine standing on a single geocode cell and
asking every asset beneath you two questions: *how important are you?* and *how
vulnerable are you?* Each asset answers with a pair of numbers, normally from 1 to 5.
Tally those answers into a little 5×5 grid — importance along one edge, susceptibility
along the other — and you get a **fingerprint** of the cell: not just *how* sensitive it
is, but *what mix* of importance and vulnerability makes it so. Two cells can carry the
same A–E sensitivity code yet have completely different fingerprints, and that is the
whole point.

Classification builds that fingerprint for every cell, then asks a statistical model a
simple question: *how many genuinely different kinds of fingerprint are there, and which
kind does each cell look most like?* It sorts every cell into its best‑matching **type**
and, crucially, remembers **how confident** that match was — so the map can show you
where the types are clear‑cut and where a cell sits on the fence between two.

The rest of this section makes those steps precise. In one breath: **build a histogram**
(3.1) → **reshape it so distances behave** (4.1) → **fit mixture models and let BIC pick
the number of types** (4.2–4.3) → **record how sure each cell is** (4.4) → **check the
result against the plain signatures** (4.5). If you only want the intuition, the two
paragraphs above are it.

### 3.1 The per‑cell profile

For each cell the engine builds a **joint histogram** over the (importance,
susceptibility) plane. With a valuation scale of $L$ levels (so $L\times L$ bins,
default $5\times5=25$), the raw histogram counts each overlap into the bin matching its
pair:

$$
H_i[a,b] \;=\; \bigl|\{\, j \in S_i : u_{ij}=a,\ v_{ij}=b \,\}\bigr|,
\qquad a,b \in \{1,\dots,L\}.
$$

Within a cell each overlap contributes **equally** (per‑asset intersection areas are
not persisted upstream — see [[Technical]]); cross‑cell comparability is recovered by
**area‑weighting at the aggregation step**, Section 4.6. The histogram is normalised to
proportions, and a **coverage / intensity** index is the stack depth:

$$
p_i[a,b] = \frac{H_i[a,b]}{n_i},
\qquad \sum_{a,b} p_i[a,b] = 1,
\qquad \text{coverage}_i = n_i .
$$

The normalised histogram captures the **shape** of the composition; the coverage index
captures the **intensity** that normalisation deliberately removes (how many assets
stack on the cell).

### 3.2 Transform, feature vector, and clustering

1. **Transform** the proportions so Euclidean distance behaves on compositions
   (Section 4.1). Default **Hellinger** (`segmv_transform = hellinger`), with **CLR**
   as an alternative.
2. **Append coverage**: standardise $\text{coverage}_i$ (z‑score) and append it as one
   extra feature, scaled by `segmv_coverage_weight` (default `1.0`; `0` clusters on
   histogram shape alone).
3. **Fit Gaussian Mixture Models** for every $k$ in `segmv_k_range` (default `2-15`),
   covariance type `diag`, `random_state = 42`, `n_init = 5` (Section 4.2).
4. **Select $k$ by minimum BIC** (Section 4.3); the full BIC‑per‑$k$ table goes to
   `summary.md`.
5. **Keep soft assignments** (Section 4.4): each cell's cluster is the maximum‑posterior
   component; `p_max` (the posterior of that component) and the posterior `entropy` are
   the per‑cell **uncertainty** outputs.

### 3.3 Pre‑ and post‑processing

- **Min‑area filter** — cells below the `min_area_m2` threshold are dropped *before*
  fitting (removes basic‑mosaic slivers).
- **`no_data`** — empty‑stack cells never enter the fit; in the output `cluster_id` is
  null and `cluster_label` is `no_data`.
- **Labels** — cluster $m$ is surfaced as `type (m+1)`.
- **Reproducibility** — a fixed `seed = 42` and a `run_id` make a run round‑trip to
  **identical** assignments; the parameter set is written to `params.json` and
  `summary.md`. Re‑running with the same `run_id` reproduces the same `cluster_id`s.

Outputs: `tbl_seg_mv.parquet` (per‑cell `cluster_id`, `cluster_label`, `p_max`,
`entropy`, `coverage_index`, and a compact `top_bins` string), `tbl_seg_mv_profile.parquet`
(per‑type mean histogram fingerprint + area‑weighted mean importance/susceptibility/coverage),
a GeoPackage, `summary.md`, and — when `segmv_make_png = 1` — fingerprint and type‑map PNGs.

---

## 4. The mathematics in detail

### 4.1 Composition transforms

A histogram of proportions lives on the simplex, where ordinary Euclidean distance is
misleading. Two transforms make it well‑behaved:

- **Hellinger** (default) — element‑wise square root. The Euclidean distance between
  transformed vectors is the Hellinger distance between the original compositions, and
  it handles structural zeros **without pseudocounts**:

$$
z_i[a,b] = \sqrt{\,p_i[a,b]\,},
\qquad
d_H(p,q) = \tfrac{1}{\sqrt2}\,\big\lVert \sqrt{p} - \sqrt{q} \big\rVert_2 .
$$

- **CLR** (centred log‑ratio) — the compositional alternative, with a small $\varepsilon$
  so zeros are finite:

$$
\mathrm{clr}(p)[a,b] = \log\!\big(p[a,b]+\varepsilon\big)
- \frac{1}{L^2}\sum_{a',b'} \log\!\big(p[a',b']+\varepsilon\big).
$$

The standardised coverage feature is appended after the transform, so the feature
vector is the $L^2$ (or $L^2{+}1$) dimensional input to the mixture model.

### 4.2 Gaussian Mixture Models

A GMM models the feature vectors $\{x_i\}$ as a mixture of $k$ Gaussians with weights
$\pi_m$, means $\mu_m$ and (diagonal) covariances $\Sigma_m$:

$$
p(x) = \sum_{m=1}^{k} \pi_m\,\mathcal{N}(x \mid \mu_m, \Sigma_m),
\qquad \sum_m \pi_m = 1 .
$$

Parameters are fit by **Expectation–Maximisation**, which maximises the log‑likelihood
$\log\mathcal{L} = \sum_i \log p(x_i)$. The `diag` covariance keeps the parameter count
linear in the feature dimension (important for the $25{+}$ dimensional histogram), and
`n_init = 5` restarts guard against poor local optima. A GMM gives **soft** membership,
which is what produces the certainty outputs (Section 4.4).

### 4.3 Choosing $k$ by BIC

For each $k$ the **Bayesian Information Criterion** trades fit against complexity:

$$
\mathrm{BIC}(k) = -2\log\hat{\mathcal{L}}_k + P_k \log N,
$$

where $\hat{\mathcal{L}}_k$ is the fitted log‑likelihood, $P_k$ the number of free
parameters of the $k$‑component diagonal model, and $N$ the number of fitted cells. The
engine fits every $k$ in the range and keeps

$$
k^\star = \arg\min_k \mathrm{BIC}(k).
$$

The $\log N$ penalty makes BIC favour the **simplest model that still explains the
data**, so the type count is chosen automatically rather than guessed.

### 4.4 Soft assignment and certainty

EM yields, for every cell, a **posterior** distribution over components:

$$
\gamma_{im} = \frac{\pi_m\,\mathcal{N}(x_i\mid\mu_m,\Sigma_m)}{\sum_{m'} \pi_{m'}\,\mathcal{N}(x_i\mid\mu_{m'},\Sigma_{m'})}.
$$

The cell is assigned to $\arg\max_m \gamma_{im}$, and two uncertainty measures are kept
— the maximum posterior `p_max` and the posterior entropy:

$$
\pi^{\max}_i = \max_m \gamma_{im},
\qquad
\mathcal{H}_i = -\sum_{m} \gamma_{im}\,\log \gamma_{im}.
$$

`p_max` near $1$ (entropy near $0$) means the cell sits firmly inside one type; a low
`p_max` (high entropy) means it sits **between** types. The Maps **Certainty** layer
paints `p_max` on a sequential ramp, so boundaries you can trust are visually distinct
from cells that could go either way.

> **The low‑overlap regime — when certainty saturates.** Certainty is only meaningful
> when cells have *mixed* compositions. On a layer where most cells have stack depth
> $n_i = 1$ — a single overlapping asset — the histogram is **one‑hot** (all mass in
> one bin), the feature vectors collapse onto a handful of well‑separated points, and
> the GMM posteriors saturate: `p_max` $\approx 1$ for almost every cell. This is
> **honest, not a defect** — a cell containing exactly one asset type *has* an
> unambiguous composition, so there is no uncertainty to show. It is common on
> `basic_mosaic`, whose cells are regions of constant asset overlap: when assets rarely
> overlap each other, depth is mostly 1 and Classification degenerates to *“group cells
> by their single (importance, susceptibility) point.”* In that regime read the
> **Types** layer; the **Certainty** layer becomes informative on layers that aggregate
> several assets per cell (finer H3 / QDGC grids), where real mixtures produce graded
> `p_max`. As a rule of thumb, histogram clustering adds the most when the **median
> stack depth is $> 1$**.

### 4.5 Validation against signatures

After fitting, the cluster labels are compared with the deterministic signatures
(Section 2) for the same cells using two label‑agreement measures:

- **Adjusted Rand Index** — agreement of all cell *pairs*, corrected for chance:

$$
\mathrm{ARI} = \frac{\mathrm{RI} - \mathbb{E}[\mathrm{RI}]}{\max(\mathrm{RI}) - \mathbb{E}[\mathrm{RI}]} \in [-1,1].
$$

- **Normalised Mutual Information** — shared information between the two labellings,
  normalised to $[0,1]$:

$$
\mathrm{NMI}(U,V) = \frac{2\,I(U;V)}{H(U)+H(V)} .
$$

Both are written to `summary.md` with a one‑line reading: **low** agreement means the
clustering sees structure the A–E categories do not; **high** agreement means the
categories already capture it. (Skipped cleanly when `tbl_segmentation` for the layer
is absent — run the Segment sub‑stage to enable it.)

### 4.6 Area‑weighted aggregation

Per‑cell histograms weight every overlap equally, so a large QDGC cell and a small
basic‑mosaic cell are **not** directly comparable by raw mass. Comparability is restored
when types are summarised: a type's **fingerprint** and its mean importance /
susceptibility / coverage are weighted by cell area $a_i$ (EPSG:6933):

$$
\bar{p}_m[a,b] = \frac{\sum_{i \in C_m} a_i\, p_i[a,b]}{\sum_{i \in C_m} a_i},
\qquad
\bar{u}_m = \frac{\sum_{i \in C_m} a_i\, \bar u_i}{\sum_{i \in C_m} a_i},
$$

and likewise for susceptibility and coverage. This is what lets the same dataset, run on
QDGC and on basic_mosaic, produce substantially agreeing type structure.

---

## 5. Parameters (Classification)

All keys live in `config.ini` under `[DEFAULT]` and are set from the **Classification**
setup window; explicit CLI/API overrides win over config.

| Config key | Meaning | Default |
|---|---|---|
| `segmv_geocode_layer` | layer to classify (blank → `basic_mosaic`, else first) | *(blank)* |
| `segmv_k_range` | $k$ range searched by BIC, `min-max` | `2-15` |
| `segmv_transform` | histogram transform: `hellinger` or `clr` | `hellinger` |
| `segmv_coverage_weight` | weight of the standardised coverage feature (`0` disables) | `1.0` |
| `segmv_min_area_m2` | drop cells smaller than this before fitting | `0` |
| `segmv_make_png` | also render fingerprint + type‑map PNGs | `0` |

Histogram bins are inferred from the registered valuation scale
(`[VALID_VALUES] valid_input`, normally `1,2,3,4,5`); there is no bin parameter. The
random seed is fixed at `42` to keep runs reproducible.

> **Pressure filter:** the canonical MESA stack has no pressure column, so the setup
> window hides that control unless `tbl_stacked` actually carries one.

---

## 6. Reading the results in Maps

Under the **Classifications** node, each run offers two views of the same cells:

- **Types** — a categorical map of `cluster_label` (qualitative palette; `no_data` grey).
- **Certainty** — a continuous map of `p_max` on a sequential ramp, showing where type
  boundaries are trustworthy and where cells sit between types. On low‑overlap layers
  this map is uniformly high by construction — see Section 4.4; read **Types** there.

Click a cell for its type, `p_max`, coverage (overlap count), and its top three
(importance × susceptibility) bins with proportions. In the report (and the PNG output),
each type's **fingerprint** — its mean histogram as a small importance × susceptibility
heatmap — is the primary device for explaining what each type *is*.

---

## 7. Choosing a facility

- Want a **fast, reproducible, tuning‑free** map of which sensitivity codes co‑occur?
  Use the **Segment** sub‑stage (signatures) — it runs as part of normal processing.
- Want to discover **types of sensitivity pattern** that the A–E product hides
  (importance‑driven vs susceptibility‑driven, intensity, composition)? Use
  **Classification**, then read the BIC table, the ARI/NMI agreement, and the per‑type
  fingerprints.

See also: [[Method]] · [[Indexes]] · [[Definitions]] · [[Technical]]

---
name: kmeans-clustering-analysis
description: Reusable k-means clustering workflow for tabular data (e.g. watershed attributes) — input checks, feature roles without leakage, rule-based transforms, standardization, redundancy removal, PCA for understanding, choosing k, fitting, robustness check with Ward, evaluation (WCSS, BSS/TSS, silhouette, stability), cluster profiles and maps. Use when asked to group units (basins, sites, customers…) by their features with k-means.
version: 1.1 (2026-12-01; v1.0 kept as SKILL_v1_261201.md)
---

# k-means clustering analysis skill

Goal: group units by their features with k-means, choose k defensibly, and explain what each group is — reproducibly, with no silent choices.

Environment: Python 3.12 with `pandas numpy scikit-learn scipy matplotlib` (+ `geopandas pyogrio` for maps).
Example: `uv run -q --python 3.12 --with pandas,numpy,scikit-learn,scipy,matplotlib python script.py`.
Every script starts with a docstring (what, how to run, inputs, outputs). Outputs are dated (`<verb>_<object>_<YYMMDD>`) and never overwritten: a redrawn figure or re-run table gets a `b`, `c`… suffix, and drafts are listed for deletion once the final version is accepted.

## 1. Check the input

- One row per unit; a unique ID column (read IDs as strings, keep leading zeros).
- Report rows, columns, units (from the data dictionary), missing values and placeholder codes (e.g. −999) per column.
- No duplicate units. For nested units (e.g. gauges inside larger gauged basins), keep one per group (e.g. the largest per region code). **If the data has no field or geometry to detect nesting, say "nesting not checked" in the report** rather than assuming it away.
- Do not silently drop rows — list what was removed and why.

## 2. Assign each variable a role (no leakage)

Write a table of every candidate variable with its role:

| Role | What | Use |
|---|---|---|
| Feature | static descriptors: climate, terrain, soil, land cover | builds the clusters |
| Response | observed or **model-derived** outcomes (runoff, base-flow index, overland-flow shares, contact time…) | describes clusters afterwards only |
| Describer | human management (fertilizer, dams, irrigation, roads) — unless the goal is grouping by human impact | describes clusters afterwards only |
| Excluded | ready-made labels or scores from other analyses; IDs | not used |

Give meaning · unit · source · role · reason for each.

## 3. Transform (rule, not judgement)

- Compute skewness of each feature. **Log-transform (log10) only if skew > 1 and the log reduces |skew|.** If the column has zeros, add an offset of half its smallest positive value; otherwise no offset.
- Report skew before and after for every transformed variable, and list skewed variables you did not transform (and why).
- Combine shares that belong together (e.g. woody + emergent wetland → wetland %).
- If shares add up to ~100 % (composition), drop one of them or accept one redundant direction (a PC with ~0 % variance).

## 4. Remove redundancy

- Compute Pearson r on the **transformed** values (z-scoring does not change r; logging does).
- Write the features in a **single priority list** (between groups: climate → terrain → soil → land cover; inside a group: the more interpretable or more commonly used variable first).
- Go down the list and **keep a feature only if |r| ≤ 0.85 with every feature already kept.** This also handles a feature that appears in several pairs.
- Save the dropped features with the r and the partner they lost to.

## 5. Standardize

- z-score every kept feature (`StandardScaler`) so each counts equally in the distance. Save the fitted scaler (means, SDs).
- k-means on unscaled data is wrong: the variable with the largest units dominates.

## 6. PCA — to understand, not as the clustering input

- Fit PCA on the standardized features.
- Scree plot (bars = % variance per PC, line = cumulative, guides at 80 / 90 %).
- Loadings heatmap for PC1–PC6 (signed colour, % contribution = loading² × 100).
- Name each of the first PCs from its top 3 loadings (e.g. "mountains vs plains").
- If many PCs are needed for 80 %, say so: the data has no few strong directions and clusters will overlap.

## 7. Choose k

- For k = 2…15: k-means WCSS (elbow; also the % WCSS drop per extra cluster), k-means silhouette, Ward silhouette, BSS/TSS.
- **k-means decides:** pick the first local k-means silhouette peak where the elbow's % drop levels off. Skip k = 2 unless two groups answer the question. Ward is only a check — report its own best k, but don't let it override.
- If two k are close, prefer the smaller and more interpretable one, and say so.
- **If every silhouette is below 0.25, report the clusters as "soft regions with overlapping edges"**, not distinct types.

## 8. Fit k-means

```python
from sklearn.cluster import KMeans
from sklearn.preprocessing import StandardScaler
import joblib
scaler = StandardScaler().fit(df[features]); X = scaler.transform(df[features])
km = KMeans(n_clusters=k, n_init=20, random_state=42).fit(X)
labels = km.labels_ + 1                                  # clusters 1..k
joblib.dump({"scaler": scaler, "kmeans": km, "features": features}, "fit_kmeans_<YYMMDD>.joblib")
```

- Fixed seed, `n_init ≥ 20`. Save labels with the ID, plus the fitted scaler and model.

## 9. Check robustness with a second method

- Ward hierarchical clustering with the same k on the same X.
- Renumber Ward clusters to the best-matching k-means clusters (Hungarian assignment on the cross-table), so colours match.
- Report the cross-table **after renumbering**, % of units in the same cluster (overall and per cluster), and the adjusted Rand index (ARI). Map or list where the two disagree.

## 10. Evaluate

- WCSS per cluster and per unit (lower = tighter), total WCSS.
- **TSS = sum of squared z-values over all units and features; BSS = TSS − WCSS; BSS/TSS = 1 − WCSS/TSS** (% of variation explained by the clusters; higher = better).
- Silhouette (overall, per cluster, % of units with negative silhouette).
- Name the tightest and loosest clusters.
- No train/test split is needed for k (no labels). Optional: stability — re-cluster 20 random 80 % subsamples and report the ARI with the full labels (mean, min).

## 11. Interpret

- Per cluster: median of each feature (original units) and the z-score profile (cluster mean in SD units).
- Mean PC score per cluster (which PCs define which cluster); PC1 vs PC2 and PC3 vs PC4 scatter plots coloured by cluster.
- Give each cluster a short descriptive name from its profile (e.g. "Corn Belt: 75 % farmland, flat, shallow water table").
- Describe clusters with the responses and describers held aside in step 2 — this is where the clusters show their meaning.
- For units of special interest: their values next to their cluster median, silhouette, distance to own vs next-nearest centre; flag borderline units (different cluster in k-means vs Ward, or low silhouette).

## 12. Map (spatial data)

- Colour each unit (or its polygon) by cluster; same colours across all figures; mark units of interest.
- Place labels of nearby units at **fixed offsets with leader lines** so they never overlap.
- One comparison per figure, no title, readable legend; look at every figure before reporting and redraw (as a `b` version) if anything is hidden.

## 13. Report and pitfalls

Report: data and selection counts · variable-role table · transforms with skew before/after · dropped correlated features · PCA table + scree + heatmap · k-choice table and plots · cluster sizes and names · Ward comparison (ARI, % same) · WCSS / BSS-TSS / silhouette / stability · cluster profiles · responses by cluster · units of interest · maps · limitations · files.

Pitfalls:
- Unscaled features; skewed features transformed by hand instead of by the rule.
- Responses, model-derived indices or ready-made labels used as features.
- Trusting silhouette alone; letting Ward override the k-means choice; one run without a seed.
- Redundant features double-counting one property.
- Over-interpreting small PCs (< ~3 % variance each).
- pandas ≥ 3: a column created with `""` becomes text, and writing numbers into it fails — build summary rows as dicts, or cast with `str()`.
- Overwriting outputs or dropping rows without listing them.

## Revision notes

**v1.0 → v1.1 (2026-12-01).** v1.0 was applied by an independent AI agent (Claude, fresh session, given only this file and the raw GAGES-II data) to the same 1,771 gauges used in the project; its result was compared with the project's own analysis.

What worked:
- The agent followed all 13 steps and produced a complete, reproducible analysis (scripts with docstrings, dated outputs, every figure checked).
- It found the same main structure as the project: Corn Belt, western mountains, humid forested East, northern wetland/sandy group. The Corn Belt was again the tightest cluster, and all three study basins (Green River, South Skunk, Embarras) fell in it.
- Leakage rules held: runoff and base-flow index were kept aside and then clearly separated the clusters (runoff 18–531 mm/yr by cluster).
- Ward check, evaluation and the optional stability test (mean ARI 0.92) worked as written.

What needed correction (and the fix in v1.1):
1. **Results depended on open choices.** The agent picked 26 features and k = 8 (project: 24 features, k = 5); BSS/TSS 49 % vs 37 %, k-means–Ward ARI 0.48 vs 0.61. → Rules for transforms, redundancy and choosing k made explicit (steps 3, 4, 7) so two analysts get closer answers.
2. **Log transform by hand made one feature worse** (stream density skew −0.04 → −2.03). → Step 3: "skew > 1 and log reduces |skew|", with offset rule and skew reported before/after.
3. **Correlation filter ambiguous** (on raw or transformed values; no rule inside a group; a feature in several pairs). → Step 4: r on transformed values; one priority list; keep a feature only if |r| ≤ 0.85 with all kept ones. Steps 4 and 5 swapped (redundancy before standardizing).
4. **"k supported by both methods" failed** (k-means peak 8, Ward 11; all silhouettes < 0.25). → Step 7: k-means decides, Ward only checks; "soft regions" wording when silhouette < 0.25.
5. **Unclear roles** for model-derived indices (contact time, TOPMODEL shares) and human management data. → Step 2: role table (feature / response / describer / excluded).
6. **Nesting could not be checked** with no nesting field. → Step 1: say "nesting not checked".
7. **Missing details:** BSS/TSS formula, cross-table after renumbering, saving the scaler and model, overlapping map labels, pandas text-column crash, draft handling under "never overwrite". → Added in steps 8–13 and the header.

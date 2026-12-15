# Harmony: Fast, Sensitive, Accurate Integration of Single-Cell Data

**Paper:** Korsunsky, I., Millard, N., Fan, J. *et al.* "Fast, sensitive and accurate integration of single-cell data with Harmony." *Nature Methods* 16, 1289–1296 (2019). [doi:10.1038/s41592-019-0619-0](https://doi.org/10.1038/s41592-019-0619-0)
**Lecture link:** L8 (batch effects). A baseline in the scFM zero-shot evaluation and the scIB benchmarks (Tran 2020, Luecken 2022).
**Keywords:** batch correction, PCA, soft k-means, diversity penalty, theta, mixture of experts, linear correction, LISI, iLISI, cLISI, scalability, over-correction

> **TL;DR.** Harmony works in **PCA space**. It iterates (1) **soft k-means clustering with a diversity penalty** that pushes each cluster to contain cells from all batches, and (2) a **cluster-specific linear correction** that removes batch-specific centroid shifts. It is fast (a million cells on a laptop) and introduced the **LISI** metric.

## 1. Inputs → outputs

| | Content |
|---|---|
| Input | PCA embedding (cells × ~20–50 PCs) + batch covariates (one or several) |
| Output | Corrected embedding (same dimensions), **not** corrected counts |

## 2. Algorithm

Repeat until convergence:

1. **Soft clustering** with objective
$$
\min_{R,Y}\ \sum_{i,k} R_{ki}\lVert z_i - y_k\rVert^2 \;+\; \sigma\sum_{i,k} R_{ki}\log R_{ki} \;+\; \sigma\,\theta\sum_{i,k} R_{ki}\log\frac{O_{ki}}{E_{ki}}
$$
   $R_{ki}$ = soft assignment; entropy term = soft clusters; **diversity penalty** ($O/E$ = observed vs expected batch counts in cluster $k$) penalises clusters dominated by one batch; θ sets its strength.
2. **Mixture-of-experts correction:** for each cluster, fit a linear model of batch effects on cells weighted by $R_{ki}$. Subtract each cell's batch-specific shift, weighted by its soft memberships.

⚖️ **Trade-offs**

| Gain | Cost |
|---|---|
| Very fast, scales to 10⁶ cells; multiple covariates | Corrects only the embedding (no counts for DE) |
| Local (cluster-wise) corrections handle non-uniform batch effects | Large θ forces mixing, so **over-correction** when cell-type composition differs between batches |
| Simple, few hyperparameters | Linear corrections within clusters; depends on PCA quality |

## 3. LISI metric

Local Inverse Simpson's Index: in a perplexity-weighted kNN neighbourhood, $\text{LISI}=1/\sum_b p_b^2$.
- **iLISI** (over batches): effective number of batches nearby; high = good mixing (max = #batches).
- **cLISI** (over cell types): should stay ≈1 (neighbourhoods remain pure).
- ⚖️ Report both: iLISI alone rewards over-correction.

## 4. Evaluation

Cell-line mixtures (Jurkat/293T: known truth), PBMC across technologies (10x 3′/5′), pancreas across platforms, and spatial/cross-modality examples. Compared with MNN Correct, Seurat (MultiCCA), Scanorama, BBKNN and others. Harmony gave the best iLISI/cLISI trade-off and the best runtime/memory.

## 5. Exam-style questions

**Q1 (2 pts).** Explain Harmony's diversity penalty and the risk of setting θ too high.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The penalty term $\sum R\log(O/E)$ increases the objective when a cluster's batch composition deviates from the global expectation, so soft assignments favour batch-diverse clusters. Too-high θ forces mixing even when batches truly contain different cell types, merging distinct populations (over-correction; cLISI rises). **Keywords:** O/E batch diversity (1), over-correction with unequal composition (1).

</details>

**Q2 (1 pt).** Why report cLISI alongside iLISI?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** iLISI rewards mixing and could be maximised by destroying biology. cLISI checks that cell types stay separated. Together they measure the batch-removal vs bio-conservation trade-off. **Keywords:** over-correction (0.5), trade-off (0.5).

</details>

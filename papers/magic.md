# MAGIC: Recovering Gene Interactions from Single-Cell Data by Diffusion

**Paper:** van Dijk, D. *et al.* "Recovering gene interactions from single-cell data using data diffusion." *Cell* 174, 716–729 (2018). [doi:10.1016/j.cell.2018.05.061](https://doi.org/10.1016/j.cell.2018.05.061)
**Lecture link:** L7 (single cell I: dropouts and imputation). Related: Ho, Ji & Ji 2020 imputation benchmark.
**Keywords:** imputation, dropout, data diffusion, Markov matrix, adaptive Gaussian kernel, diffusion time t, kNN graph, gene–gene relationships, EMT, oversmoothing, false positives

> **TL;DR.** scRNA-seq has many **dropouts** (zeros from inefficient capture). MAGIC builds a cell–cell affinity graph, turns it into a **Markov transition matrix** $M$, and **diffuses** expression over it: $X_{\text{imp}} = M^t X$. Each cell's values are replaced by a weighted average over its manifold neighbourhood. This restores gene–gene relationships (e.g. EMT trends) hidden by sparsity, at the risk of **oversmoothing and spurious correlations**.

## 1. Inputs → outputs

| | Shape |
|---|---|
| Input | Cells × genes, library-size normalised, square-root transformed (or log) |
| Intermediate | PCA (≈100 PCs) → distances → affinity $K$ (cells × cells) → Markov $M$ |
| Output | Imputed cells × genes (dense; all genes or selected ones) |

## 2. Algorithm (with computations)

1. **Distances** in PCA space between cells.
2. **Adaptive Gaussian kernel:** bandwidth $\sigma_i$ = distance to the $k_a$-th neighbour, so the kernel adapts to local density:
$$K_{ij} = \exp\!\left(-\left(\frac{d_{ij}}{\sigma_i}\right)^2\right)$$
   symmetrised: $K \leftarrow K + K^\top$.
3. **Row-normalise** into a Markov matrix: $M_{ij}=K_{ij}/\sum_l K_{il}$ (probability of a random-walk step from cell $i$ to $j$).
4. **Diffuse:** $X_{\text{imp}} = M^{t} X$. Larger $t$ means wider neighbourhoods and smoother data.
5. **Choose t:** iterate until the imputed data stop changing much (convergence of successive diffusion steps); typical $t\approx3$ to 6.
6. Optional rescaling to match the original distribution's percentiles.

⚖️ **Trade-offs**

| Gain | Cost |
|---|---|
| Recovers gene–gene co-expression and continuous trends; denoises | **Oversmoothing**: rare populations get blurred into neighbours |
| Simple, few parameters ($k$, $k_a$, $t$) | Induces **false correlations** (genes look co-expressed simply from shared smoothing), so DE p-values on imputed data are invalid |
| Works on large data (graph sparsity) | Graph built on noisy PCA can connect distinct cell types |

## 3. Evaluation in the paper

- Artificial dropout on bulk-like or deeply sequenced data, then recovery of the original values and gene–gene correlations.
- Biological validation: EMT dynamics in breast cancer cells; consistency with FISH and with bulk.
- Compared with other imputation/denoising methods. Independent benchmark (Ho, Ji & Ji 2020): imputation helps some tasks but can **hurt clustering/DE** through oversmoothing.

## 4. Exam-style questions

**Q1 (2 pts).** Describe how MAGIC imputes and the role of t.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Build a kNN affinity graph with an adaptive Gaussian kernel, row-normalise it to a Markov matrix $M$, and multiply the data by $M^t$. Each value becomes a diffusion-weighted average over neighbours. $t$ sets how far information spreads; too large oversmooths. **Keywords:** affinity/kernel (0.5), Markov normalisation (0.5), $M^tX$ (0.5), t trade-off (0.5).

</details>

**Q2 (1.5 pts).** Why should you not run differential-expression tests on MAGIC output?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Imputed values are averages over neighbours, so they are not independent. Variance shrinks and correlations are induced, which inflates test statistics and produces false positives. Use raw counts with count models for DE. **Keywords:** dependence/smoothing (0.75), inflated significance (0.75).

</details>

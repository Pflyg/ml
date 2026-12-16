# Harmony: Fast, Sensitive, Accurate Integration of Single-Cell Data

**Paper:** Korsunsky, I., Millard, N., Fan, J., Slowikowski, K., Zhang, F., Wei, K., Baglaenko, Y., Brenner, M., Loh, P. & Raychaudhuri, S. "Fast, sensitive and accurate integration of single-cell data with Harmony." *Nature Methods* 16, 1289–1296 (2019). [doi:10.1038/s41592-019-0619-0](https://doi.org/10.1038/s41592-019-0619-0)
**Lecture link:** L8 (batch effects). Baseline in the [zero-shot scFM evaluation](papers/scfm-zeroshot.md) and in the scIB benchmarks. Introduced **LISI**, the metric you will be asked to define.
**Keywords:** batch correction, data integration, PCA, soft k-means, diversity penalty, theta, entropy regularisation, observed over expected, mixture of experts, linear correction, iterative, LISI, iLISI, cLISI, inverse Simpson index, perplexity, over-correction, scalability, embedding versus counts

**See also:** [MrVI](papers/mrvi.md) — sample-level comparison at single-cell resolution, not just integration.


> **🧭 EXAM USE.** Harmony is the answer to "name a fast batch-correction method and explain how it avoids over-correcting". Know the two alternating steps, the three terms of the clustering objective, and the definition of LISI including why iLISI alone is not enough.

---

## 1. The problem

Cells measured in different experiments, on different platforms, or from different donors cluster by **batch** rather than by **cell type**, which defeats the purpose of building an atlas. Integration must therefore remove the batch-associated variation while preserving the biological variation — and these two are not cleanly separable, because batches usually also differ in **cell-type composition**.

Three design decisions distinguish integration methods, and Harmony's choices are:

| Decision | Harmony's choice | Consequence |
|---|---|---|
| What to correct | The **PCA embedding**, not the counts | Fast and sufficient for clustering and visualisation, but no corrected expression matrix for differential expression |
| How to correct | **Cluster-specific linear shifts** | Batch effects can differ between cell types, which a single global correction cannot capture |
| How to decide what is batch | **Soft clustering with a diversity penalty** | Clusters are pushed to contain cells from all batches, so shared populations are found before they are corrected |

## 2. The algorithm: two alternating steps

Harmony runs on an existing PCA embedding $Z$ (typically 20–50 components) with one or more batch covariates, and iterates:

### Step 1: maximum-diversity soft clustering

$$
\min_{R,\,Y}\;\; \underbrace{\sum_{i,k} R_{ki}\lVert z_i - y_k\rVert^2}_{\text{(a) fit to centroids}} \;+\; \underbrace{\sigma\sum_{i,k} R_{ki}\log R_{ki}}_{\text{(b) entropy}} \;+\; \underbrace{\sigma\,\theta\sum_{i,k} R_{ki}\log\frac{O_{ki}}{E_{ki}}}_{\text{(c) diversity penalty}}
$$

| Term | Role |
|---|---|
| **(a)** | Ordinary k-means: cells should be close to the centroid of the cluster they are assigned to |
| **(b)** | **Entropy regularisation**, which makes the assignment *soft* — each cell has a distribution over clusters rather than a hard label — with $\sigma$ setting the softness |
| **(c)** | **Diversity penalty**. $O_{ki}$ is the observed number of cells of cell $i$'s batch in cluster $k$; $E_{ki}$ is the number expected if the cluster had the global batch composition. If a cluster is dominated by one batch then $O/E > 1$ for that batch, which raises the objective, so assignments that make clusters batch-diverse are favoured. $\theta$ sets the strength |

🧮 **Reading the ratio.** If 30% of all cells come from batch 1 but a cluster is 90% batch 1, then $O/E = 3$ for that batch and $\log 3 \approx 1.1$ is added per unit of assignment mass, penalising the configuration. If the cluster matches the global composition, $O/E = 1$, $\log 1 = 0$, and no penalty is incurred.

### Step 2: mixture-of-experts linear correction

For each cluster $k$, fit a **linear model of the batch covariates** on the cells, weighted by their soft membership $R_{ki}$, and compute the batch-specific offset. Each cell's correction is the **membership-weighted sum** of the offsets of the clusters it belongs to:

$$
\hat z_i \;=\; z_i \;-\; \sum_k R_{ki}\,\delta_{k,\,b(i)}
$$

where $\delta_{k,b}$ is the estimated shift for batch $b$ in cluster $k$. Because the correction is weighted by soft membership, a cell on the boundary between two clusters receives a blend of their corrections rather than a discontinuous jump.

The two steps repeat until the assignments stop changing.

⚖️ **Why alternate rather than do one pass?** Clustering an uncorrected embedding gives clusters that are partly batch-driven; correcting with those clusters is therefore imperfect; but the corrected embedding gives better clusters, which give a better correction. The alternation is the same logic as expectation-maximisation, and it is why a single linear regression on batch is a much weaker method.

## 3. LISI: the metric Harmony introduced

The **Local Inverse Simpson's Index** measures how mixed a cell's neighbourhood is. For a cell, build a Gaussian-kernel-weighted neighbourhood with a chosen **perplexity** (an effective neighbourhood size), compute the proportion $p_b$ of each category $b$ within it, and take the inverse Simpson index:

$$
\mathrm{LISI} \;=\; \frac{1}{\sum_b p_b^2}
$$

This is the **effective number of categories** present locally: it equals 1 if the neighbourhood is entirely one category and equals $B$ if all $B$ categories are equally represented.

| Variant | Category | Good value | Interpretation |
|---|---|---|---|
| **iLISI** | Batch | **High**, up to the number of batches | Batches are well mixed locally |
| **cLISI** | Cell type | **Low**, close to 1 | Cell types remain locally pure |

⚠️ **The crucial point for exams:** iLISI alone can be maximised by destroying biology — merging all cell types into one blob gives perfect batch mixing. Reporting both and examining the **trade-off** is mandatory, and every later benchmark (scIB, the zero-shot scFM paper) follows this pattern of pairing a mixing metric with a conservation metric.

## 4. Evaluation

| Dataset | Why chosen |
|---|---|
| Jurkat / 293T cell-line mixtures | Known ground truth composition, so over-correction is detectable |
| PBMCs across 10x 3′ and 5′ chemistries | Platform effect with shared cell types |
| Pancreatic islets across platforms and donors | The standard hard case: strong batch effects, many related endocrine cell types |
| Cross-modality and spatial examples | Generality |

**Baselines:** MNN Correct, Seurat (multi-CCA), Scanorama, BBKNN and others. Harmony gave the best iLISI/cLISI trade-off with by far the lowest runtime and memory, scaling to roughly a million cells on a laptop.

## 5. Limitations

- **Embedding only.** There is no corrected count matrix, so differential expression must be done on the raw data with batch as a covariate, not on Harmony output.
- **Over-correction when composition differs.** If a cell type is present in only some batches, the diversity penalty pushes toward mixing that cannot be achieved without merging distinct populations. A high $\theta$ makes this worse.
- **Linear corrections within clusters.** Non-linear, gene-specific batch effects are only approximated.
- **Depends on the input PCA.** If the embedding is dominated by batch, the first clustering step starts badly; highly variable gene selection upstream also matters, and if that selection was done across all batches it is a mild leak.
- **Hyperparameters.** $\theta$, $\sigma$, the number of clusters and the number of PCs all affect the result; defaults are usually used, which is realistic but means reported comparisons may be tuning-limited.
- **LISI depends on perplexity** and on the number of batches, so values are not comparable across datasets.

## 6. Exam-style questions

**Q1.** What does Harmony correct, and what does it not produce?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Harmony operates entirely in a low-dimensional embedding, taking a principal component representation of the cells, typically twenty to fifty components, together with one or more batch covariates, and returning a corrected embedding of the same dimensions in which batch-associated shifts have been removed. It does not produce a corrected expression matrix, so there are no batch-corrected counts or normalised expression values that could be used for downstream differential expression; such analyses must instead be performed on the original data with batch included as a covariate in the statistical model. The corrected embedding is appropriate for clustering, nearest-neighbour graphs, visualisation and trajectory inference.

**Grading keywords:** corrects the PCA embedding given batch covariates, returns a corrected embedding (0.75); no corrected counts, so DE must use raw data with batch as covariate (0.75).

</details>

**Q2.** Name the two alternating steps.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The first step is a maximum-diversity soft clustering of the cells in the current embedding, in which cells receive a distribution over clusters rather than a hard assignment and the objective includes a penalty that discourages clusters dominated by a single batch. The second step is a mixture-of-experts linear correction, in which a linear model of the batch covariates is fitted separately within each cluster, weighted by the cells' soft memberships, and each cell is then shifted by the membership-weighted combination of the batch offsets of the clusters it belongs to. The two steps alternate until the assignments stop changing, so that better clusters give a better correction and the corrected embedding in turn gives better clusters.

**Grading keywords:** soft clustering with diversity penalty (0.5); cluster-wise weighted linear batch correction applied by soft membership (0.75); alternation until convergence with the reason (0.25).

</details>

**Q3.** Define LISI and state the two variants.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The local inverse Simpson's index is computed for each cell by forming a kernel-weighted neighbourhood of a chosen perplexity, computing the proportion of each category among those neighbours, and taking the reciprocal of the sum of the squared proportions, which yields the effective number of categories present locally: it equals one when the neighbourhood contains a single category and equals the total number of categories when they are equally represented. The integration variant, iLISI, uses batch as the category and should be high, approaching the number of batches, indicating that batches are locally well mixed. The cell-type variant, cLISI, uses cell-type labels as the category and should be close to one, indicating that cell types remain locally pure despite the mixing of batches.

**Grading keywords:** kernel neighbourhood with perplexity, inverse of summed squared proportions (0.75); interpretation as effective number of categories with its range (0.25); iLISI high for batch, cLISI near one for cell type (0.5).

</details>

**Q4.** Explain the diversity penalty term, including what O and E are.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The penalty is a sum over cells and clusters of the soft assignment weight multiplied by the logarithm of the ratio of an observed to an expected count. The observed quantity is the number of cells from a given cell's batch that are currently assigned to a given cluster, and the expected quantity is the number that would be there if that cluster had the same batch composition as the dataset as a whole. When a cluster is dominated by one batch the ratio exceeds one for that batch, its logarithm is positive, and the objective increases, so configurations in which clusters contain cells from all batches in roughly global proportions are favoured; when a cluster matches the global composition the ratio is one and no penalty is incurred. The parameter theta multiplies this term and therefore sets how strongly diversity is enforced relative to simply placing cells near their centroids.

**Grading keywords:** O is observed batch count in the cluster, E is expected under the global composition (0.75); ratio above one raises the objective, so batch-diverse clusters are favoured (0.5); theta scales the term (0.25); ratio of one gives no penalty (0.25).

</details>

**Q5.** Why does the correction use soft rather than hard cluster membership?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Batch effects differ between cell types, which is why the correction is estimated separately within each cluster, but cell types are not discrete in single-cell data: many cells lie on continua, such as differentiation trajectories or activation gradients, and sit between cluster centroids. With hard assignments such a cell would receive the correction of whichever cluster it was arbitrarily assigned to, so two neighbouring cells on either side of a boundary would be shifted in different directions, introducing artificial discontinuities into the embedding and potentially splitting a continuous population. Weighting each cell's correction by its soft membership blends the offsets of the clusters it partially belongs to, so the correction varies smoothly across the embedding and continuous structure is preserved.

**Grading keywords:** batch effects are cell-type specific hence cluster-wise estimation (0.5); cells lie on continua between clusters (0.5); hard assignment creates discontinuities and can split populations, soft blending is smooth (0.75).

</details>

**Q6.** Why must cLISI be reported alongside iLISI?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The integration index rewards local mixing of batches, and it can be driven to its maximum by a method that destroys biological structure entirely: if every cell type is merged into a single homogeneous cloud then every neighbourhood contains all batches in global proportions and the index is perfect, even though the result is useless. The cell-type index guards against exactly this by measuring whether neighbourhoods remain pure with respect to cell identity, so a method is only credited with good integration if it achieves batch mixing while keeping that index near one. Reporting both therefore exposes the trade-off between batch removal and biological conservation rather than letting a method optimise one at the other's expense, which is the pattern every subsequent integration benchmark has followed.

**Grading keywords:** iLISI is maximised by merging everything, an unusable solution (0.75); cLISI checks cell-type purity (0.5); the pair exposes the removal-versus-conservation trade-off, now standard (0.5).

</details>

**Q7.** Under what composition conditions does Harmony over-correct, and how would you detect it?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Over-correction occurs when the batches genuinely differ in cell-type composition, for example when a rare population is present in one donor and absent in another, or when a treated sample contains a cell state that the control does not. The diversity penalty measures a cluster's batch composition against the global composition and therefore treats a cluster containing cells from only one batch as evidence of a batch effect, when in that situation it is evidence of real biology; raising theta strengthens this pressure and makes the problem worse. Detection requires looking at both sides of the trade-off rather than at mixing alone: a high batch index combined with a cell-type index rising above one, or a fall in the adjusted Rand index and normalised mutual information against trusted labels, indicates that mixing was bought with biology. Practical diagnostics are to check that known marker genes still separate the populations after correction, to deliberately hold out a cell type that exists in only one batch and verify that it is not absorbed into its neighbours, and to compare against the uncorrected embedding so that the cost of correction is visible, as well as to vary theta and watch where conservation metrics begin to fall.

**Grading keywords:** unequal cell-type composition across batches, including rare or condition-specific populations (0.75); the penalty misreads real biology as batch, worsened by high theta (0.5); detect via paired mixing and conservation metrics, marker checks, single-batch holdout, theta sweep (0.75).

</details>

**Q8.** Compare Harmony with scVI as integration strategies.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Harmony is a post-hoc geometric method: it takes an existing principal component embedding and removes batch-associated shifts by alternating soft clustering with cluster-wise linear corrections, so it is extremely fast, scales to around a million cells, handles several covariates, and makes no distributional assumptions, but it returns only a corrected embedding and cannot provide corrected expression, uncertainty, or a generative model. scVI is a probabilistic generative model that works on raw counts, modelling them with a zero-inflated negative binomial whose rate is produced by a decoder conditioned on both a latent cell state and the batch label, so batch is explained away in the decoder and the latent space is encouraged to be batch-free; this gives denoised expression, posterior uncertainty, principled differential expression through Bayes factors and the ability to transfer to new data, at the cost of substantially greater compute, hyperparameters such as latent dimension and network depth, and the need to retrain per dataset. Both can over-correct when cell-type composition differs between batches, Harmony through its diversity penalty and scVI because the Kullback-Leibler pressure makes it cheap to absorb variation into the batch term, so both require reporting mixing and conservation metrics together.

**Grading keywords:** Harmony post-hoc on embedding, fast, no counts or uncertainty (0.75); scVI generative on raw counts with ZINB and batch-conditioned decoder, giving denoising, uncertainty and DE at higher cost (0.75); both can over-correct under unequal composition (0.5).

</details>

**Q9.** Design an experiment to measure how much biology a given integration costs.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** I would construct a controlled setting in which the truth is known by taking a single well-annotated dataset and splitting it artificially into pseudo-batches, applying a simulated batch effect of known magnitude, and additionally removing a chosen cell type entirely from one pseudo-batch so that composition differs by construction. Integration is then run at a range of correction strengths, varying theta for Harmony and the corresponding capacity for other methods, and at each strength I would record a mixing metric and a conservation metric together, specifically the integration local inverse Simpson index alongside the cell-type index, plus the adjusted Rand index and normalised mutual information against the known labels, and the silhouette width with respect to cell type. The decisive read-out is the curve of conservation against mixing, which shows the price of each increment of batch removal and locates the point beyond which conservation collapses; I would also verify directly that the cell type held out of one pseudo-batch has not been absorbed into a neighbouring cluster, and check that canonical marker genes still distinguish the populations in the corrected space. Every configuration would be repeated over several seeds and compared against the uncorrected embedding as a floor and against the artificially unbatched original as a ceiling, so that the cost is expressed relative to both.

**Grading keywords:** pseudo-batches from one annotated dataset with a simulated effect and deliberately unequal composition (0.75); sweep correction strength, record mixing and conservation jointly with named metrics (0.75); the conservation-versus-mixing curve as the read-out, plus holdout and marker checks (0.5); seeds, with uncorrected floor and original ceiling (0.5).

</details>

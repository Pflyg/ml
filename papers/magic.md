# MAGIC: Recovering Gene Interactions by Data Diffusion

**Paper:** van Dijk, D., Sharma, R., Nainys, J., Yim, K., Kathail, P., Carr, A. J., Burdziak, C., Moon, K. R., Chaffer, C. L., Pattabiraman, D., Bierie, B., Mazutis, L., Wolf, G., Krishnaswamy, S. & Pe'er, D. "Recovering gene interactions from single-cell data using data diffusion." *Cell* 174, 716–729 (2018). [doi:10.1016/j.cell.2018.05.061](https://doi.org/10.1016/j.cell.2018.05.061)
**Lecture link:** L7 (single cell I: dropouts and imputation). Independent benchmark: Ho, Ji & Ji (2020). Contrast [scVI](papers/scvi.md), which models dropout rather than smoothing it away.
**Keywords:** imputation, dropout, technical zeros, biological zeros, data diffusion, Markov transition matrix, random walk, adaptive Gaussian kernel, alpha-decay, bandwidth, k nearest neighbours, diffusion time t, powering the operator, manifold, gene-gene correlation, EMT, oversmoothing, false correlations, invalid differential expression

**Recent (2025–26):** [single-cell epigenome foundation models](papers/scatac-foundation-models.md).


> **🧭 EXAM USE.** MAGIC is the canonical "smoothing" imputation method. Know the four computational steps, the role of $t$, and above all **why you must never run differential expression on MAGIC output** — that is the standard exam question.

---

## 1. The problem: what a zero means

A single-cell count matrix is mostly zeros. Those zeros have two very different origins:

| Kind | Cause | Should it be imputed? |
|---|---|---|
| **Technical zero (dropout)** | The transcript was present but not captured, reverse-transcribed or sequenced; capture efficiency is roughly 10–30% | Yes — the true value is non-zero |
| **Biological zero** | The gene is genuinely not expressed in that cell | No — imputing it invents expression |

Nothing in the data distinguishes them for an individual entry, which is the central difficulty. The consequence is that **gene–gene relationships are destroyed**: two genes that are perfectly co-expressed across a continuum appear nearly uncorrelated because in most cells at least one of them was dropped. MAGIC's stated goal is recovering those relationships, not reconstructing individual values.

**MAGIC's assumption.** Cells lie on a low-dimensional **manifold** — a continuous surface in expression space traced out by biological processes such as differentiation. Cells that are near one another on this manifold are in nearly the same biological state, so their expression can be **shared**: averaging over a cell's manifold neighbourhood recovers what a deeply sequenced version of that cell would have looked like.

## 2. The algorithm, step by step

### Step 1: distances on the manifold
Library-size normalise, square-root (or log) transform, reduce to about 100 principal components, and compute Euclidean distances between cells in that space. PCA is used because distances in the raw, sparse, high-dimensional space are dominated by noise.

### Step 2: the adaptive kernel
Convert distances to affinities with a Gaussian kernel whose **bandwidth adapts to local density**:

$$
K_{ij} \;=\; \exp\!\left(-\left(\frac{d_{ij}}{\sigma_i}\right)^{2}\right), \qquad \sigma_i = d(i,\, k_a\text{-th nearest neighbour of } i)
$$

then symmetrise, $K \leftarrow K + K^{\top}$.

⚖️ **Why adaptive?** A fixed bandwidth would give cells in dense regions hundreds of effective neighbours and cells in sparse regions almost none, so rare populations would be left un-imputed while common ones were over-smoothed. Setting $\sigma_i$ from each cell's own $k_a$-th neighbour equalises the effective neighbourhood size. The published version additionally uses an **alpha-decay** kernel, which truncates the tails more sharply than a Gaussian so that very distant cells contribute essentially nothing.

### Step 3: the Markov operator
Row-normalise the affinity matrix:
$$
M_{ij} \;=\; \frac{K_{ij}}{\sum_{l} K_{il}}
$$
Each row is now a probability distribution: $M_{ij}$ is the chance that a random walker standing on cell $i$ steps to cell $j$. $M$ is the **diffusion operator**.

### Step 4: diffuse
$$
X_{\text{imputed}} \;=\; M^{t}\,X
$$

Powering the operator corresponds to taking $t$ random-walk steps, so $(M^t)_{ij}$ is the probability of reaching cell $j$ from cell $i$ in $t$ steps. Each cell's imputed expression is therefore a weighted average over a neighbourhood whose radius grows with $t$.

🧮 **Worked intuition for $t$.** With $t=1$ a cell borrows only from its immediate neighbours, which barely reduces noise. With $t=3$ it borrows from neighbours-of-neighbours, pooling perhaps a few hundred cells' worth of counts, which is usually enough to recover a smooth trend. With $t=20$ the walk has spread across the whole manifold and every cell converges toward the dataset mean — the matrix becomes nearly rank-one and all structure is lost. **Choosing $t$:** the authors increase $t$ until successive imputations stop changing appreciably (a Procrustes-style convergence criterion), typically landing at $t \approx 3$–6.

An optional final rescaling maps the imputed values back onto the percentiles of the original distribution, so that the output has a comparable dynamic range.

## 3. The trade-off, stated precisely

| Gain | Cost |
|---|---|
| Gene–gene correlations and continuous trends are restored, often dramatically | **Oversmoothing**: a rare population with few cells is averaged into its neighbours and can disappear |
| Denoises without a parametric model of the noise | **Induced correlations**: any two genes become correlated simply because both were smoothed with the same operator |
| Few parameters ($k$, $k_a$, $t$), fast on large data via sparsity | **Dependence between cells**: imputed cells are no longer independent observations |
| Model-free, so no distributional assumption to violate | Biological zeros are filled in just as readily as technical ones |

### Why differential expression on MAGIC output is invalid

This deserves its own statement because it is the question most likely to be asked.

1. **Variance is artificially reduced.** Averaging $n$ roughly independent cells shrinks the variance of the mean by about $1/n$, so the within-group spread used as the denominator of any test statistic is far too small, and the statistic is inflated.
2. **Observations are no longer independent.** Every statistical test assumes independent samples within a group; after diffusion each cell's value is a weighted average overlapping with its neighbours', so the effective sample size is much smaller than the number of cells, and the degrees of freedom are wrong.
3. **Correlations are induced, not discovered.** Two genes smoothed by the same operator acquire correlation from the smoothing itself, so apparent co-expression is partly an artefact of the procedure.

**The consequence:** p-values from MAGIC output are meaningless and essentially always "significant". Differential expression must be run on **raw counts with a count model**, and MAGIC output reserved for visualisation and for examining gene–gene relationships qualitatively. The independent benchmark by Ho, Ji and Ji reports exactly this pattern: imputation helps some tasks and actively harms clustering and differential expression.

## 4. Evaluation in the paper

- **Artificial dropout.** Take deeply sequenced or bulk-like data, simulate dropout by random downsampling, run MAGIC, and measure recovery of the original values and, more importantly, of the original gene–gene correlation structure.
- **Biological validation.** Epithelial-to-mesenchymal transition in breast cancer cells, where MAGIC recovers a continuous trajectory and the expected co-expression relationships between EMT regulators that are invisible in the raw data; consistency with single-molecule FISH and with bulk measurements.
- **Comparison** against other imputation and denoising methods of the time.

## 5. Limitations

- Oversmoothing of rare populations and of sharp boundaries.
- Invalid for any downstream inference that assumes independence (differential expression, most statistical testing).
- The graph is built from noisy PCA, so an incorrect neighbour, for instance a doublet or a cell from another batch, propagates its expression into its neighbours.
- **Batch effects are diffused too**: if the graph connects cells across batches, batch signal is spread; if it does not, batches are smoothed separately and their differences are reinforced.
- Does not distinguish technical from biological zeros, so it imputes both.
- The number of diffusion steps is chosen by a convergence heuristic rather than by any external criterion.

## 6. Exam-style questions

**Q1.** Distinguish technical from biological zeros and say why it matters for imputation.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A technical zero, or dropout, arises when a transcript was present in the cell but was not captured, reverse transcribed or sequenced, which is common because capture efficiency in droplet protocols is only on the order of ten to thirty per cent; the true value is non-zero and recovering it is legitimate. A biological zero arises because the gene is genuinely not transcribed in that cell, so the measured value is correct and filling it in invents expression that does not exist. The distinction matters because no information in a single matrix entry reveals which kind of zero it is, so any imputation method necessarily fills in both, which means that imputed values for genes that are truly off in a population are fabricated and can create the appearance of expression where there is none.

**Grading keywords:** technical zero defined with capture efficiency (0.5); biological zero defined as genuinely unexpressed (0.5); indistinguishable per entry, so imputation fills both and can fabricate expression (0.5).

</details>

**Q2.** Describe the four steps of MAGIC.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** First, the data are library-size normalised and transformed, reduced to around one hundred principal components, and Euclidean distances between cells are computed in that reduced space, because distances in the raw sparse space are dominated by noise. Second, distances are converted into affinities with a Gaussian kernel whose bandwidth for each cell is set by the distance to that cell's k-a-th nearest neighbour, making the kernel adaptive to local density, and the resulting matrix is symmetrised. Third, the affinity matrix is row-normalised so that each row sums to one, turning it into a Markov transition matrix whose entries give the probability that a random walker on one cell steps to another. Fourth, the data matrix is multiplied by the t-th power of that operator, so each cell's imputed expression becomes a diffusion-weighted average over the neighbourhood reachable in t random-walk steps; an optional final step rescales the output to the percentiles of the original distribution.

**Grading keywords:** PCA distances (0.25); adaptive Gaussian kernel with k-a-th neighbour bandwidth, symmetrised (0.5); row normalisation to a Markov matrix with the random-walk interpretation (0.5); multiplication by M to the power t (0.5); optional rescaling (0.25).

</details>

**Q3.** What is the role of t and what happens if it is too large?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The parameter t is the number of random-walk steps taken over the cell graph, and it therefore sets the radius of the neighbourhood over which each cell's expression is averaged: a small t borrows only from immediate neighbours and barely reduces noise, while a larger t pools information from a progressively wider region of the manifold and recovers smooth trends. If t is too large the walk spreads across the entire graph, so every cell's imputed profile converges toward the global mean, the matrix becomes nearly rank one and all biological structure is destroyed; intermediate structure such as rare populations disappears well before that limit. The authors select t by increasing it until successive imputed matrices stop changing appreciably, which in practice gives values of roughly three to six.

**Grading keywords:** t is the number of diffusion steps setting the averaging radius (0.75); too large converges to the global mean, destroying structure, rare populations first (0.5); selection by convergence of successive imputations, typically 3 to 6 (0.5).

</details>

**Q4.** Why is the kernel bandwidth made adaptive?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Cell density varies enormously across a single-cell dataset, because abundant cell types occupy dense regions of the manifold while rare types and transitional states occupy sparse ones. A single fixed bandwidth would therefore give each cell in a dense region a very large effective neighbourhood, over-smoothing it, while giving a cell in a sparse region almost no neighbours at all, leaving it essentially un-imputed, which is the opposite of what is wanted since sparse regions are exactly where the data are weakest. Setting each cell's bandwidth from the distance to its own k-a-th nearest neighbour equalises the effective number of contributing neighbours across the dataset, so imputation strength is comparable everywhere; the published implementation additionally truncates the kernel tails with an alpha-decay so that very distant cells contribute essentially nothing.

**Grading keywords:** density varies across the manifold (0.5); fixed bandwidth over-smooths dense and under-smooths sparse regions (0.75); per-cell bandwidth from the k-a-th neighbour equalises neighbourhood size, plus alpha-decay truncation (0.5).

</details>

**Q5.** Explain in full why differential expression must not be run on MAGIC output.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** There are three distinct reasons and all of them are fatal. First, each imputed value is an average over many cells, and averaging reduces variance roughly in inverse proportion to the number of cells pooled, so the within-group variability that forms the denominator of any test statistic is far smaller than the true biological variability and the statistic is correspondingly inflated. Second, statistical tests assume that observations within a group are independent, but after diffusion neighbouring cells are weighted averages over overlapping neighbourhoods and are therefore strongly dependent, so the effective sample size is much smaller than the number of cells and the degrees of freedom used by the test are wrong. Third, smoothing with a shared operator induces correlation between genes that were not correlated beforehand, so apparent co-expression and apparent group differences can be artefacts of the procedure itself. The combined effect is that p-values computed on imputed data are meaningless and almost everything appears significant; differential expression must instead be performed on raw counts with an appropriate count model, with imputed values reserved for visualisation and qualitative inspection of gene-gene relationships.

**Grading keywords:** variance shrinkage from averaging inflates the statistic (0.75); loss of independence, wrong effective sample size and degrees of freedom (0.75); induced correlations from shared smoothing (0.5); conclusion: use raw counts with a count model, imputation for visualisation (0.5).

</details>

**Q6.** How does MAGIC's treatment of dropout differ from scVI's?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** MAGIC treats dropout as a problem to be repaired in the data: it constructs a graph of cells, builds a Markov diffusion operator from it and replaces each cell's expression by a weighted average over its manifold neighbourhood, producing a dense, smoothed matrix in which the original counts have been overwritten. scVI treats dropout as part of the measurement process to be modelled rather than repaired: it keeps the raw counts as the observed data and specifies a zero-inflated negative binomial likelihood in which the negative binomial accounts for overdispersed sampling and the zero-inflation term gives an additional probability of an unobserved transcript, with a latent library size absorbing depth, so denoised expression is obtained as a posterior expectation rather than by editing the matrix. The practical difference is that scVI retains the raw data and the uncertainty, which permits principled differential expression through posterior comparisons, whereas MAGIC's output is a point estimate with artificially reduced variance and induced dependence between cells, and therefore cannot support inference.

**Grading keywords:** MAGIC repairs the data by neighbourhood averaging, overwriting counts (0.75); scVI models counts with ZINB plus latent library size, denoising as a posterior expectation (0.75); consequence for valid inference (0.5).

</details>

**Q7.** A collaborator runs MAGIC before clustering and finds that a rare cell type has vanished. Explain and propose a remedy.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Diffusion averages each cell with the cells reachable from it in t steps on the graph, and a rare population consists of few cells that are necessarily surrounded by the abundant populations nearest to them in the embedding, so most of the averaging mass for those cells comes from outside the population; after a few steps their distinctive expression has been diluted toward that of their neighbours and they no longer separate in clustering. The problem is worsened if the graph was built with a large number of neighbours, if t was set high, or if the principal component space used for distances was itself dominated by the abundant populations so that the rare cells were not well separated to begin with. The remedy is to identify populations before smoothing rather than after: cluster on the unsmoothed data, or at least verify the clustering there, reduce t and the neighbour count, check the number of principal components so that rare structure is retained, and in general use MAGIC only to visualise and examine gene relationships within an already-established clustering rather than as a preprocessing step for identifying populations.

**Grading keywords:** averaging mass comes mainly from surrounding abundant cells, diluting the rare profile (0.75); aggravated by large k, large t and a PCA space dominated by abundant cells (0.5); cluster on unsmoothed data, reduce t and k, use MAGIC downstream of clustering (0.75).

</details>

**Q8.** How do batch effects interact with MAGIC, and what should be done about it?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** MAGIC propagates whatever the graph connects, so its behaviour depends entirely on whether the cell graph bridges batches. If cells from different batches are intermixed in the embedding, each cell is averaged with cells from other batches and batch-specific expression is spread across them, which blurs the batch effect in a way that resembles correction but is uncontrolled and also mixes genuine biological differences between samples. If batches are separated in the embedding, which is the usual situation without correction, each batch is smoothed within itself, so the within-batch noise that previously masked the between-batch difference is removed and the batch effect is reinforced and made to look highly consistent. In either case the result is misleading, so batch correction must be performed before building the graph, for instance by running Harmony or scVI and computing distances in the corrected embedding, after which MAGIC can be applied with a graph that reflects biology rather than provenance; the imputed output still must not be used for any statistical comparison between batches or conditions.

**Grading keywords:** diffusion propagates whatever the graph connects (0.5); intermixed batches get uncontrolled blending of batch and biology (0.5); separated batches get within-batch smoothing that reinforces the batch effect (0.5); correct batch first, build the graph on the corrected embedding, still no inference (0.5).

</details>

**Q9.** Design an evaluation that would establish whether MAGIC recovers real gene–gene relationships rather than creating them.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The evaluation needs a ground truth for the relationship that is independent of the smoothing. I would start from data where the true correlation structure is known, for instance deeply sequenced cells or matched bulk measurements of the same population, simulate dropout by downsampling to realistic capture efficiency, run MAGIC, and ask whether the recovered gene-gene correlations match those of the original deep data rather than merely being high; the key quantity is agreement with the truth, since a method that inflates all correlations would score well on magnitude alone. The decisive control is a negative one: permute the expression of one gene across cells, destroying any real relationship while preserving its marginal distribution, then run the identical pipeline and measure the correlation MAGIC produces between that permuted gene and others, which quantifies how much correlation the diffusion operator manufactures by itself and provides the null against which real recoveries must be judged. I would complement this with an orthogonal experimental measurement of co-expression in the same system, such as single-molecule FISH for a handful of gene pairs or protein-level measurement, since those are unaffected by the computational procedure, and I would repeat the whole analysis across values of t to show where recovered correlation stops tracking the truth and starts tracking the smoothing.

**Grading keywords:** downsample deeply sequenced or bulk-matched data and compare with the known correlation structure, not with magnitude alone (0.75); permutation negative control to quantify manufactured correlation as a null (0.75); orthogonal experimental validation such as smFISH (0.5); sweep t to locate where recovery becomes artefact (0.5).

</details>

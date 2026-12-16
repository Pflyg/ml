# CIBERSORT: Robust Enumeration of Cell Subsets from Bulk Expression

**Paper:** Newman, A. M., Liu, C. L., Green, M. R., Gentles, A. J., Feng, W., Xu, Y., Hoang, C. D., Diehn, M. & Alizadeh, A. A. "Robust enumeration of cell subsets from tissue expression profiles." *Nature Methods* 12, 453–457 (2015). [doi:10.1038/nmeth.3337](https://doi.org/10.1038/nmeth.3337)
**Lecture link:** L6 ("Zoom in on CIBERSORT"). Successor: [CIBERSORTx](papers/cibersortx.md). Benchmarked in the [deconvolution review](papers/deconvolution-benchmark.md).
**Keywords:** deconvolution, bulk RNA-seq, microarray, signature matrix, LM22, 547 genes, 22 leukocyte subsets, nu-SVR, support vector regression, epsilon-insensitive loss, support vectors, linear mixture model, non-negative, sum to one, RMSE, Pearson, permutation p-value, unknown content, collinearity, condition number, linear space, flow cytometry

> **🧭 EXAM USE.** The canonical reference-based deconvolution method. Know the mixture equation, why nu-SVR beats least squares, why the data must be in linear space, and the three things that break it (missing cell types, reference mismatch, unequal RNA content per cell).

---

## 1. The problem and the model

Bulk RNA from a tissue is a mixture: each cell contributes transcripts in proportion to how many cells of its type are present and how much RNA each contributes. The deconvolution model is therefore **linear and additive**:

$$
m \;=\; B f \;+\; \varepsilon
$$

| Symbol | Meaning | Shape |
|---|---|---|
| $m$ | the bulk mixture profile | genes × 1 |
| $B$ | the **signature matrix**: expression of each marker gene in each purified cell type | genes × cell types |
| $f$ | the unknown **fractions** to be estimated, non-negative and summing to 1 | cell types × 1 |
| $\varepsilon$ | noise, plus the contribution of any cell type not in $B$ | genes × 1 |

**LM22**, the signature matrix shipped with the method, contains **547 genes × 22 human leukocyte subsets** (naive and memory B cells, seven T-cell subsets, NK cells, monocytes, macrophage polarisation states M0/M1/M2, dendritic cells, mast cells, eosinophils, neutrophils). It was built from purified-population microarray data with marker genes selected to be differentially expressed between subsets.

### Why the problem is hard

Three properties of $B$ make naive solution fail:

1. **Collinearity.** Closely related subsets — resting versus activated memory CD4 T cells, M1 versus M2 macrophages — have nearly parallel columns, so the system is **ill-conditioned**: tiny changes in $m$ swing $f$ wildly between the two.
2. **Unknown content.** In a tumour, most RNA comes from malignant cells that are **not a column of $B$** at all, so the residual is not small noise but a large systematic term.
3. **Outlier genes.** A handful of genes behave unexpectedly (cross-hybridisation, platform artefacts, genes regulated by the microenvironment), and squared-error fitting lets them dominate.

## 2. The method: nu-support vector regression

CIBERSORT solves for $f$ with **nu-SVR**, a regression analogue of the support vector machine.

**The loss.** SVR uses an **epsilon-insensitive loss**: residuals smaller than $\varepsilon$ cost nothing, and residuals beyond it are penalised **linearly**, not quadratically. The objective also includes an $L_2$ penalty on the coefficients.

$$
\min_{f}\;\; \tfrac12\lVert f\rVert^2 \;+\; C\sum_g L_\varepsilon\big(m_g - (Bf)_g\big), \qquad
L_\varepsilon(r)=\max(0,\,|r|-\varepsilon)
$$

**What each ingredient buys:**

| Ingredient | Effect |
|---|---|
| **Epsilon-insensitive tube** | Genes that fit "well enough" are ignored entirely, so the solution is determined by a **sparse subset of genes** (the *support vectors*), making it robust to small perturbations in most genes |
| **Linear rather than quadratic penalty** | A badly behaved gene — or a gene whose signal comes mostly from an unknown cell type — contributes proportionally rather than quadratically, so it cannot dominate |
| **$L_2$ penalty on $f$** | Regularises the ill-conditioned system, shrinking the wild swings between collinear subsets |
| **$\nu$ parameter** | Bounds the fraction of training points that become support vectors, i.e. controls how many genes actually determine the answer |

**The procedure.**
1. Z-score the mixture and the signature matrix.
2. Run nu-SVR three times, with $\nu \in \{0.25, 0.5, 0.75\}$.
3. Keep the solution with the lowest **RMSE** between $m$ and $B\hat f$.
4. Set negative coefficients to zero, then **normalise the remainder to sum to 1**.
5. Assess significance by **Monte Carlo**: generate random mixtures, build the null distribution of the correlation between $m$ and $B\hat f$, and report an empirical p-value for the hypothesis that no cell type in $B$ is present.

⚖️ **Why three values of nu and pick the best?** Nu trades robustness against fit, and the right value depends on how much of the mixture is explained by $B$. Choosing by RMSE on the same sample is a pragmatic internal selection; the cost is that it is selected on the data it is evaluated on, which is a mild form of the selection bias the pitfalls review describes.

## 3. Why linear space matters

🧮 Mixing is additive in **counts**, not in logs. If a tissue is half B cells and half T cells,
$$
m_g=0.5\,B_{g,\text{B}}+0.5\,B_{g,\text{T}} \quad\text{but}\quad \log m_g \neq 0.5\log B_{g,\text{B}}+0.5\log B_{g,\text{T}}
$$
because the log of a sum is not the sum of logs. Running deconvolution on log-transformed data therefore fits the wrong model and biases fractions systematically — typically compressing differences and over-estimating low-abundance types. **Expression must be back-transformed to linear space before deconvolution**, which is a standard exam trap.

## 4. Evaluation

| Benchmark | What it tests |
|---|---|
| **In silico mixtures** of purified profiles, with added noise and with "unknown content" (tumour RNA spiked in) | Robustness to noise and to cell types absent from the signature |
| **Defined cell-line mixtures** | Known truth with real RNA chemistry |
| **Whole blood with flow cytometry** | Agreement with the clinical gold standard |
| **Frozen versus FFPE pairs (18)** | Robustness to sample preparation |

**Metrics:** Pearson correlation and RMSE between estimated and true fractions, reported per cell type as well as overall, because overall correlation is dominated by the abundant types.

**Baselines:** linear least squares regression (LLSR), quadratic programming (QP), PERT, robust linear regression (RLR), MMAD and DSA. CIBERSORT was most accurate, with the margin greatest precisely where theory predicts: high noise, unknown content, and closely related subsets.

## 5. Limitations

- **Reference-bound.** Only cell types present as columns of $B$ can be estimated; a missing type does not appear as "unknown" but biases the types that resemble it.
- **Signature provenance.** LM22 is built from purified blood cells on microarrays, so applying it to tissue-resident cells, to other platforms, or to RNA-seq introduces distributional differences; cross-platform correction is what CIBERSORTx later added.
- **RNA content per cell.** The model assumes each cell type contributes RNA in proportion to its abundance, so what is estimated is really an **RNA fraction**. Cell types with large transcriptomes (activated cells, plasma cells) are over-represented relative to their cell counts. EPIC corrects this with per-type RNA-content coefficients.
- **Collinearity remains.** Regularisation reduces but does not remove the instability between near-identical subsets; fractions for individual T-cell states should be treated as less reliable than aggregate lineages.
- **Fractions are relative.** They sum to one *among the types in B*, so a change in one type's fraction can reflect a change in another's absolute abundance.
- **p-value interpretation.** The permutation test asks whether *any* signature is present, not whether a particular cell type's fraction is accurate.

## 6. Exam-style questions

**Q1.** Write the deconvolution model and name every term.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The model is that the bulk mixture profile equals the signature matrix multiplied by the fraction vector, plus noise, written as m equals B f plus epsilon. Here m is the bulk expression profile of one sample, a vector with one entry per gene; B is the signature matrix, with one row per marker gene and one column per reference cell type, whose entries are the expression of that gene in that purified cell type; f is the vector of unknown cell-type fractions, constrained to be non-negative and to sum to one; and epsilon absorbs measurement noise together with the contribution of any cell type that is not represented as a column of B. The model's central assumption is that mixing is linear and additive in expression, so each cell type contributes in proportion to its abundance.

**Grading keywords:** equation stated (0.5); m, B and f defined with their shapes (0.75); epsilon absorbs noise and unmodelled cell types (0.5); linear additivity assumption (0.25).

</details>

**Q2.** What is LM22?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** LM22 is the signature matrix distributed with CIBERSORT: a matrix of five hundred and forty-seven marker genes by twenty-two human leukocyte subsets, built from microarray profiles of purified populations, with the genes chosen because they are differentially expressed between those subsets. The twenty-two columns include naive and memory B cells, plasma cells, several CD4 and CD8 T-cell states including regulatory and follicular helper cells, natural killer cells, monocytes, the M0, M1 and M2 macrophage polarisation states, dendritic cells, mast cells, eosinophils and neutrophils, so it spans both broad lineages and closely related activation states within them.

**Grading keywords:** 547 genes by 22 leukocyte subsets (0.75); from purified populations on microarrays, markers differentially expressed between subsets (0.5); examples spanning lineages and activation states (0.25).

</details>

**Q3.** Why must deconvolution be run on non-log-transformed data?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The mixing model is additive in linear expression space, because a bulk measurement is the sum of the contributions of the constituent cells weighted by their abundance. Logarithms do not distribute over sums, since the logarithm of a sum is not the sum of the logarithms, so if log-transformed values are substituted into the linear model the equation being solved is simply not the one that describes the data. The practical consequence is a systematic bias in the estimated fractions rather than mere noise, typically compressing the dynamic range and inflating the estimated abundance of lowly expressed cell types, so log-transformed matrices must be exponentiated back to linear space before deconvolution.

**Grading keywords:** mixing is additive in linear space (0.5); log of a sum is not the sum of logs, so the wrong model is fitted (0.5); systematic bias, back-transform required (0.5).

</details>

**Q4.** Explain why nu-SVR is preferred over linear least squares here, naming the property of the loss that is responsible.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Least squares weights every gene by the square of its residual, so a small number of genes that behave unexpectedly, whether through platform artefacts, cross-hybridisation, regulation by the microenvironment, or because their signal comes largely from a cell type absent from the signature matrix, can dominate the solution entirely. Support vector regression instead uses an epsilon-insensitive loss, under which residuals inside a tolerance band cost nothing at all and residuals outside it are penalised linearly rather than quadratically, so poorly behaved genes contribute proportionally and cannot swamp the fit. Because only the genes outside the band determine the solution, the estimate rests on a sparse subset of genes, the support vectors, which makes it robust to perturbation of the remainder, and the accompanying L2 penalty on the coefficients additionally stabilises an ill-conditioned system in which closely related cell types have nearly parallel signature columns.

**Grading keywords:** squared loss lets outlier genes dominate (0.5); epsilon-insensitive band plus linear penalty beyond it (0.75); sparse support vectors give robustness (0.5); L2 penalty stabilises collinearity (0.25).

</details>

**Q5.** What does the parameter nu control, and why are three values tried?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Nu bounds the fraction of the fitted points, here genes, that become support vectors, and therefore controls how sparse the solution is: a small nu means that only a few genes lie outside the tolerance band and determine the answer, giving a very robust but potentially under-fitted solution, while a large nu admits many genes and fits the mixture more closely at the cost of sensitivity to outliers. The appropriate value depends on how much of the particular mixture is actually explained by the signature matrix, which varies between samples, for example being low in a tumour where most RNA comes from malignant cells. CIBERSORT therefore runs the regression at nu equal to one quarter, one half and three quarters and retains the solution with the lowest root mean squared error between the observed mixture and the signature matrix times the estimated fractions, which is a pragmatic per-sample selection, at the cost that the parameter is chosen on the same data used to produce the result.

**Grading keywords:** bounds the fraction of support vectors, controlling sparsity and the robustness-fit trade-off (0.75); the right value depends on how much of the mixture B explains, which varies per sample (0.5); three values with selection by RMSE, and the selection-bias caveat (0.5).

</details>

**Q6.** Give one advantage and one limitation of reference-based versus reference-free deconvolution.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Reference-based deconvolution is identifiable and directly interpretable: because the signature matrix fixes which cell types are being quantified, the output is a named fraction per known cell type, and accuracy for those types is high when the reference matches the sample. Its limitation is that it can only ever report types present in the reference, so a cell type missing from the signature matrix does not appear as unknown but instead biases the fractions of whichever included types resemble it, and performance degrades when the reference comes from a different platform or tissue context. Reference-free deconvolution needs no reference and can in principle discover previously unrecognised sources of variation, which is exactly what matters for malignant states that differ between patients. Its limitation is non-identifiability: the factorisation is invariant to scaling and to rotations that keep both factors non-negative, the number of components must be chosen by the analyst, and the recovered sources arrive unlabelled and must be annotated after the fact.

**Grading keywords:** reference-based identifiable and interpretable (0.5) but bounded by the reference, with the missing-type bias and platform mismatch (0.5); reference-free needs no reference and can discover new sources (0.5) but is non-unique, needs k chosen and post-hoc annotation (0.5).

</details>

**Q7.** CIBERSORT estimates "RNA fractions" rather than cell fractions. Explain and say how EPIC addresses it.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The mixture equation weights each cell type's expression profile by a coefficient that actually represents that type's share of the total RNA in the sample, not its share of the cells, because what is sequenced or hybridised is RNA. Cell types differ substantially in how much RNA each cell contains, with activated lymphocytes and plasma cells carrying far more than resting cells, so a type with a large transcriptome is over-represented in the estimated fractions relative to its true cell count, and comparisons with flow cytometry, which counts cells, are therefore systematically biased. EPIC addresses this by introducing a per-cell-type RNA-content coefficient, estimated from data on the amount of RNA per cell for each type, and dividing each estimated RNA fraction by it before renormalising, which converts RNA proportions into cell proportions; EPIC additionally models an explicit uncharacterised population to absorb cell types absent from the reference.

**Grading keywords:** coefficients weight RNA share because RNA is what is measured (0.75); types with large transcriptomes over-represented, biasing comparison with flow cytometry (0.5); EPIC's per-type RNA-content coefficient, plus its uncharacterised population (0.75).

</details>

**Q8.** You deconvolve 200 tumour samples and find that estimated regulatory T-cell fraction correlates with survival. List the confounders you would rule out before believing it.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The first concern is that fractions are relative and sum to one across the signature's cell types, so an apparent rise in regulatory T cells can simply reflect a fall in another population or a change in tumour purity, which means purity must be estimated independently and included as a covariate, and absolute abundances rather than proportions should be examined where possible. The second is collinearity: regulatory T cells are nearly parallel in signature space to other CD4 states, so the split between them is unstable, and I would check whether the association survives when the T-cell subsets are aggregated into one lineage. The third is RNA content, since activated and regulatory lymphocytes carry different amounts of RNA per cell, so the estimate is an RNA proportion and may not track cell counts. The fourth is technical: batch, platform, RNA quality and sample preparation such as frozen versus formalin-fixed material all affect deconvolution, and if these align with clinical groups they produce spurious association. The fifth is clinical confounding by stage, treatment and age. I would then require validation by an orthogonal measurement, for example immunohistochemistry or flow cytometry on the same tumours, and replication in an independent cohort.

**Grading keywords:** relative fractions and tumour purity (0.75); collinearity between CD4 states, test with aggregated lineages (0.5); RNA content per cell (0.25); batch, platform and preparation confounding (0.5); clinical covariates (0.25); orthogonal validation and replication (0.5).

</details>

**Q9.** Design an experiment that would establish whether CIBERSORT's LM22 signature transfers to a new tissue.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The cleanest design has ground truth from the same material. I would take tissue samples from the organ in question and split each into aliquots: one for bulk RNA sequencing, one for single-cell RNA sequencing with annotation, and one for flow cytometry or immunohistochemistry on the immune populations of interest, so that three measurements of composition exist for the same sample. I would then compare CIBERSORT with LM22 against both the single-cell-derived and the cytometry-derived proportions, reporting per-cell-type correlation and root mean squared error rather than only an overall correlation, since the overall figure is dominated by abundant types. To separate signature mismatch from other causes of error I would additionally build a tissue-specific signature matrix from the single-cell data of a subset of donors and evaluate it on the held-out donors, so that the comparison is reference quality against reference quality, and I would include a platform control by processing identical RNA on the platform from which LM22 was derived. Interpretation must account for the known biases of each reference: single-cell proportions are distorted by dissociation, which loses fragile and large cells and over-captures immune cells, and bulk and single-cell aliquots come from physically different pieces of tissue, so spatial heterogeneity contributes disagreement that is not the method's fault; I would therefore report agreement between the two ground truths as the ceiling against which the method is judged.

**Grading keywords:** aliquots of the same sample giving bulk, single-cell and cytometry measurements (0.75); per-cell-type metrics, not overall only (0.5); tissue-specific signature built on held-out donors to isolate reference mismatch, plus platform control (0.75); dissociation bias and spatial heterogeneity define the ceiling (0.5).

</details>

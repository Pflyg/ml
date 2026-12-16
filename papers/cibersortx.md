# CIBERSORTx: Cell Fractions and Cell-Type-Specific Expression from Bulk

**Paper:** Newman, A. M., Steen, C. B., Liu, C. L., Gentles, A. J., Chaudhuri, A. A., Scherer, F., Khodadoust, M. S., Esfahani, M. S., Luca, B. A., Steiner, D., Diehn, M. & Alizadeh, A. A. "Determining cell type abundance and expression from bulk tissues with digital cytometry." *Nature Biotechnology* 37, 773–782 (2019). [doi:10.1038/s41587-019-0114-2](https://doi.org/10.1038/s41587-019-0114-2)
**Lecture link:** L6 (deconvolution). Successor of [CIBERSORT](papers/cibersort.md); Bayesian alternative [BayesPrism](papers/bayesprism.md); caveats in the [deconvolution benchmark](papers/deconvolution-benchmark.md).
**Keywords:** digital cytometry, signature matrix from scRNA-seq, nu-SVR, cross-platform batch correction, B-mode, S-mode, ComBat, group-mode purification, high-resolution mode, imputed cell-type expression, tumour microenvironment, platform effect, flow cytometry validation, non-negative least squares

> **🧭 EXAM USE.** Three additions over CIBERSORT: **(1) single-cell-derived signatures, (2) cross-platform batch correction (B-mode / S-mode), (3) digital purification (group and high-resolution mode)**. Know what each solves and the "fractions first, expression second" structure — and why conditioning on estimated fractions is its weak point.

---

## 1. What CIBERSORT left unsolved

CIBERSORT estimated fractions from a fixed, bulk-derived signature (LM22) using nu-support-vector regression. Three gaps remained:

| Gap | Consequence |
|---|---|
| Signature built from **sorted bulk** of a fixed list of 22 subsets | Cannot represent cell types or states absent from LM22 — tumour cells, tissue-resident populations, newly described subsets |
| Signature and mixture come from **different platforms** (microarray reference, RNA-seq bulk, or now single-cell reference) | A systematic, gene-specific offset between $S$ and $b$ biases the regression |
| Only fractions were returned | The biologically interesting question — *what are those cells doing* — needed sorting or single-cell sequencing |

CIBERSORTx addresses all three.

## 2. Contribution 1 — signatures from scRNA-seq

A signature matrix is constructed from annotated single-cell data (or sorted bulk) by averaging cells within each label and selecting discriminative marker genes. This lets the reference cover any population the single-cell atlas contains, at whatever resolution the annotation provides.

⚖️ **The trade-off this creates.** Coverage improves, but the reference is now measured by a *different technology* from the bulk: single-cell protocols have 3′ bias, different gene-length behaviour, different dropout and different dynamic range. So solving the coverage problem creates a platform problem, which is why contribution 2 exists and is not optional.

## 3. Contribution 2 — cross-platform batch correction

| Mode | Used when | How |
|---|---|---|
| **B-mode** | Signature derived from **bulk** (sorted populations, microarray or RNA-seq) | A ComBat-style correction aligning the signature and the mixtures |
| **S-mode** | Signature derived from **single-cell** data | Simulate artificial bulk mixtures from the single-cell reference, compare them with real bulk, estimate the gene-wise platform bias, and remove it |

🧮 **Why S-mode works.** If you build pseudobulk from the reference and compare it with real bulk of comparable composition, any systematic gene-wise discrepancy is attributable to platform rather than to composition, because the composition has been approximately matched. That difference is then the correction. Its weakness is exactly the assumption just stated: if composition is *not* comparable, genuine compositional differences are removed as if they were platform effects.

## 4. Contribution 3 — digital purification

Once the fractions $F$ ($k$ cell types $\times$ $n$ samples) are estimated, treat them as known and solve for expression.

**Group mode.** Across many samples,
$$
M \;\approx\; G\,F, \qquad G \ge 0
$$
with $M$ the matrix of bulk profiles and $G$ the matrix of cell-type expression profiles, solved by non-negative least squares. This yields **one profile per cell type per group** — enough to compare, say, macrophage expression between responders and non-responders.

**High-resolution mode.** Per-sample cell-type expression, estimated by borrowing from a neighbourhood of samples with similar composition. More informative but much noisier, and reliable only for genes with adequate signal in cell types of adequate abundance.

⚖️ **The structural weakness.** Purification conditions on $F$ as if it were exact. Any error in the fractions propagates into $G$, and the propagation is worst precisely where fractions are least reliable — rare cell types and closely related subsets. This is the main conceptual difference from BayesPrism, which infers both jointly and therefore propagates uncertainty in both directions.

## 5. Inputs → outputs

| | |
|---|---|
| **Inputs** | Bulk expression matrix (linear space, consistent units); a reference: annotated scRNA-seq or sorted bulk profiles |
| **Outputs** | Cell-type fractions per sample; group-level cell-type expression; optionally per-sample cell-type expression |
| **Assumption** | Additive mixture in linear space; a cell type's profile is comparable within a group (group mode) |

## 6. Evaluation

- Validation of fractions against **flow cytometry**, **sorted populations** and **matched scRNA-seq** ground truth.
- Tumour applications (melanoma, non-small-cell lung cancer): recovery of cell-type-specific expression differences in tumour-associated immune populations.
- Comparison with the original CIBERSORT and other deconvolution methods, showing the contribution of batch correction in particular.

## 7. Limitations

- **Fractions are RNA fractions**, not cell fractions, unless mRNA content differences are corrected (the EPIC-style correction) — the single most commonly forgotten caveat.
- Purification conditions on the fractions and does not propagate their uncertainty.
- Imputed expression is reliable only for sufficiently abundant cell types and sufficiently expressed genes; high-resolution mode is the noisiest part of the method.
- Still requires every relevant population in the reference; a missing type biases all fractions through the sum-to-one constraint.
- S-mode's correction assumes matched composition between the artificial and real mixtures; where that fails, biology is removed as batch.
- Closely related subsets remain nearly collinear in the signature matrix, so their individual fractions are unstable even when their sum is well determined.
- No posterior or credible intervals; point estimates only.

## 8. Exam-style questions

**Q1.** What are CIBERSORTx's three additions over CIBERSORT?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** First, signature matrices can be constructed from annotated single-cell RNA sequencing data rather than only from sorted bulk populations, which allows the reference to cover cell types and states absent from the original twenty-two-subset LM22 signature, including malignant and tissue-resident populations. Second, it introduces explicit cross-platform batch correction between the signature and the bulk mixtures, in a B-mode variant for bulk-derived signatures and an S-mode variant for single-cell-derived signatures, because the reference and the mixtures are measured by different technologies and carry a systematic gene-wise offset that would otherwise bias the regression. Third, it performs digital purification, meaning that it infers cell-type-specific gene expression from the bulk data without physical sorting, either as one profile per cell type per group of samples or, in high-resolution mode, per individual sample.

**Grading keywords:** single-cell-derived signatures extending coverage beyond LM22 (0.5); cross-platform correction with B-mode and S-mode named and distinguished (0.5); digital purification with group and high-resolution modes (0.5); the reason each is needed (0.25).

</details>

**Q2.** Explain how S-mode batch correction works and what it assumes.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** S-mode addresses the platform difference between a single-cell-derived signature and real bulk data by constructing artificial bulk mixtures from the single-cell reference, so that the simulated profiles contain the same cells measured on the single-cell platform, and comparing them with real bulk profiles of approximately comparable composition. Any systematic gene-wise discrepancy between the two is then attributed to the platform rather than to composition and is removed from the signature before deconvolution. The validity of this rests entirely on the assumption just stated, namely that the composition of the artificial and real mixtures is comparable, because the procedure cannot distinguish a gene-wise difference caused by the sequencing technology from one caused by a genuine difference in which cells are present. If the real bulk contains a population that the artificial mixture lacks, or has very different proportions, the correction will absorb that real biological difference as if it were a platform effect, which biases the fractions in a way that is difficult to detect afterwards.

**Grading keywords:** pseudobulk from the single-cell reference compared with real bulk, gene-wise difference taken as platform bias (0.75); assumes comparable composition between artificial and real mixtures (0.75); failure mode, genuine compositional differences removed as batch and hard to detect (0.5).

</details>

**Q3.** How is group-mode expression estimated?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Group mode proceeds in two stages. First the cell-type fractions are estimated for every bulk sample in the group by the usual nu-support-vector regression against the signature matrix. These fractions are then treated as known, and the collection of bulk profiles is written as the product of an unknown matrix of cell-type expression profiles with the known matrix of fractions, which is solved for the expression matrix under a non-negativity constraint, typically by non-negative least squares. Because many samples with differing compositions are used simultaneously, the variation in composition across samples is what makes the cell-type profiles identifiable: if every sample had the same composition the system would be degenerate and the individual profiles could not be separated. The output is one average expression profile per cell type for the group, which is what permits comparisons such as macrophage expression in responders versus non-responders.

**Grading keywords:** two stages, fractions first then expression (0.5); M approximately equals G times F solved by non-negative least squares (0.5); identifiability comes from compositional variation across samples (0.75); output is one profile per cell type per group with its use (0.25).

</details>

**Q4.** Why does conditioning on estimated fractions matter?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The purification step treats the fractions as if they were measured exactly, so any error in them is carried forward into the inferred expression profiles without being accounted for, and no uncertainty on the expression reflects it. The propagation is worst precisely where the fractions are least reliable: a rare cell type whose fraction is estimated at two per cent with real uncertainty spanning zero to six per cent will have its expression profile computed as though the two per cent were exact, and since the profile is obtained by dividing an attributed signal by a small and uncertain number, the result can be wildly wrong; closely related subsets whose fractions are nearly unidentifiable individually will likewise have expression attributed between them essentially arbitrarily. This is the structural difference from a joint Bayesian treatment such as BayesPrism, which infers proportions and profiles simultaneously so that uncertainty flows in both directions and appears in the output as wide credible intervals rather than as a confident but unstable point estimate.

**Grading keywords:** fractions treated as exact, their error propagates silently into the expression (0.75); worst for rare and collinear types, with division by a small uncertain number (0.75); contrast with joint inference propagating uncertainty both ways (0.5).

</details>

**Q5.** Why is better reference coverage not a free improvement?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Building the signature from single-cell data allows many more cell types and finer states to be represented, which removes the missing-cell-type bias that arises when a population present in the bulk has no column in the reference. But it introduces two new problems. The first is technological: the reference is now measured by a protocol with three-prime bias, different gene-length behaviour, different dropout and a different dynamic range from bulk RNA sequencing, so a systematic gene-wise offset is introduced between the signature and the mixtures, which is exactly why S-mode correction is required rather than optional. The second is statistical: adding more and finer cell types makes the columns of the signature matrix more similar to one another, so the regression becomes increasingly ill-conditioned and the individual fractions of related subsets become unstable even though their sum remains well determined. There is therefore a genuine trade-off between resolution and reliability, and the right level of annotation granularity is the finest one at which the subsets are still separable given the noise, which should be checked rather than assumed.

**Grading keywords:** coverage removes missing-type bias (0.5); new platform offset requires correction, with concrete protocol differences (0.75); finer types make the signature ill-conditioned, individual fractions unstable while sums hold (0.75); resolution-versus-reliability trade-off to be checked empirically (0.25).

</details>

**Q6.** A reviewer asks whether your reported fractions are cell fractions. How do you answer?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** I would answer that they are RNA fractions unless a specific correction has been applied, because deconvolution operates on expression and therefore estimates the share of the RNA in the sample contributed by each cell type, which equals the share of the cells only if all cell types contain the same amount of messenger RNA per cell. They do not: if, for instance, tumour cells contain three times as much mRNA as lymphocytes and the two are present in equal numbers, the RNA fractions are seventy-five and twenty-five per cent while the cell fractions are fifty and fifty, so reporting the former as the latter would understate lymphocyte content threefold. Converting requires per-cell-type mRNA content estimates, with the cell fraction proportional to the RNA fraction divided by that type's content, as implemented explicitly in EPIC and available in related form in CIBERSORTx. If such estimates are unavailable I would state plainly in the text and the figure legends that RNA fractions are reported, and I would frame the biological conclusions as comparisons between groups rather than as absolute composition, since a shared multiplicative bias largely cancels in a comparison but not in an absolute value.

**Grading keywords:** they are RNA fractions, because deconvolution works on expression (0.5); correct worked example of the discrepancy (0.75); correction requires per-type mRNA content, EPIC-style (0.5); otherwise state the units and argue comparatively (0.5).

</details>

**Q7.** When is high-resolution mode trustworthy and when is it not?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** High-resolution mode attempts to recover a cell type's expression in each individual sample by borrowing information from samples of similar estimated composition, so it is trustworthy only where that borrowing is well supported and the underlying signal is strong. The favourable conditions are a cell type that is abundant in the samples concerned, genes that are well expressed in that cell type, a reasonably large number of samples, and substantial variation in composition across them so that the contribution of each cell type is distinguishable rather than confounded with the others. It is not trustworthy for rare cell types, since little of the bulk signal comes from them and the estimate is dominated by noise and by error in their fractions; for lowly expressed genes, where the attributed counts are too few to be informative; when samples are compositionally homogeneous, since then the neighbourhood used for borrowing conveys no additional information and the system is close to degenerate; and whenever the cell type's expression genuinely differs between the samples being borrowed across, because the procedure then reports a blend rather than a sample-specific profile. In practice the mode should be used with an explicit filter on cell-type abundance and gene expression, and its output treated as a hypothesis to be confirmed against matched single-cell or sorted data.

**Grading keywords:** trustworthy for abundant types, well-expressed genes, many samples, variable composition (0.75); untrustworthy for rare types and low expression (0.5); homogeneous composition makes borrowing uninformative and the system near-degenerate (0.5); borrowing blends genuinely differing profiles; filter and validate (0.5).

</details>

**Q8.** Compare CIBERSORTx and BayesPrism as solutions to the same problem.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Both estimate cell-type proportions and cell-type-specific expression from bulk data using a single-cell reference, but they differ in structure and in what they assume about the reference. CIBERSORTx is two-stage and frequentist: it corrects the reference for platform effects, estimates fractions by support-vector regression against the corrected signature, and then conditions on those fractions to solve a non-negative regression for expression, returning point estimates throughout. BayesPrism is a single generative model in which a Dirichlet prior on proportions and a multinomial likelihood on read counts are combined with the reference acting as a prior mean on each sample's cell-type profiles, and proportions and profiles are inferred jointly by Gibbs sampling, so the output is a posterior with credible intervals and weakly supported entries are shrunk toward the reference automatically. The practical consequences are that BayesPrism handles compartments whose expression genuinely differs between samples, notably malignant cells, by construction and reports its own uncertainty, while CIBERSORTx is computationally far lighter, does not require MCMC, and has an explicit, well-characterised platform-correction step, but treats estimated fractions as exact and provides no uncertainty.

**Grading keywords:** CIBERSORTx two-stage with explicit platform correction and point estimates (0.75); BayesPrism joint generative inference with reference as prior and posterior output (0.75); consequences, patient-specific compartments and uncertainty versus speed and explicit correction (0.5).

</details>

**Q9.** Design a validation of imputed cell-type expression.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The question is whether the expression attributed to a cell type really belongs to it, so the validation needs measurements of that cell type obtained independently of the attribution. For a subset of the same specimens I would obtain either sorted populations followed by bulk sequencing or single-cell sequencing with the same annotation, and compare the imputed profile with the directly measured one gene by gene, reporting agreement stratified by the abundance of the cell type and by expression level, since the method is expected to succeed only where both are adequate and a single global correlation would be carried by the abundant types and highly expressed genes. I would add an orthogonal modality for a small number of genes, such as immunostaining or in situ hybridisation, so that the comparison does not rest entirely on sequencing. Two controls are essential: a fraction-perturbation control in which the fractions are deliberately jittered within their plausible error before purification, which shows how much of the imputed profile is driven by the fraction estimates rather than by the bulk data; and a negative control in which a cell type absent from the samples is included in the reference, since whatever expression is imputed for it is manufactured by the procedure and calibrates the baseline level of spurious attribution. Finally I would test whether the imputed profiles carry information the reference could not have supplied, for instance whether between-group differences in imputed expression are confirmed in the sorted data, because reproducing the reference is not evidence.

**Grading keywords:** matched sorted or single-cell measurement of the same specimens, compared stratified by abundance and expression (0.75); orthogonal modality for a few genes (0.5); fraction-perturbation control quantifying dependence on the fractions (0.75); absent-cell-type negative control calibrating spurious attribution (0.5); test for information beyond the reference (0.25).

</details>

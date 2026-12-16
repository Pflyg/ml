# Benchmarking Bulk Deconvolution Methods

**Paper:** Benchmarking studies of cell-type deconvolution for bulk transcriptomics, e.g. Jin & Liu, *Briefings in Bioinformatics* (2021); Cobos *et al.*, *Nature Communications* 11, 5650 (2020); Avila Cobos *et al.*, *Bioinformatics* 34, i485 (2018). Check which benchmark your lecture used before quoting specific rankings.
**Lecture link:** L5/L6 (deconvolution). Methods benchmarked: [CIBERSORT](papers/cibersort.md), [CIBERSORTx](papers/cibersortx.md), [BayesPrism](papers/bayesprism.md), MuSiC, EPIC, quanTIseq, [DWLS], [OmicsTweezer](papers/omicstweezer.md), [DOT](papers/dot.md).
**Keywords:** deconvolution, reference signature, pseudobulk, spike-in, ground truth, RNA fraction versus cell fraction, mRNA content bias, marker selection, normalisation, TPM, CPM, collinearity, closely related cell types, missing cell type, Pearson, RMSE, per-cell-type correlation, rank correlation, platform effect, reference-free, simulation realism

> **🧭 EXAM USE.** The benchmark papers all converge on the same conclusions. Memorise the **five factors that dominate performance** (reference, normalisation, markers, missing types, mRNA content) and the **RNA-fraction-versus-cell-fraction** distinction — it is the single most examinable point in the whole deconvolution block.

---

## 1. The task and why benchmarking is hard

Deconvolution estimates the cellular composition of a bulk sample:
$$
b \;=\; S\,f \;+\; \varepsilon
$$
with $b$ the bulk profile ($g$ genes), $S$ the reference signature matrix ($g \times k$), and $f$ the proportions. Dozens of methods solve this with different regression schemes, priors and regularisations.

**The evaluation problem:** the truth is almost never known for a real bulk sample. Benchmarks therefore use three kinds of data, each with its own flaw:

| Ground truth | How | Flaw |
|---|---|---|
| **Pseudobulk** | Sum single-cell profiles with known proportions | Too easy and circular: the reference is usually built from the same cells, so platform and biological mismatch are absent |
| **Spike-in / cell mixtures** | Mix sorted populations in known ratios *in vitro*, then sequence | Realistic noise but few cell types and few samples; sorting itself perturbs cells |
| **Matched measurement** | Bulk sequencing with FACS or imaging counts on the same sample | The genuine test, but counts are themselves noisy and the cell-type definitions may not match the reference's |

⚖️ This matters because methods that look excellent on pseudobulk often degrade sharply on real data, so a benchmark's conclusions depend heavily on which ground truth it used.

## 2. The five factors that dominate performance

### (a) The reference signature matters more than the algorithm
Across benchmarks, swapping the reference changes the results more than swapping the method. A reference from a different tissue, a different platform or a different patient population carries the wrong expression levels for the same cell type, so the regression compensates by distorting the proportions. **Practical rule:** build the reference from the same tissue, ideally the same cohort; report which reference was used as a primary methodological detail.

### (b) Normalisation must be consistent
Bulk and reference must be on comparable scales. Mixing TPM with CPM, or linear with log values, systematically biases results — and in particular **deconvolution must be done in linear space**, because the mixture equation is additive in linear space and $\log(a+b) \neq \log a + \log b$. Log-transforming before deconvolution breaks the model's central assumption.

### (c) Marker/gene selection
Using all genes dilutes the signal with uninformative, highly variable transcripts; too few markers makes the estimate noisy and hostage to a handful of genes. Markers should be specific, well expressed and stable across conditions — which excludes genes that change with activation or treatment, since those violate the assumption that a cell type's profile is fixed.

### (d) Missing cell types
If the bulk contains a population absent from the reference, its expression must be absorbed by whichever reference columns resemble it, inflating those proportions. Every reported proportion is then wrong, not just the missing one. Methods differ in robustness: some estimate an "other" or unknown compartment, which is why EPIC and quanTIseq handle tumour content better than a method forced to allocate everything.

### (e) mRNA content — the fraction question
🧮 **Worked example.** Suppose a sample contains 50% lymphocytes and 50% tumour cells by count, and tumour cells contain 3× as much mRNA per cell. Of the RNA in the tube, tumour cells contribute $0.5 \times 3 = 1.5$ parts and lymphocytes $0.5 \times 1 = 0.5$ parts, so the **RNA fractions are 75% / 25%** while the **cell fractions are 50% / 50%**. Deconvolution of an RNA mixture estimates the former. Reporting it as the latter understates lymphocytes by a factor of three.

**The correction** requires per-cell-type mRNA content estimates $m_k$:
$$
f^{\text{cell}}_k \;\propto\; \frac{f^{\text{RNA}}_k}{m_k}
$$
EPIC does this explicitly; CIBERSORTx and MuSiC provide related adjustments. If you cannot estimate $m_k$, say that you are reporting RNA fractions.

## 3. Secondary findings

- **Closely related cell types are the hardest.** Their signature columns are nearly collinear, so the regression cannot distribute signal between them stably; small perturbations move cells between, say, CD4 subsets. Benchmarks therefore report **per-cell-type** metrics, not just a global correlation, because a global number is carried by the abundant, well-separated types.
- **Rare cell types are poorly estimated** and often reported as ~0; absolute error is small but relative error is enormous.
- **Metrics must be reported per cell type and in several forms** — Pearson across samples within a cell type (does it track variation?), RMSE (is it calibrated?), and rank correlation (is the ordering of samples right?). A method can correlate perfectly while being off by a constant factor, which matters if absolute values are interpreted.
- **No method wins everywhere**; performance depends on tissue, reference quality and the cell types involved.
- **Reference-free methods** (NMF-style) avoid reference mismatch but cannot name their components and suffer from non-identifiability, so they answer a different question.

## 4. The practical checklist that comes out of these benchmarks

1. Match reference tissue and platform to the bulk; state the reference.
2. Deconvolve in **linear** space with consistent units.
3. Select specific, stable, well-expressed markers; avoid condition-dependent genes.
4. Include every expected population, or use a method with an unknown compartment.
5. State whether you report **RNA** or **cell** fractions; correct with mRNA content if claiming the latter.
6. Report per-cell-type metrics, including for rare and closely related types.
7. Validate against an orthogonal measurement on at least a subset — FACS, imaging, or a single-cell experiment on the same samples.
8. Treat differences between conditions, not absolute proportions, as the more robust read-out, since many biases are shared across samples and cancel in a comparison.

## 5. Limitations of the benchmarks themselves

- Simulations may not reproduce real bulk noise, platform effects or the biological variability of signatures.
- Methods were run with default settings; some have substantial tuning scope.
- Cell-type definitions differ between references, annotations and FACS gates, so part of the measured error is a definitional mismatch rather than a method failure.
- Benchmarks age quickly, and most predate the current generation of spatial and single-cell-informed methods.

## 6. Exam-style questions

**Q1.** Write the deconvolution model and define every symbol.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The model states that the bulk expression vector is a linear combination of cell-type reference profiles weighted by their proportions, written as b equals S times f plus an error term. Here b is the measured bulk profile, a vector of length equal to the number of genes, whose entries are the expression levels of each gene in the mixed sample; S is the signature matrix with one row per gene and one column per cell type, whose entries are the expression of that gene in that purified cell type; f is the vector of proportions, one per cell type, which is constrained to be non-negative and to sum to one; and the error term absorbs measurement noise together with any deviation from the assumption that the mixture is additive and that the reference profiles are correct. The crucial point is that additivity holds in linear expression space, so b, S and f must all be expressed in linear units rather than logarithms.

**Grading keywords:** b = Sf + e with all four symbols defined including dimensions (0.75); non-negativity and sum-to-one on f (0.5); additivity holds only in linear space (0.5).

</details>

**Q2.** Why can't you deconvolve log-transformed data?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The mixture model asserts that the bulk expression of a gene is the sum of the contributions of the constituent cell types, which is true of the actual numbers of transcripts and therefore true in linear expression units. The logarithm is not additive, since the logarithm of a sum is not the sum of the logarithms, so if the bulk and reference are log-transformed the regression is being asked to fit an equation that the data do not satisfy and the estimated proportions are biased in a way that depends on the expression levels themselves. The distortion is systematic rather than random: because the logarithm compresses large values, highly expressed genes contribute less than they should and the influence of a cell type is misrepresented in proportion to how its markers are expressed. Log transformation is appropriate for visualisation and for variance stabilisation before methods that assume approximate normality, but it must be undone, or never applied, before deconvolution.

**Grading keywords:** mixture is additive in linear space, true of transcript counts (0.75); log of a sum is not the sum of logs, so the fitted equation is false (0.5); systematic, expression-dependent bias through compression of large values (0.5); log is fine elsewhere but not here (0.25).

</details>

**Q3.** Explain the difference between RNA fraction and cell fraction with a worked example.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Deconvolution operates on RNA, so what it estimates is the share of the RNA in the sample that came from each cell type, whereas what a biologist usually wants is the share of the cells. The two differ whenever cell types differ in mRNA content per cell. Suppose a tumour sample contains lymphocytes and tumour cells in equal numbers, so the cell fractions are fifty per cent each, but each tumour cell contains three times as much mRNA as each lymphocyte. The tumour cells then contribute zero point five times three, or one and a half parts, of the RNA while the lymphocytes contribute zero point five times one, or half a part, so the RNA fractions are seventy-five per cent tumour and twenty-five per cent lymphocyte. A method returning those RNA fractions is correct, but reporting them as cell fractions understates the lymphocyte content threefold, which would substantially misrepresent immune infiltration. Converting between the two requires per-cell-type mRNA content estimates, with the cell fraction proportional to the RNA fraction divided by that cell type's mRNA content; EPIC implements this explicitly, and if such estimates are unavailable one must state that RNA fractions are being reported.

**Grading keywords:** deconvolution estimates RNA shares, biologists want cell shares (0.5); correct worked arithmetic giving 75/25 from 50/50 with a threefold content ratio (0.75); consequence of misreporting, immune infiltration understated (0.25); correction by dividing by mRNA content, EPIC, otherwise state the units (0.5).

</details>

**Q4.** What happens when a cell type present in the bulk is missing from the reference?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The model requires the bulk profile to be explained as a non-negative combination of the reference columns summing to one, so the expression contributed by the missing population cannot simply be left unexplained; it is absorbed by whichever reference columns most resemble it, inflating their estimated proportions. Because the proportions are constrained to sum to one, inflating some necessarily deflates the others, so every proportion in the output is wrong rather than only the one corresponding to the absent population, and the error is not random but systematically biased toward the cell types transcriptionally closest to the omission. The usual example is a tumour biopsy deconvolved with an immune-only reference, where the malignant cells' expression is distributed across the immune columns and apparent immune composition becomes uninterpretable. The remedies are to include every expected population in the reference, to use a method that models an unknown or other compartment, as EPIC and quanTIseq do, or at minimum to check the residual of the fit for structure, since a large or gene-structured residual signals that something present is unmodelled.

**Grading keywords:** the missing signal is absorbed by the most similar columns (0.75); the sum-to-one constraint propagates the error to all proportions, biased toward similar types (0.75); tumour-with-immune-reference example (0.25); remedies: complete reference, unknown compartment, inspect residuals (0.5).

</details>

**Q5.** Why are pseudobulk benchmarks too optimistic?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Pseudobulk is constructed by summing single-cell profiles in known proportions, and the reference signature is typically built by averaging the same or similar cells, so the reference matches the mixture in platform, protocol, tissue and patient population, and the mixture is additive by construction with no measurement process intervening. All of the factors that dominate real performance are therefore absent: there is no platform effect between reference and bulk, no biological mismatch between the reference population and the sample's cells, no missing cell type unless one is deliberately removed, and no mRNA-content discrepancy, since summing profiles already weights each cell by its own content in the way the model expects. The consequence is that pseudobulk evaluates the regression algorithm under near-ideal conditions, which is useful for comparing optimisers but says little about what will happen on a real bulk sample, and it is why methods that rank highly on pseudobulk often degrade sharply on spike-in mixtures or on samples with matched flow-cytometry counts.

**Grading keywords:** reference built from the same or similar cells, so platform and biology match (0.75); additive by construction with no real measurement process, so missing types and content effects are absent (0.75); evaluates the optimiser, not the application; degradation on real data (0.5).

</details>

**Q6.** Why are closely related cell types hard, and how should results be reported?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Closely related cell types, such as CD4 T-cell subsets, have very similar expression profiles, so their columns in the signature matrix are nearly collinear and many different combinations of their proportions reproduce the bulk profile almost equally well. The regression problem is consequently ill-conditioned: the solution is highly sensitive to noise and to small changes in the reference or the marker set, so a perturbation that barely changes the fit can move substantial mass between the related subsets, and the uncertainty on each individually is far larger than on their sum. The practical conclusions are first that metrics must be reported per cell type rather than only as a global correlation, because a global number is dominated by the abundant, well-separated populations and conceals failure on the related ones; second that the sum over a group of related subsets is often far more reliable than its members and should be reported as such when the individual values are not supported; and third that uncertainty or stability under resampling of the reference should be reported rather than a single point estimate, since the point estimate's apparent precision is spurious.

**Grading keywords:** near-collinear signature columns make the problem ill-conditioned, many solutions fit (0.75); sensitivity to noise, mass moves between subsets, the sum is better determined (0.5); report per cell type, not a global correlation dominated by abundant types (0.5); report the group sum and resampling-based uncertainty (0.5).

</details>

**Q7.** A method correlates at r = 0.95 with FACS but is off by a factor of two. Is it useful?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It depends entirely on the question being asked, because correlation and calibration are different properties. A correlation of zero point nine five with a constant multiplicative offset means the method tracks variation between samples faithfully, so it is perfectly usable for any comparative question, such as whether infiltration is higher in responders than non-responders, whether a proportion rises with stage, or ranking samples, since a shared scale factor cancels in a comparison. It is not usable for any question that interprets the absolute number, such as reporting that a tumour is twenty per cent CD8 positive or applying a clinical threshold, because the absolute value is wrong by a factor of two. A systematic factor of two is also diagnostic rather than mysterious, since it is exactly what an uncorrected mRNA-content difference, a reference built on a different platform, or a normalisation mismatch produces, so the right response is to identify and fix its cause and, failing that, to calibrate against the matched FACS measurements and report the calibration, while stating plainly that the values are relative.

**Grading keywords:** distinguishes correlation from calibration (0.5); usable for comparisons and rankings because the factor cancels (0.75); not usable for absolute claims or thresholds (0.5); a constant factor points to mRNA content, platform or normalisation, so diagnose or calibrate and state the units (0.5).

</details>

**Q8.** You must deconvolve tumour biopsies. Write your protocol.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** I would begin from a reference built on the same tissue and ideally the same cohort, assembled from single-cell data of the tumour type in question so that the malignant compartment and the specific immune and stromal populations present are all represented, and I would choose a method that models an unknown compartment so that malignant cells whose profiles are patient-specific are not forced into immune columns. All data would be kept in linear units with consistent normalisation between the bulk and the reference, and markers would be selected to be specific, well expressed and stable, deliberately excluding genes that change with treatment or activation state since those violate the fixed-profile assumption. I would report RNA fractions explicitly, and convert to cell fractions only if per-cell-type mRNA content estimates are available, stating which is being reported in every figure. Results would be evaluated per cell type rather than globally, with closely related subsets reported as a group sum where their individual estimates are unstable, and with uncertainty obtained by resampling the reference and the marker set. I would validate on a subset against an orthogonal measurement such as flow cytometry or imaging on the same specimens, and I would frame the biological conclusions in terms of differences between groups rather than absolute proportions, since systematic biases are largely shared across samples and cancel in a comparison while absolute values do not.

**Grading keywords:** tumour-matched reference including the malignant compartment, method with an unknown compartment (0.75); linear units, consistent normalisation, stable condition-independent markers (0.5); state RNA versus cell fractions and the content correction (0.5); per-cell-type reporting, group sums, resampling uncertainty (0.5); orthogonal validation and comparative rather than absolute conclusions (0.5).

</details>

**Q9.** Design a benchmark that avoids the flaws of the existing ones.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The central flaw to avoid is that the ground truth and the reference share an origin, so the design must separate them. I would obtain real bulk samples with an independent compositional measurement on the same specimen, for instance flow cytometry or multiplexed imaging with gates agreed in advance, and I would fix a single cell-type ontology that the reference, the ground truth and the reporting all use, so that definitional mismatch is not scored as method error. The reference would be built from cells of the same tissue but from different donors than the evaluation samples, which preserves biological realism while removing circularity, and I would additionally include an arm in which the reference comes from a different platform, since platform mismatch is one of the dominant real-world factors and is absent from pseudobulk. The benchmark would deliberately vary the factors the literature identifies as dominant: reference tissue and platform, normalisation, marker number, the presence of a deliberately omitted population, and the degree of mRNA-content disparity, so that the result is a sensitivity analysis rather than a single ranking. Every method would be run both at defaults and after a tuning budget identical across methods, with the same preprocessing, and would be scored per cell type with Pearson across samples, root mean squared error and rank correlation reported separately, including for rare and closely related types, and with stability measured by resampling the reference. Finally the whole benchmark would be released as containerised code with the data, so that new methods can be added and compared on identical terms rather than through author-reported numbers.

**Grading keywords:** independent compositional ground truth on the same specimens, with a fixed shared ontology (0.75); reference from different donors and an additional cross-platform arm (0.5); deliberate variation of the dominant factors as a sensitivity analysis (0.75); equal tuning budget and preprocessing, per-cell-type multi-metric scoring with stability (0.5); containerised release for extensibility (0.25).

</details>

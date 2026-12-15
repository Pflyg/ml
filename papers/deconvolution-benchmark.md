# Fourteen Years of Cellular Deconvolution: Review and Benchmark

**Paper:** Nguyen, H., Nguyen, H., Tran, D., Draghici, S. & Nguyen, T. "Fourteen years of cellular deconvolution: methodology, applications, technical evaluation and outstanding challenges." *Nucleic Acids Research* 52(9), 4761–4783 (2024). [NAR article](https://academic.oup.com/nar/article/52/9/4761/7645775)
**Lecture link:** L6, after-lecture paper (graded). Related benchmarks cited in L6: Avila Cobos *et al.* 2020 / Sutton *et al.* 2022.
**Keywords:** deconvolution, reference-based, reference-free, semi-reference-free, NMF, non-uniqueness, MuSiC, BayesPrism, CIBERSORT, EPIC, DWLS, Scaden, Linseed, debCAM, MCP-counter, Tabula Sapiens, CELLxGENE, simulation, pseudo-bulk, accuracy, scalability, stability, usability

> **TL;DR.** A review and benchmark of **53 deconvolution methods** (39 reference-based, 10 reference-free, 4 semi-reference-free) across 30 tissues. Pseudo-bulk mixtures are simulated from single-cell data, with one donor as reference and other donors for evaluation. Methods are scored on **accuracy, scalability, consistency, stability and usability**.

## 1. The problem and its assumption

$$
B = S \cdot P
$$

$B$: bulk (genes × samples); $S$: signatures (genes × cell types); $P$: proportions (cell types × samples), non-negative and summing to 1.

- **Practical motivation:** bulk RNA-seq is cheap and available for huge cohorts (TCGA, GTEx), while scRNA-seq is costly. Proportions matter as confounders in DE and as biomarkers (tumour immune infiltration).
- **Assumption:** linear additivity, stable cell-type signatures across samples, a comparable mRNA content per cell (or corrected).

## 2. Method taxonomy

| Class | Needs | Examples | Limitation |
|---|---|---|---|
| **Reference-based (supervised)** | Signature matrix or scRNA-seq reference | CIBERSORT(x), EPIC, MuSiC, BayesPrism, DWLS, Scaden (DL) | Only finds referenced types; reference/batch mismatch |
| **Semi-reference-free** | Marker gene lists | MCP-counter, BisqueMarker, DSA, Deblender | Scores are not always proportions; marker quality |
| **Reference-free (unsupervised)** | Nothing (choose $k$) | Linseed, debCAM (convex hull), NMF/ICA-based, TOAST, BayCount | **Non-unique** solutions; unknown $k$; sources need annotation |

**Why NMF is non-unique:** for any invertible $Q$ with $SQ\ge0$ and $Q^{-1}P\ge0$, the product $(SQ)(Q^{-1}P)=B$ is equally good. Scaling and rotation ambiguities remain unless extra constraints (sum-to-one, sparsity, simplex/convex-hull vertices) pin them down. The review notes that the solution space is not convex, so optimisers can land in different optima.

## 3. Benchmark design

- **Data:** 30 tissues: 20 from Tabula Sapiens (15 donors, 135 cell types) and 10 from CELLxGENE (48 donors, 148 cell types).
- **Simulation:** one donor's cells form the reference; pseudo-bulk mixtures with preset proportions are built by sampling cells, and other donors are used for evaluation (in silico, not in vitro).
- **Criteria:** accuracy (correlation/error vs true proportions), scalability (time, memory), consistency, stability (crashes/errors), usability.

## 4. Validation approaches (the "three approaches")

1. **In silico pseudo-bulk** from scRNA-seq: scalable, exact truth; but it may favour methods that share the simulation's assumptions.
2. **In vitro mixtures / flow cytometry:** real biology; low-throughput, mostly blood.
3. **Matched scRNA-seq + bulk from the same sample (different tissue pieces).** Biases: (a) **cell-type capture bias** in scRNA-seq (dissociation loses fragile/large cells such as neurons and adipocytes; over-represents immune cells); (b) **spatial heterogeneity**: different tissue pieces have different composition. Also scRNA-seq vs bulk technical differences.

## 5. Evaluating signatures, not just proportions (Q3-style)

- **Correlation/RMSE between estimated and true signature profiles** (true = pseudo-bulk of sorted or annotated single cells), per cell type.
- **Marker recovery:** overlap (precision/recall, AUPRC) of top-weighted genes per estimated source with known markers.
- **Reconstruction error** $\lVert B - \hat S\hat P\rVert$ on held-out samples.
- **Matching/stability** of sources across runs (Hungarian matching + correlation).

## 6. Limitations

- Simulation can favour some methods' assumptions; reference and evaluation donors come from the same atlas.
- No universal winner; ensembles don't guarantee gains.
- Scoring-based methods degrade with many cell types.

## 7. Exam-style questions

**Q1 (2 pts).** Explain two biases in matched sc + bulk validation.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** (1) Dissociation/capture bias: scRNA-seq proportions don't reflect true tissue composition (fragile cells lost, immune cells over-captured). (2) Spatial heterogeneity: bulk and single-cell come from different pieces with different compositions. Also: different technologies and protocols. **Keywords:** 1 point each with explanation.

</details>

**Q2 (1.5 pts).** Why might NMF-based deconvolution not return a unique solution?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The factorisation $B=SP$ is invariant to $S\to SQ$, $P\to Q^{-1}P$ whenever both stay non-negative (scaling, permutation, rotation inside the cone). The objective is non-convex with multiple local optima; results depend on initialisation. Constraints (sum-to-one, sparsity, simplex vertices) reduce the ambiguity. **Keywords:** invariance with Q (0.75), non-convex / initialisation (0.5), fixes (0.25).

</details>

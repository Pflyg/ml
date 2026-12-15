# CIBERSORTx: Cell Fractions and Cell-Type-Specific Expression from Bulk

**Paper:** Newman, A. M., Steen, C. B., Liu, C. L. *et al.* "Determining cell type abundance and expression from bulk tissues with digital cytometry." *Nature Biotechnology* 37, 773–782 (2019). [doi:10.1038/s41587-019-0114-2](https://doi.org/10.1038/s41587-019-0114-2)
**Lecture link:** L6 (deconvolution). Successor of [CIBERSORT](papers/cibersort.md).
**Keywords:** digital cytometry, signature matrix from scRNA-seq, ν-SVR, batch correction, B-mode, S-mode, ComBat, group-mode purification, high-resolution mode, cell-type-specific expression, tumour microenvironment

> **TL;DR.** CIBERSORTx extends CIBERSORT in three ways: (1) **signature matrices built from scRNA-seq** (or sorted bulk); (2) **cross-platform batch correction** between the signature and the bulk mixtures (B-mode for bulk-derived and S-mode for single-cell-derived signatures); (3) **digital purification**, i.e. inferring **cell-type-specific gene expression**, either averaged per group ("group mode") or per sample ("high-resolution mode").

## Key computations

1. **Fractions:** same linear model as CIBERSORT, $m = Bf$, solved with **ν-SVR** (robust to noise and unknown content).
2. **Batch correction:** in B-mode, ComBat-style correction between the signature and mixtures; in S-mode, an artificial mixture of the single-cell reference is used to estimate and remove platform-specific gene biases.
3. **Group-mode purification:** across many samples with estimated fractions $F$, solve $M \approx G F$ for the cell-type expression $G$ (non-negative least squares).
4. **High-resolution mode:** per-sample cell-type expression, estimated from a sliding neighbourhood of samples with similar composition.

⚖️ **Trade-offs:** scRNA-seq signatures cover new cell types/states, but they introduce platform differences that must be corrected. Purification gives cell-type expression without sorting, but it is reliable only for genes with sufficient signal and cell types with sufficient abundance.

## Evaluation

Validated against flow cytometry, sorted cells and scRNA-seq ground truth in tumours (e.g. melanoma, NSCLC), showing accurate fractions and recovery of cell-type-specific expression differences (e.g. in tumour-associated immune cells).

## Exam-style question

**Q1 (1.5 pts).** What does "digital purification" mean in CIBERSORTx, and how is group-mode expression estimated?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Digital purification means computationally inferring the gene expression profile of each cell type from bulk tissue data, without physically sorting cells. In group mode, CIBERSORTx first estimates cell-type fractions for many bulk samples and then, assuming each bulk profile is a linear combination of cell-type profiles weighted by these fractions, solves a non-negative least-squares problem across samples to recover an average expression profile for each cell type in the group.

**Grading keywords:** expression without sorting (0.5); fractions first, then regression across samples (1).

</details>

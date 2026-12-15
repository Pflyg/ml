# BayesPrism: Bayesian Deconvolution with a Single-Cell Reference

**Paper:** Chu, T., Wang, Z., Pe'er, D. & Danko, C. G. "Cell type and gene expression deconvolution with BayesPrism enables Bayesian integrative analysis across bulk and single-cell RNA sequencing in oncology." *Nature Cancer* 3, 505–517 (2022). [doi:10.1038/s43018-022-00356-3](https://doi.org/10.1038/s43018-022-00356-3)
**Lecture link:** L6 (deconvolution; reference-based with scRNA-seq).
**Keywords:** Bayesian deconvolution, scRNA-seq reference, Dirichlet prior, multinomial, Gibbs sampling, cell-type-specific expression, malignant cells, embedding learning, batch effects, TCGA, glioblastoma, head and neck cancer

> **TL;DR.** BayesPrism uses a **scRNA-seq reference** (cell types and, for tumours, malignant states) as a **prior** and jointly infers each bulk sample's **cell-type proportions** and **cell-type-specific expression** with a Bayesian model (Gibbs sampling). Because it re-estimates expression per sample, it is robust to **batch and biological differences** between the reference and the bulk data, which is especially important for **malignant cells**, which differ between patients.

## Model (computation)

- **Reference:** cell-type profiles $\phi_t$ from scRNA-seq (normalised mean expression per cell type), used as a prior.
- **Generative model for bulk reads:** each read in sample $n$ is assigned to a cell type $t$ (with probability ∝ proportion $\theta_{nt}$) and then to a gene from that cell type's (sample-specific) profile.
$$
\theta_n\sim\text{Dirichlet}(\alpha),\qquad X_{n\cdot}\mid \theta_n,\psi_n \sim \text{Multinomial}\Big(N_n,\ \sum_t \theta_{nt}\,\psi_{nt\cdot}\Big)
$$
  with sample-specific profiles $\psi_{nt}$ centred on the reference $\phi_t$.
- **Inference:** Gibbs sampling of read-to-cell-type allocations gives posterior proportions $\hat\theta$ and per-sample cell-type expression $\hat Z_{ntg}$ (reads of gene $g$ from type $t$).
- **Updated step:** profiles of non-malignant types are re-estimated jointly across samples (shared), while malignant profiles are sample-specific.

⚖️ **Trade-offs**

| Gain | Cost |
|---|---|
| Robust to reference–bulk mismatch; gives cell-type-specific expression (e.g. malignant-cell expression per patient) | Needs a good scRNA-seq reference with all relevant types |
| Uncertainty via posterior | Computationally heavier than regression methods |
| Handles many cell types | Missing types in the reference still bias results |

## Evaluation

Pseudo-bulk from scRNA-seq with held-out patients, comparison against CIBERSORTx, MuSiC and others, application to TCGA (glioblastoma, head and neck), recovering malignant-cell expression programmes and their association with tumour microenvironment composition.

## Exam-style question

**Q1 (1.5 pts).** Why does BayesPrism estimate sample-specific cell-type expression rather than using fixed reference profiles?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Expression profiles in the scRNA-seq reference differ from those in the bulk samples because of technical batch effects between platforms and because of biological variation, particularly for malignant cells, whose expression is patient-specific. Fixed reference profiles would therefore introduce systematic errors into the estimated proportions. By treating the reference only as a prior and inferring each sample's own cell-type-specific expression, BayesPrism absorbs these differences, which improves the accuracy of the proportions and additionally yields the expression of each cell type in each sample.

**Grading keywords:** batch + biological mismatch (0.75); reference as prior, per-sample profiles (0.75).

</details>

# OmicsTweezer: Distribution-Independent Deconvolution with Optimal Transport

**Paper:** Yang, X. *et al.* (Xia lab, OHSU Knight Cancer Institute). "OmicsTweezer: a distribution-independent cell deconvolution model for multi-omics data." *Cell Genomics* (2025). [doi:10.1016/j.xgen.2025.100950](https://doi.org/10.1016/j.xgen.2025.100950)
**Lecture link:** L6 (deconvolution). Compare [DOT](papers/dot.md) (OT for spatial mapping) and [BayesPrism](papers/bayesprism.md).
**Keywords:** deep learning deconvolution, optimal transport, domain adaptation, batch effect, pseudo-bulk, single-cell reference, multi-omics, proteomics, spatial transcriptomics, prostate cancer, colon cancer, nonlinear

> **TL;DR.** Deep-learning deconvolvers trained on pseudo-bulk mixtures from scRNA-seq often fail on real bulk data because the two have different distributions (batch effects). OmicsTweezer trains a **deep network** on pseudo-bulk mixtures with known proportions and uses **optimal transport (OT)** to **align the latent distributions** of the pseudo-bulk (source) and real bulk (target) data. This makes the predictor "distribution-independent". It was applied to bulk RNA-seq, proteomics and spatial data, with tests on simulations and on prostate and colon cancer samples.

## Key ideas (computation)

1. **Simulate training data:** sample cells from a labelled scRNA-seq reference into pseudo-bulk mixtures with known proportions.
2. **Encoder + regressor:** a neural network maps a mixture to latent features, then to proportions (softmax so they sum to one).
3. **OT alignment:** add a loss equal to the (entropic) **Wasserstein distance** between the latent features of pseudo-bulk and real bulk samples, so the encoder learns features on which both distributions coincide (unsupervised domain adaptation).
4. **Inference:** apply to real bulk samples.

⚖️ **Why OT?** Unlike matching only means (MMD with a simple kernel) or adversarial alignment, OT uses the geometry of the feature space and gives a stable, well-defined distance between distributions. It assumes that the *composition* of real and simulated data is comparable enough that aligning feature distributions does not erase genuine compositional differences (the same caveat as GLUE's adversarial alignment).

## Limitations

The reference must contain the relevant cell types; aligning distributions can over-correct when real samples differ systematically in composition from simulations; deep models need careful validation on independent ground truth (flow cytometry, IHC).

## Exam-style question

**Q1 (1.5 pts).** Why do deep deconvolution models trained on pseudo-bulk often fail on real bulk data, and how does OmicsTweezer address it?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Pseudo-bulk mixtures are built from single-cell data, so they carry the technical characteristics of the single-cell platform, such as dropout, gene-length bias and capture efficiency, which differ from real bulk sequencing. A network trained only on pseudo-bulk therefore learns features that do not transfer to the real bulk distribution. OmicsTweezer adds an optimal transport loss that minimises the Wasserstein distance between the latent representations of pseudo-bulk and real bulk samples, so the model learns features on which the two distributions are aligned before predicting proportions.

**Grading keywords:** domain shift single-cell vs bulk (0.75); OT alignment of latent distributions (0.75).

</details>

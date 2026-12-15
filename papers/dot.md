# DOT: Multi-Objective Optimal Transport Between Single-Cell and Spatial Omics

**Paper:** Rahimi, A., Vale-Silva, L. A., Fälth Savitski, M., Tanevski, J. & Saez-Rodriguez, J. "DOT: a flexible multi-objective optimization framework for transferring features across single-cell and spatial omics." *Nature Communications* 15, 4994 (2024). [doi:10.1038/s41467-024-48868-z](https://doi.org/10.1038/s41467-024-48868-z)
**Lecture link:** L6/L11 (deconvolution, spatial integration). Compare [OmicsTweezer](papers/omicstweezer.md), [SpatialGlue](papers/spatialglue.md).
**Keywords:** optimal transport, spatial deconvolution, label transfer, gene imputation, Visium, MERFISH, osmFISH, Frank–Wolfe, multi-objective, spatial smoothness, Jensen–Shannon, Brier score, Tangram, RCTD, cell2location, TACCO

> **TL;DR.** DOT transfers features (cell types, or unmeasured genes) from scRNA-seq to spatial data by solving an **optimal-transport-like assignment** that balances several objectives at once: spot-level expression matching, cell-population centroid matching, per-gene spatial-map matching, **spatial smoothness**, and agreement with **prior abundances**. It works for **high-resolution** data (each spot ≈ one cell, e.g. MERFISH) and **low-resolution** data (spots with several cells, e.g. Visium), and is solved efficiently with **Frank–Wolfe**.

## Objective (weighted sum)

| Term | Meaning |
|---|---|
| $d_i$ | Cosine-based mismatch between each spot's expression and the expression of the cells assigned to it (with a sparsity parameter θ pushing towards near-binary assignments) |
| $d_c$ | Mismatch of cell-population centroids between the reference and their mapped spatial counterparts |
| $d_g$ | Per-gene mismatch of spatial expression maps |
| $d_S$ | **Spatial smoothness:** neighbouring spots with similar expression should get similar compositions (Jensen–Shannon) |
| $d_A$ | Deviation from **prior abundances** of cell populations (if known) |

- **Resolution handling:** high-resolution spots get $n_i = 1$ cell; low-resolution spots get an upper bound on cell number and the model estimates spot size.
- **Solver:** Frank–Wolfe. The linearised subproblem splits into one independent problem per spot with a closed-form solution, so it scales.

## Evaluation

- **Data:** MERFISH mouse motor cortex (~280k cells), osmFISH somatosensory cortex, ISS developing heart, LIBD DLPFC Visium (12 samples), breast cancer ST/Visium/Xenium.
- **Baselines:** high resolution: NovoSpaRc, Tangram, TACCO, SingleR, Seurat, Harmony, random forests. Low resolution: cell2location, CARD, CytoSpace, RCTD, SPOTlight, TACCO, Tangram, Seurat, Harmony, NovoSpaRc.
- **Metrics:** accuracy, Brier score, Jensen–Shannon divergence; cosine similarity for imputed gene maps.
- **Result example:** on DLPFC, median accuracy > 73% with matched references and 64% with unmatched references (TACCO 69% → 57%; others < 50%).

⚖️ **Trade-off:** multiple objectives make DOT flexible and robust, but the weights are hyperparameters, and the spatial smoothness term can blur sharp boundaries (similar to the Moran's I issue in SpatialGlue).

## Exam-style question

**Q1 (2 pts).** Why does DOT include a spatial smoothness term, and when could it hurt?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Spatial transcriptomics measurements are noisy and low-resolution spots mix several cells, so assigning each spot independently can produce fragmented, implausible compositions. The smoothness term encourages neighbouring spots with similar expression to receive similar cell-type compositions, which exploits the spatial structure of tissues to denoise the mapping. It could hurt in tissues with sharp boundaries or highly intermixed cell populations, such as infiltrating immune cells in tumours, where neighbouring spots truly differ and smoothing would blur real differences.

**Grading keywords:** noise / mixed spots, exploit spatial coherence (1); sharp boundaries or disordered tissue (1).

</details>

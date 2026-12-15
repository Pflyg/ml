# SpatialGlue: Spatial Multi-omics Integration with Dual Attention

**Paper:** Long, Y., Ang, K. S. *et al.* "Deciphering spatial domains from spatial multi-omics with SpatialGlue." *Nature Methods* 21, 1658–1667 (2024). [doi:10.1038/s41592-024-02316-4](https://doi.org/10.1038/s41592-024-02316-4)
**Lecture link:** L11 (single-cell and spatial integration). **This was the 2024 exam paper** (see [Exam Playbook](exam-playbook.md)).
**Keywords:** spatial multi-omics, GCN, graph neural network, within-modality attention, cross-modality attention, Moran's I, Jaccard, spatial ATAC-RNA-seq, CITE-seq, SPOTS, Stereo-CITE-seq, reconstruction loss, correspondence loss

> **TL;DR.** Each spot is measured in two modalities (RNA plus protein, ATAC or a histone mark). SpatialGlue builds a **spatial kNN graph** and a **feature kNN graph** per modality and encodes each with a GCN. A **within-modality attention** layer weighs the spatial vs feature view. A **cross-modality attention** layer weighs the modalities per spot. The result is a joint embedding that is clustered into spatial domains. It is trained unsupervised on each dataset with **reconstruction + correspondence** losses.

## 1. Technology and biology

| Assay | Modalities on the same section | Relationship |
|---|---|---|
| Spatial ATAC-RNA-seq | Chromatin accessibility + gene expression | Open chromatin at promoters/enhancers permits TF binding, which regulates transcription |
| Spatial CUT&Tag-RNA | Histone mark (H3K27ac active enhancers, H3K4me3 active promoters, H3K27me3 repression) + RNA | Marks indicate regulatory state |
| 10x Visium (CytAssist) RNA + protein, Stereo-CITE-seq, SPOTS | RNA + surface proteins (antibody-derived tags, ADT) | Protein ≈ downstream of RNA but post-transcriptionally regulated |

## 2. Inputs → outputs

| Stage | Shape / content |
|---|---|
| Raw | Spots × genes (≈23–32k), spots × peaks / bins, spots × proteins (21–51 ADTs; SPOTS ≤ 32) |
| Preprocessing | RNA: log-norm, 3,000 HVGs → PCA. ATAC: LSI. Protein: CLR → PCA. All reduced to the **same dimension** (e.g. 50 for brain, 22/21 for thymus/spleen, matching the protein panel) |
| Graphs per modality | Spatial kNN (r = 3 nearest spots) and feature kNN on PCA (k = 20) |
| Output | Joint embedding $z_i$ per spot → clustering (spatial domains) + attention weights (interpretability) |

## 3. Method (the math examiners asked for)

GCN encoder per modality $m$ and per graph $t\in\{\text{spatial},\text{feature}\}$ gives $h_i^{t}$.

**Within-modality attention**
$$
e_i^t = q^\top \tanh\!\left(W^{\text{intra}}h_i^t + b^{\text{intra}}\right),\quad
\alpha_i^t = \frac{\exp(e_i^t)}{\sum_{t'}\exp(e_i^{t'})},\quad
y_i^m = \sum_t \alpha_i^t h_i^t
$$

**Cross-modality attention**
$$
g_i^m = v^\top \tanh\!\left(W^{\text{inter}}y_i^m + b^{\text{inter}}\right),\quad
\beta_i^m = \frac{\exp(g_i^m)}{\sum_{m'}\exp(g_i^{m'})},\quad
z_i=\sum_m \beta_i^m y_i^m
$$

Weights are **per spot** and sum to 1. Intuition: $\alpha$ = "trust spatial neighbours vs expression neighbours", $\beta$ = "which modality defines this spot's identity".

## 4. Training and loss

- **No separate training set**: trained unsupervised on each dataset it is evaluated on (like scVI).
- **Reconstruction:** a modality-specific GCN decoder maps $Z\to\hat h^m$:
  $\mathcal L_{\text{recon}}=\gamma_1\sum_i\lVert x_i^1-\hat h_i^1\rVert^2+\gamma_2\sum_i\lVert x_i^2-\hat h_i^2\rVert^2$
- **Correspondence:** decode modality-1's representation through modality-2's decoder and re-encode it with modality-2's encoder, giving $\hat y^1$, which must match $y^1$ (and vice versa):
  $\mathcal L_{\text{corr}}=\gamma_3\sum_i\lVert y_i^1-\hat y_i^1\rVert^2+\gamma_4\sum_i\lVert y_i^2-\hat y_i^2\rVert^2$
- $\mathcal L=\mathcal L_{\text{recon}}+\mathcal L_{\text{corr}}$; the $\gamma$s are set empirically per technology.
- ⚖️ Reconstruction keeps the latent space faithful to the original data. Correspondence **aligns the modality manifolds**, which reconstruction alone does not guarantee.

## 5. Benchmark

| Group | Methods |
|---|---|
| Non-spatial single-cell multi-omics (7) | Seurat (WNN), totalVI, MultiVI, MOFA+, MEFISTO, scMM, StabMap |
| Spatial single-omics (3) | SpaGCN, STAGATE, GraphST (on concatenated features) |

- **Parameters:** all baselines run with **defaults**. Some were dropped where inapplicable (totalVI is CITE-seq only; MEFISTO > 12 h on brain).
- **Metrics:** supervised (simulated + annotated lymph node): ARI, NMI, AMI, homogeneity, V-measure, mutual information. Unsupervised: **Moran's I** (spatial autocorrelation of cluster labels) and **Jaccard** (kNN overlap between each modality and the joint space).
- **Results:** best on all simulated metrics; lymph node median Moran's I 0.62 and best Jaccard; more cortical layers resolved in brain. About 5 min for 9,752 spots on one GPU.

## 6. Critique (the high-value points)

- **Fairness:** defaults reflect practice, but inputs differ wildly and some tools aren't designed for spatial multi-omics. Fix: tune the 1–2 best competitors; give all methods identical PCA inputs.
- **Moran's I** rewards spatial compactness, which is wrong for disordered tissue (tumours). Jaccard is still fine there.
- **Attention-weight trends** (RNA > protein; ATAC > RNA; H3K27ac > RNA) may simply track the **number of measured features** per modality. The authors don't test this. Test with equal feature counts or in simulations.
- **Equal dimensions** are forced by the smallest modality (protein). The authors argue it's "not overly restrictive", and a Supplementary ablation shows PCA ≈ full input with no gain beyond about 25 PCs.
- **Loss ablation** (Extended Data Fig. 5g–h): one dataset, Moran's I only. Do it systematically on all datasets with supervised metrics.

## 7. Exam-style questions

**Q1 (2 pts).** Why can a high Moran's I be undesirable?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Moran's I measures spatial autocorrelation of cluster labels; high = compact, homogeneous domains. In disordered tissue (cancer, infiltrating immune cells), the truth is spatially mixed, so a correct method should score *lower*. Moran's I also rewards oversmoothing by spatial graphs. **Keywords:** spatial autocorrelation (0.5), range −1…1 (0.5), disordered tissue (0.5), oversmoothing / Jaccard still valid (0.5).

</details>

**Q2 (2 pts).** Write the cross-modality attention and explain it.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** $g_i^m=v^\top\tanh(W y_i^m+b)$, $\beta_i^m=\text{softmax}_m(g_i^m)$, $z_i=\sum_m\beta_i^m y_i^m$. A learned per-spot importance of each modality; it sums to 1. **Keywords:** score → softmax → weighted sum (1), per spot (0.5), interpretation as modality importance (0.5).

</details>

**Q3 (2 pts).** Propose an experiment testing whether modality weights reflect biology rather than feature counts.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Subsample the richer modality to the same number of raw features as the protein panel (or simulate modalities with equal feature counts but different informativeness) and check whether the weight ranking persists. Also permute a modality's features to destroy its signal: its weight should drop. **Keywords:** equalise feature counts (1), control or simulation (0.5), expected outcome (0.5).

</details>

**Sources:** [PMC full text](https://pmc.ncbi.nlm.nih.gov/articles/PMC11399094/) · 2024 past paper with grading scheme.

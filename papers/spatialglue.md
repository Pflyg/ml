# SpatialGlue: Spatial Multi-omics Integration with Dual Attention

**Paper:** Long, Y., Ang, K. S. *et al.* "Deciphering spatial domains from spatial multi-omics with SpatialGlue." *Nature Methods* 21, 1658–1667 (2024). [doi:10.1038/s41592-024-02316-4](https://doi.org/10.1038/s41592-024-02316-4)
**Lecture link:** L11 (single-cell and spatial integration). **This was the 2024 exam paper** (see [Exam Playbook](exam-playbook.md)).
**Keywords:** spatial multi-omics, GCN, graph neural network, within-modality attention, cross-modality attention, Moran's I, Jaccard, spatial ATAC-RNA-seq, CITE-seq, SPOTS, Stereo-CITE-seq, reconstruction loss, correspondence loss

**Recent (2025–26):** [Nicheformer](papers/nicheformer.md).


**See also:** [MrVI](papers/mrvi.md).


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

**Q4.** Which two molecular features does spatial ATAC-RNA-seq profile, and are they related?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The assay profiles chromatin accessibility and gene expression on the same tissue section, so each spot carries both an ATAC and an RNA measurement with its spatial coordinates preserved. The two are related causally rather than independent: open chromatin at promoters and enhancers is what allows transcription factors and the transcriptional machinery to bind, so accessibility determines which genes can be transcribed and therefore shapes the expression profile measured in the same spot. The relationship is nonetheless imperfect, because an accessible element may be poised rather than active and because expression is additionally controlled post-transcriptionally, which is precisely why integrating both modalities adds information beyond either alone.

**Grading keywords:** chromatin accessibility and gene expression on one section (0.5); open chromatin enables TF and machinery binding, regulating transcription (0.75); imperfect coupling motivates integration (0.25).

</details>

**Q5.** Why do the number of features differ so much between modalities, why is that a problem for this model, and what did the authors do?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The modalities are measured by different technologies with different feature spaces: RNA sequencing covers the whole transcriptome, on the order of twenty-three to thirty-two thousand genes, chromatin assays cover very large numbers of genomic regions or bins, whereas protein measurement relies on antibody panels and is therefore limited to a few tens of targets, from twenty-one to fifty-one antibody-derived tags in the datasets used, with the SPOTS platform capturing up to thirty-two surface proteins. This is a problem because the model requires the same number of input dimensions for each modality, so all modalities are limited by the one with the fewest captured features, usually protein, and information from the richer modality can be lost. The authors therefore reduce every modality to a common low dimension by principal component analysis, argue in the discussion that the thirty-two proteins of SPOTS are not overly restrictive, and show in a supplementary ablation that the reduced input performs comparably to the full input and that adding components beyond about twenty-five does not help.

**Grading keywords:** different technologies, whole transcriptome or many regions versus small antibody panels with numbers (0.75); model needs equal dimensions, limited by the smallest modality (0.75); PCA to a common dimension, with the ablation and discussion evidence (0.5).

</details>

**Q6.** Against which methods was SpatialGlue compared, how were their parameters chosen, and give one reason the comparison is fair and one reason it is not.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It was compared against seven non-spatial single-cell multi-omics integration methods, namely Seurat with weighted nearest neighbours, totalVI, MultiVI, MOFA+, MEFISTO, scMM and StabMap, and against three spatial single-omics methods, SpaGCN, STAGATE and GraphST, applied to concatenated features from both modalities. All competing methods were run with their default parameters. The comparison is fair in the sense that most users do run these tools with defaults, so the benchmark reflects realistic practice rather than an idealised best case that few would achieve. It is unfair in that the inputs given to the different methods vary widely and several of the tools were never designed for spatially resolved multi-omics data at all, so they are being evaluated outside their intended domain, and only the authors' own method benefited from tuning to this setting.

**Grading keywords:** seven non-spatial multi-omics methods named (0.75); three spatial single-omics methods named (0.5); default parameters (0.25); fair because defaults are realistic, unfair because inputs differ and tools are off-domain (0.5).

</details>

**Q7.** Propose an experiment that would improve the fairness of that benchmark, and say what shortcoming it addresses.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** I would select the one or two best-performing competing methods and tune their hyperparameters on the same datasets with the same budget that was spent on SpatialGlue, reporting their optimised rather than default performance. This addresses the central shortcoming that only the proposed method was developed and tuned for this task, so the reported margin partly measures tuning effort rather than method quality. I would strengthen it further by standardising the inputs, giving every method the same principal components from the same preprocessing so that differences cannot arise from preprocessing choices, by excluding or clearly flagging methods that cannot in principle use spatial information, and by repeating each method over several random seeds and reporting variability, since a margin smaller than the seed-to-seed variation is not evidence of superiority.

**Grading keywords:** tune the top competitors with a matched budget (0.75); addresses tuning asymmetry (0.5); identical inputs, flag off-domain tools, multiple seeds with variability (0.75).

</details>

**Q8.** Describe the general trends in the attention weights on the non-simulated datasets and name a confounder, stating whether the authors addressed it.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Across the real datasets the cross-modality weights show that RNA is generally weighted above protein, while ATAC is weighted above RNA and the H3K27ac histone mark is also weighted above RNA, and the within-modality weights show that the spatial graph and the feature graph are weighted roughly equally, with the spatial graph sometimes exceeding the RNA feature graph; these trends are visible in the main attention figures and the corresponding supplementary panels. A clear confounder is the number of features originally measured in each modality, since the ranking of modality importance tracks that number, with the small antibody panels receiving the lowest weights and the large chromatin feature spaces the highest, so the attention weights may reflect how much data each modality supplies rather than how informative it is biologically. The authors do not address this, and the natural test would be to repeat the analysis with an equal number of measured features per modality or on simulated data where informativeness is controlled by construction.

**Grading keywords:** RNA above protein, ATAC and H3K27ac above RNA, spatial roughly equal to feature graph (0.75); confounder is the original number of measured features (0.5); not addressed, with the controlled test proposed (0.5).

</details>

**Q9.** Did the authors assess the contribution of the loss components, and how would you improve that assessment?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** They did perform an ablation, reported in the extended data, in which the model was trained with and without the loss components and the resulting clusterings were compared, which does show that the components help. The assessment is nonetheless weak: it uses a single dataset, is barely discussed in the text, and quantifies the result with Moran's I alone, a metric that rewards spatial compactness and therefore favours any change that smooths the output, so it cannot distinguish a genuinely better integration from a more heavily smoothed one. I would make the ablation systematic by removing each component in turn, including the reconstruction terms for each modality and each correspondence direction separately, running it across all datasets rather than one, reporting supervised metrics such as the adjusted Rand index and normalised mutual information wherever annotations or simulations provide ground truth, adding the Jaccard neighbourhood metric alongside Moran's I, and repeating over several seeds so that the effect of each component can be compared with run-to-run variability.

**Grading keywords:** yes, an extended-data ablation comparing clusterings (0.5); criticism: one dataset, barely discussed, Moran's I alone which rewards smoothing (0.75); systematic per-component ablation on all datasets with supervised metrics and seeds (0.75).

</details>

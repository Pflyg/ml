# CDState: Malignant Cell States from Bulk Tumour RNA-seq Without References

**Paper:** Kraft, A., Yates, J. & Boeva, V. "Resolving malignant cell heterogeneity from bulk tumor RNA-seq data with CDState" (earlier title: "CDState: an unsupervised approach to predict malignant cell heterogeneity in tumor bulk RNA-sequencing data"). *bioRxiv* 2025.03.01.641017; published version reported as *Cancer Research* (2026). [bioRxiv](https://doi.org/10.1101/2025.03.01.641017)
**Lecture link:** L6 (deconvolution; Boeva lab). Compare [CIBERSORT](papers/cibersort.md), [BayesPrism](papers/bayesprism.md), [deconvolution benchmark](papers/deconvolution-benchmark.md).
**Keywords:** unsupervised deconvolution, NMF, constrained NMF, sum-to-one, cosine similarity regularisation, simulated annealing, malignant cell states, intratumour transcriptional heterogeneity, tumour purity, ABSOLUTE, TCGA, 33 cancer types, EMT, hypoxia, MYC targets, TP53, KRAS, survival

> **TL;DR.** Reference-based deconvolution can only find predefined cell types, and generic unsupervised methods focus on broad cell types. **CDState** is an **NMF**-based unsupervised method that recovers **malignant cell states** and their proportions from bulk RNA-seq. It adds **sum-to-one constraints** on proportions and a **cosine-similarity penalty** that pushes source profiles apart, so similar malignant states can be disentangled. Applied to **33 TCGA cancer types (9,669 samples, 193 states)**, it identifies recurrent programmes (EMT, MYC targets, oxidative phosphorylation) and links state composition to mutations, mostly **TP53**, and to survival.

## 1. Model (computation)

$$
\min_{W\ge0,\,H\ge0}\ \alpha\,\lVert X - W H^\top\rVert_F^2 + \beta\,\text{MeanCosine}(W)\quad \text{s.t. proportions sum to 1 per sample}
$$

- $X$: genes × samples (bulk); $W$: genes × K (state/cell-type profiles); $H$: samples × K (proportions).
- **MeanCosine(W):** mean pairwise cosine similarity of source profiles. Penalising it encourages **distinct** sources (it counters NMF's tendency to merge similar states).
- **Two steps:** (1) constrained NMF with β = 0 (reconstruction only); (2) β is gradually increased to separate sources, then reduced back to 0 for a final reconstruction pass (inspired by **simulated annealing**).

⚖️ The sum-to-one constraint gives directly interpretable proportions and removes NMF's scaling ambiguity. The cosine term trades a little reconstruction accuracy for better separation of similar states.

## 2. Which components are malignant? Choosing K

- **Malignant vs microenvironment:** a greedy search over components (ranked by correlation with tumour purity) picks the subset whose summed proportions best correlate with **purity** (from ABSOLUTE).
- **Choosing K:** pick the K that maximises the correlation between inferred malignant proportion and purity, using runs whose number of malignant states matches the mode across runs; check for a plateau in the number of malignant states.

## 3. Validation

- **Bulkified (pseudo-bulk) scRNA-seq** from five cancer types (glioblastoma, lung adenocarcinoma, breast cancer, high-grade serous ovarian carcinoma, squamous cell carcinoma), so true state proportions and profiles are known.
- **Baselines:** unsupervised methods (Archetype Analysis, debCAM, Linseed, CellDistinguisher) and, for proportions, the supervised InstaPrism.
- **Metrics:** Pearson correlation, RMSE/relative RMSE and the Bray–Curtis index for proportions and profiles; overall score = Σ(1 − rRMSE) + Σ(1 − BC) across datasets.

## 4. TCGA findings

EMT ("the key driver" of malignant heterogeneity), MYC targets and oxidative phosphorylation were the most frequently enriched hallmarks. Higher heterogeneity was associated with worse survival in KIRC, HNSC and BRCA and with better survival in LIHC and UCEC. **TP53** mutations were most often associated with state proportions, consistent with TP53 loss driving transcriptional plasticity.

## 5. Limitations

Dependence on purity estimates (ABSOLUTE purity is measured on different tumour pieces); choosing the number of components is hard; associations with genetic drivers need experimental validation; pseudo-bulk validation may not reflect real bulk biases.

## 6. Exam-style questions

**Q1 (2 pts).** Why does CDState add a cosine-similarity penalty to NMF, and why is it annealed?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Malignant cell states within a tumour often have very similar expression profiles, and plain NMF tends to merge such similar sources or split variation arbitrarily, because many factorisations reconstruct the data almost equally well. Penalising the mean pairwise cosine similarity between source profiles pushes the solution towards distinct, separable states. The penalty is first increased gradually and then reduced back to zero, in the spirit of simulated annealing: the increase moves the solution towards well-separated sources, and the final unpenalised phase restores an accurate reconstruction of the bulk data without the bias introduced by the penalty.

**Grading keywords:** similar states merge / non-uniqueness (0.75); cosine penalty separates sources (0.5); annealing: separate then refit reconstruction (0.75).

</details>

**Q2 (1.5 pts).** How does CDState decide which components represent malignant cells, and what is the weakness of this approach?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** CDState ranks components by the correlation of their proportions with tumour purity and greedily selects the subset whose summed proportions best correlate with purity, labelling these components as malignant. The weakness is that the approach depends entirely on external purity estimates, which are noisy and, in TCGA, are derived from different pieces of tumour tissue than the RNA, so errors in purity can cause malignant and non-malignant components to be misassigned.

**Grading keywords:** correlation with purity, greedy subset (0.75); dependence on noisy purity from other pieces (0.75).

</details>

# DriverOmicsNet: Graph Convolutional Multi-omics Exploration of Cancer Driver Genes

**Paper:** Dai, Y.-H., Chang, C.-J., Shen, P.-C., Jheng, W.-L., Lee, D.-J. & Chen, Y.-G. "DriverOmicsNet: an integrated graph convolutional network for multi-omics exploration of cancer driver genes." *Briefings in Bioinformatics* 26(4), bbaf412 (2025). [doi:10.1093/bib/bbaf412](https://doi.org/10.1093/bib/bbaf412) · [PubMed 40692180](https://pubmed.ncbi.nlm.nih.gov/40692180/)
**Lecture link:** Multi-omics integration and graph neural networks (pairs with [SurvBoard](papers/survboard.md) for the evaluation critique).
**Keywords:** graph convolutional network, GCN, multi-omics, STRING PPI, WGCNA, co-expression, cancer driver genes, DriverDBv3, TopKPooling, GNNExplainer, HRD, stemness, immune cluster, tumour stage, survival, TCGA, GTEx, accuracy, F1, MCC, AUC

> **TL;DR.** Each patient is represented as a **graph whose nodes are cancer driver genes** carrying multi-omics node features (expression, CNV, mutation, methylation). Two graphs are used per cancer type: a **STRING protein–protein interaction** graph (prior knowledge) and a **WGCNA co-expression** graph (data-derived). Each is encoded by its own GCN, and the two latent vectors are concatenated to predict five binary phenotypes: **HRD, stemness, immune cluster, tumour stage and survival**. Combining both graphs beat either alone; **GNNExplainer** identified the most important nodes, edges and omics layers.

## 1. Inputs → outputs

| | Content |
|---|---|
| Nodes | Cancer driver genes from DriverDBv3, 8 features each |
| Node features | mRNA expression, CNV (GISTIC2), binary somatic mutation (MC3), and methylation (probes grouped by region, compressed per gene with an autoencoder) |
| Edges | STRING PPI (combined score > 0.4) and WGCNA (distance correlation, thresholded to a comparable edge count) |
| Architecture | Per graph: 4 GCN layers (ReLU) + TopKPooling + global pooling + concatenation of layer outputs + MLPs; then the two graph embeddings are concatenated and passed through two MLPs |
| Targets | HRD (median split), stemness (median split), immune cluster (from hierarchical clustering of 68 immune signatures), stage (1–2 vs 3–4), survival (median split) |
| Data | TCGA via UCSC Xena: 15 cancer types, 5,555 tumours; GTEx healthy tissue (2,656 samples) as mRNA controls; 8:2 split with fivefold cross-validation |

## 2. Results and interpretation

- WGCNA-based models beat STRING-only models on all five labels; the **combined** model improved test accuracy by about 0.1% (HRD) up to 15.2% (survival).
- Best models: STAD for HRD (AUC 0.9604, MCC 0.8368, F1 0.9102); SKCM for immune cluster (AUC 0.9195, MCC 0.7745). Immune-cluster models were the most accurate overall (≈89–95%); **no survival model reached the top 30**.
- **GNNExplainer** node/edge masks: gene expression was the most important feature type, then CNV; mutation status least; methylation importance varied by cancer type.

⚖️ **Critique for exams.** The targets are **median splits of continuous quantities** (HRD, stemness, survival), which makes the task artificially balanced and discards information. Immune cluster is itself **derived by clustering expression signatures**, so predicting it from expression is partly circular, which plausibly explains why those models score highest while survival fails. MOGONET and similar methods are discussed but **not benchmarked directly**, so the comparisons are internal (STRING vs WGCNA vs combined). Any claim should be checked against a simple baseline such as penalised logistic regression on the same features.

## 3. Limitations (authors)

Dependence on data quality and completeness; no modelling of temporal change; high computational cost; untested on rare cancers and small cohorts; STRING has coverage gaps and possibly spurious interactions.

## 4. Exam-style questions

**Q1 (2 pts).** Why combine a STRING PPI graph with a WGCNA co-expression graph, and what does each contribute?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The STRING graph encodes prior knowledge of physical and functional protein interactions, which is independent of the dataset and therefore provides structure that is not fitted to the cohort, but it is incomplete and biased towards well-studied proteins. The WGCNA graph is built from correlations within the data, so it captures cancer-type-specific co-expression relationships that are missing from curated databases, but it risks encoding cohort-specific noise and confounders. Using both lets the two GCNs provide complementary views, and the paper reports that the combined model outperformed either graph alone, with the largest gain for the survival label.

**Grading keywords:** prior knowledge, dataset-independent but incomplete (0.75); data-driven, cancer-specific but noisy (0.75); complementarity and empirical gain (0.5).

</details>

**Q2 (2 pts).** The immune-cluster models perform best and the survival models worst. Give a methodological explanation for each and propose a fairer evaluation.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The immune-cluster label was itself produced by hierarchically clustering immune gene-expression signatures, so the model is being asked to recover a label that is a deterministic function of the very expression features it receives, which makes the task partly circular and inflates accuracy. Survival, by contrast, depends on treatment, comorbidity, stage and chance in addition to tumour biology, and dichotomising it at the median also discards information and creates an arbitrary boundary near the split point, so molecular features alone can explain only a small part of it. A fairer evaluation would keep survival on its original censored scale and score it with a concordance index and an integrated Brier score rather than as a median split, would compare against a clinical-variables-only baseline and a penalised linear model on the same features, and would exclude labels derived from the input features or at least report them separately as a sanity check.

**Grading keywords:** immune label derived from expression → circularity (0.75); survival is multifactorial and dichotomised (0.75); proper survival metrics and baselines (0.5).

</details>

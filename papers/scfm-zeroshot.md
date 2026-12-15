# Zero-Shot Evaluation Reveals Limitations of Single-Cell Foundation Models

**Paper:** Kedzierska, K. Z., Crawford, L., Amini, A. P. & Lu, A. X. *Genome Biology* 26, 101 (2025). [doi:10.1186/s13059-025-03574-x](https://doi.org/10.1186/s13059-025-03574-x)
**Lecture link:** L8, after-lecture paper (graded). Model answers for "Is comparing zero-shot scFMs with trained baselines fair?"
**Keywords:** zero-shot, foundation model, scGPT, Geneformer, HVG, scVI, Harmony, AvgBIO, ARI, NMI, ASW, batch integration score, PCR, gene expression reconstruction, pretraining overlap, Tabula Sapiens, Immune atlas, Pancreas, PBMC

> **TL;DR.** Without fine-tuning (**zero-shot**), the cell embeddings of **Geneformer** and **scGPT** are often **worse than simply selecting 2,000 highly variable genes (HVG)**, and generally worse than scVI and Harmony for clustering and batch integration. scGPT only wins batch mixing on Tabula Sapiens and the Immune atlas, which were **part of its pretraining data**.

## 1. Setup

| Item | Details |
|---|---|
| Models | Geneformer (pretrained on 27.4M cells); scGPT random-init, kidney (814k), blood/bone marrow (10.3M), human (33M) |
| Baselines | HVG (2,000 genes), scVI, Harmony, **trained on each target dataset (with batch labels)** |
| Datasets (5) | Pancreas, PBMC 12k, PBMC 95k, Immune atlas, Tabula Sapiens |
| Tasks | (1) cell type clustering; (2) batch integration; (3) gene-expression reconstruction (pretraining objective) |

## 2. Metrics

| Task | Metric | Computation |
|---|---|---|
| Cell type clustering | **AvgBIO** | Mean of ARI, NMI and cell-type ASW (on Leiden clusters of the embedding) |
| Batch integration | **Batch integration score** + **PCR** → Average Batch Score | Silhouette w.r.t. batch averaged within cell types (rescaled so higher = better mixing); PCR = variance explained by batch, before vs after |
| Reconstruction | MSE (scGPT); Pearson of gene rankings (Geneformer) | Compared with predicting the mean |

## 3. Key results

- **HVG beats both Geneformer and scGPT across all metrics.** Geneformer is last on batch mixing.
- scGPT beats HVG/scVI/Harmony on AvgBIO **only for PBMC 12k**.
- scVI and Harmony beat scGPT on batch metrics for Pancreas and PBMC; scGPT beats them on **Tabula Sapiens and Immune**.
- scGPT-human slightly **underperforms** scGPT-blood, so more pretraining data didn't help.
- Reconstruction: scGPT (without embeddings) does worse than predicting the mean; Geneformer's median rank correlation is 0.56.
- **Overlap:** Pancreas partly in Geneformer's pretraining; Tabula Sapiens and Immune in scGPT's. The models didn't do consistently better on seen data.

## 4. Discussion points (graded questions)

**Why cell-type labels may be unsuitable for judging scFMs:** many labels were derived by HVG/PCA-based clustering pipelines plus marker annotation. The ground truth is therefore **biased toward HVG/PCA geometry**, so HVG baselines have a built-in advantage (circularity), and scFMs may capture valid structure that disagrees with these labels.

**Why scGPT wins batch mixing only on Tabula Sapiens and Immune:** these were in scGPT's pretraining corpus (memorised/familiar distributions). They are large, multi-tissue datasets where scGPT's broad pretraining helps align technologies; scVI/Harmony may under-integrate complex nested batch structures there.

**Is zero-shot vs trained baselines fair?**
- *Unfair to scFMs:* baselines see the target data and its batch labels; scFMs see neither.
- *Fair:* the claim of foundation models is general representations, and zero-shot is the regime needed for discovery without labels. Simple baselines are cheap to train, so the comparison reflects practice.

**Experiments to separate "poor representation" from "no batch information":**
- Give scFMs batch information without task labels: append batch tokens (scGPT supports condition tokens), or apply Harmony/linear batch regression **on top of** scFM embeddings and compare with Harmony on PCA.
- Linear probing: train a small classifier on frozen embeddings (cell type ↔ batch decodability).
- Compare pretrained vs **random-init** scGPT under identical post-hoc correction.
- Evaluate on datasets **guaranteed absent** from pretraining.

## 5. Exam-style questions

**Q1 (2 pts).** Outline the tasks and metrics used to compare scFMs with baselines.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Clustering: AvgBIO = mean(ARI, NMI, ASW). Batch integration: batch silhouette + PCR → Average Batch Score. Reconstruction: MSE / rank correlation vs mean predictor. Baselines HVG, scVI, Harmony on 5 datasets. **Keywords:** tasks (0.75), metric definitions (1), baselines (0.25).

</details>

**Q2 (1.5 pts).** Give one argument for and one against the fairness of comparing zero-shot scFMs to scVI/Harmony.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** One argument against fairness is that scVI and Harmony are trained directly on each target dataset and are additionally given the batch labels, whereas the foundation models see neither the dataset nor the batch structure, so the comparison contrasts a supervised, dataset-specific fit with a fully zero-shot one. One argument in favour of fairness is that general-purpose, label-free representations are precisely what foundation models are claimed to provide, and discovery settings in which labels are unknown are the situation where that claim matters, while scVI and Harmony are cheap enough to train that they represent realistic practice. A good answer adds that the cleanest resolution is to apply a post-hoc batch correction such as Harmony on top of the foundation-model embeddings, which separates the question of representation quality from the question of access to batch information. **Keywords:** 0.75 each.

</details>

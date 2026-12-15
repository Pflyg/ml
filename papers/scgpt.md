# scGPT: A Generative Foundation Model for Single-Cell Multi-omics

**Paper:** Cui, H., Wang, C., Maan, H. *et al.* "scGPT: toward building a foundation model for single-cell multi-omics using generative AI." *Nature Methods* 21, 1470–1480 (2024). [doi:10.1038/s41592-024-02201-0](https://doi.org/10.1038/s41592-024-02201-0)
**Lecture link:** L8, paper presentation 7. Critiqued in the zero-shot scFM evaluation (L8) and the perturbation-baseline paper (L9).
**Keywords:** foundation model, transformer, generative pretraining, attention mask, gene tokens, value binning, condition tokens, CELLxGENE, 33 million cells, GEP, GEPC, ECS, DAR, fine-tuning, cell type annotation, batch integration, multi-omic integration, perturbation prediction, GRN

> **TL;DR.** scGPT pretrains a transformer on **>33M cells** (CELLxGENE). Each cell is a set of **gene tokens + binned expression values (+ condition tokens)**. A specialised **attention mask** makes it generative: predict "unknown" genes' expression from "known" genes, iteratively. The pretrained model is **fine-tuned** for annotation, batch and multi-omic integration, perturbation response and gene-network inference.

## 1. Inputs → outputs

| Token stream | Content |
|---|---|
| Gene token $g_j$ | Learnable embedding per gene ID (vocabulary of ~tens of thousands of genes) |
| Value $x_j$ | **Per-cell value binning**: non-zero log-expression split into B quantile bins within each cell (e.g. 51 bins), so it is robust to depth/batch scaling |
| Condition tokens | Batch, modality, perturbation flags |
| Special | `<cls>` token → cell embedding |
| Input embedding | $h_j = \text{emb}_g(g_j) + \text{emb}_x(x_j) + \text{emb}_c(c_j)$ |
| Outputs | Cell embedding (`<cls>`), gene embeddings, predicted expression |

## 2. Generative pretraining

- Split each cell's genes into **known** and **unknown**. The attention mask lets unknown tokens attend only to known tokens (and themselves), not to other unknowns.
- **Loss:** MSE on predicted expression of unknown genes (gene-prompt generation). A cell-prompt variant generates from the cell embedding.
- Inference can be **iterative**: high-confidence predictions are added to the known set.
- ⚖️ Non-sequential data has no left-to-right order, so the mask emulates autoregression over a *set*.

## 3. Fine-tuning objectives

| Objective | Purpose |
|---|---|
| **GEP**: gene expression prediction (masked) | Retain expression-modelling ability |
| **GEPC**: GEP from the cell embedding | Force `<cls>` to encode the cell's profile |
| **ECS**: elastic cell similarity | Pull together cells whose embeddings exceed a similarity threshold (sharpens clusters) |
| **DAR**: domain adaptation via reverse back-propagation | Gradient-reversal batch classifier removes batch information |
| **DSBN**: domain-specific batch norm | Batch-specific normalisation layers |
| Classification / perturbation heads | Task-specific supervised losses |

## 4. Evaluation

- **Batch integration** (PBMC 10k, perirhinal cortex, etc.): scIB metrics (AvgBIO from ARI, NMI and cell-type ASW; batch ASW, graph connectivity). Compared with scVI, Seurat, Harmony.
- **Cell type annotation** (e.g. MS, pancreas, myeloid): accuracy, macro-F1; compared with scBERT, TOSICA, etc.
- **Multi-omic integration** (10x Multiome PBMC, BMMC, ASAP-PBMC): vs scGLUE, Seurat v4, scMoMat.
- **Perturbation** (Norman, Adamson, Replogle): Pearson delta on top DE genes, vs GEARS and linear baselines.
- **GRN inference:** attention maps and gene embeddings recover known pathways.

## 5. Critique (exam gold)

- **Zero-shot performance is weak:** Kedzierska *et al.* 2025 show scGPT/Geneformer embeddings often lose to HVG/scVI/Harmony without fine-tuning.
- **Perturbation:** Ahlmann-Eltze *et al.* 2025: no gain over additive/linear baselines.
- **Leakage:** pretraining on CELLxGENE overlaps with evaluation atlases (Tabula Sapiens, immune).
- **Unequal tuning:** scGPT is fine-tuned per task while baselines are often run with defaults.
- Value binning loses within-bin magnitude; the gain from pretraining vs randomly initialised fine-tuned models isn't always ablated.

## 6. Exam-style questions

**Q1 (2 pts).** How does scGPT make generative pretraining possible on non-sequential data?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Genes form an unordered set, so instead of causal left-to-right masking, scGPT randomly splits genes into known and unknown and uses an attention mask where unknown tokens attend only to known ones. It predicts their values (MSE), optionally iteratively adding confident predictions. **Keywords:** no order (0.5), known/unknown split + attention mask (1), MSE on values / iterative (0.5).

</details>

**Q2 (1.5 pts).** Why bin values per cell?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Absolute counts depend on sequencing depth and batch. Within-cell quantile bins make the representation relative and robust to scaling differences across datasets. Trade-off: loses magnitude resolution. **Keywords:** depth/batch robustness (1), resolution loss (0.5).

</details>

# scFoundation: Large-Scale Foundation Model on Single-Cell Transcriptomics

**Paper:** Hao, M., Gong, J., Zeng, X. *et al.* "Large-scale foundation model on single-cell transcriptomics." *Nature Methods* 21, 1481–1491 (2024). [doi:10.1038/s41592-024-02305-7](https://doi.org/10.1038/s41592-024-02305-7)
**Lecture link:** L7, after-lecture paper (graded). Compare scGPT (L8), the zero-shot scFM evaluation (L8) and perturbation baselines (L9).
**Keywords:** foundation model, xTrimoGene, asymmetric encoder–decoder, read-depth-aware pretraining, RDA, masked regression, T and S tokens, total counts, continuous value embedding, scBERT binning, Geneformer rank, 50 million cells, 19,264 genes, 100M parameters, read-depth enhancement, drug response, perturbation

> **TL;DR.** scFoundation is a ~100M-parameter transformer pretrained on **>50M human cells** over **19,264 genes**. It uses the **xTrimoGene** asymmetric design: the encoder processes only non-zero (and unmasked) genes, and a lighter decoder covers all genes. Its **read-depth-aware (RDA)** objective feeds a cell's downsampled profile plus two total-count tokens and asks the model to recover the full-depth profile. Genes are embedded from **continuous** values, not bins or ranks.

## 1. Motivation

- Goal: one pretrained model whose cell and gene embeddings **generalise across tissues, tasks and sequencing depths**.
- Challenges absent in text LLMs: (1) **no natural order** of genes (a cell is a set, not a sequence); (2) **huge, sparse inputs** (~20k genes, mostly zeros); (3) **technical noise from read depth** that varies across labs; (4) continuous values, not discrete tokens.

## 2. RDA pretraining objective

- From a cell with total counts $T$, generate an input by **hierarchical Bayesian downsampling** to source depth $S\le T$ (or keep $S=T$).
- **Input:** masked, downsampled expression vector + two indicator tokens: **T** (target total counts) and **S** (source total counts).
- **Output:** predict the masked genes' expression at the **target depth $T$**. Loss = MSE (regression) on masked positions.
- **Difference from MLM:** MLM recovers masked *discrete tokens* of the *same* input. RDA regresses *continuous values* and asks the model to **translate across depths** (S → T). This teaches depth invariance and enables "read-depth enhancement" at inference (set T > S).

## 3. Value embedding: three approaches

| Model | Expression representation | Information lost |
|---|---|---|
| **scFoundation** | Continuous value → learnable weighted combination of embedding vectors (soft lookup); no discretisation | Minimal |
| **scBERT** | Values **binned** into discrete levels (rounding) | Within-bin differences (1.99 vs 2.01 can map apart; distant values can share a bin) |
| **Geneformer** | **Rank** of genes by normalised expression; the sequence order is the representation | Absolute magnitudes and gaps between genes (only order kept); sensitive to ties/zeros |

## 4. Architecture

- **Embedding:** gene-identity embedding + value embedding.
- **Encoder (large transformer):** only on non-zero, unmasked genes (≈10% of genes), which saves compute.
- **Decoder (Performer-style, efficient attention):** all 19,264 genes, with zero/masked tokens re-inserted.
- Cell embedding: pooled encoder output (with T/S tokens).

## 5. Downstream tasks (claimed SOTA)

Read-depth enhancement, cell type annotation, **drug response prediction** (bulk + single cell; e.g. DeepCDR / SCAD pipelines with scFoundation embeddings), **perturbation prediction** (as GEARS input), gene module / GRN inference.

## 6. Critique (connect to other papers)

- **Ahlmann-Eltze 2025:** scFoundation-based perturbation predictions don't beat additive/linear baselines; atlas pretraining adds little over random embeddings.
- Most evaluations use **fine-tuning or embeddings plugged into task models**. Zero-shot quality is unclear (see Kedzierska 2025 for scGPT/Geneformer).
- Pretraining data may overlap with evaluation datasets (leakage).
- Huge compute; limited ablations separating "scale" from "objective".

## 7. Exam-style questions

**Q1 (2 pts).** Specify the inputs and outputs of RDA and the difference from MLM.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Input: a masked expression vector downsampled to depth S, plus tokens S (source total count) and T (target total count). Output: expression of masked genes at depth T, trained with MSE. MLM predicts masked discrete tokens of the same sample; RDA regresses continuous values and links different depths. **Keywords:** downsampling + S/T tokens (1), predict at T / MSE (0.5), contrast with MLM (0.5).

</details>

**Q2 (1.5 pts).** What do scBERT's and Geneformer's representations lose relative to scFoundation?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** scBERT: binning discards within-bin magnitude differences (resolution loss). Geneformer: rank encoding discards absolute expression levels and the size of differences between genes, keeping only order. **Keywords:** 0.75 each.

</details>

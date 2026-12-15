# H&Enium: An Aligned Latent Space for Pathology and Spatial Transcriptomics

**Paper:** "H&Enium: Applying Foundation Models to Computational Pathology and Spatial Transcriptomics to Learn an Aligned Latent Space." *bioRxiv* 2025.07.22.665986 (Boeva lab). [doi:10.1101/2025.07.22.665986](https://doi.org/10.1101/2025.07.22.665986)
**Lecture link:** Spatial omics and multimodal integration (L11-adjacent).
**Keywords:** contrastive learning, CLIP, BLEEP, soft alignment target, projection heads, frozen foundation models, UNI2, CONCH, CellPLM, scGPT, Xenium, single-cell H&E, cell type classification, PanNuke, gene expression prediction, PCC, RVD

> **TL;DR.** Xenium gives gene expression **and** an H&E image for the **same segmented single cells**, but spatial transcriptomics is expensive and low-throughput. H&Enium freezes a **pathology foundation model** (UNI2) and a **transcriptomics foundation model** (CellPLM) and trains only two small **projection heads** with a **contrastive loss**, so image and expression embeddings of the same cell land close together. The aligned image embeddings then classify cell types from H&E alone better than unaligned embeddings, which would let existing large H&E archives be analysed spatially.

## 1. Inputs → outputs

| | Content |
|---|---|
| Inputs | Per cell: a 224-pixel H&E patch $I$ and its gene expression vector $G$ (Xenium) |
| Encoders | Frozen UNI2 (image; CONCH compared) and frozen CellPLM (expression; scGPT compared) |
| Trainable | Two MLP projection heads $P_I$, $P_G$ |
| Output | Aligned embeddings; downstream: cell-type classification (L2-penalised logistic regression) and prediction of the top 50 variable genes from the image (PCA + ridge) |

## 2. The loss and the "soft alignment target"

Embeddings are L2-normalised and compared by cosine similarity; a soft cross-entropy is applied in both directions (image→expression and expression→image), weighted by λ. Three targets are compared:

| Target | Definition | Problem it addresses |
|---|---|---|
| **CLIP** | One-hot diagonal: only the exact paired cell is positive | Biologically wrong: two different cells of the same type are treated as negatives |
| **BLEEP** | Soft target computed from similarities in the **aligned** space | Target depends on the space being learned (can collapse or drift) |
| **BLEEP_input** (new) | Soft target computed from the **pre-projection** (frozen) embeddings | Stable target from untouched foundation-model geometry; similar cells are partial positives |

⚖️ This is the key conceptual point: in cell-level alignment, the "negatives" include many cells that are biologically identical, so a hard one-hot contrastive target fights the biology. A soft target derived from the frozen input embeddings fixes this without a circular dependence on the learned space.

## 3. Evaluation and results

- **Data:** three public 10x Xenium tumour slides (BreastIDC, BreastILC, Pancreas), over one million cells, with four PanNuke-style classes (connective, inflammatory, neoplastic, epithelial) labelled from expression. Out-of-sample evaluation on the much smaller **PanNuke** H&E set labelled by pathologists.
- **Baselines:** majority-class classifier, morphological features from Xenium segmentation, and unaligned foundation-model embeddings.
- **Numbers:** UNI2 F1 0.52 (BreastILC) to 0.74 (BreastIDC); average pathology-embedding F1 0.6401 vs **0.9041** for gene-expression embeddings (the modality gap); alignment improved F1 by about 7% (BreastILC), 2% (Pancreas) and under 1% (BreastIDC); on PanNuke, BLEEP_input gave over **16% relative F1 gain**; gene-expression prediction PCC improved by more than 10% relative.

## 4. Limitations

BLEEP as a target did not beat the baseline; the PanNuke test set is small; Xenium labels are derived from expression rather than pathologist review, so they are not independent of one modality; only four coarse classes; patch-level comparisons and scaling across tumour types are left for future work.

## 5. Exam-style questions

**Q1 (2 pts).** Why is a standard CLIP-style one-hot contrastive target problematic for single-cell image–expression alignment, and what do the authors do instead?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** CLIP treats only the exactly paired image and expression profile as a positive and every other sample in the batch as a negative. At the level of single cells, a batch contains many other cells of the same type whose morphology and expression are genuinely similar, so the model is explicitly trained to push apart representations that should be close, which wastes capacity and can distort the latent geometry. The authors therefore use a soft alignment target in which similarity to other cells is graded rather than binary, and they compute this target from the frozen pre-projection foundation-model embeddings, so that the target is biologically meaningful and does not depend circularly on the space currently being learned.

**Grading keywords:** false negatives among same-type cells (1); soft target (0.5); computed from frozen input embeddings, avoiding circularity (0.5).

</details>

**Q2 (1.5 pts).** The average F1 is 0.64 from images and 0.90 from expression. What does this gap mean for the paper's claim?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The gap shows that gene expression carries substantially more information about cell identity than H&E morphology does, so classifying cell types from images alone remains considerably harder, and alignment narrows but does not close this gap. The paper's claim should therefore be read as showing that alignment improves what can be extracted from images, not that H&E can replace spatial transcriptomics. It also means that the practical value depends on the application: for large retrospective H&E cohorts, a moderate improvement in cell-type prediction may still be useful even though accuracy is well below the transcriptomic ceiling.

**Grading keywords:** modality gap, expression more informative (0.75); claim is improvement, not replacement (0.75).

</details>

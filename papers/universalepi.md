# UniversalEPI: Cell-Type-Specific and Differential Chromatin Interactions from Sequence + ATAC

**Paper:** Boeva lab (ETH Zürich) with co-authors including F. J. Theis. "UniversalEPI: robust prediction of cell type-specific and differential chromatin interactions from DNA sequence and chromatin accessibility." *Nucleic Acids Research* 54, gkag485 (2026). [doi:10.1093/nar/gkag485](https://doi.org/10.1093/nar/gkag485) · [bioRxiv](https://www.biorxiv.org/content/10.1101/2024.11.22.624813)
**Lecture link:** L5 (3D genome); compare [C.Origami](papers/corigami.md), [Akita](papers/akita.md), [EPCOT](papers/epcot.md).
**Keywords:** enhancer–promoter interaction, EPI, Hi-C, ATAC-seq, accessible regions only, two-stage model, TF binding CTCF SP1 YY1, transformer, stochastic gates, deep ensemble, aleatoric uncertainty, epistemic uncertainty, β-NLL, differential interactions, macrophage activation, esophageal adenocarcinoma, unseen cell types

> **TL;DR.** UniversalEPI predicts Hi-C interaction strength **only between accessible (ATAC) regions** up to 2 Mb apart, using DNA sequence and ATAC signal. **Stage 1** learns TF binding (CTCF in both orientations, SP1, YY1) from 1 kb windows. **Stage 2**, a lightweight transformer (~2.5M parameters), predicts pairwise interactions among accessible regions. A **deep ensemble with a β-NLL loss** provides aleatoric and epistemic uncertainty, which enables **statistical differential analysis** between conditions. It generalises to unseen cell types (Spearman > 0.9) and is much cheaper than C.Origami.

## 1. Inputs → outputs

| Stage | Input | Output |
|---|---|---|
| Stage 1 (5-layer 1D CNN) | 1 kb one-hot DNA + ATAC p-value signal per accessible region | Binding of CTCF (forward/reverse), SP1, YY1; frozen conv features passed on |
| Stage 2 (transformer + stochastic gating feature selection) | 401 consecutive accessible regions (~4 Mb), with inaccessible stretches represented only by the **distances** between peaks | Log, ICE-normalised Hi-C for pairs among the central 200 regions, up to 2 Mb apart, plus a predicted **variance** |

⚖️ **Design choice: accessible regions only.** Reconstructing full Hi-C maps (as C.Origami and Akita do) spends capacity on inaccessible regions that rarely host regulatory contacts. Restricting to accessible anchors makes the model small and fast and targets enhancer–promoter questions directly. The cost: no full contact map and no TAD structure in inaccessible regions.

## 2. Uncertainty (key exam topic)

- **Aleatoric** (data noise): the model predicts a mean and a variance per pair, trained with **β-NLL** (a Gaussian NLL reweighted by the predicted variance raised to the power β, which avoids ignoring hard examples).
- **Epistemic** (model uncertainty): an ensemble of **K = 10** models; disagreement between members gives the epistemic variance.
- **Differential analysis:** combine both variances to compute a confidence-aware fold change between conditions; a "maximum-confidence" fold change is reported at a 90% one-sided level (z = 1.282).

## 3. Training and evaluation

- **Cell lines:** Model 1 trained on GM12878 + K562 and tested on IMR90 + HepG2; Model 2 the reverse. Held-out chromosomes in the unseen cell lines (validation 5, 12, 13, 21; test 2, 6, 19).
- **Baselines:** C.Origami (original, and retrained without CTCF ChIP-seq for fairness), Akita, EPCOT, ChromaFold (for scATAC), plus simple baselines (Distance, Median, Swap).
- **Metrics:** Spearman/Pearson correlation, distance-stratified correlation, rank tests.
- **Results:** Spearman > 0.9 on all unseen test cell lines (the only method reaching this); zero-shot macrophage activation time course (THP-1, LPS + IFN-γ) with Pearson/Spearman > 0.9 and gained/lost loops recovered at ≥4× random TPR; esophageal adenocarcinoma pseudobulk scATAC application. Training takes about half a day on a fraction of an A100.

## 4. Limitations

Predicted contacts are not necessarily functional (H3K27ac or eRNA data might be needed); only three TFs are used; generalisation to all cell types is untested; C.Origami is better on its training cell lines and slightly better on K562 enhancer–promoter pairs.

## 5. Exam-style questions

**Q1 (2 pts).** Why does UniversalEPI separate aleatoric and epistemic uncertainty, and how is each estimated?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Aleatoric uncertainty describes irreducible noise in the measured Hi-C signal, while epistemic uncertainty describes the model's lack of knowledge, which is especially large in unseen cell types or unusual loci. UniversalEPI estimates aleatoric uncertainty by predicting a variance alongside each interaction strength and training with a β-weighted Gaussian negative log-likelihood. It estimates epistemic uncertainty from the disagreement between the ten members of a deep ensemble. Combining both lets the authors call differential interactions only when the predicted change exceeds what noise and model uncertainty can explain, which turns point predictions into statistically interpretable comparisons.

**Grading keywords:** definitions of both (0.5); predicted variance with β-NLL (0.5); ensemble disagreement (0.5); enables differential testing (0.5).

</details>

**Q2 (1.5 pts).** Name one reason why restricting predictions to accessible regions is an advantage and one reason it is a limitation.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It is an advantage because most regulatory contacts such as enhancer–promoter loops involve accessible elements, so the model can be very small, fast and focused on the biologically relevant pairs rather than reconstructing every bin of a Hi-C map. It is a limitation because interactions involving inaccessible regions, as well as large-scale structures such as TADs and compartments, cannot be predicted, and errors in peak calling directly remove candidate anchors.

**Grading keywords:** efficiency / focus on regulatory pairs (0.75); misses inaccessible contacts, TADs and depends on peak calling (0.75).

</details>

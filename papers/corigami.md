# C.Origami: Cell-Type-Specific Prediction of 3D Chromatin Organisation

**Paper:** Tan, J., Shenker-Tauris, N., Rodriguez-Hernaez, J. *et al.* "Cell-type-specific prediction of 3D chromatin organization enables high-throughput in silico genetic screening." *Nature Biotechnology* 41, 1140–1150 (2023). [doi:10.1038/s41587-022-01612-8](https://doi.org/10.1038/s41587-022-01612-8)
**Lecture link:** L5 (folding). The lecture flags it as **"can be an exam paper"**.
**Keywords:** Hi-C, TAD, CTCF, ATAC-seq, multimodal, transformer, 2 Mb window, 8,192 bp bins, 256×256 contact map, insulation score, observed/expected, Akita, DeepC, Orca, in silico genetic screening, ISGS, impact score, T-ALL, CHD4

> **TL;DR.** Sequence-only 3D models (Akita, DeepC, Orca) can't generalise to new cell types because folding is cell-type-specific. C.Origami adds two cell-type-specific inputs, **CTCF ChIP-seq** and **ATAC-seq**, to the DNA sequence. It predicts a **2 Mb Hi-C map** (256 × 256 bins of 8,192 bp) de novo in unseen cell types. It then runs **in silico genetic screens (ISGS)** that delete each ~1 kb element and score the change.

## 1. Biology

Loop extrusion: cohesin extrudes chromatin until it meets convergent **CTCF** sites, forming TADs and loops. Accessible regions (ATAC) mark active regulatory elements. CTCF binding and accessibility differ by cell type, so folding differs too.

## 2. Inputs → outputs

| | Shape |
|---|---|
| DNA | 2,097,152 bp one-hot (2 Mb) |
| CTCF ChIP-seq signal | 2 Mb × 1 (dense signal, not peaks) |
| ATAC-seq signal | 2 Mb × 1 |
| Output | Hi-C contact matrix **256 × 256** at **8,192 bp** ($2^{21}/2^{13}=256$), log observed/expected-like scale |

## 3. Architecture and loss

- Two **1D convolutional encoders** (one for sequence, one for CTCF + ATAC), whose outputs are concatenated → **transformer** for long-range dependencies → pairwise (outer) feature map → **2D dilated residual decoder** → contact matrix.
- **Loss:** MSE between predicted and observed (processed) Hi-C.
- **Training:** IMR-90; chromosome 10 = validation, chromosome 15 = test. **De novo** prediction in GM12878, H1-hESC, K562 (and mouse Patski) using only their CTCF/ATAC inputs.

## 4. Evaluation

| Metric | Measures | Trade-off |
|---|---|---|
| Insulation-score correlation | TAD boundary strength along the diagonal | Blind to loops / long-range contacts |
| Observed/expected Pearson | Contact enrichment beyond distance decay | Sensitive to normalisation |
| Distance-stratified correlation | Accuracy per genomic distance | Removes the trivial distance-decay signal that inflates naive correlations |
| MSE | Overall error | Dominated by near-diagonal high counts |

- **Baselines:** Akita, DeepC, Orca (sequence-only). C.Origami outperforms them, especially in **unseen cell types**, where sequence-only models cannot change their prediction.
- **Ablations:** all input combinations tested. Removing any input hurts; adding sequence always helps; dense signals beat binarised peaks.

## 5. In silico genetic screening (ISGS)

- Delete every ~1 kb window across a region, re-predict, compute **impact score** = mean absolute change in the predicted contact matrix.
- **T-ALL application:** an insulator upstream of **CHD4** has high impact in normal T cells but low impact in T-ALL, where CTCF binding is lost; CHD4 expression is higher in T-ALL. Screens of trans-regulators rank e.g. CDK7 above NOTCH1.

## 6. Limitations and critique

- **Circularity risk:** the inputs (CTCF, ATAC) already encode much of the 3D signal. The model may "copy" CTCF peaks into boundaries rather than learn folding rules.
- **In silico deletion of DNA keeps the CTCF/ATAC tracks unless they are also edited.** Effects of deletions on the input signals must be modelled consistently.
- Needs CTCF ChIP and ATAC for each new cell type (not sequence-only).
- 8 kb resolution misses fine loops; attributions (GRAM) are unstable to window shifts and seeds.
- Validation of screens is mostly correlative (expression), with few experimental perturbations.

## 7. Exam-style questions

**Q1 (2 pts).** Why can't Akita/DeepC predict a new cell type's Hi-C, and how does C.Origami fix it?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Their only input is DNA sequence, which is the same in all cell types, so the output is identical for every cell type. C.Origami adds cell-type-specific CTCF binding and chromatin accessibility tracks as inputs, so changes in these tracks change the prediction. **Keywords:** sequence identical across cell types (1), cell-type-specific inputs CTCF + ATAC (1).

</details>

**Q2 (1.5 pts).** Why report distance-stratified correlation instead of a single Pearson over the whole map?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Contact frequency decays strongly with distance, so any model reproducing distance decay gets a high global correlation. Stratifying by distance (or using observed/expected) evaluates the cell-specific structure beyond decay. **Keywords:** distance decay dominates (0.75), stratification isolates structure (0.75).

</details>

**Q3 (1.5 pts).** Design a stronger validation of ISGS hits.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** CRISPR-delete the top-ranked and some low-ranked control elements in the cell line, then perform Hi-C/Micro-C (or 4C on the locus) and compare the measured contact change with the predicted impact score (correlation, precision at top-k), including expression readout of nearby genes. **Keywords:** experimental deletion (0.5), controls (0.5), quantitative comparison metric (0.5).

</details>

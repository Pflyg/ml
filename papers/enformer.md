# Enformer: Long-Range Interactions for Gene Expression Prediction

**Paper:** Avsec, Ž. *et al.* "Effective gene expression prediction from sequence by integrating long-range interactions." *Nature Methods* 18, 1196–1203 (2021). [doi:10.1038/s41592-021-01252-x](https://doi.org/10.1038/s41592-021-01252-x)
**Lecture link:** L4–L5. **This was the 2022 exam paper.** Background for Borzoi, AlphaGenome and the Karollus benchmark.
**Keywords:** transformer, self-attention, relative positional encoding, 196 kb, 128 bp, CAGE, receptive field 100 kb, Basenji2, enhancer–promoter, CRISPRi, ABC model, eQTL, attention weights, contribution scores

> **TL;DR.** Enformer replaces Basenji2's dilated convolutions with **transformer layers**, so every 128 bp bin can attend to any other bin in a ~200 kb window. The effective receptive field reaches about 100 kb. It predicts 5,313 human and 1,643 mouse tracks, improves CAGE/expression correlation over Basenji2, and prioritises CRISPRi-validated enhancers competitively with the ABC model, using only sequence.

## 1. Inputs → outputs

| | Content |
|---|---|
| Input | One-hot DNA **196,608 bp** × 4 (human or mouse head) |
| Trunk | 7 conv + pooling blocks → 1,536 bins of 128 bp → **11 transformer blocks** (multi-head attention, relative positional encodings) |
| Output | Central **896 bins × 128 bp = 114,688 bp**; 5,313 human tracks (CAGE, DNase/ATAC, histone and TF ChIP) / 1,643 mouse |
| Loss | Poisson NLL, multi-task across all tracks and both species |

🧮 Attention on 1,536 tokens: $1536^2\approx2.4$M pairs per head per layer. That is feasible, while 196k tokens at 1 bp would not be.

## 2. Why attention?

- Dilated CNN (Basenji2): fixed, content-independent receptive field of about 20–40 kb.
- Attention: **content-dependent** weights between any pair of positions. An enhancer can directly influence a TSS bin about 100 kb away.
- **Relative positional encodings** (exponential, gamma and central-mask basis functions) encode distance between positions, so the model can learn distance-dependent effects.

## 3. Evaluation

| Task | Metric | Result (vs Basenji2) |
|---|---|---|
| CAGE at TSS, across genes | Pearson r | ≈0.85 vs 0.81 |
| CAGE across cell types (tissue specificity) | Pearson r after removing the gene mean | Improved |
| Enhancer–gene pairs (CRISPRi: Fulco, Gasperini) | AUPRC of contribution scores / attention | Competitive with **ABC** (which uses experimental Hi-C + H3K27ac) |
| eQTL (GTEx, SLDP; fine-mapped classification) | Correlation of signed effects; AUROC | Improved |
| MPRA saturation mutagenesis (CAGI5) | Pearson | Improved, zero-shot |

## 4. Interpretation

Gradient × input, attention weights, and in silico mutagenesis (ISM) highlight enhancers and **insulators (CTCF)**. The model learns that elements beyond a TAD boundary contribute less.

## 5. Limitations (known and from follow-ups)

- **Karollus *et al.* 2023:** in practice Enformer uses mostly the proximal ~⅓ of its window; distal enhancer effects are underestimated.
- **Personal genomes** (Sasse *et al.* / Huang *et al.* 2023): it often gets the *direction* of cross-individual variation wrong.
- 128 bp resolution: no splicing or base-level detail (fixed by Borzoi and AlphaGenome).
- Observational training: predictions are correlational.

## 6. Exam-style questions

**Q1 (2 pts).** Enformer's receptive field is ~100 kb, but Karollus shows little distal influence. Reconcile.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The architecture *can* use distal sequence, but training on observational genome-wide data gives few distal regulatory examples among many candidate elements (class imbalance grows with distance). The loss is dominated by promoter-proximal signal, so learned attention to distal elements is weak. The receptive field is an upper bound, not the effective use. **Keywords:** capacity ≠ use (0.5), class imbalance / few examples (1), promoter-dominated signal (0.5).

</details>

**Q2 (1.5 pts).** Why is comparison with the ABC model notable, and is it fair?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** ABC uses measured H3K27ac/DNase plus Hi-C contact in the cell type, while Enformer uses only sequence, so matching it is impressive. Fairness: Enformer was trained on tracks from K562-type cells used in the CRISPRi screens (cell-type match), and the evaluation set is small and biased toward proximal enhancers. **Keywords:** sequence-only vs experimental inputs (0.5), small biased set / cell-type overlap (1).

</details>

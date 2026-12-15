# AlphaFold 2: Highly Accurate Protein Structure Prediction

**Paper:** Jumper, J. *et al.* "Highly accurate protein structure prediction with AlphaFold." *Nature* 596, 583–589 (2021). [doi:10.1038/s41586-021-03819-2](https://doi.org/10.1038/s41586-021-03819-2) · Proteome follow-up: Tunyasuvunakool *et al.*, *Nature* 2021.
**Lecture link:** L5 (folding), paper presentation 4. Contrast: RGN2 (paper presentation 5) for orphan proteins; RoseTTAFold.
**Keywords:** MSA, multiple sequence alignment, Evoformer, pair representation, triangle attention, triangle multiplicative update, structure module, invariant point attention, IPA, recycling, FAPE loss, pLDDT, PAE, CASP14, GDT, lDDT, self-distillation, templates

> **TL;DR.** AlphaFold 2 maps an amino-acid sequence plus its **MSA** (and optional templates) to 3D atomic coordinates. The **Evoformer** jointly refines an MSA representation and a **pair representation** using attention with **triangle updates** that enforce geometric consistency. A **structure module** with **invariant point attention** builds the backbone frames and side chains. Iterative **recycling** and a **FAPE** loss complete the model. It reached near-experimental accuracy at CASP14.

## 1. Inputs → outputs

| | Content |
|---|---|
| Input | Target sequence (length $L$); MSA ($N_{\text{seq}}\times L$) from genetic databases; templates (optional) |
| Representations | MSA rep $N_{\text{seq}}\times L\times c_m$; pair rep $L\times L\times c_z$ |
| Output | 3D coordinates for all heavy atoms; **pLDDT** per residue (local confidence, 0–100); **PAE** (predicted aligned error between residue pairs); distogram |

## 2. Architecture

1. **Evoformer (48 blocks):** row-wise MSA attention **biased by the pair representation**; column-wise attention (across sequences, co-evolution); an outer-product mean sends MSA → pair. The pair is updated with **triangle multiplicative updates** and **triangle self-attention**: edge $(i,j)$ is updated from edges $(i,k)$ and $(k,j)$, which encourages triangle inequality / consistency.
2. **Structure module:** each residue is a rigid frame (rotation + translation). **Invariant point attention** is attention that is invariant to global rotations/translations. It predicts torsion angles for side chains.
3. **Recycling:** outputs are fed back as inputs (≈3 iterations).

⚖️ Co-evolution in the MSA (correlated mutations) reveals contacts. That is why AlphaFold 2 degrades for proteins with **shallow MSAs** (orphans, de novo designs), the gap RGN2 targets with a protein language model instead of MSAs.

## 3. Training and losses

- PDB structures (with a date cut-off before CASP14) plus **self-distillation**: high-confidence predictions on unlabelled sequences become extra training data.
- **FAPE (frame aligned point error):** distances between predicted and true atom positions measured in each residue's local frame, so the loss is invariant to global orientation. It is the main structural loss.
- Auxiliary losses: distogram, **masked MSA** prediction (BERT-like), pLDDT prediction, violation (clash/bond) losses.

## 4. Evaluation

| Metric | Meaning |
|---|---|
| **GDT_TS** | % of Cα within distance cut-offs after superposition (CASP headline; AF2 median ≈92 at CASP14) |
| **lDDT** | Superposition-free local distance agreement (basis of pLDDT) |
| Backbone RMSD | ≈1 Å median Cα RMSD at 95% coverage at CASP14 |
| TM-score | Fold-level similarity, size-normalised |

## 5. Limitations

- Needs deep MSAs; weak on orphan and designed proteins.
- Single static structure: no conformational ensembles, dynamics or ligand/environment effects. Multimer support came later (AlphaFold-Multimer, AF3).
- Doesn't predict the effects of point mutations on stability reliably.
- Disordered regions get low pLDDT (useful as a disorder predictor, not as a structure).

## 6. Exam-style questions

**Q1 (2 pts).** What do the MSA and pair representations encode, and why are triangle updates needed?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** MSA rep: per-sequence, per-residue features capturing evolutionary variation (co-evolution). Pair rep: relationships between residue pairs (distances, contacts). Triangle updates update pair $(i,j)$ via a third residue $k$, which enforces geometric consistency (if i is near k and k near j, constraints follow), approximating the triangle inequality. **Keywords:** MSA = evolution/co-evolution (0.5), pair = residue–residue geometry (0.5), triangle consistency via third residue (1).

</details>

**Q2 (1.5 pts).** Why is FAPE preferable to plain coordinate RMSD as a loss?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Plain coordinate differences depend on global rotation/translation; RMSD needs superposition and is dominated by large domains. FAPE measures errors in local residue frames, so it is invariant to global orientation and sensitive to local geometry, including chirality. **Keywords:** invariance (0.75), local frames / no superposition (0.75).

</details>

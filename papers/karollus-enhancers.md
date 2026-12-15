# Sequence Models Capture Promoters but Mostly Ignore Distal Enhancers

**Paper:** Karollus, A., Mauermeier, T. & Gagneur, J. "Current sequence-based models capture gene expression determinants in promoters but mostly ignore distal enhancers." *Genome Biology* 24, 56 (2023). [doi:10.1186/s13059-023-02899-9](https://doi.org/10.1186/s13059-023-02899-9)
**Lecture link:** L5, after-lecture paper. **A model answer for "observational vs interventional evaluation" questions.**
**Keywords:** Enformer, Basenji1, Basenji2, ExPecto, Xpresso, receptive field, observational data, interventional data, CRISPRi, MPRA, TRIP-seq, GTEx, ridge regression, shift averaging, class imbalance, distal enhancers, causality

> **TL;DR.** The authors test five sequence-to-expression models on **observational** data (GTEx, developmental time series) and on **five perturbation assays** (promoter MPRAs, promoter × enhancer MPRA, saturation mutagenesis, CRISPRi enhancer screens, TRIP-seq). Enformer captures **causal promoter determinants** well. All models **underestimate distal enhancer effects**, and Enformer draws most of its signal from about a third of its window. The likely cause is class imbalance between the few true distal regulators and the many candidates.

## 1. Models compared

| Model | Receptive field / input | Architecture |
|---|---|---|
| Xpresso | Small window around the TSS (≈10 kb), cell-type agnostic | CNN |
| ExPecto | Linear model on DeepSEA chromatin features (±20 kb around the TSS) | CNN + linear |
| Basenji1 / Basenji2 | ≈40 kb receptive field | Dilated CNN |
| Enformer | 196 kb input, elements up to ~98 kb from the TSS | CNN + transformer |

## 2. Data

- **Observational:** GTEx (49 tissues), Cardoso-Moreira (7 tissues × 23 developmental stages).
- **Interventional (5 assays):** Weingarten-Gabbay (promoter MPRA), Bergman (promoter × enhancer MPRA), Kircher (saturation mutagenesis), Fulco + Gasperini (CRISPRi enhancer knockdown), Hong (TRIP-seq / Patch-MPRA).

## 3. Making the comparison fair (Q2-style details)

- **Enformer → GTEx tissues:** Enformer has no GTEx tracks, so **ridge regression** maps its CAGE predictions to each tissue. Most perturbation experiments used the K562 CAGE track directly.
- **Leakage control:** genes fully inside Enformer's test regions → test set; genes never touching test regions → training (for the ridge model); partly overlapping genes excluded. Tissue means were computed on training data and removed from both sets.
- **Shift sensitivity:** each prediction averaged over 6 runs (both strands, small offsets) and summed over 3 neighbouring bins.
- **Xpresso:** strand-specific and expects the TSS at a fixed position. It was placed correctly where known; otherwise several offsets were tried and the best kept.

## 4. Key findings

1. **Promoters:** Enformer predicts promoter MPRA and mutagenesis effects well. Promoter variants are captured causally.
2. **Enhancers:** predicted effects of CRISPRi-validated enhancers are much smaller than measured, especially for **distal** ones (Fig. 5). In the Bergman MPRA, the promoter explains 54% and enhancers 36% of measured variance, yet **90% of Enformer's prediction variance is driven by the promoter alone**.
3. **Effective receptive field:** most explained variance comes from the sequence immediately around the TSS; the distal two-thirds contribute little (Fig. 3a). No systematic decay with distance for distal eQTLs (Fig. 6).
4. **Bigger receptive field ≠ better:** the gains of newer models are not explained by window size alone. Parameter count, multi-task data and architecture (attention) may matter more.
5. **Explanation:** **class imbalance**. Bona fide regulators lie close to the TSS while candidate elements are uniformly spread (Fig. 3b), so distal positive examples are vanishingly rare.

## 5. Why observational accuracy ≠ causal rules

Held-out genes differ in many correlated features (GC content, CpG islands, gene family, chromatin context). A model can predict expression *between* genes using correlates that are not causal. Only intervening on sequence while holding context fixed (MPRA, CRISPRi, mutagenesis) tests whether the model's sequence→expression mapping is causal.

## 6. Limitations

- Several assays are **plasmid-based** (MPRA), unlike chromatinised genomic context.
- Calibration differs between loci.
- Only expression was analysed (not chromatin effects).
- Enformer cannot pinpoint exact TSS positions or promoter direction, and it is GPU-heavy.

## 7. Exam-style questions

**Q1 (1.5 pts).** Why isn't high accuracy on held-out endogenous genes enough to conclude causality?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Endogenous genes differ in many correlated sequence and context features, so the model may exploit correlates rather than causal elements. Evolution-generated variation is confounded. Causal claims need interventions that change sequence while holding everything else constant (MPRA, CRISPRi, saturation mutagenesis). **Keywords:** confounded / correlated features (0.5), observational = between-gene variation (0.5), interventions needed (0.5).

</details>

**Q2 (2 pts).** Which results contradict "newer models win because they see more sequence"?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Enformer's signal comes mostly from the TSS-proximal ~⅓ of its input; distal enhancer and eQTL effects are underweighted with no distance trend; promoter-only variance dominates predictions (90%). Alternative explanations: more parameters, attention architecture, multi-task/multi-species training data. **Keywords:** proximal signal (0.5), distal underestimation (0.5), alternative explanations (1).

</details>

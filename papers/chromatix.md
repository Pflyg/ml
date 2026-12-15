# CHROMATIX: Many-Body Chromatin Interactions from Deconvolved Single-Cell Structures

**Paper:** Perez-Rathke, A., Sun, Q., Wang, B., Boeva, V., Shao, Z. & Liang, J. "CHROMATIX: computing the functional landscape of many-body chromatin interactions in transcriptionally active loci from deconvolved single cells." *Genome Biology* 21, 13 (2020). [doi:10.1186/s13059-019-1904-z](https://doi.org/10.1186/s13059-019-1904-z)
**Lecture link:** L5 (3D genome). Also used as a Hi-C contact filter by later models (e.g. CHROME).
**Keywords:** polymer model, self-avoiding chains, Bayesian inference, sequential Monte Carlo, Gibbs sampling, specific contacts, null model, random polymer ensemble, deconvolution of Hi-C, single-cell structures, many-body interactions, super-enhancers, Dip-C, DNase, POLR2A, H3K27me3

> **TL;DR.** Hi-C measures **pairwise** contacts **averaged over millions of cells**. CHROMATIX asks which **many-body (≥3) interactions** exist in single cells. It (1) generates a **null ensemble of random self-avoiding polymers** to identify **specific** (non-random) Hi-C contacts, (2) **deconvolves** population Hi-C into an ensemble of single-cell 3D structures consistent with those contacts (Bayesian inference with Monte Carlo sampling), and (3) detects specific 3-, 4-, 5- and 6-body interactions. In 39 loci with ≥2 super-enhancers, interaction-enriched regions are predicted by **DNase accessibility, POLR2A binding and low H3K27me3**.

## Inputs → outputs

| | Content |
|---|---|
| Input | Population Hi-C for a locus (5 kb bins) |
| Null model | Ensemble of random polymers (fractal Monte Carlo) → expected contact frequencies |
| Intermediate | Specific contacts = Hi-C contacts significantly above the polymer null |
| Output | Ensemble of ~25,000 single-cell folds per locus; specific many-body interactions; their functional annotation |

## Validation

Aggregated simulated folds reproduce measured Hi-C (mean Pearson ≈ 0.96 after removing the first two diagonals). Single-cell folds overlap Dip-C single-cell contacts (median maximal overlap ≈ 65%).

## Trade-offs and limitations

- ⚖️ Physics-based (polymer) modelling needs no training labels and gives interpretable structures, but it is computationally heavy and limited to selected loci.
- ⚖️ The null model defines "specificity"; a different polymer null would change which contacts count.
- Deconvolution is underdetermined: many single-cell ensembles can explain the same average.

## Exam-style question

**Q1 (2 pts).** Why can't many-body interactions be read directly from Hi-C, and how does CHROMATIX infer them?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Hi-C records only pairs of loci that are ligated together, and each contact frequency is an average over millions of cells, so it cannot tell whether three regions contact each other simultaneously in the same cell or only pairwise in different cells. CHROMATIX first identifies contacts that are more frequent than expected under an ensemble of random self-avoiding polymers, and then uses Bayesian Monte Carlo sampling to reconstruct an ensemble of single-cell 3D folds that is jointly consistent with those specific contacts. Many-body interactions are then detected as groups of regions that are simultaneously in contact within individual simulated cells, and compared against the random-polymer ensemble to assess specificity.

**Grading keywords:** pairwise + population average (0.75); polymer null for specific contacts (0.5); deconvolution into single-cell ensemble and detection (0.75).

</details>

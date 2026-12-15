# GRASS-MIL: Phenotype-Associated Spatial Structures with Graph Multiple-Instance Learning

**Paper:** Rabuzin, L., Yates, J., Xu, M. & Boeva, V. "GRASS-MIL: graph-based representation and discovery of phenotype-associated spatial structures with multiple instance learning." *bioRxiv* (October 2026), preprint. [doi:10.64898/2026.10.08.757722](https://doi.org/10.64898/2026.10.08.757722)
**Lecture link:** L11 / spatial omics. Compare [SpatialGlue](papers/spatialglue.md), [H&Enium](papers/henium.md).
**Keywords:** multiple instance learning, MIL, attention, graph neural network, cellular neighbourhoods, niches, spatial proteomics, CosMx, Xenium, MERFISH, cross-platform, additive attribution, signed contributions, logit decomposition, AUROC, NSCLC relapse, HGSOC treatment status, lung adenocarcinoma mortality

> **TL;DR.** Sample-level phenotypes (relapse, treatment status, survival) depend on **where** cells sit, not only on which cells are present. GRASS-MIL treats a tissue sample as a **bag of cellular neighbourhoods** (graph-based instances) and learns, with **multiple-instance learning**, both the relevance of each neighbourhood and its **class-specific evidence**. Its central design feature: each sample-level prediction **decomposes into signed contributions from individual neighbourhoods that sum exactly to the predicted logit**, so the explanation is exact rather than a heuristic attention score. Because samples are linked only by a **shared cell-type vocabulary**, one model can be trained jointly across **CosMx, Xenium and MERFISH**.

## 1. Setup

| Concept | In GRASS-MIL |
|---|---|
| Bag | One tissue sample / slide |
| Instance | A local cellular neighbourhood, represented as a graph of cells with cell-type labels |
| Bag label | The clinical phenotype (relapse, treated vs untreated, 3-year mortality) |
| Output | Phenotype prediction + a signed contribution per neighbourhood summing to the logit |

**Why MIL?** Only the sample has a label; which neighbourhood drives the phenotype is unknown. Classical MIL assumes a bag is positive if any instance is positive; attention-based MIL instead learns weights over instances and pools them. GRASS-MIL goes further by making the pooling **additive in the logit**, which turns attribution into an exact decomposition.

⚖️ **Trade-off:** attention weights in standard attention-MIL indicate *where the model looked*, but they do not say *for which class* and do not add up to the prediction, so they can be misleading. An exactly additive decomposition is interpretable but constrains the architecture (no arbitrary non-linear pooling across instances).

## 2. Results

- **Simulations:** GRASS-MIL distinguished phenotypes whose **global cell-type composition was identical** but whose spatial organisation differed, while composition-based classifiers performed **no better than chance**. This is the cleanest demonstration that the model uses spatial structure rather than composition.
- **High-grade serous ovarian cancer:** a joint model across CosMx, Xenium and MERFISH predicted treatment status with **AUROC 0.74**, attributing it to an immune-rich niche intermixed with malignant cells and a desmoplastic niche with malignant-cell exclusion.
- **NSCLC spatial proteomics:** relapse prediction reached **AUROC 0.57**, with myeloid-rich niches in relapsing and adaptive immune niches in non-relapsing tumours.
- **Lung adenocarcinoma:** 3-year mortality **AUROC 0.62**; a B-cell/CD4⁺ T-cell niche was favourable and a neutrophil/macrophage niche adverse.

⚖️ Note the modest AUROCs (0.57–0.74). The value is in the **niche-level explanation**, not in clinical-grade prediction; an exam answer should say so and ask for confidence intervals and an external cohort.

## 3. Exam-style questions

**Q1 (2 pts).** Why is multiple-instance learning the right framework here, and what does GRASS-MIL add over attention-based MIL?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Labels such as relapse or treatment response are available only for the whole sample, while the biological signal resides in specific local neighbourhoods whose identity is unknown in advance, which is exactly the weakly supervised setting that multiple-instance learning addresses: the model learns from bag labels while inferring which instances matter. Standard attention-based MIL produces attention weights that show which instances the model weighted, but these weights are unsigned, are not class-specific and do not add up to the prediction, so they cannot be read as evidence for a particular class. GRASS-MIL instead decomposes each sample-level prediction into signed, class-specific contributions from individual neighbourhoods that sum exactly to the predicted logit, so the explanation is an exact accounting of the prediction rather than a heuristic saliency score.

**Grading keywords:** only sample-level labels, unknown relevant regions (0.75); attention weights unsigned and not additive (0.5); exact signed decomposition summing to the logit (0.75).

</details>

**Q2 (1.5 pts).** What did the simulation experiment establish, and why is it an important control?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The simulations generated phenotypes that had identical global cell-type composition but different spatial arrangements of the same cells, and GRASS-MIL separated them while classifiers based on composition alone performed no better than chance. This is an important control because most spatial-omics findings could in principle be explained by differences in how many cells of each type are present, which requires no spatial information at all. By removing compositional differences by construction, the experiment shows that the model's performance comes from spatial organisation rather than from composition.

**Grading keywords:** identical composition, different organisation (0.75); rules out the compositional explanation (0.75).

</details>

**Q3 (1.5 pts).** The relapse AUROC is 0.57. How should this be interpreted and what would you do next?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** An AUROC of 0.57 is only slightly above the 0.5 expected by chance, so the model has weak discriminative power for relapse and should not be presented as a clinical predictor; with a small cohort, a confidence interval around this value would very likely include values close to chance. The result is better interpreted as a hypothesis-generating signal about which niches differ between relapsing and non-relapsing tumours. Next, I would report bootstrap confidence intervals and a permutation test, validate on an independent cohort, and test whether the implicated niches, such as myeloid-rich regions, replicate when the model is retrained on that cohort.

**Grading keywords:** near chance, needs confidence interval (0.75); external validation / permutation test (0.75).

</details>

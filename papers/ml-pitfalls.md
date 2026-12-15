# Navigating the Pitfalls of Applying Machine Learning in Genomics

**Paper:** Whalen, S., Schreiber, J., Noble, W. S. & Pollard, K. S. *Nature Reviews Genetics* 23, 169–181 (2022). [doi:10.1038/s41576-021-00434-9](https://doi.org/10.1038/s41576-021-00434-9)
**Lecture link:** L3 (working with DNA), after-lecture paper. **This is your toolbox for every "is the benchmark fair?" question.**
**Keywords:** distributional differences, dependent examples, confounding, collider, leaky preprocessing, data leakage, class imbalance, chromosome split, cross-validation, inflated performance, effect size

> **TL;DR.** Supervised ML assumes i.i.d. examples, train/test from the same distribution and no hidden variables. Genomics breaks these routinely. Five pitfalls: **(1) distributional differences, (2) dependent examples, (3) confounding, (4) leaky preprocessing, (5) unbalanced classes.** Each inflates or distorts reported performance.

## The five pitfalls

| Pitfall | Genomics example | Effect | Fix |
|---|---|---|---|
| **1. Distributional differences** | Train on one cell line or cohort, test on another; batch effects; population ancestry | Optimistic in-distribution scores; poor transfer | Test on truly external data; batch correction; domain adaptation / adversarial training; report per-domain results |
| **2. Dependent examples** | Overlapping genomic windows; homologous proteins / paralogs; repeated individuals; neighbouring cells | Test set "remembers" training (leakage via similarity) | **Split by chromosome**, sequence-similarity clusters, individual or gene family; group k-fold |
| **3. Confounding** | Peak GC content or sequencing depth correlates with the label; batch ≡ condition | Model learns the confounder, not biology | Randomise design; adjust for *confounders* but **not colliders**; negative controls; matched backgrounds |
| **4. Leaky preprocessing** | Normalise, select features (HVGs, DE genes) or impute on the full data before splitting | Test information leaks into training | Fit every preprocessing step inside the training fold only (pipelines) |
| **5. Unbalanced classes** | Few true enhancers among many candidates; rare cell types; rare variants | Accuracy/AUROC look high while precision is poor | Report AUPRC with prevalence; stratified sampling; class weights; calibrated thresholds |

## Key concepts examiners like

- **Collider:** a variable *caused by both* the exposure and the outcome. Conditioning on it creates a spurious association. *Genomics example:* restricting to peaks called in a ChIP-seq experiment (called peaks depend on both TF binding **and** accessibility/GC), which can induce an artificial association between GC content and binding. Another: selecting samples that passed QC, where QC depends on both disease status and RNA quality.
- **Inflated performance vs correct conclusions:** a leaky model can still rank features correctly (the biology may be right) while its absolute accuracy is overstated. **Effect-size error** = the magnitude is wrong, but the direction and discovery are real. **False discovery** = the claimed association doesn't exist.
- **Dependent examples + CV:** random k-fold on overlapping windows gives near-duplicate train/test pairs. Chromosome hold-out fixes most of this, but not paralogs across chromosomes.

## How to use this paper in the exam

For any benchmark question, run the checklist: *Who generated the ground truth? Was preprocessing fitted on all data? Are train and test examples related (overlapping windows, same donor, pretraining atlas)? Is there class imbalance hidden behind AUROC? Is a technical variable aligned with the label?*

## Shortcomings of the review (Q3 style)

1. It focuses on **supervised** learning. Unsupervised and self-supervised pitfalls (clustering metrics, foundation-model pretraining overlap) are barely covered. *Improvement:* add pitfalls for embedding evaluation and pretraining leakage.
2. Few **quantitative** demonstrations across many datasets. *Improvement:* a benchmark showing performance inflation per pitfall.
3. Limited guidance on **causal** evaluation (interventional data). *Improvement:* recommend perturbation-based validation (CRISPRi, MPRA).

## Exam-style questions

**Q1 (2 pts).** Define a collider and give a genomics example where adjusting for it induces a spurious association.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A collider is a common *effect* of two variables. Conditioning on it (stratifying, filtering, adjusting) opens a non-causal path and induces association between its causes. Example: only analysing ChIP-seq peaks (peak calling depends on binding and on accessibility/GC), so GC appears associated with binding; or only QC-passing samples. **Keywords:** common effect (0.5), conditioning opens path (0.5), concrete example (1).

</details>

**Q2 (2 pts).** A TF-binding CNN reports AUROC 0.97 with random 10-fold CV on overlapping 1 kb windows. Two problems and fixes?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The first problem is dependent examples: because the windows overlap, a window in the test fold shares most of its sequence with windows used for training, so the model can score well by recognising near-duplicates rather than by generalising, and random k-fold cross-validation does nothing to prevent this. The fix is to split the data by chromosome, so that training and test sequences cannot overlap, and ideally also to group homologous or repeated regions. The second problem is class imbalance: true binding sites are rare relative to the genome, so AUROC is dominated by the large negative set and can look excellent even when most top-ranked predictions are false. The fix is to report the area under the precision–recall curve together with the positive rate, since the AUPRC baseline equals prevalence. Other defensible answers are leaky preprocessing, if motif selection or normalisation was fitted on all the data before splitting, which is fixed by fitting every preprocessing step inside the training fold only, and GC-content confounding, which is fixed by using GC-matched negative sequences. **Keywords:** any two pitfalls (0.5 each) with matching fix (0.5 each).

</details>

# Navigating the Pitfalls of Applying Machine Learning in Genomics

**Paper:** Whalen, S., Schreiber, J., Noble, W. S. & Pollard, K. S. "Navigating the pitfalls of applying machine learning in genomics." *Nature Reviews Genetics* 23, 169–181 (2022). [doi:10.1038/s41576-021-00434-9](https://doi.org/10.1038/s41576-021-00434-9)
**Lecture link:** L3 (working with DNA), after-lecture paper. **This is the single most useful page on the site during the exam:** every "is the benchmark fair?" and "design a better experiment" question is answered with this vocabulary.
**Keywords:** distributional differences, covariate shift, dependent examples, data leakage, confounding, collider, leaky preprocessing, class imbalance, unbalanced classes, chromosome split, cross-validation, group k-fold, inflated performance, effect size error, false discovery, negative controls, GC matching, AUROC, AUPRC, prevalence

> **🧭 EXAM USE.** When a question asks whether a comparison is fair, walk these five pitfalls in order and name the ones that apply. When it asks you to design a better experiment, your answer is: fix the split, fit preprocessing inside the fold, match the confounder, report AUPRC with prevalence, and add a negative control.

---

## 1. The framing: three assumptions that genomics breaks

Supervised machine learning rests on assumptions that are routinely violated by genomic data:

| Assumption | What it means | How genomics breaks it |
|---|---|---|
| **Identically distributed** | Train and test come from the same distribution | Different cell lines, cohorts, platforms, ancestries |
| **Independent** | Each example is a fresh draw | Overlapping windows, paralogues, repeated donors, neighbouring cells |
| **No hidden common cause** | Features relate to the label directly | GC content, sequencing depth and batch all correlate with labels |

The review's contribution is not a new method but a **shared vocabulary and checklist**, which is exactly what an examiner wants you to deploy.

## 2. The five pitfalls, each in full

### 2.1 Distributional differences (covariate shift)

**What it is.** The distribution of inputs, or of the relationship between inputs and labels, differs between training and deployment.

**Genomic instances.** Training a model on cell lines and applying it to primary tissue; training on one ancestry's genotypes and applying to another; a batch effect between the cohort used for training and the one used for testing; a model trained on ENCODE assays applied to data generated with a different protocol.

**Consequence.** In-distribution scores are optimistic and transfer is poor. Crucially, the model can be *right* about the training distribution and still useless.

**Fixes.** Evaluate on genuinely external data, not a random split of one dataset. Correct batch effects, or use domain adaptation and adversarial training to learn representations invariant to the domain. Report performance **per domain**, not pooled, so that a single good domain cannot mask several bad ones.

**Where you have already met it:** the zero-shot foundation-model evaluation (models applied to datasets outside their pretraining distribution); OmicsTweezer (optimal transport used specifically to align pseudo-bulk with real bulk); the deconvolution-benchmark's warning that simulation may favour methods matching its assumptions.

### 2.2 Dependent examples

**What it is.** Test examples are statistically related to training examples, so the test set "remembers" the training set. This is the most common form of leakage in genomics and the hardest to see.

**Genomic instances.** Overlapping or adjacent sequence windows; homologous or paralogous genes and proteins; repeated measurements from the same individual; neighbouring cells in a tissue; variants in linkage disequilibrium with one another.

🧮 **Worked illustration.** Tile the genome into 1 kb windows with a 500 bp stride. Every window shares half its sequence with each neighbour. Under random 10-fold cross-validation, a test window has roughly a 90% chance that each of its two neighbours is in training, so the model can score well by recognising near-duplicates. Reported AUROC can exceed 0.95 while performance on a held-out chromosome is far lower.

**Fixes.** Split by **chromosome**, by **sequence-similarity cluster**, by **gene family**, or by **individual**, using group k-fold so that related examples never straddle the split. Note that chromosome hold-out fixes overlap but **not** paralogues, which sit on different chromosomes, so a similarity-based filter is needed as well.

**Where you have already met it:** SpliceAI's exclusion of paralogues; scooby inheriting Borzoi's sequence-level splits; Enformer's cross-species homology leakage; GeneICL's within-cohort evaluation.

### 2.3 Confounding

**What it is.** A third variable influences both the features and the label, so the model learns the confounder rather than the biology.

**Genomic instances.** GC content or CpG density correlating with both sequence features and peak calls; sequencing depth correlating with detection; batch aligning with condition because cases and controls were processed separately; tumour purity correlating with both expression and survival.

**The collider, precisely.** A **collider** is a variable that is a **common effect** of two others. Conditioning on it — by stratifying, filtering, or adjusting for it — opens a non-causal path and **induces** an association between its causes that does not otherwise exist.

🧮 **Genomic collider example.** Called ChIP-seq peaks depend both on true transcription-factor binding and on chromatin accessibility or GC-driven sequencing efficiency. Restricting an analysis to called peaks conditions on that common effect, which can create an apparent association between GC content and binding among the retained regions even if none exists genome-wide. A second example: restricting to samples that passed quality control, where passing depends both on disease status and on RNA quality, which induces an artefactual relationship between them.

**The rule:** adjust for **confounders** (common causes), never for **colliders** (common effects). Deciding which is which requires a causal diagram, not a correlation matrix.

**Fixes.** Randomise the experimental design so batch cannot align with condition. Use **matched negatives**, for example GC- and length-matched background sequences. Include **negative controls** whose answer is known, such as a transcription factor not expressed in the cell type (exactly what ChromBPNet does with GATA1 in GM12878). Report results stratified by the suspected confounder.

### 2.4 Leaky preprocessing

**What it is.** Any step that uses information from the whole dataset before the split: normalisation, feature selection, imputation, dimensionality reduction, batch correction, even the choice of which features to keep.

**Why it is insidious.** The leak is invisible in the model code, because the model itself never sees the test labels — but the *features* were chosen or scaled using them.

**Genomic instances.** Selecting highly variable genes on all cells and then splitting; quantile-normalising the full expression matrix; fitting a PCA or a batch correction on train and test together; choosing a p-value threshold using the test set.

**Fixes.** Fit every transformation **inside the training fold** and apply the fitted transformation to the held-out fold, which is what a pipeline object enforces. Where a method is intrinsically unsupervised on the whole dataset (scVI, SpatialGlue, CDState all train on the data they are evaluated on) say so explicitly and evaluate with that in mind, rather than pretending there is a clean split.

### 2.5 Unbalanced classes

**What it is.** The positive class is rare, so metrics that average over the negatives are dominated by them.

**Genomic instances.** True enhancers among candidate elements; causal variants among variants in a locus; splice sites among nucleotides; rare cell types; pathogenic among benign variants.

🧮 **Worked illustration.** Ten thousand candidate variants, one hundred of them causal, so prevalence is 1%. A model that ranks most causal variants in the top 20% achieves AUROC ≈ 0.9. Among its top 200 predictions, 40 are causal, so precision is 0.20 and AUPRC is roughly 0.2–0.3 — against a random baseline of **0.01**. The model is genuinely 20–30× better than chance and still wrong four times out of five at its operating point. Both statements are true and both must be reported.

**Fixes.** Report **AUPRC together with the prevalence**, since the AUPRC baseline equals prevalence and values are therefore not comparable across datasets with different balance. Use stratified sampling and class weights during training. Calibrate the decision threshold to the intended use. Where the number of positives is known, **top-k accuracy** is the cleanest summary (SpliceAI's choice).

## 3. Inflated performance versus wrong conclusions

A distinction the review makes that examiners like:

| Failure | Meaning | Example |
|---|---|---|
| **Inflated performance** | The discovery is real, the reported accuracy is too high | Leaky CV on overlapping windows, where the motif found is still correct |
| **Effect-size error** | Direction is right, magnitude is wrong | Sequence models predicting the sign of an eQTL but not its size |
| **False discovery** | The claimed association does not exist | A collider-induced GC–binding association |

So a leaky model is not automatically useless; what is lost is the ability to state *how well* it works, and sometimes that is all that matters.

## 4. Shortcomings of the review itself

Useful for a "critique the paper" question:

1. **Supervised focus.** Unsupervised and self-supervised pitfalls are barely covered: clustering-metric circularity, evaluation of embeddings, and pretraining-corpus overlap, which is now the dominant leakage mode for foundation models. *Improvement:* add a section on embedding evaluation and documented pretraining corpora.
2. **Little quantification.** Pitfalls are described rather than measured. *Improvement:* a benchmark that induces each pitfall deliberately and reports the resulting inflation, so reviewers have a sense of magnitude.
3. **Causal evaluation is thin.** The review stops at avoiding leakage rather than recommending interventional validation. *Improvement:* recommend perturbation benchmarks (CRISPRi, MPRA, saturation mutagenesis) as the standard for causal claims, as Karollus and colleagues did.

## 5. Exam-style questions

**Q1.** Name the five pitfalls and give one genomic instance of each.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The first is distributional differences, for example training a model on immortalised cell lines and applying it to primary tissue, where the input distribution and the feature-label relationship both differ. The second is dependent examples, for example tiling the genome into overlapping sequence windows so that a test window shares most of its sequence with windows used in training. The third is confounding, for example GC content influencing both the sequence features and whether a peak is called, so the model learns composition rather than binding. The fourth is leaky preprocessing, for example selecting highly variable genes or fitting a normalisation on the complete dataset before splitting it, so that information from the held-out data has already entered the features. The fifth is unbalanced classes, for example true causal variants making up around one per cent of the candidates in a locus, so that threshold-free metrics averaged over the negatives look excellent while precision at the operating point is poor.

**Grading keywords:** all five named (1.0, 0.2 each); a correct and specific genomic instance for each (1.0, 0.2 each).

</details>

**Q2.** Define a collider and give a genomic example in which adjusting for it induces a spurious association.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A collider is a variable that is a common effect of two other variables, that is both of them point into it in a causal diagram. Conditioning on a collider, whether by stratifying on it, filtering to one of its values or including it as a covariate, opens a non-causal path between its two causes and therefore induces an association between them that does not exist in the unconditioned population. A genomic example is restriction of an analysis to called ChIP-seq peaks: whether a region is called as a peak depends both on genuine transcription-factor binding and on chromatin accessibility and GC-driven sequencing efficiency, so analysing only peaks conditions on that common effect and can create an apparent relationship between GC content and binding among the retained regions even when none exists genome-wide. A second example is restricting to samples that passed quality control, where passing depends both on disease status and on RNA quality, which induces an artefactual association between the two.

**Grading keywords:** common effect of two variables, formally stated (0.5); conditioning opens a non-causal path and induces association (0.5); a concrete, correct genomic example (1.0).

</details>

**Q3.** State the rule for which variables to adjust for, and why the distinction cannot be made from correlations alone.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The rule is to adjust for confounders, which are common causes of both the exposure and the outcome, and never to adjust for colliders, which are common effects of them; adjusting for a confounder removes a spurious association, whereas adjusting for a collider creates one. The distinction cannot be made from the data's correlation structure because a confounder and a collider can produce identical observed correlations with the exposure and the outcome, so the two are statistically indistinguishable without additional knowledge. Deciding which is which therefore requires a causal diagram built from subject-matter understanding of what causes what, for instance knowing that GC content influences sequencing efficiency rather than being influenced by binding, which is why the review insists on reasoning about mechanism before choosing covariates.

**Grading keywords:** adjust for common causes, never for common effects (0.75); identical observed correlations, statistically indistinguishable (0.75); requires a causal diagram from domain knowledge (0.5).

</details>

**Q4.** A transcription-factor binding CNN reports AUROC 0.97 under random 10-fold cross-validation on overlapping 1 kb windows. Identify two pitfalls and give the fix for each.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The first pitfall is dependent examples: because the windows overlap, a window placed in the test fold shares a large part of its sequence with windows in the training fold, so the model can achieve a high score by recognising near-duplicates rather than by generalising, and random cross-validation does nothing to prevent this. The fix is to split the data by chromosome so that training and test sequences cannot overlap, using group cross-validation, and additionally to remove paralogous or repeat-related sequences, since those can be shared across chromosomes. The second pitfall is unbalanced classes: genuine binding sites occupy a tiny fraction of genomic windows, so the area under the receiver operating characteristic curve is dominated by the vast negative set and can be near one while most top-ranked predictions are false. The fix is to report the area under the precision-recall curve together with the prevalence, since that curve's random baseline equals the positive rate, and to calibrate the operating threshold to the intended use. Other defensible answers are leaky preprocessing, if motif selection or normalisation was fitted before splitting, fixed by fitting inside the training fold, and GC confounding, fixed by using composition-matched negatives.

**Grading keywords:** dependent examples identified with the overlap mechanism (0.5) and the chromosome or group split fix including the paralogue caveat (0.5); class imbalance identified with the AUROC inflation mechanism (0.5) and the AUPRC-with-prevalence fix (0.5).

</details>

**Q5.** Distinguish inflated performance, effect-size error and false discovery, with an example of each.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Inflated performance means that the substantive finding is correct but the reported accuracy is too high, as when leaky cross-validation on overlapping windows yields an exaggerated area under the curve while the motif the model discovered is genuinely the binding motif; the discovery stands, the number does not. Effect-size error means that the direction or existence of an effect is right but its magnitude is wrong, as when a sequence model correctly predicts that a variant lowers expression but is badly miscalibrated about by how much, which matters when the prediction is used to prioritise by severity. False discovery means that the claimed relationship does not exist at all, as when conditioning on called peaks, a collider, produces an apparent association between GC content and transcription-factor binding. The practical importance of the distinction is that a leaky analysis is not automatically worthless: what is lost is the ability to state how well the method works, which is fatal only when the number itself is the claim.

**Grading keywords:** all three defined correctly (0.75); a correct example for each (0.75); the consequence that leaky results may still be substantively right (0.5).

</details>

**Q6.** Why is chromosome hold-out insufficient on its own, and what would you add?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Splitting by chromosome prevents the most obvious dependence, namely that two windows physically overlap or lie adjacent to one another, but relatedness in genomics is not confined to physical adjacency. Paralogous gene families, segmental duplications, transposable-element families and repeat classes have near-identical members distributed across different chromosomes, so a test chromosome can contain sequences that are close copies of training sequences, and a model can score well by recognising the family rather than by generalising. I would therefore add a similarity-based filter on top of the chromosome split, clustering sequences by alignment identity and ensuring that no cluster is split across folds, and for gene-level tasks I would hold out whole gene families; for cohort data I would additionally split by individual and, where relevant, by study or platform, so that donor-level and batch-level dependence is also removed.

**Grading keywords:** chromosome split handles overlap and adjacency only (0.5); paralogues, duplications and repeat families cross chromosomes (0.75); add similarity clustering, family-level and donor or study-level grouping (0.75).

</details>

**Q7.** A paper reports AUROC 0.88 and AUPRC 0.06 on a causal-variant benchmark with 0.5% positives. Is the model useful? Justify quantitatively.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Both numbers must be read against the correct baselines. The area under the precision-recall curve has a random baseline equal to the prevalence, which is 0.005 here, so an area of 0.06 is about twelve times better than chance and therefore reflects a real, substantial signal rather than noise. The area under the receiver operating characteristic curve, by contrast, looks impressive largely because the negative set is enormous, so even a considerable number of false positives produces a very small false-positive rate; 0.88 should not be interpreted as nearly solving the problem. Practically the model is useful for prioritisation, that is for reducing a list of thousands of candidates to a shortlist worth testing experimentally, but not for confident individual calls, since at any usable operating point the great majority of its top predictions will still be false. A full report should therefore state the prevalence, give precision and recall at the specific threshold intended for use, and compare against a sensible baseline such as distance to the transcription start site or conservation.

**Grading keywords:** AUPRC baseline equals prevalence, so 0.06 is about twelvefold enrichment (0.75); AUROC inflated by the large negative set (0.5); conclusion: useful for prioritisation not for individual calls, with the reporting requirements (0.75).

</details>

**Q8.** Give three distinct ways that pretraining a foundation model can leak evaluation data, and how each should be handled.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The first is direct dataset overlap, where cells or samples from the evaluation dataset were part of the pretraining corpus, as happened with Tabula Sapiens and the immune atlas for scGPT and with part of the pancreas data for Geneformer; this should be handled by documenting corpora at study level and constructing benchmarks verifiably absent from them, reporting seen and unseen datasets separately. The second is genomic-interval overlap in sequence models, where a variant used for evaluation lies inside a region that was part of training, or where an orthologous region in another species was in training, which is why Borzoi's splits are inherited by scooby and why cross-species models need orthologue exclusion. The third is indirect leakage through the labels, where the evaluation labels were themselves produced by a pipeline related to the model's inputs, as with cell-type labels derived by highly variable gene and principal component clustering, or cross-species correspondences derived from one-to-one BLAST orthologues, which should be handled by validating against an independent modality such as morphology, electrophysiology or spatial position rather than against labels from a homologous pipeline.

**Grading keywords:** corpus overlap with the documentation and seen-versus-unseen remedy (0.75); genomic interval or orthologue overlap with split inheritance and orthologue exclusion (0.75); label circularity with independent-modality validation (0.75).

</details>

**Q9.** You are asked to redesign the benchmark in a paper that compares a new method against five competitors on three datasets. Write the protocol.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** I would fix the data partition first, splitting by the unit that carries dependence, which for sequence tasks means chromosomes with an additional sequence-similarity filter and for cohort data means individuals or studies, publishing the exact partitions so that every method uses the same ones, and holding out a final test partition that is untouched during any tuning. I would then standardise the inputs, giving every method the same preprocessed matrices, the same feature selection and the same dimensionality, so that differences cannot arise from preprocessing, and I would fit every preprocessing step inside the training partition only. For hyperparameters I would give each competitor a tuning budget equal to that spent on the new method, reporting both default and tuned performance, since defaults reflect practice while tuned results reflect capability. For metrics I would report a discrimination metric and a calibration metric together with the prevalence, use the area under the precision-recall curve rather than the receiver operating characteristic alone where positives are rare, and stratify results by the main confounders and by the subgroups where the method's claim applies, for example by genomic distance or by whether a gene has any measured interaction. I would quantify uncertainty by repeating every method over several random seeds and bootstrapping the evaluation examples, reporting confidence intervals and paired tests on identical examples rather than comparing point estimates. Finally I would add controls that bound the result from below and above: a trivial baseline such as no change or distance alone, a permuted or randomised version of the method's distinctive input to show that its advantage depends on real signal, and a negative control whose correct answer is known.

**Grading keywords:** dependence-aware published splits with an untouched test set (0.5); identical inputs and preprocessing fitted inside the fold (0.5); matched tuning budget, defaults and tuned both reported (0.5); appropriate metrics with prevalence and stratification (0.5); seeds, bootstrapping, paired tests (0.5); trivial baseline, randomised-input control and negative control (0.5).

</details>

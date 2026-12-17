# GRASS-MIL: Phenotype-Associated Spatial Structures with Graph Multiple-Instance Learning

**Paper:** Rabuzin, L., Yates, J., Xu, M. & Boeva, V. "GRASS-MIL: graph-based representation and discovery of phenotype-associated spatial structures with multiple instance learning." *bioRxiv* (October 2026), preprint. [doi:10.64898/2026.10.08.757722](https://doi.org/10.64898/2026.10.08.757722)
**Lecture link:** L11 / spatial omics. Compare [SpatialGlue](papers/spatialglue.md), [H&Enium](papers/henium.md).
**Keywords:** multiple instance learning, MIL, attention, graph neural network, cellular neighbourhoods, niches, spatial proteomics, CosMx, Xenium, MERFISH, cross-platform, additive attribution, signed contributions, logit decomposition, AUROC, NSCLC relapse, HGSOC treatment status, lung adenocarcinoma mortality

**2026:** [PAST](papers/past.md), [SQUALL](papers/squall.md).


**Recent (2025–26):** [pathology foundation models](papers/pathology-foundation-models.md) — the feature extractors underneath.


> **TL;DR.** Sample-level phenotypes (relapse, treatment status, survival) depend on **where** cells sit, not only on which cells are present. GRASS-MIL treats a tissue sample as a **bag of cellular neighbourhoods** (graph-based instances) and learns, with **multiple-instance learning**, both the relevance of each neighbourhood and its **class-specific evidence**. Its central design feature: each sample-level prediction **decomposes into signed contributions from individual neighbourhoods that sum exactly to the predicted logit**, so the explanation is exact rather than a heuristic attention score. Because samples are linked only by a **shared cell-type vocabulary**, one model can be trained jointly across **CosMx, Xenium and MERFISH**.

> **🧭 EXAM USE.** GRASS-MIL's distinctive claim is **exact additive attribution**: the sample-level logit is the sum of signed per-neighbourhood contributions, so the explanation *is* the prediction rather than a saliency heuristic. Note the modest AUROCs (0.57–0.74) — the value is niche-level explanation, not clinical prediction.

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

**Q4.** Why is the simulation with identical global composition the cleanest result in the paper?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The whole premise of the method is that a sample-level phenotype can depend on where cells are rather than only on which cells are present, and the obvious objection to any spatial method is that its apparent performance comes from composition, since composition is far easier to learn and is correlated with spatial organisation in real tissue. The simulation removes that confound by construction: two classes are generated with identical global cell-type composition and differing only in spatial arrangement, so a composition-based classifier has no information to use and indeed performs no better than chance, while GRASS-MIL separates the classes. That is a demonstration rather than an assertion, and it is cleaner than any result on real data, where composition and organisation cannot be disentangled, because the confound has been eliminated rather than adjusted for. The appropriate complement, which real data must supply, is that the model also works where composition is informative without simply reverting to composition, which is why reporting a composition-only baseline alongside every real-data result is necessary; the simulation establishes that the capability exists, and the baseline establishes that it is being used.

**Grading keywords:** the obvious objection is that performance comes from composition, which is easier and correlated with organisation (0.75); the simulation eliminates the confound by construction, composition classifiers at chance (0.75); demonstration rather than assertion, cleaner than real data where the two are entangled (0.5); real data still needs a composition-only baseline (0.25).

</details>

**Q5.** Explain why exact additive decomposition is better than attention weights.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Attention weights in a standard attention-based multiple-instance learning model are non-negative numbers summing to one that determine how instances are pooled, so they indicate which neighbourhoods the model weighted heavily, but three things they do not tell you are which class a neighbourhood supported, how much it changed the prediction, and whether the pooled representation was then transformed nonlinearly in a way that redistributes influence. In consequence a neighbourhood with high attention may be evidence against the predicted class, or may be attended to and then contribute little, and the weights cannot be audited against the prediction because they do not add up to it. GRASS-MIL constrains the pooling to be additive in the logit, so each neighbourhood receives a signed contribution and those contributions sum exactly to the predicted logit; the explanation is therefore an accounting identity rather than a heuristic, every neighbourhood's influence is quantified in the units of the prediction, and the sign says which class it supports. The price is a genuine architectural constraint, since arbitrary nonlinear pooling across instances is excluded, which may cost expressiveness; the paper's position is that exact interpretability is worth that cost for a method whose purpose is to identify which niches matter.

**Grading keywords:** attention weights show where the model looked but not for which class, how much, or whether later nonlinearity redistributes influence (0.75); so high attention can be contrary evidence and cannot be audited against the prediction (0.5); additive logit decomposition gives signed contributions summing exactly to the prediction, an identity in prediction units (0.75); the cost is restricted pooling, traded for exact interpretability (0.5).

</details>

**Q6.** How does a shared cell-type vocabulary enable cross-platform training?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** CosMx, Xenium and MERFISH measure different gene panels with different chemistries, dynamic ranges and detection efficiencies, so their expression values are not comparable and a model taking raw expression as input could not be trained jointly across them without extensive and uncertain harmonisation. GRASS-MIL instead represents each cell by its cell-type label and each instance by a graph of such labelled cells, so the only thing a sample contributes is a spatial arrangement of categories drawn from a vocabulary that all platforms share once their cells have been annotated; the platform-specific measurement is confined to the annotation step and does not enter the model. That makes joint training across platforms possible, which matters because spatial cohorts are individually small, and the ovarian cancer result is a joint model across all three platforms. The cost is a deliberate loss of information, since within-type expression variation, activation states and continuous gradients are discarded, so the model cannot detect a phenotype that depends on how a cell type is behaving rather than on where it is; and the result becomes dependent on the annotation, so differences in how cell types were called between platforms or studies reappear as apparent spatial differences.

**Grading keywords:** platforms differ in panel, chemistry and sensitivity, so expression is not comparable and raw-expression models cannot be joined (0.75); representing cells by shared cell-type labels confines platform specificity to annotation (0.75); enables joint training, which matters because spatial cohorts are small (0.5); cost, loses within-type state and becomes dependent on consistent annotation (0.5).

</details>

**Q7.** What should be made of AUROCs between 0.57 and 0.74?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** They are modest and should not be presented as clinically useful prediction: an area under the curve of zero point five seven for relapse is barely above chance, and even zero point seven four for treatment status is far from a usable classifier, so the honest reading is that spatial organisation carries some signal about these phenotypes rather than that the phenotypes can be predicted. Several things must accompany such numbers before even that weaker claim is secure, namely confidence intervals, which on cohorts of this size will be wide, the number of samples rather than cells since the sample is the unit of analysis and spatial cohorts typically contain tens of slides, performance under repeated splitting and across seeds, and comparison with a composition-only baseline and a clinical-variables baseline, since neither modest figure means anything if composition or stage achieves it. What the paper's value rests on instead is the niche-level explanation, since the decomposition nominates specific spatial structures, such as an immune-rich niche intermixed with malignant cells or a neutrophil-macrophage niche associated with mortality, and those are biological hypotheses that can be examined independently of whether the classifier is accurate. An exam answer should say exactly this and should ask for external-cohort validation before any of it is treated as established.

**Grading keywords:** states plainly that these are modest and not clinically useful, 0.57 barely above chance (0.75); demands confidence intervals, sample counts rather than cell counts, repeated splits and seeds (0.75); demands composition-only and clinical baselines (0.5); the value is the niche-level hypotheses, which are examinable independently; external validation needed (0.5).

</details>

**Q8.** How is a neighbourhood defined, and why does that choice matter?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** An instance is a local cellular neighbourhood represented as a graph of cells with their cell-type labels, so defining it requires choosing which cells belong together, typically by a spatial radius or a number of nearest neighbours, and how the graph over them is constructed. The choice matters because it fixes the scale at which the model can detect anything: a neighbourhood much smaller than the structure of interest cannot contain it, so a niche spanning several hundred micrometres is invisible to instances of a few cells, while a neighbourhood much larger averages over distinct structures and reverts toward global composition, which is precisely the comparison the method is trying to beat. The choice also determines how many instances each sample contributes and how much they overlap, which affects both the statistics of the attribution, since overlapping instances are not independent, and the interpretability of the result, since a contribution attributed to one neighbourhood is partly shared with its neighbours. Because the biologically relevant scale is not known in advance, the appropriate practice is to report results across a range of neighbourhood sizes, to show that the identified niches and the performance are stable across that range, and to treat a finding that appears at only one scale with caution; multi-scale instances would be a natural extension.

**Grading keywords:** instance as a graph of labelled cells defined by radius or k nearest neighbours (0.5); the scale bounds what is detectable, too small misses niches and too large reverts to composition (0.75); affects instance count, overlap, attribution independence and interpretation (0.75); sweep the scale and require stability, with multi-scale as an extension (0.5).

</details>

**Q9.** Why is MIL the right framework rather than labelling neighbourhoods directly?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Labelling neighbourhoods directly would require knowing which local structures are associated with the phenotype, which is exactly what is unknown and what the study is trying to discover; the only labels available are at the level of the sample, since relapse, treatment status and survival are properties of a patient and not of a region of tissue. Multiple-instance learning is designed for precisely this weak supervision: the model is trained on bag labels while inferring which instances within the bag are responsible, so the discovery of the relevant neighbourhoods is an output rather than an input. Attempting to supply neighbourhood labels by propagating the sample label to every neighbourhood would be wrong because most neighbourhoods in a relapsing tumour are presumably unremarkable, so the labels would be largely noise and the model would learn whatever is most common rather than what is relevant. The framework also matches the biology of the claim, which is that a phenotype can be driven by particular local structures rather than by the tissue as a whole, and GRASS-MIL's additive decomposition then converts the inferred instance relevance into an auditable statement about which neighbourhoods account for the prediction and in which direction.

**Grading keywords:** which neighbourhoods matter is the unknown, and only sample-level labels exist (0.75); MIL is designed for this weak supervision, with instance relevance as an output (0.75); propagating the bag label to all instances would be mostly noise and would learn the commonest structure (0.5); the framework matches the biological claim, and additive decomposition makes it auditable (0.25).

</details>

**Q10.** What would a composition-only baseline look like and why is it essential?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It would take the same cell-type annotations and reduce each sample to the vector of its global cell-type proportions, discarding all spatial information, and fit a simple classifier such as penalised logistic regression on those proportions, using the same samples, the same folds, the same tuning budget and the same seeds as the spatial model. It is essential because composition is correlated with spatial organisation in real tissue and is far easier to learn, so a spatial model that outperforms chance may be doing so entirely through composition that its graphs happen to encode, and without the baseline the central claim of the paper cannot be evaluated on the real datasets at all. The simulation establishes that the model can use spatial structure when composition is uninformative, but it cannot establish that it does so on the ovarian, lung and non-small-cell data, where composition is informative; only the gap between the spatial model and the composition baseline on those data speaks to that. Given the modest areas under the curve reported, the gap may be small, so it must be accompanied by confidence intervals and by variability across splits and seeds, and a spatial model that fails to exceed the composition baseline should be reported as such, since the niche-level explanations would then be describing composition in spatial language.

**Grading keywords:** global cell-type proportions with a simple classifier under identical folds, budget and seeds (0.75); composition correlates with organisation and is easier, so performance may be composition alone (0.75); the simulation cannot substitute, only the real-data gap speaks to it (0.5); with modest AUROCs the gap needs intervals and seed variability, and failure must be reported (0.5).

</details>

**Q11.** Design a validation of an identified niche.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The claim is that a particular spatial arrangement of cell types is associated with a phenotype, so validation requires finding the same arrangement, defined in advance, in samples the model never saw. I would first fix an operational definition of the niche, specifying the cell types, their proportions and the spatial criterion, so that it can be scored by a procedure independent of the model, and then quantify its abundance in an external cohort, ideally on a different platform and from a different centre, and test its association with the phenotype directly, without the model in the loop; that separates the niche as a biological object from the classifier that proposed it. Within the original data I would establish robustness, by confirming that the niche is identified across seeds, cross-validation folds, neighbourhood sizes and, where several platforms contributed, within each platform separately, since a niche appearing only in one configuration is a property of that configuration. I would check that it is not an artefact of annotation or of technical variation, by verifying that the constituent cell types are called consistently across platforms and that the niche's abundance is uncorrelated with slide quality, cellularity and batch. Orthogonal confirmation should come from a modality the model did not use, such as multiplexed immunofluorescence or standard immunohistochemistry on serial sections scored by a pathologist blind to the phenotype, and ideally from a functional read-out suggesting why the arrangement matters, for instance evidence of immune exclusion or of ligand-receptor signalling between the constituent types. Finally I would state the limits: an association in an external cohort establishes reproducibility, not causation, and the modest classifier performance means the niche explains part of the variation at most.

**Grading keywords:** pre-specified model-independent operational definition of the niche (0.75); abundance scored and tested in an external cohort, different platform and centre, without the model (0.75); robustness across seeds, folds, neighbourhood sizes and platforms (0.5); annotation and technical-artefact checks; orthogonal confirmation by blinded imaging and a functional read-out (0.75); reproducibility is not causation, and the effect is partial (0.25).

</details>

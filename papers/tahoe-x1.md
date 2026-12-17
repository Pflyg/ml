# Tahoe-x1: A 3-Billion-Parameter Single-Cell Model Trained on Perturbations

**Paper:** Tahoe-x1 (2026) — a ~3 B-parameter single-cell foundation model trained with a large drug-perturbation atlas (Tahoe-100M-style data) in the pretraining corpus. Check the preprint for the exact parameter count, corpus composition and benchmark protocol before quoting figures.
**Lecture link:** L10–L12 (single-cell foundation models) and the perturbation block. Compare [scFoundation](papers/scfoundation.md), [scPRINT](papers/scprint.md), [State](papers/state.md), [C2S-Scale](papers/c2s-scale.md) and the critical benchmarks: [scFM GRN benchmark](papers/scfm-grn-benchmark.md), [Systema](papers/systema.md), [BiPert](papers/bipert.md).
**Keywords:** foundation model, 3 billion parameters, drug perturbation atlas, Tahoe-100M, pretraining corpus composition, diversity beats volume, perturbation in pretraining, zero-shot, linear probe, scaling, MoE, cell line bias, batch structure, benchmark saturation

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Input** | A single cell's expression profile (gene–value pairs), optionally with the perturbation or treatment context |
> | **Pretraining corpus** | Large-scale single-cell data **including a very large drug-perturbation atlas** — the defining choice |
> | **Scale** | ~**3 billion** parameters, among the largest single-cell models reported |
> | **Output** | A cell embedding, plus task heads/probes: cell-type annotation, perturbation-response prediction, drug-mechanism grouping |
> | **Central claim** | Putting **perturbation data into pretraining** — rather than only fine-tuning on it — yields representations that transfer better to perturbation tasks |

> **TL;DR.** Most single-cell foundation models are pretrained on **observational** atlases: cells as they are, across tissues and donors. Tahoe-x1's bet is that this is the wrong corpus if you care about **perturbation**, because observational data contains no information about *interventions* and a model never shown an intervention has no reason to represent one well. It therefore puts a very large drug-perturbation atlas into pretraining and scales to roughly three billion parameters. The counter-argument is the one the course keeps returning to: **a perturbation corpus from a handful of cancer cell lines is enormous in cells and narrow in biology**, and diversity, not volume, is what has been shown to drive transfer.

> **🧭 EXAM USE.** Use this page for the **corpus-composition** argument. Be ready to (i) explain why observational pretraining may not transfer to interventional tasks, (ii) state the diversity-beats-volume counter-argument with the cell-line-bias specifics, (iii) say what baselines a 3 B-parameter claim must beat, and (iv) connect to the benchmarks that found scale unhelpful.

---

## 0. The problem, in plain terms

🧮 **Two different questions get asked of one model.** "What kind of cell is this?" is an **observational** question: it asks what a profile *is*, and observational atlases are exactly the right training data for it. "What would happen if I inhibited this kinase?" is an **interventional** question: it asks how a profile *changes* under an action, and that information is not present in observational data at all, because nothing in an atlas records an action.

**The field's usual move** is to pretrain observationally and then fine-tune on perturbation data. The implicit assumption is that the pretrained representation is a good *starting point* for the interventional task. Tahoe-x1 questions that assumption: if the pretraining objective never involved an intervention, the representation has no pressure to encode the axes along which interventions move cells.

⚖️ **The trade this creates, which is the whole exam point.**

| | Observational pretraining | Perturbation-heavy pretraining |
|---|---|---|
| **Cells** | Many, across tissues, donors, species, conditions | Can be *more* cells, but from far fewer biological systems |
| **Diversity** | High — this is the axis benchmarks find predictive of transfer | **Low** — large perturbation atlases are typically a modest number of **cancer cell lines** |
| **What the model sees** | What cells *are* | How cells *respond* |
| **Risk** | No interventional structure to transfer | Learns the response geometry **of cell lines**, which may not be the response geometry of primary cells |

🧮 **Why the cell-line concern is specific and not a generic grumble.** Immortalised lines differ from primary cells in ways that bear directly on perturbation response: they are aneuploid, they have been selected for proliferation in culture, their checkpoint and apoptotic pathways are frequently disrupted, and they lack the microenvironment that shapes response in tissue. A drug-response geometry learned under those conditions may be systematically different from the one that matters clinically. **The honest version of the claim is therefore narrower than the headline**: perturbation pretraining helps on perturbation tasks *in systems resembling the pretraining systems*.

---

## 1. Scale (Results)

🧮 **What three billion parameters has to earn.** Several independent benchmarks of single-cell foundation models have found that model scale does not reliably buy performance, and that simple baselines — a linear model on highly variable genes, a PCA embedding, nearest neighbours on scaled counts — match or beat large models on standard tasks. This paper therefore enters a literature that is **sceptical by default**, and a scale claim has to clear a high bar:

| Baseline that must be beaten | Why it matters |
|---|---|
| **Linear probe on HVGs** | The commonest surprise winner; if a 3 B model does not beat it, scale bought nothing on that task |
| **A much smaller model from the same corpus** | Separates corpus from scale — the paper's two claims are confounded unless both are varied |
| **A same-size model on an observational corpus** | The actual test of the corpus hypothesis |
| **Mean-predictor / non-targeting control** | For perturbation tasks, the predict-the-mean degeneracy makes all other comparisons meaningless without it |

⚖️ **The design flaw to look for.** If the paper varies *both* corpus and scale relative to prior models, neither claim is isolated. The informative grid is two corpora × two scales; anything less leaves the central question open.

---

## 2. Why perturbation-in-pretraining is a real idea

🧮 **The mechanism, stated carefully.** Pretraining shapes which directions in representation space are cheap to express. A masked-token objective on observational data rewards encoding the structure that distinguishes cell states as they occur — largely cell identity and its correlates. A corpus in which the *same* cells appear under many different treatments adds a new kind of variation: **matched pairs that differ by an action**. A model fit to such data must represent the axes along which treatments move cells, because those axes are where the residual variance is once identity is accounted for.

**This is the strongest version of the argument, and it is a good one.** It is also the version that predicts a specific failure mode: the learned axes are those of *the treatments in the corpus*, in *the systems in the corpus*, so generalisation should degrade with distance from both — a prediction the paper's evaluation can be checked against.

⚖️ **The retrieval alternative.** If a perturbation atlas is the key ingredient, an obvious competitor is to not pretrain on it at all but to **retrieve from it** — find the most similar measured perturbation and use it directly. This is the cheaper hypothesis, it needs no 3 B parameters, and it is the baseline that most directly threatens the paper's framing. **A model that cannot beat nearest-neighbour retrieval over its own pretraining corpus has not learned to generalise; it has learned to interpolate expensively.**

---

## 3. What it is evaluated on

| Task | What a good result shows | What to check |
|---|---|---|
| **Cell-type annotation** | General representation quality | Linear-probe baseline; is this task saturated? |
| **Unseen-perturbation response** | The actual claim | Split by *perturbation*, not by cell; mean baseline reported; are "unseen" perturbations mechanistically related to seen ones? |
| **Unseen cell line / cell type** | Transfer of response geometry | Primary cells, not only another line |
| **Drug mechanism-of-action grouping** | Whether the embedding organises by mechanism | Whether grouping reflects mechanism or just potency/toxicity, since strong cytotoxics look alike |

---

## Limitations

- **Corpus narrowness is the central one.** Volume of cells is not diversity of biology, and diversity has repeatedly been the better predictor of transfer. A corpus dominated by cancer cell lines teaches the response geometry of cancer cell lines.
- **Corpus and scale are confounded** unless the paper reports the two-by-two grid.
- **Batch structure in large perturbation atlases is severe** — plate, day and passage effects can be as large as treatment effects, so an embedding that organises by treatment may partly be organising by batch, and the control is to check whether non-targeting controls from different batches separate.
- **Mechanism grouping can be dominated by cytotoxicity.** Compounds that kill cells produce similar stress signatures regardless of target, so apparent mechanism structure needs a potency-matched control.
- **Benchmark saturation.** Several standard tasks are close to their reproducibility ceiling, so headroom is small and improvements may be within noise.
- **Cost.** A 3 B-parameter model is expensive to run as well as train, which matters relative to a linear probe that costs nothing.

---

## Exam-style questions

**Q1.** Why might observational pretraining fail to transfer to perturbation tasks?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because the two settings ask different kinds of question and observational data contains no information about the second. Asking what kind of cell a profile represents is observational: it concerns what a profile is, and atlases spanning tissues and donors are the right data for it. Asking what would happen if a kinase were inhibited is interventional: it concerns how a profile changes under an action, and nothing in an observational atlas records an action, so the data cannot contain the mapping from intervention to response. The field's usual move is to pretrain observationally and fine-tune on perturbation data, which assumes the pretrained representation is a good starting point for the interventional task. The reason to doubt that is mechanistic: pretraining shapes which directions in representation space are cheap to express, and a masked-token objective on observational data rewards encoding the structure that distinguishes cell states as they naturally occur, which is largely cell identity and its correlates. There is no pressure to encode the axes along which interventions move cells, because those axes carry little variance in observational data once identity is accounted for. A corpus in which the same cells appear under many treatments supplies a different kind of variation, namely matched pairs differing by an action, and a model fit to such data must represent treatment-response axes because that is where the residual variance lies. The same argument predicts a specific failure mode, that the learned axes are those of the treatments and systems in the corpus, so generalisation should degrade with distance from either, which is a prediction the evaluation can be checked against.

**Grading keywords:** distinguishes observational from interventional questions and notes atlases record no actions (0.75); the pretrain-then-fine-tune assumption stated explicitly (0.5); the mechanism, pretraining shapes cheap directions and identity dominates observational variance (0.75); matched treated/control pairs supply response axes as residual variance (0.75); the predicted failure mode, degradation with distance from corpus treatments and systems (0.5).

</details>

**Q2.** State the diversity-beats-volume counter-argument with specifics.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The counter-argument is that a perturbation atlas can be enormous in cells while being narrow in biology, because such atlases are typically generated in a modest number of immortalised cancer cell lines, so the number of distinct biological systems is small even when the number of cells is in the hundreds of millions. Diversity rather than volume has repeatedly been the better predictor of transfer in the single-cell foundation-model literature, so a corpus optimised for cell count may be worse than a smaller, broader one. The concern is specific rather than generic because immortalised lines differ from primary cells in ways that bear directly on perturbation response: they are typically aneuploid, they have been selected for proliferation in culture, their cell-cycle checkpoint and apoptotic pathways are frequently disrupted, and they lack the microenvironment that shapes response in tissue. A drug-response geometry learned under those conditions may therefore be systematically different from the one that matters in primary cells or in patients, not merely noisier. A second specific concern is batch structure, since plate, day and passage effects in large perturbation screens can rival treatment effects in magnitude, so an embedding that appears to organise by treatment may partly be organising by batch; the control is to check whether non-targeting control cells from different batches separate in the embedding. The honest form of the paper's claim is therefore narrower than its headline: perturbation pretraining helps on perturbation tasks in systems resembling the pretraining systems, and the open question is how far that resemblance has to hold.

**Grading keywords:** volume of cells is not diversity of biology, with atlases spanning few cell lines (0.75); diversity has been the better predictor of transfer (0.5); names concrete cell-line differences, aneuploidy, culture selection, checkpoint and apoptotic disruption, no microenvironment (0.75); batch structure rivalling treatment effects, with the non-targeting-control diagnostic (0.5); restates the claim in its defensible narrower form (0.5).

</details>

**Q3.** What baselines must a 3 B-parameter claim beat?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Four, and omitting any of them leaves the central claim unsupported. First, a linear probe on highly variable genes, which is the commonest surprise winner in single-cell benchmarks; if a three-billion-parameter model does not beat it on a task, then scale bought nothing on that task, whatever the absolute number looks like. Second, a much smaller model trained on the same corpus, which separates the effect of the corpus from the effect of scale, since the paper advances two claims at once and they are confounded unless both are varied. Third, a model of the same size trained on a conventional observational corpus, which is the actual test of the corpus hypothesis and the only comparison that isolates it. Fourth, for any perturbation task, a mean predictor that simply outputs the average perturbed profile or the non-targeting control, because the predict-the-mean degeneracy means a model can score well on correlation metrics while carrying no perturbation-specific information, which makes every other comparison uninterpretable without it. The informative experimental design is therefore a two-by-two grid of corpus type against model scale, evaluated with all four baselines; anything less leaves the question open. A fifth comparison is arguably the most threatening: nearest-neighbour retrieval over the perturbation corpus itself, since if the key ingredient is the atlas then retrieving the most similar measured perturbation is the cheaper hypothesis, and a model that cannot beat retrieval over its own pretraining data has learned to interpolate expensively rather than to generalise.

**Grading keywords:** linear probe on HVGs as the standard surprise winner (0.5); a smaller model on the same corpus to separate corpus from scale (0.75); a same-size model on an observational corpus as the actual corpus test (0.75); the mean predictor or non-targeting control for perturbation tasks, with the degeneracy named (0.75); the two-by-two grid, and retrieval over the corpus as the threatening baseline (0.5).

</details>

**Q4.** Why is retrieval the baseline that most threatens this paper?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because it takes the paper's own causal story seriously and offers a far cheaper mechanism for it. If the reason the model performs well is that its pretraining corpus contains a very large number of measured perturbations, then the information needed for a prediction is already sitting in that corpus as a measurement, and the simplest way to use it is to find the most similar measured perturbation in the most similar system and report its effect. That requires no pretraining, no three billion parameters and no inference cost beyond a nearest-neighbour lookup, and it is auditable, since the retrieved neighbour can be inspected. The comparison is decisive in both directions. If the model beats retrieval, it has learned something that generalises beyond the measurements, which is exactly the claim worth making, and the margin quantifies it. If it does not, then the apparent capability is interpolation within the corpus dressed up expensively, and the correct engineering response is to build the retrieval system instead. The same logic recurs across the course, in the contrast between retrieval and pretraining for perturbation prediction generally and in the observation that strong baselines frequently match large models, so the question to ask of any foundation model is what it can do that a lookup over its training data cannot. A fair implementation matters: the retrieval baseline must have access to the same corpus, must be allowed a sensible similarity metric over both perturbation and cell context, and must be evaluated on the same splits, since a weak retrieval baseline is as misleading as a weak linear one.

**Grading keywords:** retrieval takes the paper's own story seriously, since the corpus holds the measurements (0.75); it is far cheaper, needs no pretraining and is auditable (0.5); decisive in both directions, with the margin quantifying genuine generalisation (0.75); beating retrieval is the claim worth making; failing it means expensive interpolation (0.5); the baseline must be fairly implemented on the same corpus and splits (0.5).

</details>

**Q5.** How should perturbation splits be constructed, and what goes wrong otherwise?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The split must hold out perturbations, not cells, because holding out cells leaves the same perturbation present in training and reduces the task to recognising a treatment the model has already seen, which measures nothing about generalisation to new interventions. Holding out perturbations is necessary but not sufficient, because perturbations are mechanistically related: if a held-out compound shares a target, a pathway or a chemical scaffold with compounds in training, then predicting its effect requires no extrapolation and the split reports a within-mechanism result labelled as an unseen-perturbation result. A properly stratified evaluation therefore reports performance separately for held-out perturbations whose targets or pathways are represented in training and for those whose are not, since the second is the number that matters and it is typically far worse. The same applies on the system axis: holding out a cell line tests transfer across lines, which is a weak test given how similar lines are, whereas holding out primary cells tests whether the response geometry transfers out of culture at all, which is the clinically relevant question. The failure mode without these controls is a published number that describes interpolation while claiming extrapolation. Two further conditions should accompany any such evaluation: a mean-predictor baseline on the same split, since the degeneracy is strongest exactly where the task is hardest, and a measure of the experimental reproducibility ceiling such as split-half correlation between replicates, since a model's score should be reported as a fraction of what replication itself achieves rather than as an absolute correlation.

**Grading keywords:** hold out perturbations not cells, with the reason (0.75); mechanistic relatedness means held-out compounds may need no extrapolation, requiring stratification by shared target or pathway (0.75); the system axis, cell line versus primary cells, with the clinical relevance (0.5); the failure mode is interpolation reported as extrapolation (0.5); mean baseline and split-half reproducibility ceiling on the same split (0.5).

</details>

**Q6.** Mechanism-of-action grouping looks good in the embedding. What else could explain it?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Potency and cytotoxicity, which are the most likely confounders and often the dominant ones. Compounds that kill cells produce a convergent stress response involving cell-cycle arrest, ribosome and translation changes and apoptotic signatures, and that response is far larger in magnitude than the target-specific signature, so strong cytotoxics of unrelated mechanism will cluster together simply because they are strong. Dose is the second confounder: a compound profiled at a high dose and another at a low dose will differ even with the same target, so apparent mechanism structure may be dose structure. Batch is the third, since compounds are often laid out on plates in ways correlated with their source or library, so plate effects can align with chemical classes. Three controls disentangle these. First, match on potency, comparing only compounds producing a similar overall magnitude of transcriptional change, and ask whether mechanism groups survive. Second, regress out or stratify by dose, and test whether the same compound at different doses stays in its mechanism group rather than moving along a severity axis. Third, check whether non-targeting or vehicle controls from different plates separate, which diagnoses batch leakage directly. The positive result that would be convincing is that compounds sharing a target cluster together across different doses, different plates and different potencies, and that mechanism neighbours include pairs with dissimilar chemistry, since chemical similarity is itself a trivial route to transcriptional similarity.

**Grading keywords:** cytotoxic stress response is convergent and larger than target signal, so potency clusters (0.75); dose as a second confounder; plate or library layout as a third (0.75); potency-matched comparison as the first control (0.5); dose stratification, checking a compound stays in its group rather than moving along severity (0.5); vehicle-control separation as batch diagnostic, and the convincing positive result across dose, plate and chemistry (0.5).

</details>

**Q7.** Several benchmarks found scale unhelpful for single-cell models. How does that bear on this paper?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It sets the evidential bar and shifts the burden of proof. Independent benchmarks have found large single-cell models matched or beaten by simple baselines on standard tasks, including linear probes on highly variable genes and basic nearest-neighbour methods, and have found gene-regulatory-network inference from foundation-model representations no better than from much simpler approaches. The default expectation in this literature is therefore that scale does not buy capability, which means a paper claiming otherwise must show not only that its large model performs well but that performance depends on size, by reporting the same corpus at several scales. There are three reconciling possibilities worth stating, because the examiner will want them distinguished. The first is that the earlier benchmarks evaluated the wrong tasks, since annotation and integration are close to saturated and leave little headroom, so a genuine scaling effect would be invisible there and might appear on harder interventional tasks. The second is that the earlier models had the wrong corpus rather than the wrong size, which is exactly this paper's hypothesis and would mean scale helps only with interventional data. The third is that scale genuinely does not help and any apparent gain reflects tuning effort, corpus overlap with evaluation sets, or metric choice. Distinguishing these requires the scale sweep within a fixed corpus, equal tuning budgets across scales, and evaluation on tasks with demonstrated headroom relative to their reproducibility ceilings, which is the design the paper should be read against.

**Grading keywords:** prior benchmarks found large models matched by linear probes and simple methods, including for GRN inference (0.75); the burden shifts to showing performance depends on size via a within-corpus sweep (0.75); the three reconciling explanations, saturated tasks, wrong corpus, no real effect (0.75); the design that distinguishes them, fixed-corpus sweep, equal budgets, tasks with headroom (0.5).

</details>

**Q8.** Where does Tahoe-x1 sit relative to State, scFoundation and C2S-Scale?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** All four are large single-cell models that differ in what they treat as the key missing ingredient. scFoundation's answer is representation: it keeps continuous expression values and handles sequencing depth explicitly with read-depth tokens, so the question it addresses is how a cell should be encoded. C2S-Scale's answer is interface and prior knowledge: it writes the cell as text so that an unmodified language model can consume it, gaining a natural-language interface and the literature associations the backbone already carries, at the cost of quantitative values. State's answer is the structure of the perturbation problem itself, modelling how a set of cells shifts under a perturbation rather than predicting a single profile. Tahoe-x1's answer is corpus composition: the architecture and representation are conventional, and the claimed advance is that perturbation data belongs in pretraining rather than only in fine-tuning, together with scale. The comparison is instructive because the four hypotheses are not mutually exclusive and are rarely tested against one another; a paper advancing one typically holds the others fixed at whatever its predecessors used. The question an examiner can reasonably ask is which hypothesis the evidence supports best, and the honest answer is that the field does not know, because the controlled comparison, same data, same scale, differing in exactly one design choice, has mostly not been run. That is why the benchmarking papers matter as much as the model papers, and why Tahoe-x1's corpus claim should be judged on whether it reports the corpus-controlled comparison rather than on its absolute scores.

**Grading keywords:** scFoundation's ingredient is representation with depth tokens (0.5); C2S-Scale's is interface and literature prior via text (0.5); State's is the structure of the perturbation problem, set-level shift (0.5); Tahoe-x1's is corpus composition plus scale, architecture conventional (0.75); the hypotheses are untested against each other, which is why controlled benchmarking matters (0.75).

</details>

**Q9.** Design the experiment that settles whether perturbation-in-pretraining works.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The design is a controlled grid that varies corpus composition while holding everything else fixed. I would build four pretraining corpora matched in total cell count: purely observational; purely perturbational; a mixture; and an observational corpus matched to the perturbational one in the number of distinct biological systems rather than cells, which isolates diversity from composition. Each corpus would be used to pretrain the same architecture at two or three sizes with identical tuning budgets, giving a corpus-by-scale grid. Evaluation would use perturbation splits stratified by mechanistic relatedness, so held-out compounds sharing a target or pathway with training are reported separately from genuinely novel mechanisms, and system splits that include primary cells rather than only another cell line. Every result would carry a mean-predictor baseline, a linear probe on highly variable genes, and nearest-neighbour retrieval over the perturbational corpus, and would be expressed as a fraction of the split-half reproducibility ceiling so that absolute correlations are interpretable. The informative outcomes are specific. If perturbational pretraining wins only on systems resembling its corpus, the claim is real but narrow and should be stated that way. If the diversity-matched observational corpus does as well, then diversity rather than interventional content was doing the work. If retrieval matches the model, the corpus is the asset and the model is overhead. And if the advantage grows with scale within the perturbational corpus but not within the observational one, that would be the strongest possible support for the paper's thesis, since it would show the two ingredients are complementary rather than redundant.

**Grading keywords:** four cell-count-matched corpora including a diversity-matched observational control (0.75); corpus-by-scale grid with identical tuning budgets (0.5); mechanism-stratified perturbation splits and primary-cell system splits (0.75); mean, linear-probe and retrieval baselines, scores as a fraction of split-half reproducibility (0.75); names the informative outcomes and what each would imply (0.5).

</details>

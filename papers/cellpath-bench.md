# CellPath-Bench: Benchmarking Whole-Slide Cellular Representations

**Paper:** "CellPath-Bench: A Multidimensional Benchmark for Whole-Slide Cellular Representations in Pathology Foundation Models", arXiv 2608.21060 (2026).
**Lecture link:** Pathology. Compare [pathology foundation models](papers/pathology-foundation-models.md), [HistoPrism](papers/histoprism.md), [GRASS-MIL](papers/grass-mil.md), [mSTAR](papers/mstar.md); and the other benchmark pages [spora](papers/spora.md), [Systema](papers/systema.md), [SurvBoard](papers/survboard.md).
**Keywords:** pathology foundation model, whole-slide image, cellular representation, benchmark, multiple instance learning, tile aggregation, cell-level evaluation, PathBench, H-optimus, knowledge distillation, weakly supervised, feature extractor, site stratification

> **🔑 WHAT IT EVALUATES**
>
> | | |
> |---|---|
> | **Object** | **Pathology foundation models** used as feature extractors for whole-slide images |
> | **The gap it targets** | Most pathology benchmarks evaluate at **slide or patient level**. This evaluates the **cellular** representation — what the model encodes about individual cells |
> | **Why that matters** | Slide-level performance can be achieved without any coherent cell-level representation, so a model can top slide benchmarks while being useless for cell-level work |
> | **Design** | **Multidimensional** — several axes rather than one score |

> **TL;DR.** Pathology foundation models are judged almost entirely by slide-level tasks: does the embedding predict diagnosis, subtype, outcome. But a slide-level label can be predicted from **aggregate texture, stain statistics or submitting site** without the model representing a single cell correctly. CellPath-Bench asks the finer question — **what does the representation know about cells?** — which is the right question for every use that goes beyond classification: cell typing, spatial organisation, interaction analysis.

> **🧭 HOW TO USE THIS.** The page for **evaluating at the right granularity** and for the recurring theme of benchmarks that cannot discriminate. Be ready to (i) explain why slide-level success does not imply cell-level competence, (ii) say what MIL aggregation hides, (iii) connect it to site confounding, and (iv) say what multidimensional reporting buys over a single score.

---

## 0. Why granularity is the whole issue

🧮 **The standard evaluation and what it permits.** A pathology foundation model embeds tiles; a multiple-instance-learning aggregator pools them into a slide vector; a head predicts a slide-level label. **The model is then judged by that label's accuracy.**

🧮 **What can produce a correct slide label without any cell-level understanding:**

| Shortcut | Why it works at slide level |
|---|---|
| **Aggregate texture and colour statistics** | Tumour-bearing slides differ in overall appearance from normal ones |
| **Stroma proportion** | Strongly prognostic and visible without resolving any cell |
| **Submitting site signature** | Site is predictable from scanner and staining, and correlated with outcome ([HistoPrism](papers/histoprism.md)) |
| **Tissue type and preparation** | Correlate with label through the sampling procedure |

⚖️ **So a strong slide-level benchmark result is consistent with a representation that does not encode cells at all.** That matters because the uses the field is moving toward — spatial organisation, cell–cell interaction, cell typing, integration with molecular data ([mSTAR](papers/mstar.md), [STORM](papers/storm.md)) — **all require cell-level competence that slide-level evaluation never tested.**

🧮 **This is the same structural critique the site has made three times**, and naming the pattern is the point:

| Field | Benchmark measured | What it failed to require |
|---|---|---|
| Perturbation prediction | Correlation on absolute profiles | The **delta** — perturbation-specific signal ([Systema](papers/systema.md)) |
| Multi-omics survival | Discrimination (C-index) | **Calibration**, and the clinical-variable baseline ([SurvBoard](papers/survboard.md)) |
| Spatial transcriptomics | Region-label accuracy | That the label need **context** rather than cell identity ([NexuST](papers/nexust.md)) |
| **Pathology** | **Slide-level labels** | **Cell-level representation** |

**In every case the benchmark was satisfiable by something easier than the capability claimed.**

---

## 1. What MIL aggregation hides

🧮 **The mechanics.** Thousands of tile embeddings are pooled into one slide vector, usually by attention-weighted averaging. **Pooling is lossy by design** — that is its function — and what survives is whatever the aggregator was trained to preserve for the slide label.

⚖️ **Three specific consequences for evaluation:**

1. **The aggregator can compensate for a poor encoder.** If tile embeddings are noisy but their *average* is informative, attention pooling over thousands of tiles will still produce a usable slide vector. **Slide-level accuracy therefore measures the encoder-plus-aggregator system, not the encoder.**
2. **Attention weights are not an explanation.** They indicate which tiles the aggregator used under this objective, not which are causally responsible — the **attribution-is-not-function** caution again.
3. **A small but decisive region can be diluted or dominated**, depending on pooling: mean pooling buries a small tumour focus among thousands of stromal tiles, max pooling is hostage to one artefact tile.

🧮 **Hence the value of evaluating the representation directly**, at cell level, with the aggregator removed — which is the same logic as frozen linear-probe evaluation in [spora](papers/spora.md) and [Laminar](papers/laminar.md): **if you want to know what the representation contains, do not let a trained aggregator stand between it and the metric.**

---

## 2. What "multidimensional" should buy

⚖️ **A single score forces incommensurable things onto one axis.** Pathology representations are used for cell typing, spatial organisation, morphological measurement, slide-level classification and prognosis, and a model can be excellent at one and poor at another. **Reporting several axes separately converts a league table into a selection guide**, which is what a user actually needs.

| Axis | Question it answers |
|---|---|
| **Cell-level discrimination** | Can cell types be distinguished from the embedding? |
| **Morphological fidelity** | Does the embedding encode size, shape, texture — measurable properties? |
| **Spatial coherence** | Do neighbouring cells embed consistently, and do tissue structures emerge? |
| **Slide-level utility** | The conventional axis, retained for comparability |
| **Robustness / transfer** | Held-out institution, scanner, stain |

🧮 **The robustness axis is the one that must not be omitted**, because of the site-confounding argument: a pathology representation that encodes scanner and staining signature will perform well within a cohort and degrade across institutions, and only a held-out-site evaluation reveals it. **Any pathology benchmark reporting pooled random-split numbers alone is measuring, in part, the ability to recognise hospitals.**

---

## 3. Limitations

- **Cell-level evaluation needs cell-level ground truth**, which means segmentation and annotation — so the benchmark inherits the segmentation problem ([the segmentation challenge](papers/cell-segmentation.md), [SPInfer](papers/spinfer.md)).
- **Annotation convention** determines what counts as correct, so inter-annotator agreement bounds achievable scores.
- **Benchmarks ossify fields** by making their tasks the only ones optimised.
- **Model availability** limits the comparison set to models that are released.
- **A representation benchmark cannot establish clinical utility**, which requires decision impact and external validation.
- **Multidimensional reporting resists summarisation**, so readers and leaderboards will compress it back into one number unless the design actively prevents it.

---

## Understanding questions

**Q1.** Why does slide-level success not imply cell-level competence?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because a slide-level label can be predicted from properties of the whole image that require no correct representation of any individual cell. Aggregate texture and colour statistics differ between tumour-bearing and normal slides, so a model attending to overall appearance can classify correctly. Stroma proportion is strongly prognostic and visible without resolving a single cell, so an outcome prediction can rest on it entirely. Submitting site is predictable from scanner optics and staining protocol and is correlated with outcome through referral patterns and patient population, so a model can predict the label by recognising the hospital. And tissue type and preparation correlate with labels through how samples were collected. Any of these routes yields good slide-level accuracy while the representation encodes nothing coherent about cells. That matters because the uses the field is moving toward, including spatial organisation, cell-to-cell interaction analysis, cell typing and integration with molecular data at cell resolution, all require cell-level competence that slide-level evaluation never tested, so a model topping conventional benchmarks may be unusable for them. The structural critique is the same one that recurs across benchmark papers: in perturbation prediction the metric was satisfiable by predicting the unperturbed or mean profile rather than the perturbation-specific delta; in survival modelling discrimination was measured while calibration and the clinical-variable baseline were not; in spatial transcriptomics region labels proved predictable from cell-intrinsic expression without spatial context. In every case the benchmark was satisfiable by something easier than the capability being claimed, which is the general failure of evaluating at the wrong granularity.

**Key points:** slide labels are predictable from whole-image properties, naming aggregate texture and colour, stroma proportion, site signature correlated with outcome, and tissue preparation; any of these gives accuracy with no coherent cell representation; the field's emerging uses, spatial organisation, interaction, typing and molecular integration, all need cell-level competence never tested; the recurring structural critique across perturbation deltas, survival calibration and spatial context; benchmarks satisfiable by something easier than the claimed capability.

</details>

**Q2.** What does MIL aggregation hide?

<details>
<summary>Show answer & key points</summary>

**Answer.** It hides the quality of the encoder, because the metric measures the encoder and aggregator together. Thousands of tile embeddings are pooled into a single slide vector, usually by attention-weighted averaging, and pooling is lossy by design since that is its purpose; what survives is whatever the aggregator was trained to preserve for the slide label. Three consequences follow for evaluation. The aggregator can compensate for a poor encoder, because if individual tile embeddings are noisy while their average is informative, attention pooling over thousands of tiles still produces a usable slide vector, so slide-level accuracy measures the combined system rather than the representation. Attention weights are not explanations, since they indicate which tiles the aggregator found useful under this objective rather than which are causally responsible, which is the same attribution-is-not-function caution that applies to sequence attribution maps and to contribution scores generally. And the pooling choice determines whether a small decisive region survives, since mean pooling buries a small tumour focus among thousands of stromal tiles while max pooling is hostage to a single artefactual tile such as a fold or pen mark. The implication is that if one wants to know what a representation contains, the aggregator should be removed from the measurement, which is the logic behind frozen linear-probe evaluation used in other benchmarks: freezing the model and fitting only a simple classifier means whatever is achieved must already be present in the embedding, so no trained component stands between the representation and the metric.

**Key points:** pooling is lossy by design and preserves only what the slide label required, so the metric measures encoder plus aggregator; a strong aggregator compensates for a noisy encoder when averages remain informative; attention weights show aggregator usage not causal responsibility, the attribution-is-not-function caution; pooling choice decides whether small decisive regions survive, with mean burying foci and max hostage to artefacts; the remedy is removing the aggregator, as in frozen linear-probe evaluation.

</details>

**Q3.** What does multidimensional reporting buy?

<details>
<summary>Show answer & key points</summary>

**Answer.** It converts a league table into a selection guide, which is what a user actually needs. Pathology representations are used for several incommensurable purposes, including cell typing, spatial organisation analysis, morphological measurement, slide-level classification and prognosis, and a model can be excellent at one while poor at another, so forcing these onto one axis produces a ranking that is wrong for most individual users. Reporting separate axes lets a user pick for their task. Useful axes include cell-level discrimination, asking whether cell types can be distinguished from the embedding; morphological fidelity, asking whether measurable properties such as size, shape and texture are encoded; spatial coherence, asking whether neighbouring cells embed consistently and whether tissue structures emerge; slide-level utility, retained for comparability with the existing literature; and robustness or transfer, evaluated on held-out institutions, scanners and stains. The robustness axis is the one that must not be omitted, because a representation encoding scanner and staining signature will perform well within a cohort and degrade across institutions, and only held-out-site evaluation reveals this; any pathology benchmark reporting pooled random-split numbers alone is measuring, in part, the ability to recognise hospitals. The practical difficulty is that multidimensional reporting resists summarisation, so readers and leaderboards will compress it back into a single number unless the design actively prevents that, for instance by refusing to publish an overall ranking and by requiring per-axis reporting in any citation of the benchmark.

**Key points:** it converts a ranking into a selection guide, since uses are incommensurable and a model can excel at one axis and fail another; names the axes, cell-level discrimination, morphological fidelity, spatial coherence, slide-level utility for comparability, and robustness; robustness must not be omitted because scanner and stain signatures inflate within-cohort performance and only held-out-site evaluation reveals it; pooled random-split numbers partly measure hospital recognition; the difficulty that multidimensional results get compressed back unless the design prevents it.

</details>

**Q4.** Why does cell-level evaluation inherit the segmentation problem?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because evaluating what a representation encodes about cells requires knowing which pixels constitute a cell, and that is produced by segmentation rather than measured. The benchmark must therefore segment the images to define the cells against which the representation is assessed, and every segmentation error enters the evaluation as label noise: a merged mask produces a chimeric region whose true cell type is ambiguous, a split mask produces two partial cells, missed cells are absent from the evaluation entirely and in a type-dependent way since morphologically complex cells are missed most, and boundary errors cause signal from neighbours to be attributed to the wrong cell. The consequence is that the measured ceiling is bounded by segmentation quality rather than by anything about the representation, and segmentation accuracy in difficult tissue has been measured as low as a third before domain adaptation, so in some tissues the evaluation would be largely noise. A second inherited issue is annotation convention: cell-type labels against which discrimination is measured come from annotators applying a convention, and where a cell body ends is partly conventional rather than factual, so inter-annotator agreement bounds the achievable score and should be reported as the ceiling. The constructive response is to report the segmentation method used and its measured accuracy in these tissues, to recompute key results under a second segmentation so sensitivity is visible, to report inter-annotator agreement, and to stratify by tissue density since segmentation is worst where cells are packed, which is also where the interesting spatial biology is.

**Key points:** cell-level evaluation needs cells, which are segmented rather than measured, so errors enter as label noise; names merges giving ambiguous chimeras, splits giving partial cells, type-dependent misses excluding complex cells, and boundary errors misattributing neighbour signal; the measured ceiling is bounded by segmentation, which can be as low as a third in difficult tissue; annotation convention bounds scores, so inter-annotator agreement is the ceiling; report segmentation method and accuracy, recompute under a second segmentation, and stratify by density.

</details>

**Q5.** How does site confounding apply to a representation benchmark?

<details>
<summary>Show answer & key points</summary>

**Answer.** It applies at two levels, and the second is less obvious. At the level of downstream tasks the standard argument holds: submitting institution is predictable from a histology image through scanner optics, colour profile and staining protocol, and is correlated with clinical labels through referral patterns, stage at presentation and treatment, so a model can score well by recognising the institution and predicting its base rate, and a patient-level random split does not prevent this since every site remains in both partitions. Site-level splitting is therefore required with both numbers reported so the gap is visible. At the level of the representation itself the concern is different: an embedding that encodes site identity is carrying batch structure, and that structure will inflate any downstream analysis in which site correlates with the outcome, even analyses the benchmark did not run. The useful diagnostic is to measure directly how accurately site can be predicted from the representation, reporting it as a standard characteristic of a released model in the way parameter count and training corpus are, so that users can judge the risk before building on it. It is worth being precise that encoding site is not itself a failure, since an embedding can carry site and biology simultaneously and a downstream model can be trained to use only the biological directions; the failure is evaluating without controlling for it, which makes the number uninterpretable. A representation benchmark is therefore an ideal place to report site predictability, because it evaluates the embedding directly rather than through a task-trained head.

**Key points:** at task level, site is predictable from the image and correlated with labels, so random patient splits leave the shortcut and site-level splitting with dual reporting is required; at representation level, an embedding encoding site carries batch structure that inflates any site-correlated downstream analysis, including unrun ones; the diagnostic is measuring site predictability from the representation and reporting it as a standard released characteristic alongside parameter count and corpus; encoding site is not itself failure since embeddings carry both and downstream models can select, the failure is uncontrolled evaluation; a representation benchmark is the ideal place to report it.

</details>

**Q6.** Why does the same critique keep recurring across fields?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because benchmarks are built from the data and labels that happen to be available, and the available labels usually track the dominant axis of variation rather than the capability being claimed, so the benchmark is satisfiable by capturing that dominant axis alone. In perturbation prediction the dominant axis was the shared response common to most perturbations, so a mean predictor scored well without any perturbation-specific knowledge. In multi-omics survival the dominant axis was captured by stage, grade and age, so clinical variables alone competed with elaborate molecular models. In spatial transcriptomics the dominant axis was cell type, which also largely determines region identity, so expression-only methods solved supposedly spatial tasks. In pathology the dominant axis at slide level is gross tissue appearance together with institutional signature, so slide labels are predictable without cell-level understanding. The common structure is that the claimed capability is a residual, meaning what remains after the dominant axis is accounted for, while the metric is dominated by the axis itself. Three consequences follow for practice. Every benchmark needs the trivial baseline that captures the dominant axis reported alongside every result, since the margin over it is the only informative quantity. Tasks should be constructed so the trivial solution fails, which usually means matching on the dominant axis by construction. And evaluation granularity should match the claim, since evaluating a cell-level capability with a slide-level label guarantees the mismatch. Recognising the pattern is more valuable than any individual finding, because it tells you what to check in a field you have not read.

**Key points:** benchmarks use available labels, which track the dominant variation axis rather than the claimed capability, making them satisfiable by that axis alone; gives the four instances with their dominant axes, shared perturbation response, stage and grade, cell type, and gross appearance plus site; the common structure that the capability is a residual while the metric is dominated by the axis; the three practices, report the trivial baseline since the margin is informative, construct tasks where it fails by matching on the axis, and match evaluation granularity to the claim; the pattern transfers to unfamiliar fields.

</details>

**Q7.** What can a representation benchmark not establish?

<details>
<summary>Show answer & key points</summary>

**Answer.** Clinical utility, which requires evidence of a different kind entirely. A representation benchmark establishes what information an embedding contains and how it transfers across institutions and tasks, which is a statement about the model. Clinical utility requires showing that using the model changes a decision and that the changed decision improves an outcome relative to current practice, which requires a defined clinical workflow, a comparison against what clinicians already do, and in the strongest form a prospective study. It additionally requires demonstrating an increment over readily available clinical variables such as stage, grade and age, since a model that recapitulates information a clinician already has adds nothing however good its representation, which is the finding that multi-omics survival benchmarking produced. Several further things are outside its scope. Fairness and subgroup validity are not established by pooled performance, which can conceal failure in a demographic subgroup, so subgroup-stratified results are needed. Temporal stability is not established, since staining and scanning practice drift and a model validated on historical slides may degrade on current ones. Mechanistic interpretation is not established, since a representation that discriminates cell types does not thereby explain what distinguishes them, and attention or attribution maps are hypotheses rather than explanations. And robustness to adversarial or out-of-distribution input is a separate question. The appropriate reading is that a representation benchmark answers the question a method developer should ask next, namely which representation to build on, while leaving the questions a clinician should ask largely untouched.

**Key points:** it establishes representational content and transfer, a statement about the model, not clinical utility which needs decision change and outcome improvement against current practice, ideally prospectively; utility also needs an increment over stage, grade and age, per the survival finding; out of scope are subgroup fairness hidden by pooled performance, temporal stability under staining and scanning drift, mechanistic interpretation since discrimination is not explanation and attributions are hypotheses, and adversarial robustness; it answers the developer's next question, not the clinician's.

</details>

**Q8.** How would you stop multidimensional results being compressed into one number?

<details>
<summary>Show answer & key points</summary>

**Answer.** By designing against it rather than hoping, since the pressure to produce a ranking is strong and comes from readers, leaderboards and authors who want a headline. The most effective step is not to publish an overall score at all, because any aggregate immediately becomes the number that is cited, and the weights used to combine incommensurable axes are arbitrary yet determine the ranking. Second, report per axis and per cohort, and present the results in a form that makes a single ordering visibly inappropriate, for instance by showing that the top model differs between axes, which demonstrates empirically that no single ordering exists. Third, pair each axis with a trivial or task-specific baseline so that each number is interpretable on its own terms, which discourages combining them since each is a fraction of a different achievable. Fourth, frame the deliverable explicitly as a selection guide, stating which model to prefer for which use case, since a recommendation framed by purpose resists collapse into a ranking in a way a table of numbers does not. Fifth, require per-axis reporting in the benchmark's own usage terms, so that a paper citing it must report the breakdown rather than a derived summary. The underlying point is that benchmark design shapes field behaviour: a benchmark that offers a single number will cause methods to be optimised for that number, including on axes that do not matter for any real use, which is the ossification risk that any influential benchmark carries.

**Key points:** design against compression rather than hoping, given pressure from readers, leaderboards and authors; publish no overall score, since aggregates become the cited number and combination weights are arbitrary yet decisive; report per axis and cohort, showing that the top model differs by axis to demonstrate no single ordering exists; pair each axis with a baseline so numbers are fractions of different achievables and resist combination; frame the deliverable as a purpose-based selection guide; require per-axis reporting in usage terms; benchmark design shapes field behaviour and single numbers drive ossification.

</details>

**Q9.** What should a pathology foundation model report about itself?

<details>
<summary>Show answer & key points</summary>

**Answer.** Enough for a user to judge whether it fits their purpose without re-running every evaluation. First, site predictability from the representation, reported as a standard characteristic alongside parameter count and training corpus, since an embedding encoding scanner and staining signature will inflate any downstream analysis where site correlates with outcome, and a user building on it needs to know the risk in advance. Second, the training corpus composition, including the number of contributing institutions, scanners, stains and tissue types, and how slides are distributed across them, since diversity rather than volume predicts transfer and a corpus dominated by a few institutions is less diverse than its slide count suggests. Third, per-axis evaluation covering at least cell-level discrimination, morphological fidelity, spatial coherence, slide-level utility and cross-institution transfer, with both random-split and held-out-site numbers so the gap is visible. Fourth, the segmentation method used for any cell-level claim together with its measured accuracy in the relevant tissues, since cell-level results inherit it, and inter-annotator agreement for any annotation-based metric as the achievable ceiling. Fifth, subgroup-stratified performance where demographic metadata exists, since pooled numbers conceal failure in under-represented groups. And sixth, a clear statement of what was not evaluated, since the absence of a comparison is routinely read as strength. The broader principle is that a released model is infrastructure others build on, so its documented characteristics propagate into every downstream study, and under-documentation transfers the cost of evaluation to every user individually.

**Key points:** site predictability from the representation as a standard released characteristic, since it inflates site-correlated downstream analyses; corpus composition by institution, scanner, stain and tissue with distribution, since diversity not volume predicts transfer; per-axis evaluation across the five axes with random-split and held-out-site numbers; segmentation method and its measured accuracy for cell-level claims, plus inter-annotator agreement as the ceiling; subgroup-stratified performance since pooling conceals failures; an explicit statement of what was not evaluated, since absence reads as strength; released models are infrastructure whose documentation propagates downstream.

</details>

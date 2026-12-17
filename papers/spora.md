# spora: A Unified Dataset and Benchmark for Spatial Proteomics

**Paper:** "spora: A Unified Multimodal Dataset and Platform for Spatial Proteomics", arXiv 2610.24002 (2026), EPFL and partner hospitals.
**Lecture link:** Spatial proteomics; benchmarking. Compare [VirTues](papers/virtues.md), [CellPlex](papers/cellplex.md), [SPInfer](papers/spinfer.md), and the benchmark papers [Systema](papers/systema.md), [SurvBoard](papers/survboard.md), [the scFM GRN benchmark](papers/scfm-grn-benchmark.md).
**Keywords:** benchmark, spatial proteomics, IMC, CODEX, Orion, MIBI, immunofluorescence, standardisation, ome.zarr, cell segmentation, cell phenotyping, linear probe, cross-cohort annotation, virtual staining, KRONOS, VirTues, task-specific baselines

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **spora [data]** | **13,546** standardised multiplex images, **5,477** patients, **35** cohorts, **five** technologies (**IMC, CODEX, Orion, MIBI, IF**), **14** tissue origins; resampled to **1.0 µm/px**, `.ome.zarr`; cell and tissue segmentations, structured clinical metadata, **paired H&E** where permitted, per-cell phenotype labels in some cohorts |
> | **spora [io]** | Python library: tiling, **weighted cross-cohort sampling**, lazy multimodal loading, intensity standardisation |
> | **spora [bench]** | Cell **segmentation**; cell **phenotyping** (linear probe and cross-cohort annotation); **diagnostic and therapeutic prediction**; **virtual staining** (multiplex→multiplex and H&E→multiplex) |
> | **Models compared** | FMs **VirTues**, **KRONOS**; specialists **Cellpose**, **InstanSeg**, **StarDist**, **astir**, **MAPS**, **Eva**, **GigaTIME**, **HistoPlexer**, **ROSIE**; plus **ResNet**, linear and nearest-marker baselines |
> | **Headline** | Foundation models generally beat classical baselines, but **performance is far from saturated** on every task |

> **TL;DR.** Spatial proteomics had the problem every young field has: five incompatible technologies, 35 cohorts with different panels, no shared format, and models evaluated by their own authors on their own data. spora supplies the three things that fix this — **standardised data**, a **loading interface**, and a **benchmark with task-specific baselines**. The result is the first like-for-like comparison in the modality, and its most useful finding is **structured rather than a ranking**: foundation models win where a general representation helps and lose where domain knowledge can be hand-encoded.

> **🧭 HOW TO USE THIS.** The page for **what a benchmark infrastructure has to provide**, and for reading results per task rather than as a league table. Be ready to (i) list the three components and why each is necessary, (ii) explain why standardisation is itself a scientific decision, (iii) read the per-task results and say what pattern they show, and (iv) interpret the near-zero H&E→multiplex correlations.

---

## 0. Why the infrastructure is the contribution

🧮 **Three distinct obstacles, which is why there are three components.**

| Obstacle | Component | Why a benchmark alone would not suffice |
|---|---|---|
| **Data is incompatible** — different technologies, resolutions, file formats, panels, metadata conventions | **spora [data]** | Without a common format, every comparison re-implements loading, and differences in preprocessing become differences in result |
| **Loading is the bottleneck** — multiplex images are enormous, panels ragged, cohorts unbalanced | **spora [io]** | A benchmark nobody can run is not a benchmark; weighted cross-cohort sampling is needed or large cohorts dominate training |
| **Evaluation is author-controlled** | **spora [bench]** | The actual comparison, with **task-specific baselines** rather than only other foundation models |

⚖️ **The resampling decision illustrates why standardisation is a scientific act, not a clerical one.** Everything is resampled to **1.0 µm/px**. That makes technologies comparable — and it also **destroys genuine resolution differences** between them, since platforms differ in native pixel size. A method whose advantage lay in exploiting finer resolution cannot show it here. **Standardisation always trades comparability against fidelity, and the right response is not to avoid it but to state what was normalised away**, because a benchmark's preprocessing decisions bound what any result on it can mean.

🧮 **Weighted cross-cohort sampling deserves the same scrutiny.** Cohorts differ enormously in size, so uniform sampling lets the largest dominate, and a model trained that way is really a model of those cohorts. Weighting corrects it — but the weights are a choice that affects every trained model, so they are a hyperparameter of the **benchmark**, not of the methods, and should be reported as such.

---

## 1. The tasks, and what each tests

| Task | Form | What it actually measures |
|---|---|---|
| **Cell segmentation** | Instance segmentation | The pipeline's first stage, on which everything downstream depends ([SPInfer](papers/spinfer.md)) |
| **Phenotyping — linear probe** | Freeze the model, fit a linear classifier on its features | **Representation quality**: whatever the probe achieves must already be in the embedding |
| **Phenotyping — cross-cohort annotation** | Annotate cells in a cohort unlike those trained on | **Transfer**, the harder and more practically relevant version |
| **Diagnostic / therapeutic prediction** | Attention-based MIL over tiles → patient label | Clinical utility — and where **site confounding** applies in full |
| **Virtual staining, multiplex→multiplex** | Predict a held-out marker from the measured ones | Whether marker correlations are learnable |
| **Virtual staining, H&E→multiplex** | Predict protein markers **from a histology image** | Whether morphology determines protein abundance |

🧮 **The two phenotyping variants are not redundant, and the distinction is the sharpest methodological point here.** A linear probe asks whether the information is *present* in the representation. Cross-cohort annotation asks whether it is *usable on data unlike the training data*. **A model can top the first and lose the second**, which is exactly what happens: VirTues scores highest on linear-probe phenotyping in **every** cohort, yet ranks first on only **4 of 8** cross-cohort annotation cohorts, with **astir** or **MAPS** beating it on several. **Reporting only the probe would have told a much flattering and much less useful story.**

---

## 2. The results, read as a pattern

| Task | Outcome |
|---|---|
| Linear-probe phenotyping | **VirTues highest in every cohort** |
| Cross-cohort annotation | VirTues first on **4 of 8**; astir or MAPS win several |
| Segmentation | VirTues leads on **6 of 8** |
| Tissue-level prediction | VirTues beats KRONOS on 4 tasks, matches on 2 |
| Virtual staining, multiplex→multiplex | VirTues best among these methods |
| **Virtual staining, H&E→multiplex** | **Near-zero correlations for most markers** |

🧮 **The pattern, which is more informative than any single number.** Foundation models win where a **general learned representation** is the useful thing — producing features a simple classifier can exploit, or segmenting cells. Specialists win where **domain knowledge can be encoded directly**: annotation tools like astir and MAPS use explicit marker-to-cell-type knowledge, which is hand-supplied rather than learned, and in a cross-cohort setting that prior transfers better than a learned representation does. **So the competition is not model versus model but learned representation versus encoded knowledge, and which wins depends on whether the knowledge exists in usable form.**

⚖️ **The near-zero H&E→multiplex result is the most scientifically interesting number in the paper**, and it should be read carefully rather than as a failure of those methods. It bears directly on the entire histology-to-molecular programme ([DeepSpot-M](papers/deepspot-m.md), [PAST](papers/past.md), [H&Enium](papers/henium.md), [mSTAR](papers/mstar.md)): **if most protein markers cannot be predicted from morphology, the question becomes which ones can and why.** Three readings compete — that protein abundance is genuinely less morphologically determined than transcript abundance; that these particular models are weak; or that the evaluation is harsher than those used in the histology literature, where results are often reported on favourable marker subsets. **Distinguishing them requires per-marker reporting with a measured ceiling**, and the result as it stands is a strong argument that the histology-to-molecular field should report per-marker performance rather than averages.

---

## 3. Limitations

- **Standardisation to 1 µm/px** erases native resolution differences, bounding what any resolution-exploiting method can show.
- **Sampling weights are a benchmark hyperparameter** affecting every model trained through the interface.
- **Cohort and technology confounding** persists: 35 cohorts from partner hospitals carry site structure, so clinical tasks need site-stratified reporting.
- **Only two spatial-proteomics foundation models** were available to compare, so the FM-versus-specialist conclusion rests on a small sample of FMs.
- **Panel heterogeneity** means cross-cohort tasks confound transfer across tissue, technology and panel, which should ideally be separated.
- **A benchmark can ossify a field** by making its tasks the only ones pursued, which argues for also generating data with new phenomena.

---

## Understanding questions

**Q1.** Why does a benchmark need data, io and bench rather than just bench?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because three distinct obstacles stand between a young field and a like-for-like comparison, and a benchmark alone addresses only one. The first is data incompatibility: spatial proteomics spans five technologies with different resolutions, file formats, panels and metadata conventions, so without a common format every comparison re-implements loading and preprocessing, and the differences between implementations become differences in reported results, which is precisely what makes published numbers incomparable. Standardising the data into a single resampled format with harmonised segmentations and structured clinical metadata removes that source of variation. The second is that loading is itself a bottleneck, because multiplex images are enormous, panels are ragged across cohorts, and cohort sizes are wildly unbalanced, so a benchmark that cannot practically be run is not a benchmark; the interface library supplies tiling, lazy multimodal loading and weighted cross-cohort sampling, the last being necessary because uniform sampling would let the largest cohorts dominate any trained model. The third is that evaluation has been author-controlled, with each method assessed by its own developers on data they chose, so the benchmark proper supplies tasks, splits and, crucially, task-specific baselines rather than only comparisons among foundation models. The three are necessary together: standardised data without an interface is unusable at scale, an interface without standardised data cannot harmonise anything, and a benchmark on top of neither would simply reproduce the incomparability it was meant to fix.

**Key points:** three obstacles, data incompatibility across five technologies and formats, loading at scale with ragged panels and unbalanced cohorts, and author-controlled evaluation; incompatible preprocessing turns implementation differences into result differences; weighted sampling is needed or large cohorts dominate; the benchmark supplies task-specific baselines not just FM-to-FM comparison; the three are mutually necessary.

</details>

**Q2.** Why is resampling everything to 1 µm/px a scientific decision?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because it makes technologies comparable at the price of destroying real differences between them. Platforms differ in native pixel size, and that difference is not merely technical: a method whose advantage lies in exploiting finer resolution, for instance resolving subcellular localisation or distinguishing closely packed nuclei, cannot demonstrate that advantage once everything has been resampled to a common scale, and a method that performs poorly at native high resolution may look better after downsampling removes the detail it mishandled. The benchmark therefore embeds an assumption about what resolution matters, and every result on it is bounded by that assumption. This is not an argument against standardisation, which is necessary for any comparison at all, but an argument for stating explicitly what was normalised away, since a benchmark's preprocessing decisions bound what any result on it can mean. The same logic applies to the other standardisation choices, including intensity harmonisation, which makes cohorts comparable while removing genuine dynamic-range differences between technologies, and the sampling weights, which are a benchmark hyperparameter affecting every model trained through the interface rather than a property of any method. The constructive response is to report results both at the standardised resolution and, where feasible, at native resolution for the subset of methods that can consume it, so that readers can see how much of a ranking is attributable to the harmonisation. More generally, the question to ask of any benchmark is what it made uniform, because that is simultaneously what made the comparison possible and what the comparison cannot see.

**Key points:** comparability is bought by destroying genuine resolution differences; resolution-exploiting methods cannot show their advantage and poorly-performing ones may be flattered; the benchmark embeds an assumption that bounds every result on it; not an argument against standardisation but for stating what was normalised away; the same applies to intensity harmonisation and to sampling weights as benchmark hyperparameters; report at native resolution where feasible; the general question of what a benchmark made uniform.

</details>

**Q3.** Why are linear-probe and cross-cohort phenotyping not redundant?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because they ask different questions and a model can excel at one while losing the other, which is exactly what the results show. A linear probe freezes the model and fits a simple linear classifier on its features, so whatever the probe achieves must already be present in the representation; it therefore measures representation quality and is the right protocol for a claim about what a model has learned. Cross-cohort annotation asks the model to annotate cells in a cohort unlike those it was trained on, so it measures transfer, which is the practically relevant question since a user's data will differ from the training cohorts in panel, technology, tissue and institution. The foundation model scores highest on linear-probe phenotyping in every cohort, which is a strong statement about its representation, yet ranks first on only four of eight cohorts for cross-cohort annotation, with dedicated annotation tools winning several others. Reporting only the probe would therefore have told a flattering and much less useful story. The interpretation is that a learned representation can contain the information needed while lacking the robustness to apply it under distribution shift, whereas tools encoding explicit marker-to-cell-type knowledge carry a prior that transfers by construction because it does not depend on the training distribution at all. The lesson generalises beyond this modality: any claim about a foundation model should specify which protocol produced it, and a paper reporting only frozen-probe results on in-distribution data has not addressed the question most users care about.

**Key points:** the probe measures whether information is present in the representation, since a linear classifier can add nothing; cross-cohort annotation measures transfer under distribution shift, which is the practical case; the model tops the probe in every cohort but leads only four of eight cross-cohort, with specialists winning several; probe-only reporting would flatter; the interpretation that information can be present without transferable robustness while hand-encoded priors transfer by construction; the general lesson to specify protocol.

</details>

**Q4.** State the pattern in the results and explain it.

<details>
<summary>Show answer & key points</summary>

**Answer.** Foundation models win where a general learned representation is the useful thing, and specialists win where domain knowledge can be encoded directly. The foundation model tops linear-probe phenotyping in every cohort and leads segmentation on six of eight, both tasks where having good general features is what matters, and it beats or matches the other foundation model on tissue-level prediction. Specialist annotation tools win several cross-cohort annotation cohorts, and the reason is interpretable: those tools use explicit marker-to-cell-type knowledge, which is hand-supplied by domain experts rather than learned from data, so it does not depend on the training distribution and transfers to a new cohort by construction, whereas a learned representation must generalise across panel, technology and tissue simultaneously. The competition is therefore not model against model but learned representation against encoded knowledge, and which wins depends on whether the relevant knowledge exists in usable explicit form. That framing predicts where each should win in future: tasks with well-curated prior knowledge and strong distribution shift favour the specialist, while tasks lacking such knowledge, or requiring features no one has catalogued, favour the foundation model. It also suggests the obvious synthesis, which is to combine a learned representation with explicit priors rather than treating them as alternatives, since the two failure modes are different. For a user the practical consequence is to choose per task rather than adopting one tool for an entire pipeline, and to read benchmarks per task and per cohort rather than as a league table.

**Key points:** FMs win where general representations help, named as linear-probe phenotyping and segmentation with the cohort counts; specialists win cross-cohort annotation because hand-encoded marker-to-cell-type knowledge is distribution-independent and transfers by construction; the real axis is learned representation versus encoded knowledge, with the deciding factor being whether usable explicit knowledge exists; the prediction of where each wins and the synthesis of combining them; choose per task and read per cohort.

</details>

**Q5.** Interpret the near-zero H&E-to-multiplex correlations.

<details>
<summary>Show answer & key points</summary>

**Answer.** It is the most scientifically interesting result in the benchmark, because it bears on the entire histology-to-molecular programme rather than only on the methods tested. Those methods attempt to predict protein marker abundance from a histology image, and the benchmark finds near-zero correlations for most markers, which if taken at face value means morphology does not determine most protein abundances to any useful degree. Three readings compete and must be distinguished rather than assumed. The first is that protein abundance is genuinely less morphologically determined than transcript abundance, which is plausible because protein levels depend on translation and degradation and because many markers are expressed at levels invisible to morphology. The second is that these particular models are weak, which would make the result a statement about implementations rather than about the modality. The third is that the evaluation is simply harsher than those used in the histology-to-expression literature, where results are frequently reported on favourable marker subsets or aggregated in ways that hide per-marker failure. Distinguishing them requires per-marker reporting together with a measured ceiling, such as the agreement between replicate stains of the same marker, so that performance can be expressed as a fraction of what is achievable. The constructive conclusion, whichever reading holds, is that the histology-to-molecular field should report per-marker or per-gene performance against a ceiling rather than averages, since an average over many targets conceals that a handful are predicted well and the rest not at all, which is the pattern this benchmark exposes.

**Key points:** it bears on the whole histology-to-molecular programme, not just these methods; the face-value reading that morphology does not determine most protein abundances; three competing explanations, genuinely weaker determination given translation and degradation, weak implementations, or harsher evaluation than the histology literature's favourable subsets; distinguishing requires per-marker reporting against a replicate-stain ceiling; the field should report per-target performance against ceilings rather than averages.

</details>

**Q6.** How does spora compare with the other benchmark papers on the site?

<details>
<summary>Show answer & key points</summary>

**Answer.** It is the same corrective exercise in a new modality, with one important difference. The shared pattern across perturbation prediction, multi-omics survival and single-cell foundation models is that a subfield reported steady improvement, a benchmark then equalised conditions and added the trivial or task-specific baselines individual papers had omitted, and the reported advantages shrank or reversed; in each case the deeper finding was that the trivial baseline captured the dominant axis of variation that the labels tracked. spora performs the same function for spatial proteomics, supplying standardised data, a common interface, shared tasks and task-specific baselines rather than foundation-model-only comparisons. The difference is that its headline finding is less negative: foundation models generally do outperform classical baselines, though performance is far from saturated and specialists win several specific tasks. That is a more favourable result than the perturbation or survival benchmarks produced, and it is worth asking why. One plausible reason is that spatial proteomics tasks such as segmentation and phenotyping genuinely require learned visual features that no simple baseline supplies, whereas perturbation prediction's dominant signal was a shared mean response that a trivial predictor captures. Another is that the field is young enough that its benchmarks have not yet been over-fitted by years of method development against them. The shared recommendation is identical regardless: report task-specific baselines on every task, report per task and per cohort rather than pooled, and treat preprocessing and sampling decisions as benchmark hyperparameters to be disclosed.

**Key points:** the same corrective pattern as perturbation, survival and scFM benchmarks, equalising conditions and adding omitted baselines; in those cases trivial baselines captured the dominant labelled variation; spora's finding is less negative, with FMs generally ahead but unsaturated and specialists winning some tasks; plausible reasons, genuine need for learned visual features and a young field not yet over-fitted; identical recommendations on baselines, per-task reporting and disclosed preprocessing.

</details>

**Q7.** Only two spatial-proteomics foundation models were compared. What does that bound?

<details>
<summary>Show answer & key points</summary>

**Answer.** It bounds the generality of the foundation-model-versus-specialist conclusion, which rests on a sample of two. The finding that foundation models generally outperform classical baselines is really a finding about these two models, and since they may share architectural choices, training data or design philosophy, their agreement is not independent evidence about the class. If both were trained on overlapping public cohorts, for instance, then both would share whatever biases that data carries, and a third model trained differently might behave quite differently. The conclusion that specialists win cross-cohort annotation is better supported, since it holds against the stronger of the two and the mechanism is interpretable, but even there one cannot say whether a better-designed foundation model would close the gap. The practical reading is that the benchmark establishes a comparison framework and a current snapshot rather than a durable conclusion about model classes, and its value lies in being re-runnable as new models appear, which is precisely why the data and interface components matter as much as the results. The limitation also argues for reporting enough detail that future models can be compared fairly, including the exact splits, the sampling weights and the preprocessing, since a benchmark whose conditions cannot be reproduced produces a one-time result rather than a standard. Finally it is worth noting that a small field has few models by definition, so this is a limitation of timing rather than of design, and the appropriate response is to treat the current numbers as provisional.

**Key points:** the FM-versus-baseline conclusion rests on a sample of two whose agreement may not be independent if they share data or design; shared training cohorts would mean shared biases; the specialist-wins finding is better supported by an interpretable mechanism but still cannot rule out a better FM; the benchmark provides a framework and snapshot rather than a durable conclusion, which is why data and interface matter; reproducible splits, weights and preprocessing are needed for it to become a standard; a timing limitation, so treat numbers as provisional.

</details>

**Q8.** Cross-cohort tasks confound several kinds of shift. Why does that matter?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because a single cross-cohort number conflates at least four distinct distribution shifts, so a model's failure cannot be attributed to any of them and no actionable conclusion follows. Moving to a new cohort typically changes the marker panel, so the model faces a different input vocabulary; the technology, so noise characteristics, dynamic range and artefacts differ; the tissue, so the biology and cell-type composition differ; and the institution, so staining protocol, imaging settings and patient population differ. These are not variations on one theme but separate problems with separate remedies: panel shift is addressed by open-vocabulary marker representation, technology shift by intensity harmonisation or technology-aware training, tissue shift by broader pretraining, and institutional shift by batch correction or site-stratified training. A benchmark that varies all four at once tells a developer that transfer is hard without indicating which to fix. The constructive design is a factorial evaluation in which each shift is varied separately where the data allows, for instance the same tissue and panel across two technologies, or the same technology and tissue across two panels, so that each contribution can be isolated. The dataset's composition, spanning five technologies, fourteen tissue origins and thirty-five cohorts, is rich enough that many such comparisons are constructible, which is an argument for the resource even where the current benchmark does not report them. Reporting the factorial breakdown would convert a statement that transfer is hard into a map of which shifts are solved and which are not.

**Key points:** a cross-cohort number conflates panel, technology, tissue and institutional shift; these have separate remedies, open-vocabulary markers, harmonisation, broader pretraining, and batch or site-stratified handling; varying all at once shows transfer is hard without indicating what to fix; the constructive design is factorial, holding all but one shift constant; the dataset's five technologies, fourteen tissues and thirty-five cohorts make such comparisons constructible; the breakdown converts a difficulty statement into a map.

</details>

**Q9.** What should the field do with this resource?

<details>
<summary>Show answer & key points</summary>

**Answer.** Four things. Adopt it as the default evaluation, so that new methods report on shared data, splits and tasks with the provided task-specific baselines, which removes the author-controlled evaluation that made prior numbers incomparable; the value of a standard comes from adoption rather than from existence. Extend the evaluation design where the current version is coarse, in particular by factorising cross-cohort shift into panel, technology, tissue and institutional components, by reporting per marker rather than averaged for virtual staining with a replicate-stain ceiling, and by stratifying clinical tasks by site with both random-split and held-out-site numbers given the cohort structure. Treat the preprocessing and sampling decisions as reportable hyperparameters, including the resampling resolution, intensity harmonisation and cross-cohort weights, since those bound every result and a future reader needs to know what was normalised away. And generate new data to cover the phenomena the current tasks cannot discriminate, since a benchmark can ossify a field by making its tasks the only ones pursued, and the near-zero result on predicting proteins from histology is itself a pointer to a question the field has not yet posed properly, namely which protein markers are morphologically determined and why. A fifth, cultural recommendation follows from the other benchmark papers on the site: a reported improvement that is not accompanied by task-specific baselines on shared data should be treated as uninformative by default, which shifts the burden onto the claimant and is what made the corrective benchmarks in other subfields effective.

**Key points:** adopt as the default evaluation, since a standard's value is adoption and it removes author-controlled comparison; extend the design by factorising cross-cohort shift, per-marker virtual staining against a replicate ceiling, and site-stratified clinical tasks with dual reporting; disclose preprocessing and sampling as hyperparameters that bound results; generate new data to avoid ossification, with the histology-to-protein result as a pointer to an unposed question; the cultural shift of treating baseline-free claims as uninformative.

</details>

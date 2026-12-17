# VirTues: A Foundation Model for Spatial Proteomics Across Scales

**Paper:** "The Virtual Tissues foundation model resolves spatial proteomics across scales" (VirTues), Wenckstern et al., *Nature* (2026). Check the paper for exact architecture and cohort details before quoting figures.
**Lecture link:** Spatial proteomics — a modality the rest of the site does not cover. Compare [Laminar](papers/laminar.md), [spaGFM](papers/spagfm.md), [NexuST](papers/nexust.md), [STORM](papers/storm.md) (spatial *transcriptomics*), and [HistoPrism](papers/histoprism.md), [mSTAR](papers/mstar.md) (pathology). Benchmarked against task-specific tools in [spora](papers/spora.md).
**Keywords:** spatial proteomics, multiplexed imaging, IMC, CODEX, MIBI, heterogeneous marker panels, marker reconstruction, virtual staining, cell segmentation, cell typing, niche annotation, patient stratification, cross-scale representation, panel generalisation

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Input** | **Multiplexed protein images** — a tissue section stained for tens of protein markers simultaneously, each a separate image channel |
> | **Key difficulty handled** | **Heterogeneous panels**: different studies measure different, partly non-overlapping marker sets, so the input has no fixed channel vocabulary |
> | **Representation** | Captures tissue organisation **across scales** — cell, niche and tissue — in one model |
> | **Outputs / tasks** | **Marker reconstruction**, **cell segmentation**, **cell typing**, **niche annotation**, **spatial biomarker discovery**, **patient stratification** |
> | **Distinctive capability** | **Virtual staining**: predicting markers that were **never measured** in that sample |
> | **Independent evaluation** | In [spora](papers/spora.md): best linear-probe phenotyping in **every cohort**; led segmentation on **6 of 8** cohorts; first on **4 of 8** cross-cohort annotation cohorts, with task-specific tools (astir, MAPS) winning several others |

> **TL;DR.** Spatial transcriptomics measures many genes; **spatial proteomics measures the molecules that actually do the work** — proteins, including their localisation and activation state — but only tens at a time, and **which** tens differs between studies. That panel heterogeneity is the field's structural obstacle: a model with a fixed input layer cannot consume two studies with different markers. VirTues treats markers as **described entities rather than fixed channels**, which makes panels interchangeable, and in doing so unlocks the capability that follows directly: **a marker the model understands can be predicted even where it was never stained.**

> **🧭 HOW TO USE THIS.** The page for **panel heterogeneity** and for the **open-vocabulary** pattern applied to a third domain. Be ready to (i) say why proteins and transcripts are different evidence, (ii) explain why heterogeneous panels break a fixed-channel model and how open vocabulary fixes it, (iii) explain why virtual staining follows from that choice rather than being a separate feature, and (iv) read its benchmark results honestly, including where task-specific tools win.

---

## 0. The modality, in plain terms

🧮 **What multiplexed protein imaging measures.** A tissue section is stained with antibodies against tens of proteins at once — by metal tags read with a mass spectrometer (IMC, MIBI) or by cyclic fluorescence (CODEX, Orion) — producing an image **per marker**, all in register on the same cells.

🧮 **Why this is different evidence from transcriptomics, and the distinction is worth stating precisely.**

| | Spatial transcriptomics | Spatial proteomics |
|---|---|---|
| **What is measured** | mRNA abundance | **Protein** abundance |
| **Breadth** | Hundreds to transcriptome-wide | **Tens** of markers |
| **Relation to function** | mRNA is an **intermediate** — it must be translated, and mRNA and protein correlate only moderately | Proteins **are** the effectors |
| **State information** | Transcript level only | **Localisation** (nuclear vs membrane) and, with phospho-antibodies, **activation state** |
| **Panel** | Fixed by platform, broadly shared | **Chosen per study** — the problem below |

⚖️ **So proteomics is closer to function but far narrower, and crucially the narrowness is a *choice*.** Each group picks markers for its own question — an immunology panel and a tumour-stroma panel may share almost nothing. **That is what makes a foundation model hard here in a way it is not for transcriptomics**, where every study measures from roughly the same gene universe.

---

## 1. The panel problem and the open-vocabulary answer

🧮 **Why heterogeneous panels break a conventional model.** A standard image model has a fixed number of input channels, learned in the first layer. Channel 3 means whatever channel 3 meant in training. Give it a study whose channel 3 is a different protein and the weights are meaningless. Three bad options follow:

| Workaround | Why it fails |
|---|---|
| Train one model per panel | No transfer; each study starts from scratch |
| Restrict to the **intersection** of panels | The intersection across many studies is nearly empty |
| Use the **union** with missing channels zeroed | Missingness is panel-determined, so the model can identify the study from its missingness pattern — a batch effect by another name |

🧮 **The answer: make a marker a *described entity* rather than a position.** If each channel is accompanied by a representation of **which protein it is**, then the model learns a function of (image channel, marker identity) rather than of channel position, and panels become interchangeable: a new panel is a new set of marker descriptors, not a new architecture.

⚖️ **This is the same structural move seen three times already on this site**, and recognising it is worth more than any single paper:

| Model | Fixed thing replaced | By |
|---|---|---|
| [DeepSpot-M](papers/deepspot-m.md) | One output row per gene | **Gene as a query embedding** |
| [AlphaGenome 2](papers/alphagenome2.md) | One output head per cellular context | **Condition as a joint input** |
| [C.Origami](papers/corigami.md) | One output head per cell type | **Cell type as measured tracks** |
| **VirTues** | One input channel per marker | **Marker as a described entity** |

**The general principle: whenever a model enumerates something in its architecture, it cannot handle an instance outside the enumeration; representing that thing by features instead converts an impossibility into a generalisation problem.**

🧮 **And virtual staining is not a separate feature — it is the direct consequence.** Once the model maps (tissue context, marker identity) → signal, you can **ask about a marker that was never stained**, because nothing in the machinery requires that marker to have been present. **This is exactly why open-vocabulary design pays**: the capability was not engineered, it fell out.

⚖️ **What makes virtual staining plausible, and where it must fail.** It is plausible because markers are **correlated** — protein abundances covary through cell identity and state, so measured markers constrain unmeasured ones. It must fail where a marker carries information **not predictable from the panel**: a rare state no measured marker tracks, or a therapeutic target whose expression is the question precisely because it is not implied by anything else. **So a predicted marker is an interpolation from the measured ones, and its value is highest where it is least needed** — the same structural warning as imputation in [EpiMap](papers/epimap.md).

---

## 2. Across scales

🧮 **Three scales, one model.** Cell (segmentation, typing), niche (local multicellular organisation), tissue/patient (biomarker discovery, stratification). Spanning them matters because spatial proteomics analysis is a **pipeline where early errors propagate**: segmentation determines cells, cells determine phenotypes, phenotypes determine niches, niches determine patient-level features. **A model that performs every step shares a representation across them rather than passing lossy outputs down a chain**, which is the strongest argument for the end-to-end framing.

⚖️ **And the counter-argument.** A single model doing everything is harder to diagnose when one stage fails, and a specialised tool can beat it at any one step — which [spora](papers/spora.md) finds: **VirTues leads segmentation on 6 of 8 cohorts and linear-probe phenotyping in every cohort, but on cross-cohort cell annotation it is first on only 4 of 8, with astir and MAPS winning several others.** The honest reading is that the foundation model is strong and general but not uniformly superior, and that for a single well-defined task a dedicated method remains competitive.

---

## 3. Limitations

- **Virtual staining is interpolation**, strongest for markers correlated with measured ones and weakest for the independent ones that would be most valuable.
- **Panel generalisation needs panel-level held-out evaluation**, not held-out images from seen panels.
- **Antibody-based measurement has its own artefacts** — specificity, batch, epitope masking by fixation — that no model corrects, and which differ between cohorts.
- **Segmentation is still a stage, not a solved problem** (see [SPInfer](papers/spinfer.md) and [the segmentation challenge](papers/cell-segmentation.md)).
- **Task-specific tools win some tasks**, so "foundation model" does not mean "use it for everything".
- **Site and cohort confounding** applies as in pathology: multiplexed imaging has strong batch structure, so clinical claims need site-stratified and external validation ([HistoPrism](papers/histoprism.md)).

---

## Understanding questions

**Q1.** How is spatial proteomics different evidence from spatial transcriptomics?

<details>
<summary>Show answer & key points</summary>

**Answer.** It measures proteins rather than messenger RNA, which matters because proteins are the effectors while mRNA is an intermediate that must still be translated, and mRNA and protein abundance correlate only moderately, so a transcript measurement is a proxy for the quantity of interest rather than the quantity itself. Protein imaging also carries information transcripts cannot: subcellular localisation, since a transcription factor in the nucleus is doing something different from the same protein in the cytoplasm, and with phospho-specific antibodies the activation state of signalling proteins, which is a post-translational property invisible to any transcript measurement. The cost is breadth. Spatial transcriptomics measures hundreds of genes or the whole transcriptome, whereas multiplexed protein imaging measures tens of markers, because each requires a validated antibody and a distinguishable tag, whether a metal tag read by mass spectrometry or a fluorophore in a cyclic staining protocol. The deeper consequence is that the narrowness is a choice rather than a platform property: each study selects markers for its own question, so an immunology panel and a tumour-stroma panel may share almost no markers. That is what makes a foundation model structurally hard in this modality in a way it is not for transcriptomics, where every study measures from roughly the same gene universe and a shared feature space exists by default. The two modalities are therefore complementary rather than competing, with transcriptomics supplying breadth and proteomics supplying functional proximity and state.

**Key points:** proteins are effectors while mRNA is an intermediate, correlating only moderately, so transcripts are a proxy; protein imaging adds subcellular localisation and, via phospho-antibodies, activation state, both invisible to transcripts; breadth is tens of markers versus hundreds or transcriptome-wide, limited by antibodies and tags; the narrowness is a per-study choice, so panels differ, which is the structural obstacle absent in transcriptomics; the two are complementary, breadth versus functional proximity.

</details>

**Q2.** Why do heterogeneous panels break a conventional model, and what fixes it?

<details>
<summary>Show answer & key points</summary>

**Answer.** A conventional image model has a fixed number of input channels whose weights are learned in the first layer, so the meaning of a channel is its position: channel three means whatever channel three meant during training. Present a study whose third channel is a different protein and those weights are meaningless, because nothing tells the model that the content has changed. The three obvious workarounds all fail. Training one model per panel gives no transfer at all, so every study starts from scratch, which defeats the purpose of a foundation model. Restricting to the intersection of panels fails because across many studies the shared marker set is nearly empty. Using the union with unmeasured channels zeroed fails because missingness is determined by which panel was used, so the model can identify the study from its missingness pattern and exploit that as a shortcut, which is a batch effect in another form. The fix is to stop treating a marker as a position and start treating it as a described entity, so each channel is accompanied by a representation of which protein it contains. The model then learns a function of the image channel together with the marker's identity rather than of channel position, and panels become interchangeable: a new panel is simply a new set of marker descriptors rather than a new architecture. The immediate consequence is that an unseen marker can be handled by the same mechanism as a seen one, provided its descriptor is informative, which converts an architectural impossibility into an empirical generalisation question.

**Key points:** fixed channels encode meaning by position, so a different panel makes learned weights meaningless; per-panel models give no transfer; intersections across many studies are nearly empty; union-with-zeros makes missingness panel-identifying, a disguised batch effect; the fix is marker-as-described-entity, making the model a function of channel plus identity; panels become interchangeable and unseen markers become a generalisation question.

</details>

**Q3.** Why is virtual staining a consequence rather than a feature?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because once the model is a function of tissue context together with marker identity, nothing in its machinery requires that marker to have been present in the sample. Asking for a marker that was never stained is the same operation as asking for one that was, differing only in whether a measurement exists to compare against, so the capability falls out of the representational choice rather than being engineered separately. This is the clearest illustration of why open-vocabulary design pays: the designers solved the panel-heterogeneity problem, and virtual staining arrived as a by-product. The same pattern appears elsewhere, where making a gene a query embedding rather than an output row yields prediction of genes never seen in training, and where supplying a cellular condition as a joint input rather than an output index yields prediction in unseen conditions. What makes virtual staining plausible biologically is that protein abundances are correlated, covarying through cell identity and activation state, so the measured markers constrain the unmeasured ones. What makes it fail is the converse: a marker carrying information not predictable from the panel cannot be recovered, which includes a rare cell state that no measured marker tracks and, importantly, a therapeutic target whose expression is the question precisely because it is not implied by anything else. The structural warning is therefore the same as for imputation in epigenomic compendia: a predicted value is an interpolation from what was measured, so it is most reliable where it adds least and least reliable where it would be most valuable, and any claim resting on a virtually stained marker should be checked against a real stain in at least a subset.

**Key points:** the model is a function of context and marker identity, so an unmeasured marker is the same operation as a measured one; the capability follows from the representation rather than being engineered; parallels gene-as-query and condition-as-input; plausible because markers covary through identity and state; fails for markers carrying independent information, including rare states and therapeutic targets whose expression is the question; the imputation warning that it is weakest where most valuable.

</details>

**Q4.** What is the argument for spanning cell, niche and tissue scales in one model?

<details>
<summary>Show answer & key points</summary>

**Answer.** That spatial proteomics analysis is a pipeline in which early errors propagate, so sharing a representation across stages is better than passing lossy outputs down a chain. Segmentation determines which pixels belong to which cell; the cells determine the phenotypes assigned; the phenotypes determine the composition of niches; and niche features determine patient-level stratification. An error at the first stage therefore contaminates every subsequent one, and conventional pipelines compound this because each stage consumes only the previous stage's output, discarding the information that produced it: a cell typed from a badly segmented mask cannot be rescued by any downstream method because the underlying pixels are no longer available. A model spanning the scales retains access to the underlying representation at every level, so a niche-level inference is not limited to what survived the cell-typing step. The counter-argument is equally concrete. A single model doing everything is harder to diagnose when one stage fails, since there is no intermediate output to inspect. Specialised tools can beat it at any one task, which independent benchmarking finds: it leads segmentation on six of eight cohorts and tops linear-probe phenotyping in every cohort, but on cross-cohort cell annotation it is first on only four of eight, with dedicated annotation tools winning several others. And a shared representation can propagate a systematic bias to every scale at once, where a modular pipeline would localise it. The honest conclusion is that the end-to-end model is strong and general but not uniformly superior, so for a single well-defined task a dedicated method remains a reasonable choice.

**Key points:** the analysis is a pipeline where segmentation determines cells, cells determine phenotypes, phenotypes determine niches and niches determine patient features, so errors propagate; conventional pipelines discard the information behind each stage, making downstream rescue impossible; a shared representation retains access at every level; counter-arguments of harder diagnosis, specialist tools winning specific tasks with the cohort counts, and bias propagating to all scales; the conclusion that it is general but not uniformly superior.

</details>

**Q5.** Name the open-vocabulary pattern and its instances across the site.

<details>
<summary>Show answer & key points</summary>

**Answer.** The pattern is that whenever a model enumerates something in its architecture, it cannot handle an instance outside the enumeration, and representing that thing by features instead converts a structural impossibility into an empirical generalisation problem. Four instances recur. A histology-to-expression model conventionally has one output row per gene, learned during training, so a gene absent from training has no row and cannot be predicted at all; making the gene a query embedding generated through a hypernetwork lets any gene with an embedding be predicted. A sequence-to-expression model conventionally has one output head per cellular context, so an unseen context cannot be addressed; supplying the condition as a joint input at every layer makes a new context a new input vector. A contact-map predictor conventionally has one output head per cell type, which is why sequence-only models cannot generalise across cell types; supplying measured cell-type-specific tracks as input makes a new cell type a new input vector. And a spatial proteomics model conventionally has one input channel per marker, so a different panel is unusable; describing the marker makes panels interchangeable. In every case the gain is generalisation to instances outside training and the cost is that performance now depends on whether the feature representation is informative, which is testable rather than structural. The useful diagnostic question for any new model is therefore to ask what it enumerates, since that immediately identifies what it cannot do, and the useful design question is whether that enumeration can be replaced by a description.

**Key points:** states the general principle that enumeration in architecture forbids instances outside it, while feature-based representation converts impossibility into generalisation; gives the four instances, gene-as-query, condition-as-input, cell-type-as-tracks, marker-as-description, with what each replaced; the shared cost that performance now depends on representation informativeness, which is testable; the diagnostic question of asking what a model enumerates.

</details>

**Q6.** How should panel generalisation be evaluated?

<details>
<summary>Show answer & key points</summary>

**Answer.** By holding out entire panels rather than images from panels already seen, because the practically relevant question is whether the model works on a user's panel, which will generally not match any pretraining panel exactly. Held-out images from a seen panel test only whether the model generalises across tissue, not across marker vocabulary, so a high score there says nothing about the claim that panels are interchangeable. The informative report is performance as a function of overlap between the test panel and the pretraining panels, which produces a curve rather than a number and tells a prospective user what to expect for their particular degree of overlap; the extreme point, a panel sharing no markers with pretraining, is the strongest test of the open-vocabulary claim and should be reported even if performance is poor there. Two further stratifications matter. Performance should be reported per marker and related to how often that marker appeared in pretraining, since the mechanism predicts that a rarely seen marker is handled worse, and a flat curve would suggest the marker descriptors rather than the training frequency are doing the work. And virtual staining should be evaluated against real stains for the same markers in held-out samples, reported per marker and related to how well that marker correlates with the measured panel, since the prediction is that independent markers are predicted worst and confirming that pattern would validate the mechanism while a uniform performance would suggest something else is happening. Technology should also be held out, since metal-tag and fluorescence platforms differ in noise and dynamic range.

**Key points:** hold out whole panels, not images from seen panels, since the practical case is an unmatched user panel; report performance against panel overlap as a curve, with the zero-overlap extreme as the strongest test; stratify per marker against pretraining frequency, where a flat curve would be suspicious; evaluate virtual staining against real stains per marker, related to correlation with the measured panel, since independent markers should be worst; hold out technology given platform noise differences.

</details>

**Q7.** What artefacts does antibody-based measurement bring that no model corrects?

<details>
<summary>Show answer & key points</summary>

**Answer.** Several, and they differ between cohorts, which makes them a confounder rather than noise. Antibody specificity varies, so a channel nominally reporting one protein may partly report cross-reactive binding to others, and the degree depends on the clone used, which differs between studies even for the same nominal marker. Epitope accessibility depends on fixation and antigen retrieval, so the same protein at the same abundance can yield different signal under different protocols, and fixation conditions vary between institutions and over time. Signal intensity is not calibrated across panels or runs, since tag brightness, acquisition settings and detector sensitivity differ, so comparing absolute values across cohorts is unsound without normalisation whose assumptions the model inherits. Cyclic fluorescence protocols introduce photobleaching and registration error across rounds, while mass-based methods have their own channel crosstalk and ion-count characteristics. The consequence for a foundation model is that two cohorts measuring the same marker may not be measuring the same thing in the same units, so a model that treats a marker descriptor as sufficient to make panels comparable is assuming away a real source of variation. The practical requirements are to report performance per technology and per cohort rather than pooled, to check whether cohort identity can be predicted from the model's representation, which would reveal residual batch structure, and to validate any clinical claim across cohorts with site-stratified splits, since multiplexed imaging has at least as much batch structure as histopathology and the same confounding argument applies in full.

**Key points:** specificity varies by antibody clone, which differs between studies for the same nominal marker; epitope accessibility depends on fixation and retrieval, varying by institution; intensities are uncalibrated across panels and runs; cyclic fluorescence adds photobleaching and registration error while mass methods add crosstalk; so the same marker may not mean the same thing across cohorts, undermining descriptor-based comparability; report per technology and cohort, test whether cohort is predictable from the representation, and use site-stratified validation.

</details>

**Q8.** Task-specific tools beat it on some tasks. What follows?

<details>
<summary>Show answer & key points</summary>

**Answer.** That foundation model does not mean best at everything, and the correct use is task-dependent rather than wholesale. Independent benchmarking finds it best at linear-probe phenotyping in every cohort and leading segmentation on six of eight cohorts, which is a strong general result, but on cross-cohort cell annotation it is first on only four of eight, with dedicated annotation tools winning several others. The pattern is interpretable: tasks where a general representation helps, such as producing features that a simple classifier can use, favour the foundation model, whereas tasks where domain-specific structure can be encoded directly, such as annotation methods that use explicit marker-to-cell-type knowledge, favour the specialist, because that knowledge is hand-supplied rather than learned. The practical conclusions are that a user should pick per task rather than adopting one tool for a pipeline, that a benchmark reporting only aggregate rankings conceals exactly this structure and should be read per task and per cohort, and that the foundation model's real advantage may lie less in beating specialists than in covering tasks for which no specialist exists, such as virtual staining of unmeasured markers. There is also a methodological point worth making: a foundation model's generality means it can be applied where it has no particular competence, so the absence of a comparison does not imply strength, and users should be cautious about tasks where no specialist baseline was reported. The honest summary is a strong general-purpose representation with uneven task-level dominance and a distinctive capability no specialist offers.

**Key points:** foundation model does not imply uniform superiority, with the specific cohort counts for phenotyping, segmentation and cross-cohort annotation; the interpretable pattern that general representations win feature-based tasks while specialists win where domain knowledge is hand-encoded; choose per task, and read benchmarks per task and cohort rather than as aggregates; its real advantage may be covering tasks with no specialist, such as virtual staining; absence of a comparison does not imply strength.

</details>

**Q9.** Design the study that would establish VirTues as a general spatial-proteomics representation.

<details>
<summary>Show answer & key points</summary>

**Answer.** It would test the three claims separately: panel interchangeability, cross-scale coherence, and virtual staining. For panel interchangeability, hold out entire panels and whole technologies, reporting performance against panel overlap as a curve with the zero-overlap case included, and stratify per marker against its pretraining frequency to check that the descriptor rather than memorisation is doing the work. For cross-scale coherence, test whether the shared representation actually prevents error propagation, by comparing the end-to-end model against a modular pipeline in which each stage uses the best specialist tool, with deliberately degraded segmentation introduced to both, since the claimed advantage is robustness to upstream error and that is only visible when upstream error is varied. For virtual staining, evaluate against real stains in held-out samples, per marker, related to each marker's correlation with the measured panel, with the prediction being that independent markers are predicted worst; a uniform result would indicate the mechanism is not what is claimed. Throughout, task-specific baselines must be reported for every task, since independent benchmarking already shows specialists winning several, and results must be shown per cohort and per technology rather than pooled. Clinical claims require site-stratified splits and external validation, given that multiplexed imaging carries batch structure at least as strong as histopathology. Finally I would test whether cohort identity is predictable from the representation, since a representation that encodes which study an image came from is carrying batch structure that will inflate any analysis in which cohort correlates with outcome.

**Key points:** separate the three claims, panel interchangeability, cross-scale coherence, virtual staining; held-out panels and technologies with an overlap curve including zero overlap, plus per-marker frequency stratification; compare end-to-end against a specialist modular pipeline under deliberately degraded segmentation, since robustness is only visible when upstream error varies; virtual staining per marker against panel correlation, with uniform results falsifying the mechanism; specialist baselines on every task, per-cohort and per-technology reporting; site-stratified and external validation plus a cohort-predictability check.

</details>

# NexuST: Hierarchical Gene-and-Cell Modelling for Spatial Transcriptomics

**Paper:** "NexuST: A Hierarchical Foundation Model for Spatial Transcriptomics", bioRxiv 2026.09.22.753590. Check the preprint for the exact interleaving schedule, benchmark list and baseline protocol before quoting figures.
**Lecture link:** Spatial transcriptomics. Compare [Laminar](papers/laminar.md), [spaGFM](papers/spagfm.md), [STORM](papers/storm.md), [Nicheformer](papers/nicheformer.md); for the baseline argument compare [BiPert](papers/bipert.md), [Systema](papers/systema.md) and [the scFM GRN benchmark](papers/scfm-grn-benchmark.md).
**Keywords:** hierarchical foundation model, gene-level modelling, cell-level modelling, interleaving, end-to-end pretraining, HumanST-46M, imaging-based platforms, expression-only baseline, PCA baseline, spatial context, honest reporting, multi-level representation

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Input** | Imaging-based spatial transcriptomics: per-cell expression **plus** spatial position |
> | **Architecture** | **Repeatedly interleaves** gene-level molecular modelling with cell-level spatial modelling, so the two **refine one another** during end-to-end pretraining |
> | **Pretraining corpus** | **HumanST-46M** — **45.7 million** human cells, **72** datasets, **11** organs, **three** imaging-based platforms |
> | **Output** | Representations at gene and cell level, transferable to spatial downstream tasks |
> | **The finding worth remembering** | The authors report that **cell-intrinsic expression remains informative even for spatial tasks**, demonstrated with an **expression-only PCA baseline** |

> **TL;DR.** Most spatial models treat the cell's expression profile as a fixed input and spend their capacity on the spatial arrangement of cells. NexuST's claim is that this is a **premature separation**: how you should summarise a cell's genes depends on where it is, and what its position means depends on what genes it expresses, so the two levels should be solved **together**, interleaved, rather than in sequence. What makes the paper worth reading beyond its architecture is its **honesty about baselines** — it reports that a plain expression-only PCA baseline remains strong on spatial tasks, which is a finding that cuts against its own field.

> **🧭 HOW TO USE THIS.** The page for **honest baselines in a hyped area**, and for **hierarchical joint modelling**. Be ready to (i) explain why gene-level and cell-level modelling are usually sequential and what interleaving changes, (ii) state what the expression-only PCA result implies for the whole spatial foundation-model literature, (iii) explain why cell type confounds spatial tasks, and (iv) design a task where context is demonstrably necessary.

---

## 0. The problem, in plain terms

🧮 **The two levels, and why they are usually handled separately.** Spatial data has structure at two levels at once:

| Level | What varies | How it is usually handled |
|---|---|---|
| **Gene level** (within a cell) | Which of the panel's genes are expressed, and how much | A fixed encoder or even raw normalised counts; produces one vector per cell |
| **Cell level** (across tissue) | Which cells sit near which | The model's actual focus — a graph, a transformer over neighbours, or a field |

**The standard pipeline is sequential**: summarise each cell into a vector, then model the arrangement of those vectors. This is convenient, because it lets a spatial model treat the cell summary as a solved problem and inherit an off-the-shelf encoder.

⚖️ **Why sequential might be wrong, and this is the paper's argument.** The cell summary is computed **before** anything about position is known, so it must be a *general-purpose* summary, good on average. But the features that distinguish a macrophage in a tumour core from one in normal tissue may be a handful of genes that a general-purpose summary compresses away as unimportant, precisely because they are unimportant *on average across all cells*. **A summary optimal in isolation need not retain what matters in context**, and once discarded at the gene level, no amount of spatial modelling downstream can recover it.

🧮 **The interleaving response.** Alternate: model genes, then model space, then re-model genes informed by space, then re-model space informed by the updated gene representation, and so on, all trained end to end. Each level conditions the other repeatedly, so the gene summary can retain context-relevant detail because it knows what context will be asked about.

⚖️ **And the honest counter-argument, which the paper's own baseline supplies.** If cell-intrinsic expression is already sufficient for most spatial tasks — which is what the expression-only PCA result says — then the interleaving may be solving a problem that contributes little to the benchmarks as currently constituted. **The architecture and the baseline finding pull in opposite directions, and holding both in mind is the point of this page.**

---

## 1. The expression-only PCA baseline

🧮 **What the baseline is.** Take each cell's expression, run principal-component analysis, discard all spatial information, and use the resulting components for the spatial task. No neighbours, no coordinates, no graph, no transformer — a method that predates all of this by decades.

🧮 **Why it does well, and the mechanism is specific and important.** **Cell type dominates both sides of the problem.** Cell type is the largest axis of variation in expression, so a cell's own profile largely determines its type. And tissue regions are largely *defined by which cell types are present* — a germinal centre is a region because of what is in it. So:

$$\text{expression} \longrightarrow \text{cell type} \longrightarrow \text{region label}$$

**the chain runs through cell type without ever needing position.** A "spatial" task whose labels are region identities is therefore substantially a cell-typing task wearing a spatial costume, and an expression-only method solves it.

⚖️ **What this does and does not establish.** It does **not** show spatial context is uninformative in biology — the clinical and mechanistic importance of a cell's micro-environment is not in doubt. It shows that **the benchmarks currently used do not require it**, which is a statement about evaluation, exactly as the mean-predictor finding in perturbation prediction and the clinical-variables-only finding in multi-omics survival were statements about evaluation. **The remedy is the same in all three cases: design tasks the trivial baseline cannot solve, and report the baseline alongside every result.**

🧮 **What such a task would look like.** The defining property is that the label must **not** be predictable from a cell's own profile:

| Task design | Why context is forced |
|---|---|
| **Same cell type, different micro-environment** | Profile is matched by construction, so any signal must come from surroundings |
| **Predict a neighbour's property** from a cell's own state | The answer is not in the cell at all |
| **Interface versus interior** of the same region, same cell type | Position within a region is invisible to expression alone |
| **Distance to a structure** (vessel, tumour margin) | A continuous geometric quantity no profile encodes |

---

## 2. The corpus

**HumanST-46M: 45.7 million human cells, 72 datasets, 11 organs, three imaging-based platforms.** Two properties matter.

🧮 **Imaging-based only, which means targeted panels.** Each platform measures a few hundred chosen genes, and panels differ between datasets, so the feature space is ragged. Whatever harmonisation is applied is an assumption whose consequences show up on a new panel — see [spaGFM](papers/spagfm.md) for the full version of this argument.

⚖️ **Eleven organs across 72 datasets is diversity of a particular shape.** It is broad in organ but, as with every such corpus, concentrated in whichever tissues are easiest to obtain and most studied. Since **diversity rather than volume has repeatedly been the better predictor of transfer**, the informative statistic is not 45.7 million cells but the effective number of distinct biological contexts, and a reader should ask how the cells are distributed across the 72 datasets — a corpus where three datasets supply half the cells is less diverse than the headline suggests.

---

## 3. How to read the benchmarks

| Reported comparison | What to demand |
|---|---|
| NexuST versus other spatial foundation models | The **expression-only PCA** number on the same task — the paper supplies this, which is to its credit |
| Gains from interleaving | An ablation with the **same architecture, same corpus, sequential** rather than interleaved — otherwise interleaving and everything else are confounded |
| Multi-organ performance | **Per-organ** results, since an average conceals failure on under-represented organs |
| Cross-platform | A **held-out platform**, not held-out cells from seen platforms |

⚖️ **The ablation that matters most is the sequential control**, because the paper's architectural thesis is specifically that interleaving helps. Without it, a gain over other models could come from the corpus, the scale, the training recipe or the panel harmonisation, none of which is the claim.

---

## Limitations

- **The expression-only baseline bounds what the spatial machinery demonstrably adds** on current benchmarks, by the paper's own reporting.
- **Imaging-based, panel-restricted corpus**, so the gene vocabulary is limited and new-panel behaviour depends on harmonisation choices.
- **Segmentation is presupposed**, since cells are the unit — compare [Laminar](papers/laminar.md), which avoids this.
- **Interleaving is costly**: alternating levels with end-to-end training is more expensive than a frozen encoder plus a spatial head, and the cost must be justified by the sequential ablation.
- **Corpus concentration** may make 45.7 million cells less diverse than it sounds.
- **Not peer reviewed** at the time of writing.

---

## Understanding questions

**Q1.** Why is gene-level then cell-level modelling usually sequential, and what might that lose?

<details>
<summary>Show answer & key points</summary>

**Answer.** It is sequential because it is convenient and modular: each cell is summarised into a vector by an encoder, and the spatial model then treats the arrangement of those vectors as its problem, which lets a spatial method inherit an off-the-shelf cell encoder and focus its capacity on space. The loss is subtle but real. The cell summary is computed before anything about position is known, so it must be a general-purpose summary, good on average across all cells, and a general-purpose summary compresses away features that are unimportant on average. But the features distinguishing the same cell type in two different micro-environments may be exactly such features, a handful of genes that matter only in context and are therefore discarded as unimportant when averaged over a whole atlas. Once discarded at the gene level, no amount of spatial modelling downstream can recover them, because the information is no longer in the representation being passed along. The interleaving response is to alternate, modelling genes, then space, then genes again informed by space, then space again informed by the updated gene representation, all trained end to end, so that the gene summary can retain context-relevant detail because it is being shaped by the spatial objective rather than fixed in advance. The honest counterweight, supplied by the paper's own expression-only baseline, is that if cell-intrinsic expression already suffices for most current spatial tasks then interleaving may be solving a problem the benchmarks do not pose, so the architectural argument and the baseline finding pull against one another.

**Key points:** sequential is modular and lets spatial models reuse off-the-shelf encoders; the summary is computed before position is known, so it must be general-purpose and discards on-average-unimportant features; those may be exactly the context-distinguishing features; once discarded, downstream spatial modelling cannot recover them; interleaving alternates levels end to end so the gene summary is shaped by the spatial objective; the baseline finding pulls against the architectural argument.

</details>

**Q2.** Why does an expression-only PCA baseline do well on spatial tasks?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because cell type dominates both sides of the problem, so a chain runs from expression to region label without ever passing through position. Cell type is the largest axis of variation in a cell's expression profile, so a cell's own expression largely determines its type, and tissue regions are largely defined by which cell types they contain, since a germinal centre or a tumour nest is a region precisely because of what is in it. Predicting a region label from a cell's expression is therefore substantially a cell-typing task wearing a spatial costume, and a method that performs principal-component analysis on expression and discards all spatial information solves it, despite predating the entire spatial modelling literature. What this establishes needs care. It does not show that spatial context is biologically uninformative, since the importance of a cell's micro-environment is not in doubt clinically or mechanistically. It shows that the benchmarks currently used do not require spatial context to be solved, which is a statement about evaluation rather than about biology, and it is the same kind of statement as the finding that mean predictors match deep models in perturbation prediction and that clinical variables alone match multi-omics models in survival prediction. The remedy is also the same in all three cases: design tasks whose labels the trivial baseline cannot predict, and report the trivial baseline alongside every result so a reader can see how much of the score is attributable to the method's distinctive machinery.

**Key points:** cell type dominates expression variance and also defines regions, giving the expression-to-type-to-region chain that bypasses position; region-label tasks are therefore substantially cell typing; it does not show context is biologically uninformative, only that current benchmarks do not require it; it is an evaluation statement of the same kind as mean predictors in perturbation and clinical baselines in survival; the remedy is harder tasks plus reporting the baseline everywhere.

</details>

**Q3.** Design a spatial task that genuinely requires context.

<details>
<summary>Show answer & key points</summary>

**Answer.** The defining property is that the label must not be predictable from a cell's own expression profile, which can be enforced by construction in several ways. The cleanest is to match on cell type and vary environment: take cells of the same annotated type in deliberately different micro-environments, such as macrophages in a tumour core versus macrophages in adjacent normal tissue, and ask the model to distinguish them; because the profiles are matched by construction, any achievable signal must come from the surroundings, and an expression-only baseline should perform near chance by design. A second construction asks a cell to predict a property of its neighbours rather than of itself, so the answer is not present in the cell at all. A third distinguishes interface from interior positions within the same region for the same cell type, since position within a region is invisible to expression alone but is exactly what spatial organisation means. A fourth regresses a continuous geometric quantity such as distance to the nearest vessel or to a tumour margin, which no expression profile encodes directly. Each task should be accompanied by the expression-only baseline to confirm it is near chance, which verifies the construction worked, and by a smoothness baseline predicting the local majority, which catches the other trivial solution. Reporting performance as a function of how far away the determining information lies converts the result into a statement about effective context radius, which is more informative than a single number and is directly comparable between models with different architectures.

**Key points:** the label must be unpredictable from the cell's own profile; type-matched cells in different environments, verified by a near-chance expression-only baseline; predicting a neighbour's property; interface versus interior for the same type; continuous geometric quantities like distance to a vessel; include smoothness baselines; report against determining distance to give an effective context radius.

</details>

**Q4.** What ablation does the interleaving claim require?

<details>
<summary>Show answer & key points</summary>

**Answer.** A sequential control: the same architecture, the same corpus, the same training budget and the same harmonisation, differing only in that gene-level and cell-level modelling happen once in sequence rather than being interleaved and refined repeatedly. Without it, a gain over other published models is confounded with everything else that differs between this work and theirs, including corpus size and composition, panel harmonisation strategy, training recipe, and tuning effort, none of which is the architectural claim being made. The ablation should also vary the number of interleaving rounds, since the mechanism predicts that performance improves with additional rounds up to some saturation, and a flat curve would indicate that the interleaving is not operating as described even if the model performs well. Two further controls strengthen it. A frozen-encoder control, where a general-purpose cell encoder is fixed and only the spatial component is trained, establishes the cost side of the comparison, because interleaving with end-to-end training is substantially more expensive than a frozen encoder plus a spatial head and that cost must be justified. And the comparison should be run on tasks where context is demonstrably necessary, since on tasks solvable from expression alone the interleaving has nothing to contribute and the ablation would show no difference for reasons unrelated to whether the mechanism works. Reporting all of this converts an architectural claim into a tested one, which is the difference between a paper that proposes a mechanism and a paper that demonstrates it.

**Key points:** a sequential control identical in everything but interleaving; without it the gain is confounded with corpus, harmonisation, recipe and tuning; vary the number of rounds, since the mechanism predicts improvement to saturation and a flat curve falsifies it; a frozen-encoder control to establish the cost side; run on context-requiring tasks, since expression-solvable tasks cannot show a difference either way.

</details>

**Q5.** Is 45.7 million cells across 72 datasets diverse?

<details>
<summary>Show answer & key points</summary>

**Answer.** The headline number does not answer the question, and the relevant statistic is different. Diversity rather than volume has repeatedly been the better predictor of transfer in foundation-model work, so what matters is the effective number of distinct biological contexts rather than the number of cells, and a corpus in which a handful of datasets supply the bulk of the cells is far less diverse than its total suggests. The reader should therefore ask how cells are distributed across the seventy-two datasets and the eleven organs, since a long-tailed distribution is the norm and means the model is effectively trained on a few large studies with the rest as a garnish. Eleven organs is genuinely broad in kind, which is a real strength, but like every such corpus it will be concentrated in tissues that are easy to obtain and heavily studied, so rare and hard-to-access tissues, which are often the clinically interesting ones, will be thin. There is an additional axis specific to this modality: three imaging-based platforms with targeted panels means the gene vocabulary is restricted and platform-dependent, so diversity in organs does not imply diversity in measured genes, and a model may have seen eleven organs through a narrow and repeated molecular window. The useful evaluation is to hold out an entire organ and an entire platform and report performance on each, since within-corpus performance says nothing about either, and to report performance as a function of how much pretraining data came from a similar context, which turns an unanswerable question about diversity into a measurable curve.

**Key points:** volume is not diversity, and the effective number of distinct contexts is what predicts transfer; ask how cells distribute across datasets and organs, since long tails are the norm; eleven organs is broad in kind but concentrated in accessible, well-studied tissues; targeted panels mean organ diversity does not imply molecular diversity; the evaluation is held-out organ and held-out platform, plus performance against similarity of pretraining context.

</details>

**Q6.** How does this paper's self-reported weakness compare with other benchmark findings in the course?

<details>
<summary>Show answer & key points</summary>

**Answer.** It is the same finding in a new area, and recognising the pattern is more valuable than any individual instance. In perturbation prediction, harmonised evaluation showed that published deep models' advantages over trivial baselines largely disappear, and a deliberately minimal bilinear model matched much larger ones, which together located the problem in the benchmarks rather than in tuning. In multi-omics survival prediction, a systematic benchmark found statistical models beating deep learning and clinical variables alone often competitive with molecular models. In single-cell foundation models, independent benchmarks found large models matched by linear probes on highly variable genes, including for network inference. And here, a spatial foundation model reports that an expression-only principal-component baseline remains informative even on spatial tasks. The shared mechanism is that in each case the trivial baseline captures the dominant axis of variation, which the benchmark's labels largely track: cell type here, the shared stress response in perturbation, stage and grade in survival. The shared remedy is correspondingly uniform, namely that trivial baselines must be reported alongside every result, tasks must be designed so the trivial solution fails, and scores should be calibrated against what is achievable rather than reported as absolutes. What distinguishes this paper is that it reports the finding about itself, which is the behaviour the field should reward, since a group willing to publish the number that undercuts its own area is more likely to have been careful elsewhere.

**Key points:** names the parallel findings in perturbation prediction, survival and single-cell foundation models with their trivial baselines; the shared mechanism is that the trivial baseline captures the dominant variation axis the labels track, naming cell type, shared stress response and stage; the shared remedy of mandatory baselines, harder task design and calibrated scores; this paper is distinctive in self-reporting, which is the behaviour to reward.

</details>

**Q7.** NexuST uses cells; Laminar uses transcripts. Which commitment is right?

<details>
<summary>Show answer & key points</summary>

**Answer.** It depends on the question, and neither is right in general. The cell is the unit in which biology is discussed and in which nearly all downstream analysis is phrased, so a cell-native representation answers the questions people actually ask, can be annotated against existing cell-type references, and integrates with the entire single-cell ecosystem. Its cost is that cells are not measured but inferred by segmentation, which assigns imaged transcripts to boundaries guessed from nuclei plus an assumed cytoplasmic extent, and the resulting spillover between adjacent cells systematically makes neighbours look more similar than they are, which for a spatial model is especially damaging because it manufactures the local correlation the model is supposed to discover. The transcript is what is actually measured, so a transcript-level field inherits no segmentation error and additionally frees the scale of analysis, since any region is a pooled subset of the field and scale is chosen at query time. Its cost is that questions genuinely about cells still require boundaries from somewhere, so the requirement is relocated to the query rather than removed, and the additive pooling used to form regions discards within-region arrangement. The practical rule is to prefer the transcript-level field for questions about regions, niches, interfaces and architecture, especially in dense tissue where segmentation is least reliable, and the cell-level model for questions explicitly about cells and their types, and to be suspicious of any comparison between the two that is reported only as a benchmark average, since the two are strongest on different question types and an average conceals that.

**Key points:** cells are the unit of biological discourse and integrate with existing references and tooling; cells are inferred by segmentation, with spillover manufacturing the neighbour correlation a spatial model should discover; transcripts are measured, avoiding that error and freeing scale via query-time pooling; transcript-level still needs boundaries for cell questions, and additive pooling loses arrangement; the practical rule by question type, and suspicion of benchmark averages that conceal complementary strengths.

</details>

**Q8.** What should a reader demand before believing a spatial foundation model?

<details>
<summary>Show answer & key points</summary>

**Answer.** Five things, of which the first is decisive. An expression-only baseline on every reported task, since the premise of the entire model class is that spatial context adds beyond a cell's own profile, and without that number a reported score cannot be attributed to the spatial machinery at all. A smoothness baseline, predicting the local majority or neighbourhood mean, since tissue is locally homogeneous and a great deal of apparent spatial understanding is smoothness. Evaluation on tasks constructed so that neither baseline can succeed, such as type-matched cells in different environments or interface-versus-interior discrimination, with the baselines reported to confirm they are near chance, which verifies the construction. Held-out platform and held-out organ results, rather than held-out cells from seen datasets, since the practically relevant question is whether the model transfers to a user's data with a different panel. And the ablation isolating the paper's specific architectural claim, with the same corpus and budget, since otherwise the claim is confounded with corpus and recipe. Two further requests are cheap and informative: per-organ and per-dataset breakdowns rather than pooled averages, which reveal whether performance is uniform or driven by a few large studies, and a statement of how cells distribute across the corpus, which converts the headline cell count into a meaningful statement about diversity. A model meeting these can be assessed on its own terms; one omitting the first two cannot be assessed at all, whatever its headline numbers.

**Key points:** expression-only baseline on every task as the decisive requirement, since it tests the premise; smoothness baseline, since tissue is locally homogeneous; tasks constructed so both baselines fail, with the baselines reported to verify; held-out platform and organ rather than held-out cells; the architectural ablation at matched corpus and budget; per-organ breakdowns and corpus distribution to make the cell count meaningful.

</details>

**Q9.** Does spatial context add anything, and how would the field settle it?

<details>
<summary>Show answer & key points</summary>

**Answer.** It certainly adds something biologically, since a cell's behaviour depends on contact signalling, local diffusible gradients and mechanical environment, and the clinical importance of micro-environment in tumours and immunity is established independently of any model. What is unsettled is how much it adds for the prediction tasks the field actually benchmarks, and the honest current answer is that nobody has shown it adds much, because the tasks in use are largely solvable from cell-intrinsic expression through the chain from expression to cell type to region identity. Settling it requires changing the questions rather than the models. The field should construct a benchmark whose tasks are certified, by construction and by reported trivial baselines, to be unsolvable without context, including type-matched environment discrimination, prediction of neighbours' properties, interface-versus-interior position, and continuous geometric quantities such as distance to a vessel. It should report performance as a function of the distance at which the determining information sits, producing an effective-context-radius curve for each model rather than a single score, since the central claim of every such model is about range. It should include tasks with external validation, for example predicting a clinical outcome where micro-environment is known to matter, so the benchmark connects to something that is not itself a model output. And it should calibrate against a reproducibility ceiling, since spatial measurements are noisy and part of the apparent headroom may not be recoverable. Until a benchmark of that kind exists, comparisons between spatial foundation models are comparing their ability to do cell typing, and the interesting question remains open.

**Key points:** context certainly matters biologically, via contact, gradients and mechanics, with established clinical importance; what is unsettled is how much it adds on current benchmarks, which are solvable through expression to type to region; settle it by changing tasks, listing the four construction types with certified trivial baselines; report effective-context-radius curves rather than single scores; include externally validated outcome tasks; calibrate against a reproducibility ceiling; until then comparisons are comparisons of cell typing.

</details>

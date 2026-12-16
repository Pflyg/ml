# Scooby-2: Fine-Tuning AlphaGenome for Single-Cell Track Prediction

**Paper:** "Scooby-2: fine-tuning AlphaGenome for single-cell genomic track prediction." *bioRxiv* 2026.10.28.762238 (2026). [doi:10.64898/2026.10.28.762238](https://doi.org/10.64898/2026.10.28.762238) — **preprint, not peer reviewed**; check the author list and numbers in the current version.
**Lecture link:** L4 (sequence-to-function). The successor of [scooby](papers/scooby.md), which did the same thing for Borzoi. Read with [AlphaGenome](papers/alphagenome.md), [AlphaGenome 2](papers/alphagenome2.md) (which attacks the same problem by conditioning rather than fine-tuning) and [Borzoi](papers/borzoi.md).
**Keywords:** single-cell resolution, cell-specific decoder, fine-tuning, frozen backbone, AlphaGenome backbone, distilled model, scRNA-seq coverage, single-cell ATAC, OneK1K, fine-mapped eQTL, Spearman concordance, cell embedding, pseudo-bulk, bulk-derived tracks

**Recent (2025–26):** [Decima](papers/decima.md).


> **TL;DR.** AlphaGenome beats Borzoi on most benchmarks, but like all its predecessors it predicts tracks only for a **predefined catalogue of mostly bulk-derived cell types and tissues**. scooby had already extended **Borzoi** to single-cell resolution by attaching a cell-specific decoder; Scooby-2 does the same for **AlphaGenome**, combining the AlphaGenome backbone with a cell-specific decoder to predict **single-cell RNA-seq coverage and chromatin-accessibility tracks** from DNA sequence. Using the **distilled** AlphaGenome backbone, variant-effect concordance on fine-mapped **OneK1K** eQTLs rose from **0.37 to 0.47 Spearman** — an improvement the authors note is **consistent in size with AlphaGenome's own improvement over Borzoi**.

> **🧭 EXAM USE.** This page is most useful as a **comparison**: Scooby-2 and AlphaGenome 2 solve the *same* problem — bulk-track catalogues cannot resolve cell types — by **opposite strategies**. Scooby-2 bolts a cell-specific decoder onto a frozen backbone (cheap, open, reusable); AlphaGenome 2 rebuilds the model as conditional (more general, closed, more expensive per query). Being able to argue which you would choose, and why, is an excellent exam answer.

---

## 0. The paper section by section

| Paper section | What it does | Covered in |
|---|---|---|
| **Abstract / Motivation** | Sequence-to-function models predict genomic tracks from DNA; AlphaGenome outperforms earlier models including Borzoi on most track-prediction and variant-effect benchmarks, but predicts only for predefined, mostly bulk-derived cell types and tissues; scooby extended Borzoi to single-cell resolution, so an AlphaGenome equivalent was missing | §1 |
| **Results 1 — the method** | AlphaGenome backbone + a cell-specific decoder → single-cell RNA-seq coverage and chromatin-accessibility tracks | §2 |
| **Results 2 — variant effects** | With the distilled AlphaGenome backbone, Spearman concordance of fine-mapped OneK1K eQTLs improved from 0.37 to 0.47 | §3 |
| **Software** | The package is provided for reuse | §2 |

---

## 1. The problem: bulk catalogues (Motivation)

Every model in this family — Enformer, Borzoi, AlphaGenome — has a **fixed output catalogue** of tracks, and those tracks are overwhelmingly **bulk or pseudo-bulk**. Two consequences, both already set out on the [AlphaGenome 2](papers/alphagenome2.md) page because the motivation is identical:

🧮 **Dilution.** A bulk tissue track averages over the cell types present, weighted by abundance, so a variant doubling expression in a cell type that is 5% of the tissue produces a bulk change of $0.95 \times 1 + 0.05 \times 2 = 1.05$ — five per cent, below the noise floor. The effect is not attenuated but effectively erased, so a bulk-trained model has little chance to learn it and little ability to score it.

**No head, no prediction.** A cell type absent from the catalogue cannot be requested, because cell-type identity lives in the output heads.

**scooby's answer, inherited here.** Attach a **cell-specific decoder**: the backbone computes a sequence representation once, and a decoder conditioned on a cell (or cell embedding) turns that representation into that cell's tracks. The backbone no longer has to know which cell types exist; it only has to produce a representation rich enough for a decoder to read a cell's profile out of.

---

## 2. The design and why it is cheap

| | |
|---|---|
| **Backbone** | **AlphaGenome**, used as a fixed feature extractor; notably the **distilled** variant is used for the reported variant-effect result |
| **Added component** | A **cell-specific decoder** producing per-cell tracks |
| **Outputs** | Single-cell **RNA-seq coverage** and single-cell **chromatin accessibility** |
| **Training** | Fine-tuning, rather than training a sequence model from scratch |

⚖️ **Why fine-tuning a frozen backbone is the right move given the constraints.** Training a megabase-context sequence model is a TPU-pod-scale undertaking; AlphaGenome's own pre-training ran on 256 TPUv3 chips and its distillation on 64 H100 GPUs. A research group wanting single-cell outputs cannot repeat that, but it does not need to: the expensive thing the backbone learned is *how sequence maps to regulatory activity*, which is shared across cell types, and what differs between cell types is how that activity is read out. Separating the two — a shared, expensive, frozen trunk and a cheap, task-specific decoder — is the standard transfer-learning decomposition, and it is the same division of labour as UniversalEPI's frozen stage-1 features feeding a small stage-2 transformer, or H&Enium's frozen foundation models with trainable projection heads.

🧮 **Why using the *distilled* backbone matters.** AlphaGenome's distilled student was trained to reproduce an ensemble of teachers, including on shifted, reverse-complemented and **mutated** sequences. That last point is the relevant one here: a variant effect is a small difference between two nearly identical inputs, and the student was explicitly trained to be smooth and consistent in exactly that regime, so it gives more stable small differences than a single teacher would. A fine-tuned decoder sitting on top inherits that stability — which is plausibly part of why the variant-effect concordance improves as much as it does.

⚖️ **What a frozen backbone costs.** The achievable performance is bounded by what the backbone represents. If AlphaGenome's representation does not distinguish two closely related cell states — and blurring closely related cell types is exactly the deficiency AlphaGenome 2 was built to fix — then no decoder reading from it can recover that distinction. The appropriate ablation is therefore fine-tuned versus frozen backbone, and the appropriate comparison is against a model that was conditional from the start.

---

## 3. The result

With the distilled AlphaGenome backbone, **Spearman rank correlation of variant effects against fine-mapped eQTLs from the OneK1K cohort improved from 0.37 to 0.47** across all associations.

⚖️ **The authors' own framing is the thing to quote**: this improvement is *consistent in size with AlphaGenome's improvement over Borzoi itself*. That is a carefully chosen comparison and it makes a real point — upgrading the backbone from Borzoi to AlphaGenome inside a single-cell framework recovers roughly the same gain that upgrading the backbone gave in the bulk setting, which suggests the two advances are **composable**: the single-cell decoder and the better backbone contribute largely independently rather than overlapping.

🧮 **Why OneK1K is the right benchmark.** It is a large single-cell eQTL cohort, so its fine-mapped eQTLs are associations identified **in specific cell types** rather than in bulk tissue. A model producing bulk tracks can only be scored against such data by averaging or by matching to the nearest bulk tissue, which handicaps it for reasons unrelated to its sequence modelling; a single-cell model can be scored in the cell type the association was found in. Choosing a single-cell eQTL benchmark is therefore not incidental — it is the only setting in which the single-cell output can be credited or faulted.

---

## 4. Scooby-2 versus AlphaGenome 2 — the comparison to be able to argue

Both address the identical problem. They diverge on **where the cell-type information enters**.

| | **Scooby-2** | **AlphaGenome 2** |
|---|---|---|
| **Strategy** | Frozen (or lightly tuned) backbone + **cell-specific decoder** bolted on | **Conditional model**: cell state is a joint input at every layer |
| **Where cell identity lives** | In the decoder | In the input |
| **Cost to build** | Fine-tuning only — feasible for an academic group | Full retraining at industrial scale |
| **Unseen cell types** | Limited by the backbone's representation and by what the decoder was trained on | Generalises without retraining; adapts to unseen single-cell datasets |
| **Inference cost** | One backbone pass, then cheap per-cell decoding | **One condition per call** |
| **Openness** | Open package, reusable and ablatable | API-served, closed weights |
| **Ceiling** | Bounded by the frozen backbone, which blurs related cell types | Designed to resolve related cell types |

⚖️ **How to argue it.** If you need a specific set of cell types for which you have single-cell data, and you want something you can inspect, ablate and extend, Scooby-2 is the better choice: it is cheap, open, and the decoder can be retrained on your own data. If you need to score variants across many cell types including ones you have no data for, AlphaGenome 2 is the better choice, because generalisation to unseen states is architectural rather than bolted on. The deeper point for an exam is that this is the **head-versus-input** question again: a decoder is a sophisticated head, so Scooby-2 still stores cell identity in parameters, whereas AlphaGenome 2 moves it to the input — which is why one generalises to unseen cell types and the other is bounded by what it was trained to decode.

---

## 5. Limitations

- **Preprint**, not peer reviewed.
- **Bounded by the frozen backbone**: if AlphaGenome's representation blurs two cell states, no decoder recovers them — and blurring related cell types is precisely the deficiency AlphaGenome 2 reports fixing.
- Cell identity still lives in **parameters**, so an unseen cell type needs decoder training data (§4).
- Single-cell tracks are themselves **sparse**, so the training targets are noisy and must be aggregated into metacells or pseudo-bulk per cell group, which partly gives back the resolution being sought.
- Evaluated primarily on **one cohort** (OneK1K) and one modality pairing; breadth is unestablished.
- Inherits every family-level limitation: reference-genome training, the **personal-genome gap**, correlation rather than causation, and the unsolved **distal enhancer** problem, which no amount of cell-type resolution addresses.
- A frozen-versus-fine-tuned backbone ablation, and a comparison against AlphaGenome 2 on the same benchmark, are the two things a reader most wants and should check for in the current version.

---

## 6. Exam-style questions

**Q1.** What problem do scooby and Scooby-2 solve, and how?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Sequence-to-function models of this family predict a fixed catalogue of tracks, and those tracks are overwhelmingly bulk or pseudo-bulk, which creates two difficulties: a variant acting in a small population is diluted in a bulk average in proportion to that population's abundance, often below the measurement noise floor, and a cell type with no track in the catalogue cannot be requested at all because cell-type identity resides in the output heads. The solution in both papers is to attach a cell-specific decoder, so that the backbone computes a sequence representation once and a decoder conditioned on a cell or a cell embedding reads that cell's tracks out of it; the backbone therefore no longer needs to know which cell types exist and only needs to produce a representation rich enough for a decoder to extract a profile from. scooby did this with Borzoi as the backbone, and Scooby-2 does the same with AlphaGenome, producing single-cell RNA-seq coverage and single-cell chromatin-accessibility tracks.

**Grading keywords:** fixed bulk-derived track catalogues (0.5); dilution of cell-type-specific effects by abundance weighting, below the noise floor (0.75); no head means no prediction, since identity lives in the heads (0.5); the fix is a cell-specific decoder on a shared backbone, scooby with Borzoi and Scooby-2 with AlphaGenome (0.75).

</details>

**Q2.** Why fine-tune a frozen backbone rather than train a single-cell model from scratch?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because training a megabase-context sequence model is an industrial-scale undertaking that a research group cannot repeat: AlphaGenome's own pre-training ran on two hundred and fifty-six TPU v3 chips and its distillation on sixty-four H100 GPUs. More importantly it is unnecessary, because the expensive thing the backbone has learned is how sequence maps to regulatory activity, and that mapping is largely shared across cell types; what differs between cell types is how that activity is read out. Separating the two into a shared, expensive, frozen trunk and a cheap, task-specific decoder is the standard transfer-learning decomposition, and the same division of labour appears elsewhere in the course, in UniversalEPI's frozen stage-one features feeding a small stage-two transformer and in H&Enium's frozen foundation models with small trainable projection heads. The cost of the arrangement is that achievable performance is bounded by what the frozen representation contains, so if the backbone does not distinguish two closely related cell states then no decoder reading from it can, which makes the frozen-versus-fine-tuned backbone comparison the essential ablation.

**Grading keywords:** pre-training is industrial scale, citing the TPU and GPU figures (0.5); the shared expensive knowledge is sequence-to-activity, while read-out is what differs by cell type (0.75); standard transfer decomposition, with UniversalEPI and H&Enium as parallels (0.5); bounded by the frozen representation, so the ablation matters (0.75).

</details>

**Q3.** Why does using the distilled AlphaGenome backbone help variant scoring specifically?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because a variant effect is a small difference between two nearly identical inputs, so what matters is not absolute accuracy but the stability of that difference, and the distilled model was trained for exactly that. AlphaGenome's student was trained to reproduce the predictions of an ensemble of teachers, and because its labels came from teachers rather than from experiments it could be trained on sequences with no experimental measurement at all, including shifted, reverse-complemented and crucially mutated sequences. Training on mutated inputs teaches the student to be smooth and consistent in the region of input space where a reference and an alternative allele both lie, which is precisely where variant scoring operates; and because it approximates an ensemble, the independent noise that would otherwise contaminate a small difference is reduced by roughly one over the number of teachers, in a single forward pass. A decoder fine-tuned on top of that backbone inherits the stability, which is plausibly part of why the concordance improvement is as large as it is. The accompanying caveat is that a distilled student cannot exceed what its teachers knew and inherits their biases, so it can be confidently wrong in a consistent way.

**Grading keywords:** a variant effect is a small difference, so stability matters more than absolute accuracy (0.75); the student was trained on teacher labels including mutated and augmented sequences, so it is smooth where ref and alt lie (0.75); ensemble approximation reduces noise variance in one pass (0.5); the decoder inherits this; the caveat that students inherit teacher bias (0.5).

</details>

**Q4.** Why is OneK1K the appropriate benchmark?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because it is a large single-cell expression quantitative trait locus cohort, so its fine-mapped eQTLs are associations identified in specific cell types rather than in bulk tissue, which is the only setting in which a single-cell output can be properly credited or faulted. A model producing bulk tracks can be scored against such data only by averaging across cell types or by matching each association to the nearest bulk tissue, both of which handicap it for reasons unrelated to its sequence modelling, so a bulk-versus-single-cell comparison on a bulk benchmark would understate the single-cell model's advantage and on a mismatched benchmark would be uninterpretable. Choosing a single-cell benchmark is therefore not incidental but necessary to the claim. The reported result is that Spearman concordance across all associations improved from zero point three seven to zero point four seven when the AlphaGenome backbone was used in place of the earlier one, and the authors note that this is consistent in magnitude with AlphaGenome's own improvement over Borzoi, which suggests the single-cell decoder and the better backbone contribute largely independently and are therefore composable.

**Grading keywords:** OneK1K's eQTLs are cell-type-specific, which is the only setting where single-cell output can be credited (0.75); bulk models can only be scored by averaging or nearest-tissue matching, which confounds the comparison (0.75); the 0.37 to 0.47 Spearman result (0.5); the authors' composability point about matching AlphaGenome's gain over Borzoi (0.5).

</details>

**Q5.** Contrast Scooby-2 with AlphaGenome 2 as solutions to the same problem.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Both address the fact that bulk-derived track catalogues cannot resolve cell types, but they place the cell-type information in different places. Scooby-2 keeps a largely frozen backbone and attaches a cell-specific decoder, so cell identity lives in the decoder's parameters; this is cheap enough for an academic group, is released as an open and reusable package, and costs only one backbone pass followed by inexpensive per-cell decoding, but its ceiling is whatever the frozen backbone represents, and since blurring closely related cell types is exactly the deficiency AlphaGenome 2 was built to remedy, that ceiling may be low for precisely the distinctions one cares about. AlphaGenome 2 rebuilds the model so that the cell state is a joint input at every layer, which puts identity in the input and therefore generalises to cell types never seen and adapts to unseen single-cell datasets without fine-tuning, but it required full retraining at industrial scale, is served by API with closed weights so it cannot be ablated or extended, and costs one forward pass per condition. The underlying point is that this is the head-versus-input question again: a decoder is a sophisticated head, so Scooby-2 still stores cell identity in parameters and is bounded by what it was trained to decode, whereas AlphaGenome 2 moves it to the input and gains architectural generalisation.

**Grading keywords:** both target bulk catalogues, differing in where cell identity lives (0.5); Scooby-2, decoder parameters, cheap, open, reusable, but bounded by the frozen backbone that blurs related types (0.75); AlphaGenome 2, condition as input, generalises to unseen types, but industrial retraining, closed API, one call per condition (0.75); it is the head-versus-input distinction again (0.5).

</details>

**Q6.** Which would you choose, and why?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It depends on whether the cell types of interest are known and have data. If I have single-cell data for the specific populations I care about and want a model I can inspect, ablate and retrain on my own cohort — which is usually the situation in an academic project, and is also what reviewers increasingly expect — I would choose Scooby-2, because it is cheap to fine-tune, open, and its decoder can be trained directly on the populations in question, so the cell types are represented in exactly the resolution my own data supply. If instead I need to score variants across many cell types including ones for which I have no data at all, for instance when interpreting a GWAS locus whose tissue of action is unknown, I would choose AlphaGenome 2, because generalisation to unseen states is architectural rather than bolted on and no amount of decoder training substitutes for it. In practice the two are complementary and a sensible workflow uses AlphaGenome 2 to triage broadly across conditions and Scooby-2, fine-tuned on local data, to examine the shortlisted cell types in depth. I would also note two things that cut across the choice: neither solves the distal enhancer problem, which is a training-data rather than an architecture limitation, and the closed nature of AlphaGenome 2 means any mechanistic claim I make about why it works cannot be independently checked.

**Grading keywords:** depends on whether target cell types are known and have data (0.5); Scooby-2 for known populations with own data, inspectable, ablatable and retrainable (0.75); AlphaGenome 2 for unseen cell types, e.g. a GWAS locus of unknown tissue, since generalisation is architectural (0.75); complementary workflow, triage then deep-dive (0.5); neither fixes distal effects, and closed weights limit mechanistic claims (0.25).

</details>

**Q7.** Single-cell tracks are sparse. What does that do to training?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It makes the targets noisy in a way that partly undermines the resolution being sought. A single cell's RNA or accessibility profile samples only a small fraction of the molecules present, so the coverage track for one cell is mostly zeros with a scattering of counts, and a model trained against it would be fitting sampling noise rather than regulatory signal. The standard remedy is to aggregate cells into metacells or pseudo-bulk groups before training, which stabilises the target but reduces the resolution back toward the group level, so there is a direct trade-off between target reliability and the granularity of the cell-type distinctions the model can learn; the appropriate group size is the smallest at which the target is reliable, and where that lies should be established empirically rather than assumed. There are two further consequences worth stating. The loss must suit sparse counts, so a Poisson or negative-binomial-style likelihood rather than squared error, for the same reason Basenji uses a Poisson loss on coverage. And evaluation is affected as much as training, since a sparse held-out single-cell track is a noisy yardstick, so apparent performance is bounded by the target's own reliability and should be reported against that ceiling rather than against one.

**Grading keywords:** per-cell tracks are mostly zeros, so training against them fits sampling noise (0.75); metacells or pseudo-bulk stabilise the target but return resolution to the group level, a direct trade-off to establish empirically (0.75); the loss must suit sparse counts, as with Basenji's Poisson (0.5); evaluation is bounded by the noisy target's reliability (0.5).

</details>

**Q8.** What ablations would you want from this paper?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The first and most important is frozen versus fine-tuned backbone, because the central structural question is whether the achievable performance is bounded by what AlphaGenome's representation already contains; if unfreezing the backbone helps substantially then the ceiling is real and the frozen design is leaving performance on the table, while if it does not then the representation was sufficient and the decoder is the operative component. The second is backbone substitution at fixed decoder, comparing Borzoi, AlphaGenome and the distilled AlphaGenome under an identical decoder and training procedure, which isolates how much of the reported gain comes from the backbone upgrade rather than from anything else and tests the authors' composability claim directly. The third is distilled versus non-distilled backbone specifically for variant scoring, since the distillation argument predicts a larger advantage on small allele differences than on track prediction, and that prediction is checkable. The fourth is metacell size, which sets the trade-off between target reliability and resolution and determines how fine a cell-type distinction the model can support. Beyond ablations I would want a comparison against AlphaGenome 2 on the same OneK1K benchmark, since the two are competing solutions to one problem and no reader can choose between them without it, and I would want all of this reported with variability across seeds and with the pretraining corpus documented so that the evaluation cohort can be checked for overlap.

**Grading keywords:** frozen versus fine-tuned backbone as the key ceiling test (0.75); backbone substitution at fixed decoder to isolate the upgrade and test composability (0.75); distilled versus non-distilled specifically for variant scoring, a checkable prediction (0.5); metacell size for the reliability-resolution trade-off (0.5); head-to-head against AlphaGenome 2 on the same benchmark, with seeds and corpus documentation (0.5).

</details>

**Q9.** Trace the single-cell conditioning idea through the course.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The idea is that cell identity should enter a model as information it is given rather than as a set of parameters it must own, and it appears repeatedly. In the three-dimensional block, Akita stores cell type in five output heads and therefore cannot predict an unseen cell type, while C.Origami supplies CTCF ChIP-seq and accessibility as inputs so that changing cell type changes the input, and ChromaFold goes further by taking single-cell accessibility so that the cell types present in a heterogeneous sample are resolved by clustering rather than by sorting. In the sequence-to-function block, AlphaGenome 1 takes an organism identifier as an input so one trunk serves two species but keeps a fixed catalogue of bulk tracks for cell types; scooby attaches a cell-specific decoder to Borzoi, and Scooby-2 does the same for AlphaGenome, which moves resolution into a decoder's parameters; AlphaGenome 2 completes the progression by making cell state a joint input at every layer, which is what allows generalisation to states never seen. The same pattern appears outside the sequence models, in SpaRank's context embedding allowing one pretrained deconvolution model to serve several tissues, and in scVI's batch covariate. The generalisable lesson is that information held in parameters requires new data and training for every new value, whereas information held in the input requires only a new value, so the first yields a lookup table over observed conditions and the second a function of condition — and only the second can be evaluated where no data exist.

**Grading keywords:** states the principle, identity as given information rather than owned parameters (0.5); 3D block progression, Akita heads, C.Origami inputs, ChromaFold's single-cell input (0.75); sequence block progression, organism ID, scooby and Scooby-2 decoders, AlphaGenome 2's conditioning (0.75); SpaRank's context embedding and scVI's batch covariate (0.25); the lookup-table-versus-function lesson and why only the latter extrapolates (0.5).

</details>

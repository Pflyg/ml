# HERMES: Distilling a Sequence-to-Function Model into a Regulatory Rulebook

**Paper:** "Hierarchical Encoding of Regulatory Mechanisms and Expression Syntax by a foundational genomic sequence-to-function model." bioRxiv [10.64898/2026.01.10.698352](https://doi.org/10.64898/2026.01.10.698352) (January 2026). **A 2026 preprint — verify author list and details before quoting.**
**Lecture link:** L4 — a sequence-to-function model built **to be distilled into something readable**. Compare [Enformer](papers/enformer.md) (the architecture it extends), [Sei](papers/sei.md) (sequence classes), [Decima](papers/decima.md) (directly comparable per-gene numbers), [AlphaGenome](papers/alphagenome.md), [the ABC model](papers/abc-crispri.md) (the quantitative rule it recovers), [Karollus](papers/karollus-enhancers.md).
**Keywords:** HERMES, sequence-to-function, 128 bp tiles, 153.6 kb receptive field, self-gated attention, PhyloP, PhastCons, auxiliary conservation task, ARCHS4, sequence classes, promoter subcluster, enhancer subcluster, model distillation, linear surrogate, enhancer–promoter coupling, compatibility matrix, insulator-bounded domain, expression syntax, housekeeping versus variable genes

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Input** | DNA sequence. (cite index="177-1">HERMES embeds 128-bp tiles across the genome, with a 153.6 kb receptive field.</cite> |
> | **Backbone output** | Multi-assay predictions. (cite index="177-1">Trained on 137,127 profiles: 106,663 peak-based and 30,464 signal-based, with assays including DNA methylation, TF binding, polymerase binding, histone marks, chromatin accessibility, RNA expression and CAGE, from tissues, cell lines, stem cells and organoids.</cite> |
> | **Expression head** | (cite index="177-1">The gene-expression model predicts expression across 3,065 cellular conditions from ARCHS4.</cite> (cite index="177-2">The expression model is a Transformer built on HERMES embeddings.</cite> |
> | **Architecture** | (cite index="177-2">"Enformer-like", with an updated convolution size and a self-gated attention module, plus auxiliary tasks predicting PhyloP and PhastCons conservation.</cite> |
> | **The distilled output** | A **linear formula** with interpretable terms: promoter strength, enhancer contributions, and a pairwise **compatibility matrix** between sequence classes |
> | **Accuracy** | (cite index="177-5">Per-cell median PCC 0.83; per-gene median PCC 0.479 across 1,216 held-out genes.</cite> |

> **TL;DR.** Most sequence-to-function papers end with attribution maps and a claim that the model "learned regulatory grammar". HERMES's distinctive move is to **turn the model into an equation.** After training an Enformer-like backbone on 137,127 profiles and an expression head over 3,065 ARCHS4 conditions, the authors fit a **linear surrogate** to the model's own expression and *enhancer-knockout* predictions, yielding an explicit rule: gene expression as a basal transcription term plus enhancer contributions weighted by an **enhancer–promoter coupling coefficient**, within an insulator-bounded domain. The payoff is a testable statement about **compatibility**: the same enhancer class can *activate* one promoter class and *repress* another — (cite index="177-4">enhancer class C21 has coupling +0.0172 with promoter C7 but −0.0170 with promoter C5.</cite>

> **🧭 EXAM USE.** Four things. (1) **Distillation as an interpretability strategy** — fit a simple model to the complex model's *predictions*, including its counterfactual predictions, not to the data. (2) **The formula's structure** and how it relates to [ABC](papers/abc-crispri.md). (3) **Enhancer–promoter compatibility with sign flips** — the concrete biological claim, and the most quotable result. (4) **The two correlations (0.83 vs 0.479)** — the same per-cell versus per-gene distinction as [Decima](papers/decima.md), and the one to read.

---

## 1. Distillation: fitting a simple model to a complex model

(cite index="177-3">The authors fit a linear model to HERMES's expression and enhancer-knockout predictions.</cite>

🧮 **Why fit to the model's predictions rather than to the data — this is the methodological heart.** If you fit a linear model directly to measured expression, you learn whatever linear structure exists in nature, and the deep model is irrelevant to the exercise. Fitting instead to the *deep model's outputs* answers a different and more useful question: **what rule is the network implementing?** The surrogate's accuracy then measures how much of the network's behaviour is captured by the simple rule, and its coefficients are a description of the network rather than of the world.

**The crucial addition is that the surrogate is fitted to *enhancer-knockout* predictions too.** Observational predictions alone would let the surrogate match the model by exploiting correlations — promoter strength correlates with expression, so a term for it fits well without implying the network uses it causally. By running *in silico* knockouts and asking the surrogate to reproduce the model's response to them, the fit is constrained by the model's **counterfactual** behaviour, which is what identifies a coefficient as a coupling rather than an association. **This is the same logic as [CRISPRi versus correlation](papers/abc-crispri.md), applied inside a model instead of inside a cell** — and it is why the resulting coefficients can be read as couplings at all.

⚖️ **What the approach cannot establish.** The surrogate describes the *network*, and the network may be wrong. A clean, interpretable rule extracted from a model that has not been validated against interventional data is a clean description of a possibly-mistaken belief. The authors are explicit that (cite index="177-7">performance on variant effects, CRISPR-perturbed sequences, and synthetic regulatory sequences was not evaluated</cite>, so **the rulebook is a hypothesis about regulation, not a demonstrated one**, and the obvious next step is to test its predicted couplings against CRISPRi screens.

---

## 2. The formula and its relation to ABC

(cite index="177-3">Gene expression is modelled from promoter strength (P) and enhancer contributions (E) within an insulator-bounded domain, with *a* as basal transcription frequency and *b_i* as enhancer–promoter coupling. A pairwise matrix *B* gives couplings between promoter and enhancer sequence classes.</cite>

🧮 **Compare with [ABC](papers/abc-crispri.md), because the comparison is illuminating.** ABC scores an element as $\frac{A_E \times C_{E,G}}{\sum_e A_e \times C_{e,G}}$ — activity times contact, normalised over the neighbourhood. HERMES's distilled rule shares two features and adds one.

| Feature | ABC | HERMES rulebook |
|---|---|---|
| **A basal/promoter term** | Implicit (the promoter is the target) | Explicit: $a$, basal transcription frequency |
| **Enhancer contributions summed** | Yes, over the neighbourhood | Yes, over the domain |
| **Spatial scope** | Neighbourhood, with contact from Hi-C or a distance power law | **Insulator-bounded domain** — a boundary rather than a decay |
| **Element-specific weighting** | By measured activity × contact | By a **learned coupling $b_i$ that depends on the enhancer *and* promoter classes** |
| **Compatibility** | **None** — an enhancer's contribution does not depend on which promoter it acts on | **Central** — the matrix $B$ is exactly this |

**The addition is compatibility, and it is a real conceptual difference.** ABC treats an enhancer as having an intrinsic strength that is apportioned among nearby promoters by contact; HERMES's rule says an enhancer's effect is a **property of the pair**. Those are different biological claims, and the second is harder: it predicts that moving an enhancer to a different promoter class changes not just the magnitude but potentially the sign of its effect.

⚖️ **Insulator-bounded rather than distance-decayed.** ABC's fallback uses a power-law decay with genomic distance, which [works surprisingly well](papers/abc-crispri.md) and implies that most usable contact information is distance. HERMES instead bounds the sum by an insulator, i.e. a CTCF-anchored domain boundary, which is a **discrete** rather than continuous notion of reach. The two make different predictions at boundaries: a power law says an element just beyond a boundary still contributes somewhat, whereas a domain model says it contributes nothing. **That is directly testable** and is the kind of claim the rulebook makes useful.

---

## 3. Sequence classes and compatibility

(cite index="177-5">The model defines 40 sequence classes, with 25 promoter subclusters and 21 enhancer subclusters.</cite>

⚠️ **Note the arithmetic**: 25 + 21 = 46, not 40, so the subclusters are presumably nested within or overlapping the 40 classes rather than partitioning them — **check the paper's definition before quoting these numbers together.** The use of exactly 40 sequence classes echoes [Sei](papers/sei.md), which clustered its predictions into 40 sequence classes by Louvain; whether the correspondence is deliberate is worth checking.

🧮 **The headline compatibility result.** (cite index="177-4">Enhancer class C21 has coupling $b = +0.0172$ with promoter C7 but $b = -0.0170$ with promoter C5.</cite> The same enhancer class **activates one promoter class and represses another**, with couplings of nearly equal magnitude and opposite sign.

**Why this is the most interesting claim in the paper.** It contradicts the simplest model of enhancer action — that an enhancer is an activator whose strength is intrinsic and whose only variable is which promoter it reaches. If the sign depends on the promoter, then:
- **Enhancer–gene assignment is insufficient**: knowing which gene an element contacts does not tell you the direction of its effect, so a predicted "enhancer–gene link" is incomplete information.
- **Averaging across promoters hides effects**: a CRISPRi screen aggregating an element's effect across contexts could report approximately zero for an element with large, opposite-signed effects in different contexts.
- **It explains some non-hits**: an element with opposing effects, or acting on a promoter class it is incompatible with, would appear as a non-hit, which is one more entry in the [false-negative list](papers/abc-crispri.md).

⚖️ **How much to believe it.** The magnitudes are small in absolute terms (~0.017), and these are coefficients of a surrogate fitted to a model's in-silico knockouts, not measured effects. **The claim is therefore: a trained network behaves as though compatibility exists.** That is genuine evidence, because the network was not told to encode compatibility and had no compatibility term available, but it is one step removed from biology. Experimental compatibility evidence does exist independently in the reporter-assay literature, which makes the result more plausible — and the decisive test is a designed experiment pairing the same enhancer with promoters of each class.

---

## 4. Expression syntax: housekeeping versus variable genes

(cite index="177-5">Housekeeping genes use a promoter architecture with ETS, YY1 and CCAAT motifs, paired with broadly compatible enhancers. Highly variable genes depend more on tissue-specific enhancers.</cite>

🧮 **Why this is a coherent picture rather than a list of motifs.** A housekeeping gene must be expressed everywhere, so its regulation should be robust: a strong, autonomous promoter with motifs for broadly available factors, plus enhancers that work with many promoter types and therefore do not impose cell-type restriction. A tissue-specific gene needs the opposite — a promoter that is weak on its own, so that expression is **determined by** whichever enhancers are active in that cell type. **The architecture thus encodes the gene's expression breadth**, which is a satisfying explanation for why promoter sequence alone predicts a great deal about a gene (and, incidentally, why the per-cell correlation is so much higher than the per-gene one, §5).

⚖️ **And why it should be read cautiously.** ETS, YY1 and CCAAT motifs at housekeeping promoters, and CpG-island promoter architecture generally, have been known for a long time; recovering them validates the model rather than constituting a discovery. The novel part is the quantitative pairing — that housekeeping promoters pair with *broadly compatible* enhancers, which is a statement about the matrix $B$ and not merely about motif content. **In an answer, separate the confirmatory part from the novel part**; this is the same discipline required for [Decima](papers/decima.md)'s lineage-factor recovery and [TranscriptFormer](papers/transcriptformer.md)'s prompted predictions.

---

## 5. The two correlations

(cite index="177-5">Per-cell median PCC 0.83; per-gene median PCC 0.479 across 1,216 held-out genes.</cite>

🧮 **This is the same structure as [Decima](papers/decima.md)'s 0.80 and 0.58, and the comparison is worth making explicitly.**

| | HERMES | Decima | What it measures |
|---|---|---|---|
| **Per-cell / per-pseudobulk** | 0.83 | 0.80 | Across genes, within one cellular context — dominated by the large dynamic range between expressed and silent genes, much of it predictable from promoter features |
| **Per-gene** | **0.479** | **0.58** | Across contexts, for one gene — between-gene variation removed; **this is the hard and useful quantity** |

**The per-gene number is lower than Decima's**, on a differently defined set of conditions and held-out genes, so the comparison is indicative rather than a benchmark — but it is the right pair of numbers to compare and both papers deserve credit for reporting the hard one. **The general rule: for a model with an output axis over cellular contexts, always read the per-gene correlation**, because a strong per-cell correlation is compatible with knowing almost nothing about cell-type specificity. §4 explains why: if promoter architecture encodes expression breadth, then much of the across-gene variance is readable from the promoter, which inflates the per-cell figure without any contextual understanding.

---

## 6. Limitations

(cite index="177-7">Training used only native reference sequences, with no curated population variants, induced perturbations, or synthetic sequences. Performance on variant effects, CRISPR-perturbed sequences, and synthetic regulatory sequences was not evaluated. It is bounded by its training atlas and cannot predict unseen cellular conditions. It is not applicable to transient developmental intermediates or rare disease configurations.</cite>

Add to the authors' list:
- **No variant evaluation is a serious gap** for a model of this class, since variant effect prediction is the dominant application and the distilled couplings would be most useful precisely there; it also means the rulebook has not been tested against the interventional data ([CRISPRi](papers/abc-crispri.md)) that would turn it from a hypothesis into a finding.
- **The closed condition vocabulary** — 3,065 ARCHS4 conditions in the output — is the same limitation as [Decima](papers/decima.md)'s pseudobulk index, and the design that escapes it is conditioning-as-input ([AlphaGenome 2](papers/alphagenome2.md)).
- **153.6 kb receptive field** is modest by current standards ([Borzoi](papers/borzoi.md) ~524 kb, [AlphaGenome](papers/alphagenome.md) 1 Mb), so distal regulation beyond that window is outside the model and therefore outside the rulebook.
- **The surrogate describes the network, not nature** (§1).
- **No head-to-head numbers** against Enformer or AlphaGenome are given, and the expression benchmark uses unnamed state-of-the-art models (cite index="177-6">per the paper's own framing</cite>, so relative standing is unestablished.
- **The class arithmetic needs checking** (§3).
- **128 bp tiles** mean no single-base resolution, so splicing and fine positional effects are not represented.

---

## 7. Exam-style questions

**Q1.** What is model distillation here, and why fit to the model's predictions rather than to data?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The authors fit a linear model to HERMES's own expression predictions and to its enhancer-knockout predictions, producing an explicit formula whose terms are interpretable. The reason for fitting to the model's outputs rather than to measured expression is that the two answer different questions: a linear model fitted directly to data recovers whatever linear structure exists in nature, in which case the deep model plays no part in the exercise, whereas a linear model fitted to the network's outputs answers what rule the network is implementing. The surrogate's accuracy then quantifies how much of the network's behaviour the simple rule captures, and its coefficients describe the network rather than the world. The crucial refinement is that the surrogate is fitted to in-silico enhancer-knockout predictions as well as observational ones. Fitting to observational predictions alone would allow the surrogate to match the network by exploiting correlations, since promoter strength correlates with expression and a term for it would fit well without implying that the network uses it causally; constraining the fit by the network's counterfactual behaviour under knockouts is what licenses reading a coefficient as a coupling rather than as an association. This is the same logic as the distinction between CRISPR interference evidence and correlative evidence for enhancer–gene links, applied inside a model instead of inside a cell. The limitation is that the surrogate describes the network and the network may be wrong, so a clean interpretable rule extracted from a model that has not been validated against interventional data is a clean description of a possibly mistaken belief; the authors state that variant effects and CRISPR-perturbed sequences were not evaluated, so the rulebook is a hypothesis about regulation rather than a demonstrated account of it.

**Grading keywords:** fit a linear surrogate to the model's expression and knockout predictions (0.5); fitting to data would recover nature's linear structure and make the deep model irrelevant, whereas fitting to outputs asks what rule the network implements (0.75); the knockout predictions constrain the fit by counterfactual behaviour, licensing "coupling" rather than "association", with the CRISPRi-versus-correlation parallel (0.75); the surrogate describes the network, which may be wrong, and no interventional validation was performed (0.5).

</details>

**Q2.** State the distilled formula's structure and compare it with ABC.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Gene expression is modelled from a promoter strength term and a sum of enhancer contributions within an insulator-bounded domain, with a basal transcription frequency term and, for each enhancer, a coupling coefficient to the promoter; a pairwise matrix gives couplings between promoter and enhancer sequence classes. Compared with the activity-by-contact model, which scores an element as its activity times its contact with the promoter divided by the same quantity summed over the neighbourhood, the two share a summation of enhancer contributions over a local region and both have a notion of promoter as the target, with HERMES making the basal term explicit. They differ in two ways. First, spatial scope: ABC uses a neighbourhood with contact taken from Hi-C or, in its fallback, a power-law decay with genomic distance, which is a continuous notion of reach, whereas HERMES bounds the sum by an insulator, a discrete notion; these make different and testable predictions at domain boundaries, since a power law implies an element just beyond a boundary still contributes somewhat while a domain model implies it contributes nothing. Second, and more fundamentally, ABC weights an element by its measured activity times contact, so an enhancer has an intrinsic strength apportioned among promoters by contact, whereas HERMES weights it by a learned coupling that depends on both the enhancer class and the promoter class. That is the addition of compatibility, and it is a different biological claim: HERMES asserts that an enhancer's effect is a property of the pair rather than of the element, which predicts that moving an enhancer to a different promoter class changes not merely the magnitude but possibly the sign of its effect.

**Grading keywords:** promoter strength plus summed enhancer contributions in an insulator-bounded domain, with basal term and per-enhancer coupling and a pairwise class matrix (0.75); correctly states the ABC formula and the shared features (0.5); insulator boundary versus distance power law, with the testable boundary prediction (0.75); compatibility as the key addition, intrinsic strength versus a property of the pair, predicting sign changes (0.75).

</details>

**Q3.** Explain the compatibility result and its consequences.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The pairwise coupling matrix shows that the same enhancer class can act in opposite directions on different promoter classes: enhancer class C21 has a coupling of plus zero point zero one seven two with promoter class C7 but minus zero point zero one seven zero with promoter class C5, so it activates one and represses the other with nearly equal magnitude. This contradicts the simplest model of enhancer action, in which an enhancer is an activator of intrinsic strength whose only variable is which promoter it reaches. Three consequences follow. Enhancer-to-gene assignment becomes insufficient on its own, because knowing which gene an element contacts does not determine the direction of its effect, so a predicted enhancer–gene link is incomplete information. Averaging an element's effect across promoter contexts can hide real biology, since an element with large opposite-signed effects in different contexts would average to approximately zero, which means a screen aggregating across contexts could report a null result for a genuinely consequential element. And it supplies an additional explanation for CRISPR interference non-hits, joining limited statistical power, guide inefficiency, buffering, redundancy through shadow enhancers and condition-specificity on the list of reasons a true regulatory element can fail to register. As to how much to believe it, the magnitudes are small in absolute terms and these are coefficients of a surrogate fitted to a network's in-silico knockouts rather than measured effects, so the claim is properly stated as: a trained network behaves as though compatibility exists. That is genuine evidence, since the network was never told to encode compatibility and had no compatibility term available to it, but it is one step removed from biology, and the decisive test would be a designed experiment pairing the same enhancer with promoters of each class.

**Grading keywords:** states the C21 result with both signs and magnitudes and what it contradicts (0.75); assignment alone is insufficient since direction is undetermined (0.5); averaging across contexts can cancel opposite-signed effects (0.5); adds to the CRISPRi false-negative list, naming other entries (0.5); the honest framing, a network behaving as though compatibility exists, with the designed-pairing test (0.75).

</details>

**Q4.** HERMES reports 0.83 per cell and 0.479 per gene. Explain, and say which to read.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The two are computed along different axes and measure different things. The per-cell correlation of zero point eight three is computed within one cellular condition, correlating predicted against measured expression across genes, and is therefore dominated by the very large dynamic range between highly expressed and silent genes, much of which is predictable from promoter features alone; it substantially measures whether the model can distinguish an active promoter from an inactive one. The per-gene correlation of zero point four seven nine is computed for one gene across cellular conditions, over one thousand two hundred and sixteen held-out genes, with between-gene variation removed by construction, and it asks whether the model knows in which conditions that particular gene is expressed. The second is the hard quantity and the useful one, because every application that matters, whether identifying the context in which a variant acts or predicting a condition-specific change, depends on the across-context axis. So the per-gene figure is the one to read, and a strong per-cell correlation is compatible with knowing almost nothing about cell-type specificity. The paper's own findings explain why the gap is so large: if housekeeping promoter architecture encodes expression breadth, with ETS, YY1 and CCAAT motifs marking broadly expressed genes, then much of the across-gene variance is readable from promoter sequence, inflating the per-cell figure without requiring any contextual understanding. The structure is identical in Decima, which reports zero point eight per pseudobulk and zero point five eight per gene, so the comparison is the right one to make, though the two use differently defined conditions and held-out gene sets so it is indicative rather than a benchmark. Both papers deserve credit for reporting the harder number at all.

**Grading keywords:** per-cell is across genes within a condition, dominated by expressed-versus-silent dynamic range and promoter features (0.75); per-gene is across conditions with between-gene variance removed, over 1,216 held-out genes (0.5); the per-gene axis is what applications need, so it is the number to read (0.5); the paper's own promoter-architecture finding explains the gap (0.5); the Decima comparison, 0.80 and 0.58, indicative not a benchmark (0.5).

</details>

**Q5.** Why does the paper's architecture include conservation as an auxiliary task?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The model is Enformer-like with an updated convolution size and a self-gated attention module, and it additionally has auxiliary tasks predicting PhyloP and PhastCons conservation scores. An auxiliary task shares the backbone with the main task and so shapes the representation the main task uses, which is useful when the auxiliary signal is correlated with what the main task needs but is more abundant or less noisy. Conservation fits that description well. Functionally important regulatory sequence tends to be conserved across species, so a representation that can predict conservation must encode features of functional importance; conservation scores are available genome-wide at every position, unlike assay measurements which exist only for profiled cell types, so the auxiliary signal densely supervises regions where the main task has little data; and conservation is computed from comparative alignment rather than from the same experiments that supply the main labels, so it introduces information genuinely orthogonal to the assay data rather than reinforcing its biases. There is also a useful conceptual link, in that conservation is exactly what a self-supervised DNA language model likelihood approximates, so including it as an auxiliary target is a way of importing the signal those models exploit into a supervised architecture, combining the two branches that are otherwise kept separate. The caution is that conservation is a proxy for constraint rather than for function, so a recently evolved but functionally important element carries no conservation signal and the auxiliary task provides no help there, and in principle could bias the representation against lineage-specific regulation.

**Grading keywords:** auxiliary tasks share the backbone and shape the representation, useful when correlated with the main task but more abundant (0.75); conservation marks functional importance and is available genome-wide where assays are not (0.75); it is computed from alignments, so orthogonal to the assay data's biases (0.5); the link to DNA language model likelihoods, importing that branch's signal (0.5); the caution that conservation misses recently evolved elements (0.25).

</details>

**Q6.** What does the housekeeping-versus-variable finding say, and what is novel about it?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Housekeeping genes are reported to use a promoter architecture featuring ETS, YY1 and CCAAT motifs, paired with broadly compatible enhancers, while highly variable genes depend more on tissue-specific enhancers. This is a coherent picture rather than a list of observations. A housekeeping gene must be expressed in every cell type, so its regulation should be robust, which means a strong and relatively autonomous promoter carrying motifs for broadly available factors, together with enhancers that function with many promoter classes and therefore impose no cell-type restriction. A tissue-specific gene requires the opposite arrangement: a promoter that is weak on its own, so that its expression is determined by whichever enhancers happen to be active in a given cell type. The regulatory architecture therefore encodes the gene's expression breadth, which also explains why promoter sequence alone predicts a great deal about a gene and, relatedly, why the per-cell correlation so greatly exceeds the per-gene one. As to novelty, the motif content is confirmatory rather than new, since ETS, YY1 and CCAAT motifs at housekeeping promoters and CpG-island promoter architecture generally have been known for many years, and recovering them validates the model rather than constituting a discovery. The novel component is the quantitative pairing, namely that housekeeping promoters pair specifically with broadly compatible enhancers, which is a statement about the coupling matrix and not merely about motif content, and which could not have been made without the distilled rulebook. Separating the confirmatory from the novel is the same discipline required when reading Decima's recovery of lineage transcription factors or TranscriptFormer's prompted predictions of cell-type-specific factors.

**Grading keywords:** states the finding for both gene classes (0.5); the coherent explanation, robustness through autonomous promoters and broadly compatible enhancers versus enhancer-determined specificity (0.75); architecture encodes expression breadth, explaining the per-cell versus per-gene gap (0.5); motif content is confirmatory and long known (0.5); the novel part is the quantitative pairing via the coupling matrix, impossible without distillation (0.5).

</details>

**Q7.** What is the most serious gap, and how would you fill it?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The absence of any variant or perturbation evaluation. The authors state that training used only native reference sequences, with no curated population variants, induced perturbations or synthetic sequences, and that performance on variant effects, CRISPR-perturbed sequences and synthetic regulatory sequences was not evaluated. This is serious for two distinct reasons. First, variant effect prediction is the dominant application of models in this class, so an unevaluated model cannot be positioned against Enformer, Borzoi or AlphaGenome on the task most readers care about, and indeed no head-to-head numbers against those models are given at all. Second, and more specifically, the distilled couplings would be most useful precisely in the perturbation setting, since a coupling coefficient is a claim about what happens when an enhancer's contribution is removed or altered, and the surrogate was fitted to in-silico knockouts whose correspondence to real knockouts is exactly what has not been checked. To fill it I would evaluate against CRISPR interference enhancer screens, asking whether the predicted coupling for an enhancer–promoter pair correlates with the measured effect size when that element is silenced, reported as an effect-size correlation among tested elements rather than as a classification metric given the unreliability of screen negatives, and stratified by distance since the open question is distal regulation. The sharper test specific to this paper is the compatibility claim: select enhancer–promoter pairs predicted to have couplings of opposite sign, and test them in a reporter assay or by CRISPR interference in the relevant contexts, because a confirmed sign flip would be a genuine discovery while a failure would localise the problem to the surrogate rather than to the backbone. I would also report the activity-by-contact model as a baseline on the same pairs, since ABC lacks a compatibility term and the comparison would quantify what compatibility buys.

**Grading keywords:** no variant, CRISPR or synthetic-sequence evaluation, quoting the authors (0.5); it is the dominant application and no head-to-head numbers exist against comparable models (0.5); couplings are claims about perturbation and were fitted to in-silico knockouts whose realism is unchecked (0.75); CRISPRi effect-size correlation among tested elements, stratified by distance (0.5); the sharper designed test of opposite-signed pairs, with ABC as a baseline lacking compatibility (0.75).

</details>

**Q8.** Why is a 153.6 kb receptive field a meaningful limitation?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because it is modest relative to current comparable models and it bounds the rulebook as well as the predictions. Enformer's window is around one hundred kilobases, Borzoi's is roughly five hundred and twenty-four kilobases and AlphaGenome's is one megabase at single-base resolution, so at one hundred and fifty-three point six kilobases HERMES can see somewhat more than Enformer but substantially less than the current frontier. Regulatory elements are known to act over distances exceeding this, so any enhancer beyond the window is invisible to the model, and because the distilled formula sums enhancer contributions within an insulator-bounded domain, domains larger than the receptive field are truncated by the architecture rather than by biology, which means the rulebook's domain term is partly an artefact of the window. There is a second, more subtle consequence: because distal elements beyond the window are absent, the model must explain the expression they contribute using elements inside the window, so their effects are absorbed into the coefficients of nearer elements, inflating those couplings. A related caution applies to the one hundred and twenty-eight base pair tiling, which precludes single-base resolution and therefore excludes splicing and fine positional effects, the very read-outs that Borzoi and AlphaGenome added. The mitigating observations are that the authors note the architecture could integrate AlphaGenome, so the backbone is replaceable while the distillation method survives, and that the distillation contribution is methodological and does not depend on this particular backbone being state of the art.

**Grading keywords:** compares with Enformer ~100 kb, Borzoi ~524 kb and AlphaGenome 1 Mb, placing HERMES as modest (0.75); elements beyond the window are invisible, and domains exceeding it are truncated by architecture not biology, so the domain term is partly an artefact (0.75); distal effects get absorbed into nearer couplings, inflating them (0.5); 128 bp tiles preclude single-base resolution, excluding splicing (0.5); mitigation, the backbone is replaceable and the distillation method is the contribution (0.25).

</details>

**Q9.** Is distillation a better interpretability strategy than attribution? Argue.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** For this purpose, yes, and for a specific reason. Attribution methods assign importance to input positions for a single prediction, so they produce a per-example explanation; what they cannot produce is a general statement about how the model combines inputs, because every example yields a separate map and aggregating maps across examples is not the same as recovering a rule. Distillation yields a global, compact description with named terms, so it can be stated, reasoned about, and tested, and the compatibility finding is a clear example of something attribution could not have delivered, since it is a statement about an interaction between two classes of element rather than about which positions mattered in one locus. Distillation also comes with an honest fidelity measure, in that the surrogate's agreement with the network quantifies how much of the behaviour the rule explains, whereas attribution methods have no comparable self-check and are known to be unstable across methods and to sometimes pass sanity checks even on randomised networks. The arguments on the other side deserve statement. A surrogate necessarily discards whatever the network does that is not expressible in the chosen functional form, so a linear surrogate will attribute nonlinear behaviour to its nearest linear shadow and may thereby describe a rule the network does not follow; attribution, for all its faults, is at least computed from the network's actual gradients at the point of interest. The two are also complementary rather than competing, since attribution identifies which sequence features matter and distillation describes how the identified features combine, and HERMES in effect uses both, since defining promoter and enhancer sequence classes requires knowing what the model attends to. The decisive consideration is that only the distilled rule makes experimentally testable predictions, such as the opposite-signed couplings, and testability is what interpretability is ultimately for.

**Grading keywords:** attribution is per-example and cannot yield a general combination rule, while distillation gives a compact global statement, with compatibility as the example (0.75); distillation has a built-in fidelity measure while attribution methods are unstable and can pass sanity checks on randomised networks (0.75); the counter-argument, a surrogate discards inexpressible behaviour and may describe a rule the network does not follow (0.75); they are complementary, with HERMES using both (0.5); testability is the decisive criterion (0.25).

</details>

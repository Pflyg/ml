# MPRabc: Putting Measured Enhancer Activity into Enhancer–Gene Prediction

**Paper:** "Massively parallel reporter assay–informed modeling improves prediction of context-specific enhancer–gene regulatory interactions." bioRxiv [10.64898/2026.05.01.722242](https://doi.org/10.64898/2026.05.01.722242) (May 2026). **A 2026 preprint — verify author list and details before quoting.**
**Lecture link:** L4/L5 — the direct successor to [the ABC model](papers/abc-crispri.md), and the clearest 2026 example of **fixing a model by fixing its input rather than its architecture**. Compare [GET](papers/get.md), [Sei](papers/sei.md) (supplies one of its features), [UniversalEPI](papers/universalepi.md), [HERMES](papers/hermes.md), [Karollus](papers/karollus-enhancers.md).
**Keywords:** MPRabc, massively parallel reporter assay, MPRA, MPRALegNet, log2 RNA/DNA, Sei regulatory probabilities, enhancer–gene interaction, activity-by-contact, ABC, context-specific prediction, sequence-derived features, feature ablation, CRISPRi benchmark

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Base feature set** | The ABC-style features: element activity (accessibility and H3K27ac), contact with the promoter, genomic distance |
> | **Added features** | (cite index="127-1">MPRALegNet-predicted log₂(RNA/DNA) values and Sei-derived regulatory probabilities were added to this feature set to train MPRabc.</cite> |
> | **Output** | A score for each candidate enhancer–gene pair, as ABC does |
> | **Claim** | (cite index="127-1">MPRabc outperforms existing enhancer–gene interaction prediction models</cite> and (cite index="127-1">enabled more context-specific enhancer–gene regulatory interaction predictions by incorporating sequence-derived functional measurements of enhancer activity and sequence-intrinsic regulatory signals.</cite> |
> | **Attribution** | (cite index="127-1">Ablation analyses demonstrate that both sequence-derived feature classes contribute to performance gains.</cite> |

> **TL;DR.** [ABC](papers/abc-crispri.md) defines an element's **activity** as the geometric mean of accessibility and H3K27ac — two *chromatin* marks that are correlates of activity, not activity itself. MPRabc's move is to replace that proxy with a **measurement of what the sequence actually does**: a massively parallel reporter assay measures the transcriptional output of a synthesised fragment directly, and a model trained on MPRA data (MPRALegNet) can predict that output for any sequence. Add those predicted log₂(RNA/DNA) values, plus [Sei](papers/sei.md)-derived regulatory probabilities, to the ABC feature set, and enhancer–gene prediction improves — **with an ablation showing both new feature classes contribute.** It is a small paper with a clean idea: the bottleneck in ABC was never the formula, it was the definition of activity.

> **🧭 EXAM USE.** Four things. (1) **Why chromatin marks are a proxy and MPRA is a measurement** — the conceptual core. (2) **Why MPRA has to be *predicted* rather than measured** for genome-wide use, and what that costs. (3) **The ablation**, which is what makes the claim attributable. (4) **"Context-specific" is the actual claim** — not raw accuracy, and knowing the difference matters.

---

## 1. Activity: proxy versus measurement

🧮 **What ABC's activity term actually is.** $A_E = \sqrt{\text{ATAC}_E \times \text{H3K27ac}_E}$. Both inputs are **chromatin state**: accessibility says the DNA is not wrapped tightly, H3K27ac says a histone mark associated with active enhancers is present. Neither says the element *drives transcription*. The inference "open and marked, therefore active" is an association learned from the fact that known enhancers tend to be open and marked — and it fails in both directions: many open, marked regions do nothing measurable, and some functional elements are modestly marked.

**What an MPRA measures instead.** Synthesise the candidate sequence, place it upstream of a minimal promoter and a barcoded reporter, transfect a pool, and sequence both the DNA (how much of each construct went in) and the RNA (how much transcript came out). The ratio, $\log_2(\text{RNA}/\text{DNA})$, is **the transcriptional output that sequence causes** — a direct functional read-out rather than a chromatin correlate.

⚖️ **So the improvement is conceptual, not just empirical.** ABC asks "does this element look active?"; MPRabc asks "does this sequence drive transcription?". **This is the same move as [the ABC page](papers/abc-crispri.md)'s central distinction between correlative and interventional evidence**, pushed one level earlier: CRISPRi supplies interventional evidence about *which gene* an element regulates, and MPRA supplies interventional evidence about *whether the sequence is an enhancer at all*. Using the second to predict the first is a natural and somewhat overdue combination.

⚠️ **What MPRA does not capture, and this must be stated.** The assay removes the element from its genomic context: no native chromatin, no native distance, no native promoter, no competition from other elements, usually episomal rather than integrated. So MPRA measures **autonomous, context-free regulatory potential**, which is related to but distinct from what the element does in the genome. An element with high MPRA activity may be inert in situ because it is closed, and one with low MPRA activity may function in the genome through a mechanism the assay cannot support. **MPRA activity is therefore a third kind of evidence, not a gold standard** — which is precisely why adding it to chromatin features helps rather than replacing them.

---

## 2. Why predicted rather than measured MPRA

(cite index="127-1">MPRALegNet-predicted log₂(RNA/DNA) values</cite> — the feature is a *model's prediction* of MPRA activity, not a measurement.

🧮 **The reason, and the trade-off it creates.** MPRAs are large but not genome-wide: a library covers thousands to hundreds of thousands of fragments in one or a few cell types, whereas enhancer–gene prediction needs a value for **every candidate element in every cell type of interest**. A sequence-to-MPRA model trained on measured libraries supplies that: it generalises the measurement to unmeasured sequence, exactly as a sequence-to-function model generalises assay tracks.

**The cost is a two-stage error cascade.** MPRabc's feature is the output of a model whose own accuracy is bounded, so errors in MPRALegNet propagate into MPRabc, and MPRabc cannot distinguish "this sequence has low regulatory potential" from "MPRALegNet mispredicted this sequence". **Two consequences for evaluation.** First, MPRabc's performance is partly a function of MPRALegNet's, so improving the upstream model should improve MPRabc — a testable prediction. Second, and more subtly, if MPRALegNet and the evaluation share training data or cell types, a correlation can arise that does not reflect biology; **the leakage question should be asked of the upstream model as well as the downstream one**, which is not a standard check.

⚖️ **Note the elegance of combining it with Sei.** The two added feature classes are different in kind: MPRALegNet predicts a **measured functional output**, while [Sei](papers/sei.md) predicts **regulatory class probabilities** from sequence, i.e. what *kind* of regulatory element the sequence resembles across 21,907 chromatin profiles. One says "how strongly does this drive transcription", the other says "what sort of element is this". Their errors should be substantially uncorrelated, which is why an ablation showing both contribute is plausible rather than surprising. **This is the same complementarity argument as [TxPert](papers/txpert.md)'s multiple knowledge graphs.**

---

## 3. The ablation, and why it matters more than the headline

(cite index="127-1">Ablation analyses demonstrate that both sequence-derived feature classes contribute to performance gains.</cite>

🧮 **Why this single sentence carries the paper.** The headline — (cite index="127-1">MPRabc outperforms existing enhancer–gene interaction prediction models</cite> — is a comparison against other methods, which depends on how those methods were configured, which features they had, and which benchmark was used. The ablation is internal: hold everything else fixed, remove one feature class, measure the drop. It establishes that **the gain comes from the new features specifically**, and not from retraining, a different feature-selection procedure, or a better-tuned model.

**Contrast with [Decima](papers/decima.md)**, which changes the output space, adds a gene mask, introduces a new loss and ensembles four models simultaneously, and therefore cannot attribute its improvement over Borzoi to any one of them. **A paper's ablation table is usually more informative than its comparison table**, because the comparison depends on choices made on behalf of competitors whereas the ablation depends only on choices made for itself — the same point as [AlphaFold 2](papers/alphafold2.md) §6, where removing templates proved more informative than any benchmark ranking.

⚖️ **What the ablation does not establish.** That the features are the *best* way to supply this information, or that MPRabc beats a properly tuned ABC with the same features added by a simpler route. The decisive additional arm is **ABC itself with the MPRA feature substituted for the H3K27ac term**, which would test whether the improvement needs a retrained model at all or whether it is simply a better activity definition dropped into the original formula. Given that ABC's formula is extremely simple and remains competitive with deep models, that arm is not a formality.

---

## 4. "Context-specific" is the claim

(cite index="127-1">MPRabc enabled more context-specific enhancer–gene regulatory interaction predictions.</cite>

🧮 **Why this is the right framing and a strong one.** The acknowledged weakness of ABC's practical deployment is that its contact term is frequently a **distance power law** rather than cell-type-specific Hi-C — and [as the ABC page argues](papers/abc-crispri.md), that it still works implies most usable contact information is distance, which is uncomfortable for the 3D-genome field but also means ABC's predictions are **less cell-type-specific than they appear**. Sequence-derived features do not obviously fix that, since sequence is identical across cell types.

**The resolution is that the added features interact with the cell-type-specific ones.** Sei's regulatory probabilities are per sequence class, and classes correspond to element types that are active in particular lineages; combined with cell-type-specific accessibility, a sequence that Sei classifies as a lineage-specific enhancer and that is *open in this cell type* is a much more confident call than either signal alone. **So the context-specificity comes from the conjunction, not from either feature in isolation** — which is why the claim is about context-specificity rather than about overall accuracy, and why it is more interesting than a headline AUPRC would be.

⚠️ **Which also means the evaluation must be stratified by cell type**, not pooled. A pooled improvement is compatible with better performance in one well-characterised cell type and none elsewhere, and context-specificity is precisely the thing a pooled metric cannot demonstrate.

---

## 5. Limitations

- **MPRA measures context-free regulatory potential**, not in-genome function: no native chromatin, distance, promoter or competition (§1).
- **The MPRA feature is predicted, not measured**, so errors cascade from MPRALegNet and leakage must be checked for the upstream model too (§2).
- **Sequence features cannot be cell-type-specific on their own**, so context-specificity depends on conjunction with chromatin features and must be demonstrated by stratified evaluation (§4).
- **The missing arm** is ABC with MPRA substituted for H3K27ac, which would test whether a retrained model is needed at all (§3).
- **Still no interventional validation of its own**: the benchmark is CRISPRi-derived enhancer–gene links, inheriting all of [their false-negative problems](papers/abc-crispri.md) — non-hits are unreliable negatives, so AUROC is the wrong metric and effect-size correlation among tested positives is better.
- **Cell-type coverage** of MPRA libraries is narrow, overwhelmingly K562 and a few other lines, so the upstream model's training distribution is narrow too.
- **No compatibility term**: like ABC, MPRabc treats an element's activity as intrinsic, which [HERMES](papers/hermes.md) §3 argues is wrong — an enhancer's effect may depend on the promoter class it acts on.
- **A 2026 preprint**, not peer-reviewed.

---

## 6. Exam-style questions

**Q1.** Why is ABC's activity term a proxy, and what does MPRA measure instead?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** ABC defines an element's activity as the geometric mean of an accessibility signal, from ATAC-seq or DNase, and the H3K27ac histone mark at that element. Both of these are measures of chromatin state rather than of function: accessibility indicates that the DNA is not tightly wrapped and therefore available to bind, and H3K27ac indicates the presence of a modification statistically associated with active enhancers, but neither establishes that the element drives transcription. The inference from open and marked to active is an association learned from the observation that known enhancers tend to be open and marked, and it fails in both directions, since many open and marked regions have no measurable regulatory effect while some functional elements carry only modest marks. A massively parallel reporter assay measures something different: the candidate sequence is synthesised, placed upstream of a minimal promoter driving a barcoded reporter, transfected as a pool, and both the input DNA and the output RNA are sequenced, so the ratio of RNA to DNA on a log scale is the transcriptional output that the sequence causes. That is a direct functional read-out rather than a chromatin correlate. The improvement is therefore conceptual and not merely empirical, since ABC asks whether an element looks active whereas the reporter assay asks whether the sequence drives transcription, and this is the same correlative-versus-interventional distinction that separates CRISPR interference evidence from chromatin correlation, pushed one level earlier: CRISPR interference establishes which gene an element regulates, while a reporter assay establishes whether the sequence is an enhancer at all.

**Grading keywords:** states ABC's activity as the geometric mean of accessibility and H3K27ac, both chromatin state not function (0.75); the open-and-marked inference is an association failing in both directions, with examples (0.5); describes the MPRA construct and that log2(RNA/DNA) is caused transcriptional output (0.75); frames it as the correlative-versus-interventional distinction pushed one level earlier (0.5).

</details>

**Q2.** Why is the MPRA feature predicted rather than measured, and what does that cost?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because reporter assays, though large, are not genome-wide: a library covers thousands to hundreds of thousands of fragments in one or a few cell types, whereas enhancer–gene prediction requires a value for every candidate element in every cell type of interest. A sequence-to-activity model trained on measured libraries, here MPRALegNet, supplies that by generalising the measurement to unmeasured sequence, in exactly the way a sequence-to-function model generalises assay tracks. The cost is a two-stage error cascade: MPRabc's feature is the output of a model whose own accuracy is bounded, so errors in the upstream model propagate into the downstream one, and MPRabc cannot distinguish a sequence with genuinely low regulatory potential from one the upstream model mispredicted. Two consequences for evaluation follow. First, MPRabc's performance is partly a function of MPRALegNet's, which yields the testable prediction that improving the upstream model should improve MPRabc, and makes the upstream model's accuracy a quantity that should be reported alongside. Second and more subtly, if MPRALegNet and the downstream evaluation share training data or cell types, a correlation can arise that does not reflect biology, so the leakage question must be asked of the upstream model as well as of the downstream one, which is not a standard check and is easy to omit. A further restriction is that reporter libraries are concentrated in a few cell lines, overwhelmingly K562, so the upstream model's training distribution is narrow and its predictions outside that distribution are correspondingly less reliable.

**Grading keywords:** libraries are not genome-wide while prediction needs every element in every cell type, so a sequence model generalises the measurement (0.75); the two-stage cascade means upstream errors propagate and are indistinguishable from true low activity (0.75); the testable prediction that improving the upstream model helps, and that its accuracy should be reported (0.5); leakage must be checked for the upstream model too, a non-standard check (0.5); narrow library cell-type coverage (0.25).

</details>

**Q3.** Why combine MPRA predictions with Sei probabilities rather than using one?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because the two features are different in kind and their errors should be substantially uncorrelated. The MPRALegNet-predicted log ratio of RNA to DNA estimates a measured functional output, answering how strongly a sequence drives transcription in a reporter context. Sei-derived regulatory probabilities instead express what kind of regulatory element a sequence resembles, having been produced by a model trained across roughly twenty-two thousand chromatin profiles and clustered into sequence classes, so the question it answers is what sort of element this is rather than how strongly it acts. A sequence could score highly on one and not the other: a strong autonomous driver that does not resemble any canonical element class, or a textbook lineage-specific enhancer whose autonomous reporter activity is weak because the assay cannot support its mechanism. Because the two are informative about different properties and derived from different training signals, combining them adds more than duplicating either, which is why the reported ablation showing that both sequence-derived feature classes contribute to performance gains is plausible rather than surprising. This is the same complementarity argument that TxPert makes for combining multiple knowledge graphs, where a curated database graph and an experimentally derived perturbation-effect map improve performance together because their blind spots differ, and the general principle is that ensembling features helps in proportion to how uncorrelated their errors are rather than to how good each is individually.

**Grading keywords:** MPRALegNet estimates functional output, how strongly a sequence drives transcription (0.5); Sei gives regulatory class probabilities from ~22,000 profiles, what kind of element it is (0.75); gives a concrete case where the two diverge (0.5); uncorrelated errors make the ablation result plausible, with the TxPert complementarity parallel and the general principle (0.75).

</details>

**Q4.** Why does the ablation matter more than the headline comparison?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because the two establish different things and only one is under the authors' sole control. The headline, that MPRabc outperforms existing enhancer–gene interaction prediction models, is a comparison against other methods, and it therefore depends on how those methods were configured, which features they were given, which benchmark was used and which metric was reported, all of which are choices made on competitors' behalf and which the competitors might contest. The ablation is internal: everything is held fixed, one feature class is removed, and the drop is measured, which establishes that the gain comes from the new features specifically rather than from retraining, from a different feature-selection procedure, or from better hyperparameter tuning. That attribution is what makes the paper's claim a claim about an idea rather than about an implementation. The contrast with Decima is instructive, since Decima changes its output space, adds a gene mask, introduces a new two-part loss and ensembles four models simultaneously, so its improvement over Borzoi cannot be attributed to any one of those changes. The same lesson appears in AlphaFold 2, where the ablation table proved more informative than any benchmark ranking, since discovering that removing templates cost little established that the method was not homology modelling with extra steps. What the ablation does not establish is that these features are the best way to supply the information, or that MPRabc beats a properly tuned activity-by-contact model with the same features added by a simpler route; the decisive missing arm is ABC with the reporter-derived activity substituted for its H3K27ac term, which would test whether a retrained model is needed at all, and given that ABC's formula is extremely simple yet remains competitive with deep models, that arm is not a formality.

**Grading keywords:** the comparison depends on competitors' configuration, features, benchmark and metric, all chosen on their behalf (0.75); the ablation holds everything fixed and attributes the gain to the features rather than to retraining or tuning (0.75); the Decima contrast of four simultaneous changes, and the AlphaFold 2 template lesson (0.5); the missing arm, ABC with MPRA substituted for H3K27ac, and why it is not a formality (0.75).

</details>

**Q5.** What does MPRA fail to capture, and why does that make it a third kind of evidence?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A reporter assay removes the element from its genomic context. There is no native chromatin, so an element that is closed in situ is nevertheless tested as naked accessible DNA; no native distance, since the fragment sits immediately upstream of the reporter rather than hundreds of kilobases from its target; no native promoter, since a minimal promoter replaces the real one, which matters especially if enhancer–promoter compatibility is real as HERMES's distilled couplings suggest; no competition from the other elements that would normally contend for the same promoter, which is precisely what ABC's neighbourhood normalisation encodes; and the construct is usually episomal rather than integrated, so it lacks the chromatin environment entirely. What the assay therefore measures is autonomous, context-free regulatory potential, which is related to but distinct from what the element does in the genome. An element with high reporter activity may be completely inert in situ because it is never accessible, and an element with low reporter activity may function in the genome through a mechanism the assay cannot support, such as one requiring a specific promoter partner or a particular chromatin context. Consequently reporter activity is a third kind of evidence alongside chromatin correlates and CRISPR interference perturbation, rather than a gold standard that supersedes them, and this is exactly why adding it to chromatin features improves prediction rather than replacing them: the chromatin features say whether the element is available in this cell type and the reporter feature says whether the sequence can act if it is, so the conjunction is more informative than either.

**Grading keywords:** names at least four removed contextual factors, chromatin, distance, promoter, competition, episomal status (0.75); notes the promoter point connects to compatibility and the competition point to ABC's normalisation (0.5); it measures autonomous context-free potential, with divergent cases in both directions (0.75); hence a third kind of evidence, which is why it supplements rather than replaces chromatin features (0.5).

</details>

**Q6.** Why is "context-specific" the claim rather than raw accuracy?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because it identifies the weakness the new features actually address. The acknowledged weakness of ABC in practice is that its contact term is frequently a power-law function of genomic distance rather than cell-type-specific Hi-C, and the fact that this substitution works reasonably well implies that most of the usable contact information is distance, which in turn means ABC's predictions are considerably less cell-type-specific than they appear. Sequence-derived features do not obviously repair that, since sequence is identical in every cell type and therefore cannot by itself distinguish contexts. The resolution is that the added features acquire context-specificity by interacting with the features that already have it: Sei's regulatory probabilities are defined per sequence class and those classes correspond to element types active in particular lineages, so a sequence classified as a lineage-specific enhancer which is also observed to be open in this particular cell type is a far more confident call than either signal alone would support. Context-specificity therefore arises from the conjunction rather than from either feature in isolation, which is why the paper claims improved context-specific prediction rather than simply improved accuracy, and why that is the more interesting claim. It also carries an evaluation requirement: the assessment must be stratified by cell type rather than pooled, because a pooled improvement is entirely compatible with better performance in one well-characterised cell type and none elsewhere, and context-specificity is precisely the property that a pooled metric cannot demonstrate.

**Grading keywords:** ABC's contact term is often a distance power law, implying its predictions are less cell-type-specific than they appear (0.75); sequence is identical across cell types so sequence features cannot supply specificity alone (0.5); specificity arises from conjunction with cell-type-specific accessibility, via Sei's lineage-associated classes (0.75); hence stratified rather than pooled evaluation is required (0.5).

</details>

**Q7.** What benchmark does MPRabc use, and what is wrong with it?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Like every enhancer–gene prediction method, it is evaluated against links derived from CRISPR interference screens, which are the field's interventional ground truth because silencing an element with catalytically dead Cas9 fused to a KRAB repressor domain and measuring the change in a gene's expression yields a causal effect size rather than a correlation. The problem is the negatives. A screen reports as hits those elements whose perturbation produced a statistically significant change, and benchmarks then treat everything else as a negative, but a non-hit can arise for many reasons other than the element not being an enhancer: the effect may have been real but below detection, the guides may have been inefficient or the element inaccessible to the fusion protein, the gene may be buffered, the element may act redundantly as a shadow enhancer, or it may act only in an unassayed condition. A model that correctly predicts such an element is therefore penalised for being right. The consequence for metrics is that any measure depending heavily on the negative set is unreliable, so the area under the receiver operating characteristic curve is particularly vulnerable because its false-positive rate is computed over exactly that unreliable set, while the area under the precision–recall curve is somewhat better since precision at high recall is dominated by positives. The most defensible choice is to report the correlation between predicted and measured effect sizes among tested elements with a quantitative measurement, which avoids the negative set entirely. Results should also be stratified by distance to the transcription start site, since the open question is distal regulation and an aggregate is dominated by proximal elements, and the activity-by-contact model must appear as a baseline on the same data.

**Grading keywords:** CRISPRi links as interventional ground truth, with the dCas9-KRAB mechanism (0.5); lists at least four reasons a true enhancer can be a non-hit, so negatives are unreliable and correct predictions are penalised (0.75); AUROC is most vulnerable since FPR uses the negative set; AUPRC better; effect-size correlation among positives best (0.75); stratify by distance and include ABC as a baseline (0.5).

</details>

**Q8.** How does MPRabc relate to HERMES, and what does each lack?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Both are 2026 attempts to improve on the activity-by-contact framework, and they attack it from opposite ends. MPRabc keeps the feature-based framework and improves the features, replacing a chromatin proxy for activity with a sequence model's prediction of measured reporter output together with regulatory class probabilities; its contribution is about the input. HERMES trains a sequence-to-function model and then distils it into a linear rulebook whose terms are a basal transcription frequency, enhancer contributions within an insulator-bounded domain, and a pairwise coupling matrix between promoter and enhancer sequence classes; its contribution is about the functional form. What each lacks is the other's strength. MPRabc retains ABC's assumption that an element's activity is intrinsic, so an enhancer has a strength that is apportioned among promoters, which is precisely what HERMES's compatibility matrix contradicts by showing that the same enhancer class can couple positively to one promoter class and negatively to another, with couplings of plus and minus roughly zero point zero one seven; if compatibility is real then no amount of improvement to an intrinsic activity feature can capture it. HERMES, conversely, has no measured functional input at all, since it was trained only on native reference sequences and its activity notion is whatever the network inferred, and the authors state that variant effects, CRISPR-perturbed sequences and synthetic regulatory sequences were not evaluated; its rulebook is therefore a hypothesis about regulation rather than a validated account. The natural synthesis is to add a compatibility term to a feature-based model and to supply reporter-derived activity as an input to the distilled rule, and the test that would adjudicate between them is a CRISPR interference benchmark on the same element–gene pairs with an ABC baseline, which neither paper reports.

**Grading keywords:** MPRabc improves the input features while HERMES changes the functional form by distillation, describing each correctly (0.75); MPRabc retains intrinsic activity, which HERMES's compatibility matrix contradicts, citing the sign-flip magnitudes (0.75); HERMES has no measured functional input and no variant or CRISPR evaluation (0.5); the synthesis and the adjudicating CRISPRi benchmark with an ABC baseline (0.5).

</details>

**Q9.** Design the experiment that would establish MPRabc's features are the right fix.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The claim is that replacing a chromatin proxy for activity with sequence-derived functional measurements improves enhancer–gene prediction, so the design must isolate the activity definition while holding the rest of the framework fixed. The decisive arm is the activity-by-contact formula itself with its H3K27ac term replaced by the reporter-derived activity prediction, and nothing else changed, since if that simple substitution captures most of the gain then the retrained model is unnecessary and the contribution is a better activity definition rather than a new method; ABC's formula is simple and remains competitive with deep models, so this is a serious possibility rather than a formality. Alongside it I would run the original ABC, MPRabc with each added feature class removed in turn as the paper already does, and a version using directly measured rather than predicted reporter values on the subset of elements where a library exists, which would bound how much of the error comes from the upstream model and test the prediction that improving MPRALegNet improves MPRabc. Evaluation would use CRISPR interference effect-size correlation among tested elements rather than classification metrics, because screen negatives are unreliable, and would be stratified by distance to the transcription start site, since distal regulation is the open question, and stratified by cell type, since context-specificity is the actual claim and a pooled figure cannot demonstrate it. I would verify that neither MPRabc's nor MPRALegNet's training data overlap the evaluation elements or cell types, since the upstream leakage check is non-standard and easy to omit. Finally I would test the framework's unexamined assumption by selecting element–gene pairs where HERMES predicts opposite-signed couplings and asking whether MPRabc, which has no compatibility term, systematically mispredicts them, since that would identify the next limitation rather than merely confirming this one.

**Grading keywords:** the decisive arm is ABC with MPRA substituted for H3K27ac and nothing else changed, given ABC's simplicity and competitiveness (0.75); companion arms, original ABC, per-feature ablation, and measured rather than predicted MPRA to bound upstream error (0.75); CRISPRi effect-size correlation among positives, stratified by distance and by cell type for the specificity claim (0.75); leakage checks for both models including the upstream one (0.5); test the intrinsic-activity assumption on HERMES's opposite-signed pairs (0.5).

</details>

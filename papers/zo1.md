# Zo-1: Retrieval, Not Pretraining

**Paper:** "Retrieval, not pretraining: Zo-1 sets the state of the art in single-cell perturbation prediction." [arXiv:2612.04139](https://arxiv.org/abs/2612.04139) (December 2026).
**Lecture link:** L12 — the **current state of the art**, and an argument that the foundation-model programme in perturbation prediction has not paid off. Read with [State](papers/state.md), [GEARS](papers/gears.md), [the Virtual Cell Challenge](papers/virtual-cell-challenge.md), [the linear-baselines paper](papers/perturbation-baselines.md).
**Keywords:** Zo-1, retrieval, kernel, closed-form operator, rescaling, recentred flow, no pretraining, Pearson delta, perturbation-referenced delta, cross-context transfer, Tahoe-100M, Systema, scPerturBench, paired bootstrap, Holm correction, DE recall, reliability head

**2026:** [the low-rank decoder bottleneck](papers/low-rank-bottleneck.md) — the mechanism behind this result · [TxPert](papers/txpert.md).


> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Input** | A query context (cell line / cell type) + a perturbation, **plus a corpus of measured perturbation responses** — the corpus is part of the model, not of its training |
> | **Mechanism** | (cite index="74-1">A kernel retrieves measured responses to related perturbations, and a 0.52 M-parameter operator, fitted in closed form on a CPU in about six seconds, carries them into the query context. A recentred flow adds cell-level shape without changing the mean, and a decoder produces counts. The authors call it "retrieval and rescaling".</cite> |
> | **Output** | Predicted single-cell counts after the perturbation in the query context |
> | **Parameters** | **0.52 million** — roughly four orders of magnitude below the frontier models it beats |
> | **Training** | **None**, in the pretraining sense. The operator is fitted in closed form at query time. |

> **TL;DR.** [State](papers/state.md) trained on over 100 million perturbed cells and claimed to be the first model to beat simple linear baselines. Zo-1 keeps **no pretraining corpus at all**: it looks up measured responses to similar perturbations and rescales them into the target context with a half-million-parameter operator fitted **in closed form, on a CPU, in six seconds** — and reports beating State on most comparisons. (cite index="74-2">It wins 86 of 92 paired comparisons on cross-context genetic transfer, leads both of State's arms on every line in Tahoe-100M chemical transport (32 of 42 and 35 of 42 comparisons), and reaches a pooled Pearson Δ of 0.756 on zero-shot cell lines against State's 0.597.</cite> The claim is not that deep models are useless but that **what they learned is largely recoverable by looking up similar perturbations.**

> **🧭 EXAM USE.** Four things. (1) **What "retrieval and rescaling" means mechanically** — the three components and what each contributes. (2) **Why this result reframes the field**: if retrieval matches a 100 M-cell model, the content is in the data, not the weights. (3) **Where retrieval must fail** — the structural ceiling, which is the honest counter-argument. (4) **The statistical methodology** — paired bootstrapping with multiple-testing correction, which is the standard this literature was previously missing.

---

## 1. The three components

🧮 **(a) The kernel: retrieval.** Given a query perturbation, find measured responses to *related* perturbations. The similarity measure is the whole game — relatedness might be defined by shared pathway, by correlation of measured effects, or by gene-embedding distance. **This is where any biological knowledge enters the model**, and it enters as a similarity function rather than as learned weights.

🧮 **(b) The closed-form operator: rescaling.** A response measured in cell line A is not the response in cell line B — the same knockdown has different magnitude and partly different direction depending on what the cell expresses. The operator transports the retrieved response into the query context. That it is **fitted in closed form** means it is the solution of a least-squares-type problem with an analytic optimum, so there is no gradient descent, no learning rate, no seed variance, and no overfitting in the usual sense. Six seconds on a CPU is not a marketing point: **a method with an analytic solution has no training dynamics to go wrong**, which is a genuine robustness property.

🧮 **(c) The recentred flow: shape without mean.** (cite index="74-1">A recentred flow adds cell-level shape without changing the mean.</cite> This is the subtle part. The retrieved-and-rescaled response gives a *mean* shift. But a real perturbation produces a **distribution** of single-cell responses, and a model that emits only the mean cannot match the observed spread — which is exactly what [State](papers/state.md)'s set-level attention was designed to capture. A normalising flow adds that per-cell variation while being constrained to leave the mean untouched, so the two parts are **separable by construction**: retrieval sets the mean, the flow sets the shape. The design decision is to refuse to let a generative component silently alter the quantity the evaluation is about.

⚖️ **Why that separation matters for evaluation.** Metrics in this field are mostly about the mean shift (Pearson Δ and its variants), so a model whose generative part could move the mean would have its headline metric contaminated by its distributional modelling. Constraining the flow to be mean-preserving means improvements in shape cannot flatter the mean metrics. **This is the kind of design choice that signals the authors understood the benchmark's failure modes** — compare the [Delta Gap](papers/virtual-cell-challenge.md) critique.

---

## 2. The results

| Comparison | Zo-1 vs State |
|---|---|
| **Cross-context genetic transfer** | (cite index="74-2">86 of 92 paired comparisons</cite>; (cite index="74-5">HepG2 Pearson Δ 0.502 vs 0.371</cite> |
| **Tahoe-100M chemical transport** | (cite index="74-2">Leads both State arms on every line: 32 of 42 and 35 of 42</cite>; (cite index="74-5">HepG2/C3A Pearson Δ 0.925 vs 0.909 (gene) and 0.900 (embed)</cite> |
| **Zero-shot cell lines** | (cite index="74-2">Pooled Pearson Δ 0.756 vs 0.597</cite> |
| **Unseen single perturbations (Systema)** | (cite index="74-3">Improves on the best published value in 14 of 16 columns</cite>; (cite index="74-5">RPE1 Pearson Δ_pert 0.391 vs 0.19 for GEARS; K562 0.309 vs 0.06</cite> |

(cite index="74-4">Metrics are paired per perturbation and bootstrapped 10,000 times, with Holm correction for multiple tests.</cite>

⚖️ **Why the methodology deserves as much attention as the numbers.** Three features make this a stronger evidential standard than the field's norm. **Paired per perturbation**: comparing a difference computed for each perturbation separately, rather than comparing two aggregate scores, which is what the Delta Gap critique demands. **Bootstrapped 10,000 times**: giving uncertainty on the comparison, so "86 of 92" is a count of comparisons with uncertainty attached rather than a count of favourable aggregates. **Holm correction**: because many cell lines and metrics are tested, and without correction some wins are expected by chance. A reader should hold any competing paper to the same standard.

⚠️ **Note the Systema margins carefully.** On RPE1, 0.391 against GEARS's 0.19 is roughly a doubling; on K562, 0.309 against 0.06 is a fivefold difference. These are large — but they are on **Pearson Δ_pert**, the perturbation-referenced metric that removes the predict-the-mean degeneracy, which is precisely the metric on which previously published models score poorly. **The gap is therefore partly a statement about how little of the earlier reported performance was perturbation-specific**, which is the Delta Gap argument made quantitative.

---

## 3. The reframing

🧮 **The argument in full, because this is the examinable core.** State was trained on over 100 million perturbed cells across 70 cell lines. Zo-1 has no pretraining corpus and half a million parameters, fitted analytically in six seconds. If Zo-1 matches or beats State, then the information State's weights encode is substantially **recoverable by looking up similar perturbations and rescaling**. Three consequences follow:

1. **The artefact of value may be the atlas, not the model.** If retrieval over measured responses is competitive, the right thing to build and share is a **well-curated, queryable perturbation atlas** rather than a set of weights — which incidentally is what Arc also built, and arguably its more durable contribution.
2. **Scale was spent on the wrong axis.** (cite index="74-7">The authors' argument is narrower than "pretraining is useless": scale has improved representation quality more reliably than perturbation accuracy, and the field needs better ways to embed cellular context.</cite> So the bottleneck is not the size of the model but how the *query context* is represented — which is also why cross-context transfer is where the comparisons are most lopsided.
3. **Benchmarks permitting external data get retrieval for free.** [The Virtual Cell Challenge](papers/virtual-cell-challenge.md) explicitly permits public or proprietary data, which makes retrieval a legitimate strategy; a competition that allows it is, in effect, measuring systems rather than architectures.

⚖️ **This is the third independent convergence on the same confound.** [GET](papers/get.md)'s nearest-training-cell-type baseline reaches 0.83 against the model's 0.94; [the zero-shot scFM evaluation](papers/scfm-zeroshot.md) found highly variable gene selection beating frozen foundation-model embeddings; and [the linear-baselines paper](papers/perturbation-baselines.md) found linear models matching deep ones. **In each case a cheap mechanism recovers most of an expensive model's performance.** Being able to state that pattern, and name the three instances, is worth more than any individual number.

---

## 4. Where retrieval must fail

⚖️ **The honest counter-argument, which a good answer must give.** Retrieval has a structural ceiling that a trained model does not: **it cannot answer about a perturbation with no measured relatives.** If the kernel finds nothing similar, there is nothing to rescale. And that is precisely the case for which prediction is wanted — the reason to build a model at all is to prioritise perturbations nobody has measured. So the comparison's fairness depends on how related test perturbations are to the corpus, which is why any benchmark should report **relatedness of each test perturbation to all available data** as a stratification, with the no-close-relatives stratum as the decisive one.

⚠️ **And the authors' own caveats.** (cite index="74-9">Zo-1 under-calls differential expression and loses DE recall on every Tahoe line. The reliability head does not rank well on the Tahoe split (ρ = 0.154). The scPerturBench comparisons are not a leadership claim because the published methods were not re-run.</cite>

🧮 **Why under-calling DE is a real and predictable weakness.** Retrieval-and-rescaling transports a measured response and the rescaling shrinks it toward the query context; shrinkage is conservative, so effects are attenuated and fewer genes pass a differential-expression threshold. **A model that systematically under-calls DE is poorly suited to the use case of nominating which genes changed**, even while leading on correlation metrics — which is exactly why multiple metrics must be reported and why a single leaderboard would mislead. The low reliability-head correlation compounds this: the model does not reliably know which of its own predictions to trust, which matters because the practical value of a prioritisation tool depends on calibration.

---

## 5. Limitations

- **Cannot extrapolate** to perturbations with no measured relatives — the structural ceiling (§4).
- **Under-calls differential expression** and loses DE recall on every Tahoe line (§4).
- **Reliability head is poorly ranked** (ρ = 0.154 on the Tahoe split), so self-assessment is weak.
- **scPerturBench comparisons are not a leadership claim** by the authors' own statement, since published methods were not re-run.
- **The kernel's similarity measure is where biology enters** and is a design choice that determines everything; a poor similarity gives poor retrieval, and its sensitivity should be reported.
- **Corpus dependence**: performance depends on what has been measured, so results are not portable to a setting with a smaller corpus, and the method's effective "training set" is whatever the user can assemble.
- **Cell lines**, as with every model in this area; transfer to primary cells or tissue is untested.
- **A December 2026 preprint** — not yet peer-reviewed, and the comparisons are the authors' own.

---

## 6. Exam-style questions

**Q1.** Describe Zo-1's three components and what each contributes.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The first component is a kernel that performs retrieval: given a query perturbation, it finds measured responses to related perturbations, and the similarity measure defining relatedness is where any biological knowledge enters the model, entering as a similarity function rather than as learned weights. The second is a closed-form operator of about half a million parameters that performs rescaling, transporting the retrieved response into the query context; this is necessary because a response measured in one cell line is not the response in another, since the same knockdown differs in magnitude and partly in direction depending on what the cell expresses. That the operator is fitted in closed form means it is the analytic solution of a least-squares-type problem, so there is no gradient descent, no learning rate, no seed variance and no overfitting in the usual sense, and the reported six seconds on a central processing unit reflects a genuine robustness property rather than being a marketing point, namely that a method with an analytic solution has no training dynamics to go wrong. The third is a recentred normalising flow that adds cell-level shape without changing the mean: a retrieved and rescaled response supplies only a mean shift, whereas a real perturbation produces a distribution of single-cell responses, and the flow adds that per-cell variation while being constrained to leave the mean untouched. The authors summarise the whole as retrieval and rescaling, and a decoder finally produces counts.

**Grading keywords:** kernel retrieval of related measured responses, with the similarity measure as the entry point for biology (0.75); a 0.52 M-parameter closed-form operator rescaling into the query context, needed because responses differ by cell line (0.75); closed form means an analytic optimum, hence no training dynamics, seeds or overfitting (0.5); a recentred flow adding per-cell shape while preserving the mean, because responses are distributional (0.75).

</details>

**Q2.** Why is the flow constrained to preserve the mean?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because the mean shift and the distributional shape are different quantities answering to different parts of the model, and the evaluation metrics in this field are almost entirely about the mean. Retrieval and rescaling produce the mean shift; the flow is responsible only for the spread and shape of single-cell responses around it. If the flow were allowed to alter the mean, then any improvement in distributional modelling could change the headline correlation metrics, so the contribution of the generative component would be confounded with the contribution of retrieval, and an apparent gain on Pearson delta might reflect the flow nudging the mean rather than better retrieval. Constraining the flow to be mean-preserving makes the two parts separable by construction, so that the mean metrics test retrieval and rescaling alone and the distributional quality can be assessed separately. More generally this is a design choice that signals the authors understood the benchmark's failure modes, since the central known pathology of this literature is that metrics reward capturing a shared average response, and a model whose generative component could quietly shift the mean would be exposed to exactly that pathology. It also connects to why State introduced set-level attention in the first place, namely that a perturbation produces a distribution rather than a single response and a one-cell-to-one-cell mapping can represent only the mean; Zo-1 accepts that argument but handles the two aspects with separate, non-interfering machinery.

**Grading keywords:** mean and shape are distinct quantities, and the metrics are about the mean (0.75); an unconstrained flow would confound generative modelling with retrieval and could flatter mean metrics (0.75); constraining it makes the parts separable so each is assessed independently (0.5); links to the known metric pathology and to State's set-level motivation (0.5).

</details>

**Q3.** State the headline comparisons and the statistical methodology.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** On cross-context genetic transfer Zo-1 beats State in eighty-six of ninety-two paired comparisons, with a HepG2 Pearson delta of zero point five zero two against zero point three seven one. On Tahoe-100M chemical transport it leads both of State's arms on every cell line, winning thirty-two of forty-two and thirty-five of forty-two comparisons, with HepG2 and C3A Pearson deltas of zero point nine two five against State's zero point nine zero nine in the gene arm and zero point nine zero zero in the embedding arm. On zero-shot cell lines the pooled Pearson delta is zero point seven five six against zero point five nine seven. On unseen single perturbations in Systema it improves on the best published value in fourteen of sixteen columns, with a perturbation-referenced Pearson delta of zero point three nine one on RPE1 against zero point one nine for GEARS, and zero point three zero nine on K562 against zero point zero six. The methodology is stronger than the field's norm in three respects: metrics are paired per perturbation rather than compared as aggregate scores, which is what the Delta Gap critique demands; they are bootstrapped ten thousand times, so the comparison carries uncertainty and a count such as eighty-six of ninety-two refers to comparisons with uncertainty attached; and Holm correction is applied because many cell lines and metrics are tested, without which some wins would be expected by chance. Any competing paper should be held to the same standard.

**Grading keywords:** the four comparison families with correct figures (0.75); paired per perturbation rather than aggregate, per the Delta Gap demand (0.5); 10,000 bootstraps giving uncertainty on the comparison (0.5); Holm correction for multiple cell lines and metrics (0.5).

</details>

**Q4.** Why does this result reframe the field?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because of the asymmetry between the two models. State was trained on over one hundred million perturbed cells across seventy cell lines; Zo-1 has no pretraining corpus and about half a million parameters fitted analytically in six seconds on a central processing unit. If Zo-1 matches or beats it, then the information encoded in State's weights is substantially recoverable by looking up similar perturbations and rescaling them, and three consequences follow. First, the artefact of value may be the atlas rather than the model: if retrieval over measured responses is competitive, then the right thing to build and share is a well-curated, queryable perturbation atlas rather than a set of weights, which is incidentally also something Arc built and arguably its more durable contribution. Second, scale was spent on the wrong axis, and the authors put this precisely, arguing not that pretraining is useless but that scale has improved representation quality more reliably than perturbation accuracy and that the field needs better ways to embed cellular context; that the comparisons are most lopsided on cross-context transfer is consistent with context representation being the actual bottleneck. Third, benchmarks that permit external data obtain retrieval for free, and since the Virtual Cell Challenge explicitly permits public or proprietary data, such a competition measures systems rather than architectures. The broader significance is that this is the third independent convergence on the same confound, alongside GET's nearest-training-cell-type baseline reaching zero point eight three against its model's zero point nine four, and the zero-shot evaluation finding highly variable gene selection beating frozen foundation-model embeddings: in each case a cheap mechanism recovers most of an expensive model's performance.

**Grading keywords:** states the asymmetry, 100 M cells versus 0.52 M parameters fitted in 6 s (0.5); the atlas rather than the weights may be the valuable artefact (0.75); the authors' narrower claim, representation quality improved but not perturbation accuracy, with context embedding as the bottleneck, consistent with cross-context being most lopsided (0.75); benchmarks permitting external data get retrieval free, so they measure systems (0.5); the three-way convergence with GET and the scFM zero-shot findings (0.5).

</details>

**Q5.** Where must retrieval fail, and what does that imply for benchmarking?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Retrieval has a structural ceiling that a trained model does not: it cannot answer about a perturbation with no measured relatives, because if the kernel finds nothing similar there is nothing to rescale. That case is precisely the one for which prediction is wanted, since the reason to build a model at all is to prioritise perturbations nobody has measured, and the combinatorial arithmetic — roughly two hundred million gene pairs against at most a hundred thousand measured perturbations — means the overwhelming majority of the space has no close measured relative. It follows that the fairness of any comparison between a retrieval method and a trained model depends entirely on how related the test perturbations are to the available corpus, and that a benchmark which does not control for this is not testing what it appears to test. The implication is that relatedness should be reported as an explicit stratification: for each test perturbation, how many closely related perturbations exist in all available public and proprietary data, with results reported separately for the stratum having no close relatives, and that stratum treated as the headline rather than as a supplementary analysis. Without it, a leaderboard permitting external data will tend to be won by whoever assembles the best retrieval corpus, which is a legitimate engineering achievement but not evidence about modelling. This also sets up the correct reading of the current situation, which is that retrieval wins where measurement is dense and the question of what happens where it is sparse remains open.

**Grading keywords:** retrieval cannot answer without measured relatives, since there is nothing to rescale (0.75); that is the case prediction is for, with the combinatorial arithmetic (0.75); fairness depends on test-to-corpus relatedness, so a benchmark not controlling it misleads (0.5); relatedness as an explicit stratification with the no-close-relatives stratum as headline (0.75).

</details>

**Q6.** Why does Zo-1 under-call differential expression, and why does it matter?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It under-calls differential expression because of what rescaling does. The method transports a response measured in one context into another, and the rescaling operator shrinks that response toward the query context; shrinkage is a conservative operation, so transported effects are attenuated relative to the truth and consequently fewer genes exceed any given differential-expression threshold. This is a predictable consequence of the design rather than an implementation defect, and the authors report it honestly, noting that the model loses differential-expression recall on every Tahoe cell line. It matters because it is a mismatch between what the model is good at and what it would be used for: a leading position on correlation metrics means the model ranks genes well and captures the overall direction and magnitude pattern of a response, but the practical question a biologist asks is which genes changed, and a model that systematically declares too few is poorly suited to that use even while leading the leaderboard. The problem is compounded by the reliability head ranking poorly on the Tahoe split, with a correlation of about zero point one five, meaning the model does not reliably know which of its own predictions to trust; for a tool whose purpose is prioritising experiments, calibration of self-assessment is close to as important as accuracy, because the user needs to know where to stop trusting it. Together these are the clearest illustration of why multiple complementary metrics must be reported and why a single-number leaderboard would actively mislead.

**Grading keywords:** rescaling shrinks transported effects, so attenuation means fewer genes pass a DE threshold, a design consequence not a defect (0.75); honestly reported, with DE recall lost on every Tahoe line (0.25); the mismatch between correlation leadership and the which-genes-changed use case (0.75); the poorly ranked reliability head and why calibration matters for a prioritisation tool (0.5); hence multiple metrics and the inadequacy of a single leaderboard (0.25).

</details>

**Q7.** What is the significance of the operator being fitted in closed form?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A closed-form fit means the operator is the analytic solution of its optimisation problem, typically of least-squares type, rather than being approached iteratively by gradient descent. Several consequences follow and they are more substantive than the headline speed. There are no training dynamics, so there is no learning rate, no schedule, no early-stopping criterion and no seed-to-seed variance, which removes an entire category of irreproducibility that affects every deep model in this area and which is one reason published comparisons have been difficult to replicate. There is no overfitting in the usual sense, since the solution is determined rather than searched for, so the usual apparatus of validation splits for hyperparameter selection is largely unnecessary and the risk of implicitly tuning on the test set through repeated experimentation is much reduced. Practically, a fit taking about six seconds on a central processing unit means the method can be refitted per query and per context rather than trained once and deployed, so it adapts to whatever corpus is available at the time of asking, and it can be run by anyone without specialised hardware, which matters given that several frontier models in this area have unreleased or non-commercially licensed weights. The deeper point for an exam answer is that the comparison between Zo-1 and a frontier model is not merely about accuracy but about what kind of artefact each is: one is a set of weights that must be trusted and cannot be interrogated, the other is a procedure whose every step has an analytic description.

**Grading keywords:** closed form means an analytic optimum rather than iterative search (0.5); no learning rate, schedule or seed variance, removing a source of irreproducibility (0.75); no overfitting in the usual sense, reducing implicit test-set tuning (0.5); refittable per query on a CPU, accessible given others' unreleased or restricted weights (0.5); the artefact contrast, weights to trust versus an analytically describable procedure (0.5).

</details>

**Q8.** How should State's authors respond?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The strongest available response is not to dispute the numbers but to contest the regime in which they were obtained, and there are three defensible moves. First, demand stratification by relatedness: since retrieval cannot function without measured relatives, State should ask for results restricted to test perturbations and contexts having no close relatives in any public corpus, and should argue that this stratum is where a trained model earns its keep; if the gap narrows or reverses there, the reframing is substantially blunted. Second, point to the metric profile rather than the aggregate: Zo-1 under-calls differential expression and loses recall on every Tahoe line, and its reliability head ranks poorly, so State can argue it is better on the quantities a user actually needs, namely which genes changed and how much to trust each prediction. Third, accept the narrow version of the critique and redirect, since the authors of Zo-1 themselves say the field needs better ways to embed cellular context rather than that pretraining is useless; State's own evidence is consistent with this, as its gene-space arm slightly beat its embedding arm on Tahoe, so the productive response is to concede that the representation half has not demonstrated value and to work on context embedding. What would not be a good response is to re-run the comparison on a benchmark of its own choosing, or to object that Zo-1's scPerturBench comparisons are not a leadership claim, since the authors already state that themselves. The honest overall position is that both papers are evidence about the same thing: dense measurement plus a simple transport beats learned representation where measurement is dense, and nobody has yet shown what happens where it is sparse.

**Grading keywords:** contest the regime, demanding stratification by relatedness with the no-relatives stratum as decisive (0.75); point to the metric profile, DE under-calling and poor reliability ranking (0.75); accept the narrow critique and redirect to context embedding, consistent with State's gene arm beating its embed arm (0.75); rejects weak responses, cherry-picked benchmarks or objections the authors pre-empted (0.5).

</details>

**Q9.** Design the experiment that would settle whether pretraining adds anything here.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The decisive variable is relatedness between test perturbations and all available measured data, so the design must make it the primary axis rather than a covariate. I would assemble a single evaluation corpus pooling all public perturbation data, compute for every candidate test perturbation and context a relatedness score to the remainder under a fixed, pre-registered similarity, and partition the test set into strata from densely to sparsely related, including a stratum with no close relatives at all. Every arm would be evaluated on every stratum: a train-mean predictor, a ridge model on perturbation features, Zo-1, State in both its gene and embedding arms, State with randomly initialised weights fine-tuned identically to separate pretraining from architecture, and State with its retrieval-accessible corpus removed from fine-tuning so that it cannot implicitly retrieve. Metrics would be paired per perturbation, bootstrapped and Holm-corrected as Zo-1 does, and would include perturbation-referenced Pearson delta, a discrimination score, differential-expression recall and direction accuracy, and a calibration assessment of each model's own reliability estimate, since no single metric covers the use case and since the Zo-1 and State profiles differ across them. The pre-registered prediction that makes this a real test is that retrieval should degrade monotonically with decreasing relatedness while a model that has learned generalisable perturbation biology should degrade more slowly; if both degrade identically, pretraining has added nothing beyond retrieval, and if the trained model holds up in the sparse stratum, it has. I would additionally verify that the evaluation perturbations are absent from every model's pretraining corpus, which for proprietary corpora requires a declaration, and would report compute and licence status for each arm, since a result obtained with unreleased weights cannot be independently checked.

**Grading keywords:** makes relatedness the primary stratification under a pre-registered similarity, with a no-close-relatives stratum (0.75); the arm list including random-initialisation State and corpus-removed State to separate pretraining from retrieval (0.75); paired bootstrapped Holm-corrected metrics spanning Δ_pert, discrimination, DE recall and calibration (0.75); the pre-registered differential-degradation prediction as the actual test (0.75); corpus-overlap declarations and reporting of compute and licence (0.25).

</details>

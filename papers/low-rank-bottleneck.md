# The Low-Rank Decoder Bottleneck: Why Perturbation Models Plateau

**Paper:** "A low-rank decoder bottleneck bounds reliability in foundation-model perturbation prediction." [arXiv:2611.05849](https://arxiv.org/abs/2611.05849) (November 2026). **A 2026 preprint — verify details before quoting.**
**Lecture link:** L12 — the **mechanistic explanation** for everything else in this block. Read after [State](papers/state.md), [Zo-1](papers/zo1.md), [TxPert](papers/txpert.md) and [the Virtual Cell Challenge](papers/virtual-cell-challenge.md): this paper opens the model up and shows *why* those results came out as they did.
**Keywords:** low-rank bottleneck, decoder, attention rank, State Transition, ST decoder, encoder-side versus decoder-side, reliability, per-prediction reliability, perturbation discrimination correlation, PDC, cosine distance to nearest training response, fixed subspace, scGPT, SE-600M, Tahoe-x1, prioritisation, calibration

> **🔑 WHAT IT STUDIES (not a new model)**
>
> | | Specification |
> |---|---|
> | **Object** | The **State Transition (ST) decoder** — the component shared by the leading perturbation models |
> | **Setup** | (cite index="169-1">An upstream encoder (any single-cell foundation model or cell embedding, e.g. SE-600M, Tahoe-x1, scGPT) embeds each control cell, and the perturbation embedding is added to every cell embedding.</cite> |
> | **Finding 1** | (cite index="169-1">The decoder's first attention layer has a low-rank output: for each perturbation, the layer adds nearly the same vector to every control cell, and its directions lie in a small subspace fixed by training.</cite> |
> | **Finding 2** | (cite index="168-1">This low-rank attention bottleneck bounds the decoder's reliability by distance to training responses: PDC declines as the cosine distance from a perturbation's observed response to its nearest training response increases.</cite> |
> | **Localisation** | (cite index="168-1">By pairing the same ST architecture with scGPT, SE, or Tahoe-x1 as the upstream encoder, they test whether the bottleneck is encoder-side or ST-side, finding the latter.</cite> |
> | **Motivation** | (cite index="169-1">Foundation-model predictors of perturbation response are evaluated primarily by aggregate accuracy; using their predictions to prioritise experiments requires assessing each prediction's reliability.</cite> |

> **TL;DR.** Every other paper in this block reports *that* models plateau and *that* retrieval is competitive. This one shows **why, inside the network.** The decoder's first attention layer turns out to be **low-rank**: for a given perturbation it adds essentially **the same vector to every control cell**, and those vectors are confined to a small subspace fixed during training. Two things follow immediately. The model cannot express cell-specific responses through that layer — so set-level modelling is partly defeated at the first step. And because the subspace is fixed by training, a perturbation whose true response lies outside it cannot be represented at all, which is why **reliability falls with cosine distance to the nearest training response**. That is [Zo-1](papers/zo1.md)'s retrieval result derived from the architecture rather than measured from outside. Swapping the encoder (scGPT, SE-600M, Tahoe-x1) does not help, so **the bottleneck is in the decoder, not the representation**.

> **🧭 EXAM USE.** This is the highest-value page in the block for a "why" question. Four things. (1) **What low-rank means here** — same vector added to every cell, directions in a fixed subspace. (2) **Why that implies distance-bounded reliability** — the mechanistic link to retrieval. (3) **The encoder-swap experiment**, which is the correct way to localise a bottleneck. (4) **Per-prediction reliability versus aggregate accuracy** — the framing that motivates the paper.

---

## 1. What "low-rank" means here, concretely

The ST decoder receives, per cell, a control-cell embedding with the perturbation embedding **added** to it, then applies attention. The finding is about that first attention layer's output.

🧮 **Unpack the two clauses, because each has a separate consequence.**

**(a) "For each perturbation, the layer adds nearly the same vector to every control cell."** The layer's output varies almost not at all across the cells in a set — it is effectively a **constant shift per perturbation**. So whatever cell-to-cell heterogeneity the encoder captured, this layer collapses it: the model's first act is to replace a set of distinct cells with a set of cells all pushed in the same direction. **This substantially defeats the purpose of set-level attention**, which [State](papers/state.md) introduced precisely so that a perturbation's effect could depend on each cell's state — on its cell-cycle phase, baseline expression and so on. The architecture permits cell-specific responses; this layer does not deliver them.

**(b) "Its directions lie in a small subspace fixed by training."** Across *all* perturbations, the constant shifts are not arbitrary vectors in the full gene space but are confined to a low-dimensional subspace determined during training. So the model has learned a **small basis of response directions**, and every prediction is a combination of those directions.

⚖️ **Why (b) is the deeper problem.** A low-rank layer is not inherently bad — if the true space of perturbation responses were genuinely low-dimensional, a low-rank bottleneck would be the correct inductive bias and would aid generalisation. The problem is that the basis is **fixed by training data**, so it spans the response directions seen during training and nothing else. A perturbation whose real response points outside that span cannot be represented however the model is prompted, and the error is not random: the prediction is the **projection** of the true response onto the learned subspace, which is a systematic, confidently-wrong answer rather than a noisy one.

---

## 2. The mechanistic link to retrieval

(cite index="168-1">PDC declines as the cosine distance from a perturbation's observed response to its nearest training response increases.</cite>

🧮 **Why this follows from §1, which is the argument to be able to construct.** If the representable response directions span only what was seen in training, then:

- A test perturbation whose response is **close in cosine** to some training response lies near the learned subspace, is well approximated by a combination of the learned basis vectors, and is predicted accurately.
- A test perturbation whose response is **far** from every training response lies largely outside the subspace, so the best the decoder can do is project it in — losing precisely the component that made it distinctive.

**So accuracy is a function of distance-to-training-data, by construction.** But that is *exactly* what a retrieval method does explicitly: find the nearest measured response and transport it. **The large pretrained model is therefore performing retrieval implicitly, through a learned basis, and performing it worse than an explicit kernel does** — which is why [Zo-1](papers/zo1.md), with half a million parameters and no pretraining, matches or beats it.

⚖️ **This closes the loop on the 2026 literature, and the chain is worth stating in full.**

| Observation | Source |
|---|---|
| Linear baselines match deep models on unseen perturbations | [linear baselines](papers/perturbation-baselines.md), 2025 |
| Global correlation hides per-perturbation failure | [the Delta Gap](papers/virtual-cell-challenge.md), 2026 |
| A retrieval model with no pretraining leads | [Zo-1](papers/zo1.md), 2026 |
| **The decoder is a low-rank projection onto a training-fixed subspace, so accuracy must fall with distance from training** | **this paper**, 2026 |

The first three are **empirical**; this one is **mechanistic**, and it predicts the other three rather than merely agreeing with them. **A model whose representable responses span only its training data will be matched by retrieval, will score well in aggregate while failing per-perturbation, and will be approximated by a linear map** — all three earlier findings fall out of the one architectural fact.

---

## 3. The encoder-swap experiment

(cite index="168-1">By pairing the same ST architecture with scGPT, SE, or Tahoe-x1 as the upstream encoder, they test whether the bottleneck is encoder-side or ST-side, finding the latter.</cite>

🧮 **Why this is the right experimental design, and the general lesson.** When a pipeline underperforms, the question is *which component* limits it. The pipeline here is encoder → decoder, and the test holds one fixed while varying the other: if swapping among three very different encoders — including Tahoe-x1, a perturbation-trained model of around three billion parameters, and scGPT, a general single-cell foundation model — leaves performance essentially unchanged, then the encoder is not the constraint and the decoder is. **This is a controlled ablation in the proper sense**, matching what [Cerberus](papers/cerberus.md) does by holding architecture and data fixed while swapping one block, and contrasting with [Decima](papers/decima.md), which changes four things simultaneously and cannot attribute its gain.

⚖️ **What follows practically, and this is the actionable conclusion of the whole block.** Effort spent on better cell representations — larger corpora, better pretraining, more parameters — is spent on the component that is **not** limiting. That is a precise and uncomfortable claim, and it agrees with three independent observations: [State](papers/state.md)'s own gene-space arm slightly outperforms its embedding arm (0.909 vs 0.900 on Tahoe HepG2/C3A), [the zero-shot scFM evaluation](papers/scfm-zeroshot.md) found frozen embeddings beaten by highly variable gene selection, and [Zo-1](papers/zo1.md)'s authors state that scale has improved representation quality more reliably than perturbation accuracy. **Four independent lines now say the representation is not the bottleneck.**

---

## 4. Per-prediction reliability

(cite index="169-1">Foundation-model predictors of perturbation response are evaluated primarily by aggregate accuracy. Using their predictions to prioritise experiments requires assessing each prediction's reliability.</cite>

🧮 **Why this framing matters more than another benchmark.** The purpose of a perturbation model is **prioritisation**: choosing which few hundred of ~2×10⁸ possible perturbations to measure next. For that use, an average accuracy is almost irrelevant and what is needed is, for each individual prediction, an estimate of whether *this one* can be trusted. A model with mediocre average accuracy but well-calibrated self-assessment is far more useful than one with better average accuracy that cannot tell its good predictions from its bad ones, because the former lets you act only where it is confident.

**And the paper supplies exactly such an estimate, derived from the mechanism rather than fitted.** Because reliability falls with cosine distance to the nearest training response, that distance is a **computable, a priori reliability score** — available before any measurement, requiring no extra model, and grounded in why the failure happens rather than in a correlation. That is considerably more trustworthy than a learned confidence head, and note that [Zo-1](papers/zo1.md)'s own reliability head ranks poorly (ρ ≈ 0.154 on the Tahoe split), so a mechanistically-derived score addresses a real gap.

⚖️ **The benchmarking consequence.** Every perturbation benchmark should report, for each test perturbation, its distance to the nearest training response, and stratify results by it. Without that stratification a leaderboard largely measures how close the test set happens to sit to the training set — which, in a competition that [permits external data](papers/virtual-cell-challenge.md), is partly a property of each entrant's corpus rather than of their model.

---

## 5. Limitations

- **A 2026 preprint**, not peer-reviewed.
- **Studies one decoder family** (the ST architecture). Whether diffusion-based decoders such as [X-Cell](papers/xcell-stack.md) share the bottleneck is the obvious next question, and a generative decoder sampling from a distribution may not have the same constant-shift behaviour.
- **"Nearly the same vector" and "small subspace" are quantitative claims** whose thresholds matter; the effective rank and how it was measured should be checked in the paper.
- **Does not show the bottleneck is necessary** — it may be an artefact of the training objective or of optimisation rather than of the architecture, and the decisive follow-up is whether a higher-rank variant, or a different loss, removes it and improves distant-perturbation accuracy. **If a rank constraint were simply relaxed and nothing improved, the diagnosis would be incomplete.**
- **Cell lines**, and PDC is one metric among several.
- **A low-rank response space may be partly correct biology**: perturbation responses genuinely share a large common component, so some low-dimensionality is real, and the paper's claim must be that the *learned* subspace is narrower than the *true* one.

---

## 6. Exam-style questions

**Q1.** What exactly is the low-rank bottleneck, and what are its two consequences?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The State Transition decoder receives, for each cell, a control-cell embedding to which the perturbation embedding has been added, and then applies attention. The finding concerns that first attention layer, and it has two parts. First, for each perturbation the layer adds nearly the same vector to every control cell, so its output barely varies across the cells of a set and is effectively a constant shift per perturbation. Second, across all perturbations those constant shifts are not arbitrary vectors in the full gene space but lie in a small subspace fixed during training, so the model has learned a small basis of response directions and every prediction is a combination of them. The consequences differ. The first clause means that whatever cell-to-cell heterogeneity the encoder captured is collapsed at the first step, since the model's initial act is to replace a set of distinct cells with cells all pushed in the same direction; this substantially defeats the purpose of set-level attention, which State introduced precisely so that a perturbation's effect could depend on each cell's state, such as its cell-cycle phase or baseline expression. The second clause is the deeper problem: a low-rank layer would be a correct and helpful inductive bias if the true space of perturbation responses were genuinely low-dimensional, but the basis here is fixed by the training data and therefore spans only response directions seen during training, so a perturbation whose real response points outside that span cannot be represented at all, and the prediction becomes the projection of the true response onto the learned subspace, which is a systematic and confident error rather than a noisy one.

**Grading keywords:** the setup, control embedding plus added perturbation embedding, then attention (0.5); clause one, nearly the same vector per perturbation across cells, a constant shift (0.5); clause two, directions in a small training-fixed subspace, so a learned basis (0.5); consequence one, heterogeneity collapsed, defeating State's set-level motivation (0.75); consequence two, low rank would be fine if the true space were low-dimensional, but a training-fixed basis makes errors systematic projections (0.75).

</details>

**Q2.** Derive why reliability falls with distance to training responses.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The derivation follows directly from the subspace finding. If the directions the decoder can emit span only a low-dimensional subspace fixed by training, then the set of responses the model can represent is the span of the response directions it saw during training. Consider a test perturbation whose true response is close in cosine similarity to some training perturbation's observed response: that response lies near the learned subspace, so it is well approximated by a combination of the learned basis vectors and is predicted accurately. Now consider a test perturbation whose response is far from every training response: it lies largely outside the subspace, so the best the decoder can do is project it onto the span, which discards exactly the component that made the response distinctive in the first place. Accuracy is therefore a function of distance to training data by construction rather than by accident, and the paper reports precisely this, that the perturbation discrimination correlation declines as the cosine distance from a perturbation's observed response to its nearest training response increases. The significance is that this is what an explicit retrieval method does deliberately, namely find the nearest measured response and transport it into the target context; the large pretrained model is therefore performing retrieval implicitly through a learned basis, and doing it less well than an explicit kernel does, which is why Zo-1, with about half a million parameters fitted in closed form and no pretraining corpus, matches or beats it.

**Grading keywords:** representable responses span only training directions (0.5); near-in-cosine responses lie near the subspace and are well approximated (0.5); distant responses are projected in, losing the distinctive component (0.75); hence accuracy is distance-bounded by construction, matching the reported PDC decline (0.5); the model is doing implicit retrieval worse than an explicit kernel, explaining Zo-1 (0.75).

</details>

**Q3.** How does this paper relate to the other three 2026 critiques?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The other three are empirical and this one is mechanistic, and it predicts them rather than merely agreeing with them. The empirical findings are that simple linear baselines match deep models on unseen single perturbations, reported in 2025; that global correlation hides how poorly models perform per perturbation, which is the Delta Gap argument of 2026; and that a retrieval model with no pretraining corpus and half a million parameters leads the field, which is Zo-1 in late 2026. This paper instead opens the network and identifies an architectural fact, namely that the decoder's first attention layer adds nearly the same vector to every control cell and that those vectors lie in a small subspace fixed by training. All three empirical findings follow from that single fact. A model whose representable responses span only its training data will be matched by explicit retrieval, since retrieval is what it is implicitly doing; it will score well in aggregate while failing per perturbation, because the shared component of responses lies comfortably within the learned subspace while the perturbation-specific component is what gets projected away; and it will be well approximated by a linear map, since a projection onto a fixed low-dimensional subspace is a linear operation. That is why this is the most valuable paper in the block for answering a question that asks why rather than what: the empirical papers establish that something is wrong, and this one identifies what it is and where it is located.

**Grading keywords:** correctly states the three empirical findings with their years (0.75); contrasts empirical with mechanistic and claims predictive rather than concordant status (0.5); derives retrieval-matching from implicit retrieval (0.5); derives aggregate-versus-per-perturbation from the shared component lying inside the subspace (0.75); derives linear-approximability since projection onto a fixed subspace is linear (0.5).

</details>

**Q4.** Explain the encoder-swap experiment and the general lesson.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The pipeline consists of an upstream encoder that embeds each control cell, followed by the State Transition decoder, and the question is which of the two limits performance. The experiment holds the decoder architecture fixed and varies the encoder, pairing the same State Transition decoder with scGPT, with SE, and with Tahoe-x1, which is a perturbation-trained single-cell foundation model of around three billion parameters; since performance is essentially unchanged across encoders that differ enormously in size, training data and objective, the encoder is not the constraint and the bottleneck is decoder-side. That is a controlled ablation in the proper sense, varying one component while holding everything else constant, and it matches what Cerberus does by swapping only its sequence-mixing block while holding architecture and data fixed, in contrast to Decima, which changes its output space, adds a gene mask, introduces a new loss and ensembles four models simultaneously and therefore cannot attribute its improvement to any one of them. The practical conclusion is precise and uncomfortable: effort spent on better cell representations, meaning larger corpora, better pretraining and more parameters, is being spent on the component that is not limiting. Three independent observations agree. State's own gene-space arm slightly outperforms its embedding arm, at zero point nine zero nine against zero point nine zero zero on Tahoe HepG2 and C3A; the zero-shot evaluation of single-cell foundation models found frozen embeddings frequently beaten by selecting two thousand highly variable genes; and Zo-1's authors state that scale has improved representation quality more reliably than perturbation accuracy. Four independent lines therefore now indicate that the representation is not the bottleneck.

**Grading keywords:** the pipeline and the localisation question (0.25); holds the decoder fixed and swaps three very different encoders including a ~3 B perturbation-trained model, finding no change (0.75); a proper controlled ablation, with the Cerberus and Decima contrast (0.75); the practical conclusion that representation effort is misdirected (0.5); three corroborating observations with State's own arm figures (0.75).

</details>

**Q5.** Why is per-prediction reliability more useful than aggregate accuracy here?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because the purpose of a perturbation model is prioritisation, namely choosing which few hundred of roughly two hundred million possible perturbations to measure next, and for that purpose an average accuracy is almost irrelevant. What is needed is, for each individual prediction, an estimate of whether that particular prediction can be trusted, since the user acts on specific predictions rather than on an average. A model with mediocre average accuracy but well-calibrated self-assessment is consequently far more useful than one with better average accuracy that cannot distinguish its good predictions from its bad ones, because the former permits action restricted to the confident cases while the latter forces either blanket trust or blanket scepticism. The paper's contribution here is that it supplies such an estimate derived from the mechanism rather than fitted: because reliability falls with cosine distance from a perturbation's observed response to its nearest training response, that distance constitutes a computable reliability score which is available a priori, requires no additional model, and is grounded in the reason the failure occurs rather than in an observed correlation, which makes it considerably more trustworthy than a learned confidence head. The need is real, since Zo-1's own reliability head ranks poorly, with a correlation of about zero point one five on the Tahoe split. The benchmarking consequence is that every perturbation benchmark should report each test perturbation's distance to the nearest training response and stratify results by it, because without that stratification a leaderboard largely measures how close the test set happens to lie to the training set, which in a competition permitting external data is partly a property of each entrant's corpus rather than of their model.

**Grading keywords:** the purpose is prioritisation among ~2×10⁸ options, so averages are nearly irrelevant and per-prediction trust is what is needed (0.75); calibrated self-assessment beats higher average accuracy without it, since one can act selectively (0.5); distance to nearest training response is an a priori, mechanism-grounded reliability score, better than a fitted confidence head (0.75); the real need, given Zo-1's poorly ranked reliability head (0.25); benchmarks must stratify by that distance, else they measure test-to-train proximity (0.5).

</details>

**Q6.** Could the low-rank structure be correct biology rather than a defect?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Partly, and distinguishing the two is the crux. It is well established that perturbation responses share a large common component comprising stress and proliferation programmes and the generic consequences of disrupting a functioning component, which is precisely why a train-mean predictor scores well and why the predict-the-mean degeneracy afflicts the standard metrics. If the true space of perturbation responses is genuinely low-dimensional, then a low-rank bottleneck is the correct inductive bias: it would reduce the effective number of parameters, improve sample efficiency and aid generalisation, and criticising it would be mistaken. The paper's claim must therefore be understood as being not that the response space is low-rank but that the learned subspace is narrower than the true one, or is oriented wrongly, so that genuinely distinct responses which a richer basis could express are projected onto directions seen in training. What distinguishes the two cases empirically is behaviour at distance: if the true space were low-dimensional and the model had learned it, accuracy would not decline systematically with cosine distance to the nearest training response, because a new perturbation would still lie within the true low-dimensional space; the observed decline therefore indicates that the learned basis is data-bounded rather than biology-bounded. The decisive follow-up experiment is to relax the rank constraint, or to change the training objective, and test whether distant-perturbation accuracy improves: if it does, the bottleneck is an architectural or optimisation artefact and is fixable; if it does not, the limitation lies in the data or in the task and no decoder change will help, in which case the paper's diagnosis, while correct about the mechanism, would be incomplete about the cause.

**Grading keywords:** responses genuinely share a large common component, which is why train-mean works and the degeneracy exists (0.75); if the true space were low-dimensional, low rank would be a correct inductive bias aiding generalisation (0.5); so the claim must be that the learned subspace is narrower or misoriented relative to the true one (0.75); the distance-decline is the empirical discriminator between data-bounded and biology-bounded bases (0.75); the decisive follow-up, relax the rank and test distant accuracy (0.5).

</details>

**Q7.** What does this imply about where the field should spend effort?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Not on representations, which is where most effort has gone. The encoder-swap experiment shows that substituting scGPT, SE or Tahoe-x1 leaves performance essentially unchanged, so the encoder is not limiting; State's own comparison shows its gene-space arm marginally outperforming its embedding arm; the zero-shot evaluation literature shows frozen single-cell foundation-model embeddings being beaten by highly variable gene selection; and Zo-1's authors state that scale has improved representation quality more reliably than perturbation accuracy. Four independent lines therefore point the same way. Effort should go instead to three places. First, the decoder, since that is where the bottleneck is localised, and specifically to whether a higher-rank or structurally different decoder, or a different training objective, can represent responses outside the training span. Second, how cellular context is represented and supplied, which is what Zo-1's authors identify as the real gap and which is consistent with cross-context transfer being where the comparisons are most lopsided; the architectural question of whether context should live in parameters, in prompt cells or in a retrieval corpus is the live one. Third, and most importantly, data in the sparse regime, because if the fundamental constraint is that models can only represent responses resembling those in training, then the binding constraint is coverage of response space rather than model capacity, and the most valuable artefact to build is a perturbation atlas that spans response space broadly rather than a larger model. That last conclusion is uncomfortable because it implies the field's central activity, training ever-larger models, addresses the wrong variable, but it is what the mechanism implies and it is corroborated by a half-million-parameter retrieval model leading the benchmarks.

**Grading keywords:** not representations, citing all four converging lines with specifics (0.75); the decoder, testing whether higher rank or a different objective extends the representable span (0.75); context representation, Zo-1's stated gap, consistent with cross-context being most lopsided (0.5); data coverage of response space, implying an atlas beats a larger model (0.75); acknowledges the conclusion is uncomfortable and says why it is nonetheless implied (0.25).

</details>

**Q8.** Would you expect a diffusion decoder to share this bottleneck?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Not necessarily, and this is the obvious next experiment. The finding concerns the State Transition decoder specifically, in which the perturbation embedding is added to each control-cell embedding and a first attention layer then emits what turns out to be nearly a constant shift lying in a training-fixed subspace. A diffusion decoder such as X-Cell's operates differently: it does not emit a single shift but iteratively denoises from noise toward a sample, conditioning at each step, so there is no single layer whose output constitutes the whole perturbation effect and the constant-shift behaviour has no direct analogue. There are reasons to expect improvement and reasons for scepticism. In favour, a generative decoder samples from a distribution rather than emitting a point, so cell-to-cell heterogeneity can in principle be expressed through the sampling rather than having to pass through one layer, which addresses the first clause of the finding directly. Against, the second and deeper clause may well survive, because whatever conditioning pathway carries the perturbation into the denoising process could itself be low-rank, and more fundamentally a generative model trained on a finite set of perturbations has no more information about responses unlike any it has seen than a regression does, so distance-bounded reliability may persist for reasons that are informational rather than architectural. The experiment that would settle it is the same encoder-swap-style design applied to the conditioning pathway: measure the effective rank of whatever carries the perturbation signal, and test whether perturbation discrimination declines with cosine distance to the nearest training response as it does for the State Transition decoder. If it declines identically, the limitation is about data coverage rather than decoder design, which would be the more important finding.

**Grading keywords:** the finding is specific to the ST decoder's additive-shift-plus-attention structure, which diffusion lacks (0.75); in favour, sampling can express heterogeneity without routing it through one layer, addressing clause one (0.5); against, the conditioning pathway may itself be low-rank, and finite training perturbations bound information regardless of architecture (0.75); the settling experiment, measure the conditioning pathway's rank and test distance-dependent decline (0.5); if identical, the limit is data coverage, the more important finding (0.25).

</details>

**Q9.** How would you use this result when deciding whether to trust a prediction?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** I would compute, for each prediction I care about, the cosine distance from the perturbation to the nearest perturbation in the model's training set as measured in response space, and treat that distance as the primary reliability statistic, trusting predictions in the near regime and discounting those in the far regime. The attraction of this score is that it is available before any measurement, requires no additional model, and is grounded in the mechanism rather than fitted to observed errors, which makes it more trustworthy than a learned confidence head, particularly given that Zo-1's own reliability head correlates only weakly with its errors. Practically I would calibrate it rather than use it raw: on a held-out set, bin test perturbations by that distance and record the achieved accuracy per bin, which converts an ordering into an interpretable expected accuracy and lets me state a distance threshold beyond which predictions should not be acted upon. For a prioritisation campaign I would then deliberately mix the selections, taking most candidates from the reliable regime where the model has genuine information, but reserving a fraction for distant perturbations and measuring them regardless, because those are the ones that extend the training span and therefore improve every subsequent prediction; treating reliability purely as a filter would entrench the model in the region it already knows. I would also report the distance distribution alongside any aggregate accuracy figure I quote, since an impressive aggregate obtained on a test set that happens to sit close to training data says little about prospective use, and I would ask any method's authors for the same stratification before comparing their numbers with another method's.

**Grading keywords:** use cosine distance to the nearest training response as the primary reliability statistic, trusting near and discounting far (0.75); its advantages, a priori, no extra model, mechanism-grounded, better than a weakly correlated confidence head (0.75); calibrate by binning held-out perturbations to convert ordering into expected accuracy and a threshold (0.75); deliberately measure some distant perturbations to extend the span rather than filtering them out (0.5); report the distance distribution with any aggregate and demand it from others (0.25).

</details>

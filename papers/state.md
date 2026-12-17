# State: Arc's Virtual Cell Model for Perturbation Response

**Paper:** Adduri, A. *et al.* "Predicting cellular responses to perturbation across diverse contexts with State." Arc Institute (preprint June 2025; published 2026 — **check the current citation before quoting**). Announcement: [arcinstitute.org/news/virtual-cell-model-state](https://arcinstitute.org/news/virtual-cell-model-state) · code and weights: non-commercial licence.
**Lecture link:** L12 (perturbation prediction) — the scale answer to [GEARS](papers/gears.md), and the model that claimed to break the [linear-baseline](papers/perturbation-baselines.md) barrier. See also [the Virtual Cell Challenge](papers/virtual-cell-challenge.md) for how the claim has held up.
**Keywords:** State, virtual cell, perturbation response, State Embedding, State Transition, set-level attention, bidirectional transformer, Tahoe-100M, Replogle, Parse-PBMC, Arc Virtual Cell Atlas, cross-context transfer, zero-shot cell line, Pearson delta, differential expression score, linear baseline, retrieval

**2026:** [the low-rank decoder bottleneck](papers/low-rank-bottleneck.md) — why the ST decoder plateaus.


> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Overall** | (cite index="50-1">Given a starting transcriptome and a perturbation, State predicts the resulting shifts in RNA expression.</cite> |
> | **SE module in** | (cite index="73-1">Transcriptome data.</cite> **SE out:** (cite index="73-1">a smooth multidimensional vector space that is "more invariant to technical noise", in which cells of the same type cluster together.</cite> SE is **optional**. |
> | **ST module in** | A **set** of baseline cells (as expression or SE embeddings) plus a perturbation specification. **ST out:** the predicted perturbed state of that set. (cite index="73-2">It predicts how cells move between parts of the learned manifold under a perturbation, and is a bidirectional transformer using self-attention over sets of cells, with no explicit distributional assumptions.</cite> |
> | **Shape** | (cells × genes) + perturbation → (cells × genes), **set in, set out** — not one cell at a time |
> | **Training data** | (cite index="50-1">Observational data from nearly 170 million cells and perturbational data from over 100 million cells across 70 cell lines, including the Arc Virtual Cell Atlas; the perturbation data are Tahoe-100M, Parse-PBMC and Replogle-Nadig.</cite> |

> **TL;DR.** [GEARS](papers/gears.md) predicts a perturbation's effect from a knowledge graph; [the linear-baselines paper](papers/perturbation-baselines.md) then showed deep models in this area did not beat a mean or linear predictor. State is the scale response: **the largest perturbation training set assembled** and a transformer that attends **over sets of cells** rather than over genes within one cell, so a prediction is about a population's distributional shift rather than a single cell's. Arc claimed (cite index="47-1">State is the first model to consistently beat simple linear baselines.</cite> That claim is the most important thing on this page — **and by late 2026 it is contested**, with a 0.52 M-parameter retrieval model reported to beat State on most comparisons.

> **🧭 EXAM USE.** Four things. (1) **Set-level attention** — why predicting for a *population* is the right formulation and what it buys. (2) The **two-module split** (SE representation, ST transition) and why representation and transition are separable. (3) **The linear-baseline claim** and its current status, which is the live controversy in this field. (4) **Pearson Δ versus raw correlation**, because the metric is where this whole literature's disputes live.

---

## 0. Structure of the claim

| Stage | Claim | Evidence |
|---|---|---|
| **Scale** | More perturbation data than any prior model | (cite index="43-1">Trained on more single-cell perturbation data than any other model to date</cite> |
| **Architecture** | Set-level attention captures population shifts | (cite index="73-2">Bidirectional transformer with self-attention over sets of cells</cite> |
| **Accuracy** | (cite index="73-3">On Tahoe-100M, a 50% improvement in distinguishing perturbation effects</cite> and (cite index="73-4">twice the accuracy in identifying true differentially expressed genes compared with existing models</cite> | Benchmarks |
| **The headline** | (cite index="73-4">"The first model to consistently beat simple linear baselines"</cite> | Preprint |
| **Status 2026** | Contested (§5) | (cite index="74-2">Zo-1 beats State on cross-context genetic transfer, winning 86 of 92 paired comparisons</cite> |

---

## 1. Set-level attention: the one genuinely new idea

Earlier models predict **one cell's** post-perturbation profile, or a pseudobulk mean. State's transformer attends (cite index="73-2">over sets of cells</cite>.

🧮 **Why a set is the right unit — the argument to be able to make.** A perturbation does not produce *a* response; it produces a **distribution** of responses, because the cells it hits differ in cell-cycle phase, baseline expression, knockdown efficiency and microenvironment. Three consequences follow.

**(i) The target is distributional.** What an experiment measures is a population of perturbed cells against a population of controls, so the quantity to predict is a shift in a distribution — a change in mean, but also in variance and in shape. A model that maps one cell to one cell can only represent the mean shift, because it has no mechanism for saying "some cells respond strongly and some not at all".

**(ii) Heterogeneity in the input is information.** Given a *set* of control cells, the model can condition on the composition of that set — how many are cycling, how variable they are — which is predictive of how the population will respond. A single-cell model discards it.

**(iii) It avoids the matching problem.** There is no correspondence between a particular control cell and a particular perturbed cell; they are different cells. A per-cell model has to invent a pairing (usually by pretending the control mean is "the same cell"), whereas a set-to-set model never needs one. **This is the same structural insight as [MrVI](papers/mrvi.md)'s counterfactual**, which likewise refuses to compare different cells directly — but MrVI solves it by holding one cell's latent state fixed, while State solves it by comparing populations.

⚖️ **The cost.** Attention over a set is permutation-invariant by construction, which is correct, but it means the prediction depends on which cells happen to be in the input set and how many — so results vary with set size and sampling, and the evaluation must fix both. It is also expensive: attention is quadratic in set size, so sets are capped, and a capped set is a subsample of the population whose distribution is being predicted.

---

## 2. The two modules

(cite index="73-1">The State Embedding model takes transcriptome data and converts it into a smooth multidimensional vector space more invariant to technical noise, in which cells of the same type cluster together</cite>; (cite index="73-2">the State Transition model predicts how cells move between parts of that learned manifold under a perturbation.</cite> **SE is optional** — ST can run on gene space directly, and the published comparisons report "gene" and "embed" arms separately.

🧮 **Why split representation from transition, and why making SE optional is the honest design.** The two tasks have different data requirements: learning a good cell representation needs only *observational* data, of which there is a great deal (nearly 170 million cells), whereas learning how a perturbation moves a cell needs *perturbational* data, which is scarcer and more expensive. Splitting lets each module be trained on the data appropriate to it, which is the standard foundation-model argument.

**But the optionality is the interesting part.** If SE were essential, its contribution would be established; making it optional and reporting both arms means the contribution of the learned representation can be *measured*. The results are informative in a way the announcement glosses over: (cite index="74-5">on Tahoe HepG2/C3A, State scores 0.909 in the gene arm and 0.900 in the embed arm</cite> — the embedding arm is slightly **worse**. That is a quiet but important finding, and it is the same pattern as [the zero-shot scFM evaluation](papers/scfm-zeroshot.md): a representation learned from large-scale observational data does not reliably beat working in gene space. **Arc's own numbers therefore contain evidence against the representation half of the model.**

⚖️ **And the deeper problem Arc states itself.** (cite index="73-4">Single-cell RNA sequencing is observational and generally insufficient for inferring causal relationships.</cite> (cite index="50-1">Even with observational data from millions of cells, a virtual cell model cannot zero in on causal effects from which observed correlations emerge.</cite> This is an unusually candid admission: scaling observational data cannot by itself teach what a perturbation does, which is why the perturbational corpus is the part that matters and why 170 million observational cells buy less than the number suggests.

---

## 3. The reported results

(cite index="73-3">A 50% improvement in distinguishing perturbation effects on Tahoe-100M</cite> and (cite index="73-4">twice the accuracy in identifying true differentially expressed genes.</cite>

⚠️ **Read "50% improvement" with care.** It is a *relative* improvement on a discrimination score, and relative improvements on a low base are easy: moving a score from 0.10 to 0.15 is a 50% improvement and remains a poor score. The absolute values are what matter, and the independent comparisons in §5 give them.

🧮 **Why the metric is the battleground here.** The headline problem in this field is that **a model predicting the average perturbation response scores well**, because perturbations share a large common component (stress, proliferation, the generic consequences of knocking something out). So:
- **Raw Pearson** between predicted and measured post-perturbation profiles is nearly useless — it is dominated by baseline expression, which is identical across perturbations.
- **Pearson Δ** correlates the predicted *change* with the measured *change*, removing the baseline. Better, but still rewards the common response.
- **Perturbation-referenced Pearson Δ** goes further: (cite index="74-4">Pearson Δ_pert removes the predict-the-mean degeneracy.</cite> This is the metric to insist on.
- **Perturbation discrimination** asks whether the model can tell *which* perturbation produced a profile, which is the right question since it is zero-information-free: a mean predictor cannot discriminate at all.

**If a perturbation-prediction paper reports only Pearson or only Δ without a mean-predictor baseline, the result is uninterpretable.** That is the single most transferable lesson from this literature, and it applies equally to [GEARS](papers/gears.md).

---

## 4. The linear-baseline claim

The context: (cite index="74-6">Ahlmann-Eltze and colleagues (2025) found that simple linear baselines matched or beat deep models on unseen single perturbations.</cite> That paper — covered on [the baselines page](papers/perturbation-baselines.md) — is the standing challenge, and State's distinguishing claim is to have met it: (cite index="47-1">to the best of our knowledge, State is also the first model to consistently beat simple linear baselines.</cite>

⚖️ **Why this is the right claim to make and the right one to scrutinise.** It is right because it names the actual bar rather than comparing only against other deep models, which is what the field had been doing. It is to be scrutinised because "consistently" and "simple linear baselines" are both doing work: which baselines, fitted how, on which splits, under which metric. (cite index="73-4">The announcement does not name the specific linear baselines.</cite> A linear model's strength depends heavily on its features — a ridge regression on gene embeddings is a different proposition from one on perturbation identity — so the comparison is only as strong as the strongest baseline included.

---

## 5. Status in late 2026: contested

| Comparison | Result |
|---|---|
| **Cross-context genetic transfer** | (cite index="74-2">Zo-1 beats State, winning 86 of 92 paired comparisons</cite>; (cite index="74-5">HepG2 Pearson Δ 0.502 vs State's 0.371</cite> |
| **Tahoe-100M chemical transport** | (cite index="74-2">Zo-1 leads both of State's arms on every line, 32 of 42 and 35 of 42 comparisons</cite> |
| **Zero-shot cell lines** | (cite index="74-2">Pooled Pearson Δ 0.756 against State's 0.597</cite> |

**What Zo-1 is matters more than the numbers.** (cite index="74-1">It is a single-cell perturbation-response model with no pretraining corpus: a kernel retrieves measured responses to related perturbations, and a 0.52 M-parameter operator, fitted in closed form on a CPU in about six seconds, carries them into the query context; a recentred flow adds cell-level shape without changing the mean, and a decoder produces counts — "retrieval and rescaling".</cite>

🧮 **Why "retrieval beats pretraining" is the result to understand, not just memorise.** If a nearest-neighbour retrieval over measured responses, with a half-million-parameter rescaling operator fitted in six seconds on a CPU, matches a model trained on 100 million perturbed cells, then **what the large model learned is largely recoverable by looking up similar perturbations**. That reframes the whole enterprise: the useful content may be the *data* rather than the *model*, in which case the right artefact to build is a well-curated, queryable atlas rather than a set of weights. It is the same confound as the nearest-training-cell-type baseline on [GET](papers/get.md) — a strong score is compatible with retrieval — and the same lesson as [the scFM zero-shot evaluation](papers/scfm-zeroshot.md) and [the linear baselines paper](papers/perturbation-baselines.md). **Three independent literatures have now converged on it.**

⚖️ **Be fair to State, though.** (cite index="74-7">The critique does not claim pretrained models are useless; its argument is narrower, namely that scale has improved representation quality more reliably than perturbation accuracy, and that a small retrieval model with no pretraining matches or beats them on these benchmarks, with the field needing better ways to embed cellular context.</cite> And the critiques carry their own caveats: (cite index="74-9">Zo-1 under-calls differential expression and loses DE recall on every Tahoe line, its reliability head does not rank well on the Tahoe split, and its scPerturBench comparisons are not a leadership claim because the published methods were not re-run.</cite> Retrieval also has a structural ceiling State does not: it cannot answer about a perturbation with no measured relatives, which is precisely the case prediction is wanted for.

⚠️ **One practical point worth knowing.** (cite index="74-3">State and Stack have non-commercial terms and X-Cell's weights were unreleased, so most frontier models are hard to use in practice.</cite> Licensing is a real limitation of a "foundation model" and a fair thing to raise.

---

## 6. Limitations

- **The linear-baseline claim is contested** by independent work (§5).
- **Retrieval may explain much of the performance** (§5).
- **The learned embedding does not clearly help** — Arc's own gene arm slightly beats the embed arm on Tahoe (§2).
- **Observational data cannot establish causation**, as Arc states (§2), so the 170 M observational cells buy less than the figure suggests.
- **Set size and sampling** affect predictions and must be fixed in any evaluation; attention is quadratic in set size, so sets are capped subsamples (§1).
- **Cell lines, not tissues** — 70 cell lines, overwhelmingly cancer lines in culture; whether any of this transfers to primary cells or tissue is untested.
- **Relative improvements** ("50%", "twice the accuracy") are quoted without absolute values in the announcement (§3).
- **Non-commercial licence** (§5).
- **Transcriptome, not phenotype** — a predicted expression shift is not a predicted phenotype, the same limitation as [GEARS](papers/gears.md).

---

## 7. Exam-style questions

**Q1.** State the input and output of State's two modules precisely.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Overall, given a starting transcriptome and a perturbation, State predicts the resulting shifts in RNA expression. It consists of two interlocking modules. The State Embedding model takes transcriptome data as input and produces a smooth multidimensional vector representation that is described as more invariant to technical noise, in which cells of the same type cluster together; this module is optional, and the published comparisons report separate arms in which the downstream model operates on gene space directly rather than on these embeddings. The State Transition model takes as input a set of baseline cells, supplied either as expression vectors or as State Embedding representations, together with a specification of the perturbation, and outputs the predicted perturbed state of that set; it predicts how cells move between parts of the learned manifold under the perturbation and is implemented as a bidirectional transformer that applies self-attention over sets of cells, making no explicit distributional assumptions. The essential structural point is that the unit of prediction is a set rather than a single cell, so the mapping is from a population of cells and a perturbation to a population of cells. Training used observational data from nearly one hundred and seventy million cells and perturbational data from over one hundred million cells across seventy cell lines, drawn from Tahoe-100M, Parse-PBMC and Replogle-Nadig among others.

**Grading keywords:** overall mapping, starting transcriptome plus perturbation to expression shifts (0.25); SE takes transcriptomes to a noise-invariant embedding, and is optional with gene-space arms reported (0.5); ST takes a set of baseline cells plus a perturbation to a predicted perturbed set, as a bidirectional transformer with attention over sets and no distributional assumptions (0.75); the unit is a set, not a cell (0.25); training data figures (0.25).

</details>

**Q2.** Why is a set of cells the right unit of prediction?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because a perturbation does not produce a single response but a distribution of responses, since the cells it affects differ in cell-cycle phase, baseline expression, knockdown efficiency and local environment. Three consequences follow. First, the target is inherently distributional: an experiment measures a population of perturbed cells against a population of controls, so the quantity to be predicted is a shift in a distribution, comprising a change in mean but also in variance and in shape, and a model mapping one cell to one cell can represent only the mean shift because it has no mechanism for expressing that some cells respond strongly and others not at all. Second, heterogeneity in the input is itself informative: given a set of control cells the model can condition on that set's composition, such as how many cells are cycling and how variable they are, which is predictive of how the population will respond, whereas a single-cell model discards this. Third, it dissolves the matching problem, since there is no correspondence between a particular control cell and a particular perturbed cell — they are physically different cells — so a per-cell model must invent a pairing, usually by treating the control mean as though it were the same cell, whereas a set-to-set model never requires one. This last point is the same structural insight as MrVI's counterfactual construction, which likewise refuses to compare different cells directly, although MrVI resolves it by holding a single cell's latent state fixed while varying the sample label, whereas State resolves it by comparing populations. The costs are that permutation-invariant attention over a set makes the prediction depend on which cells are in the set and how many, so set size and sampling must be fixed in any evaluation, and that attention is quadratic in set size, so sets are capped and a capped set is a subsample of the very population whose distribution is being predicted.

**Grading keywords:** a perturbation yields a distribution because cells differ in phase, baseline, efficiency and environment (0.5); the target is distributional and a one-cell model can only give the mean shift (0.75); input heterogeneity is informative (0.5); the matching problem, no control-to-perturbed correspondence, so per-cell models invent a pairing, with the MrVI parallel and the distinction between the two solutions (0.75); costs, set-size dependence and quadratic cost forcing capped subsamples (0.5).

</details>

**Q3.** Why split SE from ST, and what does Arc's own gene-versus-embed comparison show?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The split follows from the two tasks having different data requirements. Learning a good representation of a cell requires only observational data, of which there is a great deal — nearly one hundred and seventy million cells — whereas learning how a perturbation moves a cell requires perturbational data, which is scarcer and more expensive to generate; separating the modules allows each to be trained on the data appropriate to it, which is the standard foundation-model argument for pretraining followed by task-specific training. The more interesting design decision is that the State Embedding module is optional, with results reported both in gene space and on embeddings, because this makes the representation's contribution measurable rather than assumed. The outcome is quietly unfavourable to the representation: on the Tahoe HepG2 and C3A comparison, State scores zero point nine zero nine in the gene arm against zero point nine zero zero in the embedding arm, so operating directly in gene space is marginally better. That is the same pattern reported for single-cell foundation models in the zero-shot evaluation literature, where frozen embeddings from large pretrained models failed to beat simple alternatives, and it means Arc's own numbers contain evidence against the representation half of their model. Arc is also candid about the deeper difficulty, stating that single-cell RNA sequencing is observational and generally insufficient for inferring causal relationships, and that even with observational data from millions of cells a virtual cell model cannot isolate the causal effects from which observed correlations emerge; this implies that the large observational corpus buys considerably less than its size suggests and that the perturbational data are what actually matter.

**Grading keywords:** representation needs only observational data, transition needs scarce perturbational data, so each module trains on appropriate data (0.75); optionality makes the representation's contribution measurable (0.5); gene arm 0.909 beats embed arm 0.900, so the embedding does not help, paralleling the scFM zero-shot findings (0.75); Arc's own admission that observational data cannot establish causation, so the 170 M cells buy less than they appear to (0.5).

</details>

**Q4.** Why is the choice of metric the central dispute in perturbation prediction?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because a model that simply predicts the average perturbation response scores well under the metrics that were conventionally reported, so the metric determines whether a result means anything at all. The reason is structural: perturbations share a large common component consisting of stress and proliferation programmes and the generic downstream consequences of disrupting almost any gene, so that common component accounts for much of the variance in any perturbed profile. Raw Pearson correlation between predicted and measured post-perturbation profiles is therefore close to useless, since it is dominated by baseline expression which is identical across perturbations and which any method reproduces. Pearson delta improves on this by correlating the predicted change with the measured change, removing the baseline, but it still rewards getting the shared response right. A perturbation-referenced Pearson delta goes further by removing what is called the predict-the-mean degeneracy, and this is the metric to insist upon. Perturbation discrimination scores are the most informative of all, since they ask whether the model can identify which perturbation produced a given profile, a question on which a mean predictor scores at chance by construction and therefore cannot be gamed by capturing the common response. The practical rule that follows, and which transfers to the whole literature including GEARS, is that any perturbation-prediction result reported only as a Pearson correlation, or even as a delta correlation, without an accompanying mean-predictor baseline, is uninterpretable; and relative improvements such as a reported fifty per cent gain in distinguishing perturbation effects must be read alongside absolute values, because a fifty per cent relative improvement on a low base remains a poor score.

**Grading keywords:** a mean predictor scores well, so the metric decides whether a result is meaningful (0.5); the shared stress and proliferation response explains why (0.5); raw Pearson is dominated by baseline expression; Pearson Δ removes baseline but still rewards the common response (0.75); perturbation-referenced Δ removes the predict-the-mean degeneracy; discrimination cannot be gamed by a mean predictor (0.75); the rule about mandatory mean baselines and reading relative against absolute gains (0.5).

</details>

**Q5.** What was State's distinguishing claim, and what is its status?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Its distinguishing claim was that it is, to the authors' knowledge, the first model to consistently beat simple linear baselines. This matters because of the standing challenge set by Ahlmann-Eltze and colleagues in 2025, who found that simple linear baselines matched or beat deep learning models on unseen single perturbations, a result that had left the field unable to demonstrate that any deep model added value. State's claim is the right kind of claim because it names the actual bar instead of comparing only against other deep models, which is what the field had been doing. It is nonetheless to be scrutinised, because both "consistently" and "simple linear baselines" carry weight: the announcement does not specify which linear baselines were used, how they were fitted, on which splits or under which metric, and a linear model's strength depends heavily on its features, since a ridge regression on gene embeddings is a substantially different proposition from one on perturbation identity alone. As of late 2026 the claim is contested. Independent work reports that Zo-1, a model with no pretraining corpus at all, beats State on cross-context genetic transfer in eighty-six of ninety-two paired comparisons, leads both of State's arms on every cell line in Tahoe chemical transport, and achieves a pooled Pearson delta of zero point seven five six on zero-shot cell lines against State's zero point five nine seven. So the honest position is that State represented a real methodological advance in formulation and scale, that its specific priority claim over linear baselines has not survived independent comparison, and that the question of whether large-scale pretraining helps for this task remains open.

**Grading keywords:** the claim, first to consistently beat simple linear baselines (0.5); the Ahlmann-Eltze context and why naming the real bar is the right move (0.75); scrutiny of which baselines, features and splits, unspecified in the announcement (0.5); contested by Zo-1, with 86 of 92, every Tahoe line, and 0.756 against 0.597 (0.75); balanced conclusion (0.25).

</details>

**Q6.** Explain the "retrieval beats pretraining" result and why it is significant beyond this paper.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Zo-1 is a perturbation-response model with no pretraining corpus whatever: a kernel retrieves measured responses to related perturbations, and an operator of about half a million parameters, fitted in closed form on a central processing unit in roughly six seconds, transports those responses into the query context, after which a recentred flow adds cell-level shape without altering the mean and a decoder produces counts. The authors describe it as retrieval and rescaling. Its significance is that if such a model matches or beats one trained on over one hundred million perturbed cells, then what the large model learned is largely recoverable by looking up similar perturbations, which reframes the enterprise: the useful content may reside in the data rather than in the weights, in which case the right artefact to build is a well-curated and queryable atlas rather than a set of model parameters. The result is significant beyond this paper because it is the third independent convergence on the same confound. The nearest-training-cell-type baseline in GET's evaluation makes the same point for cell-type generalisation, namely that a high score is compatible with retrieval rather than prediction; the zero-shot evaluation of single-cell foundation models showed frozen embeddings failing to beat simple alternatives such as highly variable gene selection; and the linear baselines paper showed deep perturbation models failing to beat linear models. Fairness requires stating the limits on both sides: the critique explicitly does not claim pretrained models are useless, arguing more narrowly that scale has improved representation quality more reliably than perturbation accuracy; Zo-1 itself under-calls differential expression and loses recall on every Tahoe line, and its reliability head ranks poorly on that split; and retrieval has a structural ceiling that a trained model does not, in that it cannot answer about a perturbation with no measured relatives, which is precisely the case for which prediction is wanted.

**Grading keywords:** describes Zo-1 accurately, kernel retrieval plus a 0.52 M-parameter closed-form operator in ~6 s on CPU, recentred flow, decoder (0.75); the implication that the data rather than the weights carry the content, favouring a queryable atlas (0.75); the three-way convergence with GET's retrieval baseline, scFM zero-shot, and linear baselines (0.75); fairness on both sides, the narrow claim, Zo-1's DE recall and reliability weaknesses, and retrieval's ceiling for unrelated perturbations (0.5).

</details>

**Q7.** Arc states that observational data cannot establish causation. Why does that undercut the headline training figures?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because the two corpora are not interchangeable and only one of them bears on the task. Arc reports training on nearly one hundred and seventy million observational cells and over one hundred million perturbational cells, and the larger figure is the observational one, but Arc also states that single-cell RNA sequencing is observational and generally insufficient for inferring causal relationships, and that even with observational data from millions of cells a virtual cell model cannot isolate the causal effects from which observed correlations emerge. The task the model is built for is explicitly causal: given an intervention on a gene or a compound exposure, predict the resulting change. Observational data show which genes covary across cells, and covariation arises from shared regulation, shared cell identity and shared technical structure as readily as from any causal path, so no amount of it determines what happens when a gene is forced down. What observational data can supply is a representation — a coordinate system in which cells of similar type lie near one another — which is exactly what the State Embedding module is for, and tellingly that module turns out not to improve results over working in gene space. So the headline figure most relevant to the model's purpose is the perturbational one, and the observational figure, although larger and more quotable, contributes to the half of the architecture whose value is least demonstrated. The general lesson is that when a model's training data are reported as a single aggregate, it is worth asking which portion is informative for the specific task, since scale in the wrong modality is not scale at all.

**Grading keywords:** the two corpora differ in kind and only perturbational data bear on an interventional task (0.75); quotes Arc's own statement about observational insufficiency (0.5); covariation has non-causal sources, so observational scale cannot determine intervention effects (0.75); observational data support representation, which is the module shown not to help (0.5); the general lesson about disaggregating reported training scale (0.25).

</details>

**Q8.** Design the evaluation that would settle whether State's pretraining is worth it.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The question is whether large-scale pretraining contributes beyond what retrieval and simple models provide, so every arm must be scored on identical splits, identical metrics and identical cell sets. The mandatory baselines are four: a train-mean predictor, which exposes the predict-the-mean degeneracy; a ridge or linear model on perturbation features, which is the Ahlmann-Eltze bar; a pure retrieval baseline that returns the measured response of the nearest perturbation by some fixed similarity, which is the Zo-1 lesson stripped to its essentials; and State with randomly initialised weights fine-tuned identically, which isolates pretraining from architecture. The primary metric would be perturbation-referenced Pearson delta together with a perturbation discrimination score, since neither can be satisfied by predicting the mean, with differential expression recall and direction accuracy reported alongside because the critique of Zo-1 is precisely that it under-calls differential expression, and no single metric should decide. Splits must be stratified by the kind of generalisation being claimed and reported separately rather than pooled: held-out perturbations within a seen cell context, held-out cell contexts with seen perturbations, and both unseen, since these differ enormously in difficulty and a pooled figure is dominated by the easiest. Crucially, every split must be reported alongside a measure of how many closely related perturbations exist in training for each test perturbation, because that quantity determines what retrieval can achieve and therefore how much room a trained model has to add value; the decisive regime is test perturbations with no close relatives, where retrieval must fail and a genuine model should not. I would fix set size and sampling across arms, since set-level attention makes predictions depend on both, report variability across seeds and across resampled sets, and include at least one evaluation outside cancer cell lines, in primary cells or tissue, since all seventy training contexts are cultured lines and transfer beyond them is the untested claim that matters most for any biological application.

**Grading keywords:** four mandatory baselines, train-mean, linear or ridge, pure retrieval, and randomly initialised State fine-tuned identically (0.75); perturbation-referenced Δ plus discrimination, with DE recall and direction alongside (0.75); splits stratified by generalisation type and reported separately, not pooled (0.5); report relatedness of test perturbations to training, with the no-close-relatives regime as decisive (0.75); fix set size and sampling, report seed and resampling variability, and test outside cancer cell lines (0.5).

</details>

**Q9.** Where does State sit relative to GEARS, and what has actually improved?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** GEARS predicts a perturbation's effect by representing each gene in a Gene Ontology-derived knowledge graph and using a graph neural network to produce a perturbation embedding, so that a gene never perturbed in training inherits a representation from its annotated neighbours; its generalisation therefore depends on external annotation and is strongest where biology is already well described. State takes the opposite route, relying on scale rather than on prior knowledge: it trains on the largest assembled perturbation corpus and learns the transition directly, with a transformer attending over sets of cells so that the prediction concerns a population's distributional shift rather than a single cell's profile. Three things have genuinely improved. The formulation is better, since set-to-set prediction correctly treats the response as a distribution and avoids the artificial pairing of control and perturbed cells that per-cell models require. The evaluation culture is better, because State's distinguishing claim was framed against linear baselines rather than against other deep models, which is the comparison that matters and which the field had been avoiding. And the data situation is better, since the assembly of the Arc Virtual Cell Atlas and datasets such as Tahoe-100M is a durable contribution independent of any model. What has not been established is that large-scale pretraining helps: the linear-baseline claim is contested by a retrieval model with no pretraining at all, State's own embedding arm does not beat its gene-space arm, Arc itself concedes that observational data cannot establish causation, and all seventy training contexts are cultured cancer cell lines so transfer to primary tissue is untested. The fair summary is that the problem has been better posed and better resourced without yet being solved, which is also the summary for GEARS and is the honest thing to say about this area as a whole.

**Grading keywords:** GEARS uses a GO knowledge graph with a GNN, generalising via annotation and strongest where biology is known (0.75); State uses scale and set-level attention, learning the transition directly (0.5); three genuine improvements, formulation, evaluation culture, and the data assembly as a durable contribution (0.75); what is unestablished, contested baseline claim, embed arm not beating gene arm, Arc's causation admission, cancer-line-only training (0.75).

</details>

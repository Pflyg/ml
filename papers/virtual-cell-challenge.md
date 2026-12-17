# The Virtual Cell Challenge and the Delta Gap

**Sources:** Arc Institute, **Virtual Cell Challenge 2025** (Roohani *et al.*, 2025) and [**Virtual Cell Challenge 2026**](https://arcinstitute.org/news/virtual-cell-challenge-2026) · evaluation code: [`cell-eval`](https://github.com/ArcInstitute/cell-eval) and `pdex` · Gao, **"The Delta Gap: cellular world models for perturbation response prediction are far harder than global correlation implies"** (2026) · Ahlmann-Eltze, Huber & Anders, *Nature Methods* 22(8):1657–1661 (2025) — see [the baselines page](papers/perturbation-baselines.md) · "Retrieval, not pretraining: Zo-1 sets the state of the art in single-cell perturbation prediction" (2026).
**Lecture link:** L12 — **how perturbation models are actually judged**, and why nearly every headline in this area has been revised. Read with [State](papers/state.md), [GEARS](papers/gears.md), [the linear-baselines paper](papers/perturbation-baselines.md), [the scFM zero-shot critique](papers/scfm-zeroshot.md).
**Keywords:** Virtual Cell Challenge, H1 hESC, held-out perturbation, zero-shot cell context, perturbation discrimination score, PDS, differential expression score, DES, mean absolute error, Pearson delta, perturbation-referenced delta, train-mean baseline, predict-the-mean degeneracy, Delta Gap, global correlation, cell-eval, generalist leaderboard, retrieval

**2026:** [TxPert](papers/txpert.md) — split-half reproducibility as the right ceiling · [the low-rank decoder bottleneck](papers/low-rank-bottleneck.md).


> **🔑 THE TASK, PRECISELY**
>
> | | 2025 | 2026 |
> |---|---|---|
> | **Setting** | (cite index="41-1">Predict within a single measured context from a small set of training data from the same context: H1 human embryonic stem cell perturbation data, generalizing to held-out perturbations in the same cells.</cite> | (cite index="41-1">Zero-shot across cellular contexts — predicting perturbation responses in cell contexts a model has never seen.</cite> |
> | **Input** | A perturbation specification + unperturbed H1 cells | A perturbation + a cell context not in training |
> | **Output** | Predicted post-perturbation single-cell expression | Same |
> | **Split** | (cite index="48-1">300 perturbations from H1 hESCs selected with stratified effect sizes, partitioned into training (150), public test (50) and private test (100).</cite> | Across contexts |
> | **Scale** | (cite index="48-1">Over 1,200 teams and over 300 final submissions.</cite> | — |

> **TL;DR.** This page is about **the measuring instrument, not a model** — and in perturbation prediction the instrument has repeatedly been the problem. Three results define the area. (1) [Linear baselines match deep models](papers/perturbation-baselines.md) on unseen perturbations. (2) A **retrieval** model with no pretraining and 0.52 M parameters beats [State](papers/state.md) on most comparisons. (3) **The Delta Gap**: (cite index="74-8">global correlation hides how poorly models do per perturbation, so the field's apparent accuracy is inflated.</cite> The common cause is that perturbations share a large response, so **a model predicting the average scores well** — and the Challenge exists largely to design metrics a mean predictor cannot pass.

> **🧭 EXAM USE.** This is the highest-leverage page in the perturbation block, because it supplies the critique for every model in it. Know (1) **the predict-the-mean degeneracy** and which metrics defeat it; (2) **the Delta Gap** argument — global versus per-perturbation evaluation; (3) **why the 2025→2026 task change matters**; (4) the mandatory baseline list.

---

## 1. The predict-the-mean degeneracy

🧮 **The mechanism, which everything else follows from.** Perturb a gene and the cell responds in two parts: a **common** response shared with most perturbations (stress, proliferation arrest, the generic consequences of removing a functioning component) and a **specific** response characteristic of that gene. The common part is large; the specific part is small. Now consider predicting the post-perturbation profile and scoring by correlation with truth:

| Predictor | Why it scores well | What it knows |
|---|---|---|
| **Unperturbed profile** | Post-perturbation expression ≈ baseline expression; most genes barely move | Nothing about perturbation |
| **Train-mean** (average perturbed profile) | Captures baseline **and** the common response | Nothing about *which* gene was perturbed |

**A train-mean predictor ignores its own input entirely and still scores well.** That is the degeneracy, and it means a headline correlation is uninterpretable without the baseline beside it. (cite index="74-6">Comparisons against "Linear model", "Ridge" and "Train mean" baselines find the train-mean baseline strong on several scPerturBench columns</cite>, and on one Systema split (cite index="74-5">Zo-1 reaches Pearson Δ 0.734 against 0.70 for the perturbed-mean baseline</cite> — a 0.034 margin over a predictor that uses no information about the perturbation at all.

⚖️ **The metric ladder, which is the examinable content.**

| Metric | What it removes | Can a mean predictor pass? |
|---|---|---|
| **Pearson** (raw profiles) | Nothing | **Yes, easily** — dominated by baseline expression |
| **Pearson Δ** | Baseline expression | **Yes** — still rewards the common response |
| **Pearson Δ_pert** | (cite index="74-4">Removes the predict-the-mean degeneracy</cite> | **No** |
| **Perturbation discrimination (PDS)** | Asks *which* perturbation produced a profile | **No** — a mean predictor is at chance by construction |
| **Differential expression score (DES)** | Scores the called DE genes | Partly — depends on the DE set's definition |

**The rule to carry into an exam: if a perturbation-prediction result is reported without a train-mean baseline, it is uninterpretable.** This applies identically to [GEARS](papers/gears.md) and [State](papers/state.md).

---

## 2. The Challenge design

(cite index="48-1">Three hundred perturbations from H1 human embryonic stem cells were selected with stratified effect sizes and partitioned into 150 training, 50 public test and 100 private test perturbations; the competition permits the use of public or proprietary data. Initial evaluations relied on mean absolute error, a differential expression score, and a PerturBench-motivated perturbation discrimination score; later a broader set of metrics was introduced to establish a separate Generalist leaderboard.</cite>

🧮 **Four design decisions worth being able to justify.**

**(i) Stratified effect sizes.** Perturbations vary enormously in how much they do, and most do little. A random split would be dominated by weak perturbations where the measured change is mostly noise, so the benchmark would mostly measure noise-fitting. Stratifying ensures strong, moderate and weak perturbations are all represented and allows performance to be reported by stratum — which matters because a model may do well only on the large effects that are easiest.

**(ii) A private test set.** With a public leaderboard and 300 submissions, repeated evaluation against public test data is **adaptive overfitting**: each submission leaks information about the test labels, and after hundreds of attempts the leaderboard ranks the fitting of that particular test set. A held-back private set is the only defence.

**(iii) Permitting external data.** Unusual for a benchmark, and the right choice here, because the realistic use of such a model is to exploit everything already measured. But it means the competition measures *systems* rather than architectures, and that a well-chosen retrieval corpus is a legitimate way to win — which is exactly what happened.

**(iv) Three metrics, not one.** MAE, DES and PDS stress different failures: MAE penalises miscalibrated magnitude, DES asks whether the right genes move, PDS asks whether the response is perturbation-specific. A model can be good at one and poor at another — (cite index="74-9">Zo-1 under-calls differential expression and loses DE recall on every Tahoe line</cite> while leading on Δ metrics — **so a single-number leaderboard would have hidden the trade-off**, which is presumably why the Generalist leaderboard was added.

---

## 3. 2025 → 2026: why the task changed

(cite index="41-1">The 2025 Challenge asked models to predict within a single measured context based on a small set of training data from the same context. The 2026 task is zero-shot across cellular contexts.</cite>

🧮 **Why the first task was too easy, and in a specific way.** Predicting a held-out perturbation *within* H1 cells, given 150 perturbations measured in those same cells, is largely an interpolation problem: the common response in that context is directly estimable from the training perturbations, and a nearest-neighbour over perturbation similarity covers much of the rest. That is why retrieval does so well, and it is why beating the train-mean baseline by a small margin was the typical outcome. **The within-context task therefore cannot distinguish a model that understands perturbation biology from one that interpolates between measured responses in a fixed context.**

The cross-context task removes exactly that. A model must now predict in a cell context with **no** measured perturbations, so the common response in that context is not estimable from training and must be inferred from the context itself. This is where retrieval has a structural ceiling — there is nothing local to retrieve — and where a genuine model of cellular response should show its advantage. **The redesign is an admission that the 2025 metrics did not separate the hypotheses, and it is the correct response.** It also matches where the published models are weakest: (cite index="74-2">Zo-1's reported advantage over State is specifically on cross-context genetic transfer, 86 of 92 paired comparisons</cite>, so even the harder task is not yet being won by the large pretrained models.

---

## 4. The Delta Gap

(cite index="74-8">The Delta Gap argues that benchmark metrics are generous: global correlation hides how poorly models do per perturbation, so the field's apparent accuracy is inflated.</cite>

🧮 **The argument, which is worth being able to reconstruct.** Suppose you pool all (perturbation, gene) predictions and compute one correlation. That global number is dominated by **between-perturbation** variance — the fact that strong perturbations move many genes and weak ones move few — which a model can capture by predicting *how much* a perturbation does without knowing *what* it does. Computing the correlation **within** each perturbation and then averaging removes that between-perturbation variance and asks only whether the right genes moved in the right direction for each perturbation individually. The two can diverge sharply: a model can have a high pooled correlation and near-zero average per-perturbation correlation.

**The analogy to hold on to is [Decima](papers/decima.md)'s two correlations** — 0.80 per pseudobulk across genes versus 0.58 per gene across contexts. Same structure: pooling across one axis hides failure on the other, and the axis you pool over determines what the number means. **Whenever a paper reports one aggregate correlation, ask which axis it was computed along and what the other axis would give.**

⚖️ **The metrics are paired and bootstrapped in the better work.** (cite index="74-4">Metrics are paired per perturbation and bootstrapped 10,000 times, with Holm correction for multiple tests.</cite> This is the right standard: paired comparisons per perturbation rather than a difference of aggregates, resampling for uncertainty, and correction for testing many cell lines and metrics.

---

## 5. The three convergent critiques

| Critique | Finding | Implication |
|---|---|---|
| **[Linear baselines](papers/perturbation-baselines.md)** (2025) | (cite index="74-6">Simple linear baselines matched or beat deep models on unseen single perturbations</cite> | Deep learning's contribution is unestablished |
| **Retrieval** (2026) | (cite index="74-2">A 0.52 M-parameter retrieval model beats State on 86 of 92 cross-context comparisons</cite> | The data, not the weights, may carry the content |
| **Delta Gap** (2026) | Global correlation inflates apparent accuracy | The metrics were measuring the wrong thing |

🧮 **Why they are one critique, not three.** Each identifies a way in which **apparent performance can be achieved without modelling perturbation biology**: by predicting the mean, by looking up a similar perturbation, or by getting effect magnitude right while getting the identity wrong. All three are permitted by evaluations that pool across perturbations and omit trivial baselines. **The field's problem has been evaluation design rather than modelling ambition**, which is why the Challenge — a benchmark, not a model — is the most consequential artefact in this area.

⚖️ **Be fair about what the critiques do not say.** (cite index="74-7">The retrieval paper does not claim pretrained models are useless; its argument is narrower, that scale has improved representation quality more reliably than perturbation accuracy, and that the field needs better ways to embed cellular context.</cite> Retrieval also fails where it matters most — a perturbation with no measured relatives — which is the case prediction is wanted for, and (cite index="74-9">its scPerturBench comparisons are not a leadership claim because the published methods were not re-run.</cite>

---

## 6. Limitations of the benchmark itself

- **One cell context in 2025** (H1 hESCs), which is a stem cell line and not representative of primary cells or tissue.
- **CRISPR knockdown is partial and variable**, so the target is noisy and bounds achievable correlation; the benchmark does not report its own test–retest reliability, which is what would tell competitors how much headroom exists.
- **DE-gene sets are defined from the data**, so the DES metric conditions partly on the answer — the same issue as [GEARS](papers/gears.md)'s top-20 DE restriction.
- **Transcriptome, not phenotype**: predicting expression is not predicting function, fitness or morphology.
- **Permitting external data** makes the competition a test of systems, and a strong proprietary corpus is an advantage unrelated to method quality (§2).
- **Adaptive overfitting** is mitigated by the private split but not eliminated across years, since the 2025 data are now public.
- **Metrics continue to change**, which is correct but makes cross-year comparison of absolute numbers invalid.

---

## 7. Exam-style questions

**Q1.** Explain the predict-the-mean degeneracy.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** When a gene is perturbed the cell's response consists of two parts: a common response shared with most other perturbations, comprising stress programmes, proliferation arrest and the generic consequences of removing a functioning component, and a specific response characteristic of that particular gene. The common part is large and the specific part is small. Consequently a predictor that outputs the average perturbed profile across all training perturbations, while entirely ignoring which gene was perturbed, captures both the baseline expression and the common response, and therefore achieves a high correlation with any individual perturbation's measured profile. An even simpler predictor that returns the unperturbed profile also scores well, because most genes barely move. The degeneracy is that these predictors use no information about their own input and nevertheless score well under the metrics that were conventionally reported, which means a headline correlation conveys nothing unless a train-mean baseline is reported beside it. The magnitude of the problem is visible in published numbers: on one Systema split a current method reaches a Pearson delta of zero point seven three four against zero point seven zero for the perturbed-mean baseline, a margin of about three hundredths over a predictor that knows nothing about the perturbation, and the train-mean baseline is reported as strong on several columns of scPerturBench. The practical rule is that any perturbation-prediction result lacking a train-mean baseline is uninterpretable, and this applies equally to GEARS and to State.

**Grading keywords:** response splits into a large common part and a small specific part, with the common part named (0.75); a train-mean predictor captures baseline plus common response while ignoring its input (0.75); the unperturbed profile also scores well since most genes barely move (0.25); cites the 0.734 versus 0.70 margin or the scPerturBench finding (0.5); the rule that results without a train-mean baseline are uninterpretable (0.5).

</details>

**Q2.** Rank the metrics by how well they defeat a mean predictor.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Raw Pearson correlation between predicted and measured post-perturbation profiles is the weakest, because it is dominated by baseline expression, which is identical across all perturbations and which any method reproduces, so a mean predictor passes it easily. Pearson delta is better, correlating the predicted change against the measured change and thereby removing the baseline, but it still rewards a model for capturing the common response shared across perturbations, so a mean predictor still performs well. A perturbation-referenced Pearson delta is substantially better because it is explicitly constructed to remove the predict-the-mean degeneracy, and a mean predictor does not pass it. The perturbation discrimination score is the strongest of the correlation-type metrics, since it asks which perturbation produced a given profile rather than how similar the profile is to truth, and a mean predictor is at chance on it by construction because it emits the same output regardless of the perturbation, so the metric cannot be satisfied without perturbation-specific information. A differential expression score sits somewhat apart: it asks whether the right genes were called as moving, which is informative and complementary, but how far a mean predictor passes it depends on how the differential expression set is defined, and if that set is derived from the measured data then the metric partly conditions on the answer, which is the same problem as GEARS's top-twenty differentially expressed gene restriction. The practical consequence is that several metrics should be reported together, because a model may lead on delta metrics while under-calling differential expression, as has been reported, and a single-number leaderboard would conceal that trade-off.

**Grading keywords:** correct ranking, raw Pearson weakest because baseline dominates, then Pearson Δ, then Δ_pert, then PDS (0.75); explains why PDS cannot be passed, a mean predictor is at chance by construction (0.5); DES is complementary but depends on how the DE set is defined, conditioning on the answer, as in GEARS (0.75); multiple metrics are needed because models trade off between them (0.5).

</details>

**Q3.** Justify three design decisions in the 2025 Challenge.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** First, perturbations were selected with stratified effect sizes. Perturbations vary enormously in how much they do and most do very little, so a random sample of three hundred would be dominated by weak perturbations whose measured change is largely noise, and the benchmark would therefore mostly measure how well a model fits noise; stratification guarantees that strong, moderate and weak perturbations are all represented and allows performance to be reported by stratum, which matters because a model may succeed only on the large effects that are easiest to predict. Second, the three hundred perturbations were split into one hundred and fifty training, fifty public test and one hundred private test, and the private split is essential: with a public leaderboard, over twelve hundred teams and more than three hundred final submissions, repeated evaluation against public test data constitutes adaptive overfitting, since each submission leaks information about the test labels and after hundreds of attempts the leaderboard ranks how well that particular test set has been fitted rather than how well the task has been solved. Third, the competition permits the use of public or proprietary data, which is unusual for a benchmark but is the right choice here because the realistic use of such a model is to exploit everything already measured; the consequence, which should be acknowledged, is that the competition evaluates systems rather than architectures, and a well-chosen retrieval corpus becomes a legitimate route to winning, which is in fact what happened. A fourth decision worth mentioning is the use of three metrics rather than one, since mean absolute error, the differential expression score and the perturbation discrimination score stress different failure modes and a single aggregate would have hidden the trade-offs between them.

**Grading keywords:** stratified effect sizes because most perturbations are weak, so a random split would measure noise-fitting; enables per-stratum reporting (0.75); the private split defends against adaptive overfitting given 300+ submissions, with the leakage mechanism explained (0.75); external data permitted because it matches realistic use, but makes it a test of systems where a retrieval corpus can win (0.75); multiple metrics stress different failures (0.25).

</details>

**Q4.** Why did the task change from within-context to cross-context, and why is that the right change?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The 2025 task asked models to predict held-out perturbations within a single measured context, namely H1 human embryonic stem cells, given a training set of perturbations measured in those same cells; the 2026 task is zero-shot prediction in cellular contexts the model has never seen. The first task was too easy in a specific and diagnostic way: because one hundred and fifty perturbations were measured in the same cells as the test perturbations, the common response in that context is directly estimable from the training data, and a nearest-neighbour over perturbation similarity covers much of what remains, so the problem is largely interpolation between measured responses in a fixed context. That is why retrieval-based approaches perform so well and why beating the train-mean baseline by a small margin was the typical outcome, and it means the within-context task cannot distinguish a model that understands perturbation biology from one that interpolates. The cross-context task removes exactly that affordance, because a model must predict in a context with no measured perturbations, so the common response there is not estimable from training and must be inferred from the context itself; retrieval then has a structural ceiling, since there is nothing locally measured to retrieve, and a genuine model of cellular response should show its advantage. The redesign therefore amounts to an admission that the 2025 metrics did not separate the competing hypotheses, which is the correct response to that discovery rather than a concession. It is also consistent with where the published models are weakest, since the reported advantage of a retrieval model over State is specifically on cross-context genetic transfer, winning eighty-six of ninety-two paired comparisons, so even the harder task is not currently being won by the large pretrained models.

**Grading keywords:** states both tasks correctly (0.5); within-context is interpolation because the common response is estimable from training perturbations in the same cells and nearest-neighbour covers the rest (0.75); so it cannot separate understanding from interpolation, hence small margins over train-mean (0.5); cross-context removes local retrieval, giving retrieval a structural ceiling (0.75); the redesign is the right response, and retrieval still leads on cross-context transfer (0.5).

</details>

**Q5.** Reconstruct the Delta Gap argument.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The argument concerns which axis a correlation is pooled over. If all predictions are pooled across perturbations and genes and a single global correlation is computed, that number is dominated by between-perturbation variance, which is to say by the fact that strong perturbations move many genes substantially while weak perturbations move few genes slightly. A model can capture that variance by predicting how much a perturbation does without knowing what it does, since predicting the magnitude of a response is a much easier problem than predicting its content. If instead the correlation is computed within each perturbation separately and then averaged, the between-perturbation variance is removed by construction and the metric asks only whether, for each perturbation individually, the right genes moved in the right direction. The two quantities can diverge sharply, so a model may exhibit a high pooled correlation alongside a near-zero average per-perturbation correlation, which is why the argument concludes that global correlation hides how poorly models perform per perturbation and that the field's apparent accuracy has been inflated. The structure is identical to a discrepancy visible elsewhere in the course: Decima reports a Pearson correlation of zero point eight computed per pseudobulk across genes but only zero point five eight computed per gene across contexts, and the gap arises for the same reason, namely that pooling along one axis conceals failure along the other. The general rule to apply is that whenever a paper reports a single aggregate correlation, one should ask which axis it was computed along and what the complementary axis would give, since the axis chosen determines what the number means. The better recent work handles this properly by pairing metrics per perturbation and bootstrapping them, with correction for multiple testing.

**Grading keywords:** a pooled global correlation is dominated by between-perturbation variance, capturable by predicting magnitude rather than content (0.75); per-perturbation correlation then averaged removes that variance and asks the right question (0.75); the two can diverge sharply, hence inflated apparent accuracy (0.5); the Decima 0.80-versus-0.58 parallel and the general rule about which axis was pooled (0.5); paired per-perturbation bootstrapped metrics with multiple-testing correction as the remedy (0.25).

</details>

**Q6.** The three critiques are really one. Explain.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Each critique identifies a different route by which apparent performance can be obtained without modelling perturbation biology at all. The linear-baselines result shows that simple linear models match or beat deep models on unseen single perturbations, which means performance can be reached by capturing the broad structure of responses without any learned representation of perturbation mechanism. The retrieval result shows that a model with no pretraining corpus and about half a million parameters, which looks up measured responses to related perturbations and rescales them, beats a model trained on over one hundred million perturbed cells on most comparisons, which means performance can be reached by looking up a similar perturbation rather than by understanding any. The Delta Gap shows that a high global correlation can be obtained by predicting how large a response is while getting its content wrong, because pooling across perturbations rewards magnitude. So the three name three shortcuts: predict the mean, retrieve a neighbour, and get the magnitude right. What unites them is that all three are permitted by evaluations that pool across perturbations and omit trivial baselines, and all three are closed by the same remedies, namely per-perturbation paired metrics, perturbation-referenced or discrimination-based scoring, mandatory train-mean and retrieval baselines, and test perturbations without close measured relatives. The conclusion is that the field's limiting problem has been evaluation design rather than modelling ambition, which is why a benchmark rather than a model is the most consequential artefact in this area, and why the 2026 redesign toward cross-context prediction matters more than any individual architecture released in the same period.

**Grading keywords:** three shortcuts named and mapped to the three critiques, mean, retrieval, magnitude (0.75); all are permitted by pooling across perturbations and omitting trivial baselines (0.75); shared remedies, per-perturbation paired metrics, discrimination scoring, mandatory baselines, unrelated test perturbations (0.75); the conclusion that evaluation design rather than modelling has been limiting (0.5).

</details>

**Q7.** State the mandatory baseline list and why each is needed.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Four baselines are mandatory. The unperturbed profile establishes how much of the score is obtained by predicting no change at all, which is substantial because most genes do not move. The train-mean, that is the average perturbed profile over the training perturbations, establishes how much is obtained by capturing the common response while ignoring which perturbation was applied; this is the single most important baseline, since published margins over it have been as small as a few hundredths. A linear or ridge model on perturbation features establishes the bar set by the Ahlmann-Eltze result, and it must be the strongest reasonable version, because a linear model's performance depends heavily on its features and a ridge regression on gene embeddings is a different proposition from one on perturbation identity alone. A pure retrieval baseline, returning the measured response of the nearest perturbation under a fixed similarity, establishes how much is obtainable by lookup, which is now known to be most of it on within-context tasks. To these I would add a fifth where the architecture permits it, namely the same model randomly initialised and fine-tuned identically, which isolates the contribution of pretraining from that of architecture and task head. Alongside the baselines, two reporting requirements matter as much: results stratified by the kind of generalisation claimed, since held-out perturbations within a seen context, held-out contexts with seen perturbations, and both unseen differ enormously in difficulty and a pooled figure is dominated by the easiest; and, for each test perturbation, a measure of how many closely related perturbations exist in training, because that quantity bounds what retrieval can achieve and therefore defines how much room a trained model has to add value, making the no-close-relatives regime the decisive one.

**Grading keywords:** unperturbed profile, train-mean, strongest linear or ridge, and pure retrieval, each with its rationale (0.75); the train-mean is the most important given tiny published margins (0.5); random initialisation fine-tuned identically to isolate pretraining (0.5); stratification by generalisation type rather than pooling (0.5); relatedness of test perturbations to training as the decisive stratification (0.5).

</details>

**Q8.** What are the benchmark's own limitations?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Several, and a good answer separates those intrinsic to the biology from those that are design choices. On the biology: the 2025 task uses a single cellular context, H1 human embryonic stem cells, which is a stem cell line and unrepresentative of primary cells or of tissue, so nothing about transfer to physiologically relevant settings is established; CRISPR knockdown is partial and variable in efficiency, so the measured target is itself noisy and places a ceiling on the correlation any method can achieve, and crucially the benchmark does not report its own test–retest reliability between replicates, which is precisely the number competitors would need in order to know how much headroom remains; and the read-out is the transcriptome, so predicting expression is not predicting function, fitness or morphology, which is what one ultimately wants. On the design: the differential expression gene sets are defined from the measured data, so that metric partly conditions on the answer, the same issue as GEARS's top-twenty restriction; permitting external data makes the competition an evaluation of systems rather than architectures, so a strong proprietary corpus confers an advantage unrelated to method quality; adaptive overfitting is mitigated within a year by the private split but not across years, since the 2025 data including the held-out perturbations are now public; and the metric set has deliberately expanded over time, which is the correct response to the degeneracy problems but means absolute numbers cannot be compared across years. None of these undermines the benchmark, which remains the most consequential artefact in this area, but each should be stated when a leaderboard position is quoted.

**Grading keywords:** separates biological from design limitations (0.25); single stem-cell context, unrepresentative of primary cells (0.5); partial and variable knockdown bounds achievable correlation, with no reported test–retest reliability (0.75); transcriptome is not phenotype (0.25); DE sets defined from data, external data makes it a systems test, cross-year adaptive overfitting, changing metrics preventing cross-year comparison (0.75).

</details>

**Q9.** How would you design the 2027 Challenge?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** I would keep the cross-context framing, since it is what defeats local retrieval, and change four things. First, I would publish the benchmark's own reliability: the test–retest correlation between experimental replicates for every metric, stratified by effect size, so that competitors and readers know the ceiling and can interpret a score as a fraction of achievable rather than as an absolute. Second, I would make the relatedness of each test perturbation to all public data an explicit, reported axis of the leaderboard, with a designated subset of test perturbations having no close measured relatives in any public corpus; because external data are permitted, this is the only way to separate retrieval from modelling, and it should be the headline stratum rather than a supplementary analysis. Third, I would require every submission to be accompanied by the four mandatory baselines run under identical conditions by the organisers rather than by the entrant, so that margins over the train-mean, the unperturbed profile, a strong ridge model and a pure retrieval baseline are reported for every entry automatically, which removes the possibility of a leaderboard dominated by models with uninformative margins. Fourth, I would extend the read-out beyond the transcriptome for at least one task — a growth or morphological phenotype measured on the same perturbations — since the stated goal is a virtual cell and expression is an intermediate; this would also break the circularity whereby differential expression sets are defined from the same data they score. I would retain the multi-metric Generalist leaderboard, with metrics paired per perturbation and bootstrapped with multiple-testing correction, and additionally require calibrated uncertainty, scoring whether a model knows which of its predictions to trust, because a model that abstains well is more useful for experimental prioritisation than one with a slightly better mean error. Finally I would include at least one primary-cell or tissue context, since all current contexts are cultured lines.

**Grading keywords:** keeps cross-context and publishes replicate test–retest reliability stratified by effect size, so scores read as a fraction of achievable (0.75); relatedness to public data as a reported leaderboard axis with a no-close-relatives headline stratum, necessary because external data are permitted (0.75); organiser-run mandatory baselines for every entry (0.5); a non-transcriptomic phenotype read-out, which also breaks the DE-set circularity (0.5); paired bootstrapped multi-metric scoring plus calibrated uncertainty and abstention (0.5); a primary-cell or tissue context (0.25).

</details>

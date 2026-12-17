# Systema: Systematic Evaluation of Single-Cell Perturbation Models

**Paper:** Systema, *Nature Biotechnology* 44, 1050–1059 (2026) — a systematic benchmark of perturbation-response models with controlled baselines and calibrated metrics. Check the paper for the exact model list, datasets and metric definitions before quoting figures.
**Lecture link:** Perturbation block. Read together with [BiPert](papers/bipert.md), [the Virtual Cell Challenge](papers/virtual-cell-challenge.md), [GEARS](papers/gears.md), [State](papers/state.md) and [the scFM GRN benchmark](papers/scfm-grn-benchmark.md).
**Keywords:** benchmark, systematic evaluation, baseline, mean predictor, non-targeting control, delta metrics, split design, held-out perturbation, held-out cell type, reproducibility ceiling, split-half correlation, calibration, metric artefacts, negative result, reporting standards

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Inputs** | Published perturbation-prediction **models** plus standardised **datasets** (Perturb-seq-style screens, drug screens) |
> | **Controlled variables** | Splits, preprocessing, metrics, tuning budget — all equalised across models, which is the point |
> | **Baselines included** | Control-as-prediction, **mean perturbed profile**, simple linear/bilinear models |
> | **Output** | A ranked, calibrated comparison plus a set of **reporting standards**: what must be reported for a perturbation result to be interpretable |
> | **Headline finding** | Under matched conditions, published deep models' advantages over trivial baselines **largely disappear**, and much of the reported progress is attributable to evaluation choices rather than to modelling |

> **TL;DR.** Perturbation-prediction papers report improvements, but each uses its own splits, preprocessing and metrics. Systema re-runs them under one protocol with the baselines they omitted. The result is that **the ranking changes and the margins shrink**, because the standard metrics are dominated by the part of the profile that does not respond to the perturbation. The paper's lasting contribution is less the ranking than the **protocol**: delta metrics, mean-predictor baselines, perturbation-held-out splits, and calibration against the experimental reproducibility ceiling.

> **🧭 EXAM USE.** This is the paper to cite whenever asked to critique a perturbation result. Be ready to (i) list what a reported number must be accompanied by, (ii) explain why correlation on absolute profiles is near-meaningless, (iii) describe the right split designs and their failure modes, and (iv) say what the reproducibility ceiling is and why it reframes every score.

---

## 0. The problem, in plain terms

🧮 **Why a benchmark paper is needed and not just more models.** Each perturbation paper chooses its own dataset, preprocessing, train/test split, metric and baseline set. Those four choices move results by more than the modelling differences being claimed, so a table of published numbers is not a comparison — the numbers were produced under different conditions and are not commensurable. A benchmark fixes the conditions and varies only the model.

🧮 **The specific thing that goes wrong, and it is arithmetic rather than opinion.** Suppose a perturbation changes 200 of 20,000 genes. Predicting the **unperturbed control** gives you 19,800 genes exactly right. Pearson correlation between predicted and true perturbed profiles is then dominated by the 19,800 and will be close to 1, and a model's "0.95 correlation" is not a measure of its perturbation knowledge but of the fact that cells mostly stay the same. **This is why every number must be on the delta**, and why a mean-predictor baseline must be reported: once you take deltas, the next degenerate solution is to predict the average delta across perturbations, which captures the shared stress and growth-arrest response common to most perturbations.

⚖️ **The three evaluation choices that decide the answer.**

| Choice | Wrong version | Right version | Why it matters |
|---|---|---|---|
| **Target** | Absolute perturbed profile | **Delta** from matched control | Removes the unchanged majority from the score |
| **Baseline** | None, or an untuned linear model | **Control-as-prediction, mean delta, tuned simple model** | Quantifies how much of the score is degenerate |
| **Split** | Random cells | **Held-out perturbations**, stratified by mechanistic relatedness; held-out contexts incl. primary cells | A random cell split leaves the same perturbation in train and test |

---

## 1. The reproducibility ceiling

🧮 **The statistic the field was missing.** Take one perturbation's cells, split them into two halves at random, compute each half's delta independently, and correlate the two. That **split-half correlation** is how well the experiment agrees with itself, and therefore an upper bound on what any model could predict. It is not a nuisance diagnostic — it converts every model score from an uninterpretable absolute into a **fraction of the achievable**.

**Three consequences, each examinable:**

1. A model at 0.4 correlation sounds poor, but if the ceiling is 0.45 it has captured nearly all available signal and the remaining gap is measurement noise.
2. A model at 0.8 sounds excellent, but if the ceiling is 0.95 a sixth of the signal is still unexplained.
3. **Differences between models that are small relative to the ceiling's own uncertainty are not differences at all**, which is why variance across seeds and splits must be reported.

⚖️ **And why this reframes the entire literature.** Reported progress has been measured in correlation points without reference to the ceiling, so it has been impossible to tell whether a field-wide plateau means models have solved the task or benchmarks have run out of signal. **Systema's protocol makes that question answerable**, which is a larger contribution than any ranking.

---

## 2. Split design (Methods)

🧮 **Four split types and what each actually tests.**

| Split | Tests | Failure mode |
|---|---|---|
| **Random cells** | Nothing useful | The same perturbation appears in train and test; measures memorisation |
| **Held-out perturbations** | Generalisation to new interventions | Held-out perturbations may share targets or pathways with training, so the test may require no extrapolation |
| **Held-out perturbations, mechanism-stratified** | Genuine extrapolation | Requires pathway/target annotation; the honest number and usually much lower |
| **Held-out context** | Transfer of response geometry | Another cell line is a weak test; primary cells are the real one |

⚖️ **The reporting rule that follows.** A single headline number over a mixed held-out set conflates easy and hard cases. The informative report is **stratified**: performance on held-out perturbations whose pathway is represented in training, versus those whose is not, reported separately. The first is often close to within-distribution performance; the second is often close to baseline — and conflating them is how an "unseen perturbation" claim is made to look stronger than it is.

---

## 3. What the re-evaluation found

- **Rankings are not stable** across protocols: a model's position depends on the split and metric choice as much as on the model.
- **Margins over trivial baselines shrink substantially** once deltas and mean predictors are used.
- **Simple models are competitive**, consistent with [BiPert](papers/bipert.md)'s bilinear result, which is independent evidence for the same conclusion.
- **Variance is large and usually unreported**: single-seed, single-split results are common and their error bars, once computed, often overlap the differences being claimed.
- **Metric artefacts matter**: highly variable gene selection, normalisation and whether genes are filtered by differential expression all shift results, and a differential-expression filter chosen on the test data is leakage.

---

## Limitations

- **A benchmark inherits its datasets' limits.** If current screens lack strong context-specific interaction, a benchmark on them cannot discover that models capture it; the negative result bounds what is measurable here, not what is true.
- **Model re-implementation risk.** Re-running others' models under a new protocol can under-tune them; the defence is reporting each model's own protocol result alongside the harmonised one, so the harmonisation cost is visible.
- **Metric choice is itself a judgement.** Delta correlation, ranking metrics and set-overlap metrics answer different questions, and no single one is right.
- **A benchmark can ossify a field** by making the measured tasks the only ones pursued, which is an argument for also designing new data rather than only re-scoring old.
- **Mechanism stratification needs annotation** that is incomplete and itself derived from literature, so "novel pathway" is only as clean as the pathway database.

---

## Exam-style questions

**Q1.** Why is correlation on absolute perturbed profiles close to meaningless?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because it is dominated by the genes the perturbation did not change. If a perturbation alters two hundred out of twenty thousand genes, then simply predicting the unperturbed control profile gets nineteen thousand eight hundred genes exactly right, and the correlation between that prediction and the true perturbed profile will be close to one. A reported correlation of zero point nine five therefore measures the fact that cells mostly stay the same rather than any knowledge of the perturbation, and two models differing substantially in perturbation knowledge can report nearly identical correlations. The fix is to evaluate on the delta, the change relative to a matched control, computed per perturbation, which removes the unchanged majority from the score. Taking deltas, however, exposes a second degenerate solution: predicting the average delta across all perturbations scores well because most perturbations share a large common response involving stress, cell-cycle arrest and translational changes, so the mean delta is a decent prediction for any individual perturbation while containing no information about which perturbation was applied. That is why a mean-predictor baseline must be reported alongside every delta metric, since the margin over it, not the absolute value, is what quantifies perturbation-specific knowledge. A third requirement completes the picture: the delta score should be expressed as a fraction of the experimental reproducibility ceiling estimated by split-half correlation, because without it the reader cannot tell whether a modest correlation reflects a weak model or a noisy measurement.

**Grading keywords:** correlation is dominated by unchanged genes, with the arithmetic of 200 of 20,000 (0.75); control-as-prediction therefore scores near 1, so the metric measures stasis (0.75); the fix is per-perturbation delta evaluation (0.5); the mean-delta degeneracy exploiting the shared stress response, requiring a mean baseline (0.75); calibration against the split-half ceiling (0.5).

</details>

**Q2.** Define the reproducibility ceiling and explain what it changes.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It is how well the experiment agrees with itself, estimated by splitting one perturbation's cells into two random halves, computing each half's delta from control independently, and correlating the two. Because a model is trying to predict a quantity that the measurement itself only determines to within that agreement, the split-half correlation is an upper bound on what any model could achieve, and it is dataset-, perturbation- and depth-specific rather than a single global number. Reporting it converts every model score from an uninterpretable absolute into a fraction of the achievable, which changes three things. A model at zero point four looks poor in isolation but has captured nearly all available signal if the ceiling is zero point four five, with the residual being measurement noise rather than modelling failure. A model at zero point eight looks excellent but leaves roughly a sixth of the signal unexplained if the ceiling is zero point nine five. And differences between models that are small relative to the uncertainty in the ceiling itself are not differences at all, which is why variance across seeds and splits has to be reported alongside the point estimate. The broader significance is that reported progress in this field has been measured in correlation points with no reference to the ceiling, making it impossible to tell whether a plateau means the task is solved or the benchmark has exhausted its signal. Supplying the ceiling makes that question answerable, which is a more durable contribution than any particular ranking of models.

**Grading keywords:** defines split-half on one perturbation's cells, deltas computed independently and correlated (0.75); it is an upper bound and is dataset- and perturbation-specific (0.5); converts scores into a fraction of the achievable (0.5); gives the three consequences, low score near ceiling, high score with headroom, differences within ceiling uncertainty (0.75); resolves the plateau ambiguity, making it the durable contribution (0.5).

</details>

**Q3.** Describe the four split designs and what each tests.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A random split over cells tests essentially nothing, because the same perturbation then appears in both training and test sets, so the model only has to recognise a treatment it has already seen, which measures memorisation rather than generalisation. Holding out whole perturbations tests generalisation to new interventions and is the minimum acceptable design, but it is insufficient on its own because perturbations are mechanistically related: a held-out compound or gene that shares a target, a pathway or a chemical scaffold with training examples can be predicted without any real extrapolation, so the number describes within-mechanism interpolation while being labelled an unseen-perturbation result. A mechanism-stratified held-out split fixes this by reporting separately for held-out perturbations whose pathway or target family is represented in training and those whose is not, and the second number is the honest one and is usually far lower, often close to baseline. Holding out a context tests whether the response geometry transfers across systems, but another immortalised cell line is a weak test given how similar lines are to one another, whereas holding out primary cells tests whether anything learned in culture transfers out of it, which is the clinically relevant question. The reporting rule that follows is that a single headline number over a mixed held-out set conflates easy and hard cases and should be replaced by the stratified breakdown, since conflating them is precisely how an unseen-perturbation claim is made to look stronger than the evidence supports.

**Grading keywords:** random cell splits leave the perturbation in training, measuring memorisation (0.75); held-out perturbations as the minimum, undermined by mechanistic relatedness (0.75); mechanism stratification, with the novel-pathway number being the honest and much lower one (0.75); held-out context, cell line as weak versus primary cells as the real test (0.5); the stratified reporting rule and why conflation inflates claims (0.5).

</details>

**Q4.** Model rankings changed under the harmonised protocol. What does that imply?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It implies that published rankings were partly artefacts of evaluation choices rather than properties of the models, and more precisely that the variance introduced by split, preprocessing, metric and tuning decisions is comparable to or larger than the differences between models being claimed. Three concrete consequences follow. First, any individual paper's claim to state of the art is not evidence, because the comparison was made under conditions the authors chose, typically with their own model tuned most carefully, so like-for-like comparison requires re-running under one protocol. Second, instability of ranking is itself a finding about the task: if small protocol changes reorder models, then the models are close together relative to the noise, which is consistent with the independent bilinear-baseline result that simple models are competitive, and two independent lines of evidence pointing to the same conclusion is stronger than either alone. Third, it changes what a modelling paper must report, since a claim of improvement now needs variance across seeds and splits, the trivial baselines on the same protocol, and ideally the result under both the authors' own and a standard protocol so that the harmonisation cost is visible. The counterargument to take seriously is re-implementation risk, namely that re-running someone else's model under an unfamiliar protocol may under-tune it and understate its performance, which is why a benchmark should report each model's own-protocol result alongside the harmonised one; where the two differ greatly, the harmonisation rather than the model may be at fault.

**Grading keywords:** rankings were partly evaluation artefacts, with protocol variance comparable to model differences (0.75); individual state-of-the-art claims are not evidence given author-chosen conditions (0.75); instability implies models are close relative to noise, converging with the bilinear result (0.75); new reporting requirements, variance, trivial baselines, dual protocols (0.5); re-implementation risk as the fair counterargument (0.5).

</details>

**Q5.** A paper reports 0.62 delta correlation on unseen perturbations. What do you need before believing it?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Six things. The mean-delta baseline on the same split, since without it the margin that represents perturbation-specific knowledge is unknown and zero point six two could be entirely the shared response. The split-half reproducibility ceiling for those perturbations, so the score becomes a fraction of the achievable rather than an absolute. The mechanism stratification, reporting separately those held-out perturbations whose target or pathway appears in training and those whose does not, because the headline will be dominated by the easy subset. The variance across seeds and splits, since differences of a few correlation points routinely fall inside that variance and single-seed results are common in this literature. The preprocessing details, specifically which genes were retained, how normalisation was done, and above all whether genes were filtered by differential expression using information from the test set, which is leakage that can inflate correlations substantially. And a ranking metric alongside correlation, because the intended use of these models is choosing which perturbation to try, which depends on relative ordering across perturbations rather than on fidelity of any single profile, and a model can rank poorly while correlating well. Two optional additions strengthen it further: performance as a function of effect size, since large-effect perturbations are easy and dominate aggregate scores, and a comparison against nearest-neighbour retrieval over the training perturbations, which tests whether the model generalises or interpolates.

**Grading keywords:** mean-delta baseline on the same split (0.75); the split-half ceiling for those perturbations (0.75); mechanism stratification separating easy from novel-pathway cases (0.75); variance across seeds and splits (0.5); preprocessing and DE-filter leakage (0.5); ranking metrics for the intended use, plus effect-size breakdown and retrieval comparison (0.5).

</details>

**Q6.** How can a differential-expression filter leak test information?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Many evaluations restrict the metric to genes that are differentially expressed under the perturbation, on the reasonable ground that scoring all twenty thousand genes is dominated by unchanged ones. The problem is how that gene set is chosen. If differential expression is computed on the full dataset, including the test perturbations, then the gene set encodes which genes respond to the test perturbations, and that information was derived from the test labels. A model evaluated only on those genes is being told where to look, which is information it would not have at deployment, and the effect is not small, because identifying which genes respond is a large part of the prediction problem; restricting attention to them converts a hard task into the easier one of predicting magnitudes for genes already known to respond. The leak is subtle because the filter is applied to the metric rather than to the training data, so it does not look like leakage in the usual sense, yet the consequence is the same: reported performance exceeds what the method would achieve on genuinely new perturbations. The correct procedures are to select the gene set using training perturbations only, or to score all genes and report the delta metric without filtering, or to define the set from an external source independent of this dataset, and in each case to state which was done. A diagnostic worth running is to recompute the metric with a training-derived gene set and report both numbers, since the gap quantifies the leak directly.

**Grading keywords:** DE filtering is motivated by the unchanged-gene problem (0.5); computing DE on the full dataset encodes test-derived response information (0.75); the model is told where to look, converting detection into magnitude prediction (0.75); the leak is subtle because it affects the metric not the training data (0.5); correct procedures, training-only or external gene sets or unfiltered scoring, and the gap diagnostic (0.75).

</details>

**Q7.** What are the limits of a benchmark paper's negative result?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The strongest limit is that a benchmark inherits its datasets. If current screens do not contain much genuine context-specific interaction, then finding that models fail to capture it establishes that it is not measurable in this data rather than that it does not exist or that models cannot learn it, so the negative result bounds what is demonstrable here and not what is true in general. A second limit is re-implementation risk: re-running published models under an unfamiliar protocol can under-tune them, and since the benchmark authors have no stake in any individual model performing well, the systematic direction of that error is downward, which is why own-protocol results should be reported alongside harmonised ones. A third is that metric choice is itself a judgement rather than a neutral fact, since delta correlation, ranking metrics and set-overlap metrics answer different questions and a model optimised for one may look poor under another; declaring one canonical is a choice that shapes the field. A fourth is that mechanism stratification relies on pathway and target annotations that are incomplete and themselves derived from the literature, so a perturbation labelled novel-pathway may share unannotated mechanism with training. A fifth, more structural, is that an influential benchmark can ossify a field by making the measured tasks the only ones pursued, so the right companion to re-scoring old data is designing new data containing the phenomena current benchmarks lack, which is the recommendation that follows from taking the first limit seriously.

**Grading keywords:** benchmarks inherit datasets, so the result bounds measurability not truth (0.75); re-implementation risk with a systematically downward direction, requiring dual reporting (0.75); metric choice is a judgement shaping the field (0.5); annotation incompleteness undermines mechanism stratification (0.5); ossification risk and the recommendation to design new data (0.5).

</details>

**Q8.** How do Systema and BiPert relate as evidence?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** They reach the same conclusion by independent routes, which is why together they are much stronger than either alone. Systema works from the evaluation side, holding models fixed and equalising splits, preprocessing, metrics and tuning budget, and finds that published advantages over trivial baselines largely disappear and that rankings are unstable under protocol changes. BiPert works from the modelling side, constructing the smallest model class capable of expressing context-dependent effects, namely a bilinear interaction with explicit main-effect terms, and finds it matches much larger models while also showing directly that the interaction term contributes little of the predictable signal. The first shows the measurement cannot discriminate; the second shows there is little to discriminate on. Neither alone would be decisive, since a benchmark could be accused of under-tuning the deep models and a single baseline could be accused of being evaluated favourably, but the two failure explanations are different and do not both apply. They also complement each other mechanistically, because BiPert's explicit decomposition into main effects plus interaction explains why Systema's protocol matters so much: the degenerate baselines Systema insists on are exactly BiPert's main-effect terms, so the margin Systema asks for is the share of signal BiPert localises in the interaction. The joint recommendation is therefore the same, that delta metrics, mean baselines, mechanism-stratified splits and calibration against the reproducibility ceiling should be mandatory, and that new data designed to contain genuine interaction is the prerequisite for the modelling question being answerable.

**Grading keywords:** independent routes, evaluation side versus modelling side (0.75); Systema equalises protocol and finds shrinking margins and unstable rankings (0.5); BiPert builds the minimal interaction-capable model and finds the interaction contributes little (0.75); the measurement cannot discriminate versus there is little to discriminate on; separate failure explanations (0.75); the mechanistic complementarity, since Systema's baselines are BiPert's main effects (0.5).

</details>

**Q9.** Write the reporting standard you would require of every perturbation paper.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Every result on the delta, computed per perturbation against a matched control, never on absolute profiles. Three baselines on exactly the same splits, seeds, preprocessing and tuning protocol: control-as-prediction, mean delta across perturbations, and a tuned simple model such as a bilinear interaction with main effects. The split-half reproducibility ceiling for each dataset and perturbation subset, with every score additionally expressed as a fraction of it. Split designs stated explicitly and reported stratified: held-out perturbations separated into those whose target or pathway is represented in training and those whose is not, and held-out contexts separated into additional cell lines and primary cells. Variance across at least five seeds and several splits, with the point estimate never reported alone. Preprocessing fully specified, including gene selection, normalisation, and in particular whether any differential-expression filter used information from the test perturbations, with a training-only version of the metric reported if it did. A ranking metric alongside correlation, since the intended use is selecting perturbations and that depends on relative ordering. Performance broken down by effect size, because large-effect perturbations are easy and dominate aggregate scores. And a nearest-neighbour retrieval baseline over the training perturbations, which distinguishes generalisation from interpolation. Finally, where a method's own protocol differs from the standard, both numbers should appear, so that readers can see how much of the reported performance depends on the evaluation choices rather than on the method. A paper meeting this standard can be believed on its own terms; one omitting the baselines or the ceiling cannot be assessed at all, whatever its headline number.

**Grading keywords:** delta per perturbation against matched control (0.5); the three baselines under identical protocol (0.75); the reproducibility ceiling with scores as a fraction of it (0.75); stratified split reporting on both axes (0.5); variance across seeds and splits (0.5); preprocessing and DE-leak disclosure (0.5); ranking metrics, effect-size breakdown, retrieval baseline and dual-protocol reporting (0.5).

</details>

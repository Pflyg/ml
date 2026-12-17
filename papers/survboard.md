# SurvBoard: Standardised Benchmarking for Multi-omics Cancer Survival Models

**Paper:** Wissel, D., Janakarajan, N., Grover, A., Toniato, E. *et al.* (Boeva lab). "SurvBoard: standardized benchmarking for multi-omics cancer survival models." *Briefings in Bioinformatics* 26(5), bbaf521 (2025). [doi:10.1093/bib/bbaf521](https://doi.org/10.1093/bib/bbaf521) · [GitHub](https://github.com/BoevaLab/survboard) · leaderboard: survboard.science
**Lecture link:** Benchmarking and evaluation methodology (pairs with [ML pitfalls](papers/ml-pitfalls.md)). Related: [sparsesurv](papers/sparsesurv.md).
**Keywords:** survival analysis, right censoring, Cox proportional hazards, multi-omics, clinical variables, pan-cancer, missing modalities, BlockForest, deep learning, concordance index, integrated Brier score, calibration, leaderboard, TCGA, ICGC, TARGET, fixed splits

**2026:** [SQUALL](papers/squall.md) — slide-level prognosis at 898 patients.


> **TL;DR.** Multi-omics survival papers use different cancers, splits, modalities and imputation, so results are not comparable. SurvBoard fixes the experimental design: standardised **cohorts (TCGA, ICGC, TARGET)**, **fixed cross-validation splits**, defined **scenarios** (single-cancer vs pan-cancer; complete-modality vs including patients with **missing modalities**), and a public **leaderboard**. Applying it, **statistical models (e.g. Cox with blockwise structure, BlockForest) tend to beat deep learning**, especially on **calibration** metrics; **pan-cancer training helps**; and using patients with missing modalities helps.

> **🧭 EXAM USE.** SurvBoard is the **benchmarking-methodology** paper for survival. Three findings to quote: statistical models (BlockForest, blockwise Cox) tend to beat deep learning, especially on **calibration**; **pan-cancer training helps**; **including patients with missing modalities helps**. And the killer baseline: **clinical variables alone often match multi-omics**.

## 0. The problem, in plain terms

🧮 **What survival prediction is, and the one feature that makes it its own field.** You want to predict how long a patient will survive from their molecular and clinical data. The complication is **right censoring**: for many patients the study ended, or they were lost to follow-up, while they were still alive. You do not know their survival time — only that it **exceeds** the time you observed.

**Censored patients cannot simply be dropped** (they are often the ones who did best, so dropping them biases the result catastrophically) and they cannot be treated as having died at the last observation (that is simply false). Every method and every metric in this field exists to handle that partial information, which is why ordinary regression and ordinary accuracy metrics do not apply.

🧮 **Two different things a survival model can be good at, and they come apart.**

| | Question it answers | Metric | Failure it permits |
|---|---|---|---|
| **Discrimination** | Is patient A at higher risk than patient B? | Concordance index | A model can rank perfectly while its predicted probabilities are all wrong — ranking is invariant to any monotone transformation |
| **Calibration** | Of patients predicted 70% survival at 3 years, do ~70% survive? | Integrated Brier score | A model can be well calibrated on average while ranking patients no better than chance |

⚖️ **This is why SurvBoard insists on submitted survival functions rather than risk scores**: a risk score can only be scored on discrimination, so a benchmark accepting risk scores is structurally unable to detect a calibration failure. **And calibration is where the deep models lost**, which is the finding most likely to be missed by anyone reading only C-index tables.

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Inputs** | Per patient: **clinical variables** (always included) plus gene expression, methylation, miRNA, mutation and copy number |
> | **Cohorts** | 21+ **TCGA** cohorts plus **ICGC** and **TARGET**; cohorts with too few patients excluded |
> | **Required model output** | A full **survival function** per patient — $S(t)$ for all $t$ — not a scalar risk score |
> | **Endpoint** | Overall survival, **right-censored** |
> | **Scenarios** | Single-cancer; pan-cancer; and with **missing-modality** patients retained |
> | **Metrics** | **Antolini's C-index** (discrimination) and **integrated Brier score** (calibration) |
> | **Fixed** | Cross-validation splits shared by every model, so results are comparable by construction |

## 0b. Why a benchmark paper was needed here specifically

🧮 **The structural problem.** A multi-omics survival paper chooses its cancers, its patients, its modalities, its handling of missing data, its splits and its metric. **Each of those choices moves the headline number by more than the modelling contribution being claimed**, so a table of published C-indices is not a comparison — the numbers were produced under different conditions and are not commensurable. Worse, every choice is made by an author with an interest in the result, and all of them are defensible individually.

⚖️ **The specific degrees of freedom, and what each one does.**

| Degree of freedom | How it inflates a result |
|---|---|
| **Which cancers** | Prognosis is far more predictable in some cancers than others; choosing a favourable subset raises the average |
| **Complete cases only** | Excluding patients with missing modalities removes the hardest patients and shrinks the cohort to the best-characterised ones |
| **Preprocessing on all data** | Feature selection or normalisation fitted before splitting leaks test information |
| **Own splits** | A single favourable split, unreported variance |
| **C-index only** | Calibration failure becomes invisible |
| **No clinical baseline** | **The killer**: stage, grade and age are strongly prognostic and cheap, so a multi-omics model must be shown to add something beyond them |

🧮 **Why the clinical-only baseline is the one that matters most.** Multi-omics data is expensive and the implied promise is that molecular measurement improves prognosis beyond what a clinician already has. **If a model does not beat clinical variables alone, it has demonstrated nothing of practical value, whatever its absolute C-index** — and SurvBoard's finding that clinical-only models are often competitive is the single most consequential result on this page. **This is structurally identical to the mean-predictor baseline in [perturbation prediction](papers/systema.md) and the linear probe in [single-cell foundation models](papers/scfm-grn-benchmark.md)**: in each case the field had been reporting absolute numbers without the trivial comparison that makes them interpretable.

---

## 1. What is standardised

| Design choice | SurvBoard's rule |
|---|---|
| Cohorts | 21+ TCGA cohorts plus ICGC/TARGET; cohorts with too few patients excluded |
| Splits | Fixed cross-validation splits shared by all models |
| Modalities | Clinical + gene expression, methylation, miRNA, mutation, CNV; clinical always included |
| Scenarios | (1) single-cancer, (2) pan-cancer, (3) with missing-modality patients |
| Endpoint | Overall survival, right-censored |
| Metrics | **Antolini's concordance index** (discrimination) and the **integrated Brier score** (calibration), with survival functions submitted, not just risk scores |

## 2. Metrics (computation and trade-offs)

- **Concordance index:** the fraction of comparable patient pairs whose predicted risk order matches their observed event order. It measures **ranking only**, is insensitive to calibration, and depends on the censoring distribution.
- **Integrated Brier score:** the time-integrated squared error between the predicted survival probability and the observed status, with inverse-probability-of-censoring weights. It measures **calibration and sharpness**, and lower is better. This is why models must submit full **survival functions**: a risk score alone cannot be scored this way.
- ⚖️ A model can discriminate well (high C-index) but be badly calibrated (poor IBS). Reporting only the C-index hides this, which is exactly where deep models underperformed.

## 3. Pitfalls the paper highlights

Leakage through preprocessing fitted on all data; inconsistent handling of missing modalities (imputation vs exclusion changes the cohort); comparing models trained on different cancer sets; evaluating risk scores only; and the strong baseline that **clinical variables alone** often match multi-omics models, so any multi-omics claim must be compared against a clinical-only model.

## 4. Exam-style questions

**Q1 (2 pts).** Why does SurvBoard require submitted survival functions rather than risk scores, and which metric needs them?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A risk score induces only an ordering of patients, which is sufficient for the concordance index because that metric asks whether the predicted risk order of a pair matches their observed event order, but it says nothing about the predicted probability that a given patient survives to a given time. Any monotone transformation of a risk score leaves the concordance index unchanged, which shows directly that the score carries no probability information. The integrated Brier score, by contrast, compares predicted survival probabilities against observed status across time, integrating the squared error and weighting by the inverse probability of censoring so that censored patients contribute correctly, and it therefore requires the full predicted survival function for each patient rather than a scalar. Requiring survival functions lets SurvBoard evaluate calibration alongside discrimination, and this matters because the two come apart: a model can rank patients perfectly while its absolute probabilities are badly wrong, and conversely a model can be well calibrated on average while discriminating no better than chance. The consequence for benchmark design is structural rather than incidental, since a benchmark that accepts risk scores is not merely incomplete but is unable in principle to detect a calibration failure, so any such failure goes unreported. That is precisely what was at stake here, because the deep learning models' weakness relative to statistical models such as blockwise Cox and BlockForest was concentrated in calibration rather than in ranking, and a literature reporting only concordance indices had therefore been systematically blind to it.

**Grading keywords:** a risk score gives ranking only, and the C-index is invariant to monotone transformations (0.75); the IBS compares predicted probabilities with observed status over time using inverse-probability-of-censoring weights, needing the full survival function (0.75); discrimination and calibration come apart in both directions (0.75); a risk-score benchmark cannot in principle detect calibration failure (0.5); the deep models' weakness was concentrated in calibration (0.5).

</details>

**Q2 (1.5 pts).** Give two design choices that make published multi-omics survival results incomparable, and how SurvBoard fixes them.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** First, studies use different cancer cohorts and different train–test splits, so reported performance partly reflects which patients happened to be in the test set; SurvBoard fixes a common set of cohorts and publishes fixed cross-validation splits that every model must use. Second, studies differ in how they handle patients with missing omics modalities, either excluding them or imputing them, which changes both the cohort and the difficulty of the task; SurvBoard defines explicit scenarios, including one that uses patients with missing modalities, so that models are compared under the same conditions.

**Grading keywords:** any two pitfalls (0.5 each) with the matching standardisation (0.25 each).

</details>

**Q3.** Define Antolini's C-index and the integrated Brier score, and say why both are needed.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Antolini's concordance index is the proportion of comparable patient pairs whose predicted risk ordering matches the observed ordering of events, where a pair is comparable if censoring still allows one to determine who failed first, and Antolini's version evaluates the prediction at the relevant time rather than relying on a single time-independent risk score, so it accommodates models whose predicted ordering changes over time, as happens when hazards are not proportional. The integrated Brier score is the squared difference between the predicted survival probability and the observed status, integrated over time and weighted by the inverse probability of censoring so that censored patients do not bias it, and lower values are better. Both are needed because they measure different things that can come apart: the concordance index measures discrimination only, is unchanged by any monotone transformation of the predictions and therefore says nothing about whether the predicted probabilities are correct, whereas the Brier score measures calibration and sharpness and so penalises a model that ranks patients correctly but states the wrong absolute risks. That distinction is where the paper's central result lies, since deep models were competitive on discrimination but underperformed on calibration, which would have been invisible had only the concordance index been reported.

**Grading keywords:** Antolini's C-index as time-dependent concordance over comparable pairs, accommodating non-proportional hazards (0.75); integrated Brier score as IPCW-weighted squared error of survival probabilities over time, lower better (0.75); discrimination versus calibration can come apart, C-index invariant to monotone transforms (0.5); this is where deep models failed and why both are required (0.5).

</details>

**Q4.** Why does requiring fixed cross-validation splits matter so much?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** When each paper chooses its own split, the reported numbers are not comparable, because performance on a small cohort varies substantially between splits, and nothing prevents a split being chosen, consciously or not, among several that were tried; a difference between two published numbers may therefore be entirely a difference of split. Survival cohorts are small in the relevant sense, since the information content tracks the number of events rather than the number of patients, so split-to-split variance is large and a favourable split can produce a gain comparable to any genuine methodological improvement. Fixing the splits and sharing them across all models removes that degree of freedom, makes differences between models attributable to the models, and allows paired comparisons across folds, which is statistically far more powerful than comparing independent means. It also prevents the subtler problem of preprocessing leakage being hidden by a bespoke pipeline, since a shared split makes it explicit which patients a feature-selection or normalisation step may legitimately see. The leaderboard then serves the same function as a held-out test set in other fields, giving a common basis on which new methods are added rather than compared through author-reported numbers.

**Grading keywords:** self-chosen splits make numbers incomparable and permit selection among tried splits (0.75); survival information tracks event counts, so split variance is large relative to real gains (0.75); shared splits enable paired comparison and attribute differences to models (0.5); they also make preprocessing leakage explicit; the leaderboard as a common basis (0.5).

</details>

**Q5.** Why is a clinical-variables-only baseline essential?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Clinical variables such as stage, age, grade and performance status are strongly prognostic, are collected as a matter of routine and cost nothing additional to obtain, so the only question that matters about a multi-omics model is whether it adds information beyond them. Without that comparison a respectable concordance index is uninterpretable, because it can be achieved by a molecular model that has merely rediscovered stage through its expression correlates, and the paper's finding is precisely that clinical variables alone often match multi-omics models, which makes the omission of the baseline not a technicality but the difference between a real and an illusory result. The correct design is therefore three arms, clinical alone, molecular alone and the two combined, with the relevant claim being that the combination improves on the clinical model by more than the variability across the fixed folds and seeds, assessed on calibration as well as discrimination. A further requirement is that improvement should be shown to be clinically meaningful rather than merely statistical, for instance by a decision-curve analysis or a reclassification table showing that patients would move between management categories at a defensible threshold.

**Grading keywords:** clinical variables are strongly prognostic and free, so only incremental value matters (0.75); without the baseline a good C-index may be rediscovered stage, and the paper finds clinical often matches multi-omics (0.75); three-arm design judged against fold and seed variability on both metrics (0.5); clinical meaningfulness by decision curves or reclassification (0.25).

</details>

**Q6.** Why does using patients with missing modalities help rather than hurt?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The instinctive approach of restricting the analysis to patients with every modality measured is costly on two counts. It discards a large fraction of the cohort, and since the information available for survival modelling is governed by the number of events, losing patients loses events and the model becomes substantially more variable; in small cohorts this is the dominant effect. It also changes the population, because whether a patient has every assay is not random but depends on the centre, the time of collection, the amount of tissue available and sometimes the stage of disease, so the complete-modality subset is a biased sample and a model fitted there may not transfer to the full population. Retaining patients with missing modalities, with an explicit mechanism for handling the absence such as a blockwise model that can use whichever blocks are present, keeps those events and that population, and the paper finds empirically that this improves performance. The accompanying requirement is that the handling of missingness be part of the benchmark rather than left to each paper, since imputing, excluding or modelling missing modalities changes which patients are in the analysis and therefore makes results incomparable, which is why SurvBoard defines it as an explicit scenario.

**Grading keywords:** restricting to complete cases discards events, and information tracks events, so variance rises (0.75); completeness is not random, so the complete subset is a biased population (0.75); blockwise handling retains events and population, which the paper finds helps (0.5); missingness handling must be standardised because it changes the cohort (0.5).

</details>

**Q7.** Why does pan-cancer training help, and when might it not?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Individual cancer cohorts are small in events, so a model fitted within one cohort has high variance and tends to overfit, whereas pooling cohorts increases the effective sample size for whatever is shared between cancers, namely the general relationship between molecular features and prognosis, such as proliferation, immune infiltration and the prognostic weight of stage; the shared component is learned from the union of the data while cancer-specific effects can be absorbed by stratification or by cancer indicators. In effect pan-cancer training is a form of regularisation that trades a little bias for a substantial reduction in variance, which is favourable exactly when events are few. It may not help when the prognostic relationship genuinely differs between cancers, since pooling then imposes a common effect that is wrong for some of them, and the harm falls disproportionately on the smaller cohorts whose signal is outvoted; it also cannot help where the cohorts differ in treatment regimens or in follow-up practice, because the outcome itself then means something different across them. The practical approach is to report both single-cancer and pan-cancer results, as SurvBoard requires, and to use a model that allows cancer-specific deviation around a shared effect rather than forcing either extreme.

**Grading keywords:** small event counts give high variance, pooling increases effective sample size for the shared prognostic relationship, naming examples (0.75); it is regularisation trading bias for variance, favourable when events are few (0.5); fails when effects genuinely differ, harming small cohorts, or when treatment and follow-up differ (0.75); report both scenarios and allow cancer-specific deviation (0.25).

</details>

**Q8.** Why do statistical models beat deep learning here?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The binding constraint is data, not model class. A cohort of a few hundred patients with perhaps a quarter experiencing events supplies on the order of a hundred informative comparisons, while the feature space runs to tens of thousands of molecular measurements, so the problem is severely underdetermined and the decisive property of a method is how strongly it constrains the solution. A blockwise Cox model or BlockForest encodes exactly the right prior structure, namely that features come in modality blocks of differing informativeness, and is otherwise heavily constrained, whereas a deep network's flexibility is of no value when there is nothing to fit beyond what a well-regularised linear model can capture, and its many hyperparameters must themselves be tuned on the same scarce data. The deficit appeared most clearly in calibration rather than discrimination, which is characteristic: a flexible model can learn a usable ranking while producing badly scaled absolute probabilities, and nothing in the usual training objective forces calibration. The reasonable conclusion is not that deep learning cannot work in principle but that it is the wrong tool at this sample size, and that a demonstration to the contrary would require either far larger cohorts or an architecture that encodes comparable structure, evaluated under the same fixed splits and against the clinical baseline.

**Grading keywords:** information tracks events, so the problem is underdetermined and constraint matters more than flexibility (0.75); blockwise models encode the right structure while deep models add untunable flexibility and hyperparameters (0.75); the deficit is in calibration specifically, which training does not enforce (0.5); the conclusion is about sample size, not possibility, with the conditions for revisiting it (0.5).

</details>

**Q9.** List the leakage pitfalls SurvBoard identifies and how it prevents each.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The first is preprocessing leakage, in which normalisation, feature selection or imputation is fitted on the whole dataset before splitting, so information from the test patients enters the model; SurvBoard prevents it by fixing the splits so that it is explicit which patients each step may see, and by requiring that all such steps be fitted within the training folds. The second is inconsistent handling of missing modalities, where imputing, excluding or modelling absent assays changes which patients are analysed and therefore what the reported number refers to; it is prevented by defining missingness as an explicit scenario with a common rule. The third is comparing models trained on different cancer sets or cohorts, which makes numbers incomparable because cohorts differ in event rate, follow-up and composition; it is prevented by standardising the cohorts and excluding those with too few patients. The fourth is evaluating risk scores alone, which permits a badly calibrated model to appear sound; it is prevented by requiring submission of full survival functions so that the integrated Brier score can be computed. Underlying all four is the fifth and most general, selecting among many analysis choices on the reported data, which the fixed splits and the public leaderboard address by making the evaluation external to the method's developer.

**Grading keywords:** preprocessing fitted on all data, prevented by fixed splits with in-fold fitting (0.75); inconsistent missing-modality handling changing the cohort, prevented by defined scenarios (0.5); different cancer sets or cohorts, prevented by standardised cohorts with exclusions (0.5); risk-score-only evaluation, prevented by requiring survival functions (0.5); analysis-choice selection, addressed by fixed splits and an external leaderboard (0.25).

</details>

**Q10.** Write the evaluation section for a new multi-omics survival method.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** I would state that the method was evaluated on the SurvBoard cohorts using the provided fixed cross-validation splits without modification, with all preprocessing, feature selection, imputation and hyperparameter selection performed strictly within training folds, and that both the single-cancer and pan-cancer scenarios were run, together with the scenario that includes patients with missing modalities, so that results are comparable with the published leaderboard rather than with author-chosen splits. I would report Antolini's concordance index and the integrated Brier score for every arm, submitting full survival functions rather than risk scores, and would present calibration plots of predicted against observed survival within risk groups, since a decision rests on absolute risk and not on ranking. The comparison arms would be clinical variables alone, molecular features alone, the two combined, and at least one strong statistical baseline such as a blockwise Cox model and BlockForest at an equal tuning budget, with the central claim framed as incremental value over the clinical model and judged against the variability across folds and seeds rather than against zero. I would report performance per cohort as well as pooled, since a pooled figure can conceal failure in the cohorts of interest, and would examine subgroups defined by stage and age. Finally I would state the limits plainly: that cross-validated performance on these cohorts is not external validation, that a prognostic model is not evidence that acting on it improves outcomes, and that any clinical claim would require a locked model evaluated in an independent cohort and, ultimately, a prospective study.

**Grading keywords:** SurvBoard cohorts and fixed splits unmodified, all fitting within training folds, all three scenarios (0.75); both metrics with submitted survival functions and calibration plots (0.75); clinical, molecular, combined and strong statistical baselines at equal budget, judged against fold and seed variability (0.75); per-cohort and subgroup reporting (0.25); explicit limits, cross-validation is not external validation, prognosis is not utility (0.5).

</details>

**Q11.** What is right censoring, and why does it make survival its own field?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Right censoring means that for many patients the true survival time is not observed: the study ended, or the patient was lost to follow-up, while they were still alive, so all that is known is that their survival time exceeds the last time they were seen. This is partial information rather than missing information, and it is informative, which is what makes the field distinct. Two naive responses both fail badly. Dropping censored patients discards a large fraction of the cohort and biases the result catastrophically, because censored patients are systematically those who survived longest, so the remaining sample is enriched for early deaths and every model trained on it will be pessimistic. Treating censoring as death at the last observation is simply false, converting survivors into events and again biasing toward short survival. Correct handling uses the information that is actually present, namely that the patient survived at least to the censoring time, which is what the partial likelihood of a Cox model does by comparing each patient who experiences an event against the risk set of all patients still under observation at that moment. The metrics must handle it too. The concordance index restricts attention to comparable pairs, those in which the ordering of outcomes is determinable despite censoring, which means its value depends on the censoring distribution and so is not strictly comparable across cohorts with different follow-up. The integrated Brier score uses inverse-probability-of-censoring weights so that each observed patient stands in for those censored earlier. Ordinary regression and ordinary accuracy metrics do not apply precisely because neither has any mechanism for a partially observed outcome.

**Grading keywords:** defines right censoring as knowing only that survival exceeds the observed time, partial not missing (0.75); dropping censored patients biases because they survived longest, enriching for early deaths (0.75); treating censoring as death is false and biases the same direction (0.5); correct handling uses the risk set, as in the Cox partial likelihood (0.75); the C-index uses comparable pairs and depends on the censoring distribution; the IBS uses IPCW (0.75).

</details>

**Q12.** How does SurvBoard relate to the other benchmark papers in the course?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** They are instances of one pattern, and recognising it is more valuable than any individual finding. In each case a subfield reported steady improvement from increasingly elaborate models; a benchmark paper then equalised the experimental conditions and added the trivial baseline that individual papers had omitted; and the reported advantage largely disappeared. SurvBoard does this for multi-omics survival, fixing cohorts, splits, scenarios and metrics and adding a clinical-variables-only baseline, finding that statistical models such as blockwise Cox and BlockForest generally beat deep learning, especially on calibration, and that clinical variables alone are often competitive. Systema does it for perturbation prediction, harmonising splits, preprocessing and metrics and insisting on a mean-predictor baseline, finding that margins shrink and rankings become unstable. BiPert approaches the same conclusion from the modelling side, showing that a bilinear model with explicit main effects matches much larger models, which localises the problem in the benchmarks rather than in tuning. And the single-cell foundation-model benchmarks find large models matched by linear probes on highly variable genes, including for network inference. The shared structural causes are also the same: the trivial baseline is strong because most of the measurable signal is easy, the datasets are small relative to the number of features, every evaluation degree of freedom is chosen by an interested author, and the field's metrics are dominated by the easy part of the problem. The shared remedy is correspondingly uniform: fixed splits, mandatory trivial baselines, reported variance across seeds and splits, metrics that expose the failure mode in question, and calibration of scores against a ceiling of what is achievable. The general lesson is that evaluation design rather than model design has accounted for much of the apparent progress in all these areas.

**Grading keywords:** identifies the common pattern, harmonisation plus an omitted trivial baseline collapsing reported gains (0.75); SurvBoard's clinical baseline and the statistical-beats-deep calibration finding (0.5); Systema's mean baseline with shrinking margins and unstable rankings, and BiPert's modelling-side convergence (0.75); scFM benchmarks with linear probes matching large models (0.5); names the shared causes and the uniform remedy, with evaluation design as the lesson (0.75).

</details>

**Q13.** A 2026 histology model predicts prognosis in 898 patients. How do SurvBoard's lessons apply?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Every requirement transfers, and two more are added because the input is images. From SurvBoard directly: the model must output full survival functions and be scored on calibration with the integrated Brier score as well as on discrimination, since a concordance index alone cannot reveal a calibration failure; splits must be fixed and shared, with variance reported rather than a single favourable split; preprocessing must be fitted inside the training fold; patients with missing data should be retained rather than silently excluded, since complete-case filtering removes the hardest patients and inflates the result; and above all the model must be compared against a clinical-variables-only baseline of stage, grade and age, with the increment over that baseline reported, because a histology model that merely recapitulates stage has demonstrated nothing of practical value whatever its absolute concordance index. The nearly nine hundred patients make the comparison better powered than most multi-omics studies, which is a genuine strength and should be stated as such, since power is the usual limitation in this literature. The two image-specific additions come from the pathology side. Splits must be stratified by submitting institution rather than only by patient, because site is both predictable from the slide, through scanner and staining signatures, and correlated with outcome, through differing referral patterns and stage at presentation, so a patient-level random split leaves the shortcut fully available; both the random-split and site-held-out numbers should be reported so the gap is visible. And external validation on an independent cohort, itself site-stratified, is required for any clinical claim, since that is the only setting in which no training-site structure can be exploited.

**Grading keywords:** survival functions and IBS calibration alongside the C-index (0.75); fixed shared splits with reported variance, in-fold preprocessing, retention of incomplete patients (0.75); the clinical baseline and the reported increment as the decisive comparison (0.75); 898 patients is genuinely better powered than typical multi-omics studies (0.25); site-stratified splits with dual reporting, and external validation, because site predicts both slide and outcome (0.75).

</details>

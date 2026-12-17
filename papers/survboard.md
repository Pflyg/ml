# SurvBoard: Standardised Benchmarking for Multi-omics Cancer Survival Models

**Paper:** Wissel, D., Janakarajan, N., Grover, A., Toniato, E. *et al.* (Boeva lab). "SurvBoard: standardized benchmarking for multi-omics cancer survival models." *Briefings in Bioinformatics* 26(5), bbaf521 (2025). [doi:10.1093/bib/bbaf521](https://doi.org/10.1093/bib/bbaf521) · [GitHub](https://github.com/BoevaLab/survboard) · leaderboard: survboard.science
**Lecture link:** Benchmarking and evaluation methodology (pairs with [ML pitfalls](papers/ml-pitfalls.md)). Related: [sparsesurv](papers/sparsesurv.md).
**Keywords:** survival analysis, right censoring, Cox proportional hazards, multi-omics, clinical variables, pan-cancer, missing modalities, BlockForest, deep learning, concordance index, integrated Brier score, calibration, leaderboard, TCGA, ICGC, TARGET, fixed splits

**2026:** [SQUALL](papers/squall.md) — slide-level prognosis at 898 patients.


> **TL;DR.** Multi-omics survival papers use different cancers, splits, modalities and imputation, so results are not comparable. SurvBoard fixes the experimental design: standardised **cohorts (TCGA, ICGC, TARGET)**, **fixed cross-validation splits**, defined **scenarios** (single-cancer vs pan-cancer; complete-modality vs including patients with **missing modalities**), and a public **leaderboard**. Applying it, **statistical models (e.g. Cox with blockwise structure, BlockForest) tend to beat deep learning**, especially on **calibration** metrics; **pan-cancer training helps**; and using patients with missing modalities helps.

> **🧭 EXAM USE.** SurvBoard is the **benchmarking-methodology** paper for survival. Three findings to quote: statistical models (BlockForest, blockwise Cox) tend to beat deep learning, especially on **calibration**; **pan-cancer training helps**; **including patients with missing modalities helps**. And the killer baseline: **clinical variables alone often match multi-omics**.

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

**Model answer.** A risk score only induces an ordering of patients, which is enough for the concordance index but says nothing about the predicted probability of surviving to a given time. The integrated Brier score compares predicted survival probabilities with observed outcomes over time, weighting for censoring, and therefore requires the full predicted survival function for each patient. By requiring survival functions, SurvBoard can evaluate calibration as well as discrimination, which is where the authors found statistical models to outperform deep learning approaches.

**Grading keywords:** risk score gives ranking only (0.5); IBS needs probabilities over time (0.75); calibration vs discrimination (0.75).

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

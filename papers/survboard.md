# SurvBoard: Standardised Benchmarking for Multi-omics Cancer Survival Models

**Paper:** Wissel, D., Janakarajan, N., Grover, A., Toniato, E. *et al.* (Boeva lab). "SurvBoard: standardized benchmarking for multi-omics cancer survival models." *Briefings in Bioinformatics* 26(5), bbaf521 (2025). [doi:10.1093/bib/bbaf521](https://doi.org/10.1093/bib/bbaf521) · [GitHub](https://github.com/BoevaLab/survboard) · leaderboard: survboard.science
**Lecture link:** Benchmarking and evaluation methodology (pairs with [ML pitfalls](papers/ml-pitfalls.md)). Related: [sparsesurv](papers/sparsesurv.md).
**Keywords:** survival analysis, right censoring, Cox proportional hazards, multi-omics, clinical variables, pan-cancer, missing modalities, BlockForest, deep learning, concordance index, integrated Brier score, calibration, leaderboard, TCGA, ICGC, TARGET, fixed splits

> **TL;DR.** Multi-omics survival papers use different cancers, splits, modalities and imputation, so results are not comparable. SurvBoard fixes the experimental design: standardised **cohorts (TCGA, ICGC, TARGET)**, **fixed cross-validation splits**, defined **scenarios** (single-cancer vs pan-cancer; complete-modality vs including patients with **missing modalities**), and a public **leaderboard**. Applying it, **statistical models (e.g. Cox with blockwise structure, BlockForest) tend to beat deep learning**, especially on **calibration** metrics; **pan-cancer training helps**; and using patients with missing modalities helps.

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

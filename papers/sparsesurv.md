# sparsesurv: Sparse Survival Models via Knowledge Distillation

**Paper:** Wissel, D., Janakarajan, N., Schulte, J., Rowson, D., Yuan, X. & Boeva, V. "sparsesurv: a Python package for fitting sparse survival models via knowledge distillation." *Bioinformatics* 40(9), btae521 (2024). [doi:10.1093/bioinformatics/btae521](https://doi.org/10.1093/bioinformatics/btae521) · [GitHub](https://github.com/BoevaLab/sparsesurv)
**Lecture link:** Methods for high-dimensional omics / survival. Pairs with [SurvBoard](papers/survboard.md) (benchmark, clinical-only baseline) and the metrics glossary in the [exam playbook](exam-playbook.md).
**Keywords:** survival analysis, right censoring, risk score, sparse models, L1 penalty, elastic net, Cox proportional hazards, partial likelihood, accelerated failure time, AFT, extended hazards, knowledge distillation, preconditioning, teacher-student, regularisation path, hyperparameter sensitivity, C-index, integrated Brier score, interpretability, transportability, glmnet

> **🧭 EXAM USE.** The idea in one sentence: **replace a noisy censored outcome with a smooth teacher prediction, then fit a sparse model to that**. Know what censoring does to the signal, why distillation stabilises the regularisation path, and the hard ceiling that the student cannot beat the teacher.

---

## 1. Survival data and why it is hard

For each patient $i$ you observe a time $t_i$ and an indicator $\delta_i$:

- $\delta_i = 1$: the event (e.g. death) occurred at $t_i$.
- $\delta_i = 0$: the patient was **right-censored** at $t_i$ — alive at last follow-up, so all you know is that the true event time exceeds $t_i$.

🧮 **Why censoring weakens the signal so much.** In a cohort of 400 patients with 25% events, only 100 patients contribute an actual event time; the other 300 contribute an inequality. The Cox partial likelihood extracts information only from the ordering at event times — at each event, which patient in the risk set failed — so the effective sample size for learning is closer to the number of events than to the number of patients. With 20,000 genes and ~100 informative comparisons, the problem is severely underdetermined, which is why sparse penalisation is necessary and also why it is unstable: the data barely distinguish between many different sparse solutions.

**The consequence:** the performance of an L1-penalised Cox model depends sharply on the penalty $\lambda$, and cross-validating $\lambda$ on so few events is itself noisy, so the selected model varies from split to split.

## 2. Why sparse models are wanted anyway

| Reason | Detail |
|---|---|
| **Interpretability** | A handful of named genes can be inspected, related to biology and discussed with clinicians |
| **Transportability** | A model with 20 features can be measured on a cheap panel in another cohort or clinic; a dense model over 20,000 genes cannot |
| **Regulatory and practical** | Fewer measurements, lower cost, fewer failure modes |

So the goal is not to beat a dense model but to obtain a *sparse* model that is nearly as good and reliable to fit.

## 3. Knowledge distillation (= statistical "preconditioning")

**Two stages:**

1. **Teacher.** Fit a flexible, well-performing model on **all** features — in this package a semi-parametric **accelerated failure time (AFT)** model or an **extended hazards** model. It outputs a continuous **risk score** $\hat{r}_i$ for every patient, including censored ones.
2. **Student.** Fit a **sparse linear** model with an L1 or elastic-net penalty to predict $\hat{r}_i$, i.e. an ordinary penalised regression on a dense continuous target, rather than fitting the censored survival outcome directly.

⚖️ **Why this stabilises the penalty.** The student's target is dense (one value per patient, censored or not), continuous and already smoothed by the teacher, so the student solves a standard regression whose solution path varies smoothly with $\lambda$. Fitting the censored outcome directly means optimising a partial likelihood driven by a small number of event-time comparisons, where small changes in $\lambda$ can swap which of several nearly equivalent gene sets is selected. Distillation therefore converts a statistically hard, high-variance problem into a statistically easy one, at the price of making the answer conditional on the teacher.

**The ceiling, stated plainly:** the student is a *summary of the teacher*. It cannot exceed the teacher's performance, it inherits the teacher's biases, and the features it selects reflect the teacher's view of the data rather than the data directly. If the teacher is miscalibrated or has over-fitted, a beautifully stable sparse student will faithfully reproduce that error.

### Model families worth distinguishing

| Family | Assumption |
|---|---|
| **Cox proportional hazards** | Covariates multiply a shared baseline hazard; the hazard **ratio** between two patients is constant over time |
| **Accelerated failure time** | Covariates rescale the **time axis** — a covariate speeds up or slows down the whole process |
| **Extended hazards** | Generalises both, allowing covariate effects on both hazard level and time scale |

The package's contribution includes Python implementations of semi-parametric AFT and extended-hazards teachers, which previously lacked them.

## 4. What the package provides

- Teacher–student pairs with AFT and extended-hazards teachers and sparse linear students.
- In-house survival-function estimators, so no external dependency is required.
- A **scikit-learn-style API** (fit/predict, pipelines, cross-validation).
- Validation against R's **glmnet** elastic-net Cox implementation.

## 5. How such models must be evaluated

| Metric | What it measures | Caveat |
|---|---|---|
| **Harrell's C-index** | Probability that, for a comparable pair, the patient who failed earlier had the higher risk score — i.e. **discrimination / ranking** | Says nothing about calibration; insensitive to monotone transformations of the score; depends on the censoring distribution |
| **Integrated Brier score** | Squared error of the predicted survival probability over time — **calibration and accuracy** | Requires an estimate of the censoring distribution (inverse probability of censoring weights) |
| **Time-dependent AUROC** | Discrimination at a specific horizon | Choice of horizon matters |
| **Calibration plots** | Predicted versus observed survival by risk group | Needs enough events per group |

**A clinical-only baseline is mandatory** — stage, age, grade, performance status. SurvBoard's central finding is that multi-omics models frequently fail to beat clinical variables alone, so a molecular model without that comparison is uninterpretable.

## 6. Limitations

- **Performance ceiling at the teacher**; bias and miscalibration propagate.
- Selected features are the teacher's explanation, so stability of selection is not evidence of causality.
- Requires choosing a teacher family, and the AFT/extended-hazards assumptions may be wrong for the data.
- Two-stage fitting means uncertainty from the teacher is not propagated into the student.
- Still subject to the fundamental limit: with few events, no method creates information.
- Feature selection remains unstable across bootstrap resamples even when performance is stable — the sets differ while the predictions agree, because correlated genes substitute for one another.

## 7. Exam-style questions

**Q1.** What is right censoring and why does it weaken the learning signal?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A patient is right-censored when the event of interest has not occurred by the end of their observation, so all that is known is that their true event time exceeds the time at which they were last seen, rather than what that time was. This weakens the signal because the information available for learning comes mainly from the comparisons made at observed event times: in the Cox partial likelihood, each event contributes the question of which member of the risk set failed, so the effective amount of information is closer to the number of events than to the number of patients. In a cohort of four hundred patients with a quarter experiencing events, only about a hundred event times exist while three hundred patients contribute only inequalities, so a model with twenty thousand candidate features is being fitted from on the order of a hundred informative comparisons, which is severely underdetermined and is why penalisation is both necessary and unstable.

**Grading keywords:** censoring defined as knowing only that the event time exceeds the observation time (0.5); information comes from comparisons at event times, so effective sample size tracks the number of events (0.75); worked illustration of the imbalance against feature count, hence instability (0.5).

</details>

**Q2.** Describe the teacher-student procedure.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** In the first stage a flexible teacher model is fitted on the full feature set, in this package a semi-parametric accelerated failure time model or an extended hazards model, and is used to produce a continuous risk score for every patient in the training data, including those who were censored. In the second stage a sparse linear student model is fitted with an L1 or elastic-net penalty, but its target is the teacher's risk score rather than the original censored survival outcome, so the student solves an ordinary penalised regression against a dense continuous response. The final model deployed is the student, which is sparse, linear and interpretable, while the teacher exists only to manufacture a well-behaved target; the procedure is known in the statistical literature as preconditioning and in the machine learning literature as knowledge distillation.

**Grading keywords:** teacher fitted on all features, AFT or extended hazards, producing a risk score for every patient including censored ones (0.75); student fitted with L1 or elastic net to the teacher's scores, not to the survival outcome (0.75); the deployed model is the sparse student; the names preconditioning and distillation (0.25).

</details>

**Q3.** Why does distillation reduce sensitivity to the regularisation hyperparameter?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Fitting a penalised Cox model directly means optimising a partial likelihood whose information comes from a small number of comparisons at observed event times, so many quite different sparse coefficient vectors fit almost equally well and the solution path jumps between them as the penalty changes; cross-validating the penalty is itself noisy because each fold contains few events, so the selected model varies from split to split. The teacher's output replaces that target with a continuous value for every patient, which is dense, uncensored and already smoothed by having been estimated from all features, so the student faces a standard regression problem in which the objective is well conditioned and the coefficient path varies smoothly with the penalty. The practical consequence is that performance becomes much flatter as a function of the penalty, so the exact value chosen matters far less and a mis-chosen penalty costs little, which is the main engineering benefit of the approach.

**Grading keywords:** direct fitting optimises a partial likelihood driven by few event comparisons, so the path is unstable (0.75); the teacher target is dense, uncensored and smoothed, giving a well-conditioned regression (0.75); result is a flat performance-versus-penalty curve, so the choice matters less (0.5).

</details>

**Q4.** State and explain the ceiling on the student's performance.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The student is trained to reproduce the teacher's predictions, so in the limit of perfect fitting it reproduces the teacher exactly and cannot do better; in practice, being sparse and linear, it reproduces the teacher only approximately and therefore performs at or below the teacher's level. Three consequences follow. Any bias in the teacher, including miscalibration or over-fitting to the training cohort, is transmitted to the student rather than corrected, and because the student fits a smooth target the resulting model can look reassuringly stable while faithfully encoding that error. The features the student selects are those that best explain the teacher's output, which is the teacher's account of the data rather than the data themselves, so stable selection is not evidence that those genes are important, let alone causal. And the choice of teacher family is a substantive modelling assumption, since an accelerated failure time teacher asserts that covariates rescale the time axis while a Cox model asserts proportional hazards, and the student inherits whichever is assumed. The practical requirement is therefore to report the teacher's own performance and calibration alongside the student's, so that the ceiling is visible.

**Grading keywords:** the student imitates the teacher, so it cannot exceed it (0.5); teacher bias and miscalibration propagate and are hidden by apparent stability (0.75); selected features explain the teacher, not the data, so selection is not evidence (0.5); teacher family is an assumption; report teacher performance alongside (0.5).

</details>

**Q5.** Define the C-index and say what it does not tell you.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Harrell's concordance index is the proportion of comparable patient pairs that the model orders correctly, where a pair is comparable if it can be determined which patient experienced the event first despite censoring, and the model orders it correctly if the patient who failed earlier received the higher risk score; a value of zero point five corresponds to random ranking and one to perfect ranking. What it does not tell you is whether the predicted probabilities are correct, because it depends only on the ordering of the scores and is unchanged by any monotone transformation of them, so a model that ranks patients perfectly but predicts a five-year survival of ninety per cent when the true value is fifty per cent attains a C-index of one. It also says nothing about the magnitude of the separation between risk groups, is affected by the censoring distribution of the cohort, which makes values from different cohorts not directly comparable, and gives no indication of whether performance is concentrated in a particular time window. For these reasons it should always be accompanied by a calibration assessment such as the integrated Brier score with inverse probability of censoring weighting, and by calibration plots of predicted against observed survival by risk group.

**Grading keywords:** definition with comparable pairs and correct ordering, 0.5 random (0.75); invariant to monotone transformations, so calibration is unmeasured, with a concrete example (0.75); censoring-distribution dependence limiting cross-cohort comparison (0.25); must be paired with integrated Brier score and calibration plots (0.5).

</details>

**Q6.** Why is a clinical-only baseline mandatory?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Clinical variables such as stage, age, tumour grade and performance status are already strongly prognostic, are collected as a matter of routine and cost nothing additional, so the only question that matters about a molecular model is whether it adds information beyond them. Without that comparison a reported concordance index is uninterpretable, because a respectable-looking value can be achieved by a model that has merely rediscovered stage through its correlates in expression data, and the benchmarking literature, SurvBoard in particular, found that multi-omics models frequently fail to beat clinical variables alone. The correct comparison is therefore threefold: clinical variables alone, molecular features alone, and the two combined, with the relevant claim being that the combination improves on the clinical model by more than the variability across cross-validation splits and seeds. Improvement should also be assessed on calibration and on clinically meaningful risk reclassification, not on discrimination alone, since a small gain in concordance that does not move any patient between management categories has no practical value.

**Grading keywords:** clinical variables are strongly prognostic and free, so the question is incremental value (0.75); without the baseline a good C-index may just be rediscovered stage; SurvBoard's finding (0.75); three-arm comparison judged against split and seed variability (0.5); assess calibration and reclassification, not discrimination alone (0.25).

</details>

**Q7.** Distinguish Cox, AFT and extended hazards.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The Cox proportional hazards model assumes that covariates act multiplicatively on a shared baseline hazard function, so the ratio of the hazards of any two patients is constant over time while the shape of the baseline hazard is left unspecified; its parameters are estimated from a partial likelihood that conditions away that baseline. The accelerated failure time model instead assumes that covariates rescale the time axis, so a covariate makes the entire survival process unfold faster or more slowly, which is often the more natural interpretation clinically and does not require hazards to remain proportional. The extended hazards family generalises both by allowing covariates to act simultaneously on the hazard level and on the time scale, so that proportional hazards and accelerated failure time arise as special cases. The distinction matters here because the teacher's family is an assumption imposed on the problem that the sparse student then inherits, and because proportional hazards frequently fails in practice, for instance when a treatment effect appears only after a delay, in which case a Cox model is misspecified in a way that no amount of regularisation repairs.

**Grading keywords:** Cox, multiplicative on a shared unspecified baseline hazard, constant hazard ratio, partial likelihood (0.5); AFT, covariates rescale the time axis (0.5); extended hazards generalises both as special cases (0.5); the teacher's family is an inherited assumption, and proportional hazards often fails, for example delayed effects (0.5).

</details>

**Q8.** Feature selection is unstable across bootstraps although performance is stable. Explain.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Expression features are heavily correlated, because genes in the same pathway or co-regulated module carry largely the same information, so there are many sparse subsets that encode nearly the same predictive signal. An L1 penalty resolves this by selecting essentially one representative from each correlated group and shrinking its companions to zero, but which representative is chosen is determined by small differences in the data, so resampling the patients swaps one gene for another from the same group. The predictions scarcely change, since the information is the same, which is why performance appears stable while the selected set does not; the phenomenon is a property of the penalty interacting with correlated predictors, not a failure of the fitting procedure. The practical consequences are that the identity of selected genes must not be interpreted as a discovery of importance on the basis of a single fit, that selection stability should be quantified by refitting over bootstrap resamples and reporting selection frequencies rather than one list, that an elastic net is preferable when one wants correlated groups retained together, and that any biological claim about the selected genes requires validation independent of the model.

**Grading keywords:** correlated features make many sparse subsets nearly equivalent (0.75); L1 picks one representative per group, and resampling swaps it, so predictions are stable while sets are not (0.75); report selection frequencies over bootstraps, consider elastic net for grouping, validate independently (0.75).

</details>

**Q9.** Design the evaluation you would require before using such a model clinically.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The decisive requirement is external validation: the model must be locked, with all preprocessing, feature selection and hyperparameters fixed, and then evaluated without modification on one or more independent cohorts collected at different centres and ideally on a different measurement platform, because internal cross-validation on a single cohort systematically overstates performance when any step of model building has seen the whole dataset. Within that evaluation I would require a three-arm comparison of clinical variables alone, molecular features alone and the combination, since the question is whether the molecular model adds anything to information that is already free, and I would judge the increment against the variability across resampling splits and seeds rather than against zero. Both discrimination and calibration must be reported, with a concordance index accompanied by an integrated Brier score using inverse probability of censoring weighting and by calibration plots of predicted against observed survival within risk groups, because a clinical decision rests on absolute predicted risk and not on ranking. I would check subgroup performance across the strata that matter clinically, such as stage, age and sex, and across cohorts with different censoring patterns, since a model can perform well overall while failing in the group whose management is actually in question. Finally I would require evidence of clinical utility rather than statistical improvement, by showing through decision-curve analysis or explicit reclassification tables that patients would move between management categories at a defensible threshold, and I would state what is missing, namely that even an externally validated prognostic model is not evidence that acting on it improves outcomes, which requires a prospective study.

**Grading keywords:** locked model externally validated on independent cohorts and platforms (0.75); three-arm clinical, molecular and combined comparison judged against resampling variability (0.5); discrimination plus calibration with IPCW Brier and calibration plots, because decisions use absolute risk (0.75); subgroup and censoring-pattern checks (0.5); decision-curve or reclassification evidence and the prospective-study caveat (0.5).

</details>

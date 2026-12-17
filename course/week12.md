# Week 12 — Survival Analysis

**Course week:** ML4Genomics, ETH Zürich — Week 12.
**Source:** structure and self-check questions from [julencw/ml4genomics-eth](https://github.com/julencw/ml4genomics-eth) (Autumn 2024 course notes); the week's body is largely truncated in that source and is reconstructed here from its self-check questions.
**Related pages:** [SurvBoard](papers/survboard.md), [scSurv](papers/scsurv.md), [Stable Cox](papers/stable-cox.md), [sparsesurv](papers/sparsesurv.md), [MrVI](papers/mrvi.md).
**Keywords:** survival analysis, right censoring, Kaplan-Meier estimator, log-rank test, hazard function, Cox proportional hazards, partial likelihood, concordance index, DeepSurv, LASSO, prognostic biomarkers, patient stratification, multi-omics integration in survival models, rank-based loss

> **🔑 WHAT → WHY → HOW**
>
> | | |
> |---|---|
> | **What** | The relationship between molecular features and **patient outcome over time** |
> | **Why** | To identify prognostic biomarkers, stratify patients, and predict treatment response |
> | **How** | Kaplan–Meier estimator, log-rank test, **Cox proportional hazards**, LASSO — and their deep extensions |

> **TL;DR.** The defining feature of survival data is **censoring**: for some patients the event has not happened by the end of observation, so their outcome is known only as "later than *t*". Discarding them biases the result and treating them as event-free is false, so survival methods are precisely the machinery for **using partial information correctly**. The Cox model's trick is to make the baseline hazard a nuisance and depend only on the **ranking** of risks.

> **🧭 HOW TO USE THIS.** The survival reference. Be ready to (i) give a right-censoring example, (ii) state the Kaplan–Meier step, (iii) state the log-rank null, (iv) say what the hazard models, (v) answer the rank-invariance question, (vi) weigh DeepSurv against linear Cox, and (vii) integrate multi-omics into a survival model.

---

## 1. Censoring

🧮 **Right censoring** means the event of interest has not occurred for a subject by the end of their observation, so their event time is unknown except that it exceeds the time last observed. Causes: the study ends, the subject leaves, or the subject is lost to follow-up.

⚖️ **Why it cannot be handled by deleting or imputing.** Dropping censored subjects discards the subjects who survived longest and biases survival downward — the healthier the patient, the more likely they are censored. Treating censoring as an event is simply false. **Survival analysis exists to use "the event had not happened by t" as the genuine information it is.**

---

## 2. Kaplan–Meier

🧮 **The estimator.** At each time $t$ at which events occur, the survival curve is multiplied by the conditional probability of surviving that instant:

$$\hat S(t) = \prod_{t_i \le t} \left(1 - \frac{d_i}{n_i}\right)$$

where $d_i$ is the number of events at $t_i$ and $n_i$ the number **at risk** just before it. **The step at $t$ is therefore $1 - d_i/n_i$** applied multiplicatively — the proportion experiencing the event among those still at risk.

⚖️ **Where the censoring is handled.** Censored subjects are removed from the risk set $n_i$ at their censoring time but **cause no step**. So they contribute to every estimate up to their censoring and nothing after — which is exactly the information they carry. This is why late steps are large and jagged: $n_i$ is small, so each event moves the curve a lot, and confidence intervals widen accordingly.

---

## 3. The log-rank test

🧮 **The null hypothesis:** there is **no difference in the survival distributions** between the groups compared — equivalently, their hazard functions are equal at all times.

⚖️ **What it is good and bad at.** It accumulates the difference between observed and expected events at each event time, which makes it most powerful when the hazards are **proportional** — one group consistently worse throughout. It has **little power against crossing survival curves**, where one treatment is worse early and better late, because the early and late differences cancel. A non-significant log-rank test therefore does not mean the groups are the same.

---

## 4. The hazard function and the Cox model

🧮 **The hazard** $h(t)$ models the **instantaneous rate** at which the event occurs at time $t$, **conditional on having survived to $t$**. It is a rate, not a probability, and it shows how risk changes over time — rising, falling, or non-monotone.

🧮 **Cox proportional hazards.** $h(t \mid X) = h_0(t)\exp(\beta^\top X)$: a baseline hazard shared by all subjects, multiplied by a subject-specific factor depending only on covariates. Because the ratio $h(t\mid X)/h_0(t)$ is **time-independent**, the model is "proportional hazards", and $h_0(t)$ **never has to be estimated** — it cancels in the **partial likelihood**, which depends only on the *order* of events and the risk set at each one.

🧮 **Concordance index (C-index).** The fraction of comparable patient pairs whose predicted risk ordering matches their observed outcome ordering. 0.5 is random; 1 is perfect. It is a **rank statistic**.

---

## 5. Deep and regularised extensions

| Model | Relationship to Cox |
|---|---|
| **LASSO-Cox** | Cox with an L1 penalty on $\beta$, which drives most coefficients to zero — essential when features vastly outnumber patients, as with omics data |
| **DeepSurv** | Replaces the linear $\beta^\top X$ with a **neural network**, keeping the Cox partial likelihood as the loss |

⚖️ **The structural point about both.** Everything that makes Cox work — the baseline cancelling, the partial likelihood, the C-index — depends only on the **ranking** of risk scores. So DeepSurv changes the function that computes the score but not the objective's nature, and any monotone rescaling of the scores leaves both the loss and the C-index unchanged.

---

## Understanding questions

**Q1.** Give an example of right-censoring not mentioned in the lecture.

<details>
<summary>Show answer & key points</summary>

**Answer.** The time until a user cancels a subscription service. Users are enrolled when they subscribe and observed until they cancel or until the analysis is performed, and those still subscribed at that point have not experienced the event, so their cancellation time is unknown except that it is later than the time they have been observed. Other equally valid examples include the time until a mechanical component fails in a reliability study, where components still functioning when testing stops are censored; the time until a released prisoner reoffends, where those who have not reoffended by the end of follow-up are censored; the time until an employee leaves a company, where current employees are censored at the date the data is extracted; and the time until a patient relapses after treatment, where those still in remission at last contact are censored. What makes all of these right-censored rather than merely missing is the same structure: the event has not been observed, but the fact of non-observation is itself informative, since it establishes a lower bound on the event time. Two points complete the answer. The censoring must be non-informative for standard methods to be valid, meaning that the reason a subject stopped being observed is unrelated to their risk of the event, which holds when a study simply ends but fails if, for instance, users who are about to cancel stop logging in and are recorded as lost to follow-up, in which case the censored subjects are systematically higher-risk and survival is overestimated. And the distinction from left-censoring, where the event is known to have happened before observation began, and interval-censoring, where it is known only to have occurred between two visits, is worth keeping clear, since periodic-screening data is usually interval-censored rather than right-censored.

**Key points:** time until a subscriber cancels, with those still subscribed at analysis censored at their observed duration; other examples include component failure in reliability testing, reoffending after release, employee departure, and relapse after treatment, all censored at last observation; the shared structure is that non-observation is informative, establishing a lower bound on the event time, which distinguishes it from ordinary missingness; censoring must be non-informative, meaning unrelated to risk, which holds when a study ends but fails when about-to-cancel users stop logging in and are lost to follow-up, making censored subjects systematically higher-risk and overestimating survival; distinguish from left-censoring where the event preceded observation and interval-censoring between visits, as in periodic screening.

</details>

**Q2.** What is the step of the Kaplan–Meier estimate when an event or events happen at time t?

<details>
<summary>Show answer & key points</summary>

**Answer.** At a time at which events occur, the estimate is multiplied by one minus the number of events at that time divided by the number of subjects at risk immediately before it, so the factor applied is one minus the ratio of events to those at risk, and the estimator overall is the running product of these factors over all event times up to the time of interest. The quantity being estimated at each step is the conditional probability of surviving that instant given survival up to it, and the product form follows from the chain rule for conditional probabilities, which is why the estimator is called the product-limit estimator. The risk set is the set of subjects who have neither experienced the event nor been censored before that time, and it is where censoring enters: a censored subject is removed from the risk set at the moment of censoring but produces no step of its own, so it contributes to every estimate up to its censoring time and to none afterwards, which is exactly the information it carries, namely that the subject survived at least that long. Several consequences follow and are worth stating. The curve is a step function that changes only at observed event times and is flat between them, since no information arrives in between. Steps grow larger later in follow-up because the risk set shrinks, so a single late event can move the curve substantially and the confidence intervals widen correspondingly, which is why the tail of a Kaplan-Meier curve should be read with caution. And if the last observation is a censoring rather than an event, the curve does not reach zero and median survival may be unestimable.

**Key points:** multiply by one minus events at that time over the number at risk just before it, giving a running product over event times, the product-limit estimator; each factor estimates the conditional probability of surviving that instant given survival to it, with the product following from the chain rule; the risk set excludes those who already had the event or were censored, and a censored subject leaves the risk set without causing a step, contributing to estimates up to censoring and none after, which is the information it carries; consequently the curve is a step function flat between event times, late steps grow as the risk set shrinks so single events move it substantially and intervals widen, making the tail unreliable, and a final censoring leaves the curve above zero with median survival possibly unestimable.

</details>

**Q3.** What is the null hypothesis of the log-rank test?

<details>
<summary>Show answer & key points</summary>

**Answer.** That there is no difference in the survival distributions of the groups being compared, which is equivalently stated as the hazard functions being equal across the groups at all times. It is a statement about the entire distribution rather than about survival at any single time point or about a summary such as median survival, so rejecting it means the groups differ somewhere in their survival experience without specifying where or in which direction. The test works by considering each time at which an event occurs, computing the number of events expected in each group under the null given the sizes of the group-specific risk sets at that moment, and accumulating the differences between observed and expected counts across all event times into a chi-squared statistic, which is why it uses all the data and handles censoring naturally through the risk sets. Two properties should accompany the definition. The test is most powerful when the hazards are proportional, meaning that one group's hazard is a constant multiple of the other's throughout follow-up, since the per-time-point differences then accumulate consistently in the same direction; indeed it is the score test for the group coefficient in a Cox proportional hazards model, which explains both its form and its optimality in that setting. Conversely it has little power when survival curves cross, as happens when a treatment is harmful early and beneficial later, because early differences in one direction cancel against late differences in the other, so a non-significant result does not establish that the groups are alike and the curves should always be inspected rather than relying on the p-value alone. Weighted variants exist that emphasise early or late differences when a specific alternative is anticipated.

**Key points:** no difference in the survival distributions of the compared groups, equivalently equal hazard functions at all times; it concerns the whole distribution rather than a single time point or a summary such as median survival, so rejection locates no particular time or direction; it compares observed with expected events at each event time given group-specific risk sets and accumulates the differences into a chi-squared statistic, using all data and handling censoring through the risk sets; it is most powerful under proportional hazards, being the score test for the group coefficient in a Cox model, which explains its form and optimality; it has little power against crossing curves since early and late differences cancel, so non-significance does not establish similarity and curves must be inspected; weighted variants emphasise early or late differences for anticipated alternatives.

</details>

**Q4.** What does the hazard function model?

<details>
<summary>Show answer & key points</summary>

**Answer.** The instantaneous rate at which the event occurs at a given time, conditional on the subject having survived up to that time. Formally it is the limit, as the width of a small interval beginning at that time tends to zero, of the probability of the event occurring within the interval given survival to its start, divided by the interval width. Two features of this definition matter. It is conditional on survival, so it describes the risk faced by those still at risk rather than by the original cohort, which is what makes it the natural quantity for describing how danger evolves: a hazard may rise, fall, or be non-monotone, as in the common pattern of high early post-operative risk falling and then rising again with age. And it is a rate rather than a probability, so it is not confined to the interval from zero to one and can exceed one when the time unit is large relative to the speed of events, which is a frequent source of misreading. The hazard determines the whole distribution, since the survival function is the exponential of the negative cumulative hazard, so modelling the hazard is equivalent to modelling survival but is usually more convenient because covariate effects act multiplicatively on it in a natural way. That is the basis of the proportional hazards model, in which a subject's hazard is a shared baseline hazard multiplied by an exponential function of their covariates, so that the ratio between any two subjects' hazards is constant over time and the baseline need never be estimated because it cancels from the partial likelihood. The modelling assumption to flag is proportionality itself, which fails when a covariate's effect changes over follow-up and which should be checked rather than assumed.

**Key points:** the instantaneous event rate at a time, conditional on survival to that time, defined as the limit of the conditional probability over a shrinking interval divided by its width; conditioning on survival means it describes risk among those still at risk, making it the natural description of how danger evolves, able to rise, fall or be non-monotone as with early post-operative risk; it is a rate not a probability so it is unbounded above and can exceed one for large time units, a common misreading; it determines the whole distribution since survival is the exponential of the negative cumulative hazard, but is more convenient because covariates act multiplicatively, which underlies the proportional hazards model where a shared baseline times an exponential covariate term gives time-constant hazard ratios and the baseline cancels from the partial likelihood; proportionality itself is the assumption to check, failing when an effect changes over follow-up.

</details>

**Q5.** Two Cox models estimate relative hazard ratios, with the first model's values twice the second's. Will the Cox loss differ? Will the concordance index?

<details>
<summary>Show answer & key points</summary>

**Answer.** The concordance index will certainly not differ, and the Cox loss will not differ either if the relationship between the two models' outputs is a strictly increasing transformation of the kind described. Both quantities depend on the risk scores only through their ordering. The concordance index is defined as the proportion of comparable pairs of patients whose predicted risk ordering agrees with their observed outcome ordering, so it is a rank statistic by construction and is invariant under any strictly monotone transformation of the scores, of which doubling is one. The Cox partial likelihood is formed, at each event time, from the ratio of the exponentiated risk score of the patient who experienced the event to the sum of exponentiated risk scores across the risk set, and the baseline hazard cancels from it entirely, so the likelihood too depends only on the relative values of the scores within each risk set. A care point is needed here, however, because the invariance of the partial likelihood is to shifts of the linear predictor rather than to arbitrary monotone maps: adding a constant to every score cancels between numerator and denominator and leaves the likelihood unchanged, whereas multiplying every linear predictor by two is not in general invariant, since it changes the relative weights within the risk set, and corresponds to a different and generally worse fit unless the ordering is such that it does not. The statement in the question is naturally read as the models producing hazard ratios that differ by a factor arising from a difference in scale or reference rather than a genuine refitting, in which case nothing that matters changes. The practical lesson is the one worth taking: Cox-based models, including deep ones trained on the partial likelihood, identify risk only up to such transformations, so they rank patients rather than estimating absolute risk, and converting a risk score into a predicted survival probability requires separately estimating the baseline hazard.

**Key points:** the concordance index cannot differ since it is the proportion of comparable pairs whose predicted ordering matches the observed one, a rank statistic invariant to any strictly monotone transformation including doubling; the partial likelihood is built at each event time from the exponentiated score of the event patient over the sum across the risk set with the baseline cancelling, so it depends only on relative scores within risk sets; the care point is that this invariance is to additive shifts of the linear predictor rather than arbitrary monotone maps, since adding a constant cancels while multiplying the linear predictor changes relative weights within the risk set and generally means a different, worse fit; read as a scale or reference difference rather than a refitting, nothing material changes; the lesson is that Cox-based models including deep ones identify risk only up to such transformations, ranking patients rather than estimating absolute risk, so predicted survival probabilities require separately estimating the baseline hazard.

</details>

**Q6.** Give an advantage and a disadvantage of DeepSurv relative to the linear Cox model.

<details>
<summary>Show answer & key points</summary>

**Answer.** The advantage is that it can represent non-linear relationships between covariates and risk, and interactions between covariates, because the linear predictor is replaced by a neural network while the Cox partial likelihood is retained as the training objective. The linear model assumes each covariate contributes additively on the log-hazard scale with a fixed coefficient, so a covariate whose effect is non-monotone, or whose effect depends on the value of another, cannot be captured without the analyst specifying the transformation or the interaction term in advance; the network learns such structure from the data, which matters in molecular data where interactions between pathway members are expected and where effects may saturate. The disadvantages are several and should be given concretely. It requires considerably more data to avoid overfitting, which is the binding constraint in this field because survival cohorts contain hundreds or low thousands of patients while omics features number in the tens of thousands, so the regime is one of extreme dimensionality with few effective events, and regularised linear models frequently match or beat deep models there, as benchmarking work on survival methods has repeatedly found. It is substantially less interpretable, since the linear model yields a hazard ratio per covariate with a confidence interval, which is directly reportable and clinically meaningful, whereas a network gives a score whose dependence on any one feature must be probed post hoc. And it is computationally heavier and more sensitive to architecture, initialisation and hyperparameter choice, which makes results less stable across resamplings, a serious problem when the purpose is to nominate prognostic biomarkers. Both models share the underlying limitations of the Cox framework, namely reliance on proportional hazards and identification of risk only up to monotone transformation.

**Key points:** the advantage is representing non-linear covariate-risk relationships and interactions by replacing the linear predictor with a network while keeping the partial likelihood, where the linear model assumes fixed additive log-hazard contributions and needs transformations or interaction terms specified in advance, which matters for expected pathway interactions and saturating effects; disadvantages are needing far more data to avoid overfitting, binding here since cohorts hold hundreds to low thousands of patients against tens of thousands of features with few events, a regime where regularised linear models often match or beat deep ones as survival benchmarks find; much lower interpretability, since the linear model gives reportable, clinically meaningful hazard ratios with confidence intervals whereas a network needs post-hoc probing; and greater computational cost and sensitivity to architecture, initialisation and hyperparameters, destabilising results across resamplings when the aim is nominating biomarkers; both share proportional-hazards reliance and identification only up to monotone transformation.

</details>

**Q7.** What is the easiest way to integrate multi-omics data in survival models, and what are the more sophisticated alternatives?

<details>
<summary>Show answer & key points</summary>

**Answer.** The easiest way is early integration by concatenation: stack the features from every omics layer into one input matrix and fit a single survival model to it, typically a regularised Cox model since the feature count will greatly exceed the number of patients. Its appeal is simplicity and the fact that it requires no assumption about how the layers relate, but its defects are the ones that attach to early integration generally and are aggravated here. The layer contributing the most features tends to dominate, so a layer with tens of thousands of expression features can swamp a layer with a few hundred clinical or mutation features that may carry more prognostic information; the layers have different scales, sparsities and noise models, which concatenation forces a single treatment upon; and the dimensionality relative to the number of events becomes extreme, so regularisation choices rather than biology determine which features are selected, and selection is unstable across resamplings. The more sophisticated alternatives reduce or structure the input before or during modelling. Dimensionality reduction applied per layer, by principal components or by a learned embedding, compresses each layer to a comparable number of informative dimensions before combining them, which addresses the dominance problem directly. Graph-based methods incorporate prior knowledge of pathways or networks so that features are grouped and regularised by biological structure rather than individually, which both reduces the effective dimension and improves stability. Multi-modal neural architectures use a separate encoder per layer feeding a shared representation on which the survival loss is computed, which is middle integration and allows interactions between layers to be modelled while respecting each layer's statistics. The caution from benchmarking work belongs in the answer: added modalities frequently fail to improve concordance over clinical variables alone, so any integration should be compared against that baseline.

**Key points:** the easiest is early integration by concatenating all layers' features into one matrix and fitting a regularised Cox model given features far exceeding patients; its appeal is simplicity with no assumed inter-layer relationship, but the feature-richest layer dominates so tens of thousands of expression features swamp a few hundred clinical or mutation features that may be more prognostic, differing scales, sparsities and noise models get one treatment, and extreme dimensionality relative to event count makes regularisation rather than biology drive unstable feature selection; alternatives are per-layer dimensionality reduction by principal components or learned embeddings to comparable informative dimensions, addressing dominance; graph-based methods grouping and regularising features by pathway or network prior knowledge, cutting effective dimension and improving stability; and multi-modal networks with per-layer encoders feeding a shared representation carrying the survival loss, which is middle integration respecting each layer's statistics while modelling interactions; the benchmarking caution is that added modalities often fail to beat clinical variables alone, so that baseline must be the comparator.

</details>

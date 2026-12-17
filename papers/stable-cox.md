# Stable Cox: Survival Analysis Under Distribution Shift

**Paper:** Fan, S.-H., Xu, R., Dong, Q., He, Y., Chang, C. & Cui, P. "Stable Cox regression for survival analysis under distribution shifts." *Nature Machine Intelligence* (2024). [doi:10.1038/s42256-024-00932-5](https://doi.org/10.1038/s42256-024-00932-5) · code: [googlebaba/StableCox](https://github.com/googlebaba/StableCox) (`pip install StableCox`) · [Zenodo](https://doi.org/10.5281/zenodo.13852489)
**Lecture link:** **L12 (survival analysis) — the after-lecture paper.** Builds on the Cox model of L12; compare [sparsesurv](papers/sparsesurv.md) (sparsity by distillation), [SurvBoard](papers/survboard.md) (multi-omics benchmarking), [Deep survival models](papers/deep-survival-models.md) (DeepSurv, Cox-Time, DeepHit), and the L3 review [ML pitfalls](papers/ml-pitfalls.md), whose confounding and covariate-shift section is the conceptual background for this paper.
**⚠️ Access note.** The article is paywalled and was **not readable in full while writing this page**. What follows is verified from the published abstract, the author list, the released `StableCox` package and the ML4G lecture-12 questionnaire; the mechanism of the reweighting module and the reading of Figure 4 are reconstructed from the stable-learning literature this group has published and are marked **[reconstructed]** wherever that is the case. Check the published Methods and Fig. 4 before quoting any number.
**Keywords:** stable learning, distribution shift, out-of-distribution generalisation, spurious correlation, stable variables, unstable variables, S and V, sample reweighting, decorrelation, SRDO, independence-driven reweighting, weighted Cox regression, partial likelihood, covariate shift, confounding, biomarker panel, patient stratification, c-index, cohort transfer, HCC, lung cancer, feature selection, Top-N covariates

> **TL;DR.** A Cox model fitted on one cohort routinely fails on the next, because some covariates correlate with survival only through a cohort-specific artefact — a quantification protocol, a referral pattern, a batch. Stable Cox identifies the covariates whose relationship with the outcome is **invariant across environments** and leans on them. It does so in two coupled parts: an **independence-driven sample reweighting** module that learns per-sample weights under which the covariates become mutually (near-)independent, and a **weighted Cox regression** fitted under those weights. Decorrelating the design matrix removes the pathway through which a spurious variable borrows predictive power from a genuinely predictive one, so the weighted fit concentrates on the stable variables. The claimed payoff is generalisation to independent test cohorts plus biomarker panels that stratify patients reproducibly.

> **🧭 EXAM USE.** Three things. (1) The **definition of $S$ and $V$** and the trick question in the lecture: a variable that *causes* the outcome but whose *measurement* is distorted by the environment is **unstable**. (2) The **mechanism**: why decorrelation removes spurious predictive power. (3) **Figure 4**: Stable Cox improves as covariates are removed while Cox PH degrades — be able to explain both directions.

---

## 1. The problem

Standard survival models assume training and test data come from the same distribution. Real cohorts violate this constantly: different hospitals, assay platforms, quantification pipelines, inclusion criteria, treatment eras and populations. The abstract states the consequence directly — real-world varying data sources create unpredictable shifts that undermine the reliability of existing methods, so survival models should use features that are **stable across diverse cohorts** rather than relying on spurious correlations.

Why this bites harder in genomics than elsewhere: with $p \gg n$, a penalised Cox model picks whichever of thousands of correlated transcripts happens to predict best in *this* cohort. Many of those are correlated with the true drivers for cohort-specific reasons, so the fitted panel is partly a fingerprint of the cohort. It validates beautifully by cross-validation *within* the cohort — because cross-validation samples from the same distribution — and then transfers badly.

---

## 2. Stable and unstable variables ($S$ and $V$)

Partition the covariates:

- **$S$ (stable)** — their relationship with the outcome is **invariant across environments**. $P(T \mid S)$ is the same in every cohort, so a coefficient learned in one cohort is valid in the next.
- **$V$ (unstable / spurious)** — they predict the outcome in some environments and not in others, because the association runs through something environment-specific: a confounder that differs between cohorts, a selection effect, a measurement artefact, or a correlation with a member of $S$ that is itself cohort-dependent.

### The lecture's trick question

> *If the expression of gene A causes disease, but the hospital where the measurement was performed also changes gene A (through, say, a different quantification method), is gene A in $S$ or in $V$?*

**$V$.** The classification is about the stability of the relationship between the *recorded variable* and the outcome, not about the underlying biology. What a model sees is not the true expression of gene A but a measured value that equals the truth plus a hospital-dependent distortion. The map from that recorded value to risk therefore changes from hospital to hospital: the same measured number means different biology in different places, so a coefficient estimated in one hospital is wrong in another. The causal claim about gene A remains true; it is simply not usable through this measurement.

Two refinements worth adding in an exam. First, the hospital here acts as a **confounder of the measured variable**: it influences both the recorded value and, through case mix and standard of care, the outcome. Second, **it depends on what is adjusted for**: if the hospital (or a calibration standard) is measured and included, the residual relationship can become stable again. "Stable" is a property of a variable *within a specified model and set of environments*, not an intrinsic property of a gene — which is the honest caveat the method's framing tends to obscure.

---

## 3. The method

Two modules, optimised jointly. **[reconstructed]** for the mechanism; the structure is stated in the abstract as "jointly optimises an independence-driven sample reweighting module and a weighted Cox regression model".

### 3.1 Independence-driven sample reweighting (SRDO)

The released package names the reweighting method **SRDO** (`--reweighting SRDO`), the sample-reweighted decorrelation operator from this group's stable-learning work.

Learn non-negative sample weights $w_i$ such that, **under the weighted empirical distribution**, the covariates become mutually independent — in practice, such that their weighted correlation matrix approaches the identity. SRDO estimates this by constructing a decorrelated reference sample (each covariate resampled independently of the others, which destroys the dependence between columns while preserving each column's marginal) and learning weights that make the real sample look like that reference, for example via a density-ratio classifier.

**Why decorrelation produces stability.** A spurious variable $v$ predicts the outcome only by proxy: it is correlated with some stable variable $s$ that genuinely drives risk, and that correlation is a property of this cohort's population and protocols. When the design matrix is decorrelated, $v$'s correlation with $s$ is broken, so $v$ has nothing left to borrow and its weighted coefficient shrinks towards zero, while $s$ keeps its own direct relationship with the outcome. Equivalently, decorrelation removes the collinearity that makes coefficient estimates unstable in the first place: with correlated columns, the partial likelihood has a flat valley along which weight can slide between $s$ and $v$ at almost no cost in fit, and which point in that valley you land on is determined by noise and by the cohort's particular correlation structure. Decorrelating removes the valley, so the estimated coefficients are the ones the data actually support.

The price, which is worth stating as a limitation, is **effective sample size**. Reweighting to achieve independence concentrates weight on the unusual samples — those whose covariate combinations are atypical — so the effective number of samples contributing to the fit falls, variance rises, and in a cohort of a few hundred patients with few events that cost can exceed the benefit.

### 3.2 Weighted Cox regression

The second module maximises the **weighted partial likelihood**, the standard Cox objective with each term scaled by its sample's learned weight. The package exposes a `--paradigm regr` mode and a `--topN` argument for feature selection, which is what Figure 4 varies. Theoretical guarantees for identifying the stable variables are claimed in the abstract; see the published Methods for the assumptions they require (typically: a linear or partially linear outcome model, and enough variation in the covariates to make the independence target achievable).

---

## 4. Evaluation

From the abstract and the released demos:

- **Simulated data** with planted stable and spurious variables — the only setting with ground truth about which variables *are* stable, and therefore the arm that can establish variable-selection accuracy rather than just prediction.
- **Omics data:** overall survival in **hepatocellular carcinoma** from mRNA expression (`mRNA_HCC_OS.py`), run with and without SRDO so that Stable Cox and plain Cox PH differ in exactly one component.
- **Clinical data:** overall survival in **lung cancer** from clinical covariates (`clinical_lung_OS.py`).
- **Feature selection** experiments varying `--topN`.

The headline evaluation design is **cross-cohort**: fit on one cohort, test on independent ones, and report discrimination (c-index) on each. That is the only design that can demonstrate the claim; a within-cohort cross-validation cannot, because it draws train and test from the same distribution and so is blind to exactly the failure the paper is about. The second claimed result is that the selected biomarker panels stratify patient subtypes significantly, presumably by Kaplan–Meier curves and a log-rank test on the held-out cohorts.

---

## 5. Figure 4 — the question the lecture asks

The questionnaire asks you to explain panels A–C, what "Top 20 / 15 / 10 / 5" mean, what the numbers measure, and why **Stable Cox improves as fewer covariates are used while Cox PH gets worse**.

**What the axes are. [reconstructed]** "Top $N$" is the number of covariates retained: rank the covariates by importance under the fitted model and keep only the top $N$, then refit and evaluate. The panels show, for each cohort and each model, a performance number — the **c-index on that cohort** — as $N$ decreases from 20 to 5.

**Why Stable Cox improves as $N$ falls.** Its ranking puts the stable variables at the top, so restricting to the top $N$ *removes unstable variables first*. Each covariate dropped is one whose coefficient was fitted on a cohort-specific association and contributes an error in a new cohort, so transfer improves. Fewer covariates also means less variance and less collinearity, and the reweighting has to decorrelate a smaller design matrix, which costs less effective sample size. The improvement stops once the stable variables themselves start being cut.

**Why Cox PH gets worse as $N$ falls.** Its ranking is by in-cohort predictive strength, and in the training cohort a spurious variable can easily look stronger than a stable one — that is what makes it spurious. So its top-$N$ list is *enriched* for exactly the variables that do not transfer: as $N$ shrinks, the stable variables are dropped first and the surviving panel is increasingly cohort-specific. There is a second contribution: an unpenalised Cox model with many correlated covariates spreads weight across them, which partially averages out any individual spurious coefficient, and cutting down to a few covariates removes that implicit averaging and leaves the model fully exposed to whichever few it kept.

**The deeper point.** The *divergence* of the two curves, rather than either curve alone, is the paper's real evidence: it shows that the two methods disagree about which covariates matter, in the direction the theory predicts. Reporting only the best point of each would hide that.

---

## 6. Limitations and criticism

**Likely acknowledged**

- Theoretical guarantees hold under assumptions about the outcome model and about the achievability of independence.
- Reweighting reduces effective sample size.

**Worth adding yourself**

- **"Stable" is relative to the environments you happen to have.** A variable can be stable across every cohort in the study and unstable in the next one; nothing in the method can detect a shift that is not represented in the data.
- **The method does not use environment labels** (unlike invariant risk minimisation and related approaches), which is a practical advantage but means it cannot *check* invariance directly; it infers it from decorrelation under the assumption that spurious association operates through covariate correlation. Spurious association that does not — for example a variable directly caused by the outcome, or selection on the outcome itself — is not addressed.
- **Decorrelation is agnostic about direction.** It cannot distinguish a confounded correlation from a genuine mediated pathway, so a variable that is causally downstream of a stable driver, and therefore genuinely informative, is also stripped of its borrowed power.
- **The proportional-hazards assumption is untouched.** Stability of the covariate set says nothing about whether hazards are proportional, and a shift in the *shape* of the hazard over time between cohorts is a distribution shift the method does not address.
- **Interpretation of the biomarker panels.** A panel that transfers is not thereby causal or mechanistic; it is a panel whose measurement-to-risk map happened to be reproducible across the cohorts examined.
- **Baseline strength.** For the comparison to be informative, plain Cox PH should be run with sensible regularisation (lasso, ridge, elastic net), since $\ell_2$ shrinkage is itself a partial remedy for collinearity-driven instability. Check in the published tables which penalised baselines were included.

---

## 7. Cheat sheet

| | |
|---|---|
| **Problem** | Cox models fitted on one cohort transfer badly, because some covariates predict only through cohort-specific associations |
| **$S$ / $V$** | stable = relationship with outcome invariant across environments; unstable = predicts only in some environments |
| **Trick case** | causal gene whose *measurement* is distorted by the hospital → **$V$**, because the recorded-value-to-risk map changes |
| **Method** | independence-driven sample reweighting (**SRDO**) + **weighted Cox partial likelihood**, optimised jointly |
| **Mechanism** | decorrelating the design matrix removes a spurious variable's correlation with the stable variable it borrows from |
| **Cost** | reweighting lowers the effective sample size, raising variance |
| **Data** | simulations with planted $S$/$V$; HCC mRNA overall survival; lung cancer clinical overall survival |
| **Design** | cross-cohort: fit on one, test on independent cohorts (within-cohort CV cannot test the claim) |
| **Metric** | c-index per cohort; plus patient stratification by the selected panels |
| **Fig. 4** | Top-$N$ covariates on the x-axis; Stable Cox improves as $N$ falls (unstable variables dropped first), Cox PH degrades (stable variables dropped first) |
| **Code** | `pip install StableCox`; `--reweighting SRDO` vs `--reweighting None`, `--topN` |

---

## 8. Exam-style questions

**Q1. Stable and unstable variables (3 pts).** If the expression of gene A causes disease, and the hospital in which the measurement was performed also changes the measured value of gene A (because of a different quantification method), would gene A be part of $S$ or of $V$? Justify your answer.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Gene A belongs to $V$, the unstable variables. The partition into $S$ and $V$ is defined by whether the relationship between the variable *as it enters the model* and the outcome is invariant across environments, and the variable that enters the model is not the true expression of gene A but the recorded value, which is the true expression plus a hospital-dependent distortion. Because the distortion differs between hospitals, the same recorded value corresponds to different true expression levels, and therefore to different risks, depending on where the measurement was taken; the conditional distribution of survival given the recorded value changes from environment to environment, which is precisely the definition of an unstable variable. A coefficient estimated for gene A in one hospital is consequently the wrong coefficient in another, and a model that relies on it will transfer badly even though the underlying biological claim that gene A causes disease is entirely correct. In causal terms the hospital acts as a confounder of the measured variable: it influences the recorded value through the quantification protocol and it also influences the outcome through case mix, referral patterns and standard of care, so conditioning on the recorded value alone does not isolate the biological effect. Two qualifications are worth adding. First, the classification depends on what else is in the model: if the hospital, or a calibration standard that captures the protocol difference, is measured and adjusted for, the residual relationship between the corrected measurement and the outcome can become invariant again, so stability is a property of a variable within a specified model and set of environments rather than an intrinsic property of a gene. Second, this is exactly the situation the paper is designed for, since a within-cohort cross-validation would score gene A as an excellent predictor and would give no indication at all that it is unstable.

**Grading keywords:** $V$ / unstable (0.5); the criterion is invariance of the relationship with the outcome across environments, applied to the *recorded* variable, not the biology (1.0); the measurement equals truth plus a hospital-dependent distortion, so the same number means different risk in different hospitals, and the coefficient does not transfer (1.0); the causal claim about the gene remains true, and the classification could change if the hospital or a calibration is adjusted for (0.5).

</details>

**Q2. The method (3 pts).** (a) Name and describe the two modules of Stable Cox. (1.5 pts) (b) Explain why making the covariates independent through sample reweighting should remove the influence of spurious variables. (1.5 pts)

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Stable Cox jointly optimises two components. The first is an independence-driven sample reweighting module, which learns a non-negative weight for each sample such that under the resulting weighted empirical distribution the covariates become mutually independent, in practice by driving the weighted correlation matrix towards the identity; the implementation is the sample-reweighted decorrelation operator, SRDO, which compares the real sample against a reference in which each covariate has been resampled independently of the others, thereby destroying the dependence between columns while preserving each column's marginal distribution, and learns the weights that make the real sample resemble that reference. The second is a weighted Cox regression, the usual proportional-hazards partial likelihood with each event's term scaled by its sample's learned weight. Decorrelation removes the influence of spurious variables because a spurious variable predicts the outcome only by proxy: it has no direct relationship with survival and borrows its apparent predictive power from a correlation with a stable variable that does drive risk, a correlation that arises from this particular cohort's population and protocols. Once the weighting has broken that correlation, the spurious variable has nothing left to borrow and its coefficient in the weighted fit shrinks towards zero, while the stable variable's own direct relationship with the outcome is untouched and it retains its coefficient. The same thing can be said in terms of the geometry of the likelihood: when two covariates are strongly correlated, the partial likelihood has a nearly flat direction along which weight can be shifted between them with almost no change in fit, so which combination is returned is determined by noise and by the cohort's correlation structure rather than by the data; decorrelating removes that flat direction and leaves the coefficients that the data actually identify. The cost is that achieving independence requires putting weight on samples with atypical covariate combinations, which reduces the effective sample size and inflates variance, and in a small cohort with few events that cost can outweigh the gain in stability.

**Grading keywords:** module 1 named and described, learns sample weights making covariates independent, SRDO, decorrelated reference sample (1.0); module 2 weighted Cox partial likelihood, jointly optimised (0.5); spurious variable borrows power via correlation with a stable one, breaking the correlation shrinks its coefficient (1.0); flat direction in the likelihood under collinearity, or the effective-sample-size cost (0.5).

</details>

**Q3. Figure 4 (4 pts).** (a) Explain panels A–C in detail: what do "Top 20", "Top 15", "Top 10" and "Top 5" indicate, and what do the numbers for each cohort and model measure? (2 pts) (b) In Figure 4C, Stable Cox improves in performance as fewer covariates are used, while for Cox PH performance is lower as fewer covariates are used. Describe a likely explanation for this effect. (2 pts)

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The panels show a feature-selection experiment. "Top $N$" refers to the number of covariates retained: for each model the covariates are ranked by importance according to that model's own fit, only the highest-ranked $N$ are kept, and the model is refitted and re-evaluated using just those; the sequence 20, 15, 10, 5 therefore walks from a comparatively rich model down to a very small panel. The number reported for each cohort and model is a survival discrimination score, the concordance index, evaluated on that cohort, which is the proportion of comparable patient pairs ranked correctly by predicted risk, with 0.5 meaning random ranking. Because the cohorts other than the training one are independent, the panels read as a test of transfer rather than of fit, and the comparison that matters is between the two models at each value of $N$ on cohorts the model was not fitted on. The divergence in panel C has a single explanation with two sides, namely that the two models rank covariates by different criteria and therefore drop different ones first. Stable Cox ranks by stability, so its highest-ranked covariates are the ones whose relationship with survival is invariant across environments, and shrinking $N$ removes the unstable covariates first. Every unstable covariate removed is one whose coefficient was estimated from a cohort-specific association and which therefore contributes error on a new cohort, so transfer improves as they go; in addition a smaller panel carries less variance and less collinearity, and the reweighting module has a smaller design matrix to decorrelate, which costs less effective sample size. The improvement would reverse once $N$ became small enough to start cutting the stable variables themselves. Cox PH ranks by apparent predictive strength in the training cohort, and a spurious covariate frequently looks stronger there than a genuinely stable one, since that is exactly what being spurious means in a single cohort; its top-$N$ list is therefore enriched for covariates that do not transfer, and shrinking $N$ discards the stable ones first, leaving a panel that is increasingly cohort-specific. A second contribution is that a model with many correlated covariates spreads weight across them, which partially averages out any one spurious coefficient, so cutting down to a handful removes that implicit averaging and leaves the model fully exposed to whichever few covariates it retained. The important point is that the divergence of the two curves, not the height of either, is the evidence: it shows that the two methods disagree about which covariates matter, in precisely the direction the stability argument predicts.

**Grading keywords:** Top $N$ = number of retained covariates, ranked by each model's own importance, refitted and re-evaluated (1.0); the numbers are c-index per cohort, on independent cohorts, so this is a transfer test (1.0); Stable Cox drops unstable covariates first, so transfer error falls, plus less variance and collinearity (1.0); Cox PH ranks by in-cohort strength, so it drops stable covariates first and keeps cohort-specific ones; optionally the loss of implicit averaging across correlated covariates (1.0).

</details>

**Q4. Evaluation design (2.5 pts).** Why can a standard $k$-fold cross-validation within one cohort not demonstrate this paper's claim, and what design does? What would you additionally require before trusting a published "stable" biomarker panel?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A standard cross-validation splits one cohort into folds, so every fold is drawn from the same distribution as every other: the confounders, protocols, population and selection criteria that make a variable unstable are shared between training and test folds, and a spurious variable predicts just as well in the held-out fold as in the training folds. Cross-validation is therefore blind by construction to the exact failure mode the paper is about, and will happily certify a model built entirely on unstable variables. The design that can demonstrate the claim is cross-cohort evaluation: fit on one cohort and evaluate on one or more independent cohorts that differ in the ways real cohorts differ, reporting discrimination separately on each rather than pooled, so that a failure on one cohort is visible rather than averaged away. Ideally the roles are rotated so that each cohort serves in turn as the training set, since a method that only transfers in one direction has not demonstrated stability. Before trusting a published stable panel I would want several further things. First, the number of independent cohorts and how much they actually differ, since stability across three cohorts from the same consortium, processed by the same pipeline, is a much weaker claim than stability across platforms and populations. Second, a comparison against properly regularised baselines, since ridge and elastic-net penalties already mitigate collinearity-driven instability and a comparison only against an unpenalised Cox model would overstate the gain. Third, an assessment of the effective sample size after reweighting, because concentrating weight on atypical samples inflates variance and a panel selected under a tiny effective sample is itself unstable. Fourth, a check of the proportional-hazards assumption in each cohort, since a change in the shape of the hazard over time is a form of distribution shift that this method does not address. Finally, I would treat the panel as reproducible rather than causal: transferring across the cohorts examined says that the measurement-to-risk map was consistent in those settings, not that the genes are mechanistically involved, and the only way to find out is a prospective cohort or an intervention.

**Grading keywords:** CV folds share the distribution, so spurious variables predict equally well in held-out folds, blind to the failure mode (1.0); cross-cohort evaluation on independent cohorts, reported per cohort, ideally with rotated roles (0.75); additional requirements: number and diversity of cohorts, regularised baselines, effective sample size after reweighting, PH check, or the reproducible-not-causal caveat — any two (0.75).

</details>

**Q5. Critique (2.5 pts).** Name two shortcomings of the approach and propose an improvement for each.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The first shortcoming is that stability is defined relative to the environments that happen to be in the data. The method does not use environment labels, which is convenient in practice, but it also means it cannot verify invariance directly; it infers stability from decorrelation, under the assumption that spurious association operates through correlation between covariates. A variable that is stable across every cohort in the study can still be unstable in the next one, and forms of spurious association that do not run through covariate correlation — selection on the outcome, or a variable that is causally downstream of the outcome — are not addressed at all. An improvement would be to evaluate explicitly against methods that do use environment labels, such as invariant risk minimisation or an explicit test of coefficient invariance across cohorts, and to report how the selected set changes as cohorts are added or removed, which gives a direct empirical handle on how much the "stable" set depends on the particular environments available. The second shortcoming is the cost of reweighting: achieving approximate independence requires upweighting samples with atypical covariate combinations, which reduces the effective sample size and inflates the variance of the coefficient estimates, and in survival analysis the binding constraint is the number of events rather than the number of patients, so a cohort of a few hundred with a modest event rate may not have enough information left after reweighting. The improvement is to report the effective sample size and the effective number of events under the learned weights alongside every result, and to add a regularisation path or a cap on the weights that trades independence against effective sample size explicitly, so a user can see where the method stops being worth it. A third point worth raising is that decorrelation is blind to the direction of a relationship: it cannot distinguish a confounded correlation from a genuine mediated pathway, so a variable that lies causally downstream of a stable driver and is genuinely informative is stripped of its borrowed predictive power along with the truly spurious ones, which may cost accuracy without buying stability.

**Grading keywords:** shortcoming 1 stability is relative to the available environments, no environment labels so invariance is inferred not verified, non-correlation-mediated spuriousness untouched (0.75); fix 1 compare with environment-label methods, report sensitivity of the selected set to which cohorts are included (0.5); shortcoming 2 reweighting costs effective sample size, binding constraint is events (0.75); fix 2 report effective sample size and events, expose the independence versus variance trade-off (0.5).

</details>

---

## Sources

- Fan, S.-H., Xu, R., Dong, Q., He, Y., Chang, C. & Cui, P. *Nature Machine Intelligence* (2024), doi:10.1038/s42256-024-00932-5 — abstract, author list and availability statement. **The full text was not accessible when this page was written**; verify the Methods, the baselines and Figure 4 directly.
- [googlebaba/StableCox](https://github.com/googlebaba/StableCox) — `--reweighting SRDO`, `--topN`, and the HCC mRNA, clinical lung, simulated and feature-selection demos.
- The stable-learning line this builds on (sample reweighting for decorrelation, from the same group) for the mechanism described in §3, marked **[reconstructed]**.
- ML4G lecture 12 (survival analysis) for the Cox model and the after-lecture questions; lecture 3 ([ML pitfalls](papers/ml-pitfalls.md)) for confounding, covariate shift and colliders.

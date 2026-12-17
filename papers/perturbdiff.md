# PerturbDiff: Diffusion Models for Single-Cell Perturbation Response

**Paper:** PerturbDiff (ICML 2026) — a conditional diffusion model that generates post-perturbation single-cell profiles rather than regressing a mean response. Check the paper for the exact noise schedule, conditioning mechanism and benchmark set before quoting figures.
**Lecture link:** Perturbation block, read against [GEARS](papers/gears.md), [State](papers/state.md), [CPA/CDState](papers/cdstate.md), and the critiques in [BiPert](papers/bipert.md) and [Systema](papers/systema.md). The architectural sibling in the regulatory-genomics block is [HiCDiffusion](papers/hicdiffusion.md).
**Keywords:** denoising diffusion, conditional generation, perturbation response, distribution matching, predict-the-mean degeneracy, regression to the conditional mean, heterogeneity, cell-to-cell variability, classifier-free guidance, sample quality versus accuracy, Wasserstein distance, energy distance, calibration

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Inputs** | An unperturbed cell state or context, plus a **perturbation condition** (target gene, compound, dose) used as conditioning |
> | **Model** | A **conditional denoising diffusion** model over expression space: noise is added to a profile and the network learns to remove it given the condition |
> | **Output** | **Samples** from the predicted post-perturbation distribution — i.e. a *population* of plausible cells, not one profile |
> | **Evaluated as** | Distributional distances (Wasserstein/energy distance, MMD) between generated and measured populations, not only mean correlation |
> | **Claim** | Perturbation response is a **distribution**, and a generative model that matches it captures heterogeneity a regression model structurally cannot |

> **TL;DR.** A regression model trained with a squared-error loss predicts the **conditional mean** — it is mathematically unable to do otherwise — so it returns one average post-perturbation profile and says nothing about the fact that cells respond heterogeneously: some cells arrest, some die, some barely change. PerturbDiff replaces regression with **conditional diffusion**, so the output is a sample from a distribution. The pay-off is heterogeneity and calibration; the risk is that **realistic samples are not the same as correct samples**, and generative models are very good at producing realistic ones.

> **🧭 EXAM USE.** This is where to argue the **regression-versus-generation** point cleanly. Be ready to (i) prove that an L2-trained model predicts the conditional mean, (ii) say why that is a problem for perturbation biology specifically, (iii) name the metrics that can detect a model matching the distribution but getting the condition wrong, and (iv) compare with HiCDiffusion, which makes the identical argument in the 3D-genome setting.

---

## 0. The problem, in plain terms

🧮 **The mathematical fact everything rests on.** Minimising expected squared error $\mathbb{E}[(f(x) - y)^2]$ over a conditional distribution $p(y \mid x)$ has a unique minimiser: $f^*(x) = \mathbb{E}[y \mid x]$, the **conditional mean**. So a network trained with mean-squared error cannot output anything but the average response, however large it is. If responses are **multimodal** — some cells arrest, others die, others do nothing — the conditional mean may be a profile **no cell actually has**, exactly as the average of a bimodal distribution lies in its trough.

🧮 **Why this bites hard in perturbation biology, with three concrete cases.**

| Phenomenon | What the mean hides |
|---|---|
| **Incomplete penetrance** | A CRISPR knockout fails in some cells; the measured population is a mixture of perturbed and effectively unperturbed cells, and the mean is a diluted response whose dilution factor is unknown |
| **Bimodal fate** | A drug kills a fraction and arrests the rest; the mean is a blend of two profiles and resembles neither |
| **Dose–heterogeneity** | Cells experience different effective exposures; the spread, not the mean, is what distinguishes a potent compound from a variable one |

⚖️ **And the counter-consideration that an exam answer needs.** Generating a distribution is only better if the distribution is **identifiable from the data**. Single-cell measurements are extremely sparse and noisy per cell, so the observed spread is a convolution of biological heterogeneity with technical noise, and a generative model fitted to match the observed spread will faithfully reproduce **both**. **Matching the measured distribution is therefore not the same as recovering the biological one**, and a model that reproduces dropout-driven variance will look well-calibrated while modelling the assay rather than the cell.

---

## 1. How diffusion works here (Methods)

🧮 **The mechanics in one paragraph.** A forward process adds Gaussian noise to a real profile over many steps until it is pure noise. A network is trained to predict the noise added at each step, conditioned on the perturbation. At generation time one starts from noise and iteratively denoises, conditioned on the desired perturbation, producing a sample. Because sampling is stochastic, repeated runs give different cells — which is the point.

🧮 **Conditioning is the design decision that matters.** The perturbation must enter in a way that actually controls the output. Classifier-free guidance — training with the condition sometimes dropped, then at sampling time extrapolating away from the unconditional prediction — is the standard mechanism, and it has a specific trade-off that is examinable: **increasing the guidance strength makes samples more clearly conditioned but reduces their diversity**, so the model can be tuned to look either well-conditioned or well-calibrated, but tuning for one costs the other. **A paper reporting only one guidance setting has chosen a point on that curve**, and the honest report is the whole curve.

⚖️ **Cost.** Diffusion needs many network evaluations per sample, and a distributional evaluation needs many samples per perturbation, so inference is orders of magnitude more expensive than a regression forward pass. For screening thousands of perturbations this is a real constraint, not a detail.

---

## 2. Evaluation (Results)

🧮 **The metrics that distinguish this from regression.**

| Metric | What it measures | Failure it catches |
|---|---|---|
| **Mean delta correlation** | Whether the average response is right | Nothing about heterogeneity — a regression model wins here by construction |
| **Wasserstein / energy distance** | Whether the whole predicted population matches the measured one | A model that gets the mean right but the spread wrong |
| **MMD** | Distributional discrepancy in a kernel space | Similar, with different sensitivity to tails |
| **Per-cell calibration** | Whether the predicted spread matches the observed spread | Over- or under-dispersion |
| **Ranking across perturbations** | Whether the model orders perturbations correctly | **The one that matters for use** — a model can match every distribution's shape while assigning them to the wrong perturbations |

⚖️ **The evaluation trap specific to generative models.** A model can achieve excellent distributional distances by producing, for every perturbation, a realistic population that is **the same population** — namely the marginal distribution over all perturbed cells. That is the predict-the-mean degeneracy transposed to distributions, and the distributional metrics do **not** catch it. **The diagnostic is to swap the condition**: generate under perturbation A and evaluate against perturbation B's measured population. If the score barely worsens, the conditioning is doing nothing and the model has learned "what perturbed cells look like" rather than "what this perturbation does."

---

## 3. Relation to HiCDiffusion and the general argument

The same argument appears twice in the course and recognising it is worth marks. [HiCDiffusion](papers/hicdiffusion.md) observes that contact maps predicted by regression are **blurry** — because a pixel-wise loss yields the conditional mean of the contact value — and replaces it with diffusion to obtain sharp, realistic maps. PerturbDiff makes the identical move in expression space.

⚖️ **And the identical caveat applies in both.** **Sharpness is not accuracy, and realism is not correctness.** A sharp contact map with loops in the wrong places is more misleading than a blurred one that hedges, because the blur is an honest display of uncertainty while the sharp map asserts structure. The general principle: a generative model moves uncertainty **out of the output and into the sample-to-sample variation**, which is more informative only if you actually draw and examine many samples. **One sample from a diffusion model is less trustworthy than one prediction from a regression model**, and papers that show a single generated example are showing the least informative thing their model produces.

---

## Limitations

- **Realism without correctness** is the central risk, and the condition-swap test is the minimal defence.
- **Observed spread conflates biology with technical noise**, so calibration to measured variance may be calibration to dropout.
- **Guidance strength trades conditioning against diversity**, and single-setting reports hide the trade.
- **Inference cost** is prohibitive for large screens relative to a regression pass.
- **Mode coverage is unverifiable**: a diffusion model can silently drop a rare response mode, and with per-cell data too noisy to identify modes directly, there is no reliable way to detect the omission.
- **It inherits every benchmark problem** identified by Systema and BiPert — if the measurable signal is mostly the shared mean response, a better model of the distribution buys little on the available data.

---

## Exam-style questions

**Q1.** Prove that an L2-trained model predicts the conditional mean, and say why that matters here.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Minimising the expected squared error between a function of the input and the target, taken over the conditional distribution of the target given the input, has a unique minimiser, and that minimiser is the conditional expectation of the target given the input. The argument is that for each input the expected squared deviation decomposes into the variance of the target plus the squared difference between the prediction and the conditional mean, so the only term the prediction can affect is minimised by setting it equal to the conditional mean. The consequence is that a network trained with mean squared error cannot output anything else, no matter how large or expressive it is, because outputting anything else would increase the loss. This matters in perturbation biology because responses are frequently multimodal rather than unimodal, so the conditional mean can be a profile that no actual cell possesses, in exactly the way the average of a bimodal distribution lies in the trough between its modes. Three concrete cases make this biological rather than abstract. Incomplete penetrance means a knockout fails in some fraction of cells, so the measured population mixes perturbed and effectively unperturbed cells and the mean is a diluted response with an unknown dilution factor. Bimodal fate means a drug kills a fraction and arrests the remainder, so the mean blends two profiles and resembles neither. And dose heterogeneity means cells experience different effective exposures, so the spread rather than the mean is what distinguishes a potent compound from a merely variable one. In all three the quantity of interest is a property of the distribution that the conditional mean discards.

**Grading keywords:** states the minimiser is the conditional expectation with the variance-plus-squared-bias decomposition (0.75); concludes an L2 model cannot output anything else regardless of capacity (0.5); multimodality means the mean may be a profile no cell has, with the bimodal-trough analogy (0.75); gives the three biological cases, penetrance, bimodal fate, dose heterogeneity (0.75); the quantity of interest is distributional and the mean discards it (0.5).

</details>

**Q2.** How does conditional diffusion work here, and what does classifier-free guidance trade off?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A forward process progressively adds Gaussian noise to a real expression profile over many steps until it becomes pure noise, and a network is trained to predict the noise added at each step given the perturbation condition. At generation time one starts from noise and denoises iteratively under the desired condition, producing a sample; because the process is stochastic, repeated runs yield different cells, which is precisely the behaviour sought. The critical design question is how the condition actually controls the output. Classifier-free guidance is the standard mechanism: the model is trained with the condition dropped a fraction of the time so that it learns both a conditional and an unconditional denoiser, and at sampling time the conditional prediction is extrapolated away from the unconditional one by a guidance factor. The trade-off is sharp and examinable. Increasing the guidance strength makes samples more clearly characteristic of the requested condition but reduces their diversity, because extrapolation concentrates probability on the most prototypical responses and suppresses the tails; decreasing it preserves diversity but weakens conditioning, so samples drift toward what perturbed cells generically look like. A model can therefore be tuned to appear either well-conditioned or well-calibrated, but not maximally both, and a paper reporting a single guidance setting has silently chosen a point on that curve. The honest report is the whole curve, showing conditioning strength and distributional calibration as functions of the guidance factor, so a reader can see whether any setting achieves both.

**Grading keywords:** forward noising and a network trained to predict noise given the condition, with stochastic sampling giving diverse cells (0.75); classifier-free guidance via condition dropout and extrapolation from the unconditional denoiser (0.75); guidance strength trades conditioning against diversity, with the mechanism of tail suppression (0.75); single-setting reports hide the trade; the whole curve is the honest report (0.5).

</details>

**Q3.** What is the condition-swap test and why is it necessary?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It is generating samples under perturbation A and scoring them against perturbation B's measured population, then comparing with the score obtained against A's own population. It is necessary because distributional metrics such as Wasserstein distance, energy distance and maximum mean discrepancy do not detect the characteristic degenerate solution for a conditional generative model, which is to produce, for every requested perturbation, a realistic population that is actually the marginal distribution over all perturbed cells. Such a model matches each individual perturbation's distribution reasonably well, because each is close to the marginal, and therefore records good distributional scores while containing no perturbation-specific information at all; this is the predict-the-mean degeneracy transposed from point predictions to distributions, and it is more insidious because the usual remedy of switching from absolute profiles to distributional metrics does not address it. If swapping the condition barely worsens the score, the conditioning is contributing nothing and the model has learned what perturbed cells look like rather than what each perturbation does. A full implementation reports the matrix of scores across all condition pairs, since the informative quantity is how much better the diagonal is than the off-diagonal entries, and a ranking metric derived from that matrix, namely whether each generated population's nearest measured population is the correct one, is the most direct statement of whether the model is usable for selecting perturbations. Without this test, a reported distributional score cannot be interpreted.

**Grading keywords:** defines the swap, generating under A and scoring against B, compared with the matched score (0.75); distributional metrics miss the marginal-distribution degeneracy (0.75); such a model scores well while carrying no condition information, the degeneracy transposed to distributions (0.75); the full score matrix with diagonal versus off-diagonal, and nearest-population ranking (0.5).

</details>

**Q4.** The model's predicted spread matches the measured spread. What does that establish?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Less than it appears, because the measured spread is not biological heterogeneity. Single-cell measurements are extremely sparse and noisy per cell, so the observed variance across cells is a convolution of genuine biological variability with technical variance from dropout, capture efficiency, sequencing depth and ambient contamination, and a generative model fitted to reproduce the observed spread will faithfully reproduce both components without distinguishing them. Matching the measured distribution therefore demonstrates that the model has learned the distribution the assay produces, which includes the assay, rather than the distribution of cell states. The practical consequence is that apparent calibration can be achieved by modelling dropout well, and a model praised for capturing heterogeneity may be capturing sampling noise. Three things would make the claim stronger. Replicate structure: if the same biological population is measured twice, the between-replicate variability bounds how much of the spread is technical, and the model's predicted biological spread should be compared against the spread remaining after that is accounted for. Depth manipulation: downsampling reads increases technical variance predictably, so a model representing biology should show its predicted biological spread unchanged while total predicted spread grows. And an explicit noise model: if the generative process separates a biological latent state from an observation model with its own count noise, the two components can be reported separately, which is what makes the claim about heterogeneity testable rather than assumed. Without one of these, matching the observed spread is consistent with modelling the technology.

**Grading keywords:** observed spread convolves biological and technical variance from dropout, capture and depth (0.75); fitting the observed spread reproduces both indistinguishably, so calibration may mean modelling dropout (0.75); replicate structure bounds the technical component (0.5); downsampling as a diagnostic with the predicted invariance (0.5); an explicit biological-latent-plus-observation-noise decomposition makes the claim testable (0.5).

</details>

**Q5.** Compare with HiCDiffusion and state the shared caveat.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The two papers make the same move in different data. HiCDiffusion observes that contact maps predicted by regression under a pixel-wise loss are blurred, because each pixel's optimal prediction is the conditional mean of that contact value, and replaces regression with conditional diffusion to obtain sharp, realistic maps with visible loops and boundaries. PerturbDiff observes that expression responses predicted by regression are the conditional mean response and replaces regression with conditional diffusion to obtain samples from the response distribution. The shared caveat is that sharpness is not accuracy and realism is not correctness. A sharp contact map with loops in the wrong positions is more misleading than a blurred one, because the blur is an honest display of uncertainty whereas the sharp map asserts structure that may not exist, and a reader looking at it cannot tell the difference. The general principle, worth stating explicitly, is that a generative model relocates uncertainty out of the output and into the variation between samples, which is more informative only if many samples are actually drawn and examined; consequently a single sample from a diffusion model is less trustworthy than a single prediction from a regression model, and showing one generated example displays the least informative thing the model produces. The evaluation implication is the same in both settings: the comparison must be distributional and conditional, which for contact maps means asking whether predicted loop positions match measured ones rather than whether maps look realistic, and for expression means the condition-swap and ranking tests rather than sample plausibility.

**Grading keywords:** HiCDiffusion attributes blur to pixel-wise conditional means and uses diffusion for sharpness (0.75); PerturbDiff makes the identical move in expression space (0.5); sharpness is not accuracy and a sharp wrong map is worse than an honest blur (0.75); generative models relocate uncertainty into sample variation, so one sample is less trustworthy than one regression prediction (0.75); the shared evaluation implication, conditional and distributional testing (0.5).

</details>

**Q6.** Why is mode coverage unverifiable, and does it matter?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Verifying that a generative model covers every response mode requires knowing what the modes are, and in single-cell data that is precisely what cannot be established, because per-cell measurements are too sparse and noisy to resolve modes directly: an apparent cluster of responding cells may be a depth artefact, and a genuine rare mode occupying a small percentage of cells is statistically indistinguishable from noise at typical cell numbers. A diffusion model that silently drops such a mode will therefore show no symptom in any distributional metric, since the metric is dominated by the bulk, and the omission cannot be detected by inspection either. It matters a great deal for the applications that motivate the approach. The clinically interesting cells in a drug response are frequently the minority: the fraction that survives, the subpopulation that enters a resistant state, the cells that fail to arrest. A model that reproduces the bulk response beautifully while omitting the resistant minority is wrong in exactly the way that matters, and would pass every aggregate evaluation. Partial mitigations exist. Deliberately seeding known rare populations at known frequencies and testing whether the model generates them gives a positive control. Reporting the generated distribution's tail behaviour rather than only central distances makes omission at least visible. And conditioning evaluations on experimentally identified subpopulations, where sorting or lineage tracing provides ground truth independent of the expression data, turns an unverifiable property into a testable one for those cases. None of these is complete, which is why the limitation should be stated rather than finessed.

**Grading keywords:** verification needs the modes, which sparse noisy per-cell data cannot resolve (0.75); dropped modes leave no trace in bulk-dominated metrics (0.75); it matters because the interesting cells are minorities, resistant or surviving fractions (0.75); mitigations, seeded positive controls, tail reporting, externally identified subpopulations (0.5).

</details>

**Q7.** What does inference cost mean for the intended use?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Diffusion requires many sequential network evaluations to produce one sample, and a distributional evaluation or prediction requires many samples per perturbation, so the cost of a prediction is the product of those two factors and is orders of magnitude greater than a single regression forward pass. The intended use of perturbation models is screening, that is, scoring thousands to millions of candidate perturbations to decide which to test experimentally, and at that scale the cost is a design constraint rather than an implementation detail. Three consequences follow. The natural deployment is two-stage: a cheap regression or bilinear model ranks the whole candidate space, and the diffusion model is applied only to the shortlist where distributional detail matters, such as deciding whether a promising mean response conceals a bimodal fate. The number of samples drawn becomes an accuracy parameter as well as a cost one, so reported results should state it and show how performance varies with it, since a result at a thousand samples per perturbation may not hold at ten. And the comparison with regression is not like-for-like on accuracy alone, because a method that costs a thousand times more must deliver something a regression model cannot, which here is heterogeneity rather than better mean prediction; evaluating it on mean correlation, where regression wins by construction, both misses the contribution and understates the cost problem. The fair framing is performance per unit compute on the distributional questions only the generative model can answer.

**Grading keywords:** many sequential evaluations times many samples, orders of magnitude over a regression pass (0.75); screening at scale makes this a design constraint (0.5); two-stage deployment with cheap ranking then selective generative analysis (0.75); sample count as an accuracy and cost parameter to be reported with a sensitivity curve (0.5); the comparison must be on distributional questions per unit compute, not mean correlation (0.5).

</details>

**Q8.** How do Systema's and BiPert's critiques apply to this model?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Both critiques apply with full force and partly in a new form. Systema's finding is that under harmonised protocols the margins of deep perturbation models over trivial baselines largely disappear, which means this model must be evaluated with the mean-delta baseline, mechanism-stratified held-out perturbations, variance across seeds and splits, and calibration against the split-half reproducibility ceiling, exactly as any regression model would be. BiPert's finding is that the context-by-perturbation interaction contributes little of the predictable signal in current datasets, which bears directly here because if the measurable signal is mostly the shared mean response then a better model of the distribution around that mean buys little on the available data, however principled. Two adaptations are needed because the critiques were framed for point predictions. The reproducibility ceiling must itself be distributional: instead of correlating split-half deltas, one compares the two halves' distributions with the same metric used to score the model, which bounds how well any model could match a measured population given finite cells. And the degenerate baseline must be distributional too, namely generating the marginal distribution over all perturbed cells for every condition, which is the generative analogue of the mean predictor and is what the condition-swap test detects. The defensible position for the paper is therefore narrow but real: it should claim an advantage on distributional and heterogeneity questions, measured against distributional baselines and ceilings, and should not claim improved mean prediction, where a regression model is optimal by construction and the benchmarks are known to be uninformative.

**Grading keywords:** Systema's protocol requirements apply unchanged, baselines, stratified splits, variance, ceiling (0.75); BiPert implies little interaction signal exists, limiting the gain from better distribution modelling (0.75); the ceiling must be made distributional by comparing split-half distributions with the scoring metric (0.75); the degenerate baseline is the marginal distribution, detected by condition swap (0.5); states the narrow defensible claim (0.5).

</details>

**Q9.** Design the evaluation that would establish the heterogeneity claim.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** I would build the evaluation around cases where heterogeneity is independently known, so that the claim is tested rather than assumed. First, positive controls with ground truth: perturbations whose bimodal response is established by an orthogonal measurement, such as a drug where flow cytometry or imaging shows a surviving and an arresting fraction at known proportions, and ask whether the model generates both modes at approximately the right frequencies. Second, the condition-swap matrix across all perturbation pairs, reporting diagonal versus off-diagonal distributional scores and the fraction of generated populations whose nearest measured population is the correct one, which establishes that conditioning works at all. Third, a distributional reproducibility ceiling, computed by splitting each perturbation's cells and comparing the halves with the same metric used to score the model, with every score reported as a fraction of it. Fourth, the guidance curve, showing conditioning strength and calibration jointly as the guidance factor varies, so the reader can see whether any single setting achieves both rather than being shown one chosen point. Fifth, a technical-noise control: downsample reads and confirm that the model's predicted biological spread is stable while its predicted total spread grows as expected, which distinguishes modelling biology from modelling dropout. Sixth, baselines that are generative, including a model that outputs the marginal perturbed distribution regardless of condition and a simple conditional Gaussian with a per-perturbation mean and shared covariance, since beating those is the minimum. The result that would convince me is correct recovery of independently verified bimodality, with a condition-swap matrix showing a clear diagonal, at a guidance setting where calibration is simultaneously acceptable.

**Grading keywords:** positive controls with orthogonal ground truth for bimodality at known proportions (0.75); the full condition-swap matrix with nearest-population ranking (0.75); a distributional reproducibility ceiling from split halves, scores as a fraction of it (0.75); the guidance curve rather than one setting, and the downsampling noise control (0.75); generative baselines, marginal and conditional Gaussian, and a stated convincing outcome (0.5).

</details>

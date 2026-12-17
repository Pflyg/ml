# BiPert: How Far Can Linear Go? Bilinear Baselines for Perturbation Prediction

**Paper:** "How Far Can Linear Go?" / BiPert, arXiv 2611.31227 (2026) — a deliberately minimal **bilinear** model for perturbation-response prediction, offered as a baseline that deep models must beat. Check the preprint for the exact factorisation, regularisation and benchmark set before quoting numbers.
**Lecture link:** Perturbation block. The direct companions are [Systema](papers/systema.md), [the calibrated-metrics paper](papers/virtual-cell-challenge.md), [GEARS](papers/gears.md), [State](papers/state.md) and [CPA-style latent models](papers/cdstate.md). Read it immediately after any deep perturbation model.
**Keywords:** bilinear model, linear baseline, perturbation response, low-rank factorisation, cell context by perturbation interaction, predict-the-mean degeneracy, delta evaluation, calibrated metrics, parameter efficiency, identifiability, benchmark design, baseline hygiene

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Inputs** | A **cell-context** representation (e.g. the unperturbed profile or cell-line identity) and a **perturbation** representation (target gene or compound identity/features) |
> | **Model** | **Bilinear**: the predicted response is a product of a context factor and a perturbation factor, typically through a low-rank matrix — linear in each argument separately, not in both jointly |
> | **Output** | The predicted **change** in expression (the delta) for each gene, under that perturbation in that context |
> | **Parameters** | Orders of magnitude fewer than a deep model; often seconds to fit |
> | **Claim** | Across standard benchmarks it matches or beats much larger models, so published deep-model gains are largely **not from the deep part** |

> **TL;DR.** The perturbation-prediction literature reports steady improvements from increasingly elaborate models. This paper asks what a model does if it is allowed exactly one idea: that a perturbation's effect depends on context **multiplicatively** — the same perturbation pushes different cells along scaled versions of a shared direction. A bilinear model with a low-rank interaction captures precisely that and nothing else, and it **matches the deep models**. The conclusion is not that deep learning cannot work here; it is that **current benchmarks cannot tell whether it does**.

> **🧭 EXAM USE.** This is the baseline-hygiene paper. Be ready to (i) write down the bilinear form and say what it assumes, (ii) explain why it is a *fair* rather than a straw-man baseline, (iii) connect it to the predict-the-mean degeneracy and delta evaluation, and (iv) say what a deep model would have to show to beat it convincingly.

---

## 0. The problem, in plain terms

🧮 **The task.** Given a cell in some context $c$ (a cell line, a cell type, an unperturbed profile) and a perturbation $p$ (knock out this gene, add this drug), predict the resulting expression profile — or, better, the **change** from the unperturbed state.

🧮 **The three degenerate solutions that score well.** Any honest discussion starts here, because they explain why the field's numbers are hard to interpret.

| Degenerate predictor | Why it scores well | What it means |
|---|---|---|
| **Predict the unperturbed profile** | Most of a cell's expression is unchanged by most perturbations, so correlation with the truth is near 1 | The metric is dominated by what did not change |
| **Predict the mean perturbed profile** | Perturbations share a large common response (stress, growth arrest, translation) | The model captures the average effect and ignores *which* perturbation |
| **Predict the mean over contexts** | Context effects are often smaller than the shared response | Context specificity contributes little to the score |

⚖️ **So the only informative evaluation is on the *delta*, per perturbation, relative to these baselines.** That framing is prior to any modelling question and is what makes this paper's result possible: once the degenerate part of the score is removed, what remains turns out to be small enough that a bilinear model captures most of it.

---

## 1. The bilinear idea (Methods)

🧮 **The form.** With a context embedding $u_c \in \mathbb{R}^k$ and a perturbation embedding $v_p \in \mathbb{R}^k$, the predicted change in gene $g$ is

$$\Delta_{c,p,g} \;=\; u_c^\top W_g\, v_p \;+\; a_g \;+\; b_{p,g} \;+\; d_{c,g}$$

where $W_g$ is low-rank, $a_g$ is a gene offset, $b_{p,g}$ is the perturbation's **main effect** (its average response across contexts) and $d_{c,g}$ a context main effect. **The bilinear term is only the interaction** — how the perturbation's effect is modulated by context — while the main effects carry the shared response.

🧮 **Why this decomposition is the whole argument.** It separates exactly the two things the degenerate baselines conflate:

- $b_{p,g}$ alone reproduces "the average effect of perturbation $p$" — i.e. the mean-predictor baseline, now an **explicit term** rather than an implicit failure mode.
- The bilinear term $u_c^\top W_g v_p$ is the only part that can express **context-specific** response.

**So the paper can measure directly how much of the total predictable signal lives in the interaction**: fit with and without the bilinear term and compare. If the interaction term adds little, then context-specific response — which is what every deep model advertises — is a small fraction of the signal, and the deep models' advantage over a main-effects model is correspondingly bounded.

⚖️ **What "linear" does and does not mean here.** The model is *bilinear*, not linear: it is linear in the context given the perturbation and linear in the perturbation given the context, but the product makes it non-linear jointly, which is precisely what lets it express interaction at all. A purely linear model cannot represent "this perturbation does different things in different cells" except by additivity. **This matters in an exam: describing BiPert as "a linear model" understates it, and calling it "non-linear" overstates it.** The honest description is the smallest model class that can express context-dependent effects.

---

## 2. Why it is a fair baseline

🧮 **Three properties that make this different from a straw man.**

1. **It is matched on information.** It receives the same inputs as the deep models — context and perturbation representations — not a reduced set.
2. **It is tuned.** The rank $k$ and the regularisation are selected on validation data, with the same protocol as the competitors, so the comparison is not model-versus-untuned-model.
3. **It is evaluated on the same splits and metrics**, including splits that hold out perturbations and splits that hold out contexts.

⚖️ **And the property that makes it *better* than the deep models in practice.** With far fewer parameters it is far less able to exploit the leakage and shortcuts that inflate deep-model scores, so where it wins, it is winning with less opportunity to cheat. It is also effectively instantaneous to fit, which means the whole evaluation grid — every split, every seed — can be run, whereas deep models are often reported on a single split with a single seed.

---

## 3. What the result implies (Discussion)

🧮 **Three readings, in increasing order of pessimism.**

1. **Benchmarks are saturated.** The measurable signal in current datasets is mostly main effects, which both model classes capture, so the benchmark cannot discriminate. **This is the reading the paper supports and the one to defend in an exam.** It implies the fix is better benchmarks, not simpler models.
2. **Deep models are mis-specified for this data.** Perturbation datasets have few perturbations relative to genes, so a high-capacity model has little to learn from and regularises down to something like a main-effects model anyway.
3. **The biology is not predictable at the level claimed.** If context-specific response is genuinely small compared with measurement noise, then no model will recover it from this data, and the ceiling is experimental rather than methodological.

⚖️ **The discriminating evidence between readings 1 and 3 is the reproducibility ceiling.** Split-half correlation between experimental replicates says how much signal exists to be predicted. If models reach a large fraction of that ceiling, reading 3 holds and the task is near-solved for this data; if there is a large gap, reading 1 or 2 holds and better models or better benchmarks should close it. **Reporting model performance as a fraction of the split-half ceiling is the single most useful change the field could make**, and is what the calibrated-metrics literature argues for.

---

## Limitations

- **A negative result is only as strong as the datasets it uses.** If current benchmarks lack genuine context-specific effects, a bilinear model matching deep ones says nothing about data that has them.
- **The bilinear form assumes multiplicative modulation of a shared direction.** Real interactions can be qualitative — a perturbation that activates a pathway in one cell and a different pathway in another — which no low-rank product expresses.
- **Representation dependence.** The result depends on how context and perturbation are embedded; a richer perturbation representation (pathway membership, chemical structure, target network) might benefit a deep model asymmetrically.
- **It does not predict unseen perturbations well by construction.** With $v_p$ fitted per perturbation, a new perturbation has no embedding unless features supply one, which is exactly where GEARS-style graph priors earn their place.
- **Identifiability.** Main effects and interaction can trade off, so the split of signal between them depends on regularisation, and the "interaction adds little" conclusion needs sensitivity analysis over that choice.
- **It is a diagnostic, not a product.** The useful output is a revised view of what benchmarks measure, not a recommendation to stop building models.

---

## Exam-style questions

**Q1.** Write down the bilinear form and say what each term does.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** With a context embedding u_c and a perturbation embedding v_p, both of dimension k, the predicted change in gene g is a gene-specific bilinear form u_c transpose times W_g times v_p, plus a gene offset a_g, plus a perturbation main effect b_{p,g}, plus a context main effect d_{c,g}, where W_g is constrained to be low rank. The gene offset absorbs each gene's baseline tendency to change. The perturbation main effect is that perturbation's average response across all contexts, so on its own it reproduces exactly the mean-predictor baseline, which is the crucial design feature: the degenerate solution becomes an explicit term rather than an implicit failure mode. The context main effect absorbs each context's average deviation. The bilinear term is the only part of the model that can express a context-specific response, that is, the fact that the same perturbation has different effects in different cells. Because the decomposition is explicit, the model can be fitted with and without the bilinear term and the difference measures directly how much of the predictable signal lives in the interaction rather than in the shared response, which is the paper's central measurement. One caveat on terminology matters: the model is bilinear, not linear, since it is linear in the context given the perturbation and linear in the perturbation given the context but their product is non-linear jointly, and that product is precisely what allows context-dependent effects to be represented at all. A purely additive linear model could not express them.

**Grading keywords:** writes the form with low-rank W_g and the three additive terms (0.75); the perturbation main effect reproduces the mean-predictor baseline as an explicit term (0.75); the bilinear term is the only context-specific part (0.75); fitting with and without it measures the interaction's share of signal (0.5); correctly distinguishes bilinear from linear and from jointly non-linear (0.5).

</details>

**Q2.** Why is this a fair baseline rather than a straw man?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** For three reasons that correspond to the three ways baselines are usually weakened. First, it is matched on information: it receives the same context and perturbation representations the deep models receive, not a reduced input, so any gap cannot be attributed to the deep model simply knowing more. Second, it is tuned under the same protocol, with its rank and regularisation strength selected on validation data exactly as the competitors' hyperparameters are, so the comparison is not a tuned model against an untuned one, which is the commonest way a baseline is made to lose. Third, it is evaluated on identical splits and metrics, including both perturbation-held-out and context-held-out splits, so it is not being given an easier version of the task. A fourth property makes it arguably better than the deep models as an estimate of real performance: with orders of magnitude fewer parameters it has far less capacity to exploit the leakage and shortcut features that inflate deep-model scores, so where it wins it is winning with less opportunity to exploit artefacts. It is also effectively instantaneous to fit, which means the entire evaluation grid of splits and random seeds can be run and reported, whereas deep models in this literature are frequently reported on a single split with a single seed, making their variance unknown. The force of the paper comes from these properties together: a weak baseline matching a strong model would be uninformative, whereas a carefully matched one doing so is evidence about the benchmarks.

**Grading keywords:** matched on information, same context and perturbation representations (0.75); tuned under the same protocol, naming untuned baselines as the usual weakening (0.75); identical splits and metrics including both held-out axes (0.5); lower capacity to exploit leakage, so wins are cleaner (0.5); cheap enough to report the full grid and variance, unlike single-seed deep results (0.5).

</details>

**Q3.** Explain the three degenerate predictors and why delta evaluation is required.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The first is predicting the unperturbed profile itself. Most of a cell's transcriptome is unchanged by most perturbations, so simply returning the control achieves a correlation with the true perturbed profile close to one, meaning the metric is dominated by the genes that did not change and reports almost nothing about the perturbation. The second is predicting the mean perturbed profile across all perturbations. Perturbations share a large common response involving stress, growth arrest and translational changes, so the average perturbed profile is a good prediction for any particular perturbation, and a model that produces it scores well while containing no information about which perturbation was applied, which is fatal if the purpose is to rank or select perturbations. The third is predicting the mean across contexts, which works because context-specific modulation is often smaller than the shared response, so ignoring the cell context costs little on aggregate metrics. Together these mean that a high correlation is uninformative. The only evaluation that measures what the field claims to measure is on the delta, the change relative to the matched control, computed per perturbation, and reported against explicit mean-predictor baselines rather than against zero. Two refinements complete the picture: performance should be reported as a fraction of the experimental reproducibility ceiling, estimated by split-half correlation between replicates, so that absolute numbers become interpretable; and ranking metrics should be reported alongside correlation, since the practical use of these models is choosing which perturbation to try, and that requires relative ordering rather than profile fidelity.

**Grading keywords:** control-as-prediction scores near 1 because most genes are unchanged (0.75); mean perturbed profile exploits the shared stress response and carries no perturbation identity (0.75); mean over contexts exploits small context modulation (0.5); delta evaluation per perturbation against explicit mean baselines is the only informative option (0.75); split-half ceiling and ranking metrics as refinements (0.5).

</details>

**Q4.** The interaction term adds little. What are the possible explanations?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Four, and they have different implications. The first is that context-specific response is genuinely small relative to the shared response, so most of what there is to predict really is the perturbation's main effect and both model classes capture it; this would mean the benchmarks are not wrong but the task is easier and less interesting than advertised. The second is that context-specific response exists but is below the noise floor of the measurements, in which case no model can recover it from this data and the limit is experimental; this is distinguished from the first by the split-half reproducibility ceiling, since if replicates agree poorly on the interaction then the signal is not measurable, whereas if they agree well and models still miss it then the models are at fault. The third is that the interaction exists and is measurable but is not multiplicative, so the bilinear form cannot express it: a low-rank product can only scale a shared response direction per context, and a genuinely qualitative interaction in which a perturbation activates one pathway in one cell type and a different pathway in another has no representation in that form, so a null result from a bilinear model is not a null result for interactions in general. The fourth is identifiability: main effects and interaction trade off against one another, and the split of explained variance between them depends on the regularisation applied, so the conclusion that the interaction contributes little requires a sensitivity analysis across regularisation strengths and ranks before it can be trusted. A complete treatment reports all four, and the paper's claim is strongest for the first two.

**Grading keywords:** interaction genuinely small, making the task easier than advertised (0.5); below the noise floor, distinguished by the split-half ceiling (0.75); not multiplicative, so a low-rank product cannot express qualitative interactions, limiting the null result (0.75); identifiability trade-off with regularisation, requiring sensitivity analysis (0.75).

</details>

**Q5.** Why does BiPert struggle with genuinely unseen perturbations, and what fixes it?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because the perturbation embedding v_p is fitted per perturbation from that perturbation's own observed data, so a perturbation never seen in training has no embedding and the model has nothing to multiply the context factor by. This is the same output-indexing limitation that appears throughout the course: a model that enumerates its conditions as parameters cannot represent a condition outside the enumeration, whether those conditions are cell types in Akita's output heads, cellular contexts in Decima's output layer, or candidate regulatory elements in EpiAgent's token vocabulary. The fix in every case is to make the condition an input described by features rather than an index, so that an unseen condition is a new feature vector rather than a missing parameter. For perturbations the features available are the target gene's identity and its position in a biological network, its pathway membership, its co-expression neighbours, and for compounds the chemical structure and predicted targets. That is exactly what GEARS supplies with a gene-gene graph, allowing the response of an unperturbed gene to be composed from the responses of its graph neighbours, and it is why graph priors earn their place specifically in the unseen-perturbation setting rather than in general. The honest caveat is that feature-based generalisation only works to the extent the features are informative about response, so performance on unseen perturbations should be stratified by distance from the training set in feature space, with same-pathway and novel-pathway held-out perturbations reported separately, because the first requires no real extrapolation.

**Grading keywords:** v_p is fitted per perturbation, so an unseen one has no embedding (0.75); identifies it as the general output-indexing limitation with named parallels (0.75); the fix is features rather than indices, making a new condition a new input vector (0.5); names the available features and GEARS's graph prior composing from neighbours (0.75); stratify by feature-space distance, same-pathway versus novel-pathway (0.5).

</details>

**Q6.** What would a deep model have to show to beat this convincingly?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Five things. First, a win on the delta, per perturbation, against an explicit mean-predictor baseline and against a tuned bilinear model with its rank and regularisation selected on validation data, since beating an untuned baseline shows nothing. Second, a win that persists across the full grid of splits and seeds rather than on a single favourable split, with variance reported, which is cheap for the baseline and should therefore be demanded of the competitor. Third, a win concentrated where the bilinear form is structurally unable to compete, namely on genuinely qualitative interactions where a perturbation acts through different pathways in different contexts, since that is the model class's known blind spot and a win there would be mechanistically interpretable rather than incidental. Fourth, a win on unseen perturbations stratified by distance in feature space, with same-pathway and novel-pathway held-out sets reported separately, because this is where feature-based and graph-based models should have a real advantage and where the bilinear model is weakest by construction. Fifth, the win expressed as a fraction of the split-half reproducibility ceiling, so that the reader can tell whether the improvement is a meaningful share of the available signal or a small movement within noise. A sixth consideration is practical rather than statistical: since the bilinear model fits in seconds, a deep model must justify its cost, so a marginal accuracy gain at several orders of magnitude more compute is a real result about the method but not a reason to use it. Stating that distinction, between a scientific claim and a recommendation, is part of a complete answer.

**Grading keywords:** delta win against mean and tuned bilinear baselines (0.75); persistence across the full split and seed grid with reported variance (0.5); a win concentrated on qualitative interactions, the known blind spot (0.75); unseen perturbations stratified by feature distance (0.5); expressed as a fraction of the reproducibility ceiling (0.5); cost justification, separating the scientific claim from the recommendation (0.25).

</details>

**Q7.** Distinguish "benchmarks are saturated" from "the biology is unpredictable."

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** They predict the same model scores but different reproducibility ceilings, which is what separates them empirically. If benchmarks are saturated in the sense that the measurable signal is mostly main effects, then a large amount of the variance in the data is reproducible across replicates while models capture only the shared part of it, so there is a substantial gap between model performance and the split-half ceiling, and the implication is that better models or better-designed benchmarks should close that gap. If instead the biology is unpredictable at the level claimed, because context-specific response is genuinely small relative to measurement noise, then replicates themselves disagree about the interaction, the split-half ceiling is low, and models are already close to it; the implication is that the limit is experimental and the correct response is more replication, deeper sequencing or larger cell numbers rather than better architectures. The operational test is therefore to estimate the ceiling directly by splitting each perturbation's cells in half, computing each half's delta, and correlating them, then reporting every model score as a fraction of that number. A third possibility sits between them, that deep models are mis-specified for data with few perturbations relative to genes and regularise down to something like a main-effects model, which would show up as deep models matching the bilinear one while both sit well below a high ceiling. Distinguishing all three requires the ceiling to be reported, which is why the calibrated-metrics literature treats it as the field's most important missing statistic rather than as an optional diagnostic.

**Grading keywords:** both predict equal scores but differ in the reproducibility ceiling (0.75); saturated means a large gap to a high ceiling, implying better models or benchmarks (0.75); unpredictable means a low ceiling already reached, implying more experimental power (0.75); the operational split-half test and reporting scores as a fraction of it (0.5); the mis-specification possibility as a third case (0.25).

</details>

**Q8.** What cannot a low-rank product express?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A rank-k bilinear term restricts the context's influence to scaling a small number of shared response directions: the perturbation selects a combination of k latent response programmes, the context reweights them, and the output is a weighted sum. Several real phenomena do not fit. A qualitative interaction, where a perturbation activates one pathway in one cell type and an entirely different pathway in another, requires response directions that are not shared, which at rank k is only possible if k is large enough to hold every context-specific programme separately, at which point the model is no longer parsimonious and the fitting problem becomes underdetermined given the small number of perturbations. Threshold and saturation effects, where a response appears only once a pathway component exceeds some level, are non-linear in the context in a way no product captures. Sign reversals, where a perturbation increases a gene in one context and decreases it in another, are representable only through a sign change in a latent factor, which couples that reversal to every other gene loading on the factor rather than letting it be gene-specific. Combinatorial perturbations with genuine epistasis are outside the form entirely unless the pair is given its own embedding, which defeats the purpose. The honest reading is therefore that BiPert's result bounds how much of the measurable signal is multiplicative, not how much interaction exists, and a convincing demonstration that deep models help would come from datasets designed to contain exactly these non-multiplicative phenomena, with results reported separately for them.

**Grading keywords:** rank-k restricts context to reweighting shared response directions (0.75); qualitative context-specific pathways need unshared directions, forcing large k and underdetermination (0.75); thresholds and saturation are non-linear in context (0.5); sign reversals couple across genes through a shared factor (0.5); epistasis in combinations needs its own embedding; the result bounds multiplicative signal only (0.5).

</details>

**Q9.** How should the field change in response to this paper?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Three changes to practice and one to data generation. First, baseline hygiene should become mandatory: every perturbation-prediction paper should report the control-as-prediction, mean-perturbed-profile and tuned bilinear baselines on the same splits, seeds and metrics, since all three are cheap and their omission is what has allowed uninterpretable numbers to accumulate. Second, metrics should be reported on the delta and calibrated against the split-half reproducibility ceiling, so that a score becomes a fraction of the achievable rather than an absolute correlation, which is the only way readers can tell whether an improvement is meaningful; ranking metrics should accompany correlation, because the intended use is selecting which perturbation to try. Third, splits should be stratified by mechanistic distance, reporting held-out perturbations sharing a target or pathway with training separately from genuinely novel ones, and held-out contexts should include primary cells rather than only additional cell lines. The change to data generation is the most consequential: current benchmarks appear not to contain enough genuine context-specific interaction to discriminate between model classes, so new datasets should be designed to contain it, by profiling the same perturbations across deliberately dissimilar contexts, including cases where a perturbation is known to act through different pathways, and with enough replication to estimate the interaction's reproducibility. The correct conclusion is not that modelling effort is wasted but that the field has been optimising against a measurement that cannot distinguish success from failure, and fixing the measurement is a prerequisite for the modelling question being answerable at all.

**Grading keywords:** mandatory baselines, control, mean, tuned bilinear, on identical splits and seeds (0.75); delta metrics calibrated to the split-half ceiling, plus ranking metrics for the intended use (0.75); mechanism-stratified splits and primary-cell contexts (0.5); new data designed to contain real interaction across dissimilar contexts with replication (0.75); frames the conclusion as a measurement problem, not an indictment of modelling (0.25).

</details>

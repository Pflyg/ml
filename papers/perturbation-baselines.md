# Deep Learning Does Not Outperform Simple Baselines for Perturbation Prediction

**Paper:** Ahlmann-Eltze, C., Huber, W. & Anders, S. "Deep-learning-based gene perturbation effect prediction does not yet outperform simple linear baselines." *Nature Methods* (2025). [doi:10.1038/s41592-025-02772-6](https://doi.org/10.1038/s41592-025-02772-6)
**Lecture link:** L8 (foundation models — the critique). Pairs with the [zero-shot evaluation](papers/scfm-zeroshot.md); evaluates [scGPT](papers/scgpt.md), GEARS and related models.
**Keywords:** perturbation prediction, Perturb-seq, CRISPRi, CRISPRa, combinatorial perturbation, unseen perturbation, GEARS, scGPT, scFoundation, additive baseline, mean baseline, linear model with gene embeddings, Pearson delta, mean squared error on top DEGs, metric choice, baseline strength, Norman, Adamson, Replogle, evaluation design

**2026:** [TxPert](papers/txpert.md), [the low-rank decoder bottleneck](papers/low-rank-bottleneck.md).


**Recent (2025–26):** [State](papers/state.md) and [the Virtual Cell Challenge](papers/virtual-cell-challenge.md).


**See also:** [GEARS](papers/gears.md) — the method this critique is principally aimed at.


> **🧭 EXAM USE.** The cleanest "check your baseline" paper in the course. Know the **three baselines**, the **metric critique** (why plain Pearson on expression is nearly meaningless), and the **linear-probe finding**.

---

## 1. The task

Given single-cell transcriptomes of cells in which individual genes have been knocked down or over-expressed (Perturb-seq, CRISPRi/CRISPRa), predict the expression profile resulting from:

- a **perturbation not seen in training**, or
- a **combination** of two perturbations whose single effects were seen.

If this worked, it would let one screen computationally instead of experimentally, which is why the task attracted deep models (GEARS, scGPT, scFoundation and others) that use gene-embedding or knowledge-graph priors to generalise to unseen genes.

## 2. The baselines — the heart of the paper

| Baseline | Prediction | What it tests |
|---|---|---|
| **Mean / unperturbed** | Predict the average profile of control cells, ignoring the perturbation entirely | How much of the measured profile is simply "a cell of this type" |
| **Additive** | For a double perturbation A+B, predict the sum of the two single effects: $\Delta_{A+B} = \Delta_A + \Delta_B$ | Whether the model captures any genuine **interaction**, since additivity is the null hypothesis of no epistasis |
| **Linear with gene embeddings** | A linear map from a perturbed gene's embedding to its expression effect | Whether a nonlinear deep model is needed at all, once the same prior information is available |

🧮 **Why the mean baseline is so strong.** A perturbation typically changes a few hundred genes out of twenty thousand, and most by modest amounts. If one evaluates by correlating predicted with observed *expression*, the correlation is dominated by the enormous dynamic range of baseline expression — ribosomal and mitochondrial genes high, most genes near zero — which the mean baseline reproduces exactly. A Pearson of 0.95 on expression can therefore be achieved while predicting nothing whatever about the perturbation.

## 3. The metric critique

**Consequences for metric choice:**

| Metric | Problem / use |
|---|---|
| Pearson on expression | Dominated by baseline expression; the mean baseline scores highly; **essentially uninformative** |
| **Pearson delta** (correlation of predicted vs observed *change* from control) | Removes the baseline; this is the minimum acceptable metric |
| Restriction to **top differentially expressed genes** | Focuses on where the effect is, but the DEG set is chosen using the observed data, which can favour methods that predict large effects |
| MSE on delta | Measures calibration of effect size as well as direction |
| Per-perturbation rather than pooled | Pooling lets a few large-effect perturbations carry the score |

**Every claim must be accompanied by the baseline's score on the same metric.** A number without its baselines cannot be interpreted.

## 4. Results

1. **No deep method reliably beat the additive baseline** on combination prediction. Additivity — the assumption of no interaction at all — was as good or better.
2. **For unseen single perturbations, the mean baseline was highly competitive**, especially under expression-level metrics.
3. **A linear model given the same gene embeddings matched the deep models.** Plugging scGPT's gene embeddings into a plain linear predictor performed as well as scGPT's own decoder — so whatever value the embeddings have is accessible linearly, and the nonlinear machinery adds nothing.
4. **Reported advantages were sensitive to metric and evaluation-split choices**: they tended to appear under expression-level metrics and pooled scoring and to vanish under delta metrics and per-perturbation scoring.

## 5. Why this happens

- **Data scarcity relative to task difficulty.** A Perturb-seq screen covers hundreds to a few thousand perturbations, far fewer than the number of parameters in these models, and the combinatorial space is vastly larger than what is measured.
- **Effects are small relative to noise** for most perturbations, so there is little signal to fit.
- **Genuine epistasis is rare in these screens** — most double perturbations really are close to additive — so additivity is not a strawman but an excellent model of the biology.
- **Gene embeddings encode co-expression**, and co-expression mostly recapitulates pathway membership, which is largely what a linear model can use.

## 6. What the paper asks for

1. Report **every** baseline: mean, additive, and linear-with-embeddings.
2. Use **delta** metrics, per perturbation, and report effect-size calibration not just direction.
3. Define the evaluation split explicitly: unseen single, unseen combination of seen singles, unseen combination of unseen singles — these are very different difficulties.
4. Report variability across seeds and splits.
5. Release predictions, not only metrics, so others can rescore.

## 7. Limitations of the critique

- Restricted to current datasets and models; larger or better-designed screens may change the picture.
- Showing that present methods fail is not a proof that the task is impossible.
- The baselines themselves embody assumptions (additivity is a model too), and an additive baseline that wins on average may still fail exactly where interactions matter most, which is also where biology is most interesting.
- Some deep models were not tuned by their authors for these specific splits.

## 8. Exam-style questions

**Q1.** Describe the perturbation-prediction task.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The input is single-cell transcriptomic data from a perturbation screen, typically Perturb-seq with CRISPR interference or activation, in which each cell carries a guide RNA that knocks down or over-expresses a particular gene, together with control cells. The task is to predict the transcriptome resulting from a perturbation that the model has not been trained on, either a single gene not present in the training set or a combination of two genes whose individual effects were observed but whose joint effect was not. The motivation is that the space of possible perturbations, and especially of combinations, is far larger than any screen can measure, so a model that generalised would allow computational screening to prioritise experiments; the central difficulty is that the available training data cover only hundreds to a few thousand perturbations while the combinatorial space is enormous, and the effect of most perturbations is small relative to measurement noise.

**Grading keywords:** Perturb-seq input with CRISPRi/a guides and controls (0.5); predict unseen single or unseen combination (0.75); motivation of computational screening and the data-scarcity difficulty (0.5).

</details>

**Q2.** Define the three baselines.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The mean or unperturbed baseline predicts the average expression profile of the control cells for every perturbation, ignoring which gene was targeted, and therefore measures how much of a predicted profile is accounted for simply by the cell type rather than by the perturbation. The additive baseline applies to combinations and predicts the effect of perturbing A and B together as the sum of the separately measured effects of perturbing A and of perturbing B, which is the null hypothesis of no interaction and therefore the correct reference against which any claim to have captured epistasis must be judged. The linear baseline with gene embeddings fits a linear map from the embedding of the perturbed gene to the expression change it produces, using the same prior information the deep models use, and therefore tests whether nonlinearity contributes anything beyond what the embeddings already supply.

**Grading keywords:** mean baseline predicts control average, isolating the cell-type contribution (0.5); additive baseline as the no-interaction null for combinations (0.75); linear-with-embeddings baseline isolating the value of nonlinearity (0.5).

</details>

**Q3.** Why is Pearson correlation on expression a bad metric here?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Expression levels span several orders of magnitude, with ribosomal and mitochondrial transcripts very high and the majority of genes near zero, whereas a typical perturbation changes a few hundred genes out of twenty thousand and most of those only modestly. A correlation computed on expression is therefore dominated almost entirely by the baseline profile, which is shared between the prediction and the observation regardless of what the model knows about the perturbation, so a prediction consisting only of the control average can achieve a correlation around zero point nine five while containing no information about the perturbation whatsoever. The metric consequently cannot distinguish a good model from a trivial one, and any reported value is uninterpretable without the baseline's value on the same metric. The minimum acceptable alternative is to correlate the predicted change from control with the observed change, which removes the shared baseline, and ideally to restrict attention to the genes that actually respond and to score per perturbation rather than pooling, so that a few large-effect perturbations cannot carry the result.

**Grading keywords:** huge dynamic range of baseline expression dominates the correlation (0.75); the mean baseline achieves ~0.95 while predicting nothing about the perturbation (0.5); therefore uninterpretable without baselines (0.25); remedy is Pearson delta, top responding genes, per-perturbation scoring (0.5).

</details>

**Q4.** What did the paper find about combination prediction?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** No deep learning method reliably outperformed the additive baseline, meaning that simply summing the separately measured effects of the two single perturbations predicted the double perturbation as well as or better than models designed specifically to capture interaction. Since additivity is exactly the hypothesis that there is no interaction, this says that the models were not capturing epistasis, which is the only thing a combination model has to contribute beyond the singles. Part of the explanation is biological rather than methodological: in these screens most double perturbations genuinely are close to additive, so the baseline is not a strawman but an accurate model of the data, and a method can only beat it on the minority of pairs that genuinely interact, which is too small a signal to show up in a pooled score. The finding also held up only when delta-based, per-perturbation metrics were used; advantages reported elsewhere tended to appear under expression-level and pooled scoring and to disappear otherwise.

**Grading keywords:** no method reliably beat additivity (0.75); additivity is the no-interaction null, so epistasis was not captured (0.5); most double perturbations really are additive, making the baseline strong and the signal rare (0.5); sensitivity of the conclusion to metric and pooling choices (0.25).

</details>

**Q5.** Explain the linear-probe finding and what follows from it.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The authors took the gene embeddings produced by a deep model such as scGPT and fitted a plain linear map from those embeddings to the expression changes, and found that this linear predictor performed as well as the deep model's own decoder. What follows is that whatever useful information the embeddings contain is linearly accessible, so the nonlinear machinery stacked on top of them contributes nothing measurable on this task, and the apparent performance of the deep model should be attributed to its embeddings rather than to its architecture. A plausible explanation is that gene embeddings largely encode co-expression structure, which in turn largely recapitulates pathway membership, and that a linear combination of pathway memberships is already most of what can be extracted for predicting a perturbation's effect. Methodologically the finding generalises into a recommendation: whenever a deep model is proposed, one should fit a linear probe on its own representations as a baseline, because it separates the value of the representation from the value of the architecture, and it is cheap.

**Grading keywords:** linear map on the model's own embeddings matches its decoder (0.75); therefore the architecture adds nothing and credit belongs to the embeddings (0.5); plausible reason, embeddings encode co-expression and hence pathways (0.5); general recommendation to always fit a linear probe (0.5).

</details>

**Q6.** Give three reasons the task is intrinsically hard.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** First, the data are scarce relative to the task: a Perturb-seq screen measures hundreds to a few thousand perturbations while the space of single perturbations spans the whole genome and the space of pairs is quadratically larger, so the model is asked to extrapolate far beyond what it has seen, with far fewer training examples than it has parameters. Second, the signal is weak relative to noise, because most perturbations change only a modest number of genes by modest amounts, and single-cell measurements of those changes are themselves noisy, so there is little for a model to fit and a large risk of fitting the noise instead. Third, generalisation to an unseen gene requires knowing something about that gene from outside the screen, which in practice means gene embeddings derived from co-expression or from a knowledge graph, so the model inherits whatever is wrong or missing in that prior and cannot generalise to genes about which the prior is uninformative, which are disproportionately the poorly studied genes a screen would most want to predict.

**Grading keywords:** data scarcity against a genome-scale and quadratic combination space, fewer examples than parameters (0.5); weak effects relative to single-cell noise (0.5); generalisation to unseen genes depends wholly on an external prior, which is weakest for understudied genes (0.75).

</details>

**Q7.** Why does the choice of evaluation split change the conclusions?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The phrase unseen perturbation covers several tasks of very different difficulty, and which one is used determines what a reported number means. Predicting an unseen combination of two singles that were both in the training set requires only interpolation plus any interaction term, and the additive baseline already solves most of it; predicting an unseen single gene requires transferring information about that gene from an external prior and is substantially harder; predicting an unseen combination of genes neither of which was seen singly requires both at once and is harder still. A paper that reports one aggregate number across a mixture of these, or that chooses the easiest split, can appear to show generalisation that it has not demonstrated, and because the splits are often described only briefly the difference is easy to miss. Splits also interact with the prior: if held-out genes are chosen at random they will mostly be genes well represented in the co-expression prior, whereas a split that holds out poorly characterised genes tests the regime that actually matters. The conclusion is that the split must be stated explicitly, results reported separately for each regime, and variability across several random splits and seeds reported rather than a single number.

**Grading keywords:** names at least three regimes of increasing difficulty with why each differs (0.75); aggregating or choosing the easy split inflates apparent generalisation (0.5); random held-out genes are the well-characterised ones, so the hard regime is untested (0.5); report splits explicitly, separately, with variability (0.5).

</details>

**Q8.** Is the additive baseline itself problematic? Argue both ways.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** In its favour, additivity is the right null hypothesis for a combination because it encodes precisely the assumption that the two perturbations do not interact, so any method claiming to model interaction must beat it to have demonstrated anything; it also turns out to be empirically excellent in these screens, since most double perturbations genuinely are close to additive, which means it is a strong model of the biology rather than a convenient strawman. Against it, additivity is itself a model with assumptions, and the cases where it fails are not a random subset but exactly the epistatic interactions that motivate combinatorial screening in the first place, such as synthetic lethality and buffering relationships, so a baseline that wins on average can be winning by being right about the uninteresting majority while being wrong about every case anyone cares about. It also depends on the scale on which effects are measured, since additivity in log space is multiplicativity in linear space and a pair can look interacting on one scale and additive on the other, which makes the comparison partly a choice of parameterisation. The resolution is to report performance separately on the subset of pairs that are empirically non-additive, identified from the data, so that a method is judged on whether it predicts interaction where interaction exists rather than on a pooled average dominated by additive pairs.

**Grading keywords:** for: additivity is the correct no-interaction null and is empirically accurate here (0.75); against: it fails exactly on the epistatic cases that matter, so a pooled win is uninformative (0.75); scale dependence, additive in log is multiplicative in linear (0.5); resolution, score separately on empirically non-additive pairs (0.5).

</details>

**Q9.** Write the evaluation protocol you would require from a new perturbation-prediction paper.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** I would require that the evaluation splits be defined explicitly and reported separately, distinguishing unseen single perturbations, unseen combinations of seen singles and unseen combinations of unseen singles, with the held-out genes characterised so that it is clear whether they are well or poorly represented in whatever external prior the model uses. All results would have to be reported on delta metrics, that is on the predicted change from control rather than on expression, computed per perturbation rather than pooled, with both a correlation to assess direction and a mean squared error or comparable quantity to assess calibration of effect size, and with the set of genes scored defined in advance rather than selected using the observed outcome. Three baselines would have to appear in every table alongside the method: the control mean, the additive prediction for combinations, and a linear probe fitted on the method's own embeddings, since the first two bound how much of the score is trivial and the third separates the representation from the architecture. Performance on the subset of pairs that are empirically non-additive would be reported separately, because that is where a combination model earns its keep. Finally I would require variability across seeds and splits rather than single numbers, and the release of the predicted profiles themselves, not merely the metrics, so that others can rescore the predictions under different metrics without retraining anything.

**Grading keywords:** splits defined and reported separately, with held-out gene characterisation (0.5); delta metrics per perturbation, direction and calibration, gene set pre-specified (0.75); all three baselines in every table (0.75); separate reporting on empirically non-additive pairs (0.5); variability and release of predictions for rescoring (0.5).

</details>

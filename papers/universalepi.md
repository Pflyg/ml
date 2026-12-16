# UniversalEPI: Cell-Type-Specific and Differential Chromatin Interactions from Sequence + ATAC

**Paper:** Boeva lab (ETH Zürich) with co-authors including F. J. Theis. "UniversalEPI: robust prediction of cell type-specific and differential chromatin interactions from DNA sequence and chromatin accessibility." *Nucleic Acids Research* 54, gkag485 (2026). [doi:10.1093/nar/gkag485](https://doi.org/10.1093/nar/gkag485) · [bioRxiv](https://www.biorxiv.org/content/10.1101/2024.11.22.624813)
**Lecture link:** L5 (3D genome); compare [C.Origami](papers/corigami.md), [Akita](papers/akita.md), [EPCOT](papers/epcot.md).
**Keywords:** enhancer–promoter interaction, EPI, Hi-C, ATAC-seq, accessible regions only, two-stage model, TF binding CTCF SP1 YY1, transformer, stochastic gates, deep ensemble, aleatoric uncertainty, epistemic uncertainty, β-NLL, differential interactions, macrophage activation, esophageal adenocarcinoma, unseen cell types

**See also:** [the ABC model and CRISPRi screens](papers/abc-crispri.md).


> **TL;DR.** UniversalEPI predicts Hi-C interaction strength **only between accessible (ATAC) regions** up to 2 Mb apart, using DNA sequence and ATAC signal. **Stage 1** learns TF binding (CTCF in both orientations, SP1, YY1) from 1 kb windows. **Stage 2**, a lightweight transformer (~2.5M parameters), predicts pairwise interactions among accessible regions. A **deep ensemble with a β-NLL loss** provides aleatoric and epistemic uncertainty, which enables **statistical differential analysis** between conditions. It generalises to unseen cell types (Spearman > 0.9) and is much cheaper than C.Origami.

> **🧭 EXAM USE.** UniversalEPI is the **uncertainty** paper of the 3D block. Be able to define aleatoric versus epistemic uncertainty, say how each is estimated (β-NLL predicted variance; 10-member deep ensemble), and explain why uncertainty is what makes *differential* interaction calling possible at all.

---

## 0. The paper section by section

| Paper section | What it does | Covered in |
|---|---|---|
| **Abstract / Introduction** | Hi-C exists for few cell types; sequence-only models cannot represent a cell type and track-heavy models need CTCF ChIP-seq, which most samples lack; and no existing predictor supports *statistical* comparison between conditions, because none reports uncertainty | §1, §2 |
| **Results 1 — the two-stage model** | Stage 1 predicts TF binding (CTCF in both orientations, SP1, YY1) from 1 kb windows of DNA + ATAC; frozen features feed Stage 2, a ~2.5 M-parameter transformer predicting pairwise interactions among accessible regions | §1, §1a |
| **Results 2 — accuracy in unseen cell types** | Trained on two cell lines and tested on two others with held-out chromosomes, both directions; Spearman > 0.9, the only method reaching it | §3 |
| **Results 3 — comparison with baselines** | C.Origami (original *and* retrained without CTCF ChIP-seq for fairness), Akita, EPCOT, ChromaFold, plus trivial Distance/Median/Swap baselines | §3 |
| **Results 4 — uncertainty quantification** | β-NLL predicted variance for aleatoric, a 10-member deep ensemble for epistemic | §2 |
| **Results 5 — differential interactions** | Confidence-aware fold change; zero-shot macrophage activation time course (THP-1, LPS + IFN-γ) with gained/lost loops recovered at ≥4× random TPR | §2, §3 |
| **Results 6 — application** | Oesophageal adenocarcinoma pseudobulk scATAC | §3 |
| **Discussion** | Predicted contacts are not necessarily functional; three TFs only; C.Origami remains better on its own training cell lines | §4 |
| **Methods** | Stage architectures, stochastic gating, ICE normalisation and log target, splits, ensemble and loss details | §1–§3 |

**How the Results work as an argument.** (1) Accuracy in genuinely unseen cell types is the entry requirement, and the design of that test — swapping which cell lines train and which test, *and* holding out chromosomes inside the test cell lines — is what makes it credible; (2) the baseline set is the part to notice, because retraining C.Origami **without** CTCF ChIP-seq removes its input advantage, and the trivial Distance/Median/Swap baselines establish the floor that contact prediction must clear given that separation dominates contact frequency; (3) uncertainty is the actual contribution, since it is what (4) differential calling requires; and (5) the macrophage time course is the demonstration that the differential machinery works zero-shot on a real biological transition. An exam answer should identify **uncertainty → differential analysis** as the contribution and accuracy as the licence for it.

---

## 1. Inputs → outputs

| Stage | Input | Output |
|---|---|---|
| Stage 1 (5-layer 1D CNN) | 1 kb one-hot DNA + ATAC p-value signal per accessible region | Binding of CTCF (forward/reverse), SP1, YY1; frozen conv features passed on |
| Stage 2 (transformer + stochastic gating feature selection) | 401 consecutive accessible regions (~4 Mb), with inaccessible stretches represented only by the **distances** between peaks | Log, ICE-normalised Hi-C for pairs among the central 200 regions, up to 2 Mb apart, plus a predicted **variance** |

⚖️ **Design choice: accessible regions only.** Reconstructing full Hi-C maps (as C.Origami and Akita do) spends capacity on inaccessible regions that rarely host regulatory contacts. Restricting to accessible anchors makes the model small and fast and targets enhancer–promoter questions directly. The cost: no full contact map and no TAD structure in inaccessible regions, and nothing can be said about any region that peak calling failed to identify — so the method inherits the sensitivity of the ATAC peak caller as a hard boundary on its output space.

🧮 **Why the inaccessible stretches are represented by distance alone.** Stage 2 sees 401 consecutive accessible regions spanning roughly 4 Mb, with the intervening inaccessible sequence collapsed to the **distances between peaks**. This is a strong compression, and it is defensible because contact frequency between two loci depends overwhelmingly on their separation plus whatever bound anchors lie between them — and the anchors that matter are, by hypothesis, accessible and therefore included as regions. What it discards is any contribution from inaccessible sequence, which is also the reason the model cannot represent compartment-scale organisation, since compartments are a property of large stretches of chromatin rather than of peak-to-peak relationships.

## 1a. Why Stage 1 predicts TF binding rather than going straight to contacts

🧮 **The argument.** Stage 1 is a supervised intermediate: from 1 kb of DNA plus ATAC signal it predicts the binding of CTCF in **both orientations separately**, SP1 and YY1. Three things follow. First, this is the quantity that mechanistically determines looping — under loop extrusion, cohesin is stalled by CTCF bound in the correct orientation, so orientation must be represented separately or the central rule cannot be expressed. Second, it is a well-posed problem with abundant labels (ChIP-seq exists for these factors in many cell types), whereas learning the same mapping implicitly as a by-product of predicting pairwise contacts would force the much sparser contact data to supply it. Third, freezing the resulting convolutional features means Stage 2 only has to learn the relationship between occupancy patterns and interaction strength, which is why it can be as small as ~2.5 M parameters and train in about half a day on a fraction of an A100.

⚖️ **What the staging buys beyond efficiency.** It replaces C.Origami's *measured* CTCF ChIP-seq with a *predicted* one, so only ATAC is needed per cell type — one assay instead of two — and it simultaneously removes C.Origami's circularity concern, since CTCF occupancy is now inferred from sequence and accessibility rather than handed to the model alongside a target in which CTCF-anchored loops dominate. It also makes the model partly inspectable: the intermediate predictions can be checked against measured binding, which is a diagnostic no end-to-end model offers.

⚖️ **What it costs.** Stage 2 can only use the factors Stage 1 represents, so an interaction mediated by a factor outside {CTCF, SP1, YY1} is invisible by construction — and since the model is evaluated on CTCF-dominated Hi-C, that limitation would not necessarily show up in the benchmarks. Errors in Stage 1 also propagate without being corrected, because the features are frozen.

## 2. Uncertainty (key exam topic)

- **Aleatoric** (data noise): the model predicts a mean and a variance per pair, trained with **β-NLL** (a Gaussian NLL reweighted by the predicted variance raised to the power β, which avoids ignoring hard examples).
- **Epistemic** (model uncertainty): an ensemble of **K = 10** models; disagreement between members gives the epistemic variance.
- **Differential analysis:** combine both variances to compute a confidence-aware fold change between conditions; a "maximum-confidence" fold change is reported at a 90% one-sided level (z = 1.282).

## 3. Training and evaluation

- **Cell lines:** Model 1 trained on GM12878 + K562 and tested on IMR90 + HepG2; Model 2 the reverse. Held-out chromosomes in the unseen cell lines (validation 5, 12, 13, 21; test 2, 6, 19).
- **Baselines:** C.Origami (original, and retrained without CTCF ChIP-seq for fairness), Akita, EPCOT, [ChromaFold](papers/chromafold.md) (for scATAC), plus simple baselines (Distance, Median, Swap).
- **Metrics:** Spearman/Pearson correlation, distance-stratified correlation, rank tests.
- **Results:** Spearman > 0.9 on all unseen test cell lines (the only method reaching this); zero-shot macrophage activation time course (THP-1, LPS + IFN-γ) with Pearson/Spearman > 0.9 and gained/lost loops recovered at ≥4× random TPR; esophageal adenocarcinoma pseudobulk scATAC application. Training takes about half a day on a fraction of an A100.

## 4. Limitations

Predicted contacts are not necessarily functional (H3K27ac or eRNA data might be needed); only three TFs are used; generalisation to all cell types is untested; C.Origami is better on its training cell lines and slightly better on K562 enhancer–promoter pairs.

## 5. Exam-style questions

**Q1 (2 pts).** Why does UniversalEPI separate aleatoric and epistemic uncertainty, and how is each estimated?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Aleatoric uncertainty describes irreducible noise in the measured Hi-C signal, while epistemic uncertainty describes the model's lack of knowledge, which is especially large in unseen cell types or unusual loci. UniversalEPI estimates aleatoric uncertainty by predicting a variance alongside each interaction strength and training with a β-weighted Gaussian negative log-likelihood. It estimates epistemic uncertainty from the disagreement between the ten members of a deep ensemble. Combining both lets the authors call differential interactions only when the predicted change exceeds what noise and model uncertainty can explain, which turns point predictions into statistically interpretable comparisons.

**Grading keywords:** definitions of both (0.5); predicted variance with β-NLL (0.5); ensemble disagreement (0.5); enables differential testing (0.5).

</details>

**Q2 (1.5 pts).** Name one reason why restricting predictions to accessible regions is an advantage and one reason it is a limitation.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It is an advantage because most regulatory contacts such as enhancer–promoter loops involve accessible elements, so the model can be very small, fast and focused on the biologically relevant pairs rather than reconstructing every bin of a Hi-C map. It is a limitation because interactions involving inaccessible regions, as well as large-scale structures such as TADs and compartments, cannot be predicted, and errors in peak calling directly remove candidate anchors.

**Grading keywords:** efficiency / focus on regulatory pairs (0.75); misses inaccessible contacts, TADs and depends on peak calling (0.75).

</details>

**Q3.** Why does differential analysis require uncertainty rather than just two predictions?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Comparing two conditions means asking whether a predicted interaction strength has changed, and a difference between two point predictions is uninterpretable without knowing how large a difference the method could produce by chance. Two sources of variation are in play: the measured Hi-C signal is itself noisy, so even identical biology yields different numbers, and the model is uncertain, particularly in cell types or loci unlike those it was trained on, so its predictions carry error of unknown size. A fold change computed from two point estimates conflates genuine change with both of these, so a list of differential interactions obtained that way has no controlled error rate and will be dominated by the pairs where the model is least reliable, since those have the largest spurious differences. By predicting a variance alongside each interaction and by measuring ensemble disagreement, UniversalEPI can combine the two into an uncertainty for each predicted change and report a confidence-aware fold change, calling a change only when it exceeds what noise and model uncertainty together can explain; the paper reports a maximum-confidence fold change at a ninety per cent one-sided level, corresponding to a z value of about one point two eight. That converts point predictions into statistically interpretable comparisons, which is the prerequisite for using a predictive model to make claims about conditions.

**Grading keywords:** a difference of point estimates is uninterpretable without a scale for chance differences (0.75); two sources, measurement noise and model uncertainty, especially in unseen cell types (0.75); without them the differential list is dominated by the least reliable pairs and has no error control (0.5); combine variances into a confidence-aware fold change at a stated level (0.5).

</details>

**Q4.** What is β-NLL and what problem does the β exponent solve?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A Gaussian negative log-likelihood in which the model predicts both a mean and a variance lets it express how confident it is, but it has a well-known pathology: the gradient of the loss with respect to the mean is divided by the predicted variance, so the model can reduce its loss on a difficult example simply by declaring a large variance there, after which that example contributes almost nothing to the learning of the mean. The result is that hard examples are effectively ignored and the mean is fitted only where prediction is easy, which is the opposite of what is wanted. The β-weighted variant multiplies each example's loss by the predicted variance raised to the power β, which partially cancels that division and restores the influence of high-variance examples on the mean, with β interpolating between the ordinary Gaussian likelihood and plain mean squared error. In this setting it matters because Hi-C noise varies strongly with genomic distance and coverage, so the model genuinely needs to predict heteroscedastic variance for the downstream differential testing, but it must do so without abandoning the difficult long-range pairs that are of most interest.

**Grading keywords:** Gaussian NLL with predicted variance divides the mean's gradient by that variance (0.75); the model can inflate variance on hard examples and stop learning them (0.75); beta reweighting by variance to the power beta restores their influence, interpolating toward MSE (0.5); needed here because Hi-C noise is heteroscedastic in distance and coverage (0.5).

</details>

**Q5.** Why is a deep ensemble used for epistemic uncertainty, and what does it miss?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Epistemic uncertainty is the model's own lack of knowledge, which cannot be read off a single fitted model because that model will produce a confident number wherever it has learned a pattern, whether or not the pattern is supported. Training several models independently, here ten, from different random initialisations and data orderings yields several functions that fit the training data comparably well but extrapolate differently, so their disagreement at a given input is a usable estimate of how underdetermined the prediction is there; agreement indicates that the data constrain the answer, disagreement that they do not, and the estimate becomes large in exactly the regimes of interest, namely unseen cell types and unusual loci. What it misses is anything shared by every member. All members use the same architecture, the same inputs, the same preprocessing and the same training data, so a systematic error arising from any of those is invisible: if the accessibility peak calling is wrong, if the chosen transcription factors are insufficient, or if the training cell lines are unrepresentative, every member is wrong in the same way and the ensemble is confidently wrong. Ensemble variance is therefore a lower bound on epistemic uncertainty and should not be reported as if it covered model misspecification.

**Grading keywords:** a single model is confident wherever it has fitted a pattern, supported or not (0.5); independent members fit comparably but extrapolate differently, so disagreement estimates underdetermination, growing in unseen regimes (0.75); misses anything common to all members, naming architecture, inputs, preprocessing and training data (0.75); hence a lower bound that excludes misspecification (0.5).

</details>

**Q6.** Why predict transcription-factor binding in stage 1 rather than going straight to interactions?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Stage one gives the model an explicit, supervised intermediate representation of the quantity that mechanistically determines looping, namely which factors occupy each accessible region, with CTCF represented separately in each orientation because orientation is what determines whether an extruding cohesin complex is stalled. Learning that mapping from one-kilobase windows of sequence plus accessibility is a well-posed problem with abundant labels, whereas learning it implicitly as a by-product of predicting pairwise contacts would require the much sparser contact data to supply the same information. Freezing the resulting convolutional features and passing them to stage two therefore reduces what the transformer has to learn to the relationship between occupancy patterns and interaction strength, which is why the second stage can be small, around two and a half million parameters, and trainable in about half a day on a fraction of a GPU. The staging also substitutes a predicted CTCF signal for the measured CTCF ChIP-seq that C.Origami requires, so the method needs only accessibility per cell type, and it makes the model partly interpretable, since the intermediate predictions can be inspected and checked against measured binding. The cost is that stage two can only use the factors stage one represents, so interactions mediated by factors outside that small set, here CTCF, SP1 and YY1, are not accessible to the model.

**Grading keywords:** explicit supervised intermediate of the mechanistically relevant quantity, with CTCF orientation separated for extrusion (0.75); abundant labels make it well posed, unlike learning it implicitly from sparse contacts (0.5); frozen features let stage two be tiny and cheap (0.5); replaces measured CTCF ChIP-seq, leaving only accessibility needed, and is inspectable (0.5); cost, limited to the represented factors (0.25).

</details>

**Q7.** How was cell-type generalisation evaluated, and why is that design strong?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Two models were trained with the cell lines swapped, one on GM12878 and K562 and tested on IMR90 and HepG2 and the other the reverse, and within those unseen test cell lines whole chromosomes were held out, with specified chromosomes used for validation and others for testing. The design is strong for three reasons. First it holds out whole cell types rather than only genomic regions, which is the only way to test the claim that matters, since a model that had seen a cell type could reproduce its map from memory; running it in both directions guards against the result being an accident of which cell types happened to be in training. Second it additionally holds out chromosomes within those cell types, so neither the cell type nor the sequence was seen and the two forms of leakage are excluded together. Third the comparison included baselines of the right kind, namely C.Origami both in its original form and retrained without CTCF ChIP-seq so that the input advantage was removed, and trivial baselines such as distance, median and swap, which establish the floor that any method must clear given that contact frequency is dominated by genomic separation. The reported Spearman correlations above zero point nine on all unseen test cell lines, and the zero-shot macrophage activation time course, are then meaningful because the floor and the leakage have both been controlled.

**Grading keywords:** swapped training and test cell lines, run in both directions (0.75); whole cell types held out, which is the claim at issue, plus held-out chromosomes within them (0.75); baselines retrained without CTCF for input fairness, plus trivial distance and median baselines as the floor (0.75); hence the >0.9 Spearman and zero-shot results are interpretable (0.25).

</details>

**Q8.** What does it mean that predicted contacts are not necessarily functional?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The model predicts interaction strength, meaning how often two accessible regions are in proximity, and proximity is a necessary but not a sufficient condition for one region to regulate the other. A contact between an accessible region and a promoter may exist because both are anchored by CTCF without the first being an enhancer at all; and even a genuine enhancer in contact with a promoter has an effect only if it is active in that cell type and the promoter is responsive to it. Reading a predicted contact as an enhancer-promoter regulatory relationship therefore overstates what has been shown, and the paper notes that establishing function would need additional evidence such as H3K27ac marking active enhancers or enhancer RNA. A further caution is that the differential analysis is differential in contact, so a loop reported as gained upon macrophage activation is a structural change whose regulatory consequence is a separate question, to be addressed by measuring expression of the implicated genes. The appropriate use is therefore to generate a ranked set of candidate regulatory relationships and to confirm the important ones by perturbation, specifically CRISPR interference of the element with an expression read-out.

**Grading keywords:** the model predicts proximity, which is necessary but not sufficient for regulation (0.75); contacts can be CTCF-anchored without an enhancer, and an enhancer acts only if active with a responsive promoter (0.75); differential contact is not differential expression, which must be measured separately (0.5); use as ranked candidates confirmed by CRISPRi with expression read-out (0.25).

</details>

**Q9.** Compare UniversalEPI's design choices with C.Origami's as a set of trade-offs.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** They differ on three axes. On inputs, C.Origami requires DNA together with both CTCF ChIP-seq and ATAC-seq for each cell type, whereas UniversalEPI requires DNA and accessibility only, predicting the factor occupancy itself in its first stage, so it is applicable wherever an ATAC experiment exists and avoids the circularity that comes from supplying CTCF as an input when CTCF-anchored loops dominate the target. On output scope, C.Origami reconstructs a full contact map over a two-megabase window, which includes domain structure and regions of all kinds, whereas UniversalEPI predicts interaction strengths only between accessible regions up to two megabases apart, which concentrates capacity on the pairs that can plausibly be regulatory and makes the model very small and fast, at the cost of providing no full map, no domain or compartment structure, and no statement about any region that peak calling failed to identify. On statistical output, UniversalEPI predicts a variance and uses a ten-member ensemble, which supports confidence-aware differential testing between conditions, something C.Origami's point predictions do not support. The resulting positions are complementary rather than ordered: C.Origami is preferable when the architecture itself is the question or when CTCF data exist and its training cell lines are relevant, on which the paper notes it performs better, while UniversalEPI is preferable for cell types with accessibility data only and for comparisons between conditions where an error-controlled differential call is required.

**Grading keywords:** inputs, CTCF plus ATAC versus accessibility only with predicted occupancy, and the circularity point (0.75); output scope, full map versus accessible pairs, with the efficiency gain and the loss of domains and non-peak regions (0.75); statistical output, predicted variance and ensemble enabling differential calls (0.5); complementary rather than ordered, with when each is preferable (0.5).

</details>

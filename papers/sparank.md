# SpaRank: Transferable Spatial-Omics Deconvolution

**Paper:** Yan, X., Zheng, R., Chen, J., Li, M. & Lan, W. "Transferable spatial omics deconvolution with SpaRank." *bioRxiv* 2026.05.09.723936 (2026). [doi:10.64898/2026.05.09.723936](https://doi.org/10.64898/2026.05.09.723936) — **preprint, not peer reviewed**; check the current version before quoting numbers.
**Lecture link:** L6/L11 (deconvolution, spatial omics). Compare [DOT](papers/dot.md) (optimal transport), [OmicsTweezer](papers/omicstweezer.md) (OT domain adaptation), [CIBERSORTx](papers/cibersortx.md) and [BayesPrism](papers/bayesprism.md) (bulk, reference-based), [Statescope](papers/statescope.md) (Bayesian, DNA-informed), and the [deconvolution benchmark](papers/deconvolution-benchmark.md). The rank encoding comes from [Geneformer](papers/geneformer.md).
**Keywords:** spatial deconvolution, transferable, pretrained model, rank-based encoding, token sequence, transformer encoder, context embedding, contrastive learning, masked reconstruction, gated fusion, multimodal deconvolution, CITE-seq, ADT, Visium, Xenium, MERFISH, CytAssist, Array-seq, PCC, Jensen-Shannon divergence, ARI, cell2location, RCTD, DestVI, Tangram, SPOTlight, Stereoscope, CARD, SPACEL

**See also:** [cell2location](papers/cell2location.md) — the main baseline, covered in full.


> **TL;DR.** Spatial deconvolution methods are normally **fitted per dataset**: give them a reference and a section, and they solve an inverse problem from scratch. SpaRank instead **pretrains once on a multi-context atlas and is then applied to new sections with no retraining**. It gets away with this by representing a spot not as a continuous expression vector but as a **ranked token sequence** — the top ~500 reference marker features ordered by expression — on the argument that *rank order is more stable across platforms and batches than absolute expression*. A transformer encodes the sequence, a learned **context embedding** says which tissue/disease setting it came from, and for multi-omic sections a **gated fusion** mixes a per-modality encoder output with learned per-dimension weights.

> **🧭 EXAM USE.** Three examinable ideas: (1) **why rank encoding buys transferability** and what it costs; (2) the **three-part training objective** (proportion cross-entropy + contrastive + masked reconstruction) and what each is for; (3) **gated fusion** as a way to down-weight an uninformative modality — contrast this with WNN's per-cell weights and GLUE's adversary. The honest headline is that SpaRank does *not* win every benchmark.

---

## 0. The paper section by section

| Paper section | What it does | Covered in |
|---|---|---|
| **Abstract / Introduction** | Deconvolution is central to resolving cellular composition from multi-cellular spatial measurements; existing methods are fitted per dataset, so each new section pays the full inference cost and inherits that dataset's noise; and almost all assume a distributional model of expression, which blocks extension to non-RNA modalities | §1 |
| **Results 1 — the framework** | Rank-based tokenisation, transformer encoder, context embedding, three heads, three losses; pretraining on simulated pseudo-spots from a multi-context single-cell atlas | §2–§4 |
| **Results 2 — simulated benchmarks** | Mouse isocortex (MERFISH sections against an Allen scRNA-seq reference) and human thymus CITE-seq batches; PCC and JSD at spot and cell-type level | §5 |
| **Results 3 — real multi-platform transfer** | A multi-organ lymphoid atlas applied to tonsil, lymph node and spleen across **Visium, CytAssist and Array-seq**; an integrated breast atlas applied to **Xenium and Visium** normal and tumour sections; ARI against manual anatomical annotation | §5 |
| **Results 4 — multimodal deconvolution** | Simulated spatial multi-omics benchmarks plus a real multi-modal tonsil section; per-modality encoders with gated fusion | §4, §5 |
| **Results 5 — efficiency** | Runtime and memory against per-dataset methods, the practical argument for pretraining | §5 |
| **Discussion** | Broader pretraining atlases and explicit spatial priors as future work, since spot predictions are currently independent | §6–§7 |

**How the Results work as an argument.** (1) On clean simulations SpaRank is competitive but **Tangram is best on unperturbed simulated data** — which the authors report rather than hide; (2) the advantage appears under **platform and batch shift**, which is the regime the rank encoding was designed for and the one that matters in practice; (3) multimodal benchmarks establish that the distribution-free formulation genuinely extends beyond RNA; (4) runtime shows the practical payoff of amortising inference into pretraining. The claim is therefore **not** "best deconvolution method" but "deconvolution that transfers", and an exam answer should state it that way.

---

## 1. The problem (Introduction)

Spatial transcriptomics measures where things are, but a Visium or Array-seq spot contains several cells, so the composition of each spot must be inferred from a single-cell reference. Existing methods — cell2location, RCTD, DestVI, SPOTlight, Stereoscope, CARD, SPACEL, Tangram — all **fit a model to the section in front of them**. Two costs follow.

**Cost 1 — inference is paid again for every section.** Each new slide requires a full fit, which is slow and makes large cohorts expensive.

**Cost 2, the deeper one — distributional assumptions.** Nearly all of these methods assume a parametric model of expression: negative binomial or Poisson counts, log-normal profiles, or a linear mixture in linear space. That assumption is what lets them write a likelihood, but it ties them to RNA counts. A spatial platform that also measures **protein** (ADT), or any modality whose values are not counts, does not fit the model, so extending to spatial multi-omics means designing a new likelihood per modality.

🧮 **SpaRank's two moves follow directly.** Amortise the inference by **pretraining** (solves cost 1), and remove the distributional assumption by encoding **ranks instead of values** (solves cost 2, since a rank order is defined for any measurement that can be ordered, whatever its distribution).

---

## 2. Inputs → outputs

| | Content |
|---|---|
| **Pretraining data** | **Pseudo-spots** simulated by sampling cells from a single-cell reference *within one biological context* (a tissue, organ or disease state); the sampled cell-type proportions are the labels |
| **Input per spot** | The reference marker features **ranked by expression**, with the top $K_g \approx 500$ taken as a **token sequence**; plus a categorical **context label** |
| **Encoder** | A **transformer encoder** → spot embedding, concatenated with a learned **context embedding** |
| **Heads** | (a) prediction head (MLP) → cell-type proportions; (b) projection head → contrastive learning; (c) reconstruction head → masked-token prediction |
| **Output** | Cell-type **proportions** per spatial spot |
| **Multi-omic mode** | One vocabulary and one transformer encoder **per modality**, combined by **gated fusion** |

⚖️ **Why simulate pseudo-spots at all?** The same reason every deep deconvolution method does (see [OmicsTweezer](papers/omicstweezer.md)): there is no large set of real spots with known composition, because that would require an orthogonal measurement on the same tissue, but the forward process — a spot is a mixture of cells — is known exactly, so an unlimited supply of exactly labelled examples can be generated. The weakness is the same too: the labels are perfect while the inputs are systematically unlike real spots, and the proportions are proportions of **cells that survived dissociation**, which under-represents fragile types.

---

## 3. Results 1a — the rank encoding, which is the whole idea

Instead of feeding the spot's expression vector, SpaRank ranks the reference marker features by expression within that spot and takes the top ~500 as an ordered sequence of **feature identities**. This is the encoding [Geneformer](papers/geneformer.md) uses for cells, applied to spots.

🧮 **Why rank order transfers and absolute expression does not.** An absolute expression value depends on sequencing depth, capture efficiency, probe panel chemistry, spot size and platform, so the same biological spot yields different numbers on Visium, CytAssist, Xenium and Array-seq. A **rank** is invariant to any monotone rescaling: doubling the depth, or applying a platform-specific multiplicative efficiency, leaves the order of the features unchanged. A model trained on ranks is therefore insulated by construction from exactly the variation that forces per-dataset refitting, which is why the claim of transferability is not merely empirical but has a mechanism behind it.

⚖️ **What the encoding costs.**

| Cost | Consequence |
|---|---|
| **Magnitude is discarded** | Two spots with the same marker ordering but tenfold different expression are identical to the model, so the model cannot use effect size and cannot distinguish a weakly from a strongly expressing region |
| **Truncation at $K_g$** | Only the top ~500 features are seen; a cell type whose markers fall below the cut-off in a mixed spot is invisible, which disproportionately affects **rare types** diluted among abundant ones |
| **Ties and zeros** | In a sparse spot many features are zero and their relative order is arbitrary, so the tail of the sequence carries noise rather than signal |
| **Monotone-invariance is not platform-invariance** | Platforms differ in *which* genes they detect well, not only by a scale factor; probe-panel differences change the order itself, which ranks do not protect against |

This is the same trade-off triangle as in the foundation models: Geneformer's ranks (full invariance, no magnitude), scGPT's bins (coarse magnitude, partial invariance), scFoundation's continuous values (full magnitude, invariance must be learned).

---

## 4. Results 1b — architecture and the three losses

**Encoder.** A transformer over the ~500 tokens. Attention is appropriate here because a spot's composition depends on *which combinations* of markers co-occur, not on each marker independently: the presence of a T-cell marker means something different alongside a B-cell marker than alongside a tumour marker, and attention computes interaction weights from the content rather than fixing them in the architecture.

**Context embedding.** A learned vector per biological context (tissue, organ, disease state), concatenated with the spot embedding. This is the mechanism that lets **one** model cover a multi-context atlas: the same marker ordering can imply different compositions in tonsil and in spleen, and the context token tells the model which mapping to apply. It is the direct analogue of AlphaGenome's organism ID and scVI's batch covariate — a conditioning input that lets a shared trunk serve several regimes.

⚖️ **Its limitation is also structural:** a context that was not in pretraining has no embedding, so the model transfers to new *sections* of a represented context, not to a new context. Transferability here means "no retraining within the atlas's coverage", not "works anywhere".

**Three training objectives, applied to three random maskings of each sequence:**

| Loss | Mechanism | What it is for |
|---|---|---|
| **Cross-entropy on proportions** | Prediction head against the known pseudo-spot proportions | The actual task |
| **Contrastive loss** | Two dropout views of the same sequence are pulled together, different spots pushed apart, via the projection head | Makes the embedding invariant to which particular tokens were dropped, i.e. robust to incomplete detection — the thing that differs most between platforms |
| **Masked reconstruction** | Reconstruction head predicts masked tokens | Forces the embedding to encode the marker structure of the spot rather than only what the proportion head needs, which is what makes the representation reusable |

🧮 **Why all three, rather than just the supervised loss.** The supervised loss alone would produce a representation specialised to the simulated proportion distribution, which is precisely what fails to transfer. The contrastive term buys invariance to token dropout — a model that gives the same answer whether or not a given marker was detected is a model that tolerates platform differences in detection. The reconstruction term buys generality, keeping information in the embedding that the proportion head does not currently use but that a shifted distribution might require. The arrangement is the same logic as scGPT's auxiliary objectives, but aimed at transfer rather than at batch removal.

**Gated fusion (multimodal).** Each modality has its own vocabulary and encoder; a gate computes **per-dimension weights that sum to one across modalities**, so the fused embedding can down-weight a noisy or uninformative modality dimension by dimension.

⚖️ **Compare three ways of weighting modalities:**

| Method | Weighting | Granularity |
|---|---|---|
| **Concatenation** | None (implicit, by dimensionality) | — |
| [**Seurat WNN**](papers/seurat-wnn.md) | Per-cell weights from relative cross- vs within-modality predictive accuracy | One weight per cell per modality |
| **SpaRank gated fusion** | Learned gate from the data | Per embedding dimension, per spot |
| [**GLUE**](papers/glue.md) | Adversarial; no explicit weight | Distribution-level |

Gated fusion is the most flexible and the least interpretable: there is no quantity you can plot and read as "protein mattered more here", unlike WNN's weights. The paper's own tonsil result shows why the mechanism is needed — **protein measurements lacked spatial specificity**, degrading an ADT-only model, which is exactly the case a gate should learn to suppress.

---

## 5. Results 2–5 — evaluation

| | |
|---|---|
| **Simulated** | Mouse isocortex (MERFISH sections, Allen scRNA-seq reference); human thymus CITE-seq batches |
| **Real, multi-platform** | Multi-organ **lymphoid atlas** → tonsil, lymph node, spleen across **Visium, CytAssist, Array-seq**; integrated **breast atlas** → **Xenium** and **Visium**, normal and tumour |
| **Real, multimodal** | Tonsil CITE-seq atlas |
| **Baselines** | cell2location, CARD, DestVI, RCTD, SPOTlight, Stereoscope, SPACEL, Tangram (the set varies by experiment) |
| **Metrics** | **PCC** and **Jensen–Shannon divergence**, at spot *and* cell-type level; **ARI** against manual anatomical annotation; cross-replicate PCC of predicted proportions; runtime and memory |

⚖️ **Why these metrics and not accuracy.** The output is a composition, so PCC at the cell-type level asks whether a type's abundance tracks across spots, JSD compares the whole predicted distribution against the truth for each spot (symmetric and bounded, hence comparable across spots), and ARI tests whether the compositions recover known anatomy — an *external* criterion not derived from the deconvolution. Cross-replicate PCC is the most interesting: it measures **reproducibility between replicate sections**, which needs no ground truth at all and is exactly the property a transferable method claims.

**Reported weaknesses — these are worth memorising, because quoting them is what distinguishes a good answer:**
- **Tangram performed best on unperturbed simulated data**; SpaRank's advantage is in the shifted regimes.
- SpaRank did **not lead on every metric** in the Xenium breast benchmark — DestVI and RCTD scored higher on some.
- Methods disagreed on **luminal versus cancer epithelial** subtypes, attributed to shared markers (*ESR1*, *GATA3*) — the collinearity problem that afflicts all deconvolution (see [deconvolution benchmark](papers/deconvolution-benchmark.md)).
- SpaRank **over-predicted T cells** in some cancer-epithelial regions.
- The cell2location runtime comparison is **not like-for-like** (evaluated on a subsampled spleen set).

---

## 6. Discussion and future work

The authors identify two gaps: broader pretraining atlases, so that more contexts are covered, and **explicit spatial priors**, because the current model predicts each spot **independently** and therefore cannot exploit the spatial coherence of tissue.

⚖️ **The spatial-prior question cuts both ways,** and this is a good discussion point: [DOT](papers/dot.md) includes a smoothness term and gains denoising from it, but at the cost of blurring sharp boundaries and manufacturing coherence in intermixed tissue such as immune infiltrate. Independent spot predictions are noisier but **unbiased with respect to spatial structure**, and they make cross-replicate PCC and ARI against anatomy honest tests rather than partly circular ones. Adding a spatial prior would improve the reported metrics and simultaneously make them less interpretable.

---

## 7. Limitations

- **Preprint**, not peer reviewed; numbers and baselines may change between versions.
- Rank encoding discards magnitude and truncates at $K_g$, biasing against rare types and weakly expressed markers.
- Ranks are invariant to monotone rescaling but **not** to differences in *which* features a platform detects, which is a large part of real cross-platform variation.
- Transfer is **within the pretraining atlas's contexts**; a new tissue or disease state has no context embedding.
- Pseudo-spots inherit the reference's dissociation bias, so the "exact" training labels describe the dissociation-surviving population.
- Still requires the reference to contain every relevant cell type; a missing type is absorbed by similar ones through the sum-to-one constraint (universal to deconvolution).
- Outputs are **RNA-share-like** quantities, so the RNA-fraction-versus-cell-fraction caveat applies unless mRNA content is corrected.
- Gated fusion is not interpretable as a per-modality importance read-out.
- Spot-independent predictions are noisy.

---

## 8. Exam-style questions

**Q1.** What two problems with existing spatial deconvolution methods does SpaRank target, and what is its answer to each?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The first problem is that existing methods are fitted to each section individually, so the full cost of solving the inverse problem is paid again for every new slide, which is slow and makes large cohorts expensive; SpaRank's answer is to amortise that inference by pretraining a model once on a multi-context atlas of simulated pseudo-spots and then applying it to new sections with no retraining. The second and deeper problem is that nearly all existing methods assume a parametric distribution for expression, such as a negative binomial or log-normal model or a linear mixture in linear space, which is what allows them to write a likelihood but which ties them to RNA counts and means that extending to a platform measuring protein or another non-count modality requires designing a new likelihood; SpaRank's answer is to encode the ranks of features rather than their values, since a rank order is defined for any measurement that can be ordered regardless of its distribution, which makes the method distribution-free and therefore extensible to spatial multi-omics.

**Grading keywords:** per-dataset fitting pays inference repeatedly, answered by pretraining and amortisation (0.75); distributional assumptions tie methods to RNA counts and block other modalities (0.75); rank encoding is distribution-free, hence multimodal extension (0.5).

</details>

**Q2.** Explain precisely why a rank encoding transfers across platforms, and what it fails to protect against.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** An absolute expression value depends on sequencing depth, capture efficiency, probe chemistry, spot size and platform, so the same biological spot produces different numbers on Visium, CytAssist, Xenium and Array-seq, and a model trained on values must either see all of that variation or be refitted. A rank is invariant to any monotone transformation of the values, so doubling the depth or applying a platform-specific multiplicative efficiency leaves the ordering of features unchanged, which means the representation is insulated by construction from precisely the variation that forces per-dataset refitting; the transferability claim therefore has a mechanism behind it rather than resting on empirical observation alone. What it does not protect against is that platforms differ in *which* features they detect well, not merely by a common scale factor: a probe panel that captures one gene efficiently and another poorly changes the ordering itself, and no rank transformation can undo that. Sparse spots compound the problem, since many features are zero and their relative order is arbitrary, so the tail of the token sequence carries noise rather than signal.

**Grading keywords:** values depend on depth, efficiency, chemistry and platform (0.5); ranks are invariant to monotone rescaling, so the mechanism is structural not empirical (0.75); does not protect against differences in which features are detected, since that changes the order (0.75); ties and zeros in sparse spots make the tail noisy (0.25).

</details>

**Q3.** What does the rank encoding discard, and who is harmed by it?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It discards magnitude entirely, so two spots with the same marker ordering but tenfold different expression are identical to the model, which means effect size cannot be used and a weakly expressing region cannot be distinguished from a strongly expressing one with the same composition ordering. It also truncates at the top five hundred features, so any cell type whose markers fall below that cut-off within a mixed spot is simply not represented in the input. The population harmed by both is the same: **rare cell types**, whose markers are diluted among the abundant types sharing the spot and therefore tend to fall low in the ranking or outside the truncation altogether, and genes expressed at low absolute levels, which are disproportionately the specific markers of small populations. This is the same resolution-versus-invariance trade-off that distinguishes Geneformer's ranks, scGPT's within-cell bins and scFoundation's continuous value embeddings, and it is the reason rank-based models must be evaluated with per-cell-type metrics rather than a pooled score that abundant types would dominate.

**Grading keywords:** magnitude discarded, so effect size and expression level are unusable (0.75); truncation at K_g excludes low-ranked markers (0.5); rare types and low-expression markers are harmed, because dilution pushes them down the ranking (0.75); the Geneformer/scGPT/scFoundation trade-off and the need for per-cell-type metrics (0.5).

</details>

**Q4.** Name SpaRank's three training losses and say what each contributes.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The first is a cross-entropy loss on the predicted cell-type proportions against the known proportions of the simulated pseudo-spot, which is the supervised objective for the actual task. The second is a contrastive loss computed through a projection head, in which two dropout views of the same token sequence are pulled together and different spots pushed apart; its contribution is invariance to which particular tokens were dropped, which matters because incomplete and variable detection of features is the thing that differs most between platforms, so a model giving the same answer whether or not a given marker was captured is a model that tolerates platform differences. The third is a masked reconstruction loss, in which a reconstruction head predicts masked tokens; its contribution is generality, since it forces the embedding to encode the marker structure of the spot rather than only the information the proportion head currently needs, keeping information available that a shifted distribution might require. Together they address the central risk of a pretrained deconvolver, namely that the supervised loss alone would specialise the representation to the simulated proportion distribution, which is exactly what fails to transfer.

**Grading keywords:** proportion cross-entropy as the supervised task (0.5); contrastive over dropout views giving invariance to variable feature detection, the main platform difference (0.75); masked reconstruction forcing a general representation beyond what the head needs (0.75); the supervised loss alone would specialise and fail to transfer (0.25).

</details>

**Q5.** What is the context embedding for, and what is its structural limitation?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The context embedding is a learned vector for each biological context, meaning a tissue, organ or disease state, which is concatenated with the spot embedding before the proportion head. It exists because the same marker ordering can imply different compositions in different settings — a given ranking means one thing in tonsil and another in spleen — so a single shared trunk needs to be told which mapping to apply; it is the direct analogue of AlphaGenome's organism identifier or scVI's batch covariate, a conditioning input that lets one model serve several regimes instead of requiring one model per regime. Its structural limitation is that a context absent from pretraining has no embedding and therefore cannot be conditioned on, so the transferability being claimed is to new *sections* of contexts the atlas already represents rather than to genuinely new tissues or disease states. An exam answer should state the claim in those terms, since "transferable" could otherwise be read as a much stronger assertion than the architecture supports, and should add that expanding coverage, which the authors list as future work, is the only route to widening it.

**Grading keywords:** learned per-context vector concatenated with the spot embedding (0.5); needed because the same ranking implies different compositions by context, analogous to an organism ID or batch covariate (0.75); a new context has no embedding, so transfer is within the atlas's coverage (0.75); state the claim precisely; broader atlases as the remedy (0.25).

</details>

**Q6.** Compare gated fusion with WNN's modality weights and GLUE's adversary.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** All three combine information across modalities but they differ in what is weighted and whether the weight is interpretable. SpaRank's gated fusion learns, for each embedding dimension and each spot, a set of weights summing to one across modalities, so an uninformative modality can be suppressed dimension by dimension; it is the most flexible of the three and the least interpretable, since there is no quantity one can plot and read as "protein mattered more here". Seurat's weighted nearest neighbour computes one weight per cell per modality from the ratio of cross-modality to within-modality predictive accuracy, which is coarser but is a derived statistic with a meaning, so the weights can be mapped across the dataset and interpreted biologically, as the paper does when showing that protein weight is high in T-cell territory. GLUE does not compute a weight at all: it uses an adversarial discriminator to remove modality information from the embedding, which operates at the level of distributions rather than of individual cells or dimensions. The practical relevance here is the paper's own tonsil result, in which the protein measurements lacked spatial specificity and degraded an ADT-only model, which is exactly the situation a gate should learn to suppress and which a method without any weighting would be damaged by.

**Grading keywords:** gated fusion, per-dimension per-spot learned weights summing to one, flexible but uninterpretable (0.75); WNN, per-cell weights from a predictive-accuracy ratio, coarser but interpretable and plottable (0.75); GLUE, adversarial removal at distribution level, no weight (0.5); the tonsil ADT result as the case the gate exists for (0.25).

</details>

**Q7.** Tangram beat SpaRank on unperturbed simulated data. How should that be read?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It should be read as consistent with, rather than contrary to, the paper's claim, provided the claim is stated correctly. Unperturbed simulated data is the regime in which the reference and the spots match in platform, protocol and composition, so there is no distribution shift for a rank encoding to protect against and no advantage to amortised pretraining; what remains is the raw quality of the inverse-problem solution, and a method fitted directly to that dataset should be expected to do at least as well as one that must generalise. SpaRank's claim is not that it is the most accurate deconvolution method but that it transfers, so the evidence for it lives in the shifted regimes, namely the multi-platform real sections across Visium, CytAssist, Array-seq and Xenium and the cross-replicate reproducibility. Reporting the loss is also methodologically creditable and is the kind of detail an answer should use, alongside the other acknowledged weaknesses: not leading on every Xenium breast metric, the luminal versus cancer-epithelial confusion from shared ESR1 and GATA3 markers, the over-prediction of T cells in cancer-epithelial regions, and the cell2location runtime comparison that was not like-for-like.

**Grading keywords:** unperturbed simulation has no shift, so the rank encoding and pretraining buy nothing there (0.75); a directly fitted method should win when there is nothing to generalise over (0.5); the claim is transfer, so evidence lives in shifted regimes and cross-replicate reproducibility (0.75); credit for reporting it, with the other acknowledged weaknesses (0.5).

</details>

**Q8.** Should SpaRank add a spatial smoothness prior? Argue both sides.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** In favour: the model currently predicts each spot independently, so it ignores the fact that tissue is spatially organised and that neighbouring spots of the same region should have similar compositions, which means the predictions are noisier than they need to be and can be fragmented in a way that is biologically implausible; DOT's smoothness term, which penalises differences in composition between neighbouring spots with similar expression, demonstrably denoises and is a large part of why such methods perform well on layered tissue. Against: the assumption of positive spatial autocorrelation fails exactly where the interesting biology is, namely at sharp boundaries such as a tumour margin, where smoothing blurs the edge one is trying to locate, and in intermixed tissue such as immune infiltrate, where neighbouring spots genuinely differ and the term manufactures coherence that is not present. There is also an evaluation argument specific to this paper: two of its most informative metrics, cross-replicate correlation of predicted proportions and ARI against manual anatomical annotation, both reward spatial coherence, so a method tuned for coherence would score better on them partly by construction, and the current independence of the spot predictions is what keeps those tests honest. The reasonable resolution is to make smoothness optional with a reported and swept weight, and to report results stratified by distance to annotated boundaries so that any edge blurring is visible rather than averaged away.

**Grading keywords:** for: tissue is organised, independent spots are noisy and fragmented, DOT's term demonstrably denoises (0.75); against: fails at sharp boundaries and in intermixed tissue, manufacturing coherence (0.75); the evaluation argument, since ARI and cross-replicate PCC reward coherence, so independence keeps them honest (0.75); resolution, optional and swept weight with boundary-stratified reporting (0.5).

</details>

**Q9.** Design the evaluation that would establish SpaRank really transfers.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The claim is that one pretrained model applies to new sections without retraining, so the design must hold out whatever the claim says is not needed and vary what it says is tolerated. I would pretrain once and then evaluate, with the weights frozen, on sections held out at the level of the **donor, the centre and the platform**, not merely of the section, reporting performance as a function of how far each test section is from the pretraining atlas, so that the degradation curve rather than a single number is the result. Ground truth must be independent of the deconvolution: for a subset of sections I would use a high-resolution imaging platform such as Xenium or MERFISH on the same or an adjacent section, segment cells and aggregate them into synthetic spots of known composition, which gives a per-spot truth at a known spot size, and I would add immunostaining for a marker panel as an orthogonal non-sequencing check. Scoring would be per spot on the whole composition with Jensen–Shannon divergence and per cell type with correlation across spots, reported separately for rare and for abundant types and separately for the closely related subtypes where all methods disagree, since the pooled number is carried by abundant well-separated types. The decisive comparisons are against a per-dataset method **refitted on each test section**, which is the alternative a user actually has, and against SpaRank itself fine-tuned on the test section, which measures how much the no-retraining constraint costs; a transfer claim is established only if frozen SpaRank is close to both. I would additionally run the ablations the mechanism implies — removing the contrastive loss, removing the masked-reconstruction loss, replacing ranks with values, and varying $K_g$ — because the paper's explanation of *why* it transfers should be tested, not only its performance, and I would report variability across pretraining seeds throughout.

**Grading keywords:** freeze the model and hold out donor, centre and platform, reporting a degradation curve against distance from the atlas (0.75); independent ground truth from high-resolution imaging aggregated into synthetic spots, plus staining (0.75); per-spot JSD and per-cell-type correlation stratified by abundance and by related subtypes (0.5); compare against a per-dataset method refitted per section and against fine-tuned SpaRank, to price the no-retraining constraint (0.75); mechanism ablations on the losses, the encoding and K_g, with seed variability (0.5).

</details>

# DOT: Multi-Objective Optimal Transport Between Single-Cell and Spatial Omics

**Paper:** Rahimi, A., Vale-Silva, L. A., Fälth Savitski, M., Tanevski, J. & Saez-Rodriguez, J. "DOT: a flexible multi-objective optimization framework for transferring features across single-cell and spatial omics." *Nature Communications* 15, 4994 (2024). [doi:10.1038/s41467-024-48868-z](https://doi.org/10.1038/s41467-024-48868-z)
**Lecture link:** L6/L11 (deconvolution, spatial integration). Compare [OmicsTweezer](papers/omicstweezer.md) (OT for domain adaptation), [SpatialGlue](papers/spatialglue.md), [GLUE](papers/glue.md).
**Keywords:** optimal transport, spatial deconvolution, label transfer, gene imputation, Visium, MERFISH, osmFISH, Frank-Wolfe, multi-objective optimisation, spatial smoothness, Jensen-Shannon divergence, Brier score, prior abundances, high versus low resolution, Tangram, RCTD, cell2location, TACCO, matched versus unmatched reference

**See also:** [cell2location](papers/cell2location.md) — the reference Bayesian spatial deconvolution method and a baseline here.


> **🧭 EXAM USE.** DOT's examinable idea is the **weighted sum of five objectives**: know each term, what it buys, and the spatial-smoothness trade-off (sharp boundaries get blurred). The matched-versus-unmatched-reference numbers are the memorable result.

---

## 1. The task

Spatial transcriptomics measures where things are but measures few genes (imaging-based) or mixes several cells per spot (sequencing-based). Single-cell RNA-seq measures the whole transcriptome at single-cell resolution but loses position. The task is to **transfer features from the single-cell reference onto the spatial data**:

| Transfer | Meaning |
|---|---|
| **Cell types** → spots | Deconvolution (low resolution) or annotation (high resolution) |
| **Unmeasured genes** → spots | Imputation of transcriptome-wide expression onto the tissue |

| Resolution regime | Example | What DOT assumes |
|---|---|---|
| **High** — ≈1 cell per spot | MERFISH, osmFISH, ISS | $n_i = 1$ cell per spot |
| **Low** — several cells per spot | Visium, ST | An upper bound on cells per spot; spot size is estimated |

## 2. The objective — five terms

DOT minimises a **weighted sum**:

| Term | Meaning | What it buys |
|---|---|---|
| $d_i$ | Cosine-based mismatch between each spot's observed expression and the expression of the cells assigned to it, with a sparsity parameter $\theta$ pushing assignments toward near-binary | The basic data-fitting term: the assigned cells must explain what was measured |
| $d_c$ | Mismatch of cell-**population centroids** between the reference and their mapped spatial counterparts | Prevents a population from being mapped onto spots whose expression does not resemble it, i.e. keeps the global structure of the reference |
| $d_g$ | Per-**gene** mismatch of spatial expression maps | Makes each gene's reconstructed spatial pattern match the measured one, which the spot-wise term alone does not guarantee |
| $d_S$ | **Spatial smoothness**: neighbouring spots with similar expression should receive similar compositions (Jensen–Shannon divergence between their composition distributions) | Denoising by exploiting tissue coherence |
| $d_A$ | Deviation from **prior abundances** of cell populations, if known | Stops a rare type being assigned everywhere or a common one vanishing |

⚖️ **Why several objectives rather than one?** Each term alone has a failure mode that another covers: fitting spots independently ($d_i$) gives fragmented, noisy compositions; matching centroids ($d_c$) alone ignores the actual spot measurements; smoothness ($d_S$) alone would paint the tissue uniformly. The price is that the **weights are hyperparameters**, so the method's behaviour — and in particular how much real spatial variation survives — is a tuning choice rather than a property of the data.

### The smoothness trade-off, precisely

🧮 Spatial smoothness assumes **positive spatial autocorrelation** of composition — neighbours resemble neighbours. That holds in layered or zoned tissue (cortex, liver lobule) and fails where it matters most:

- **Sharp boundaries** — a tumour margin, a layer interface: smoothing blurs the very edge you want to locate.
- **Intermixed populations** — immune cells infiltrating a tumour: neighbouring spots genuinely differ, and smoothing invents coherence.

This is the same caution as reporting Moran's I in SpatialGlue: a method tuned to maximise spatial coherence will score well on a metric that rewards spatial coherence, so coherence must not be used both as a prior and as the evaluation.

## 3. The solver

**Frank–Wolfe.** At each iteration the objective is linearised and the linear subproblem is minimised over the feasible set. The key property here is that the linearised subproblem **decomposes into one independent problem per spot**, each with a closed-form solution, so iterations are cheap and the method scales to hundreds of thousands of cells. Frank–Wolfe also keeps iterates feasible (inside the simplex of compositions) without projection.

## 4. Evaluation

| | |
|---|---|
| **High-resolution data** | MERFISH mouse motor cortex (~280k cells), osmFISH somatosensory cortex, ISS developing heart |
| **Low-resolution data** | LIBD DLPFC Visium (12 samples), breast cancer ST / Visium / Xenium |
| **High-res baselines** | NovoSpaRc, Tangram, TACCO, SingleR, Seurat, Harmony, random forests |
| **Low-res baselines** | cell2location, CARD, CytoSpace, RCTD, SPOTlight, TACCO, Tangram, Seurat, Harmony, NovoSpaRc |
| **Metrics** | Accuracy, **Brier score** (calibration of the composition probabilities), **Jensen–Shannon divergence** (distance between predicted and true compositions), cosine similarity for imputed gene maps |

**Headline result.** On DLPFC, median accuracy above **73%** with a matched reference and **64%** with an unmatched reference, versus TACCO's 69% → 57% and others below 50%. The matched/unmatched gap is the informative part: it measures robustness to the realistic situation where the reference comes from a different sample, donor or platform.

## 5. Limitations

- **Weights are hyperparameters**, including the smoothness weight that controls how much real variation is erased.
- **Smoothness blurs sharp boundaries** and manufactures coherence in intermixed tissue.
- Requires the reference to contain the relevant populations; a missing type is absorbed by the others, as in all deconvolution.
- Prior abundances, when supplied, impose what they assert; when wrong they bias everything.
- Imputed genes are predictions from the reference's co-expression structure, not measurements — a gene whose spatial pattern is not implied by the measured genes cannot be recovered.
- Evaluation against "true" compositions on low-resolution data relies on annotations that are themselves inferred.

## 6. Exam-style questions

**Q1.** What problem does DOT solve, and how do the two resolution regimes differ?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Spatial transcriptomics tells you where measurements were taken but is limited either to a few hundred genes, in imaging-based methods, or to spots containing several cells, in sequencing-based methods, whereas single-cell RNA sequencing gives the whole transcriptome at single-cell resolution but destroys position. DOT transfers features from the single-cell reference onto the spatial data, either cell-type identity, which amounts to annotation at high resolution and deconvolution at low resolution, or the expression of genes that the spatial assay did not measure, which is imputation of a transcriptome-wide map. The two regimes differ in how many cells a spot contains and therefore in what the assignment must produce: at high resolution, as in MERFISH or osmFISH, each spot is approximately one cell so the model fixes the number of cells per spot at one and the task is essentially classification, whereas at low resolution, as in Visium, each spot contains several cells so the model is given an upper bound on the number of cells and estimates spot size, and the output is a composition over cell types rather than a single label.

**Grading keywords:** complementary limitations of spatial and single-cell data (0.5); two transfers, cell types and unmeasured genes (0.5); high resolution, one cell per spot, classification (0.5); low resolution, several cells, upper bound and estimated spot size, composition output (0.5).

</details>

**Q2.** List DOT's five objective terms and what each contributes.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The first term is a cosine-based mismatch between each spot's observed expression and the expression of the cells assigned to it, with a sparsity parameter pushing assignments toward near-binary, and it is the basic data-fitting requirement that the assigned cells explain what was actually measured. The second matches the centroids of cell populations in the reference to those of their mapped spatial counterparts, which preserves the global structure of the reference and prevents a population from being mapped onto spots that do not resemble it. The third matches each gene's spatial expression map between prediction and measurement, which is not guaranteed by fitting spots individually and ensures that the reconstructed pattern of any given gene is right. The fourth is a spatial-smoothness term penalising differences in composition, through a Jensen-Shannon divergence, between neighbouring spots whose expression is similar, which denoises by exploiting the spatial coherence of tissue. The fifth penalises deviation from prior abundances of the cell populations when those are known, which prevents a rare type from being assigned across the tissue or a common one from disappearing.

**Grading keywords:** all five named correctly (0.75); a correct contribution for each, especially spot-fitting, centroid structure and per-gene maps (0.75); smoothness via Jensen-Shannon between similar neighbours; prior abundances (0.5).

</details>

**Q3.** Why include spatial smoothness and when does it hurt?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Spatial measurements are noisy and low-resolution spots mix several cells, so assigning each spot independently produces fragmented and biologically implausible compositions in which adjacent spots of the same tissue region receive quite different answers; the smoothness term exploits the fact that tissue is spatially organised, encouraging neighbouring spots with similar expression to receive similar compositions, which denoises the mapping and is the main reason the method performs well on layered tissue such as cortex. It hurts wherever the assumption of positive spatial autocorrelation fails, and it fails precisely in the situations of greatest interest: at sharp boundaries such as a tumour margin or the interface between cortical layers, where the smoothing blurs the very edge one is trying to locate, and in intermixed tissue such as immune cells infiltrating a tumour, where neighbouring spots genuinely differ in composition and the term manufactures a coherence that is not present. There is also a methodological danger, namely that if spatial coherence is used both as a prior and as an evaluation criterion, as in metrics such as Moran's I, a method tuned for coherence will score well by construction, so the smoothness weight must be reported and results shown across a range of it.

**Grading keywords:** noise and multi-cell spots make independent assignment fragmented, tissue coherence is a real prior (0.75); fails at sharp boundaries, blurring the edge of interest (0.5); fails in intermixed tissue, manufacturing coherence (0.5); circularity if coherence is both prior and metric; report and sweep the weight (0.5).

</details>

**Q4.** Why does DOT use Frank–Wolfe?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Frank-Wolfe linearises the objective at the current iterate and minimises that linear approximation over the feasible set, then moves part of the way toward the minimiser, which has two properties that matter here. The first is scalability: for this objective the linearised subproblem separates into one independent problem per spot, each of which has a closed-form solution, so an iteration costs little more than evaluating a gradient and the method handles datasets with hundreds of thousands of cells, which projected gradient or interior-point approaches on the full coupled problem would not. The second is feasibility: the iterates are convex combinations of points in the feasible set, so compositions automatically remain non-negative and correctly normalised at every step and no projection onto the simplex is needed, which would otherwise be an additional expense and a source of numerical trouble. The cost is the method's characteristically slow asymptotic convergence, which is acceptable because a high-accuracy solution of an objective whose weights are themselves hand-chosen is not worth paying for.

**Grading keywords:** linearise and minimise over the feasible set each iteration (0.5); the subproblem decomposes per spot with closed-form solutions, hence scalability (0.75); iterates stay feasible on the simplex with no projection (0.5); the cost is slow asymptotic convergence, tolerable given hand-set weights (0.25).

</details>

**Q5.** Interpret the matched versus unmatched reference numbers.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A matched reference comes from the same tissue, and ideally the same sample or donor and platform, as the spatial data, so the expression profiles of each cell type are directly comparable; an unmatched reference comes from a different source, which is the ordinary situation in practice because most laboratories do not have a paired single-cell dataset for every spatial section. On the dorsolateral prefrontal cortex Visium data DOT achieved a median accuracy above seventy-three per cent with a matched reference and sixty-four per cent with an unmatched one, so roughly nine percentage points are lost, whereas the strongest baseline, TACCO, fell from sixty-nine to fifty-seven per cent and the remaining methods dropped below fifty. The informative quantity is therefore not the matched accuracy, at which several methods are respectable, but the size of the drop, because that measures robustness to the reference mismatch that real applications always have; a method whose performance collapses when the reference changes is only usable in the rare case where a paired reference exists. The implication for practice is that any deconvolution benchmark must report both regimes, and that a reported accuracy without a statement of whether the reference was matched is uninterpretable.

**Grading keywords:** defines matched versus unmatched and notes unmatched is the realistic case (0.75); quotes the figures, 73 to 64 for DOT against 69 to 57 for TACCO and others below 50 (0.5); the drop, not the matched value, measures robustness (0.75); benchmarks must report both and accuracy without the regime is uninterpretable (0.25).

</details>

**Q6.** What do the Brier score and Jensen–Shannon divergence add over accuracy?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Accuracy evaluates only the single most likely label per spot and therefore discards everything about the composition, which is the actual output at low resolution where a spot contains several cells; it also ignores confidence, so a method that assigns the right label with probability zero point three four and one that assigns it with probability zero point nine nine score identically. The Brier score is the mean squared difference between the predicted probability vector and the truth, so it rewards being both correct and appropriately confident and penalises confident errors heavily, which makes it a calibration measure: a method can have high accuracy and a poor Brier score if it is systematically overconfident. The Jensen-Shannon divergence measures the distance between the predicted and true composition distributions for a spot, so it evaluates the whole mixture rather than its mode, which is the only sensible criterion when the ground truth is itself a mixture, and it is symmetric and bounded, which makes values comparable across spots and datasets. Reporting all three gives the discrimination, the calibration and the compositional accuracy, which are different properties and can disagree.

**Grading keywords:** accuracy uses only the mode and ignores confidence, though the output is a composition (0.75); Brier as squared error on probabilities, measuring calibration and punishing confident errors (0.75); Jensen-Shannon compares whole distributions, symmetric and bounded, appropriate for mixtures (0.5); the three measure different properties and can disagree (0.25).

</details>

**Q7.** When would prior abundances help and when would they mislead?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Prior abundances help when they are genuinely known from a source independent of the data being analysed, for instance from flow cytometry or from a cell count on the same specimen, and when the assignment problem is ill-posed enough that the data alone cannot pin the composition down; in that situation the term prevents the degenerate solutions that deconvolution is prone to, namely a rare population being spread thinly across the whole tissue because it slightly improves the fit everywhere, or a genuinely abundant population being assigned almost nowhere because a related population absorbs its signal. They mislead whenever the asserted abundances are wrong or are not applicable to this specimen, which is common because abundance is exactly what varies between samples and is often the biological question: imposing the composition of a reference donor onto a diseased sample will suppress the very expansion or depletion one is looking for, and because the term acts globally it biases every spot rather than failing visibly in one place. A particular trap is deriving the prior from the single-cell reference itself, since dissociation protocols distort cell-type proportions severely, so such a prior encodes a technical artefact. The safe practice is to use the term only with an independent and specimen-appropriate source, to report results with and without it, and never to use it when composition is the quantity being measured.

**Grading keywords:** helps when independently known and the problem is ill-posed, preventing spread-thin and absorbed-population failures (0.75); misleads when wrong or inapplicable, suppressing the biological signal of interest and biasing globally (0.75); the trap of deriving the prior from the dissociation-biased reference (0.5); use only with independent priors, report with and without, never when composition is the question (0.5).

</details>

**Q8.** How does DOT's use of optimal transport differ from OmicsTweezer's?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** DOT uses transport as the assignment itself: the thing being optimised is a coupling between reference cells or populations and spatial spots, so the transport plan is the answer, and the various objective terms shape which plan is chosen by requiring that assigned cells explain the spot's expression, that population structure be preserved, that per-gene maps match, that neighbouring spots be similar and that abundances respect a prior. OmicsTweezer uses transport as a regulariser inside a supervised deep model: a network is trained on pseudo-bulk mixtures with known proportions, and an entropic Wasserstein distance between the latent representations of the pseudo-bulk and the real bulk data is added to the loss so that the encoder learns features whose distributions coincide across the two domains, which is unsupervised domain adaptation. The transported objects therefore differ, being cells onto spots in one case and latent feature distributions across domains in the other, and so does the role, being the output in one case and an alignment penalty in the other. Both nevertheless share the same characteristic hazard, that aligning or coupling distributions can erase genuine differences in composition between the two sides, which is why both require that the two populations be comparable in composition for the procedure to be valid.

**Grading keywords:** DOT transports reference cells onto spatial spots, the plan is the answer, shaped by the five terms (0.75); OmicsTweezer uses an entropic Wasserstein penalty between latent distributions as domain adaptation inside a supervised network (0.75); different transported objects and different roles (0.25); shared hazard of erasing real compositional differences (0.5).

</details>

**Q9.** Design an evaluation of spatial deconvolution that does not reward smoothing.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The design must break the circularity whereby spatial coherence is both the prior and the criterion, so no part of the scoring may reward spatial smoothness. I would obtain ground truth that is independent of the expression data used for the mapping, preferably by using a high-resolution imaging platform such as Xenium or MERFISH on the same or an adjacent section, segmenting cells and aggregating them into synthetic low-resolution spots of known composition, which gives a per-spot truth at known spot size; immunostaining for a panel of markers on the same section provides an orthogonal check. Scoring would then be per spot on the whole composition, using Jensen-Shannon divergence and the Brier score rather than accuracy, with no term involving neighbouring spots. The decisive analyses are those stratified by local spatial structure: I would report performance separately for spots in the interior of homogeneous regions and for spots within a short distance of an annotated boundary, and separately for regions of high and low compositional entropy, because a smoothing method will do well in the interior and badly at edges, and an aggregate score hides exactly that. I would add explicit boundary-localisation metrics, for instance the displacement of the inferred interface from the annotated one, and an infiltration test in tumour sections asking whether isolated immune cells are recovered rather than averaged away. The smoothness weight would be swept rather than tuned, with the performance-versus-weight curve reported for every tissue, and references would be used in both matched and unmatched configurations, since robustness to the reference is the other factor that an aggregate number conceals.

**Grading keywords:** independent ground truth from a high-resolution platform aggregated into synthetic spots, plus orthogonal staining (0.75); per-spot whole-composition scoring with no neighbour-based term (0.5); stratification by distance to boundaries and by compositional entropy, since aggregates hide edge failure (0.75); explicit boundary-displacement and infiltration metrics (0.5); sweep the smoothness weight and test matched and unmatched references (0.5).

</details>

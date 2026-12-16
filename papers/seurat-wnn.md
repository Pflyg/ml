# Seurat v4 / WNN: Weighted Nearest Neighbour Multimodal Analysis

**Paper:** Hao, Y., Hao, S., Andersen-Nissen, E., Mauck, W. M. III, Zheng, S., Butler, A., Lee, M. J., Wilk, A. J., Darby, C., Zager, M., Hoffman, P., Stoeckius, M., Papalexi, E., Mimitou, E. P., Jain, J., Srivastava, A., Stuart, T., Fleming, L. M., Yeung, B., Rogers, A. J., McElrath, J. M., Blish, C. A., Gottardo, R., Smibert, P. & Satija, R. "Integrated analysis of multimodal single-cell data." *Cell* 184, 3573–3587 (2021). [doi:10.1016/j.cell.2021.04.048](https://doi.org/10.1016/j.cell.2021.04.048)
**Lecture link:** L9 (multi-omic integration). The **paired / vertical** counterpart to [GLUE](papers/glue.md) (unpaired / diagonal). Anchor-based integration from Seurat v3 is the horizontal case.
**Keywords:** CITE-seq, paired multimodal, vertical integration, weighted nearest neighbour, WNN, modality weights, cross-modality prediction, within-modality prediction, bandwidth kernel, affinity ratio, WNN graph, reference mapping, azimuth, supervised PCA, ADT, protein markers, 228-antibody panel, naive versus memory CD8

> **🧭 EXAM USE.** WNN is the one method that computes a **per-cell** weight for each modality instead of a global one. The exam question is the prediction-based derivation of those weights — know the three steps and why the ratio of cross- to within-modality prediction error is the right quantity.

---

## 0. The paper section by section

| Paper section | What it does | Covered in |
|---|---|---|
| **Abstract / Introduction** | CITE-seq measures RNA and surface protein in the *same* cell, so the correspondence is known; the open problem is not alignment but **weighting** — how much each modality should count when defining which cells are neighbours | §1 |
| **Results 1 — the WNN algorithm** | Within- and cross-modality prediction, the accuracy ratio through a kernel, per-cell modality weights, and the weighted nearest-neighbour graph | §2 |
| **Results 2 — a 228-antibody CITE-seq reference** | A deep PBMC dataset in which protein alone resolves fine subsets, which is what makes the weighting question answerable rather than hypothetical | §4 |
| **Results 3 — subsets invisible to one modality** | Naive versus memory CD8, regulatory T-cell subsets, dendritic-cell subsets recovered by WNN but not by either modality alone | §4 |
| **Results 4 — the weights as a result** | Plotting the per-cell protein weight shows it is high in T-cell territory and low where the panel lacks markers: a biological finding and a diagnostic at once | §4 |
| **Results 5 — extension to RNA + ATAC** | The same machinery on paired Multiome data, showing the method is not CITE-seq-specific | §4 |
| **Results 6 — reference mapping** | Projecting a query dataset onto the annotated multimodal reference and transferring labels, with the supervised-PCA machinery that became **Azimuth** | §4 |
| **Discussion** | Multimodal analysis as the default for paired assays, with panel design as the binding constraint | §5 |
| **Methods** | Per-modality preprocessing and reduction, prediction construction, bandwidth and kernel, graph combination, reference-mapping procedure | §2 |

**How the Results work as an argument.** (1) The algorithm is motivated by a problem no global weight can solve; (2) a deep enough dataset is needed before the problem is even visible, which is why the 228-antibody panel comes before the biology; (3) the biology — subsets that neither modality resolves alone — is the proof that the weighting does work; (4) the weights themselves are shown to be interpretable, which converts a hyperparameter into a read-out; and (5)–(6) generalise the method beyond the assay and turn it into infrastructure. Step (4) is the one worth dwelling on in an exam, because a learned weight that can be plotted and read biologically is rare and is what distinguishes WNN from a tuning knob.

---

## 1. The problem WNN solves

In CITE-seq, both RNA (≈20,000 genes) and surface protein (a panel of tens to a few hundred antibodies) are measured **in the same cell**, so the correspondence is known exactly. The question is not alignment but **weighting**: how much should each modality contribute when defining which cells are neighbours?

The naive options are both wrong:

| Option | Failure |
|---|---|
| Concatenate the feature spaces | Scales are incomparable and the 20,000-dimensional RNA block swamps the 200-dimensional protein block |
| A single global weight per modality | Informativeness is **cell-type dependent**, so no one weight is right everywhere |

🧮 **The motivating observation.** Protein data are shallow (tens of markers) but very clean; RNA is deep but noisy and nearly silent for some distinctions. Naive and memory CD8 T cells are separated almost perfectly by a handful of proteins (CD45RA, CD45RO, CCR7) yet barely at all by transcriptome, because their mRNA profiles are similar. Conversely, a plasmablast is obvious transcriptionally (immunoglobulin dominates the library) while the antibody panel may contain no marker for it. **Therefore the right weight for protein is high in the T-cell compartment and low in the plasmablast compartment — within the very same dataset.** A global weight cannot express this, so WNN learns one weight per cell per modality.

## 2. The algorithm

Process each modality separately first (normalise, reduce: PCA for RNA, PCA on CLR-normalised counts for protein), then:

### Step 1 — within-modality prediction
For cell $i$ and modality $m$, take its $k$ nearest neighbours **in modality $m$'s own space** and average their modality-$m$ profiles. Call this the within-modality prediction $\hat{x}^{m\leftarrow m}_i$. It answers: *if I trust modality $m$ to find my neighbours, how well do those neighbours reproduce my own modality-$m$ profile?*

### Step 2 — cross-modality prediction
Take cell $i$'s $k$ nearest neighbours **in the other modality's space** $m'$, and average their modality-$m$ profiles. Call this $\hat{x}^{m\leftarrow m'}_i$. It answers: *if I trust the other modality to find my neighbours, how well do those neighbours reproduce my modality-$m$ profile?*

### Step 3 — the ratio becomes the weight
Measure the prediction accuracy of each (distance from the cell's true profile). The **ratio** of cross- to within-modality accuracy, passed through an exponential kernel with a per-cell bandwidth and normalised across modalities so the weights sum to one, gives the modality weights $w^{\text{RNA}}_i, w^{\text{protein}}_i$.

⚖️ **Why the ratio and not the raw error?** The raw within-modality error measures how noisy that modality is for this cell, which alone would reward whichever modality is smoothest, not whichever is most informative. The ratio asks a comparative question: *does the other modality find neighbours that predict me as well as my own modality does?* If protein neighbours predict my RNA just as well as RNA neighbours do, then protein already contains the structure RNA sees, and RNA's independent contribution is small. The bandwidth makes the comparison local and the normalisation makes it a proper weighting.

### Step 4 — the WNN graph
Combine the per-cell, per-modality affinities with these weights into a single **weighted nearest neighbour graph**, which is then used for everything downstream: clustering, UMAP, trajectory analysis.

🧮 **Why a graph rather than a combined embedding.** One could instead build a single joint embedding and run everything on that, but a graph is the more conservative object: it requires only a notion of which cells are near which, not a coordinate system in which both modalities' geometry must be reconciled. Since the modalities have incomparable scales and different intrinsic dimensionalities, any joint coordinate space would need an additional and arbitrary decision about how to place them relative to one another, whereas the weights already answer the only question the graph needs. The graph is also exactly the input that Leiden clustering, UMAP and most trajectory methods consume, so nothing downstream has to be modified.

### Why reference mapping follows naturally
Once a well-annotated multimodal reference exists, a new query dataset — often RNA only — can be projected onto it and labels transferred, which is the workflow that became **Azimuth**. The point to note is that the reference's annotation was obtained using *both* modalities, so an RNA-only query inherits distinctions that RNA alone could not have made: the naive-versus-memory CD8 boundary was drawn with protein, and a query cell can be assigned across it even though its own protein was never measured. That is the practical payoff of the whole exercise, and the corresponding risk is that any error in the reference's annotation is propagated silently to every query mapped onto it.

## 3. Inputs → outputs

| | |
|---|---|
| **Input** | A paired multimodal dataset: RNA counts and ADT (antibody-derived tag) counts for the same cells; also works for RNA + ATAC |
| **Intermediate** | Per-modality reductions; per-cell within- and cross-modality predictions; per-cell modality weights |
| **Output** | WNN graph; multimodal clusters; multimodal UMAP; the weights themselves, which are interpretable and worth plotting |

## 4. Evaluation in the paper

- A **CITE-seq dataset with 228 antibodies** on human PBMCs, deep enough that protein alone resolves fine subsets.
- Recovery of subsets invisible to one modality alone: naive versus memory CD8, regulatory T-cell subsets, dendritic-cell subsets.
- **Weight maps interpreted biologically**: plotting the protein weight per cell shows it is high in T-cell territory and low where the panel lacks markers — a sanity check as well as a result.
- Extension to RNA + ATAC paired data, showing the method is not CITE-seq-specific.
- A **reference mapping** workflow: project a new query dataset onto this annotated multimodal reference and transfer labels, with the supervised PCA machinery that became Azimuth.

## 5. Limitations

- **Requires paired data** — it cannot do what GLUE does, and paired protocols are more expensive and lower-throughput.
- The protein panel is **chosen in advance**, so what the protein modality can contribute is capped by the antibody list; absent markers are invisible no matter how high the weight.
- Weights depend on $k$ and on the bandwidth, and $k$ interacts with population size: a population smaller than $k$ has most of its neighbours drawn from elsewhere, distorting both predictions.
- The weighting is **not a generative model** — there is no likelihood, no uncertainty on the weights, and no principled way to add a third modality's noise structure.
- Background and spillover in ADT counts (ambient antibody) can inflate the protein modality's apparent informativeness; CLR normalisation mitigates but does not remove this.
- Weights are computed once from the initial per-modality embeddings, which are themselves affected by batch; batch correction should precede WNN.

## 6. Exam-style questions

**Q1.** Why can't you simply concatenate RNA and protein features?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The two blocks are on incomparable scales and of wildly different dimensionality: the RNA block contributes on the order of twenty thousand noisy features while the protein block contributes a few tens to a few hundred, so Euclidean distance over the concatenation is dominated almost entirely by RNA and the protein information is effectively discarded. Rescaling the blocks does not fix the problem, because it merely replaces one arbitrary global weighting with another, whereas the informativeness of each modality genuinely differs between cell types within the same dataset. Concatenation also conflates two different noise structures, since protein counts carry antibody background and spillover while RNA counts are overdispersed with dropout, so a single distance metric is wrong for both.

**Grading keywords:** dimensionality and scale mismatch, RNA swamps protein (0.75); rescaling only substitutes another arbitrary global weight, and informativeness is cell-type dependent (0.5); differing noise structures (0.25).

</details>

**Q2.** Describe the three steps that produce WNN's modality weights.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** First, for each cell and each modality, the within-modality prediction is formed by taking that cell's k nearest neighbours in that modality's own reduced space and averaging their profiles in the same modality, which asks how well neighbours found by a modality reproduce the cell's own measurement in that modality. Second, the cross-modality prediction is formed by taking the cell's k nearest neighbours in the other modality's space and averaging their profiles in the first modality, which asks how well neighbours found by the other modality reproduce the same measurement. Third, the accuracies of these two predictions are compared as a ratio, which is passed through an exponential kernel with a per-cell bandwidth and normalised across modalities so that the weights for a cell sum to one; these per-cell weights then combine the modality-specific affinities into a single weighted nearest-neighbour graph used for clustering and visualisation.

**Grading keywords:** within-modality prediction from own-modality neighbours (0.5); cross-modality prediction from the other modality's neighbours (0.5); ratio through an exponential kernel with per-cell bandwidth, normalised to sum to one (0.5); combination into the WNN graph (0.25).

</details>

**Q3.** Why must the modality weights be per cell rather than global?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because the informativeness of a modality depends on which cell type is being examined, so no single weight is correct across a dataset. Naive and memory CD8 T cells are separated almost perfectly by a handful of surface proteins such as CD45RA, CD45RO and CCR7 while being nearly indistinguishable transcriptionally, so protein should dominate there; a plasmablast, by contrast, is immediately obvious from its transcriptome because immunoglobulin transcripts dominate its library, while the antibody panel may contain no marker for it at all, so RNA should dominate there. A global weight chosen to favour protein would therefore blur plasmablasts into their neighbours, and one chosen to favour RNA would merge the CD8 subsets; both errors occur simultaneously in the same dataset, which is exactly why the weight has to be estimated locally, for each cell, from how well each modality's neighbours predict that cell.

**Grading keywords:** informativeness is cell-type dependent (0.5); concrete contrast such as CD8 naive-versus-memory needing protein and plasmablasts needing RNA (0.75); a global weight necessarily fails in one compartment or the other (0.5).

</details>

**Q4.** Interpret a high protein weight for a given cell.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A high protein weight means that, for this cell, neighbours found in protein space predict the cell's own profiles better relative to the alternative than neighbours found in RNA space do, so the protein measurement is carrying structure that the transcriptome does not capture as well. Biologically this typically indicates a cell whose identity is defined by surface markers that are present on the antibody panel while its transcriptome is similar to that of related cells, the classic case being memory versus naive lymphocyte states. It does not mean that the protein data are of higher quality in an absolute sense, because the weight is comparative rather than a measure of noise: it would also be high if the RNA data for that cell happened to be unusually shallow or uninformative. Plotting the weight across the dataset is therefore useful both as biology, showing which compartments depend on which modality, and as a diagnostic, since unexpected weight patterns can reveal panel gaps or technical problems.

**Grading keywords:** comparative statement about relative predictive value of neighbours (0.75); biological reading, markers present on the panel where transcriptomes are similar (0.5); not an absolute quality measure, also raised by poor RNA (0.5); diagnostic value of plotting the weights (0.25).

</details>

**Q5.** Compare WNN and GLUE in terms of what each assumes and what each needs.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** WNN addresses vertical integration, in which both modalities are measured in the same cell, so the correspondence between modalities is known exactly and no assumption about it is required; what WNN must determine is only how much each modality should contribute to defining neighbourhoods, which it estimates per cell from relative predictive accuracy. GLUE addresses diagonal integration, in which neither cells nor features are shared, so the correspondence does not exist in the data at all and must be supplied as prior knowledge in the form of a guidance graph linking features across modalities, accompanied by an adversarial term that forces the modalities to overlap in a shared latent space. The practical consequence is that WNN needs an expensive paired assay but makes almost no biological assumptions, while GLUE works on the far more abundant unpaired data but its results are only as good as the prior graph; the two therefore answer different questions and neither substitutes for the other.

**Grading keywords:** WNN vertical, correspondence known, learns weights per cell (0.75); GLUE diagonal, correspondence absent, supplied by the guidance graph plus adversary (0.75); trade-off of expensive paired data versus dependence on the prior (0.5).

</details>

**Q6.** How does the choice of k affect the weights, particularly for rare populations?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Both predictions average over k neighbours, so k sets the smoothing scale of the entire weighting procedure: a very small k makes both predictions noisy and the resulting ratio unstable, while a large k averages over a region broader than the cell's own state, which makes both predictions worse but not necessarily in the same proportion. The problem is acute for a population containing fewer than k cells, because then most of a cell's nearest neighbours in at least one modality must be drawn from other populations; the within-modality prediction is degraded by foreign neighbours and the cross-modality prediction may be degraded differently, so the ratio no longer reflects the relative informativeness of the modalities for that cell type but instead reflects how the two embeddings happen to place the surrounding populations. In practice one should check that k is small relative to the size of the smallest population of interest, inspect the weight distribution for rare clusters rather than trusting it, and verify that conclusions about those clusters are stable across several values of k.

**Grading keywords:** k is the smoothing scale, small k noisy and large k over-smoothed (0.5); populations smaller than k draw foreign neighbours, corrupting both predictions unequally (0.75); check k against the smallest population and verify stability across k (0.5).

</details>

**Q7.** Antibody background and spillover inflate protein signal. What does that do to WNN?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Ambient antibody produces a background level of counts that is broadly shared across cells, and spillover produces correlated signal between antibodies, both of which make the protein space smoother and more structured than the underlying biology warrants. Because the weights are derived from how well neighbours predict a cell's profile, a smoother modality yields a better within-modality prediction almost by construction, so the protein weight can be inflated for reasons that have nothing to do with informativeness, and in the worst case neighbourhoods will be defined partly by shared background rather than by shared identity. The mitigations are to normalise the ADT counts appropriately, for example by a centred log-ratio transform across antibodies within each cell, to estimate and subtract background using empty droplets, to inspect isotype controls as a direct read-out of non-specific binding, and to confirm that the clusters obtained under WNN are supported by markers rather than by a diffuse elevation of many antibodies at once.

**Grading keywords:** background and spillover add shared, correlated structure making protein space artificially smooth (0.75); smoothness improves the within-modality prediction, inflating the weight spuriously (0.75); CLR normalisation, empty-droplet background estimation, isotype controls, marker-based verification (0.5).

</details>

**Q8.** How would you extend WNN to three modalities, and what breaks?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The mechanical extension is straightforward: for each cell one computes a within-modality prediction for each of the three modalities and cross-modality predictions from each of the others, then normalises the resulting kernelised ratios across the three so that the weights sum to one, and combines three affinity matrices instead of two. What breaks is the interpretation and the statistics. With two modalities the cross-modality prediction is unambiguous, but with three there are two possible predictors of each modality, so one must decide whether to use the best of them, their average, or their combination, and each choice encodes a different notion of redundancy; if two of the three modalities are largely redundant with one another, each will predict the third well and both will receive weight, so the redundant pair is effectively double-counted relative to the independent modality. The number of predictions also grows quadratically with the number of modalities while the number of cells does not, so each estimate is based on the same k neighbours and the weights become noisier. A principled solution would require a generative model with an explicit noise structure per modality, from which weights follow as posterior precisions, rather than a heuristic ratio.

**Grading keywords:** mechanical extension with pairwise cross-predictions normalised across three (0.5); ambiguity in combining multiple predictors, encoding different redundancy assumptions (0.75); redundant modalities double-counted (0.5); quadratic growth in estimates, noisier weights, and the case for a generative alternative (0.5).

</details>

**Q9.** Design a validation showing that WNN's multimodal clusters are real and not an artefact of the weighting.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The claim to be tested is that a cluster appearing only in the WNN graph corresponds to a genuine cell state rather than to a region where the weighting happened to combine two noise patterns. I would first establish internal consistency by checking that each WNN cluster is supported by specific markers in at least one modality, and by confirming that it survives reasonable perturbations of the procedure, namely different values of k, different bandwidths, several seeds and subsampling of the cells, since an artefact of the weighting should be fragile to these while a real population should not. I would then seek evidence outside the weighting itself: hold out a set of antibodies or a set of genes, recompute, and ask whether the cluster persists without the features that defined it; and, most importantly, validate with an orthogonal measurement that WNN never saw, such as flow cytometry or index sorting for the implicated markers, functional assays, or recovery of the same population in an independent donor or an independent study analysed from scratch. Finally I would run negative controls, permuting the pairing between RNA and protein within a cell type so that any cluster that still appears must come from the method rather than from biology, which calibrates how much structure the procedure manufactures on its own.

**Grading keywords:** marker support and robustness to k, bandwidth, seeds and subsampling (0.75); feature hold-out so the cluster is not defined by the features that found it (0.5); orthogonal validation such as flow cytometry or an independent donor or study (0.75); permuted-pairing negative control to calibrate manufactured structure (0.5).

</details>

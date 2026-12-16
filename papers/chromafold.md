# ChromaFold: 3D Contact Maps from Single-Cell Chromatin Accessibility Alone

**Paper:** Gao, V. R. *et al.* (Leslie lab, MSKCC). "ChromaFold predicts the 3D contact map from single-cell chromatin accessibility." *Nature Communications* 15, 9432 (2024). [doi:10.1038/s41467-024-53628-0](https://doi.org/10.1038/s41467-024-53628-0) · preprint bioRxiv 2023.07.27.550836 — check the author list before quoting it.
**Lecture link:** L5 (3D genome). Baseline in [UniversalEPI](papers/universalepi.md). Compare [C.Origami](papers/corigami.md) (bulk ATAC + CTCF ChIP), [Akita](papers/akita.md) (sequence only), [Chiron3D](papers/chiron3d.md), [EPCOT](papers/epcot.md), and [Droplet Hi-C](papers/droplet-hi-c.md) (the measurement ChromaFold tries to avoid needing).
**Keywords:** scATAC-seq, pseudobulk accessibility, co-accessibility, CTCF motif track, predicted CTCF, V-stripe, 3D contact map, cell-type-specific interactions, low input material, deconvolution of bulk Hi-C, fine-tuning, metacells, sparsity, regulatory interactions

> **TL;DR.** Every other cell-type-specific 3D model needs an assay you may not have: C.Origami needs **CTCF ChIP-seq**, which needs a lot of material; Hi-C itself needs even more. ChromaFold predicts the contact map from **scATAC-seq alone** — using pseudobulk accessibility, **co-accessibility** between peaks, and a **predicted CTCF motif track** — so it works on the small, heterogeneous samples where 3C assays are infeasible. It matches C.Origami without CTCF ChIP-seq and beats it when CTCF ChIP-seq is supplied. Fine-tuned on paired scATAC and bulk Hi-C from the same tissue, it can also **deconvolve a bulk contact map across constituent cell types**.

> **🧭 EXAM USE.** Three examinable points: (1) **why scATAC alone is the useful input** — it is the assay you can actually get from a clinical sample; (2) what **co-accessibility** contributes that pseudobulk accessibility does not, and why it is the closest thing to a looping signal available without a 3C assay; (3) the **deconvolution** application, which inverts the usual direction — using a predictive model to split a bulk measurement rather than to replace it.

---

## 0. The paper section by section

| Paper section | What it does | Covered in |
|---|---|---|
| **Abstract / Introduction** | Cell-type-specific enhancer–promoter interactions would help interpret non-coding variants, but 3C technologies cannot resolve them when only small numbers of cells are available; scATAC-seq, by contrast, is routine on small inputs thanks to commercial kits | §1 |
| **Results 1 — the model** | Three input tracks (pseudobulk accessibility, co-accessibility, predicted CTCF motif) → supervised prediction of the contact map, in a V-stripe formulation | §2–§3 |
| **Results 2 — benchmarking against C.Origami** | Superior with CTCF ChIP-seq as an additional input, comparable without it — the central claim, since the comparison is against a model receiving strictly more data | §4 |
| **Results 3 — cross-sample and human validation** | Paired scATAC-seq and Hi-C in human samples, testing generalisation | §4 |
| **Results 4 — asynchronous looping across single cells** | Single-cell-level structure that a population average hides | §4 |
| **Results 5 — deconvolution of bulk interactions** | Fine-tuning on paired bulk Hi-C and scATAC from one complex tissue resolves the cell-type specificity of the measured interactions | §5 |
| **Discussion** | Enabling 3D inference where 3C is infeasible; sparsity and cell-number limits | §6 |

**How the Results work as an argument.** The chain is: (1) a model that needs only scATAC exists; (2) it is not worse than one given bulk ATAC plus CTCF ChIP-seq, which is the result that makes the reduced input requirement a free lunch rather than a compromise; (3) it holds up on human paired data; and (4)–(5) it then does two things the richer-input models cannot — read single-cell asynchrony, and split a bulk map by cell type. Step (2) is the load-bearing one, because the whole value proposition is *less input for the same answer*.

---

## 1. The problem: the assay you can actually run (Introduction)

Identifying cell-type-specific contacts between regulatory elements is what turns a non-coding variant into a mechanism. The obstacle is **input material**:

| Assay | What it gives | Material needed |
|---|---|---|
| **Hi-C / Micro-C** | The contact map directly | Large; and resolving a *cell type* within a heterogeneous tissue needs either sorting or enormous depth |
| **CTCF ChIP-seq** | Loop anchors in this cell type | Substantial; immunoprecipitation is the bottleneck |
| **scATAC-seq** | Accessibility per cell | **Small** — commercial kits make it routine, and it resolves cell types by clustering rather than by sorting |

🧮 **Why this ordering decides the design.** C.Origami generalises to unseen cell types but requires bulk ATAC **and** CTCF ChIP-seq for each one, so it is inapplicable to a biopsy, a rare sorted population or a developmental stage with little material. UniversalEPI reduces the requirement to ATAC by *predicting* CTCF occupancy from sequence. ChromaFold takes the reduction one step further in a different direction: it uses **single-cell** ATAC, which not only needs less material but also delivers cell-type resolution *within* a heterogeneous sample without any sorting — so one experiment on one biopsy yields a separate predicted contact map per cell type found in it.

---

## 2. Inputs → outputs

| | Content |
|---|---|
| **Input 1** | **Pseudobulk chromatin accessibility** from scATAC-seq — the aggregated accessibility profile of the cell population of interest |
| **Input 2** | **Co-accessibility** between peaks, computed across single cells |
| **Input 3** | A **predicted CTCF motif track** — motif-based, not measured occupancy |
| **Optional** | Measured CTCF ChIP-seq, which improves performance further |
| **Output** | A cell-type-specific **3D contact map**, and peak-level regulatory interactions obtained by associating ATAC peaks with the overlapping genomic bins |
| **Formulation** | A **V-stripe**: for each anchor bin, the vector of its contacts with surrounding bins, rather than the full square map at once |

⚖️ **Why a V-stripe rather than a square map.** Predicting the full matrix means predicting $n^2$ entries, most of which are near-zero long-range contacts carrying little information, and it couples every output to every other. Predicting, for each central bin, the stripe of its contacts with nearby bins reduces the problem to a sequence of 1D predictions, which is cheaper, lets the model concentrate capacity on the distance range where regulatory contacts live, and makes the training signal per example denser. The cost is that global structure is not modelled explicitly: compartments and very long-range organisation are outside the formulation, and neighbouring stripes are predicted without an explicit consistency constraint.

---

## 3. What co-accessibility contributes — the key idea

Pseudobulk accessibility says **which regions are open**. Co-accessibility says **which regions open and close together across cells**.

🧮 **Why that is close to a looping signal.** If two regulatory elements are in physical contact and functionally coupled — an enhancer and the promoter it drives — they tend to be accessible in the same cells and inaccessible in the same cells, because the same regulatory state produces both. Co-accessibility across single cells therefore measures a *correlation that is a consequence of interaction*, which is the nearest observable proxy to a contact that can be obtained without any proximity-ligation assay. It is the same inferential move as EpiMap's enhancer–gene links (correlating activity with expression across biosamples) and GeneTrajectory's use of expression patterns across cells — in each case, **co-variation across units substitutes for a direct measurement**.

⚖️ **And its limits, which follow from the same argument.**

| Limit | Consequence |
|---|---|
| Correlation has other causes | Two regions responding to the same transcription factor co-vary whether or not they ever touch, so co-accessibility nominates contacts that may be purely regulatory coincidence |
| It requires variation across cells | An element accessible in every cell of the population has no variance, so no co-accessibility can be computed for it — constitutive elements are systematically invisible, exactly as constitutive enhancers are invisible to EpiMap |
| scATAC is extremely sparse | Each cell samples only a small fraction of its accessible peaks, so co-accessibility must be estimated from very sparse binary data, usually requiring metacells or smoothing, which blurs the cell populations it is computed within |
| It is undirected and unsigned | Co-accessibility says two regions co-vary, not which regulates which |

---

## 4. Results — the benchmark that matters

ChromaFold is compared against **C.Origami**, which receives DNA sequence, bulk ATAC-seq **and** CTCF ChIP-seq. The reported outcome is that ChromaFold is **superior when CTCF ChIP-seq is also given to it**, and **comparable without it**.

⚖️ **How to read that correctly.** The comparable-without-CTCF result is the important one, and it is a claim about *input economy*, not about raw accuracy: a model using strictly less experimental input performing as well as one using more means the extra assay was not buying much, which both justifies ChromaFold and — read the other way — is a mild critique of C.Origami's CTCF requirement, consistent with the circularity concern that CTCF ChIP-seq partly hands the model its answer. The superior-with-CTCF result is less interesting, since it compares two models with the same inputs.

**What a careful reader should still ask**, by analogy with the evaluation standards elsewhere on this site: were cell types held out, not only chromosomes? Was the comparison against the *nearest training cell type's measured map* as a baseline, since cell types share most of their architecture? Was the evaluation distance-stratified, since near-diagonal entries dominate any correlation? And was C.Origami retrained without CTCF for a like-for-like comparison, as [UniversalEPI](papers/universalepi.md) took care to do?

---

## 5. Deconvolving bulk Hi-C — the inverted application

Fine-tuning ChromaFold on **paired bulk Hi-C and scATAC-seq from the same complex tissue** lets it resolve which cell types contribute which interactions to the measured bulk map.

🧮 **Why this is conceptually different from prediction.** Everywhere else, a predictive model *substitutes* for a measurement. Here the measurement exists — a bulk Hi-C map — and the model is used to **attribute** it, because the bulk map is an average over the cell types present and cannot by itself say which type any given loop came from. The scATAC supplies the cell-type decomposition and the model supplies the mapping from accessibility to contacts, so together they split the average. It is the 3D-genome analogue of the deconvolution problem: [CIBERSORTx](papers/cibersortx.md) attributes bulk *expression* to cell types, ChromaFold attributes bulk *contacts*. The same caveats transfer: a cell type absent from the scATAC cannot be attributed to, so its contacts are reassigned to whichever types resemble it, and the attribution conditions on the accessibility-derived composition as if it were exact.

---

## 6. Limitations

- **Co-accessibility's confounds and blind spots** (§3): correlation has non-contact causes, and constitutive elements have no variance to correlate.
- **scATAC sparsity** sets a floor on the number of cells needed; very small or very rare populations give unreliable co-accessibility.
- **CTCF is motif-predicted, not measured**, so sites whose occupancy departs from what the motif implies — a strong motif that is methylated and unbound, say — are misrepresented.
- **The V-stripe formulation** excludes compartment-scale structure and imposes no consistency between neighbouring stripes.
- Trained on **population-average** Hi-C targets, so despite the single-cell input the target is an average; single-cell asynchrony is read from the input, not predicted as a distribution.
- Predicted contacts are **not demonstrated to be functional** — the universal caveat for this model class; H3K27ac, eRNA or CRISPRi evidence is needed before calling a predicted interaction regulatory.
- Deconvolution inherits every deconvolution caveat, including the missing-cell-type problem.

---

## 7. Exam-style questions

**Q1.** Why is scATAC-seq the strategically right input for a cell-type-specific 3D model?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The binding constraint on cell-type-specific 3D prediction is not modelling but input material. Hi-C and Micro-C require large amounts of material, and resolving a particular cell type within a heterogeneous tissue additionally requires either sorting or very deep sequencing; CTCF ChIP-seq, which C.Origami needs, is also material-hungry because immunoprecipitation is the bottleneck. Single-cell ATAC-seq, by contrast, is routine on small inputs because of commercial kits, which already makes it the assay most likely to exist for a biopsy, a rare sorted population or a developmental stage. It has a second and less obvious advantage: because it is single-cell, it resolves the cell types present within a heterogeneous sample by clustering rather than by physical sorting, so one experiment on one sample yields a separate predicted contact map for every cell type found in it, which is exactly what a method requiring bulk inputs cannot do without a separate sorted experiment per type.

**Grading keywords:** the constraint is input material, not modelling (0.5); Hi-C needs much material and sorting or depth for a cell type; CTCF ChIP-seq is also material-hungry (0.75); scATAC is routine on small inputs (0.5); it resolves cell types by clustering rather than sorting, so one experiment yields many maps (0.75).

</details>

**Q2.** What does co-accessibility contribute, and why is it the closest available proxy for a loop?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Pseudobulk accessibility tells the model which regions are open, which identifies candidate anchors but says nothing about which anchors relate to which. Co-accessibility, computed across single cells, tells it which regions open and close together. It approximates a looping signal because an enhancer and the promoter it drives are functionally coupled, so the same regulatory state tends to render both accessible in the same cells and inaccessible in the same cells; the correlation is therefore a consequence of the interaction, which makes it the nearest observable proxy to a contact that can be obtained without any proximity-ligation assay. The inferential move is the same one used elsewhere in the course, where co-variation across units substitutes for a direct measurement: EpiMap correlates enhancer activity with gene expression across hundreds of biosamples, and GeneTrajectory uses expression patterns across cells. The same reasoning bounds it, since co-variation has causes other than contact, most obviously two regions responding to the same transcription factor without ever touching.

**Grading keywords:** accessibility gives candidate anchors but no relationships (0.5); co-accessibility captures co-variation across cells, which follows from functional coupling of enhancer and promoter (0.75); nearest proxy obtainable without a 3C assay (0.5); same move as EpiMap's and GeneTrajectory's cross-unit correlation, with the shared confound (0.75).

</details>

**Q3.** What cannot co-accessibility see?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It cannot see anything that does not vary. An element that is accessible in every cell of the population has no variance across cells, so no co-accessibility can be computed for it and no interaction involving it can be nominated; constitutively active elements are therefore systematically invisible, which is precisely the same blind spot EpiMap has for enhancers active in every biosample, and it means the absence of a predicted interaction is uninformative rather than evidence against one. It also cannot distinguish a contact from a shared regulatory input, since two regions responding to the same transcription factor co-vary without ever touching, and it is undirected and unsigned, so it indicates that two regions co-vary rather than which regulates which. A practical limitation compounds these: single-cell ATAC data are extremely sparse, with each cell sampling only a small fraction of its accessible peaks, so co-accessibility must be estimated from very sparse binary observations and in practice requires metacells or smoothing, which blurs together the cell populations within which the correlation is being computed and so weakens exactly the cell-type specificity the method exists to provide.

**Grading keywords:** no variance means no signal, so constitutive elements are invisible and absence is uninformative, as in EpiMap (0.75); cannot separate contact from shared regulatory input (0.5); undirected and unsigned (0.25); sparsity forces metacells or smoothing, which blurs the populations and weakens cell-type specificity (0.75).

</details>

**Q4.** Interpret "comparable to C.Origami without CTCF ChIP-seq, superior with it."

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The two halves of that statement carry very different weight. The comparable-without-CTCF result is the important one, and it is a claim about input economy rather than about accuracy: a model using strictly less experimental input performs as well as one additionally given bulk ATAC and CTCF ChIP-seq, which means the extra assay was not buying much and that the reduced requirement is therefore close to a free lunch rather than a compromise. Read in the other direction it is also a mild critique of C.Origami, since if CTCF ChIP-seq adds little then part of its contribution may have been handing the model information that is largely recoverable from sequence and accessibility, which connects to the circularity concern that CTCF-anchored loops dominate the Hi-C target that CTCF occupancy is used to predict. The superior-with-CTCF result is much less interesting, because it compares two models receiving the same inputs and therefore says only that ChromaFold's architecture or training is better on that footing, which is an ordinary modelling comparison rather than a statement about what data are necessary.

**Grading keywords:** the without-CTCF result is the important one and concerns input economy, not accuracy (0.75); less input for equal performance means the extra assay bought little, so the reduction is not a compromise (0.5); read inversely it questions C.Origami's CTCF requirement, linking to circularity (0.75); the with-CTCF comparison is same-input and therefore ordinary (0.5).

</details>

**Q5.** Why is a V-stripe formulation used instead of predicting the full matrix?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Predicting a full contact map means predicting a number of entries that grows quadratically with the number of bins, and the great majority of those entries are near-zero long-range contacts that carry little information, so the formulation spends most of its capacity and memory on the uninformative part of the output while coupling every prediction to every other. Predicting, for each anchor bin, the stripe of its contacts with the surrounding bins decomposes the problem into a series of one-dimensional predictions, which is cheaper, concentrates capacity on the distance range in which regulatory contacts actually occur, and gives a denser training signal per example. The costs follow directly from the decomposition: global organisation is not modelled, so compartments and very long-range structure lie outside what the formulation can express, and because neighbouring stripes are predicted independently there is no architectural constraint enforcing consistency between them, in contrast to Akita's explicit symmetrisation or Orca's cascade, both of which impose coherence by construction.

**Grading keywords:** quadratic output growth, mostly uninformative long-range entries, with coupling (0.75); stripes decompose into cheap 1D predictions concentrating on the relevant distance range with denser signal (0.75); no global structure, so compartments are excluded (0.5); no consistency constraint between stripes, unlike Akita's symmetrisation or Orca's cascade (0.5).

</details>

**Q6.** Explain the bulk-Hi-C deconvolution application and why it is conceptually different.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Fine-tuning the model on paired bulk Hi-C and single-cell ATAC data from the same complex tissue allows it to resolve which cell types contribute which interactions to the measured bulk map. This inverts the usual purpose of a predictive model: everywhere else such a model substitutes for a measurement that is too expensive to make, whereas here the measurement exists and the model is used to attribute it, because a bulk contact map is an average over the cell types present and cannot by itself say which type any particular loop came from. The single-cell ATAC supplies the decomposition of the sample into cell types and the model supplies the mapping from accessibility to contacts, so together they split the average. It is the three-dimensional analogue of expression deconvolution, with CIBERSORTx attributing bulk expression to cell types and ChromaFold attributing bulk contacts, and the analogy brings the caveats with it: a cell type absent from the single-cell data cannot be attributed to, so its contacts are reassigned to whichever represented types most resemble it, and the attribution conditions on the accessibility-derived composition as though it were exact, so error in that composition propagates without being represented.

**Grading keywords:** fine-tune on paired bulk Hi-C and scATAC to attribute measured contacts to cell types (0.75); inverts the usual role, attributing an existing measurement rather than replacing one, because bulk is an average (0.75); analogous to expression deconvolution, naming CIBERSORTx (0.5); inherits missing-cell-type and exact-composition caveats (0.5).

</details>

**Q7.** CTCF is motif-predicted rather than measured. What does that cost?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A motif track states where CTCF *could* bind, whereas occupancy states where it *does*, and the two diverge for reasons the sequence cannot express: CpG methylation within the motif blocks CTCF binding, the site may be inaccessible, and competition with other factors or the local concentration of CTCF itself varies between cell types. A motif-based track therefore misrepresents any site whose occupancy departs from what its sequence implies, in both directions — a strong unbound motif is treated as an anchor, and a weak but occupied site is underweighted. The partial compensation is that the accessibility input carries some of the missing information, since an occupied CTCF site is generally in open chromatin, so the combination of motif and accessibility approximates occupancy better than either alone, which is also the reasoning behind UniversalEPI's first stage, where CTCF binding is explicitly predicted from sequence plus accessibility rather than taken from a motif scan. The residual cost is that errors are silent and cell-type-dependent precisely where cell-type-specific architecture is being predicted, and the appropriate check is to compare the motif-derived track against measured ChIP where it exists and to report how much supplying real ChIP changes the prediction, which this paper does.

**Grading keywords:** motif says could bind, occupancy says does, and they diverge through methylation, accessibility and competition (0.75); misrepresents in both directions, unbound strong motifs and occupied weak sites (0.5); accessibility partly compensates, as UniversalEPI's stage 1 formalises (0.75); errors are silent and cell-type-dependent; check against measured ChIP (0.5).

</details>

**Q8.** How does ChromaFold relate to Droplet Hi-C?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** They address the same problem — obtaining cell-type-specific chromatin architecture from a heterogeneous tissue with limited material — by opposite routes, computational and experimental. ChromaFold avoids the assay, inferring contact maps from single-cell accessibility, which is cheap and applicable wherever scATAC exists but produces predictions whose accuracy is bounded by what accessibility and sequence can imply and which require validation. Droplet Hi-C makes the assay feasible instead, using commercial droplet microfluidics to capture chromatin conformation in tens of thousands of single cells in one experiment, which produces measurements rather than predictions but at the cost of a real experiment and of extreme per-cell sparsity, so that single-cell maps must be aggregated or imputed before they can be read. The relationship is complementary in two directions: measurements from methods like Droplet Hi-C are the training and validation data that a model such as ChromaFold needs, and as such experiments become cheaper the case for prediction narrows toward settings where no material exists at all; conversely, prediction remains valuable for asking counterfactual questions — what a sequence variant would do to the architecture — which no measurement can answer. An exam answer should also note that ChromaFold's targets are population-average maps, so the single-cell information in its input is not matched by single-cell resolution in its output, whereas Droplet Hi-C is single-cell throughout.

**Grading keywords:** same problem, computational versus experimental routes (0.5); ChromaFold is cheap and broadly applicable but bounded by what accessibility implies and needs validation (0.75); Droplet Hi-C measures rather than predicts, at the cost of an experiment and severe per-cell sparsity (0.75); complementary, since measurements train and validate models, and prediction answers counterfactuals (0.5); ChromaFold's output is population-average despite single-cell input (0.25).

</details>

**Q9.** Design the evaluation you would require of a scATAC-only contact predictor.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The claim is that contacts can be predicted in a cell type for which only single-cell accessibility exists, so the evaluation must hold out cell types rather than only chromosomes, and must do so in both directions over the available cell types so that the result is not an accident of which were used for training; within held-out cell types I would also hold out chromosomes so that neither the sequence nor the cell type was seen. Scoring should be distance-stratified, because near-diagonal entries are both the largest and the most numerous and follow from chain connectivity, so a whole-matrix correlation is dominated by something any model reproduces; it should be accompanied by insulation-score agreement at boundaries and by recovery of called loops, since those are the features actually read off a map. The decisive baselines are not other deep models but trivial ones: predicting the held-out cell type's map with the *nearest training cell type's measured map*, since architecture is largely conserved and that baseline is often strong, together with distance-only and median baselines; and, for the input-economy claim specifically, C.Origami retrained without CTCF ChIP-seq, so the comparison is like for like. I would then stress the input: subsample the scATAC to establish how many cells are needed before co-accessibility becomes unreliable, and report performance separately for abundant and rare populations within a sample, since rarity is the regime the method is sold for. Finally, because predicted contacts are not demonstrated to be functional, I would validate a subset against an orthogonal measurement — capture Hi-C or Micro-C in the relevant cell type — and, for the regulatory claim, against CRISPRi enhancer-knockdown data, reporting variability across seeds and splits throughout.

**Grading keywords:** hold out whole cell types in both directions plus chromosomes within them (0.75); distance-stratified scoring with insulation and loop recovery (0.5); nearest-training-cell-type map as the key baseline, plus distance and median, and C.Origami retrained without CTCF (0.75); subsample cells to find the co-accessibility limit and report rare versus abundant populations (0.75); orthogonal contact validation and CRISPRi for the functional claim, with variability (0.5).

</details>

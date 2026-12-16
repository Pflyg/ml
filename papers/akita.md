# Akita: Predicting 3D Genome Folding from DNA Sequence

**Paper:** Fudenberg, G., Kelley, D. R. & Pollard, K. S. "Predicting 3D genome folding from DNA sequence with Akita." *Nature Methods* 17, 1111–1117 (2020). [doi:10.1038/s41592-020-0958-x](https://doi.org/10.1038/s41592-020-0958-x)
**Lecture link:** L5 (folding). Baseline in [C.Origami](papers/corigami.md) and [UniversalEPI](papers/universalepi.md); contrast [Orca](papers/orca.md) (multiscale) and [Chiron3D](papers/chiron3d.md) (HiChIP, interpretable). Trunk inherited from [Basenji](papers/basenji.md). See also [HiCDiffusion](papers/hicdiffusion.md) on why all of these produce blurred maps, and [Droplet Hi-C](papers/droplet-hi-c.md) for the measurement side.
**Keywords:** Hi-C, Micro-C, contact map, 1 Mb input, 2,048 bp bins, 1D-to-2D transformation, dilated residual convolutions, symmetrisation, observed over expected, distance decay, log transform, CTCF orientation, convergent motifs, insulation score, in silico mutagenesis, multi-task across cell types, cross-species, structural variants

> **🧭 EXAM USE.** Akita is the canonical **sequence → contact map** model. The three mechanics you must be able to write down: the **1D→2D transformation**, why the target is **log(observed/expected)**, and why **symmetrisation** is applied. The headline biology is **convergent CTCF orientation**.

---

## 0. The paper section by section

| Paper section | What it does | Covered in |
|---|---|---|
| **Abstract / Introduction** | Hi-C and Micro-C exist for few cell types; folding is known to depend on sequence (CTCF motifs, boundaries), so a sequence-to-structure model should be possible — but no model had crossed from a 1D input to a 2D output | §1 |
| **Results 1 — Akita predicts contact maps from sequence** | Architecture: Basenji-style 1D trunk → 1D→2D transformation → 2D dilated convolutions → symmetrisation; multi-task over five cell types; the log(observed/expected) target; accuracy on held-out sequence | §2–§3 |
| **Results 2 — generalisation across cell types** | Separate output heads per cell type from a shared trunk, and the extent to which cell-type-specific folding is recovered | §4 |
| **Results 3 — determinants of folding** | In silico mutagenesis: CTCF motifs dominate predicted boundaries, and **orientation** matters — convergent pairs give boundaries and corner dots, and inverting one motif abolishes the loop | §4 |
| **Results 4 — structural variants** | Predicting the architectural consequences of deletions and inversions, which made Akita a standard tool for asking what a patient's variant does to local architecture | §4 |
| **Results 5 — cross-species** | Prediction in another species' genome, testing whether the learned sequence rules are general rather than human-specific | §4 |
| **Discussion** | Sequence encodes much of folding; the cell-type problem and the single scale are the acknowledged gaps | §5 |
| **Methods** | Trunk architecture, pair-feature construction, target normalisation and clipping, chromosome hold-outs, distance-stratified evaluation | §2–§3 |

**How the Results work as an argument.** The chain is: (1) contact maps are predictable from sequence alone at all, which was the open question; (2) the predictions are cell-type-aware to the extent the multi-task heads allow; (3) **in silico mutagenesis recovers the convergent-CTCF rule even though the model was never told about CTCF, cohesin or extrusion** — this is the step that turns a predictive model into evidence about biology, and it is the result to quote; (4) structural variants and (5) cross-species transfer show the learned rules are usable and general. Step (3) carries the paper: without it, Akita would be a map-fitting exercise rather than a demonstration that folding grammar is written in the sequence.

---

## 1. The task and why it is awkward

Predict a **Hi-C or Micro-C contact map** — a matrix of pairwise contact frequencies between genomic bins — from DNA sequence alone.

The awkwardness: the input is **one-dimensional** (a sequence) and the output is **two-dimensional** (a matrix over pairs of positions). Every earlier sequence-to-function model (Basenji, DeepSEA) produced a 1D track, so a new architectural step is needed to cross from one to the other.

| | |
|---|---|
| **Input** | ≈ **1 Mb** of one-hot DNA |
| **Output** | Contact map at **2,048 bp** bins (≈ 512 × 512), for **5 cell types** (multi-task) |
| **Target** | **log(observed / expected)** contact frequency |

## 2. Architecture, piece by piece

### (a) 1D trunk — inherited from Basenji
Standard convolutions with pooling reduce the sequence to 2,048 bp bins, then **dilated residual convolutions** expand the receptive field across the whole megabase. Dilation inserts gaps between kernel taps so the receptive field grows geometrically with depth instead of linearly, which is how a megabase is covered without an unaffordable number of layers.

### (b) The 1D→2D transformation
Take the per-bin embedding vectors $h_i$ and form a feature for every **pair** $(i, j)$, by concatenating or averaging $h_i$ and $h_j$ and adding a representation of the genomic distance $|i-j|$.

🧮 **Why distance must be an explicit input.** Contact frequency is overwhelmingly a function of separation — close bins contact constantly, far bins rarely — and this decay spans orders of magnitude. If the network had to infer separation from the pair features themselves it would spend most of its capacity relearning polymer physics. Supplying $|i-j|$ (and dividing it out of the target, below) lets the network model only the **deviation** from the generic expectation, which is where the biology is.

### (c) 2D dilated convolutions
Refine the pairwise feature map. Dilation again gives a wide 2D receptive field, so the prediction for one pair can depend on the structure around it — necessary because TADs and loops are extended objects, not independent pixels.

### (d) Symmetrisation
The output is forced to satisfy $M_{ij} = M_{ji}$, by averaging the map with its transpose.

⚖️ **Why.** Contact is a symmetric relation — there is no distinction between "i contacts j" and "j contacts i" — so an asymmetric prediction is necessarily partly wrong. Imposing the symmetry as an architectural constraint rather than hoping the network learns it halves the effective number of free predictions, acts as a regulariser, and guarantees a physically coherent output.

## 3. The target: log(observed/expected)

| Step | Reason |
|---|---|
| **Divide by expected** (the average contact frequency at that genomic separation) | Removes the dominant distance-decay trend, so the remaining signal is TADs, loops and boundaries rather than polymer physics |
| **Take the log** | Compresses the remaining dynamic range so the loss is not dominated by the strongest loops, and makes enrichment and depletion symmetric around zero |
| **Clip / bound** | Limits the influence of extreme outliers from sparse bins |

⚖️ **The cost:** the model no longer predicts absolute contact frequency, so quantities that depend on absolute values, or comparisons between loci at very different separations, cannot be read off directly.

## 4. Interpretation and findings

**In silico mutagenesis** — insert, delete or invert motifs in the input and observe the change in the predicted map:

- **CTCF motifs dominate predicted boundaries.**
- **Orientation matters**: convergent CTCF pairs (motifs pointing toward each other) produce strong boundaries and corner-dot loops, consistent with **loop extrusion**, in which cohesin extrudes a loop until it is stalled by CTCF bound in the correct orientation. Reversing one motif in silico abolishes the predicted loop.
- Effects of **structural variants** (deletions, inversions) on folding can be predicted, which made Akita a standard tool for asking what a patient's structural variant does to the local architecture.

🧮 **Why the CTCF result counts as evidence rather than as a sanity check.** The model received one-hot DNA and contact maps, and nothing else — no motif database, no annotation of CTCF sites, no knowledge that cohesin exists. A rule that emerges from in silico mutagenesis under those conditions was *learned from the relationship between sequence and folding*, so recovering orientation dependence is an independent confirmation that the rule is genuinely encoded in that relationship. The standing caveat is that this is evidence about what the **model** learned, which bears on the biology only to the extent the model is right; a motif the model ignores may still matter, and the mutagenesis cannot discover anything the training data could not teach.

**Cross-species prediction** tests whether the learned grammar is general or human-specific. A model that transfers has learned motif-level rules; one that does not has partly memorised the human genome's particular arrangement of them — so this result bears directly on the leakage question raised by paralogues and repeats recurring across chromosomes.

**Evaluation**: correlation with held-out measured maps, reported **distance-stratified** (because a whole-matrix correlation is dominated by the near-diagonal), insulation-score agreement at boundaries, and cross-cell-type and cross-species tests.

🧮 **Why distance stratification is not optional here.** The near-diagonal entries of a contact map are both the largest and the most numerous, and their magnitude follows from chain connectivity alone — any self-avoiding chain places consecutive bins adjacent. A whole-matrix correlation is therefore dominated by agreement on something the model cannot avoid getting right, and can be high while the domains and loops at larger separations are predicted badly. This is the same structural problem as scoring within-peak shape separately in accessibility models: an aggregate metric dominated by an easy sub-problem conceals failure on the hard one. The complementary measures — insulation-score agreement at boundaries and recovery of called loops — target the specific features a user reads off the map, rather than averaging over all pairs.

## 5. Limitations

- **Sequence-only**, so it cannot predict folding in an **unseen cell type**: the same DNA is present in every cell, so cell-type specificity has to come from a cell-type input (C.Origami's CTCF and ATAC tracks) or from training per cell type (Chiron3D).
- **One scale, one window** (1 Mb at 2,048 bp): compartments and chromosome-scale organisation are outside it; Orca addresses this.
- Trained on population-average Hi-C, so it predicts an average over cells and cannot speak to single-cell structure or to many-body contacts (see [CHROMATIX](papers/chromatix.md)).
- Inherits Hi-C's biases: restriction-site density, mappability, copy number, normalisation.
- In silico mutagenesis reports what the **model** has learned, which is evidence about regulatory grammar only to the extent that the model is right; a motif the model ignores may still matter.
- 2,048 bp bins mean an "interaction" is between bins, not between identified elements.

## 6. Exam-style questions

**Q1.** How does Akita turn a 1D sequence representation into a 2D contact map?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A one-dimensional trunk, consisting of standard convolutions with pooling followed by dilated residual convolutions, first compresses roughly a megabase of one-hot DNA into a sequence of bin embeddings at two-kilobase resolution, with the dilations providing a receptive field wide enough to span the whole input. A one-dimensional-to-two-dimensional transformation then forms a feature vector for every pair of bins by combining the two bins' embeddings, for instance by concatenation or averaging, together with an explicit representation of the genomic distance between them. Two-dimensional dilated convolutions subsequently refine this pairwise feature map, which is necessary because the objects being predicted, namely domains and loops, are extended structures rather than independent pixels. Finally the output is symmetrised by averaging the predicted matrix with its transpose, and the prediction is made for five cell types simultaneously as a multi-task output.

**Grading keywords:** 1D trunk with dilated convolutions giving a megabase receptive field at 2 kb bins (0.5); pairwise features formed from pairs of bin embeddings plus explicit distance (0.75); 2D dilated convolutions to model extended structures (0.5); symmetrisation and multi-task output (0.25).

</details>

**Q2.** Why is the target log(observed/expected) rather than raw contact frequency?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Contact frequency is dominated by genomic separation, because loci that are close along the chromosome are in contact almost constantly while distant loci touch rarely, and this decay spans several orders of magnitude. If the raw frequency were the target, almost all of the loss would be accounted for by reproducing that decay, which is generic polymer behaviour rather than biology, and the model's capacity would be spent relearning it; dividing by the expected frequency at each separation removes the trend so that what remains to be predicted is the deviation from it, namely domains, boundaries and loops. Taking the logarithm then compresses the dynamic range of that residual signal, so that the loss is not dominated by a few very strong loops, and makes enrichment and depletion symmetric about zero, which suits a squared-error objective. The cost of the transformation is that absolute contact frequency is no longer predicted, so quantities requiring absolute values, or direct comparison between loci at very different separations, cannot be read off the output.

**Grading keywords:** distance decay dominates raw frequency over orders of magnitude, so the model would relearn polymer physics (0.75); dividing by expected isolates the biological deviation (0.5); the log compresses range and symmetrises enrichment and depletion (0.5); the cost is loss of absolute frequency (0.25).

</details>

**Q3.** Why symmetrise the output?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Contact is a symmetric relation, since there is no physical difference between the statement that bin i contacts bin j and that bin j contacts bin i, so the true matrix satisfies that symmetry exactly and any asymmetry in a prediction is necessarily error. Enforcing it architecturally, by averaging the predicted matrix with its transpose, guarantees a physically coherent output rather than relying on the network to learn a constraint it can only ever approximate. It also has a statistical benefit, since it halves the number of effectively free predictions and therefore acts as a regulariser, reducing the variance of the estimate for each pair by averaging two estimates of the same quantity. The general principle, which is worth stating, is that a known invariance of the target should be built into the architecture rather than left to be learned, because learning it consumes capacity and data and still leaves residual violations.

**Grading keywords:** contact is symmetric, so asymmetry is pure error (0.75); enforcing it architecturally guarantees coherence rather than approximating it (0.5); it halves free predictions, regularising and averaging two estimates (0.5); the general principle about building in known invariances (0.25).

</details>

**Q4.** What does in silico mutagenesis reveal about CTCF, and what is the mechanism?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Inserting, deleting or inverting motifs in the input sequence and observing the change in the predicted map shows that CTCF motifs dominate the predicted boundaries, and crucially that their orientation matters: a pair of CTCF motifs pointing toward one another, that is in convergent orientation, produces a strong boundary and a corner dot indicating a loop between them, whereas inverting one of the two motifs in silico abolishes the predicted loop even though the sequence content is otherwise unchanged. This is exactly what the loop-extrusion mechanism predicts, in which the cohesin complex extrudes a loop of chromatin progressively and is stalled by CTCF only when CTCF is bound in the correct orientation relative to the approaching complex, so that only convergent pairs form stable loop anchors. The result is significant because the model was given no information about CTCF, cohesin or extrusion and was trained only to reproduce contact maps, so recovering an orientation-dependent rule constitutes evidence that the rule is genuinely encoded in the relationship between sequence and folding; the caveat is that this is evidence about what the model learned, which is informative about the biology only to the extent that the model is correct.

**Grading keywords:** CTCF motifs dominate boundaries and orientation matters, convergent pairs give boundaries and corner dots (0.75); inverting one motif abolishes the loop (0.5); loop extrusion with orientation-dependent stalling of cohesin (0.75); the model was not told about CTCF, which makes it evidence, with the caveat about model-dependence (0.5).

</details>

**Q5.** Why can't a sequence-only model predict folding in an unseen cell type?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The DNA sequence is essentially identical in every cell of an organism, so it contains no information that distinguishes one cell type from another; a function of sequence alone can therefore only produce one output per locus, and if folding differs between cell types that single output must be some compromise across the cell types in the training data. Akita handles this by being multi-task, predicting a separate map for each of five cell types from shared sequence features, which works because each output head is trained on data from a known cell type, but it provides no mechanism for producing a map for a cell type that has no head, since nothing in the input indicates which cell type is wanted. The solutions adopted by later work follow directly from this diagnosis: C.Origami supplies cell-type-specific measurements as additional inputs, namely CTCF ChIP-seq and ATAC-seq, so that the cell type enters through the data rather than through a head, which allows prediction in genuinely unseen cell types; Chiron3D instead trains a separate model per cell type. The underlying point generalises to every sequence-to-function model, including accessibility and expression predictors, which is why cell-type conditioning is a recurring design question across the course.

**Grading keywords:** sequence is the same in all cells, so it cannot encode cell type (0.75); Akita's multi-task heads work only for cell types present in training, with no input selecting a new one (0.75); C.Origami adds CTCF and ATAC inputs, Chiron3D trains per cell type (0.5); the point generalises to all sequence-to-function models (0.25).

</details>

**Q6.** Why must Hi-C evaluation be distance-stratified?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The entries of a contact map near the diagonal are both the largest and the most numerous, and their magnitude follows from chain connectivity alone, so a correlation computed over the whole matrix is dominated by agreement on something any plausible model reproduces, and can be high while the biologically interesting structure at larger separations is predicted badly. Stratifying by genomic distance, that is computing the agreement separately within each band of separations, makes performance visible where it matters and exposes the common failure of a model that captures short-range structure well and long-range structure poorly. The same reasoning motivates predicting the observed-over-expected ratio rather than raw contacts, since both the transformation and the stratified metric exist to prevent distance decay from dominating, and it motivates reporting additional structure-specific measures such as agreement of insulation scores at boundaries or recovery of called loops, since those target the specific features a user cares about rather than an average over all pairs. It is the same general lesson as scoring within-peak shape separately in accessibility models: an aggregate metric dominated by an easy sub-problem conceals failure on the hard one.

**Grading keywords:** near-diagonal entries are largest and most numerous and follow from connectivity (0.75); a whole-matrix correlation is therefore dominated by the trivial part (0.5); stratification exposes long-range failure (0.5); complement with insulation and loop-recovery metrics; the general aggregate-metric lesson (0.5).

</details>

**Q7.** What can Akita say about single-cell structure?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Nothing directly, because it is trained on population Hi-C and therefore learns to predict the average contact map over millions of cells, which is a different object from the conformation of any individual cell. The limitation is the same one that motivates CHROMATIX: a population-average pairwise map is consistent with many different distributions of single-cell structures, so three loci with high pairwise contact frequencies may form a single hub in a subset of cells or may contact pairwise in disjoint subsets, and no model trained on the average can distinguish those cases. It follows that Akita cannot address many-body contacts, cell-to-cell variability in domain boundaries, or the fraction of cells in which a given loop is present, even though its predictions are often described in language, such as a loop being present or a boundary existing, that implies a single structure. Addressing those questions requires either single-cell measurements such as Dip-C, or an inverse model that deconvolves the population map into an ensemble of conformations, with the understanding that the inversion is underdetermined.

**Grading keywords:** trained on population average, which is a different object from a single-cell conformation (0.75); the average is consistent with many single-cell distributions, with the three-locus illustration (0.75); cannot address many-body contacts, variability or loop penetrance despite single-structure language (0.5); requires single-cell assays or an underdetermined inversion (0.25).

</details>

**Q8.** Place Akita, Orca, C.Origami and Chiron3D relative to one another.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Akita is the baseline: sequence alone to a contact map, at a single scale of roughly one megabase at two-kilobase bins, multi-task over five cell types, with in silico mutagenesis revealing the convergent-CTCF rule; its two principal limitations are a single scale and the inability to generalise to unseen cell types. Orca addresses the scale limitation by predicting the whole hierarchy, from one-megabase windows at four-kilobase resolution up to whole-chromosome windows at megabase resolution, using a cascade of decoders in which a coarse prediction conditions the finer predictions nested within it, so that compartments, domains and loops come from one consistent model and the consequences of large structural variants can be read at every scale. C.Origami addresses the cell-type limitation by supplying cell-type-specific CTCF ChIP-seq and ATAC-seq alongside the sequence, which permits de novo prediction in unseen cell types and enables high-throughput in silico genetic screens that delete each element in turn and score the structural impact. Chiron3D takes a third route, predicting CTCF HiChIP maps from DNA alone but training separately per cell type and building on pretrained DNA foundation-model embeddings, with interpretation as its explicit goal, using nucleotide-level attributions and single-nucleotide edits to separate the sequence rules governing anchor strength from those governing domain stability. The recurring trade-off across the four is between generality of input, resolution and scale, and interpretability.

**Grading keywords:** Akita as single-scale sequence-only baseline with the CTCF finding and its two limitations (0.75); Orca's multiscale cascade addressing scale (0.5); C.Origami's CTCF and ATAC inputs addressing cell type, plus in silico screens (0.75); Chiron3D's per-cell-type DNA-only HiChIP model with nucleotide-level interpretation (0.5); the common trade-off (0.25).

</details>

**Q9.** A clinician asks you to predict the effect of a patient's 400 kb inversion. How do you proceed and what do you report?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** I would construct the patient's sequence by applying the inversion to the reference within a window large enough that the whole affected region and its flanks fit inside the model's receptive field, predict the contact map for both the reference and the altered sequence in a relevant cell type, and compare them, reporting the difference map together with derived summaries such as changes in insulation score at the breakpoints, loss or gain of corner dots, and whether the inversion has placed a CTCF motif in reversed orientation so that an existing loop anchor is disabled or a new one created. The biologically meaningful question is usually enhancer hijacking, so I would overlay the regulatory annotation and ask specifically whether any promoter has gained access to an enhancer previously insulated from it or lost access to one it depended on, naming the candidate genes. Several caveats must be reported explicitly. The model predicts population-average folding in the cell types it was trained on, so the relevance of the prediction depends on whether a relevant cell type is among them, and a sequence-only model cannot represent cell-type-specific chromatin state at all. A predicted structural change is not a predicted phenotype, since altered folding need not alter expression and altered expression need not cause disease. The inversion may also exceed the window or sit near its edge, in which case the prediction is unreliable and should be said to be. I would therefore present the result as a prioritised hypothesis, recommend confirmation by measurement in patient-derived cells, specifically a contact assay such as Hi-C or capture Hi-C together with expression of the candidate genes, and make clear that this analysis is not a clinical interpretation.

**Grading keywords:** build the variant sequence within the receptive field, predict reference and variant, compare maps with insulation and loop summaries (0.75); check CTCF orientation changes at breakpoints (0.5); overlay regulatory annotation and ask about enhancer hijacking, naming candidate genes (0.75); caveats, cell-type coverage, average not single cell, structure is not phenotype, window limits (0.75); recommend measurement in patient cells and disclaim clinical interpretation (0.25).

</details>

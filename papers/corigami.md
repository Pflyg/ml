# C.Origami: Cell-Type-Specific Prediction of 3D Chromatin Organisation

**Paper:** Tan, J., Shenker-Tauris, N., Rodriguez-Hernaez, J., Wang, E., Sakellaropoulos, T., Boccalatte, F., Thandapani, P., Skok, J., Aifantis, I., Fenyö, D., Xia, B. & Tsirigos, A. "Cell-type-specific prediction of 3D chromatin organization enables high-throughput in silico genetic screening." *Nature Biotechnology* 41, 1140–1150 (2023). [doi:10.1038/s41587-022-01612-8](https://doi.org/10.1038/s41587-022-01612-8) — check the Methods before quoting exact layer counts, training cell lines or screen hits.
**Lecture link:** L5 (folding). The lecture flags it as **"can be an exam paper"**. Compare [Akita](papers/akita.md) (sequence only), [Orca](papers/orca.md) (multiscale), [Chiron3D](papers/chiron3d.md) (DNA only, per cell type), [UniversalEPI](papers/universalepi.md) (DNA + ATAC), [ChromaFold](papers/chromafold.md) (scATAC only), [HiCDiffusion](papers/hicdiffusion.md) (sequence only, diffusion).
**Keywords:** Hi-C, TAD, CTCF ChIP-seq, ATAC-seq, multimodal input, modality encoders, transformer, 2 Mb window, 8,192 bp bins, 256 by 256 contact map, insulation score, observed over expected, de novo prediction, unseen cell types, in silico genetic screening, ISGS, impact score, structural variants, T-ALL, leakage concern, circularity

> **TL;DR.** Folding is cell-type-specific but DNA is not, so a sequence-only model cannot predict a cell type it never trained on. C.Origami adds **two measured cell-type tracks — CTCF ChIP-seq and ATAC-seq — alongside the sequence**, fuses them through modality-specific encoders and a transformer, and decodes a **256 × 256 contact map at 8,192 bp over a 2 Mb window**. Because the cell type now enters through the *input* rather than through an output head, the model makes **de novo predictions in unseen cell types**. And because prediction is cheap, the genome can be screened exhaustively: **in silico genetic screening** deletes each ~1 kb element in turn and ranks it by its **impact score** on the predicted map.

> **🧭 EXAM USE.** The point of C.Origami is **cell-type generalisation through cell-type-specific inputs**. Be ready to (i) explain why sequence alone cannot do it, (ii) describe the two extra input tracks and what each contributes, (iii) describe in silico genetic screening and the impact score, and (iv) raise the CTCF-input-versus-Hi-C-target circularity.

---

## 0. The paper section by section

| Paper section | What it does | Covered in |
|---|---|---|
| **Abstract / Introduction** | Hi-C is expensive and has been performed in few cell types; sequence-only predictors cannot generalise across cell types; the paper proposes multimodal inputs to achieve *de novo* cell-type-specific prediction and, from that, high-throughput in silico screening | §1 |
| **Results 1 — the model** | Multimodal architecture (sequence encoder + two genomic-feature encoders + transformer + 2D decoder); training on one cell line with held-out chromosomes; accuracy against measured Hi-C | §2–§3 |
| **Results 2 — de novo prediction in unseen cell types** | Train on one cell type, predict another whose CTCF and ATAC tracks are supplied; this is the claim that separates it from Akita and Orca | §4 |
| **Results 3 — ablation of the input modalities** | Removing CTCF or ATAC degrades prediction, establishing that both contribute and quantifying how much | §5 |
| **Results 4 — structural variants** | Predicting the architectural consequences of deletions, inversions and translocations, compared with measured maps in rearranged genomes | §6 |
| **Results 5 — in silico genetic screening** | Exhaustive ~1 kb deletion of the genome with an impact score, producing a ranked map of elements that matter for folding; applied to leukaemia | §7 |
| **Discussion** | Positions the method as replacing a Hi-C requirement with two cheaper assays, and screening as a hypothesis generator | §8 |
| **Methods** | Architecture, normalisation of inputs and target, training schedule, chromosome and cell-type splits, impact-score definition | §2–§4, §7 |

**How the Results work as an argument.** The chain is: (1) the model is accurate on held-out chromosomes within a cell type — necessary but not the point, since Akita already achieves this; (2) it is accurate in *unseen cell types* given their CTCF and ATAC tracks — this is the contribution; (3) the ablations show both tracks are used, so the generalisation is not an artefact of one of them; (4) structural-variant predictions show the model has learned something about sequence rather than only reading the input tracks, because a rearranged sequence with unchanged tracks still changes the prediction; and (5) screening is the payoff that cell-type-specific, cheap prediction makes possible. Step (4) is the one that bears on the circularity concern in §9, and the one worth examining most closely.

---

## 1. The problem (Introduction)

Sequence-only 3D models — Akita, DeepC, Orca — cannot predict folding in a cell type they were not trained on, because **the DNA sequence is identical in every cell of the organism**: nothing in the input says which cell is meant. A function of sequence alone can only produce one output per locus, so if folding differs between cell types that single output must be a compromise. Multi-task models such as Akita evade this partly by having one output head per cell type, but that works only for cell types present at training time, since nothing in the input selects a head for a new one.

Yet folding genuinely **is** cell-type-specific: the same locus forms different domains in different cells, because which CTCF sites are occupied and which regions are open both vary while the sequence does not. The information required for cell-type specificity is therefore simply **absent from a sequence-only input**, and no amount of model capacity recovers it.

**C.Origami's answer:** supply the missing information as measured tracks, so that changing the cell type changes the input.

---

## 2. Inputs → outputs (Methods)

| | Content | Contribution |
|---|---|---|
| **Input 1** | One-hot **DNA sequence**, 2 Mb × 4 | The static grammar: where the CTCF motifs are, and in what orientation |
| **Input 2** | **CTCF ChIP-seq** signal over the same window | Which of those motifs are *actually bound* in this cell type — the loop-extrusion anchors |
| **Input 3** | **ATAC-seq** signal over the same window | Which regions are open in this cell type — regulatory activity and general chromatin state |
| **Window** | **2,097,152 bp** (2 Mb) | |
| **Output** | **256 × 256** contact map at **8,192 bp** bins (2,097,152 / 8,192 = 256), as log(observed/expected) | |
| **Splits** | Held-out chromosomes, and held-out cell types | |

🧮 **Why these two tracks and not others.** Loop extrusion says domains are set by cohesin being stalled at CTCF bound in convergent orientation. The sequence tells the model where motifs *could* be bound; CTCF ChIP-seq tells it which are bound *here*. That pair is almost exactly the mechanistic input the extrusion model requires. ATAC-seq supplies the rest of the cell-type chromatin context — active promoters and enhancers, and the general openness that correlates with compartment membership — which sequence cannot indicate. With these, prediction in an **unseen cell type** becomes possible, because changing cell type changes the input rather than requiring a new output head.

🧮 **Why log(observed/expected) as the target.** Raw contact frequency is dominated by genomic separation, falling over orders of magnitude, so a model trained on it would spend most of its capacity reproducing generic polymer behaviour. Dividing by the expected frequency at each separation leaves the deviation — domains, boundaries, loops — and the logarithm compresses the remaining range so the loss is not dominated by a few very strong loops and makes enrichment and depletion symmetric about zero. The cost is that absolute contact frequency is no longer predicted.

⚖️ **The cost of the input requirement.** Two additional experiments are needed for every cell type in which a prediction is wanted, so a cell type with no data at all remains inaccessible — which includes many rare, primary and patient-derived populations that are exactly the ones of interest. The method converts "needs Hi-C" into "needs CTCF ChIP-seq and ATAC-seq": much cheaper, far less material, but not free. It also propagates input quality, since a shallow or poorly performing ChIP misleads the model in a way hard to distinguish from biology, and introduces a cross-laboratory comparability problem, because tracks generated with different protocols and depths are not on the same scale.

---

## 3. Results 1 — the architecture

Three stages, each with a reason:

**(a) Modality-specific encoders.** A 1D convolutional encoder for the sequence, and separate encoders for the two genomic-feature tracks. Separate encoders are used because the modalities are on incomparable scales and have different statistics — one-hot sequence is binary and dense, a ChIP track is a continuous, spiky coverage signal — so a shared first layer would have to serve both badly. The encoders progressively downsample until all three reach the same 8,192 bp bin resolution, at which point they can be **fused** into a single per-bin representation.

**(b) A transformer over the bins.** Attention over the 256 bins lets the representation of any bin depend on any other, with weights computed from the content rather than fixed by the architecture. This matters because the object being predicted is pairwise: whether two bins contact each other depends on what lies between them, in particular on whether there is an intervening bound CTCF site that would stop extrusion. A stack of convolutions mixes neighbours in the same way regardless of content; attention can learn "look for the nearest bound anchor in this direction", which is precisely the extrusion rule.

**(c) A 2D decoder.** The per-bin representations are combined into pairwise features — one feature vector per pair of bins — and 2D convolutions refine them into the contact map, because domains and loops are extended objects in the map rather than independent pixels.

⚖️ **Why not predict the map directly from the fused 1D representation?** Because the output is two-dimensional and the input is one-dimensional, the model needs an explicit step that forms pair features; this is the same 1D→2D transformation problem Akita solves, and the same reason a distance representation is typically supplied alongside the pair features.

---

## 4. Results 2 — de novo prediction in unseen cell types

This is the paper's central claim, and the evaluation design matters as much as the result.

The model is trained on one cell type and evaluated on a different one, with that cell type's CTCF and ATAC tracks supplied as input and its measured Hi-C used **only for scoring**; chromosomes are additionally held out so that neither the sequence nor the cell type was seen. Comparison is against Akita, DeepC and Orca, with agreement measured by distance-stratified correlation and by insulation-score agreement at boundaries.

⚖️ **The comparison that matters, and that is easy to omit.** Cell types share most of their architecture, since domains and compartments are substantially conserved, so a model that simply reproduced a generic average map would already correlate well with any cell type's measured map. The informative question is therefore not the absolute correlation in an unseen cell type but whether the model captures the **differences** between cell types — which is tested by evaluating specifically on the regions where the held-out cell type's map departs most from the training cell type's, and by comparing against the baseline of predicting the held-out map with the *training* cell type's measured map.

---

## 5. Results 3 — input ablations

Removing CTCF or ATAC from the input degrades prediction, which establishes that both contribute. This is the appropriate internal control, and it is also the first half of the answer to the circularity concern: if removing CTCF destroyed all performance, the model would be a CTCF-peak reader; if removing it changed nothing, the input would be redundant. The published ablations should be read for *how much* each removal costs and on which features, not merely that it costs something.

---

## 6. Results 4 — structural variants

Supplying a rearranged sequence — a deletion, inversion or translocation — while holding the measured tracks fixed, and comparing the predicted map with the unperturbed prediction, yields predicted consequences: boundaries lost or created at breakpoints, loops abolished where an inversion reverses a CTCF motif's orientation, and neo-domains spanning a translocation junction within which enhancers from one partner can reach promoters from the other.

🧮 **Why this result bears on circularity.** In a structural-variant prediction the cell-type tracks are unchanged and only the sequence differs, so any change in the output must come from the sequence pathway. A model that merely read CTCF peaks would predict nothing here. The force of the argument is limited by the fact that the tracks are then *inconsistent* with the altered sequence — a real rearrangement would change CTCF occupancy and accessibility too — so the prediction models only the sequence consequence, with the input tracks frozen in a state that no longer corresponds to the genome being predicted.

---

## 7. Results 5 — in silico genetic screening (ISGS)

Because prediction is fast, the model can be queried exhaustively:

1. Choose a locus and a cell type, with its measured CTCF and ATAC tracks.
2. **Delete each ~1 kb element in turn** (in silico) and re-predict the map.
3. Score the change — the **impact score** — as the magnitude of the difference between the perturbed and the unperturbed prediction, for example the change in the insulation profile or the summed difference across the map.
4. Rank elements by impact.

This produces a genome-scale map of which elements the model considers important for three-dimensional organisation, with no experiment performed, and the paper applies it to **T-cell acute lymphoblastic leukaemia** to nominate candidate regulators (check the paper for the specific hits before quoting them).

⚖️ **What ISGS is and is not.** It screens the **model's sensitivity**, not the genome. Its value depends entirely on the model being right about the elements it ranks highly, and it systematically cannot discover anything that depends on information the model never receives — a factor whose action is not reflected in CTCF occupancy or accessibility is invisible to it by construction. The screen will therefore tend to rediscover CTCF-centred architecture, which is a reason to check explicitly whether deletions of elements *without* CTCF peaks produce any predicted effect at all.

⚖️ **Why in silico deletion is not a model of a real deletion.** Removing a kilobase shortens the sequence and shifts everything downstream, bringing new sequence into the window and changing every genomic distance across the deletion; replacing it with neutral filler avoids the shift but inserts a sequence unlike anything in training. The cell-type tracks are held fixed although a real deletion would alter them nearby. And the perturbed input is out of distribution, so the network's response carries no guarantee of meaning. High-ranking elements are ranked hypotheses requiring experimental deletion with a measured contact assay and an expression read-out.

---

## 8. Discussion — where this sits

The contribution is practical as much as conceptual: it does not remove the need for experiments but moves the requirement from an expensive assay to two cheap ones, and in doing so makes exhaustive computational screening possible for the first time in this domain. Chiron3D takes a different position on the same trade-off, training per cell type from DNA alone so that the input stays purely genomic and nucleotide-level interpretation remains meaningful; UniversalEPI takes a third, using accessibility only and restricting predictions to pairs of accessible regions. The three form a trade-off triangle between the amount of cell-type data required, the breadth of what can be predicted, and how interpretable the result is as a statement about DNA.

---

## 9. The circularity concern

CTCF ChIP-seq is an **input**, and CTCF-anchored loops and boundaries are a dominant feature of the Hi-C **target**. So part of the model's accuracy may come from the input already containing much of the answer: a strong CTCF peak at a boundary indicates where that boundary is almost directly, with no sequence understanding required.

**How to address it:**
- **Ablate the inputs**: train and evaluate with sequence only, sequence + ATAC, sequence + CTCF, and all three, making the increment attributable to each explicit (the paper does some of this — §5).
- Compare against a **trivial CTCF baseline** that places boundaries at CTCF peaks with no learning at all. Any model must beat that to be doing something.
- Evaluate specifically on features **not explained by CTCF peaks**, such as domains without a clear anchor, where the sequence and accessibility contributions can be isolated.
- Check whether in silico deletions of elements **without** CTCF peaks have any predicted effect — if not, the model is a peak reader and the screen will only rediscover CTCF sites.
- Note that the **structural-variant results** are partial evidence against pure peak-reading (§6), since there the tracks are fixed and only the sequence changes.

---

## 10a. Limitations

- Needs CTCF ChIP-seq and ATAC-seq per cell type, so data-free cell types are inaccessible; input quality and cross-laboratory comparability propagate into predictions.
- The circularity concern above.
- **8,192 bp bins**: fine loops and small domains are below resolution, so an "interaction" is between bins rather than between identified elements.
- Trained on **population** Hi-C, so no single-cell or many-body statements (see [CHROMATIX](papers/chromatix.md)).
- **ISGS screens the model, not the genome**, and in silico deletion is idealised (§7).
- Predictions are of **architecture**, not of expression or phenotype: a predicted neo-domain makes contact possible, not obligatory.
- Part of the answer is supplied by measurement rather than inferred from sequence, so its predictions should not be described as showing what the DNA encodes.

---

## 10. Exam-style questions

**Q1.** Why can't sequence-only models predict folding in a new cell type?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The DNA sequence is essentially the same in every cell of an organism, so a function of sequence alone cannot distinguish one cell type from another and can only produce a single output per locus; if folding differs between cell types, as it does, that single output must be a compromise. Multi-task models such as Akita partly evade this by having a separate output head per cell type, but that works only for cell types represented in training, since nothing in the input selects a head for a cell type that does not have one. The underlying reason folding is cell-type-specific is that it depends on which CTCF sites are actually occupied and which regions are open, and both of those vary between cell types while the sequence does not, so the information required is simply absent from a sequence-only input. C.Origami's solution follows directly: supply the missing information as measured cell-type-specific tracks, namely CTCF ChIP-seq and ATAC-seq, so that changing cell type changes the input rather than requiring a new output head.

**Grading keywords:** identical sequence across cells, so cell type cannot be encoded (0.75); multi-task heads only cover trained cell types, nothing selects a new head (0.5); cell-type specificity arises from CTCF occupancy and accessibility, absent from sequence (0.75); the fix is to supply those as inputs (0.25).

</details>

**Q2.** What does each of C.Origami's three inputs contribute?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The DNA sequence supplies the static grammar, in particular where CTCF binding motifs are located and in which orientation, which is what determines where anchors can form and, under the loop-extrusion mechanism, which pairs of anchors can stall cohesin. The CTCF ChIP-seq track supplies which of those candidate motifs are actually bound in this particular cell type, which is the information that distinguishes one cell type from another and that sequence cannot provide, and it corresponds directly to the anchors the extrusion model requires. The ATAC-seq track supplies the remaining cell-type chromatin context, namely which regions are open and therefore which promoters and enhancers are active, which contributes the non-CTCF component of cell-type-specific architecture. Taken together the three inputs come close to the mechanistic ingredients of loop extrusion plus a general description of chromatin state, which is why prediction in an entirely unseen cell type becomes feasible, at the cost of requiring two additional experiments for every cell type of interest.

**Grading keywords:** sequence gives motif positions and orientations, the static grammar (0.5); CTCF ChIP-seq gives actual occupancy in this cell type, the extrusion anchors (0.75); ATAC gives the open-chromatin context and active regulatory elements (0.5); together they approximate the extrusion ingredients, enabling unseen cell types, at the cost of two assays (0.5).

</details>

**Q3.** Describe in silico genetic screening and the impact score.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because prediction is cheap once the model is trained, the model can be queried exhaustively rather than at a few chosen positions. For a given locus and cell type, with its measured CTCF and ATAC tracks, the procedure deletes each element of roughly one kilobase in turn from the input, re-predicts the contact map, and compares it with the unperturbed prediction; the impact score is the magnitude of that difference, computed for instance as the change in the insulation profile or as the summed difference over the map. Ranking elements by impact yields a genome-scale map of which sequences the model considers important for three-dimensional organisation, obtained without performing any experiment, and applied to T-cell acute lymphoblastic leukaemia the screen nominated regulators including CHD4. The essential qualification is that this screens the model's sensitivity rather than the genome: its value depends on the model being right about the elements it ranks highly, and it cannot discover anything depending on information the model never receives, so a factor whose action is not reflected in CTCF occupancy or accessibility is invisible to the screen by construction.

**Grading keywords:** exhaustive in silico deletion of ~1 kb elements with re-prediction (0.75); impact score as magnitude of the map or insulation change, used to rank (0.5); genome-scale hypothesis generation without experiments, with the T-ALL and CHD4 example (0.5); it screens the model, not the genome, and is blind to information not in the inputs (0.75).

</details>

**Q4.** State the circularity concern and how you would test for it.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** CTCF ChIP-seq is provided as an input while CTCF-anchored loops and boundaries are a dominant feature of the Hi-C target, so part of the model's apparent accuracy may come from the input already containing much of the answer: a strong CTCF peak at a boundary indicates where that boundary is almost directly, and a model could score well by reading peaks without having learned anything about sequence grammar or folding. The tests follow from stating it that way. First, an input ablation, training and evaluating with sequence only, with sequence plus ATAC, with sequence plus CTCF, and with all three, which makes the increment attributable to each input explicit. Second, comparison against a trivial baseline that places boundaries at CTCF peaks with no learning, since any model must beat that to be doing something. Third, evaluation restricted to features that CTCF peaks do not explain, such as domains without a clear anchor, where the sequence and accessibility contributions can be isolated. Fourth, examining whether in silico deletion of elements lacking CTCF peaks produces any predicted effect, because if it does not then the model is effectively a peak reader and the screen will only ever rediscover CTCF sites.

**Grading keywords:** CTCF is both input and a dominant feature of the target, so the input may contain the answer (0.75); input ablation across the four combinations (0.75); trivial CTCF-peak baseline (0.5); evaluation on non-CTCF-explained features and on deletions of non-peak elements (0.5).

</details>

**Q5.** What is the practical cost of requiring cell-type-specific inputs?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The model converts a requirement for Hi-C into a requirement for CTCF ChIP-seq and ATAC-seq, which is substantially cheaper and needs far less material, but it is not free: two experiments must be performed for every cell type in which a prediction is wanted, so a cell type with no data at all remains inaccessible, and in practice that includes many rare, primary and patient-derived populations that are exactly the ones of interest. The requirement also propagates quality problems, since a noisy, shallow or poorly performing ChIP will mislead the model in a way that is hard to distinguish from a biological result, and it introduces a comparability problem, because inputs generated in different laboratories with different protocols and depths are not on the same scale and may need normalisation before the model behaves consistently. There is a conceptual cost too, in that the model is no longer a pure statement about what sequence determines, since part of the answer is supplied by measurement; one should therefore be careful not to describe its predictions as showing what the DNA encodes. Approaches such as Chiron3D, which train per cell type from DNA alone, and UniversalEPI, which uses accessibility only, represent different positions on the same trade-off between input requirements and generality.

**Grading keywords:** turns a Hi-C requirement into two cheaper assays, but still requires data per cell type, excluding data-free populations (0.75); input quality and cross-laboratory comparability propagate into predictions (0.75); conceptual cost, part of the answer is measured rather than inferred from sequence (0.5); alternative positions on the trade-off (0.25).

</details>

**Q6.** How would you evaluate the claim of generalisation to unseen cell types?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The evaluation must hold out cell types rather than only chromosomes, so I would train on a set of cell types and test on cell types entirely absent from training, with the measured Hi-C of those cell types used only for scoring, and I would additionally hold out chromosomes within the test cell types so that neither the sequence nor the cell type was seen. Scoring should be distance-stratified, since a whole-matrix correlation is dominated by near-diagonal entries that any model reproduces, and should be accompanied by structure-specific measures such as agreement of insulation scores at boundaries and recovery of called loops. The decisive analysis is comparative rather than absolute: the prediction for an unseen cell type must be compared against predicting that cell type's map with the map of the most similar training cell type, because cell types share most of their architecture and a model that simply outputs a generic average will already correlate well; the relevant question is whether the model captures the differences between cell types, which I would test by evaluating specifically on the regions where the held-out cell type's map differs most from the training average. I would also check sensitivity to input quality by degrading the CTCF and ATAC tracks, since generalisation that collapses with slightly shallower input is not usable in practice.

**Grading keywords:** hold out whole cell types, with Hi-C used only for scoring, plus held-out chromosomes (0.75); distance-stratified scoring plus insulation and loop metrics (0.5); compare against the nearest training cell type's map as the baseline, since architecture is largely shared (0.75); evaluate on the regions that differ most; test robustness to input quality (0.5).

</details>

**Q7.** What are the limits of in silico deletion as a model of a real deletion?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** An in silico deletion is an idealised operation on the model's input, and it differs from a genomic deletion in several respects. Removing a kilobase from the input shortens the sequence and therefore shifts everything downstream, bringing new sequence into the window and changing every genomic distance across the deletion, so the perturbed input differs from the reference in more ways than the absence of the element; depending on implementation the element may instead be replaced by a neutral filler, which avoids the shift but is itself an unnatural sequence the model never saw in training. More fundamentally, the model's cell-type inputs are measurements from the unperturbed cell, so a real deletion that changed CTCF occupancy or accessibility nearby would alter those tracks too, whereas the in silico version holds them fixed and therefore models only the sequence consequence of the deletion. The perturbed input is also out of distribution, and a neural network's response to an input unlike anything in its training data carries no guarantee of meaning. Finally the output is a population-average map in one cell type, so the prediction says nothing about penetrance across cells or about downstream expression. The appropriate reading is therefore that the screen ranks hypotheses, and that high-ranking elements require experimental deletion with a measured contact assay and expression read-out before anything is claimed.

**Grading keywords:** deletion shifts coordinates and brings new sequence in, or requires unnatural filler (0.75); cell-type input tracks are held fixed although a real deletion would change them (0.75); the perturbed input is out of distribution, so the response is not guaranteed meaningful (0.5); population average, nothing about penetrance or expression; treat as ranked hypotheses (0.5).

</details>

**Q8.** Compare C.Origami's strategy with Chiron3D's and UniversalEPI's.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** All three confront the same problem, that folding is cell-type-specific while sequence is not, and they take three different positions. C.Origami supplies the cell type through measured inputs, namely CTCF ChIP-seq and ATAC-seq alongside the sequence, which permits prediction in a genuinely unseen cell type provided those two assays exist for it, and enables exhaustive in silico screening; the costs are the two assays per cell type and the circularity concern created by having CTCF as both an input and a dominant feature of the target. Chiron3D supplies the cell type through the weights instead, training a separate model per cell type on CTCF HiChIP from DNA alone, on top of pretrained DNA foundation-model embeddings, which keeps the input purely genomic and so makes nucleotide-level interpretation meaningful, at the cost of needing HiChIP data to train each cell type's model and of not generalising to a cell type without one. UniversalEPI takes a third position, using DNA plus accessibility only and restricting predictions to pairs of accessible regions, which avoids requiring a CTCF experiment and reduces the problem's size, at the cost of being unable to say anything about interactions involving regions it has excluded. The comparison is therefore a trade-off triangle between the amount of cell-type data required, the breadth of what can be predicted, and how interpretable the result is as a statement about DNA.

**Grading keywords:** states the shared problem and the three positions (0.5); C.Origami, measured inputs, unseen cell types and screening, with assay cost and circularity (0.75); Chiron3D, per-cell-type training from DNA alone enabling interpretation, needing HiChIP per cell type (0.75); UniversalEPI, DNA plus accessibility restricted to accessible pairs (0.5); the trade-off triangle (0.25).

</details>

**Q9.** Design the validation of an ISGS hit.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The claim is that deleting a specific element changes three-dimensional organisation in a specific cell type, so the validation must delete it for real and measure organisation. I would use CRISPR with paired guides to remove the element in the relevant cell type, generating clonal or pooled lines, and measure the local contact map by capture Hi-C or region capture Micro-C, which gives the resolution needed at an eight-kilobase-binned prediction's scale, comparing insulation at the predicted boundary and the presence of the predicted loop against unedited controls. Controls are essential: non-targeting guides and deletions of size-matched elements the screen ranked as low impact, which together establish the baseline effect of the editing procedure and test the screen's discrimination rather than merely its positive call; and, where the element contains a CTCF motif, a precise motif inversion as well as a deletion, since the extrusion mechanism predicts that inversion alone should abolish an orientation-dependent loop and that is a sharper test than removal. I would then connect structure to function by measuring expression of the genes in the affected domain, because a structural change without an expression consequence does not support the biological claim, and I would check whether CTCF occupancy and accessibility nearby changed, since the in silico screen held those fixed. Finally I would state the scope: a confirmed result holds for the cell type and clone tested, effect sizes matter as much as significance, and a negative result is informative about the model's ranking rather than about the element's irrelevance in other contexts.

**Grading keywords:** real CRISPR deletion in the relevant cell type with capture Hi-C or Micro-C at adequate resolution, scoring insulation and the loop (0.75); controls, non-targeting guides and size-matched low-impact elements to test discrimination (0.75); CTCF motif inversion as the sharper orientation test (0.5); expression read-out to connect structure and function, plus re-measuring CTCF and ATAC (0.5); scope and effect-size caveats (0.25).

</details>

# C.Origami: Cell-Type-Specific Prediction of 3D Chromatin Organisation

**Paper:** Tan, J., Shenker-Tauris, N., Rodriguez-Hernaez, J., Wang, E., Sakellaropoulos, T., Boccalatte, F., Thandapani, P., Skok, J., Aifantis, I., Fenyö, D., Xia, B. & Tsirigos, A. "Cell-type-specific prediction of 3D chromatin organization enables high-throughput in silico genetic screening." *Nature Biotechnology* 41, 1140–1150 (2023). [doi:10.1038/s41587-022-01612-8](https://doi.org/10.1038/s41587-022-01612-8) — check the Methods before quoting exact layer counts, training cell lines or screen hits.
**Lecture link:** L5 (folding). The lecture flags it as **"can be an exam paper"**. Compare [Akita](papers/akita.md) (sequence only), [Orca](papers/orca.md) (multiscale), [Chiron3D](papers/chiron3d.md) (DNA only, per cell type), [UniversalEPI](papers/universalepi.md) (DNA + ATAC), [ChromaFold](papers/chromafold.md) (scATAC only), [HiCDiffusion](papers/hicdiffusion.md) (sequence only, diffusion).
**Keywords:** Hi-C, TAD, CTCF ChIP-seq, ATAC-seq, multimodal input, modality encoders, transformer, 2 Mb window, 8,192 bp bins, 256 by 256 contact map, insulation score, observed over expected, de novo prediction, unseen cell types, in silico genetic screening, ISGS, impact score, structural variants, T-ALL, leakage concern, circularity

> **TL;DR.** Folding is cell-type-specific but DNA is not, so a sequence-only model cannot predict a cell type it never trained on. C.Origami adds **two measured cell-type tracks — CTCF ChIP-seq and ATAC-seq — alongside the sequence**, fuses them through modality-specific encoders and a transformer, and decodes a **256 × 256 contact map at 8,192 bp over a 2 Mb window**. Because the cell type now enters through the *input* rather than through an output head, the model makes **de novo predictions in unseen cell types**. And because prediction is cheap, the genome can be screened exhaustively: **in silico genetic screening** deletes each ~1 kb element in turn and ranks it by its **impact score** on the predicted map.

> **🧭 HOW TO USE THIS.** The point of C.Origami is **cell-type generalisation through cell-type-specific inputs**. Be ready to (i) explain why sequence alone cannot do it, (ii) describe the two extra input tracks and what each contributes, (iii) describe in silico genetic screening and the impact score, and (iv) raise the CTCF-input-versus-Hi-C-target circularity.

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

## 0b. In plain terms: what is actually being predicted

🧮 **Start with the measurement, because the output only makes sense once you know what a Hi-C map is.** Hi-C cross-links DNA that is physically close inside the nucleus, cuts, religates and sequences the junctions, so each read pair says "these two genomic positions were near each other in space." Pile up millions of read pairs and you get a **contact matrix**: bin the genome, and entry $(i,j)$ counts how often bin $i$ was found touching bin $j$.

**Two structures dominate such a matrix and are what every model is really predicting.** Along the diagonal sit **TADs** — square blocks of elevated contact, meaning a stretch of DNA that interacts with itself much more than with its neighbours, typically bounded by **CTCF** sites. Off the diagonal sit **loops** — bright dots where two distant positions touch far more than distance alone predicts, usually two CTCF sites in convergent orientation.

🧮 **Why anyone wants to predict it rather than measure it.** Three reasons, all worth understanding:

| Reason | Detail |
|---|---|
| **Cost** | A high-resolution Hi-C map takes billions of reads; it has been produced for only a modest number of cell types, while CTCF ChIP-seq and ATAC-seq are routine |
| **Counterfactuals** | You cannot measure the Hi-C map of a genome that does not exist. A model can be asked what a **deletion**, inversion or translocation would do — which is the whole basis of §6 and §7 |
| **Exhaustiveness** | Measuring the effect of every ~1 kb element on folding would mean one Hi-C experiment per element. A model does it in one pass, which is what makes **in silico genetic screening** possible at all |

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Input 1 — sequence** | **2,097,152 bp** ($2^{21}$) of one-hot DNA, i.e. a 2 Mb window |
> | **Input 2 — CTCF ChIP-seq** | A **cell-type-specific** signal track over the same window: *where the boundary protein is actually bound in this cell* |
> | **Input 3 — ATAC-seq** | A **cell-type-specific** accessibility track over the same window: *which regions are open in this cell* |
> | **Architecture** | Modality-specific encoders → fusion → transformer → 2D decoder |
> | **Output** | A **256 × 256** intra-window contact map |
> | **Bin size** | **8,192 bp**, and the arithmetic is exact: $2{,}097{,}152 / 8{,}192 = 256$, so each output pixel is one 8,192 bp bin against another, and the window is covered with no remainder |
> | **Target normalisation** | Observed/expected, so the distance decay is divided out and what is left is the *structure* rather than the trivial fact that nearby bins contact more |
> | **Training** | One cell line, held-out chromosomes; then **de novo** prediction in unseen cell types by swapping in their CTCF and ATAC tracks |

⚖️ **The one design decision that explains everything else.** The cell type enters through the **input**, not through an output head. A multi-task model with one head per cell type must have seen that cell type at training time, because nothing in the input selects a head for a new one; C.Origami's cell type is three tracks you can measure for any cell, so a new cell type is a **new input vector, not a new parameter**. This is the single most transferable idea on this page: it is the same conditioning-as-input versus indexing-in-output axis that separates [AlphaGenome 2](papers/alphagenome2.md) from [Decima](papers/decima.md), and [ChromFound](papers/scatac-foundation-models.md) from [EpiAgent](papers/scatac-foundation-models.md). **The price is that prediction now requires two wet-lab assays per cell type**, so the method does not remove experiments, it substitutes cheap ones for an expensive one (§9).

## 0c. The lineage: eight ways to predict a contact map

| Model | Input | Output | What it added | What it costs |
|---|---|---|---|---|
| **Hi-C itself** | — | Measured map | Ground truth | Billions of reads; no counterfactuals; one cell type per experiment |
| **[Akita](papers/akita.md)** (2020) | Sequence only, ~1 Mb | Contact map, **one head per cell type** | First to show folding is predictable from sequence at all | Cannot predict an unseen cell type; the heads *index* cell types rather than representing them |
| **DeepC** | Sequence only | Contact map | Transfer learning from chromatin-mark prediction | Same output-indexing limitation |
| **[Orca](papers/orca.md)** (2022) | Sequence only, up to ~256 Mb | **Multiscale** maps, 1 kb to 1 Mb | Scale: compartments *and* TADs in one framework, so chromosome-scale rearrangements become predictable | Still sequence-only, so cell-type specificity is limited to the training set |
| **C.Origami** (2023) | Sequence **+ CTCF ChIP-seq + ATAC-seq**, 2 Mb | 256 × 256 at 8,192 bp | **Cell-type specificity as input**, hence de novo prediction in unseen cell types, hence exhaustive screening | Two assays per cell type; CTCF-in/Hi-C-out circularity (§9) |
| **[ChromaFold](papers/chromafold.md)** | **scATAC only** (no CTCF ChIP-seq) | Contact map per cell type/cluster | Drops the ChIP-seq requirement, so prediction follows wherever scATAC goes — including cell types too rare for ChIP-seq | Loses the direct read-out of boundary-protein occupancy, so it must infer what C.Origami is told |
| **[UniversalEPI](papers/universalepi.md)** | Sequence + **ATAC** | Enhancer–promoter **interactions** | Minimal cell-type input: one cheap assay; targets the links that matter for expression rather than the full matrix | A narrower output than a contact map |
| **[HiCDiffusion](papers/hicdiffusion.md)** | Sequence only | Contact map, via **diffusion** | Attacks the blurriness of regression: a regression model trained with a pixel-wise loss predicts the conditional mean, which looks smooth; a generative model produces **sharp, realistic** maps | Sharpness is not accuracy, and sequence-only cell-type limits remain |
| **[Chiron3D](papers/chiron3d.md)** | DNA only, per cell type | 3D structure/contacts | A per-cell-type DNA-only route | Inherits the sequence-only identity problem |

🧮 **How to read the table as one argument.** Everything after Akita is a response to one of exactly **two** deficiencies, and saying which is the fastest way to place any new 3D-genome paper:

1. **The cell-type problem** — a sequence-only model cannot distinguish cell types, since DNA is identical in all of them. C.Origami answers it with measured tracks as input; ChromaFold answers it with a *cheaper* measured track; UniversalEPI answers it with the cheapest one and a narrower target. The trend is monotone: **each step asks for less wet-lab input while keeping cell-type specificity**, and C.Origami sits at the expensive end of that trend despite being the paper that opened it.
2. **The resolution-and-realism problem** — regression under a pixel-wise loss predicts the conditional mean and therefore blurs. Orca answers it with scale, HiCDiffusion with a generative objective.

⚖️ **And the honest comparison to make.** C.Origami versus ChromaFold is the sharpest pair, because they differ in exactly one decision: whether CTCF occupancy is **given** or **inferred**. C.Origami is given it, so its boundary predictions should be better and its circularity concern is real — CTCF is both the strongest determinant of the target and a direct input. ChromaFold must infer occupancy from accessibility, so it is weaker where that inference fails, but its claims are cleaner and its applicability is wider, since scATAC exists for cell types that will never get a CTCF ChIP-seq. **Neither dominates; which is right depends on whether the cell type of interest can be assayed at all.**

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

## 7b. The figures, panel by panel

🧮 **Why walk the figures.** The paper's argument is carried almost entirely by its figures, and each one answers a different objection. Reading them in order is reading the argument in order: *does it work → is it cell-type-specific → can it handle rearranged genomes → what is it for.*

### Figure 1 — the architecture

| Panel | What is shown | What to take from it |
|---|---|---|
| **1a** | Schematic of the network: **two 1D convolutional encoders → a transformer → a 2D convolutional decoder** | The **dimensional change** is the whole design. Inputs are 1D tracks along the genome; the output is a 2D matrix of pairwise contacts. The transformer sits at the junction, mixing information along the sequence before the decoder turns positions into **pairs** of positions |
| **1b** | The inputs (DNA sequence, CTCF ChIP-seq, ATAC-seq) and the predicted Hi-C matrix over **2 Mb windows** | This is the 🔑 I/O table in picture form. Note that the two assay tracks are drawn **alongside** the sequence — they are inputs, not conditioning labels, which is the point of the whole model |

⚖️ **The thing to notice in 1a**: there are two 1D encoders, not one. Sequence and the cell-type tracks are encoded **separately** before fusion, so the model can learn sequence grammar independently of how it reads the measured tracks.

### Figure 2 — does it work at all?

| Panel | What is plotted | Why it is there |
|---|---|---|
| **2a** | **Validation loss** for models trained on **different input combinations**; lower is better | This is the **ablation**, and it is placed first because every later claim depends on it: it shows each input contributes |
| **2b, 2c** | **Experimental vs predicted** IMR-90 Hi-C matrices on **chromosomes 2, 10, 15** | The qualitative "do they look alike" check. Held-out chromosomes, so this is not memorisation |
| **2d** | CTCF and accessibility tracks | Lets you line up a predicted boundary against the CTCF peak that presumably causes it |
| **2e** | **Insulation-score profiles**: experimental (solid) vs predicted (dotted) | **Insulation score is the key quantitative reduction** — it collapses the 2D map into a 1D track measuring how strongly each position separates its left and right neighbours, so TAD boundaries appear as minima |
| **2f** | Correlation of predicted vs experimental **insulation scores** | The scalar version of 2e |
| **2g** | **Distance-stratified correlation** against genomic distance | **The most honest panel in the figure.** Contact frequency decays steeply with distance, so a single correlation is dominated by short-range contacts that are easy. Stratifying by distance shows where performance actually holds and where it decays |
| **2h** | **Violin plot** comparing **Akita, DeepC, Orca and C.Origami** on insulation correlation | The competitive claim, against the models on the lineage table (§0c) |

🧮 **Why insulation score rather than the raw matrix.** Comparing two matrices directly is dominated by the distance-decay structure both share, so two maps can correlate at 0.9 while disagreeing about every boundary. Insulation **removes the shared structure and keeps the biology** — which is the same reasoning as evaluating perturbation models on the *delta* rather than the absolute profile ([Systema](papers/systema.md)).

### Figure 3 — is it actually cell-type-specific?

This is **the figure that matters most**, because cell-type specificity is the paper's central claim.

| Panel | What is shown | The argument it makes |
|---|---|---|
| **3a, 3b** | Experimental and predicted matrices for **IMR-90 and GM12878**, plus **difference maps**, with **arrowheads marking cell-type-specific contacts** | A model could predict both cell types well by predicting the *average* of the two. The **difference map** forecloses that: it shows what changes between cell types, and the arrowheads say the model got those changes right |
| **3c** | CTCF and ATAC tracks | The input differences that drive the output differences |
| **3d** | Experimental and predicted insulation profiles overlaid | Quantitative version of 3a–b |
| **3e** | **Matrix of correlations between predicted and experimental insulation across cell types** | **The single most important panel in the paper.** Rows are predicted cell types, columns experimental. If the model were cell-type-agnostic, every entry would be similar. The claim is that **the diagonal is highest** — each prediction matches its own cell type better than it matches others |
| **3f–3h** | Sequence-only models vs C.Origami on insulation correlation, observed/expected correlation, distance-stratified correlation, in **GM12878** | Isolates the contribution of the measured tracks — the comparison the lineage argument rests on |

⚖️ **How to read 3e sceptically.** A high diagonal is necessary but the **off-diagonal structure** is equally informative: if predictions for two similar cell types correlate highly with each other, the model may be distinguishing broad categories rather than fine cell identity. **The magnitude of the diagonal-minus-off-diagonal gap is the actual measure of cell-type specificity**, not the diagonal alone.

### Figure 4 — rearranged genomes, and the circularity answer

| Panel | What is shown | Why it matters |
|---|---|---|
| **4a** | Schematic of the **t(7;9) translocation** in **CUTLL1** cells | The test case: a real cancer rearrangement |
| **4b** | Experimental Hi-C on a **custom translocated chromosome** | Ground truth for a genome that is not the reference |
| **4c, 4d** | Predicted chromosome 7 and 9 matrices **centred on the breakpoints** | The normal structures that the translocation disrupts |
| **4e** | Predicted matrix showing a **neo-TAD** and a **stripe** marking the translocation | **The payoff.** A neo-TAD is a domain that exists only in the rearranged genome — new DNA neighbours produce a new domain. **Predicting a structure that does not exist in any training genome is the strongest possible evidence that the model uses sequence**, not just the tracks |
| **4f** | **Log-transformed fold change** between experimental and predicted matrices | Where the prediction is wrong, and by how much |
| **4g–4i** | A **500 bp deletion at a MYC CTCF site**: matrices with and without deletion, their difference, and **virtual 4C** tracks | The in silico perturbation primitive that §7's screening is built from. **Virtual 4C** takes one row of the matrix — all contacts of one anchor point — which is how a 2D prediction is turned into something comparable to a 4C experiment |

🧮 **Why Figure 4 answers the circularity concern** (§9). The worry is that the model reads its answer off the CTCF track. In 4g–4i the **sequence changes by 500 bp while the input tracks are held fixed**, and the prediction changes — so the model is demonstrably reading sequence. **This is the experiment to cite whenever the circularity objection is raised.**

### Figure 5 — in silico genetic screening

| Panel | What is shown | Reading |
|---|---|---|
| **5a** | Schematic of **impact-score calculation from in silico deletions** | Delete an element, re-predict, measure how much the map changed — that difference is the **impact score** |
| **5b** | The screening framework | Doing 5a exhaustively along the genome |
| **5c** | **GRAM, attention and impact score** tracks compared, highlighting TAD boundaries | **The interpretability comparison.** GRAM and attention are *attribution* methods — what the model looked at. Impact score is an *intervention* — what happens when you remove something. That all three highlight boundaries is reassuring, but **only the impact score is causal with respect to the model**, which is the attribution-is-not-function distinction |
| **5d** | Distribution of **normalized impact scores** across the screen | Most elements do nothing; a tail matters. Shows the screen discriminates |
| **5e** | **Heatmap, each row a 5 kb locus centred on a 1 kb impactful element**, ranked by impact | The screen's output as a ranked list |
| **5f** | **Z-scored enrichment of ATAC and ChIP signals** across four element groups, in quantiles | What the impactful elements *are*, in terms of measured signal |
| **5g** | **Genomic annotations** (TAD boundaries, promoters, enhancers) per group | What they are, in terms of annotation — the biological validation of the screen |

⚖️ **The honest reading of 5f–5g.** Finding that high-impact elements are enriched for CTCF sites and TAD boundaries is **partly a sanity check and partly circular**: CTCF is an input, so the model was told where it is. The informative part is whatever is enriched **beyond** CTCF — the groups that are impactful without an obvious CTCF explanation.

### Figure 6 — from screen to biology

| Panel | What is shown |
|---|---|
| **6a** | **Volcano plots of a CRISPR screen** in CUTLL1 and Jurkat; x-axis is **log2 fold change in guide abundance, day 4 vs day 20** — i.e. which knockouts kill cells |
| **6b** | **Overlap of hit genes** between the two cell lines |
| **6c** | Genomic tracks around **CHD4**: impact scores, CTCF, ATAC, virtual 4C |
| **6d** | Predicted matrices and their change after **in silico deletion of CHD4-insu** |
| **6e** | **Experimental Hi-C** at CHD4 — the wet-lab check on 6d |
| **6f** | **Violin plot of CHD4 expression** |
| **6g** | **Heatmap of normalized enrichment odds ratios for trans-acting regulators across cell types** |
| **6h, 6i** | **Elbow plots of regulator contribution** in CUTLL1 and Jurkat, with **CDK7 and NOTCH1** highlighted |
| **6j, 6k** | **Volcano plots of per-TAD changes after CDK7 or NOTCH1 inhibition** in CUTLL1; each dot is one TAD (**n = 3,672**) |

🧮 **The logic of Figure 6, which is the paper's strongest sequence.** 6a–6b identify genes that matter for leukaemia cell survival **experimentally**. 6c–6f connect one of them, CHD4, to a specific chromatin structure, with **6e supplying experimental Hi-C** rather than only prediction. 6g–6i move from *cis* elements to ***trans* regulators** — the proteins that collectively determine folding. 6j–6k then **inhibit those regulators in real cells and measure the consequence per TAD**.

⚖️ **That last step is what distinguishes this paper from a purely computational one.** The model generated a hypothesis about trans-regulators; the hypothesis was tested by drug inhibition and measured by Hi-C. **The in silico screen is being used as a hypothesis generator feeding a wet-lab experiment, which is the appropriate role for a predictive model** and the same conclusion drawn on [DeepSCENIC](papers/deepscenic.md) and the [ABC/CRISPRi](papers/abc-crispri.md) evidence scale.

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

## 10. Understanding questions

**Q1.** Why can't sequence-only models predict folding in a new cell type?

<details>
<summary>Show answer & key points</summary>

**Answer.** The DNA sequence is essentially the same in every cell of an organism, so a function of sequence alone cannot distinguish one cell type from another and can only produce a single output per locus; if folding differs between cell types, as it does, that single output must be a compromise. Multi-task models such as Akita partly evade this by having a separate output head per cell type, but that works only for cell types represented in training, since nothing in the input selects a head for a cell type that does not have one. The underlying reason folding is cell-type-specific is that it depends on which CTCF sites are actually occupied and which regions are open, and both of those vary between cell types while the sequence does not, so the information required is simply absent from a sequence-only input. C.Origami's solution follows directly: supply the missing information as measured cell-type-specific tracks, namely CTCF ChIP-seq and ATAC-seq, so that changing cell type changes the input rather than requiring a new output head.

**Key points:** identical sequence across cells, so cell type cannot be encoded; multi-task heads only cover trained cell types, nothing selects a new head; cell-type specificity arises from CTCF occupancy and accessibility, absent from sequence; the fix is to supply those as inputs.

</details>

**Q2.** What does each of C.Origami's three inputs contribute?

<details>
<summary>Show answer & key points</summary>

**Answer.** The DNA sequence supplies the static grammar, in particular where CTCF binding motifs are located and in which orientation, which is what determines where anchors can form and, under the loop-extrusion mechanism, which pairs of anchors can stall cohesin. The CTCF ChIP-seq track supplies which of those candidate motifs are actually bound in this particular cell type, which is the information that distinguishes one cell type from another and that sequence cannot provide, and it corresponds directly to the anchors the extrusion model requires. The ATAC-seq track supplies the remaining cell-type chromatin context, namely which regions are open and therefore which promoters and enhancers are active, which contributes the non-CTCF component of cell-type-specific architecture. Taken together the three inputs come close to the mechanistic ingredients of loop extrusion plus a general description of chromatin state, which is why prediction in an entirely unseen cell type becomes feasible, at the cost of requiring two additional experiments for every cell type of interest.

**Key points:** sequence gives motif positions and orientations, the static grammar; CTCF ChIP-seq gives actual occupancy in this cell type, the extrusion anchors; ATAC gives the open-chromatin context and active regulatory elements; together they approximate the extrusion ingredients, enabling unseen cell types, at the cost of two assays.

</details>

**Q3.** Describe in silico genetic screening and the impact score.

<details>
<summary>Show answer & key points</summary>

**Answer.** Because prediction is cheap once the model is trained, the model can be queried exhaustively rather than at a few chosen positions. For a given locus and cell type, with its measured CTCF and ATAC tracks, the procedure deletes each element of roughly one kilobase in turn from the input, re-predicts the contact map, and compares it with the unperturbed prediction; the impact score is the magnitude of that difference, computed for instance as the change in the insulation profile or as the summed difference over the map. Ranking elements by impact yields a genome-scale map of which sequences the model considers important for three-dimensional organisation, obtained without performing any experiment, and applied to T-cell acute lymphoblastic leukaemia the screen nominated regulators including CHD4. The essential qualification is that this screens the model's sensitivity rather than the genome: its value depends on the model being right about the elements it ranks highly, and it cannot discover anything depending on information the model never receives, so a factor whose action is not reflected in CTCF occupancy or accessibility is invisible to the screen by construction.

**Key points:** exhaustive in silico deletion of ~1 kb elements with re-prediction; impact score as magnitude of the map or insulation change, used to rank; genome-scale hypothesis generation without experiments, with the T-ALL and CHD4 example; it screens the model, not the genome, and is blind to information not in the inputs.

</details>

**Q4.** State the circularity concern and how you would test for it.

<details>
<summary>Show answer & key points</summary>

**Answer.** CTCF ChIP-seq is provided as an input while CTCF-anchored loops and boundaries are a dominant feature of the Hi-C target, so part of the model's apparent accuracy may come from the input already containing much of the answer: a strong CTCF peak at a boundary indicates where that boundary is almost directly, and a model could score well by reading peaks without having learned anything about sequence grammar or folding. The tests follow from stating it that way. First, an input ablation, training and evaluating with sequence only, with sequence plus ATAC, with sequence plus CTCF, and with all three, which makes the increment attributable to each input explicit. Second, comparison against a trivial baseline that places boundaries at CTCF peaks with no learning, since any model must beat that to be doing something. Third, evaluation restricted to features that CTCF peaks do not explain, such as domains without a clear anchor, where the sequence and accessibility contributions can be isolated. Fourth, examining whether in silico deletion of elements lacking CTCF peaks produces any predicted effect, because if it does not then the model is effectively a peak reader and the screen will only ever rediscover CTCF sites.

**Key points:** CTCF is both input and a dominant feature of the target, so the input may contain the answer; input ablation across the four combinations; trivial CTCF-peak baseline; evaluation on non-CTCF-explained features and on deletions of non-peak elements.

</details>

**Q5.** What is the practical cost of requiring cell-type-specific inputs?

<details>
<summary>Show answer & key points</summary>

**Answer.** The model converts a requirement for Hi-C into a requirement for CTCF ChIP-seq and ATAC-seq, which is substantially cheaper and needs far less material, but it is not free: two experiments must be performed for every cell type in which a prediction is wanted, so a cell type with no data at all remains inaccessible, and in practice that includes many rare, primary and patient-derived populations that are exactly the ones of interest. The requirement also propagates quality problems, since a noisy, shallow or poorly performing ChIP will mislead the model in a way that is hard to distinguish from a biological result, and it introduces a comparability problem, because inputs generated in different laboratories with different protocols and depths are not on the same scale and may need normalisation before the model behaves consistently. There is a conceptual cost too, in that the model is no longer a pure statement about what sequence determines, since part of the answer is supplied by measurement; one should therefore be careful not to describe its predictions as showing what the DNA encodes. Approaches such as Chiron3D, which train per cell type from DNA alone, and UniversalEPI, which uses accessibility only, represent different positions on the same trade-off between input requirements and generality.

**Key points:** turns a Hi-C requirement into two cheaper assays, but still requires data per cell type, excluding data-free populations; input quality and cross-laboratory comparability propagate into predictions; conceptual cost, part of the answer is measured rather than inferred from sequence; alternative positions on the trade-off.

</details>

**Q6.** How would you evaluate the claim of generalisation to unseen cell types?

<details>
<summary>Show answer & key points</summary>

**Answer.** The evaluation must hold out cell types rather than only chromosomes, so I would train on a set of cell types and test on cell types entirely absent from training, with the measured Hi-C of those cell types used only for scoring, and I would additionally hold out chromosomes within the test cell types so that neither the sequence nor the cell type was seen. Scoring should be distance-stratified, since a whole-matrix correlation is dominated by near-diagonal entries that any model reproduces, and should be accompanied by structure-specific measures such as agreement of insulation scores at boundaries and recovery of called loops. The decisive analysis is comparative rather than absolute: the prediction for an unseen cell type must be compared against predicting that cell type's map with the map of the most similar training cell type, because cell types share most of their architecture and a model that simply outputs a generic average will already correlate well; the relevant question is whether the model captures the differences between cell types, which I would test by evaluating specifically on the regions where the held-out cell type's map differs most from the training average. I would also check sensitivity to input quality by degrading the CTCF and ATAC tracks, since generalisation that collapses with slightly shallower input is not usable in practice.

**Key points:** hold out whole cell types, with Hi-C used only for scoring, plus held-out chromosomes; distance-stratified scoring plus insulation and loop metrics; compare against the nearest training cell type's map as the baseline, since architecture is largely shared; evaluate on the regions that differ most; test robustness to input quality.

</details>

**Q7.** What are the limits of in silico deletion as a model of a real deletion?

<details>
<summary>Show answer & key points</summary>

**Answer.** An in silico deletion is an idealised operation on the model's input, and it differs from a genomic deletion in several respects. Removing a kilobase from the input shortens the sequence and therefore shifts everything downstream, bringing new sequence into the window and changing every genomic distance across the deletion, so the perturbed input differs from the reference in more ways than the absence of the element; depending on implementation the element may instead be replaced by a neutral filler, which avoids the shift but is itself an unnatural sequence the model never saw in training. More fundamentally, the model's cell-type inputs are measurements from the unperturbed cell, so a real deletion that changed CTCF occupancy or accessibility nearby would alter those tracks too, whereas the in silico version holds them fixed and therefore models only the sequence consequence of the deletion. The perturbed input is also out of distribution, and a neural network's response to an input unlike anything in its training data carries no guarantee of meaning. Finally the output is a population-average map in one cell type, so the prediction says nothing about penetrance across cells or about downstream expression. The appropriate reading is therefore that the screen ranks hypotheses, and that high-ranking elements require experimental deletion with a measured contact assay and expression read-out before anything is claimed.

**Key points:** deletion shifts coordinates and brings new sequence in, or requires unnatural filler; cell-type input tracks are held fixed although a real deletion would change them; the perturbed input is out of distribution, so the response is not guaranteed meaningful; population average, nothing about penetrance or expression; treat as ranked hypotheses.

</details>

**Q8.** Compare C.Origami's strategy with Chiron3D's and UniversalEPI's.

<details>
<summary>Show answer & key points</summary>

**Answer.** All three confront the same problem, that folding is cell-type-specific while sequence is not, and they take three different positions. C.Origami supplies the cell type through measured inputs, namely CTCF ChIP-seq and ATAC-seq alongside the sequence, which permits prediction in a genuinely unseen cell type provided those two assays exist for it, and enables exhaustive in silico screening; the costs are the two assays per cell type and the circularity concern created by having CTCF as both an input and a dominant feature of the target. Chiron3D supplies the cell type through the weights instead, training a separate model per cell type on CTCF HiChIP from DNA alone, on top of pretrained DNA foundation-model embeddings, which keeps the input purely genomic and so makes nucleotide-level interpretation meaningful, at the cost of needing HiChIP data to train each cell type's model and of not generalising to a cell type without one. UniversalEPI takes a third position, using DNA plus accessibility only and restricting predictions to pairs of accessible regions, which avoids requiring a CTCF experiment and reduces the problem's size, at the cost of being unable to say anything about interactions involving regions it has excluded. The comparison is therefore a trade-off triangle between the amount of cell-type data required, the breadth of what can be predicted, and how interpretable the result is as a statement about DNA.

**Key points:** states the shared problem and the three positions; C.Origami, measured inputs, unseen cell types and screening, with assay cost and circularity; Chiron3D, per-cell-type training from DNA alone enabling interpretation, needing HiChIP per cell type; UniversalEPI, DNA plus accessibility restricted to accessible pairs; the trade-off triangle.

</details>

**Q9.** Design the validation of an ISGS hit.

<details>
<summary>Show answer & key points</summary>

**Answer.** The claim is that deleting a specific element changes three-dimensional organisation in a specific cell type, so the validation must delete it for real and measure organisation. I would use CRISPR with paired guides to remove the element in the relevant cell type, generating clonal or pooled lines, and measure the local contact map by capture Hi-C or region capture Micro-C, which gives the resolution needed at an eight-kilobase-binned prediction's scale, comparing insulation at the predicted boundary and the presence of the predicted loop against unedited controls. Controls are essential: non-targeting guides and deletions of size-matched elements the screen ranked as low impact, which together establish the baseline effect of the editing procedure and test the screen's discrimination rather than merely its positive call; and, where the element contains a CTCF motif, a precise motif inversion as well as a deletion, since the extrusion mechanism predicts that inversion alone should abolish an orientation-dependent loop and that is a sharper test than removal. I would then connect structure to function by measuring expression of the genes in the affected domain, because a structural change without an expression consequence does not support the biological claim, and I would check whether CTCF occupancy and accessibility nearby changed, since the in silico screen held those fixed. Finally I would state the scope: a confirmed result holds for the cell type and clone tested, effect sizes matter as much as significance, and a negative result is informative about the model's ranking rather than about the element's irrelevance in other contexts.

**Key points:** real CRISPR deletion in the relevant cell type with capture Hi-C or Micro-C at adequate resolution, scoring insulation and the loop; controls, non-targeting guides and size-matched low-impact elements to test discrimination; CTCF motif inversion as the sharper orientation test; expression read-out to connect structure and function, plus re-measuring CTCF and ATAC; scope and effect-size caveats.

</details>

**Q10.** What is a Hi-C contact map, and why predict one instead of measuring it?

<details>
<summary>Show answer & key points</summary>

**Answer.** Hi-C cross-links DNA segments that are physically close inside the nucleus, then cuts, religates and sequences the junctions, so each read pair reports that two genomic positions were adjacent in space. Aggregating millions of read pairs and binning the genome gives a contact matrix whose entry at row i and column j counts how often bin i was found in contact with bin j. Two structures dominate such a matrix and are what models are effectively predicting: topologically associating domains, which appear as square blocks of elevated contact along the diagonal where a stretch of DNA interacts with itself far more than with its neighbours and which are typically bounded by CTCF sites, and loops, which appear as bright off-diagonal dots where two distant positions touch much more than their separation alone would predict, usually two CTCF sites in convergent orientation. There are three reasons to predict rather than measure. The first is cost, since a high-resolution map requires billions of reads and has therefore been produced for only a modest number of cell types, whereas CTCF ChIP-seq and ATAC-seq are routine. The second, and the more interesting one, is that a model can answer counterfactual questions that no experiment can, because the Hi-C map of a genome that does not exist cannot be measured, and asking what a deletion, inversion or translocation would do to folding is exactly what the structural-variant and screening results rest on. The third is exhaustiveness, since measuring the contribution of every roughly one-kilobase element would require one Hi-C experiment per element, whereas a model evaluates all of them in a single pass, which is the only reason in silico genetic screening is possible at all. A necessary caveat is that the target is normalised as observed over expected, so what the model predicts is structure with the distance decay divided out, not raw contact frequency.

**Key points:** Hi-C cross-links spatially proximal DNA and sequences junctions, giving a binned contact matrix; TADs as diagonal blocks bounded by CTCF, loops as off-diagonal dots from convergent CTCF; cost, with Hi-C scarce and CTCF/ATAC routine; counterfactuals, which no experiment can provide, underpinning SV prediction and screening; exhaustiveness, one pass versus one experiment per element; observed-over-expected normalisation.

</details>

**Q11.** Why does 2,097,152 divided by 8,192 equal 256, and why does that matter?

<details>
<summary>Show answer & key points</summary>

**Answer.** The input window is two to the twenty-first base pairs, which is 2,097,152, roughly two megabases, and the output bin size is two to the thirteenth base pairs, which is 8,192; dividing gives two to the eighth, which is 256, so the output is a 256 by 256 matrix. The arithmetic matters for three reasons. First, it shows the window is tiled exactly with no remainder and no padding, so every output pixel corresponds to one 8,192 base-pair bin against another and the map covers the whole input window, which means a predicted contact at pixel position i, j can be translated back to genomic coordinates without ambiguity. Second, it fixes what the model can and cannot see: because contacts are only predicted within a single window, interactions spanning more than about two megabases are outside the model's scope entirely, which is the structural reason C.Origami cannot address compartments or chromosome-scale rearrangements and why Orca, with windows up to roughly 256 megabases, is the model to reach for when the question concerns those scales. Third, it makes explicit the central resolution trade-off, since for a fixed output matrix size the window length and the bin size are inversely coupled: widening the window at a fixed 256 by 256 output coarsens every bin, so longer-range context is bought with the loss of fine structure such as individual loops, while finer bins at a fixed output size shrink the window and discard distal context. The powers of two are not biologically meaningful; they are chosen so that repeated halving in a convolutional encoder and repeated doubling in the decoder divide evenly, which is an implementation convenience rather than a claim about chromatin.

**Key points:** states 2^21 / 2^13 = 2^8 = 256 and identifies the window, bin size and matrix; exact tiling with no remainder, so pixels map back to coordinates unambiguously; contacts beyond ~2 Mb are out of scope, hence no compartments, with Orca as the contrast; the inverse coupling of window and bin size at fixed output size, as a resolution trade-off; powers of two are an encoder/decoder convenience, not biology.

</details>

**Q12.** Place C.Origami in the lineage of contact-map predictors and say what each step responded to.

<details>
<summary>Show answer & key points</summary>

**Answer.** Akita established that folding is predictable from sequence at all, producing a contact map with one output head per cell type; that design indexes cell types rather than representing them, so an unseen cell type has no head and cannot be predicted. Everything afterwards responds to one of exactly two deficiencies. The first is the cell-type problem, namely that DNA is identical in every cell so a sequence-only input cannot say which cell is meant. C.Origami answers it by supplying cell-type identity as measured input, specifically CTCF ChIP-seq and ATAC-seq alongside the sequence, so that a new cell type is a new input vector rather than a new parameter, which is what makes de novo prediction in unseen cell types possible and in turn makes exhaustive screening possible. ChromaFold answers the same problem more cheaply, using single-cell ATAC alone and dropping the ChIP-seq requirement, so prediction follows wherever scATAC goes including cell types too rare for ChIP-seq, at the price of having to infer boundary-protein occupancy instead of being told it. UniversalEPI goes further in the same direction, using sequence plus ATAC and targeting enhancer-promoter interactions rather than the full matrix, trading output breadth for the cheapest possible cell-type input. The trend across these is monotone: each step asks for less wet-lab input while preserving cell-type specificity, which places C.Origami at the expensive end of a trend it itself opened. The second deficiency is resolution and realism, since regression trained with a pixel-wise loss predicts the conditional mean and therefore produces blurred maps; Orca responds with scale, covering one kilobase to one megabase and windows up to roughly 256 megabases so that compartments and chromosome-scale rearrangements come into range, while HiCDiffusion responds with a generative diffusion objective that yields sharp realistic maps, with the caveat that sharpness is not accuracy and a sharp wrong map can be more misleading than a blurred one.

**Key points:** Akita first showed sequence predicts folding, with per-cell-type heads that index rather than represent; the cell-type problem, answered by C.Origami with tracks as input so a new cell type is a new input vector; ChromaFold drops ChIP-seq for scATAC, inferring occupancy; UniversalEPI uses ATAC only with a narrower target; the monotone trend toward less wet-lab input, placing C.Origami at the expensive end; the resolution/realism axis, with Orca's scale and HiCDiffusion's diffusion, and sharpness not being accuracy.

</details>

**Q13.** C.Origami or ChromaFold? Argue it properly.

<details>
<summary>Show answer & key points</summary>

**Answer.** This is the sharpest pair in the area because the two differ in essentially one decision: whether CTCF occupancy is given to the model or inferred by it. C.Origami receives CTCF ChIP-seq directly as an input track, so it is told where the principal determinant of domain boundaries is actually bound in this cell, and its boundary predictions should therefore be better. The cost is twofold. There is a circularity concern, because CTCF binding is simultaneously the strongest determinant of the Hi-C target and a direct input, so part of the apparent prediction may be a re-description of the input rather than inference from sequence; the result that bears on this is the structural-variant experiment, where a rearranged sequence with unchanged tracks still changes the prediction, which shows the model is not purely reading the tracks. And there is an applicability cost, since a CTCF ChIP-seq requires enough material and a working antibody, which many cell types of interest, particularly rare primary populations, will never have. ChromaFold must infer occupancy from accessibility, so it is weaker precisely where that inference fails, for instance where a site is accessible but unbound or bound without being broadly accessible, but its claims are cleaner because no component of the target is handed to it as input, and its applicability is far wider because single-cell ATAC exists for populations that will never be ChIP-seq'd. Neither dominates. The decision rule is the availability of the assay: if the cell type can be ChIP-seq'd and boundary accuracy is what matters, use C.Origami; if the cell type is rare, or the question is comparative across many populations from a single scATAC experiment, use ChromaFold. A useful check for any claimed advantage is to run both on the same cell types and ask whether the gap is concentrated at CTCF-bound boundaries, since if it is, the gap measures the value of the extra assay rather than a better model.

**Key points:** the pair differs in one decision, CTCF occupancy given versus inferred; C.Origami's advantage at boundaries, with the circularity concern since CTCF is both determinant and input; the SV result as the evidence bearing on circularity; ChromaFold's cleaner claims and wider applicability via scATAC, weak where occupancy inference fails; neither dominates, with assay availability as the decision rule and the boundary-localised gap as the diagnostic test.

</details>

**Q14.** Walk through what Figure 1 shows and why the architecture has that shape.

<details>
<summary>Show answer & key points</summary>

**Answer.** Panel a is a schematic of the network, showing two one-dimensional convolutional encoders feeding a transformer which feeds a two-dimensional convolutional decoder, and panel b shows the inputs, namely DNA sequence, CTCF ChIP-seq and ATAC-seq, together with the predicted Hi-C matrix over two-megabase windows. The shape of the architecture follows from a dimensional change that the task requires: the inputs are one-dimensional tracks running along the genome, while the output is a two-dimensional matrix of contacts between pairs of positions, so something must convert positions into pairs of positions. The one-dimensional encoders compress the sequence and the assay tracks along the genomic axis, the transformer mixes information across positions so that each position's representation is informed by distant ones, which is necessary because whether two loci contact depends on what lies between them, and the two-dimensional decoder then produces the pairwise output. A detail worth noticing in panel a is that there are two separate one-dimensional encoders rather than one, so sequence and the cell-type-specific tracks are encoded independently before fusion, which lets the model learn sequence grammar separately from how it reads measured signal rather than forcing a single shared representation on two very different kinds of input. Panel b is effectively the input-output specification in picture form, and the important thing to observe there is that the two assay tracks are drawn alongside the sequence as inputs rather than appearing as labels or output heads, which is the design decision the entire paper rests on.

**Key points:** panel a shows two 1D convolutional encoders, a transformer and a 2D convolutional decoder, panel b the three inputs and the 2 Mb predicted matrix; the architecture follows from converting 1D tracks into a 2D pairwise output; the transformer mixes across positions because contact depends on intervening sequence; two separate encoders let sequence grammar be learned independently of track reading; panel b shows the assay tracks as inputs rather than labels or heads, which is the paper's central design decision.

</details>

**Q15.** Why does the paper evaluate on insulation score rather than on the matrix directly, and what does the distance-stratified panel add?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because a direct correlation between two contact matrices is dominated by the structure they necessarily share, namely the steep decay of contact frequency with genomic distance, which is a physical property of polymers rather than anything cell-type-specific. Two maps can therefore correlate very highly while disagreeing about every domain boundary, so a high matrix correlation is close to uninformative. The insulation score collapses the two-dimensional map into a one-dimensional track measuring, at each position, how strongly that position separates contacts on its left from those on its right, so topologically associating domain boundaries appear as minima. Comparing insulation profiles removes the shared distance-decay structure and retains the biology, which is the same reasoning that leads perturbation benchmarks to evaluate on the change from control rather than on absolute profiles. The distance-stratified correlation panel adds the complementary information that a single scalar hides. Because short-range contacts are both the most frequent and the easiest to predict, any pooled correlation is dominated by them, so a model could score well while failing entirely at the longer ranges where domains and loops live. Plotting correlation against genomic distance shows where performance actually holds and where it decays, which is the honest presentation and allows a reader to see the effective range of the model rather than taking a single number on trust. Together the two panels convert an impressive-looking aggregate into a statement about what the model gets right and at what scale.

**Key points:** matrix correlation is dominated by shared distance decay, a polymer property, so maps can correlate while disagreeing on every boundary; insulation collapses the map to a 1D track where boundaries are minima, removing shared structure and keeping biology, paralleling delta evaluation in perturbation benchmarks; distance stratification exposes what a pooled correlation hides, since short-range contacts are frequent and easy; it shows the model's effective range rather than a single trusted number.

</details>

**Q16.** Figure 3e is a cell-type-by-cell-type correlation matrix. Why is it the most important panel, and how would you read it sceptically?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because cell-type specificity is the paper's central claim and this panel is the only one that tests it directly rather than by example. Its rows are predicted cell types and its columns experimental ones, with each entry the correlation between a prediction and a measurement, so a model that was effectively cell-type-agnostic, predicting something like the average across cell types, would produce a matrix whose entries were all similar, since its single prediction would match every cell type about equally well. The claim is that the diagonal is highest, meaning each prediction matches its own cell type better than any other, which is exactly what agnosticism would fail to produce. This is the quantitative counterpart to the difference maps in panels a and b, where arrowheads mark contacts that differ between cell types and the model is shown to capture those differences rather than their average. Reading it sceptically means attending to the off-diagonal structure rather than the diagonal alone. If predictions for two similar cell types correlate highly with each other's measurements, the model may be distinguishing broad categories such as lymphoid versus fibroblast while being insensitive to finer distinctions, which would matter for any application comparing related cell states. The actual measure of specificity is therefore the gap between the diagonal and the off-diagonal entries, not the diagonal's absolute value, and that gap should be reported as a number rather than left to visual impression. A further question worth asking is how many and how similar the cell types are, since a panel containing only very different cell types makes the diagonal easy.

**Key points:** it tests the central cell-type-specificity claim directly rather than by example; rows predicted, columns experimental, with an agnostic model giving uniformly similar entries since one prediction matches all equally; the claimed high diagonal is what agnosticism cannot produce; it quantifies what the difference maps and arrowheads show qualitatively; sceptical reading attends to off-diagonal structure, since high cross-correlation among similar types means only broad categories are distinguished; the diagonal-minus-off-diagonal gap is the real measure, and cell-type similarity determines difficulty.

</details>

**Q17.** How do Figures 4 and 5 together answer the circularity concern and set up the screen?

<details>
<summary>Show answer & key points</summary>

**Answer.** The circularity concern is that CTCF binding is both the strongest determinant of domain boundaries and a direct input, so the model might be reading its answer off the CTCF track rather than learning anything from sequence. Figure 4 answers it with an intervention on the input the concern does not cover. In panels g to i a five-hundred-base-pair deletion is made at a CTCF site near MYC and the prediction changes, while in panel e a translocation produces a predicted neo-TAD, a domain existing only in the rearranged genome. In both cases the sequence changes while the measured tracks are what they are for the unmodified genome, so a model merely transcribing the CTCF track could not produce a changed or novel structure; predicting a domain that exists in no training genome is the strongest available evidence that sequence is genuinely being used. Panels g to i also introduce the primitive that Figure 5 scales up: delete something, re-predict, and compare. Figure 5 makes that exhaustive, with panel a showing how an impact score is computed from an in silico deletion and panel b the screening framework, so the screen is Figure 4's perturbation applied systematically along the genome. Panel c is conceptually important because it compares impact scores against attribution methods, gradient-based and attention; attributions report what the model attended to while the impact score reports what happens when an element is removed, so only the latter is causal with respect to the model, which is the attribution-is-not-function distinction. The honest caveat is that finding high-impact elements enriched for CTCF is partly circular since CTCF is an input, so the informative result is whatever is impactful without a CTCF explanation.

**Key points:** the concern is that CTCF is both determinant and input; Figure 4 intervenes on sequence while tracks stay fixed, via a 500 bp deletion and a translocation producing a neo-TAD absent from any training genome; that is the strongest evidence sequence is used; panels g–i introduce delete-and-re-predict, which Figure 5 scales exhaustively into impact scores; panel c contrasts attribution methods with intervention, where only impact is causal with respect to the model; CTCF enrichment among high-impact elements is partly circular, so non-CTCF-explained elements are informative.

</details>

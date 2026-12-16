# Orca: Multiscale Sequence-to-Structure Prediction of the 3D Genome

**Paper:** Zhou, J. "Sequence-based modeling of three-dimensional genome architecture from kilobase to chromosome scale." *Nature Genetics* 54, 725–734 (2022). [doi:10.1038/s41588-022-01065-4](https://doi.org/10.1038/s41588-022-01065-4) — check the Methods before quoting exact layer counts, window sizes or held-out chromosomes.
**Lecture link:** L5 (folding). Baseline in [C.Origami](papers/corigami.md); compare [Akita](papers/akita.md) (single 1 Mb scale), [DeepC](papers/deepc.md), [Chiron3D](papers/chiron3d.md), and AlphaGenome's contact head.
**Keywords:** Hi-C, Micro-C, multiscale prediction, cascading decoder, hierarchical zoom, 1 Mb to 256 Mb, 4 kb to 1 Mb resolution, A/B compartments, TADs, loops, structural variants, deletions, inversions, translocations, neo-TAD, enhancer hijacking, in silico mutagenesis, H1-hESC, HFF, disease rearrangements, coarse-to-fine conditioning

> **TL;DR.** Akita predicts one window at one resolution. Orca predicts **the whole hierarchy**: contact maps from **1 Mb windows at 4 kb resolution up to 256 Mb windows at 1 Mb resolution**, using a **cascade of decoders** in which a coarse prediction conditions the finer predictions inside it. One sequence encoder serves all scales, so compartments, TADs and loops are predicted by a single consistent model, and the effects of **large structural variants** can be read off at every scale at once.

> **🧭 EXAM USE.** Orca's one idea is the **cascading decoder**: a coarse prediction conditions the finer predictions nested inside it, so one model covers kilobase loops *and* chromosome-scale compartments consistently. Know why consistency across scales matters, why memory forces the hierarchy, and why this makes large structural variants tractable.

---

## 0. The paper section by section

| Paper section | What it does |
|---|---|
| **Abstract / Introduction** | Frames the problem: genome architecture is organised hierarchically from loops to compartments, but sequence-based models operate at one fixed window and resolution, so no model could relate the scales to one another |
| **Results 1 — the multiscale model** | Describes the shared sequence encoder and the cascade of decoders, and benchmarks predicted maps against measured Micro-C/Hi-C at every scale |
| **Results 2 — what is predicted at each scale** | Shows that compartments, domains and loops are each recovered, by the same model, and that the coarse and fine predictions agree |
| **Results 3 — sequence determinants** | In silico mutagenesis and motif analysis: CTCF and its orientation at fine scales, sequence composition at compartment scales |
| **Results 4 — structural variants** | Predicts the architectural consequences of deletions, inversions, duplications and translocations, including known disease rearrangements, and reads them at every scale simultaneously |
| **Discussion** | Positions multiscale prediction as the prerequisite for reasoning about large variants, and notes the sequence-only cell-type limitation |
| **Methods** | Encoder and decoder architecture, training data (H1-hESC and HFF), target normalisation, chromosome hold-outs, evaluation metrics |

---

## 1. Why one scale is not enough (Introduction)

Genome architecture is **hierarchical**, and the levels are genuinely different objects rather than the same object at different magnifications:

| Scale | Feature | Resolution needed | What determines it |
|---|---|---|---|
| ~10–100 kb | Loops, CTCF anchors | kilobases | Convergent CTCF motifs, cohesin extrusion |
| ~0.1–1 Mb | TADs / domains | tens of kilobases | Boundary elements, insulation |
| ~1–10 Mb | Sub-compartments | hundreds of kilobases | Chromatin state, replication timing |
| 10–250 Mb | **A/B compartments**, whole chromosome | megabases | Phase separation of active and inactive chromatin; correlates with GC content and gene density |

A model with a fixed window and bin size can only represent features whose size falls between its resolution and its window. Akita's 1 Mb window at 2,048 bp bins therefore covers loops and domains and places compartments and chromosome-scale organisation entirely outside its field of view.

**Why not just run several models?** Separate models at separate scales produce **mutually unconstrained** predictions: a boundary may appear in the fine model and be absent from the coarse one, with no principled way to reconcile them, and no single model can answer a question that spans scales — such as what a multi-megabase rearrangement does to kilobase-scale loops.

🧮 **Why memory forces the hierarchy rather than a single large fine model.** A contact map over $n$ bins has $n^2$ entries. Predicting a 256 Mb region at 4 kb bins would require $(6.4\times10^4)^2 \approx 4\times10^9$ outputs — infeasible to store, let alone train on, and most of those entries would be near-zero long-range contacts carrying almost no information. The hierarchy is the way out: predict **few bins over a large span**, then **many bins over a small span**, nesting the latter inside the former. This is the same reasoning that produces the resolution-versus-context frontier across all the sequence-to-function models, applied to a two-dimensional output.

---

## 2. Results 1 — the architecture

### The shared encoder
One **sequence encoder** processes the input and produces representations at **multiple resolutions**, by progressively downsampling: early layers retain fine positional detail, later layers summarise ever-larger spans. A single encoder serving all scales is what makes the predictions mutually consistent — every level reads from the same representation of the same sequence.

### The cascade of decoders
1. The **coarsest decoder** predicts the contact map for the largest window — up to roughly **256 Mb** — at the coarsest bin size, around **1 Mb**.
2. The next decoder predicts a **sub-window** of that region at finer resolution, **conditioned on the coarse prediction for that region**.
3. This repeats through successive levels down to **1 Mb windows at 4 kb resolution**.

⚖️ **What conditioning buys, stated precisely.** A 1 Mb window cannot see whether it sits in an active A compartment or an inactive B compartment, nor how the surrounding tens of megabases are organised — yet those facts strongly influence local contact frequencies, because contact probability between two loci depends on the compartment they share as well as on the elements between them. Conditioning the fine prediction on the coarse one supplies exactly that context. Symmetrically, the coarse prediction is not free to contradict the fine structure nested within it. The result is **one consistent hierarchy** rather than a set of independent guesses about the same locus.

⚖️ **What conditioning risks.** The mirror image: an error in a coarse prediction is inherited by every finer prediction within it, so a mistaken compartment assignment can corrupt all the domain and loop predictions in that region. Independent models would at least fail independently, and their disagreement would be visible as a diagnostic — a signal the cascade deliberately suppresses. The practical consequence is that the coarse levels deserve the most scrutiny, and errors should be reported per scale rather than in aggregate.

### Targets and training
Trained on **H1 human embryonic stem cells** and **human foreskin fibroblasts (HFF)** Micro-C and Hi-C, with the target transformed to remove distance decay (as in Akita, where the raw frequency would otherwise dominate the loss with generic polymer behaviour) and with held-out chromosomes for evaluation.

---

## 3. Results 2 — what is recovered at each scale

The paper reports agreement with held-out measured maps **at every scale**, and shows that each feature class is recovered by the same model: A/B compartment assignment at the coarsest levels, TAD boundaries and insulation in the middle, and individual loops at 4 kb resolution.

⚖️ **Why coarse scales must be evaluated carefully.** Contact frequency falls steeply with separation, so the number of read pairs supporting any individual entry at tens of megabases of separation is small even in a deeply sequenced experiment; the measured map serving as ground truth is therefore itself noisy exactly where the model is most novel, and achievable agreement is bounded by that noise rather than by the model. A whole-matrix correlation conceals this entirely, being dominated by the abundant near-diagonal entries, which is why **distance-stratified** evaluation is essential and why agreement should additionally be reported per feature class — compartment assignment, boundary insulation, loop recovery — since those are what a reader actually uses.

🧮 **A subtler caution at the coarsest scale.** Most of the structure there is the A/B compartment pattern, which correlates strongly with simple sequence features such as GC content and gene density. A high correlation at 1 Mb bins may therefore reflect a relatively easy regression on composition rather than an understanding of folding, so the appropriate control is a baseline built from GC content and gene density alone.

---

## 4. Results 3 — sequence determinants

In silico mutagenesis — inserting, deleting or inverting sequence in the input and observing the change in the predicted maps — reproduces the **convergent CTCF rule** at fine scales: boundaries and corner-dot loops depend on CTCF motifs pointing toward one another, consistent with cohesin being stalled by CTCF bound in the correct orientation, and inverting one motif abolishes the predicted loop. At coarse scales the determinants are compositional rather than motif-based, which matches the different physics of compartmentalisation.

⚖️ Attribution-style analyses in 3D models are known to be unstable to window shifts and random seeds, so any feature interpreted should first be shown to be stable across offsets and seeds, and confirmed by explicit mutagenesis rather than by a gradient proxy.

---

## 5. Results 4 — structural variants

Because every scale comes from the same model, the consequences of a **large structural variant** can be read off at all scales at once from a single altered sequence:

| Variant | What Orca shows |
|---|---|
| **Deletion** | Loss of intervening domains; fusion of flanking domains; shifted boundaries |
| **Inversion** | Reversal of CTCF orientations, abolishing some loops and creating others; new boundaries at the breakpoints |
| **Duplication** | Additional copies of domain structure; possible new boundary configurations |
| **Translocation** | A **neo-TAD** spanning the junction, within which enhancers from one partner gain access to promoters from the other — the structural substrate of **enhancer hijacking** |

The paper assesses this by predicting the architectural consequences of **known disease rearrangements** and comparing them with published measurements. A single-scale model cannot do this properly for a multi-megabase rearrangement, because the variant does not fit inside its window and its effects are felt at several scales simultaneously — a rearrangement can move a region into a different compartment while also destroying and creating individual loops.

⚖️ **What a neo-TAD prediction does and does not license.** It yields a concrete, testable list of candidate enhancer–promoter pairs. It does **not** establish that any gene's expression changes: a shared domain makes contact possible rather than obligatory, and activation additionally requires the enhancer to be active in the relevant cell type and the promoter to be responsive, neither of which the model assesses. The rearranged sequence is also outside the training distribution, so the confidence of the prediction is unquantified.

---

## 6. Limitations

- **Sequence-only**, so the same cell-type problem as Akita: the sequence is identical in every cell, so predictions are for the cell types trained on, and a new cell type requires a cell-type input (C.Origami's CTCF and ATAC tracks) or per-cell-type training (Chiron3D).
- Only **two cell types** in training (H1-hESC and HFF), both unusual — one pluripotent, one a fibroblast line — which limits what cell-type-specific architecture can be learned and what the predictions mean for any other cell type. Shared architecture, which is large, will be learned well; the cell-type-specific component, which is what differential questions need, will not.
- **Population-average** Hi-C/Micro-C, so no single-cell or many-body statements (see [CHROMATIX](papers/chromatix.md) for why a population-average pairwise map is consistent with many single-cell ensembles).
- Coarse scales are evaluated against data that are themselves sparse at those separations, so the reference is noisy where the model is most novel.
- **Errors propagate down the cascade** — the price of the consistency it buys.
- Structural-variant predictions are of **architecture**, not of expression or phenotype, and the altered sequence is out of distribution.
- Inherits Hi-C's biases: restriction-site density, mappability, copy number and normalisation choices.

---

## 6. Exam-style questions

**Q1.** Why is a single-scale model insufficient for genome architecture?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Genome organisation is hierarchical, spanning loops of tens of kilobases, domains of hundreds of kilobases, sub-compartments of several megabases and A/B compartments extending over whole chromosomes, and these are genuinely different features rather than the same feature viewed at different magnifications. A model with a fixed window and a fixed bin size can only represent features whose size lies between its resolution and its window, so Akita's one-megabase window at two-kilobase bins covers loops and domains but places compartments and chromosome-scale organisation entirely outside its field of view. The obvious remedy of running separate models at separate scales fails because their predictions are mutually unconstrained, so a boundary may appear in the fine model and be absent from the coarse one with no principled way to reconcile the two, and because no single model can then answer a question that spans scales, such as the effect of a multi-megabase rearrangement on kilobase-scale loops. The reason one model cannot simply be made large and fine at once is that a contact map over n bins has n squared entries, so a two-hundred-and-fifty-six-megabase region at four-kilobase resolution would require billions of outputs.

**Grading keywords:** architecture is hierarchical across named scales, which are different features (0.75); a fixed window and bin size cover only an intermediate range, leaving compartments out (0.5); separate models are mutually inconsistent and cannot answer cross-scale questions (0.75); quadratic output growth makes a single large fine map infeasible (0.5).

</details>

**Q2.** Describe the cascading decoder.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A single sequence encoder processes the input and produces representations at multiple resolutions, and a series of decoders then reads from it in a coarse-to-fine order. The coarsest decoder predicts the contact map for the largest window, up to around two hundred and fifty-six megabases, at the coarsest bin size of roughly one megabase. The next decoder predicts a sub-window of that region at a finer resolution, and crucially it is conditioned on the coarse prediction for that region, so the finer map is produced in the context of the structure already predicted around and above it. This repeats through successive levels down to one-megabase windows at four-kilobase resolution. Because every level derives from the same encoder and each finer level is conditioned on the coarser one, the outputs constitute a single consistent hierarchy, in which the fine prediction inherits context such as compartment membership that a one-megabase window could not see for itself, and the coarse prediction is not free to contradict the structure nested within it.

**Grading keywords:** one shared encoder producing multi-resolution representations (0.5); coarsest decoder predicts the largest window at the coarsest bins (0.5); each finer decoder predicts a sub-window conditioned on the coarse prediction, repeating to 1 Mb at 4 kb (0.75); the result is a single consistent hierarchy with context inherited downward and no contradiction upward (0.5).

</details>

**Q3.** What does coarse-to-fine conditioning buy, and what does it risk?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It buys context and consistency. A one-megabase window cannot see whether it lies in an active A compartment or an inactive B compartment, or how the surrounding tens of megabases are organised, yet those facts strongly influence local contact frequencies; conditioning the fine prediction on the coarse one supplies exactly that information, and it simultaneously constrains the coarse prediction not to contradict the fine structure nested inside it, so the several scales form one coherent description rather than a set of independent guesses. The risk is the mirror image of the benefit: because each level depends on the level above, an error in a coarse prediction is inherited by every finer prediction within it, so a mistaken compartment assignment can corrupt all the domain and loop predictions in that region, whereas independent models would at least fail independently and the disagreement would be visible. The practical consequences are that the coarse levels deserve the most scrutiny, that errors should be reported per scale rather than only in aggregate, and that disagreement between scales, which the architecture suppresses, cannot be used as a diagnostic in the way it could with separate models.

**Grading keywords:** supplies context such as compartment membership invisible to a small window (0.75); enforces consistency in both directions (0.5); risks error propagation down the cascade, corrupting all nested predictions (0.75); independent models fail visibly, so scrutinise coarse levels and report per scale (0.5).

</details>

**Q4.** How does Orca help with structural variants?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Large structural variants often span more sequence than a single-scale model's window, so their consequences cannot be assessed by a model like Akita at all, and in any case their effects are felt simultaneously at several scales: a rearrangement can move a region into a different compartment while also destroying and creating individual loops. Because Orca predicts the whole hierarchy from one encoder, the altered sequence can be supplied once and the consequences read at every scale consistently. Concretely, a deletion is predicted to remove the intervening domains, fuse the flanking ones and shift boundaries; an inversion reverses the orientation of the CTCF motifs it contains, which abolishes loops that depended on convergent pairs and creates new ones, and introduces boundaries at the breakpoints; and a translocation produces a neo-domain spanning the junction, within which enhancers from one partner gain access to promoters from the other, which is the structural substrate of enhancer hijacking. The paper assesses this by predicting the architectural consequences of known disease rearrangements and comparing them with published measurements. The limits are that what is predicted is architecture rather than expression or phenotype, and that the rearranged sequence is outside the training distribution.

**Grading keywords:** large variants exceed a single window and act at several scales simultaneously (0.75); one encoder gives consistent multi-scale read-out from one altered sequence (0.5); concrete predictions for deletion, inversion with CTCF reorientation, and translocation with a neo-TAD and enhancer hijacking (0.75); validated against known disease rearrangements; limits of architecture-not-phenotype and out-of-distribution input (0.5).

</details>

**Q5.** Why are only two training cell types a serious limitation?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A sequence-only model has no cell-type input, so whatever cell-type specificity it represents must come from having separate outputs or from the diversity of its training data, and with only H1 embryonic stem cells and human foreskin fibroblasts there is very little diversity from which to learn what distinguishes one cell type's architecture from another's. The practical consequences are threefold. First, a prediction for any other cell type is an extrapolation whose error cannot be estimated from the paper's evaluation, and since the two training cell types are both unusual, one being pluripotent and the other a fibroblast line, they are not representative of the tissues a user is likely to care about. Second, the shared component of architecture, which is large because domains and compartments are substantially conserved across cell types, will be learned well, while the cell-type-specific component, which is the part users want when comparing conditions, will be learned poorly, so the model may appear accurate while being uninformative for differential questions. Third, it limits what the in silico mutagenesis results mean, since a sequence rule learned from two cell types may be a rule of those cell types rather than a general one. The remedy adopted by C.Origami, supplying measured CTCF and accessibility tracks so that the cell type enters as input, directly addresses this.

**Grading keywords:** no cell-type input, so specificity must come from training diversity, of which there is almost none (0.75); predictions elsewhere are unquantified extrapolation, and the two cell types are unrepresentative (0.5); shared architecture is learned well while the cell-type-specific part, needed for differential questions, is not (0.75); limits the generality of mutagenesis conclusions; C.Origami's remedy (0.5).

</details>

**Q6.** Why must the coarse scales be evaluated carefully?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The coarse scales are both the novel part of the model and the part where the reference data are weakest. Contact frequency falls steeply with genomic separation, so the number of read pairs supporting any individual entry at tens of megabases of separation is small even in a deeply sequenced experiment, which means the measured map that serves as ground truth at those scales is itself noisy and the agreement that can be achieved is bounded by that noise rather than by the model. A correlation computed over a whole matrix would conceal this entirely, since it is dominated by the near-diagonal entries where data are abundant, which is why distance-stratified evaluation is essential and why agreement should additionally be reported for the specific feature classes at each scale, namely compartment assignment, domain boundaries and loops, since those are what a user reads off. There is also a subtler problem, that at the coarsest scale much of the structure is the A and B compartment pattern, which correlates strongly with simple sequence features such as GC content and gene density, so a high correlation there may reflect a relatively easy regression rather than an understanding of folding; comparing against a baseline built from such features is the appropriate control.

**Grading keywords:** contact frequency decays, so coarse entries rest on few read pairs and the ground truth is noisy (0.75); whole-matrix correlation hides this, hence distance stratification and per-feature reporting (0.75); compartments correlate with GC content and gene density, so a simple-feature baseline is needed (0.75).

</details>

**Q7.** Compare Orca and Akita directly.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Both predict contact maps from DNA sequence alone, both use a convolutional sequence trunk with a transformation into pairwise features, both predict a transformed target that removes distance decay, and both recover the convergent-CTCF rule under in silico mutagenesis, so they share their basic design and their principal limitation, namely that a sequence-only model cannot generalise to an unseen cell type. They differ in scope. Akita predicts a single window of about one megabase at two-kilobase bins, multi-task across five cell types, which covers loops and domains and makes it a convenient tool for local structural-variant questions. Orca predicts the entire hierarchy, from one-megabase windows at four-kilobase resolution up to roughly two-hundred-and-fifty-six-megabase windows at megabase resolution, by means of a cascade in which each finer decoder is conditioned on the coarser prediction containing it, so compartments, domains and loops come from one consistent model and multi-megabase rearrangements can be assessed; the costs are that errors propagate down the cascade and that only two cell types were used for training, against Akita's five. In short, Akita is narrower but better covered across cell types, Orca is hierarchical and consistent across scales but trained on less cell-type diversity.

**Grading keywords:** shared design, sequence to contact map with pairwise transformation and distance-normalised target, shared cell-type limitation, both recover the CTCF rule (0.75); Akita, one window and resolution, five cell types (0.5); Orca, full hierarchy via a conditioned cascade, enabling cross-scale and large-variant analysis (0.75); costs, error propagation and only two cell types (0.5).

</details>

**Q8.** A rearrangement is predicted to create a neo-TAD. What follows and what does not?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** What follows is a structural hypothesis with a specific regulatory consequence: the junction is predicted to be enclosed in a new domain, so sequences from the two partners that were previously insulated from one another are now in the same contact neighbourhood, and any enhancer on one side can in principle act on any promoter on the other, which is the structural substrate of enhancer hijacking and generates a concrete, testable list of candidate enhancer-promoter pairs. What does not follow is that any gene's expression actually changes. A shared domain makes contact possible rather than obligatory, and activation additionally requires the enhancer to be active in the cell type concerned and the promoter to be responsive to it, neither of which the model assesses, since it predicts architecture and not transcription. Several further caveats apply: the rearranged sequence is outside the model's training distribution, so the confidence of the prediction is unquantified; the prediction is for the cell types the model was trained on, which may not include the relevant one; and the output is a population average, so it says nothing about how many cells adopt the structure. Testing it requires measuring contacts in patient or engineered cells by a capture-based assay, measuring expression of the candidate genes, and ideally perturbing the implicated enhancer to show that the gene depends on it.

**Grading keywords:** a new domain places previously insulated sequences in one neighbourhood, yielding candidate hijacking pairs (0.75); contact is possible, not obligatory; activation also needs an active enhancer and a responsive promoter, which are not modelled (0.75); out-of-distribution input, cell-type coverage, population average (0.5); test by contact assay, expression, and enhancer perturbation in patient or engineered cells (0.5).

</details>

**Q9.** Design an evaluation that tests multiscale consistency rather than per-scale accuracy.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The claim unique to a cascading model is that its scales agree, so the evaluation must measure agreement between levels rather than the accuracy of each level separately. The direct test is a coarsening check: take the finest prediction for a region, aggregate it to the bin size of the next coarser level by summing contacts appropriately, and compare it with that level's own prediction, reporting the discrepancy across many regions; a genuinely consistent hierarchy should show small and unstructured discrepancies, while systematic disagreement in particular regions, for instance at compartment transitions or near boundaries, localises where the cascade breaks down. The same comparison should be made against the data, by coarsening the measured fine map and asking whether the model's coarse prediction agrees with the coarsened truth as well as the coarse-level data allow, which separates model inconsistency from reference noise. I would complement this with a feature-level consistency check, asking whether boundaries called at the fine scale coincide with insulation changes visible at the coarser scale and whether compartment assignments implied by the fine maps match those predicted coarsely. To test the conditioning itself, I would intervene on the coarse prediction, for instance by substituting the coarse map of a different region or by perturbing the compartment assignment, and measure how much the fine prediction changes, which quantifies how much the cascade actually uses the coarse context and, symmetrically, how severely a coarse error would propagate. Finally I would compare against an ablated model in which the levels are trained independently, since the consistency claim only has content if the cascade is measurably more consistent than that control.

**Grading keywords:** coarsen fine predictions and compare with coarse predictions, reporting discrepancy and where it is structured (0.75); repeat against coarsened measured data to separate inconsistency from reference noise (0.5); feature-level checks on boundaries and compartment assignments across scales (0.5); intervene on the coarse prediction to quantify use of context and propagation of error (0.75); independently trained levels as the ablation control (0.25).

</details>

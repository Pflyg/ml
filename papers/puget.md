# Puget: Sequence Plus Measured 3D Contacts for Expression Prediction

**Paper:** Puget (2026) — predicts gene expression from DNA sequence **together with measured 3D contact information**, rather than asking the sequence model to infer folding implicitly. Check the preprint for the exact contact representation, window size and held-out design before quoting figures.
**Lecture link:** L4–L6 (sequence-to-expression and folding). The essential comparisons are [Enformer / Basenji2](papers/enformer.md), [Borzoi](papers/borzoi.md), [AlphaGenome](papers/alphagenome.md), [C.Origami](papers/corigami.md), [UniversalEPI](papers/universalepi.md) and [EPCOT](papers/epcot.md).
**Keywords:** sequence-to-expression, long-range regulation, measured contacts, Hi-C as input, enhancer-promoter, attention over distance, implicit versus explicit 3D, cell-type-specific input, circularity, distance decay, promoter dominance, variant effect prediction

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Input 1** | DNA **sequence** over a long window (hundreds of kb to ~1 Mb) |
> | **Input 2** | **Measured contact information** for that locus in the cell type of interest (Hi-C / Micro-C derived), supplied as an explicit input rather than inferred |
> | **Output** | **Expression** (and/or other functional tracks) at the gene or bin level |
> | **Hypothesis** | Sequence models spend capacity implicitly reconstructing which enhancers reach which promoters; **giving them the answer** frees capacity and improves long-range prediction |
> | **Key risk** | Measured contacts and expression are both consequences of the same active state, so the extra input may be a **proxy for the answer** |

> **TL;DR.** Enformer-class models must infer, from sequence alone, which distal elements can physically reach a promoter — folding is never given to them. Puget's premise is that this is wasteful and under-determined, since folding is cell-type-specific while sequence is not, so it supplies **measured contacts as an input**. This is exactly the move [C.Origami](papers/corigami.md) made for contact-map prediction (give the model cell-type-specific measurements instead of asking sequence to carry cell identity), transposed to expression. The same circularity question follows it across.

> **🧭 EXAM USE.** This is the page for **implicit versus explicit 3D structure** and for **when an extra input is informative versus circular**. Be ready to (i) say what Enformer must infer and why that is hard, (ii) state the circularity concern precisely and name the experiments that address it, (iii) compare with C.Origami's analogous trade, and (iv) discuss what this means for variant effect prediction.

---

## 0. The problem, in plain terms

🧮 **What a sequence-to-expression model is actually solving.** A gene's expression depends on regulatory elements that may be hundreds of kilobases away, but only those that **physically contact** the promoter can act on it. Contacts are constrained by TAD boundaries and CTCF loops, so two elements equidistant in base pairs can differ completely in their influence depending on whether a boundary lies between them.

**A sequence-only model therefore has to do two things at once:** infer, from sequence, which elements can reach the promoter (i.e. implicitly predict folding), and infer what each element does when it does reach. **The first is a whole research problem in its own right** — it is what Akita, Orca and C.Origami are for — and the sequence model is being asked to solve it as a by-product, without ever being shown a contact map.

🧮 **Why that is not merely hard but under-determined.** Folding is cell-type-specific and sequence is not, so **from sequence alone the folding is not identified**: the same locus folds differently in different cells, and nothing in a one-hot sequence says which cell is meant. A sequence-only model can at best learn an average or a training-set-specific folding, which is the same limitation that forced C.Origami to introduce measured tracks for contact-map prediction. **Recognising that this is the identical argument one level up is the main conceptual point of this page.**

⚖️ **What giving the model contacts buys and costs.**

| | Buys | Costs |
|---|---|---|
| **Capacity** | The model need not reconstruct folding, so capacity goes to element function | — |
| **Cell-type specificity** | Expression prediction becomes cell-type-specific through the input, as in C.Origami | A Hi-C-class experiment per cell type — the most expensive assay in the block |
| **Interpretability** | Which contacts the model used can be inspected directly | — |
| **Scientific cleanliness** | — | **Contacts correlate with activity**, so the input may partly encode the output |

---

## 1. The circularity concern, stated properly

🧮 **Why contacts are not an innocent input.** Enhancer–promoter contact frequency is elevated at **active** loci: loops are associated with transcription, cohesin occupancy correlates with activity, and promoter–enhancer proximity is itself partly a consequence of the transcriptional machinery assembling. So a measured contact map carries information about **which genes are on**, which is what the model is asked to predict.

**This is the same structure as the C.Origami concern, where CTCF ChIP-seq is both the strongest determinant of folding and a direct input, and it has the same resolution: show that the model uses sequence too.**

⚖️ **The experiments that distinguish informative from circular, in order of strength.**

1. **Sequence ablation at fixed contacts.** Mutate or delete a motif while holding the contact input constant. If the prediction changes appropriately, the model is reading sequence, not only contacts. **This is the key experiment** and corresponds exactly to C.Origami's structural-variant result.
2. **Contact shuffling.** Replace the locus's contacts with another locus's and check the prediction changes in the expected direction, establishing that contacts are used as structure rather than as an identity tag.
3. **Contacts from a different cell type.** Supply cell type A's sequence with cell type B's contacts; the prediction should move toward B, which is the clean demonstration of cell-type specificity through the input.
4. **Degraded contacts.** Downsample or coarsen the contact map; if performance is unaffected, the model is using only coarse domain structure, which is cheaply obtainable, and the expensive assay is not earning its place.
5. **Contact predictors in place of measurements.** Substitute a predicted contact map from C.Origami or ChromaFold; if performance holds, the whole pipeline becomes affordable and the cell-type restriction largely dissolves.

**Point 5 is the most consequential practically**: if predicted contacts suffice, Puget composes with the folding models rather than competing with the assays.

---

## 2. Where it should and should not help

🧮 **A prediction the model class makes about itself.** Promoter sequence alone explains a large share of expression variance — this is why sequence models already perform well and why their gains from long-range context are modest. So **contacts should help least for genes governed by their promoters and most for genes with distal regulation**. The informative analysis is therefore stratified:

| Gene class | Expected benefit |
|---|---|
| Housekeeping, strong promoter, no distal dependence | Little or none |
| Tissue-specific genes with distal enhancers | The case the method exists for |
| Genes near TAD boundaries | Where boundary information should matter most |
| Genes whose enhancers lie beyond the sequence window | Beyond reach regardless |

⚖️ **An aggregate improvement that is not stratified is uninformative**, because a small average gain is consistent with a large gain on the minority of distally regulated genes (the interesting result) or a diffuse gain from any extra correlated input (the uninteresting one). **Reporting the breakdown is what distinguishes the two.**

---

## 3. What it means for variant effect prediction

🧮 **The practical motivation.** Most disease-associated variants are non-coding and distal, and the hard question for each is **which gene it affects**. A model that is given contacts can in principle answer this better, since the contact map constrains which promoters a variant's element can reach.

⚖️ **But two cautions.** First, a variant that acts by **changing folding itself** — disrupting a CTCF site and so a boundary — is invisible to a model that takes folding as a fixed input, because the input will not change when the variant is introduced. **This is a real structural blind spot**: the architecture that improves prediction for enhancer variants cannot handle boundary variants, which are among the best-established non-coding disease mechanisms. Second, contacts measured in a bulk population average over cells, so a contact relevant in a minority state may be diluted.

**The clean statement: supplying folding as input helps where folding is a stable background and hurts where folding is the thing being perturbed.**

---

## Limitations

- **Assay cost** restricts applicability to cell types with contact data, the most expensive input in the block — unless predicted contacts suffice.
- **Circularity** requires the ablation experiments above; without them the gain is uninterpretable.
- **Boundary-disrupting variants** are a structural blind spot.
- **Bulk contacts average over cells**, so rare-state contacts are diluted; this is what single-cell contact methods address.
- **Resolution mismatch**: contact maps are typically at kilobase bins while enhancers are hundreds of base pairs, so the input localises a neighbourhood rather than an element.
- **Aggregate gains without stratification** cannot distinguish the interesting from the trivial explanation.

---

## Exam-style questions

**Q1.** What must a sequence-only model infer, and why is that under-determined?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It must infer two things at once. First, which regulatory elements can physically reach the promoter, since only elements that contact a promoter can act on it and contacts are constrained by topologically associating domain boundaries and CTCF loops, so two elements equidistant in base pairs can differ completely in influence depending on whether a boundary lies between them. Second, what each element does when it does reach the promoter. The first of these is an entire research problem in its own right, being exactly what Akita, Orca and C.Origami were built to solve, and a sequence-to-expression model is being asked to solve it as a by-product while never being shown a contact map. It is under-determined rather than merely difficult because folding is cell-type-specific while DNA sequence is identical in every cell of the organism, so nothing in a one-hot sequence input indicates which cell type is meant, and the same locus genuinely folds differently in different cells. A function of sequence alone can therefore produce only one folding per locus, which must be some average or a folding characteristic of the training cell types, and no amount of model capacity recovers the missing information because the information is absent from the input. This is precisely the argument that forced C.Origami to supply measured CTCF and accessibility tracks for contact-map prediction, and recognising that the present paper applies the identical argument one level up, to expression rather than to folding, is the main conceptual point: the missing cell-type information is supplied as measured input rather than inferred.

**Grading keywords:** must infer reachability, constrained by TADs and loops so equidistant elements differ (0.75); and separately what each element does (0.5); reachability is itself the problem Akita, Orca and C.Origami address (0.5); under-determined because folding is cell-type-specific while sequence is not, so information is absent not merely hard (0.75); identifies it as C.Origami's argument applied one level up (0.5).

</details>

**Q2.** State the circularity concern and the experiments that address it.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Measured contacts are not an innocent input because contact frequency is elevated at active loci: loops are associated with transcription, cohesin occupancy correlates with activity, and promoter-enhancer proximity is itself partly a consequence of transcriptional machinery assembling. A measured contact map therefore carries information about which genes are on, which is what the model is asked to predict, so an improvement from adding contacts may reflect the input partly encoding the output rather than the model learning regulatory logic. The structure is identical to the concern about C.Origami, where CTCF ChIP-seq is both the strongest determinant of the Hi-C target and a direct input, and the resolution is the same: show that the model also uses sequence. The strongest experiment is sequence ablation at fixed contacts, mutating or deleting a motif while holding the contact input unchanged and checking that the prediction changes appropriately, which corresponds exactly to C.Origami's structural-variant result and demonstrates that sequence is being read rather than only contacts. Contact shuffling, replacing one locus's contacts with another's, establishes that contacts function as structure rather than as a locus identity tag. Supplying cell type A's sequence with cell type B's contacts should move the prediction toward B, which is the clean demonstration of cell-type specificity through the input. Degrading the contact map by downsampling or coarsening tests whether fine detail is used at all, since unchanged performance would show only coarse domain structure is needed and the expensive assay is not earning its place. And substituting a predicted contact map from C.Origami or ChromaFold tests whether measurements are necessary at all, which is the most consequential test practically.

**Grading keywords:** contacts are elevated at active loci through loops, cohesin and machinery assembly, so they encode which genes are on (0.75); identifies the identical structure in C.Origami's CTCF input (0.5); sequence ablation at fixed contacts as the key experiment, paralleling the SV result (0.75); contact shuffling and cross-cell-type contact swap (0.75); degraded contacts and predicted-contact substitution, the latter most consequential (0.5).

</details>

**Q3.** Why must benefits be reported stratified by gene class?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because the model class makes a prediction about itself that an aggregate number cannot test. Promoter sequence alone explains a large share of expression variance, which is why sequence models already perform well and why their gains from long-range context have been modest, so contacts should help least for genes governed by their promoters and most for genes with genuine distal regulation. The informative analysis therefore separates housekeeping genes with strong promoters and no distal dependence, where little or no benefit is expected; tissue-specific genes with distal enhancers, which is the case the method exists for and where a large gain would be the interesting result; genes near domain boundaries, where boundary information should matter most and where a specific prediction can be made; and genes whose enhancers lie outside the sequence window, which are beyond reach regardless of the contact input. An aggregate improvement is uninformative because a small average gain is equally consistent with two opposite explanations: a large gain concentrated on the minority of distally regulated genes, which would confirm the hypothesis, or a diffuse small gain across all genes, which is what any extra input correlated with expression would produce and which would suggest the contact map is functioning as an activity proxy rather than as structure. Reporting the breakdown is what distinguishes them, and the pattern that would support the paper is a gain concentrated exactly where the mechanism predicts, since mechanistic specificity of the improvement is much stronger evidence than its magnitude.

**Grading keywords:** promoter sequence explains much variance, so gains should be concentrated not diffuse (0.75); names the four gene classes with expected benefit for each (0.75); an aggregate gain is consistent with both concentrated-on-distal and diffuse-proxy explanations (0.75); the breakdown distinguishes them, and mechanistic concentration is stronger evidence than magnitude (0.5).

</details>

**Q4.** What is the blind spot for variant effect prediction?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Variants that act by changing folding itself. If a variant disrupts a CTCF site and thereby removes or weakens a domain boundary, its consequence is that enhancers which previously could not reach a promoter now can, which changes expression substantially. A model that takes the contact map as a fixed input cannot represent this, because introducing the variant into the sequence does not change the contact input, so the model's prediction is computed under the folding of the unmutated genome and the mechanism is invisible by construction. This is a structural blind spot rather than an accuracy limitation, and it is serious because boundary disruption is among the best-established non-coding disease mechanisms, with documented cases where deleting a boundary causes a developmental phenotype by enhancer hijacking. The trade is therefore precise: supplying folding as input helps where folding is a stable background against which enhancer variants act, and hurts where folding is the thing being perturbed. Two further cautions apply to variant work with this architecture. Contacts measured in a bulk population average over cells, so a contact relevant only in a minority state is diluted and a variant acting in that state is underweighted. And contact maps are typically binned at kilobase resolution while enhancers are hundreds of base pairs, so the input localises a neighbourhood rather than an element and cannot distinguish two enhancers in the same bin. The constructive response is a composed pipeline in which a folding model predicts the mutated genome's contacts, which are then supplied to the expression model, so that boundary variants propagate; whether such composition is validated is the thing to check.

**Grading keywords:** boundary-disrupting variants change folding, which a fixed contact input cannot reflect (0.75); introducing the variant leaves the input unchanged, so the mechanism is invisible by construction (0.75); structural not accuracy limitation, with enhancer hijacking as an established disease mechanism (0.75); states the precise trade, stable background versus perturbed folding (0.5); bulk averaging and bin-resolution cautions, and the composed-pipeline remedy (0.5).

</details>

**Q5.** Compare with C.Origami's analogous trade.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The two make the same move at adjacent levels. C.Origami predicts contact maps and observes that sequence-only models cannot be cell-type-specific because DNA is identical in all cells, so it supplies CTCF ChIP-seq and ATAC-seq as measured cell-type-specific inputs, with the consequence that a new cell type is a new input vector rather than a new output head and de novo prediction in unseen cell types becomes possible. Puget predicts expression and observes that sequence-only models must implicitly infer folding, which is itself cell-type-specific and therefore not identified by sequence, so it supplies measured contacts as input. In both cases the gain is cell-type specificity through conditioning rather than through output indexing, the cost is a wet-lab assay per cell type, and the scientific risk is the same circularity, since in each case the supplied input is strongly associated with the quantity being predicted, CTCF with boundaries and contacts with activity. The resolutions are also the same, namely demonstrating that sequence is still being used through ablation under fixed inputs. There are two differences worth noting. The assay burden is heavier for Puget, since contact mapping is more expensive than ChIP-seq or ATAC, which makes the substitution of predicted contacts more attractive and would let Puget compose with C.Origami rather than compete with the assay. And the blind spots differ: C.Origami can represent a sequence variant's effect on folding, since sequence is an input to folding, whereas Puget cannot, because folding enters as a fixed input, which means the composition of the two is strictly more capable than either.

**Grading keywords:** both supply measured cell-type-specific inputs because sequence cannot identify cell type (0.75); shared gain of conditioning over output indexing, shared assay cost, shared circularity risk with the named inputs (0.75); shared resolution via sequence ablation under fixed inputs (0.5); Puget's heavier assay burden makes predicted-contact substitution attractive, enabling composition (0.5); differing blind spots, with C.Origami representing folding variants and Puget not (0.5).

</details>

**Q6.** If performance is unchanged with coarsened contacts, what follows?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** That the model is using only coarse domain structure rather than fine contact detail, which has three consequences. Scientifically, it narrows the claim: the useful information is which domain a promoter and a candidate element share, not the specific contact frequency between them, so the mechanism being exploited is domain membership rather than quantitative looping. Practically, it undermines the assay requirement, because coarse domain structure is far cheaper to obtain than a high-resolution contact map, being approximable from low-coverage Hi-C, from CTCF ChIP-seq peaks with orientation, or from a predicted map produced by a folding model, so the expensive measurement is not earning its place and the method's applicability widens dramatically. Methodologically, it suggests a simpler and more interpretable architecture: if domain membership is what matters, then supplying a boundary annotation or a within-domain mask is a lower-dimensional input that is easier to audit and less likely to leak activity information, which partly addresses the circularity concern as well, since a boundary annotation carries less information about which genes are on than a contact frequency map does. The honest presentation of such a result is therefore not a weakness but a refinement, and it suggests the headline experiment the paper should run, namely replacing contacts with a binary within-domain indicator and reporting how much of the gain survives. If most survives, the contribution is that domain structure should be given to sequence models, which is a clean and cheap recommendation; if little survives, fine contact detail is genuinely used and the expensive input is justified.

**Grading keywords:** the mechanism is domain membership, not quantitative looping (0.75); coarse structure is cheap from low-coverage Hi-C, CTCF orientation or predicted maps, so the assay is not justified (0.75); suggests a lower-dimensional boundary or within-domain mask input, easier to audit (0.75); such an input leaks less activity information, partly addressing circularity (0.5); frames the decisive experiment and both outcomes (0.5).

</details>

**Q7.** How does this relate to EPCOT and UniversalEPI?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** All three combine sequence with a cell-type-specific measurement to predict functional output, and they differ in which measurement and which output. UniversalEPI uses sequence plus ATAC accessibility to predict enhancer-promoter interactions, so its cell-type input is the cheapest available and its output is the interaction itself rather than expression; it sits at the low-cost end of the trend that C.Origami opened, asking for one routine assay. EPCOT takes sequence plus accessibility and predicts multiple functional modalities jointly, including chromatin state and contact-related outputs, so its distinctive feature is multi-task output from a cheap cell-type input. Puget instead takes the most expensive cell-type input, measured contacts, and predicts expression, so it sits at the opposite end: maximal input cost, with the justification that contacts are exactly the information a sequence model cannot infer. The comparison yields a clear question, namely whether the expensive input buys anything over the cheap one, and the experiment that answers it is to supply accessibility instead of contacts, or contacts predicted from accessibility by ChromaFold, and measure the difference. If accessibility-derived contacts suffice, Puget's contribution is conceptual rather than practical, showing that explicit folding helps while leaving the cheap route as the deployable one. There is also a logical ordering worth stating: UniversalEPI predicts interactions that Puget consumes, so in principle the two compose, with UniversalEPI or a folding model supplying the structure and Puget using it to predict expression, which would make expression prediction cell-type-specific from a single ATAC experiment.

**Grading keywords:** UniversalEPI uses sequence plus ATAC to predict interactions, the cheapest cell-type input (0.75); EPCOT uses accessibility for multi-task functional output (0.5); Puget uses the most expensive input, contacts, to predict expression (0.5); the decisive comparison is substituting accessibility or predicted contacts (0.75); the composition ordering, interaction predictors feeding the expression model from one ATAC experiment (0.5).

</details>

**Q8.** Why do bulk contacts limit what can be claimed?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because a bulk contact map is an average over millions of cells, and contacts are not uniform across them. Any individual nucleus contains only a subset of the loops present in the population average, so an entry in the matrix reports the fraction of cells in which two regions were in contact rather than a structure present in any one cell, and a contact relevant only in a minority state is diluted toward the background. Three claims are weakened by this. A claim about a specific enhancer-promoter relationship in a minority subpopulation cannot be supported, since the input averages that subpopulation away, and if expression is also measured in bulk then both sides of the model are averages and the relationship being learned is between population means. A claim about cell-state-specific regulation within a heterogeneous sample is similarly compromised, because the contact input cannot distinguish states. And a claim about the mechanism of a disease variant acting in a rare cell type is unsupported for the same reason, which matters because disease variants frequently act in specific cell types. The methodological responses are to use contact data from sorted or otherwise purified populations so that the average is over a homogeneous set, or to use single-cell contact methods, which measure contacts per nucleus at the cost of extreme sparsity per cell, or to use a contact predictor conditioned on single-cell accessibility such as ChromaFold, which produces a cluster-specific predicted map and sidesteps the averaging while introducing prediction error. The general lesson recurs throughout the course: a model's resolution claims cannot exceed the resolution of its least-resolved input.

**Grading keywords:** bulk maps report the fraction of cells in contact, not a structure in any one cell, so minority contacts are diluted (0.75); minority-subpopulation relationships unsupportable, with both sides being population means (0.75); state-specific regulation and rare-cell-type variant mechanisms unsupported (0.5); remedies, sorted populations, single-cell contacts with sparsity cost, or cluster-specific predicted maps (0.75); the general resolution lesson (0.25).

</details>

**Q9.** Design the study that would establish the contribution.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The design must separate three questions: whether explicit contacts help, whether the help is mechanistic rather than proxy, and whether measured contacts are necessary. For the first, train the identical architecture with and without the contact input on identical data and splits, holding capacity constant so the comparison is not confounded by parameter count, and report the gain stratified by gene class, separating housekeeping genes, distally regulated tissue-specific genes, genes near boundaries, and genes whose enhancers fall outside the window, since a gain concentrated where the mechanism predicts is far stronger evidence than an aggregate improvement. For the second, run the ablation battery: sequence motif mutation at fixed contacts to show sequence is used, contact shuffling across loci to show contacts function as structure, and cross-cell-type contact swapping to show the prediction follows the contacts, which together distinguish mechanistic use from activity proxying. For the third, substitute coarsened contacts, a binary within-domain mask, accessibility-derived predicted contacts from ChromaFold or C.Origami, and CTCF-orientation-derived boundary annotations, and report how much of the gain survives each, since this determines whether the expensive assay is needed or the method composes with cheap folding predictors. Throughout, splits must hold out chromosomes and, separately, cell types, since the cell-type claim requires evaluation on a cell type whose contacts are supplied but whose expression was never trained on. Finally, for variant work, evaluate separately on enhancer variants and boundary variants, reporting the expected failure on the latter honestly, and test whether composing with a folding model that predicts the mutated genome's contacts recovers it. The convincing result is a gain concentrated on distally regulated genes that survives motif ablation and is largely retained with predicted contacts.

**Grading keywords:** matched-capacity with/without comparison with gene-class stratification (0.75); the ablation battery, motif mutation, contact shuffling, cross-cell-type swap (0.75); substitution ladder from coarsened to masks to predicted contacts to CTCF boundaries (0.75); chromosome and cell-type held-out splits, the latter required for the cell-type claim (0.5); separate enhancer and boundary variant evaluation with the composed-pipeline test, and a stated convincing result (0.5).

</details>

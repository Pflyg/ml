# Orca: Multiscale Sequence-to-Structure Prediction of the 3D Genome

**Paper:** Zhou, J. "Sequence-based modeling of three-dimensional genome architecture from kilobase to chromosome scale." *Nature Genetics* 54, 725–734 (2022). [doi:10.1038/s41588-022-01065-4](https://doi.org/10.1038/s41588-022-01065-4)
**Lecture link:** L5 (folding). Baseline in [C.Origami](papers/corigami.md); compare [Akita](papers/akita.md) (single 1 Mb scale) and AlphaGenome's contact head.
**Keywords:** Hi-C, Micro-C, multiscale prediction, cascading decoder, hierarchical zoom, 1 Mb to 256 Mb, A/B compartments, TADs, loops, structural variants, deletions, inversions, translocations, in silico mutagenesis, H1-hESC, HFF, disease rearrangements

> **TL;DR.** Akita predicts one window at one resolution. Orca predicts **the whole hierarchy**: contact maps from **1 Mb windows at 4 kb resolution up to 256 Mb windows at 1 Mb resolution**, using a **cascade of decoders** in which a coarse prediction conditions the finer predictions inside it. One sequence encoder serves all scales, so compartments, TADs and loops are predicted by a single consistent model, and the effects of **large structural variants** can be read off at every scale at once.

---

## 1. Problem and context

3D genome organisation is **hierarchical**: nucleosomes and loops at the kilobase scale, TADs at hundreds of kilobases, and **A/B compartments** (active and inactive chromatin segregated into separate nuclear neighbourhoods) at the multi-megabase to chromosome scale. These levels are not independent, since a compartment switch changes which domains are near each other.

A model restricted to a 1 Mb window can only see one level. It cannot represent compartments at all, and it cannot predict what happens when a 5 Mb inversion moves a domain into a different compartment, which is exactly the class of event implicated in developmental disease and cancer.

## 2. Inputs → outputs

| | Content |
|---|---|
| Input | DNA sequence; the encoder processes multi-megabase windows |
| Output | Contact maps at **a hierarchy of scales**, from 1 Mb windows binned at 4 kb up to 256 Mb windows binned at 1 Mb |
| Cell types | H1-hESC and HFF, trained on **Micro-C** (higher resolution than conventional Hi-C) |
| Conditioning | None beyond the trained cell type: like Akita, Orca is **sequence-only** |

## 3. Method: the cascading zoom

1. An encoder maps a very long sequence to multi-resolution representations.
2. The **coarsest decoder** predicts a contact map over the full window at the coarsest bin size.
3. A finer decoder then predicts a sub-window at higher resolution, **conditioned on the coarse prediction** for that region.
4. The procedure repeats, each level zooming in and inheriting context from the level above.

🧮 **Why conditioning matters.** Suppose you want contacts at 4 kb resolution inside a 1 Mb window. Whether two domains inside that window interact strongly depends on which compartment the whole region belongs to, which is information the 1 Mb window does not contain. The cascade passes that information down, so the fine prediction is made in the correct global context. Conversely, errors at a coarse level propagate downwards, which is the structural risk of the design.

⚖️ **Trade-offs**

| Gain | Cost |
|---|---|
| Compartments, TADs and loops in one consistent model | Coarse levels have low resolution; fine levels depend on the zoom path |
| Can predict the consequences of megabase-scale rearrangements | Sequence-only: no unseen cell types |
| Context flows from global to local | Errors cascade from coarse to fine |

## 4. Evaluation and results

- Predicts **compartment structure** (the checkerboard pattern of A/B segregation) as well as TADs and loops, in held-out regions.
- In silico analyses recover **CTCF** and other sequence determinants of boundaries, and separate the determinants of compartmentalisation from those of domain boundaries.
- Predicts the 3D consequences of **disease-associated structural variants** (deletions, duplications, inversions, translocations) consistently with published experimental observations, which is the headline application: given a patient's rearrangement, ask what the genome now looks like in 3D.
- Metrics follow the field's conventions: correlation on observed/expected maps, **distance-stratified** correlation, and insulation-score agreement, evaluated per scale.

## 5. Limitations

- **Sequence-only**, so cell-type-specific folding that arises from differential protein binding is out of reach, and a new cell type requires retraining on its Micro-C data.
- Two cell types only.
- Coarse levels are low resolution by construction, and the hierarchical conditioning means a mistake at the compartment level cannot be corrected further down.
- Predictions for structural variants are in silico; experimental validation exists only for a subset of known cases.
- Compartmentalisation in reality depends on nuclear bodies, lamina association and phase separation, none of which is modelled explicitly.

## 6. Exam-style questions

**Q1 (2 pts).** What does Orca's cascading multiscale design achieve that a single-window model such as Akita cannot, and what is the cost of the cascade?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A model with a one-megabase window can only represent structures that fit inside that window, such as TADs and loops, so it has no access to A/B compartments or to the consequences of rearrangements that move sequence over several megabases. Orca predicts contact maps over windows of up to 256 megabases and then zooms into sub-windows at progressively finer resolution, conditioning each finer prediction on the coarser one, so a fine-scale prediction is made in the correct global context and a single model represents compartments, domains and loops consistently; this is what allows it to predict how a large deletion, inversion or translocation reshapes three-dimensional structure at every scale. The cost is that resolution at the coarse levels is necessarily low and that the conditioning is one-directional, so an error made at the compartment level propagates into every finer prediction nested inside it and cannot be corrected there.

**Grading keywords:** one window cannot see compartments or megabase rearrangements (0.75); cascade with coarse-to-fine conditioning (0.75); error propagation and low coarse resolution (0.5).

</details>

**Q2 (1.5 pts).** A clinician has a patient with a 3 Mb inversion in a non-coding region. Explain, step by step, how you would use Orca and what you could and could not conclude.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** I would construct the patient's rearranged sequence by applying the inversion to the reference genome, run Orca on both the reference and the rearranged sequence across the relevant scales, and compare the predicted contact maps to identify boundaries that are lost or created and enhancer-containing domains that are newly joined to or separated from gene promoters. I could conclude which domain boundaries the inversion is predicted to disrupt and which regulatory regions are predicted to come into contact with which promoters, which generates a specific, testable hypothesis about an enhancer-hijacking or enhancer-disconnection mechanism. I could not conclude that the predicted change actually occurs in the patient's cell type, because Orca is trained on only two cell types and uses sequence alone, so it cannot represent cell-type-specific CTCF binding, and I could not conclude anything about the resulting gene expression or phenotype, since the model predicts contacts rather than transcription; confirming the mechanism would require Hi-C or 4C and expression measurement in the relevant patient-derived cells.

**Grading keywords:** build mutated sequence, compare predicted maps across scales (0.5); conclusion = testable hypothesis about boundaries and enhancer–promoter contacts (0.5); cannot conclude cell-type specificity or expression/phenotype (0.5).

</details>

# Chiron3D: The DNA Code of CTCF-Mediated Chromatin Looping

**Paper:** Hoenig, S., Grover, A., Neri, P., Surdez, D. & Boeva, V. "Chiron3D: an interpretable deep learning framework for understanding the DNA code of chromatin looping." *bioRxiv* (March 2026), preprint, not peer reviewed. [doi:10.64898/2026.03.20.713211](https://doi.org/10.64898/2026.03.20.713211) · [ScienceCast summary](https://bio.sciencecast.org/casts/bzn97me381au)
**Code:** [github.com/BoevaLab/Chiron3D](https://github.com/BoevaLab/Chiron3D)
**Lecture link:** L5 (3D genome). Read next to [Akita](papers/akita.md) (DNA-only, Hi-C), [C.Origami](papers/corigami.md) (DNA + CTCF + ATAC) and [UniversalEPI](papers/universalepi.md) (DNA + ATAC, accessible pairs).
**Keywords:** chromatin loops, CTCF, cohesin, loop extrusion, HiChIP, DNA-only model, cell-type-specific training, DNA foundation model embeddings, nucleotide-level attribution, loop strength, anchor strength, loop stability, in silico editing, single-nucleotide edits, motif affinity, Ewing sarcoma

**See also:** [Evo 2](papers/evo2.md).


**See also:** [DNA language models](papers/dna-language-models.md) — where Chiron3D's foundation-model embeddings come from.


> **TL;DR.** Chiron3D predicts **CTCF HiChIP contact maps from DNA sequence alone**, trained separately for each cell type, on top of **pretrained embeddings from a DNA foundation model**. Despite receiving no CTCF ChIP-seq or accessibility input, it is reported as competitive with baselines that do. Its purpose is **interpretation**: nucleotide-level attributions and **single-nucleotide edit simulations** expose two distinct sequence rules, one controlling how strong a loop anchor is and one controlling how stable the resulting domain is.

> **🧭 EXAM USE.** Chiron3D is the **interpretability-first** 3D model. The two rules it separates — *anchor strength* (number and affinity of boundary CTCF sites) and *domain stability* (number of **internal** CTCF sites, fewer is more stable) — are its examinable content, together with the argument that a DNA-only input makes in silico editing self-consistent.

---

## 0. The paper section by section

| Paper section | What it does | Covered in |
|---|---|---|
| **Abstract / Introduction** | CTCF-mediated looping is known to depend on sequence, but existing predictive models either cannot represent a cell type (DNA-only) or cannot be edited consistently (those taking measured tracks); the paper proposes a DNA-only, per-cell-type model whose purpose is to *read out the rules* rather than to maximise accuracy | §1 |
| **Results 1 — the model** | DNA-only prediction of CTCF HiChIP contact maps, built on pretrained DNA foundation-model embeddings, trained separately per cell type | §2–§3 |
| **Results 2 — accuracy against track-using baselines** | Reported competitive with models that additionally receive CTCF ChIP-seq, which is the result that licenses using it for interpretation at all | §5 |
| **Results 3 — nucleotide-level attribution** | Attribution of predictions back to individual bases, identifying which sequence features the model relies on | §4 |
| **Results 4 — two separable rules** | Attribution plus designed edits separate **anchor strength** (number and affinity of boundary CTCF sites) from **domain stability** (number of *internal* CTCF sites, fewer being more stable) | §4 |
| **Results 5 — in silico single-nucleotide editing** | Targeted single-base changes in CTCF motifs predictably strengthen, weaken or destabilise loops | §4 |
| **Discussion** | DNA-only input as the price paid for clean interpretability; per-cell-type training as the cost | §1, §6 |

**How the Results work as an argument.** The chain is unusual and worth stating because it is the opposite of most model papers: accuracy here is a *licence* rather than the claim. (1) The model must be good enough to be worth interrogating, which Results 2 establishes by matching models that receive CTCF ChIP-seq — a DNA-only model matching a track-using one is evidence that the sequence genuinely carries the information. (2) Given that licence, attribution and editing are the actual contribution, and (3) the payoff is a pair of *separable* rules rather than a single "CTCF matters" statement. The weak link is that (2) and (3) are statements about the model, so the paper's own proposal — single-nucleotide edits whose predicted effects are specific and directional — is what makes them experimentally falsifiable.

---

## 1. Problem and context

**The biology.** In the loop-extrusion model, the cohesin complex extrudes a loop of chromatin until it is blocked by CTCF bound in a **convergent orientation**. CTCF sites therefore define loop anchors, TAD boundaries and, indirectly, which enhancers can reach which promoters. **HiChIP** (and ChIA-PET) enrich for contacts anchored at a protein of interest, so **CTCF HiChIP** measures precisely the loop class whose sequence rules this paper wants to learn.

**The modelling gap.** Existing 3D models sit on a spectrum:

| Model | Inputs | Can it do a new cell type? | Can it be edited base by base? |
|---|---|---|---|
| Akita, Orca, DeepC | DNA only | No (sequence is identical across cell types) | Yes |
| C.Origami | DNA + CTCF ChIP + ATAC | Yes | Partly: editing DNA leaves the measured tracks unchanged, so the edit is inconsistent |
| UniversalEPI | DNA + ATAC (accessible pairs) | Yes | Partly, same caveat |
| **Chiron3D** | **DNA only, per cell type** | No | **Yes, cleanly** |

⚖️ This is the paper's central trade-off. Adding cell-type tracks buys generalisation but makes *in silico mutagenesis* ambiguous, because a deletion in DNA should also change the ATAC and CTCF inputs and the model has no way to know how. A DNA-only model has no such inconsistency, so every predicted effect of an edit is attributable to sequence. The price is that a new cell type needs new HiChIP data and retraining.

## 2. Inputs → outputs

| | Content |
|---|---|
| Input | Genomic DNA sequence for a window, encoded through **pretrained DNA foundation-model embeddings** rather than raw one-hot alone |
| Conditioning | None at inference; **one model per cell type**, so cell-type information lives in the weights |
| Output | A **CTCF HiChIP contact map** for the window |
| Interpretation outputs | Per-nucleotide attribution scores, and predicted maps for sequences carrying designed edits |

> ⚠️ The preprint's architecture details (window length, bin size, which foundation model, loss) are not in the public summary. Check the full text or the repository before quoting numbers in an exam, and say "the paper reports" rather than inventing specifics.

## 3. Why pretrained DNA embeddings help

A DNA foundation model has been trained on large amounts of sequence, so its embeddings already encode motif-like and compositional features. Starting from them means the contact-map model does not have to rediscover what a CTCF motif looks like from a comparatively small HiChIP dataset.

🧮 **Why the data constraint is acute here specifically.** Two things compound. A contact map provides far fewer effective training examples than a coverage track does: a coverage track supplies a value at every position, whereas a contact map's informative content is concentrated in the relatively few bin pairs that depart from the distance-decay expectation, and those pairs are not independent of one another. On top of that, **a separate model is trained per cell type**, so each model sees only one cell type's HiChIP rather than pooling across them as a multi-task model would. Together these mean the model must learn a motif detector from an unusually small effective sample — exactly the situation in which a pretrained representation is worth most.

⚖️ **The risks, and the controls that would settle them.**

| Risk | Why it matters here | Control |
|---|---|---|
| The embedding may not encode what the task needs | CTCF site *affinity* and motif *orientation* are the two quantities the paper's rules depend on; a representation that encodes motif presence but not orientation would impose a ceiling that is hard to diagnose | Ablate against the same architecture trained from raw one-hot sequence |
| Pretraining-corpus overlap with evaluation regions | Apparent generalisation to held-out chromosomes may be weaker than it appears | Document the corpus and check overlap |
| Attribution passes *through* the embedding | Nucleotide-level interpretability requires the embedding to be faithful at base resolution, which is not guaranteed by its pretraining objective | Compare frozen against fine-tuned embeddings; confirm attributions by explicit in silico mutagenesis |

The last of these matters most for this paper, because interpretation is the product rather than a by-product.

## 4. What the model learned: two separable rules

| Quantity | Sequence determinant | Interpretation |
|---|---|---|
| **Anchor / loop strength** | The **number of CTCF sites at the loop boundary** and their **binding affinity** | More and stronger CTCF sites make a better block to extruding cohesin, so more contacts accumulate at that anchor |
| **Loop stability** (how cleanly the domain is defined) | The **number of CTCF sites inside the loop**: **fewer internal sites give a more stable domain** | Internal sites act as competing roadblocks that capture cohesin early and create alternative, shorter loops, which blurs the intended domain |

🧮 **Why separating the two rules is the real contribution.** "CTCF determines loops" is already known from Akita's mutagenesis and from the extrusion literature. What Chiron3D adds is that the sequence controls **two distinct properties through two distinct features**: how much contact accumulates *at an anchor*, which depends on the boundary sites, and how cleanly the *domain* is defined, which depends on the sites *inside* it. The second has a direct mechanistic reading and a non-obvious sign: more internal CTCF sites make a domain **less** stable, because each internal site is a competing roadblock that can capture an extruding cohesin complex early and nucleate a shorter alternative loop, diluting the intended one. That is a prediction about the *distribution* of loops, not merely their strength, and it is the kind of statement a model with a track input could not make cleanly, since internal CTCF occupancy would be supplied rather than inferred.

⚖️ **Why these rules are only separable in a DNA-only model.** In a model receiving CTCF ChIP-seq, boundary and internal sites both arrive as measured peaks, so an attribution that implicates "internal CTCF" is partly attributing to the input track rather than to the sequence, and an edit that removes an internal motif leaves the track unchanged — the model would be told the site is still occupied. A DNA-only model has no such inconsistency: removing the motif removes everything the model knows about that site.

**In silico editing.** Simulating targeted **single-nucleotide** changes in CTCF motifs predictably strengthens, weakens or destabilises loops, which is the paper's demonstration that the learned rules are mechanistic rather than correlative within the model's own world.

🧮 **Why single-nucleotide rather than deletion.** A deletion shortens the sequence, shifting everything downstream and changing every genomic distance across it, so the perturbed input differs from the reference in more ways than the absence of the element; a substitution changes one base and leaves all spacing intact, so the predicted change is attributable to the motif alone. It is also the edit a base editor can actually make, which is what makes the prediction experimentally testable rather than merely illustrative — and single bases within a CTCF motif are known to modulate affinity gradually, so a graded series of predicted effects can be compared with a graded series of measured ones.

## 5. Evaluation

The preprint reports that Chiron3D is competitive with baselines that additionally receive CTCF ChIP-seq as input, and provides nucleotide-level attribution to the input sequence. Specific baselines, metrics and values are not given in the public summary; for a 3D-prediction paper the metrics you should expect are **distance-stratified correlation**, **insulation-score correlation** and correlation on **observed/expected** maps (see [C.Origami](papers/corigami.md) for why distance stratification is essential).

## 6. Limitations

It is a preprint, so numbers are provisional. HiChIP is CTCF-centric, so loops mediated by other factors, including many enhancer–promoter contacts, are outside the target. One model per cell type means no zero-shot transfer. The attribution and edit results are in silico: validating them requires CRISPR base editing of the specific CTCF motifs followed by HiChIP or 4C at the locus. Attribution methods in 3D models are also known to be unstable to window shifts and random seeds (reported for C.Origami's GRAM attributions), so attribution robustness should be checked.

## 7. Exam-style questions

**Q1 (2 pts).** Why can a DNA-only model be competitive with models that also receive CTCF ChIP-seq, and what does it give up?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Where CTCF binds is largely determined by the DNA itself, namely by the presence, orientation and affinity of CTCF motifs and their sequence context, so a model trained on one cell type's HiChIP data can learn to recognise which sites are bound and therefore reconstruct much of the information that a CTCF ChIP-seq track would supply; starting from pretrained DNA foundation-model embeddings makes this easier because motif-like features are already represented. What it gives up is generalisation: DNA sequence is identical in every cell type, so the model cannot predict loops in a cell type it was not trained on, and a new cell type requires new HiChIP data and retraining, whereas a model conditioned on CTCF or ATAC tracks can simply be given the new cell type's measurements.

**Grading keywords:** CTCF binding is encoded in motifs and context (0.75); pretrained embeddings reduce data demands (0.5); sequence constant across cell types, so retraining needed (0.75).

</details>

**Q2 (2 pts).** Distinguish the sequence determinants of loop strength and loop stability, and explain the mechanism behind the second.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Loop or anchor strength is determined by the properties of the boundary itself, namely how many CTCF sites are present at the anchor and how high their binding affinity is, because a stronger and more redundant block to extruding cohesin causes more contacts to accumulate between the two anchors. Loop stability, meaning how cleanly the domain is defined, is instead determined by the number of CTCF sites located inside the loop, and the paper reports that fewer internal sites give a more stable domain. The mechanism is that internal CTCF sites act as competing roadblocks: cohesin that is halted at an internal site forms a shorter, alternative loop instead of reaching the intended boundary, so a population of cells shows a mixture of loop configurations and the intended domain appears blurred.

**Grading keywords:** number and affinity of boundary CTCF sites → strength (0.75); number of internal sites, fewer is more stable (0.75); competing roadblocks create alternative loops (0.5).

</details>

**Q3 (1.5 pts).** Why is a DNA-only model better suited to in silico mutagenesis than C.Origami, and how would you validate an edit prediction experimentally?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** C.Origami takes measured CTCF ChIP-seq and ATAC signal as additional inputs, so when a stretch of DNA is deleted or mutated in silico the accompanying tracks are not updated, and the model is evaluated on an inconsistent input in which the sequence says one thing and the measurements another; the predicted effect therefore partly reflects the unchanged tracks rather than the edit. Because Chiron3D receives only sequence, an edited sequence is a fully self-consistent input and every change in the predicted contact map is attributable to the edit. To validate a prediction I would use CRISPR base editing or small deletions to introduce the specific predicted-critical nucleotides in the relevant cell line, together with control edits at sites the model predicts to be inconsequential, and then measure the resulting contacts by CTCF HiChIP or locus-specific 4C, comparing the measured change in loop strength with the predicted change.

**Grading keywords:** stale auxiliary tracks make edits inconsistent (0.75); base editing with controls plus HiChIP/4C readout (0.75).

</details>

**Q4.** What is loop extrusion, and how do CTCF orientation and cohesin produce a domain?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Loop extrusion is the process in which the cohesin complex loads onto chromatin and progressively reels DNA through itself, enlarging a loop until it is released or is blocked. CTCF provides the block, but only when it is bound in the appropriate orientation relative to the approaching complex, so cohesin is stalled by a CTCF site facing it and passes one facing away. The consequence is that a stable loop forms between two CTCF sites in convergent orientation, pointing toward one another, and the sequence between them becomes a topologically associating domain within which contacts are enriched and across whose boundaries contacts are depleted. The model explains several observations at once: why CTCF motif orientation rather than mere presence determines boundaries, why inverting a single motif in silico abolishes a loop in models such as Akita, why corner dots appear at convergent pairs in Hi-C maps, and why depleting cohesin eliminates domains while leaving compartments intact.

**Grading keywords:** cohesin reels DNA through itself, enlarging a loop (0.5); CTCF blocks only in the correct orientation, so convergent pairs form stable anchors (0.75); the enclosed sequence becomes a domain with enriched internal and depleted cross-boundary contacts (0.5); explains orientation dependence, corner dots and cohesin-depletion results (0.25).

</details>

**Q5.** Why does HiChIP rather than Hi-C change what the model can and cannot learn?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** HiChIP combines proximity ligation with immunoprecipitation for a chosen protein, so it reports contacts in which that protein is involved rather than all contacts; with CTCF as the target it yields a map enriched for CTCF-anchored loops at far lower sequencing depth than Hi-C would require for the same loop signal. The benefit is a cleaner, higher-resolution view of exactly the structures the model is trying to explain, which suits a study whose aim is to extract the sequence rules of CTCF-mediated looping. The cost is that the target is now defined by the antibody: contacts mediated by other factors are largely absent, which includes many enhancer-promoter interactions and the compartment-scale organisation that Hi-C captures, so the model cannot learn about them and its predictions must not be read as predictions of general three-dimensional architecture. The target also inherits the immunoprecipitation's biases, so variation in antibody efficiency or in CTCF abundance between samples appears as variation in the map, which a model trained per cell type may absorb as biology.

**Grading keywords:** HiChIP is ligation plus immunoprecipitation, giving protein-centric contacts at lower depth (0.75); benefit of a clean high-resolution view of the structures of interest (0.5); cost, non-CTCF contacts including enhancer-promoter and compartments are outside the target (0.75); inherits IP biases, which per-cell-type training may absorb as biology (0.5).

</details>

**Q6.** What do pretrained DNA foundation-model embeddings contribute, and what is the risk?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A DNA foundation model is pretrained on large amounts of genomic sequence and its embeddings already encode local sequence features such as motif-like patterns, k-mer composition and repeat structure, so building on them means the looping model does not have to learn a motif detector from a comparatively small HiChIP dataset and can devote its capacity to the relationship between those features and contact frequency; this matters particularly here because a separate model is trained per cell type, so each model sees relatively little data. The risks are those of any pretrained representation. The embeddings may not encode what this task needs, for instance the fine distinction between a strong and a weak CTCF site or the orientation of a motif, in which case a frozen representation imposes a ceiling that is hard to diagnose. The pretraining corpus may overlap the evaluation regions, so apparent generalisation to held-out chromosomes may be weaker than it appears unless the corpus is documented and checked. And because attributions are computed through the embedding, interpretability claims depend on the embedding being faithful at nucleotide level, which is not guaranteed. The appropriate controls are an ablation against training the same architecture from raw one-hot sequence, and a comparison between frozen and fine-tuned embeddings.

**Grading keywords:** embeddings supply motif-like local features, saving capacity and data, important with per-cell-type training (0.75); risk that they omit what the task needs, imposing an undiagnosable ceiling (0.5); pretraining-corpus overlap with evaluation regions (0.5); nucleotide-level attribution depends on embedding faithfulness; controls, one-hot ablation and frozen versus fine-tuned (0.75).

</details>

**Q7.** Attribution methods in 3D models are reported to be unstable. What does that mean and how would you check?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Instability means that the attribution assigned to a given nucleotide changes substantially under perturbations that ought to be irrelevant, in particular shifting the input window by a few bases, retraining with a different random seed, or re-running a stochastic attribution method, which has been reported for the GRAM attributions used with C.Origami. It matters because the whole interpretability claim rests on the attribution identifying which nucleotides the model relies on, and an attribution that moves when the window moves is reporting something about the computation rather than about the sequence. I would check it by computing attributions for the same locus across a sweep of window offsets and taking the correlation of the attribution profiles after realignment, across several independently trained models with different seeds, and across repeated runs of any stochastic estimator, reporting the distribution of agreement rather than a single map. Only features that are stable across all three perturbations should be interpreted, and I would additionally confirm them with an independent method, namely in silico mutagenesis at the implicated positions, since a direct measurement of the model's output change is a stronger statement than a gradient-based proxy; agreement between a gradient attribution and an explicit edit is the appropriate internal validation before any experimental follow-up.

**Grading keywords:** attributions change under window shifts, seeds and stochastic re-runs, as reported for GRAM (0.75); this undermines the interpretability claim, reporting computation rather than sequence (0.5); check by sweeping offsets, seeds and repeats and reporting agreement distributions (0.75); interpret only stable features and confirm by explicit in silico mutagenesis (0.5).

</details>

**Q8.** Why does training one model per cell type have consequences for how results should be compared?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** When each cell type has its own model, a difference between two cell types' predictions confounds a difference in biology with a difference between two independently fitted models, since the two differ in their random initialisation, their training trajectory, the amount and depth of their HiChIP data and the biases of their immunoprecipitations. A predicted loop present in one cell type and absent in another is therefore not by itself evidence of cell-type-specific looping, which is the opposite of the situation in a multi-task or conditioned model, where the same weights process both cell types and the difference is attributable to the input. The practical requirements are to train several models per cell type with different seeds and to report only differences that exceed the between-seed variation; to quantify and if possible equalise data depth between cell types; to confirm that a differential prediction is matched by a differential measurement in the HiChIP data itself rather than only in the predictions; and to avoid aggregate claims of the form that a rule holds generally when it has been observed in separately fitted models, since consistent rules across independent models are stronger evidence but inconsistent ones may reflect fitting rather than biology. A conditioned model, by contrast, buys comparability at the cost of needing cell-type measurements as input.

**Grading keywords:** a cross-cell-type difference confounds biology with two independent fits, naming seed, data depth and IP biases (0.75); contrast with multi-task or conditioned models where weights are shared and the input differs (0.5); remedies, multiple seeds, matched depth, confirmation in the measured data (0.75); care with general rule claims; the comparability-versus-input trade-off (0.5).

</details>

**Q9.** Design the experiment that would test the internal-CTCF-site rule.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The rule asserts that, holding the boundary anchors fixed, increasing the number of CTCF sites inside a loop makes the domain less cleanly defined because internal sites act as competing roadblocks for extruding cohesin. The cleanest test is therefore a designed series in which the boundaries are untouched and only the internal sites vary. I would select a domain with well-characterised convergent anchors in a tractable cell line and use CRISPR base editing or small deletions to disrupt internal CTCF motifs one at a time and in combination, generating a graded series from the wild-type complement down to none, with the anchor motifs verified intact by sequencing and by ChIP in every line. For each line I would measure contacts at the locus by CTCF HiChIP together with region-capture Micro-C, which gives both the CTCF-centric view the model was trained on and a view that is not antibody-defined, and quantify the domain by insulation at the boundaries, by the strength of the corner dot between the anchors and, importantly, by the prevalence of the alternative shorter loops the mechanism predicts at internal sites, since the rule's mechanism makes a specific prediction about those and not merely about blurring. The controls are edits of equivalent size at positions without CTCF motifs, and orientation edits at internal sites, since the extrusion mechanism predicts that an internal site's blocking effect should depend on its orientation relative to the approaching complex. I would also deplete cohesin acutely in the wild-type and edited lines, which should abolish the differences if they are extrusion-dependent. Finally I would compare the measured series with the model's predictions for the same edits quantitatively, since the claim under test is as much about the model's reliability as about the biology.

**Grading keywords:** graded series disrupting internal motifs while verifying anchors intact (0.75); measure with HiChIP plus an antibody-independent capture assay (0.5); quantify insulation, corner-dot strength and the predicted alternative shorter loops (0.75); controls, non-motif edits of equal size and internal orientation edits (0.5); acute cohesin depletion as a mechanism test; quantitative comparison with the model's own predictions (0.5).

</details>

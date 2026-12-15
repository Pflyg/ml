# Chiron3D: The DNA Code of CTCF-Mediated Chromatin Looping

**Paper:** Hoenig, S., Grover, A., Neri, P., Surdez, D. & Boeva, V. "Chiron3D: an interpretable deep learning framework for understanding the DNA code of chromatin looping." *bioRxiv* (March 2026), preprint, not peer reviewed. [doi:10.64898/2026.03.20.713211](https://doi.org/10.64898/2026.03.20.713211) · [ScienceCast summary](https://bio.sciencecast.org/casts/bzn97me381au)
**Code:** [github.com/BoevaLab/Chiron3D](https://github.com/BoevaLab/Chiron3D)
**Lecture link:** L5 (3D genome). Read next to [Akita](papers/akita.md) (DNA-only, Hi-C), [C.Origami](papers/corigami.md) (DNA + CTCF + ATAC) and [UniversalEPI](papers/universalepi.md) (DNA + ATAC, accessible pairs).
**Keywords:** chromatin loops, CTCF, cohesin, loop extrusion, HiChIP, DNA-only model, cell-type-specific training, DNA foundation model embeddings, nucleotide-level attribution, loop strength, anchor strength, loop stability, in silico editing, single-nucleotide edits, motif affinity, Ewing sarcoma

> **TL;DR.** Chiron3D predicts **CTCF HiChIP contact maps from DNA sequence alone**, trained separately for each cell type, on top of **pretrained embeddings from a DNA foundation model**. Despite receiving no CTCF ChIP-seq or accessibility input, it is reported as competitive with baselines that do. Its purpose is **interpretation**: nucleotide-level attributions and **single-nucleotide edit simulations** expose two distinct sequence rules, one controlling how strong a loop anchor is and one controlling how stable the resulting domain is.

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

A DNA foundation model has been trained on large amounts of sequence, so its embeddings already encode motif-like and compositional features. Starting from them means the contact-map model does not have to rediscover what a CTCF motif looks like from a comparatively small HiChIP dataset, which matters because contact maps provide far fewer effective training examples than genome-wide coverage tracks do. The cost is an extra dependency and the risk that the embedding discards fine detail the task needs.

## 4. What the model learned: two separable rules

| Quantity | Sequence determinant | Interpretation |
|---|---|---|
| **Anchor / loop strength** | The **number of CTCF sites at the loop boundary** and their **binding affinity** | More and stronger CTCF sites make a better block to extruding cohesin, so more contacts accumulate at that anchor |
| **Loop stability** (how cleanly the domain is defined) | The **number of CTCF sites inside the loop**: **fewer internal sites give a more stable domain** | Internal sites act as competing roadblocks that capture cohesin early and create alternative, shorter loops, which blurs the intended domain |

**In silico editing.** Simulating targeted **single-nucleotide** changes in CTCF motifs predictably strengthens, weakens or destabilises loops, which is the paper's demonstration that the learned rules are mechanistic rather than correlative within the model's own world.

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

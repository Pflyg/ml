# AlphaFold 2: Highly Accurate Protein Structure Prediction

**Paper:** Jumper, J. *et al.* "Highly accurate protein structure prediction with AlphaFold." *Nature* 596, 583–589 (2021). [doi:10.1038/s41586-021-03819-2](https://doi.org/10.1038/s41586-021-03819-2) · Proteome follow-up: Tunyasuvunakool *et al.*, *Nature* 2021.
**Lecture link:** L5 (folding), paper presentation 4. Contrast: RGN2 (paper presentation 5) for orphan proteins; RoseTTAFold.
**Keywords:** MSA, multiple sequence alignment, Evoformer, pair representation, triangle attention, triangle multiplicative update, structure module, invariant point attention, IPA, recycling, FAPE loss, pLDDT, PAE, CASP14, GDT, lDDT, self-distillation, templates

**Recent (2025–26):** [AlphaFold 3 and Boltz-2](papers/alphafold3-boltz2.md) — diffusion, complexes and affinity.


> **TL;DR.** AlphaFold 2 maps an amino-acid sequence plus its **MSA** (and optional templates) to 3D atomic coordinates. The **Evoformer** jointly refines an MSA representation and a **pair representation** using attention with **triangle updates** that enforce geometric consistency. A **structure module** with **invariant point attention** builds the backbone frames and side chains. Iterative **recycling** and a **FAPE** loss complete the model. It reached near-experimental accuracy at CASP14.

> **🧭 EXAM USE.** For AlphaFold 2 the examinable mechanics are the **two representations** (MSA and pair), the **triangle updates** that enforce geometric consistency, **invariant point attention**, **FAPE** and **recycling** — plus the single biggest limitation, dependence on **deep MSAs**.

## 1. Inputs → outputs

| | Content |
|---|---|
| Input | Target sequence (length $L$); MSA ($N_{\text{seq}}\times L$) from genetic databases; templates (optional) |
| Representations | MSA rep $N_{\text{seq}}\times L\times c_m$; pair rep $L\times L\times c_z$ |
| Output | 3D coordinates for all heavy atoms; **pLDDT** per residue (local confidence, 0–100); **PAE** (predicted aligned error between residue pairs); distogram |

## 2. Architecture

1. **Evoformer (48 blocks):** row-wise MSA attention **biased by the pair representation**; column-wise attention (across sequences, co-evolution); an outer-product mean sends MSA → pair. The pair is updated with **triangle multiplicative updates** and **triangle self-attention**: edge $(i,j)$ is updated from edges $(i,k)$ and $(k,j)$, which encourages triangle inequality / consistency.
2. **Structure module:** each residue is a rigid frame (rotation + translation). **Invariant point attention** is attention that is invariant to global rotations/translations. It predicts torsion angles for side chains.
3. **Recycling:** outputs are fed back as inputs (≈3 iterations).

⚖️ Co-evolution in the MSA (correlated mutations) reveals contacts. That is why AlphaFold 2 degrades for proteins with **shallow MSAs** (orphans, de novo designs), the gap RGN2 targets with a protein language model instead of MSAs.

## 3. Training and losses

- PDB structures (with a date cut-off before CASP14) plus **self-distillation**: high-confidence predictions on unlabelled sequences become extra training data.
- **FAPE (frame aligned point error):** distances between predicted and true atom positions measured in each residue's local frame, so the loss is invariant to global orientation. It is the main structural loss.
- Auxiliary losses: distogram, **masked MSA** prediction (BERT-like), pLDDT prediction, violation (clash/bond) losses.

## 4. Evaluation

| Metric | Meaning |
|---|---|
| **GDT_TS** | % of Cα within distance cut-offs after superposition (CASP headline; AF2 median ≈92 at CASP14) |
| **lDDT** | Superposition-free local distance agreement (basis of pLDDT) |
| Backbone RMSD | ≈1 Å median Cα RMSD at 95% coverage at CASP14 |
| TM-score | Fold-level similarity, size-normalised |

## 5. Limitations

- Needs deep MSAs; weak on orphan and designed proteins.
- Single static structure: no conformational ensembles, dynamics or ligand/environment effects. Multimer support came later (AlphaFold-Multimer, AF3).
- Doesn't predict the effects of point mutations on stability reliably.
- Disordered regions get low pLDDT (useful as a disorder predictor, not as a structure).

## 6. Exam-style questions

**Q1 (2 pts).** What do the MSA and pair representations encode, and why are triangle updates needed?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** MSA rep: per-sequence, per-residue features capturing evolutionary variation (co-evolution). Pair rep: relationships between residue pairs (distances, contacts). Triangle updates update pair $(i,j)$ via a third residue $k$, which enforces geometric consistency (if i is near k and k near j, constraints follow), approximating the triangle inequality. **Keywords:** MSA = evolution/co-evolution (0.5), pair = residue–residue geometry (0.5), triangle consistency via third residue (1).

</details>

**Q2 (1.5 pts).** Why is FAPE preferable to plain coordinate RMSD as a loss?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Plain coordinate differences depend on global rotation/translation; RMSD needs superposition and is dominated by large domains. FAPE measures errors in local residue frames, so it is invariant to global orientation and sensitive to local geometry, including chirality. **Keywords:** invariance (0.75), local frames / no superposition (0.75).

</details>

**Q3.** Why does co-evolution in an MSA reveal contacts?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A protein's structure constrains which mutations are tolerated: if two residues are in physical contact, a mutation at one that disrupts the interaction is deleterious unless a compensating mutation occurs at the other, so across evolution the two positions change in a correlated way while non-contacting positions vary more independently. A deep multiple sequence alignment of homologues therefore contains, in the covariation between columns, a statistical shadow of the contact map, and methods from direct coupling analysis onward have exploited this by disentangling direct couplings from indirect correlations transmitted through chains of contacts. AlphaFold 2 does not compute couplings explicitly but attends across sequences in the alignment, which is the column-wise attention in the Evoformer, allowing it to extract the same information in a learned way and to combine it with the sequence and with templates. The immediate consequence is that the model's accuracy depends on how much covariation is available, so proteins with few detectable homologues, such as orphan proteins and de novo designs, are predicted considerably worse, which is the gap that protein language model approaches such as RGN2 were designed to address.

**Grading keywords:** structural contact constrains tolerated mutations, producing compensatory correlated substitution (0.75); alignment covariation is a statistical shadow of the contact map, with direct versus indirect couplings (0.5); AF2 extracts it by column-wise attention across sequences rather than explicit coupling analysis (0.5); hence failure on shallow MSAs, orphans and designs, addressed by language models (0.5).

</details>

**Q4.** What is invariant point attention and why is invariance required?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** In the structure module each residue is represented as a rigid body with a rotation and a translation, that is a local coordinate frame, and invariant point attention is an attention mechanism that operates on points expressed in those frames in such a way that its output is unchanged when the whole structure is rotated or translated in space. Invariance is required because the physical object has no preferred orientation or position: the same fold placed differently in the coordinate system is the same fold, so a network whose output depended on the global placement would have to learn to ignore an irrelevant degree of freedom, wasting capacity and data and never achieving exact invariance. Building the symmetry into the architecture instead guarantees it and lets the model reason about geometry in terms of relative positions, which is what determines structure. The same principle appears in the loss, since frame aligned point error measures deviations within each residue's local frame rather than in global coordinates, and it is the same design logic as symmetrising the output of a contact-map model because contact is a symmetric relation.

**Grading keywords:** residues as rigid frames with rotation and translation, attention over points in those frames (0.75); invariance to global rotation and translation, because the fold is the same object however placed (0.75); building in the symmetry saves capacity and is exact, unlike learning it (0.5); the same principle in FAPE and in contact-map symmetrisation (0.25).

</details>

**Q5.** What is recycling and why does it help?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Recycling feeds the model's own outputs, namely the current pair representation, the current structure and derived features, back in as additional inputs and runs the whole network again, typically around three times, with gradients taken through only the final pass during training. It helps because structure prediction is an iterative refinement problem in which an early, partly correct global arrangement makes the local geometry easier to determine, and conversely resolved local geometry constrains the global arrangement; a single forward pass has to resolve both at once, whereas recycling allows the model to commit provisionally, observe the consequences and revise. In effect it provides additional depth without additional parameters, since the same weights are applied repeatedly, which is a favourable trade when training data are limited, as structural data are. It also integrates naturally with the model's confidence outputs, since predictions that change little between cycles are typically those the model is confident about. The cost is inference time proportional to the number of cycles, and the fact that the number of cycles becomes a hyperparameter affecting accuracy.

**Grading keywords:** outputs fed back as inputs for several passes, gradients through the last pass (0.75); structure prediction is iterative, global and local geometry constrain each other (0.75); extra depth without extra parameters, valuable with scarce structural data (0.5); cost in inference time and an extra hyperparameter (0.25).

</details>

**Q6.** Distinguish pLDDT, PAE and GDT_TS, and say what each is for.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** pLDDT is a per-residue confidence score between zero and one hundred, predicted by the model itself, which estimates the local distance difference test, a superposition-free measure of how well the local environment of a residue agrees with the truth; it is therefore a self-reported confidence about local geometry and is widely used in practice, including as a disorder predictor since intrinsically disordered regions receive low values. PAE is the predicted aligned error between pairs of residues, estimating the expected positional error of one residue when the structure is aligned on another, which reports confidence in the relative placement of parts, so it is the quantity to consult when asking whether two domains are reliably positioned with respect to each other even if each is individually well predicted. GDT_TS is not predicted by the model at all but is an evaluation metric used in the CASP assessments, computed as the percentage of alpha carbons falling within a series of distance cut-offs after optimal superposition on the experimental structure, and AlphaFold 2 achieved a median of about ninety-two at CASP14. The distinction worth making is between the first two, which are predictions of confidence available without a reference structure, and the third, which requires the answer and can only be computed in a benchmark.

**Grading keywords:** pLDDT per-residue self-predicted local confidence based on lDDT, superposition-free, used for disorder (0.75); PAE pairwise expected positional error, reports confidence in relative domain placement (0.75); GDT_TS an external benchmark metric after superposition, median ~92 at CASP14 (0.5); the key distinction, self-reported confidence versus reference-requiring evaluation (0.25).

</details>

**Q7.** What is self-distillation here and why is it useful?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** After training on the experimentally determined structures in the Protein Data Bank, the model is run on a large set of sequences with no known structure, and those predictions that the model reports as high confidence are added to the training data as if they were experimental structures, after which the model is retrained. It is useful because labelled data are the binding constraint: the number of solved structures is small relative to the diversity of sequence space and is biased toward proteins that are easy to crystallise, so the model sees a narrow slice of the sequence universe. Training on confident self-predictions exposes it to far more sequence diversity and, importantly, to more diverse multiple sequence alignments, which regularises the model and improves generalisation; the auxiliary masked-MSA objective also benefits from the additional unlabelled sequences. The obvious objection is that the model is learning from itself and could entrench its own errors, which is mitigated by filtering on confidence, by the fact that the structural data remain in the training set to anchor it, and by the empirical check that held-out accuracy improved; nevertheless the procedure is expected to help least where the model is already weak, such as shallow-alignment proteins, because those are precisely the predictions that are filtered out as low confidence.

**Grading keywords:** high-confidence predictions on unlabelled sequences added as training data, then retrain (0.75); labelled structures are scarce and biased, so this adds sequence and alignment diversity (0.75); objection of entrenching errors, mitigated by confidence filtering and retained real data (0.5); helps least exactly where the model is weak (0.25).

</details>

**Q8.** Why does AlphaFold 2 not predict the effect of point mutations on stability reliably?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The model was trained to predict a structure from a sequence together with its alignment, and most of the structural signal comes from the alignment rather than from the exact query sequence, so changing a single residue barely changes the input it relies on and the predicted structure is largely unchanged; a single substitution often leaves the alignment almost identical, so the model has little reason to respond. More fundamentally, stability is a thermodynamic quantity, a free-energy difference between folded and unfolded states, whereas the model outputs a single static structure and was never trained on any stability measurement, so the information required is not in its output space at all; a mutation can be strongly destabilising while the folded structure it adopts, when it folds, is unchanged, which is exactly the case the model cannot distinguish. The confidence outputs do not fill the gap either, since pLDDT reports how certain the model is about local geometry rather than how stable that geometry is. Predicting stability therefore requires either a model trained on measured free-energy changes or physics-based calculation, and the appropriate use of AlphaFold 2 in that setting is to supply a structure as input to such a method rather than to answer the question itself.

**Grading keywords:** most signal comes from the MSA, which a single substitution barely changes (0.75); stability is a free-energy difference between states, outside the output space, and was never trained on (0.75); a destabilising mutation can leave the folded structure unchanged (0.5); pLDDT is geometric certainty, not stability; use AF2 to supply structures to a stability method (0.5).

</details>

**Q9.** How would you assess an AlphaFold prediction before relying on it?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** I would begin with the model's own confidence outputs, reading pLDDT per residue to identify which regions are reliably placed and treating stretches with low values as probably disordered rather than as structures, and reading the predicted aligned error to judge whether the relative placement of domains is supported, since a protein can consist of two individually confident domains whose relative orientation is essentially unknown. I would then check the input, because accuracy tracks alignment depth: I would examine how many homologues the alignment contains and how diverse they are, and treat predictions for shallow alignments, orphan proteins and designed sequences with corresponding caution. Next I would ask whether the question being asked is one the model can answer at all, since the output is a single static structure and therefore says nothing about conformational ensembles, allosteric states, ligand-bound conformations, effects of the cellular environment, or stability changes from mutations, and multimeric assemblies require the later multimer models rather than this one. I would seek independent corroboration wherever possible, by comparing with any experimental structure of a homologue, by checking consistency with known biochemistry such as the geometry of an active site or the position of residues known to be functionally important, and by comparing predictions from an independent method. Finally, if a decision of consequence rests on the structure, I would treat the prediction as a hypothesis to be tested experimentally, for instance by mutating residues whose predicted contacts the hypothesis depends on.

**Grading keywords:** pLDDT per residue including the disorder reading, and PAE for relative domain placement (0.75); check alignment depth and diversity, caution for orphans and designs (0.75); recognise questions outside the output space, ensembles, ligands, stability, multimers (0.75); independent corroboration from homologue structures, biochemistry and another method (0.5); treat as a hypothesis and test by mutation (0.25).

</details>

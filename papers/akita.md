# Akita: Predicting 3D Genome Folding from DNA Sequence

**Paper:** Fudenberg, G., Kelley, D. R. & Pollard, K. S. "Predicting 3D genome folding from DNA sequence with Akita." *Nature Methods* 17, 1111–1117 (2020). [doi:10.1038/s41592-020-0958-x](https://doi.org/10.1038/s41592-020-0958-x)
**Lecture link:** L5 (folding). Baseline in [C.Origami](papers/corigami.md) and [UniversalEPI](papers/universalepi.md); contrast [Orca](papers/orca.md) (multiscale) and [Chiron3D](papers/chiron3d.md) (HiChIP, interpretable).
**Keywords:** Hi-C, Micro-C, contact map, 1 Mb input, 2,048 bp bins, 1D-to-2D transformation, dilated residual convolutions, symmetrisation, observed/expected, distance decay, CTCF orientation, insulation, in silico mutagenesis, multi-task across cell types, cross-species

> **TL;DR.** Akita was the first model to predict **Hi-C/Micro-C contact maps directly from DNA sequence**. A Basenji-style **1D trunk** (convolutions plus dilated residual blocks) compresses about **1 Mb** of sequence into 2,048 bp bins; a **1D→2D transformation** turns bin embeddings into pairwise features; **2D dilated convolutions** refine them and the output is **symmetrised**. Targets are **log(observed/expected)** maps in five cell types. In silico mutagenesis shows that **CTCF motifs and their orientation** dominate predicted boundaries, which made Akita the standard tool for asking "what would this structural variant do to folding?"

---

## 1. Problem and context

**The biology.** Chromatin is organised into **TADs** (self-interacting domains bounded by CTCF/cohesin), **loops** (focal "dots" between convergent CTCF sites) and larger **A/B compartments**. Whether an enhancer can reach a promoter depends heavily on whether they share a domain, so understanding the sequence rules of folding is directly relevant to gene regulation and to interpreting non-coding structural variants.

**The gap in 2020.** Hi-C was available for a limited number of cell types, and the rules connecting sequence to folding were described qualitatively (convergent CTCF sites form loops) but not predictively. Earlier work predicted contacts from *measured chromatin features*; Akita asked whether **sequence alone** suffices.

## 2. Inputs → outputs

| | Content |
|---|---|
| Input | One-hot DNA, **1,048,576 bp** ($2^{20}$) × 4 |
| Binning | 2,048 bp bins → 512 bins; edges are cropped, so roughly the central **448 bins** are predicted |
| Output | The **upper triangle** of the log(observed/expected) contact map, for **five cell types**: HFF, H1-hESC, GM12878, IMR-90, HCT116 |
| Loss | Mean squared error on the processed maps |
| Training split | Held-out genomic regions (sequence-based cross-validation), plus a mouse version for cross-species analyses |

🧮 **Why 2,048 bp bins?** $2^{20}/2^{11} = 512$, so the window divides evenly and the map is a convenient 512 × 512. The bin size is also close to the resolution at which Hi-C data are statistically reliable for a single locus: finer bins would mostly contain noise.

## 3. Method, step by step

**3.1 The 1D trunk.** Convolution and max-pooling blocks reduce the sequence from 1 bp to 2,048 bp resolution, then **dilated residual convolutions** widen the receptive field exponentially with depth (the Basenji design; see [Basenji](papers/basenji.md)). The result is one embedding vector per genomic bin.

**3.2 The 1D→2D transformation.** For every pair of bins $(i,j)$ the model forms a pairwise feature by combining the two bin embeddings, typically by **averaging** them (an operation that is symmetric by construction). Relative genomic distance is supplied as an additional feature, since contact probability depends strongly on it.

**3.3 The 2D trunk.** **Dilated convolutions in two dimensions** then propagate information across the map, which is how the model can represent that a boundary at bin $i$ affects contacts between many pairs that straddle it.

**3.4 Symmetrisation.** The output is averaged with its transpose, $M \leftarrow (M + M^\top)/2$, enforcing the physical fact that contact between $i$ and $j$ is the same as between $j$ and $i$. This halves the effective number of free parameters in the output and removes a source of inconsistency.

**3.5 Multi-task heads.** A linear head per cell type reads the shared 2D representation.

⚖️ **The consequence of a sequence-only input.** Because DNA is identical in all cell types, the only way Akita can differ between cell types is through its per-cell-type head applied to the *same* representation. It can therefore capture systematic differences (for example that one cell type has generally sharper boundaries) but **cannot predict an unseen cell type at all**, and cannot capture cell-type-specific folding that arises from differential CTCF binding rather than from sequence.

## 4. Targets: why log(observed/expected)?

Raw Hi-C contact frequency falls off steeply with genomic distance, roughly as a power law, and this decay accounts for most of the variance in a contact map. A model trained on raw counts could obtain a high correlation simply by reproducing the decay curve while getting every TAD boundary wrong.

Dividing by the **expected** contact frequency at the same distance (computed from the genome-wide average) and taking the logarithm removes this trivial component, so the loss concentrates on **enrichment relative to distance**: domains, boundaries and focal loops.

🧮 *Worked intuition.* If two bins 200 kb apart have an observed frequency three times the genome-wide average for 200 kb, their target is $\log 3 \approx 1.1$, regardless of whether 200 kb contacts are common or rare overall. The same enrichment at 50 kb and at 500 kb therefore receives the same target, which is what makes the model comparable across distances.

## 5. Evaluation

| Metric | What it measures | Caveat |
|---|---|---|
| Pearson/Spearman correlation on log(obs/exp) maps | Overall agreement after removing distance decay | Still dominated by near-diagonal bins, which are the easiest |
| **Distance-stratified correlation** | Accuracy separately at each genomic separation | The honest view: accuracy typically falls with distance |
| **Insulation score correlation** | Agreement of boundary strength along the diagonal | Blind to focal loops and to long-range contacts |
| Held-out regions and species | Generalisation | Sequence similarity between folds can still leak |

**Interpretation experiments.** In silico mutagenesis (mutate a region, re-predict, measure the change) and **motif insertion** (place a CTCF motif into a neutral background and vary its orientation) show that **convergent CTCF motifs** create boundaries and loops, that disrupting a CTCF site reduces insulation, and that predicted effects of known deletions and inversions match published experiments.

## 6. Results in one paragraph

Akita reproduces TAD structure and many focal loops from sequence alone, recovers the convergent-CTCF rule without being told it, and predicts the folding consequences of structural variants. It performs worst in regions whose structure is cell-type-specific in a way that is not encoded by sequence, and at long distances.

## 7. Limitations

- **No new cell types** (the fundamental sequence-only limitation).
- 1 Mb window: compartments and very long-range structure are out of reach (addressed by [Orca](papers/orca.md)).
- 2,048 bp bins: fine loop anchors are blurred.
- MSE on log(obs/exp) treats all bins equally, so sparse long-range bins with noisy estimates contribute as much as well-measured ones.
- Trained on a handful of cell lines, which are not representative of primary tissue.
- Attribution by in silico mutagenesis is expensive at this scale and can be unstable to window placement.

## 8. Exam-style questions

**Q1 (2 pts).** Why does Akita predict log(observed/expected) rather than raw contact counts, and what does its sequence-only input imply for new cell types?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Contact frequency in Hi-C decays steeply with genomic distance, and this decay explains most of the variance in a raw contact map, so a model trained on raw counts could score well simply by reproducing the distance-decay curve while misplacing every domain boundary. Dividing each observed value by the expected value at the same genomic separation and taking the logarithm removes this component, so the training signal consists of enrichment relative to distance, which is where TADs, boundaries and loops live, and the targets become comparable across separations. Because the model's only input is DNA sequence, which is identical in every cell type, it cannot distinguish cell types except through fixed per-cell-type output heads, and it therefore cannot predict folding in a cell type that was not in its training set, unlike models such as C.Origami or UniversalEPI that additionally receive cell-type-specific CTCF or accessibility tracks.

**Grading keywords:** distance decay dominates raw counts (0.75); obs/exp isolates structure and makes distances comparable (0.5); sequence identical across cell types, so no unseen cell type (0.75).

</details>

**Q2 (1.5 pts).** Explain the 1D→2D step and why the output is symmetrised.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The convolutional trunk produces one embedding vector per genomic bin, but the prediction target is defined on pairs of bins, so the model forms a two-dimensional tensor in which the entry for bins i and j is built by combining their two embeddings, usually by averaging them, together with a feature encoding their genomic separation; two-dimensional dilated convolutions then refine this map so that information about a boundary can propagate to all pairs that straddle it. The output is symmetrised by averaging the predicted matrix with its transpose because a contact between i and j is physically the same event as a contact between j and i, so enforcing this removes an inconsistency the network could otherwise produce and effectively halves the number of independent values it has to get right.

**Grading keywords:** pairwise combination of bin embeddings plus distance feature (0.5); 2D convolutions propagate boundary information (0.5); symmetry is physical, removes inconsistency (0.5).

</details>

**Q3 (1.5 pts).** You want to test whether Akita has learned the convergent-CTCF rule rather than memorising loci. Design the experiment.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** I would construct synthetic input sequences consisting of a neutral or shuffled background into which I insert a pair of CTCF motifs at a fixed separation, and then systematically vary their relative orientation across the four possibilities, convergent, divergent and the two tandem arrangements, as well as the separation between them and the affinity of each motif. For each configuration I would record the predicted contact enrichment between the two insertion points and the predicted insulation at each site. If the model has learned the rule rather than the loci, the convergent arrangement should produce a markedly stronger focal enrichment than the divergent one at matched separation and affinity, the effect should weaken as affinity is reduced, and none of this should depend on which background sequence was used. As a negative control I would insert motifs of unrelated transcription factors and verify that they produce no comparable enrichment.

**Grading keywords:** insertion into neutral background (0.5); systematic variation of orientation, spacing, affinity (0.5); expected convergent-versus-divergent contrast plus negative control (0.5).

</details>

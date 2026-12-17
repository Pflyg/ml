# AlphaFold 2: Highly Accurate Protein Structure Prediction

**Paper:** Jumper, J. *et al.* "Highly accurate protein structure prediction with AlphaFold." *Nature* 596, 583–589 (2021). [doi:10.1038/s41586-021-03819-2](https://doi.org/10.1038/s41586-021-03819-2) · Proteome follow-up: Tunyasuvunakool, K. *et al.*, "Highly accurate protein structure prediction for the human proteome," *Nature* 596, 590–596 (2021) · Open reproduction: **OpenFold** (Ahdritz *et al.*, *Nature Methods* 2024)
**Lecture link:** L5 (folding), paper presentation 4. Contrast: RGN2 (paper presentation 5) for orphan proteins; RoseTTAFold; ESMFold.
**Keywords:** MSA, multiple sequence alignment, co-evolution, Evoformer, pair representation, triangle attention, triangle multiplicative update, structure module, invariant point attention, IPA, recycling, FAPE loss, pLDDT, PAE, CASP14, GDT_TS, lDDT, TM-score, self-distillation, noisy student, templates, ablation

**Recent (2025–26):** [AlphaFold 3 and Boltz-2](papers/alphafold3-boltz2.md) — diffusion, complexes and affinity.

> **TL;DR.** AlphaFold 2 maps an amino-acid sequence plus its **MSA** (and optional templates) to 3D atomic coordinates. The **Evoformer** jointly refines an MSA representation and a **pair representation** using attention with **triangle updates** that enforce geometric consistency. A **structure module** with **invariant point attention** builds backbone frames and side chains. Iterative **recycling** and the **FAPE** loss complete the model. It reached near-experimental accuracy at CASP14.

> **🧭 EXAM USE.** The examinable mechanics are the **two representations** (MSA and pair), the **triangle updates** that enforce geometric consistency, **invariant point attention**, **FAPE** and **recycling** — plus the single biggest limitation, dependence on **deep MSAs**. For a longer answer, know the **ablation ranking** (§6): end-to-end training, IPA and recycling matter most; templates matter least.

---

## 0. The problem, in plain terms

🧮 **What is being solved.** A protein is made as a linear chain of amino acids, specified directly by a gene. It then folds into a specific 3D shape, and **the shape is what does the work** — an enzyme's active site, an antibody's binding pocket, a channel's pore are all geometric arrangements of residues that may be far apart along the chain. So the practical question is: **given the sequence, what is the shape?**

**Why it was hard for fifty years.** Three reasons worth stating.

| Obstacle | Explanation |
|---|---|
| **The search space is astronomical** | Each residue has several rotatable backbone and side-chain angles; with a few hundred residues the number of conformations vastly exceeds anything enumerable (this is Levinthal's paradox — a protein cannot be searching randomly, since it folds in milliseconds) |
| **The energy function is not accurate enough** | Physics-based folding requires summing many small, near-cancelling terms — hydrogen bonds, van der Waals, hydrophobic burial, solvation — and small errors accumulate into the wrong global minimum |
| **Experimental structures are slow and biased** | X-ray crystallography, NMR and cryo-EM each take months to years per structure, and they work best on soluble, well-behaved, crystallisable proteins, so the Protein Data Bank is both small (~10⁵ structures) relative to known sequences (~10⁸) and systematically unrepresentative |

**The gap that mattered.** Sequences are cheap and structures are expensive, so the vast majority of known proteins had no structure. CASP, a biennial blind competition, measured progress: before 2018 the field was far from experimental accuracy on hard targets.

🧮 **The key insight AlphaFold 2 exploits — co-evolution, which should be stated before any architecture.** If two residues are in physical contact in the folded protein, a mutation at one is often destabilising unless compensated by a mutation at the other. Over evolutionary time, contacting pairs therefore **mutate in a correlated way**. So if you collect many homologous sequences from other organisms and align them (a **multiple sequence alignment**), then columns that covary are candidate contacts. This converts structure prediction into a statistical problem about an alignment — and it explains, in one step, the model's central strength and its central weakness: **everything depends on having enough homologous sequences to see the correlations.**

⚖️ **Why AlphaFold 2 beat earlier co-evolution methods.** Earlier methods extracted contacts from the MSA as a *separate, upstream step* and then fed a contact map to a folding procedure. AlphaFold 2 instead learns the MSA representation and the structure **end-to-end, jointly, with recycling**, so the emerging structure feeds back to reinterpret the alignment. The ablations (§6) show this end-to-end coupling is where most of the performance comes from — not any single clever module.

---

## 0b. The lineage: what came before, and what each step added

🧮 **Understanding AlphaFold 2 means understanding what it replaced.** The field moved through four distinct stages, and each is a lesson about where the gain came from.

| Stage | Representative methods | How it worked | What it could not do |
|---|---|---|---|
| **1. Physics and fragments** (1990s–2000s) | Rosetta, I-TASSER | Assemble fragments of known structures and minimise an energy function | Energy functions are not accurate enough; the search space is astronomical |
| **2. Statistical co-evolution** (~2011–2016) | DCA, EVfold, plmDCA, PSICOV | Extract correlated mutations from an MSA to infer contacts, disentangling **direct** couplings from **indirect** ones transmitted through chains of contacts | Needs very deep MSAs; gives a sparse contact map, which still has to be folded |
| **3. Deep contact/distance prediction** (2017–2019) | RaptorX-Contact, TripletRes, **AlphaFold 1**, trRosetta | A deep residual CNN predicts contacts or a **distogram** from MSA features, then a *separate* folding step builds coordinates | **Two-stage**: the folding step cannot inform the distance prediction, so errors in stage 1 are uncorrectable |
| **4. End-to-end** (2020–) | **AlphaFold 2**, RoseTTAFold | One differentiable network from MSA to coordinates, with the structure feeding back to reinterpret the alignment | — |

**The numbers that make the jump concrete.** (cite index="186-1">AF2 achieved a GDT score greater than 90, meaning it can produce structural models comparable to experimental ones, while the best performing method at CASP13 — which was the first version of AlphaFold — reached a GDT score below 60.</cite> (cite index="187-1">Reported CASP13 AlphaFold averages are about 72.4 GDT_TS over all targets and 60.1 on high-difficulty targets.</cite>

⚖️ **What AlphaFold 1 already had, and what it lacked — the most instructive comparison on this page.** AlphaFold 1 ("Improved protein structure prediction using potentials from deep learning", *Nature* 577:706, 2020) already predicted a **distogram**, a distribution over pairwise distances, from MSA features using a deep residual convolutional network; (cite index="182-1">the distance distributions it used at CASP13, thresholded to contacts, were compared against the two best-ranked contact prediction methods, RaptorX-Contact and TripletRes.</cite> It then converted the distogram into a differentiable **potential** and ran gradient descent on torsion angles to produce coordinates.

So AlphaFold 1 had the deep network, the MSA, and the distogram. **What it did not have was end-to-end differentiability**: the folding stage optimised against a *frozen* distogram, so if the distogram was wrong, nothing downstream could fix it, and the structure could not tell the network to reconsider the alignment. AlphaFold 2 made the whole path differentiable and added recycling, so structure and alignment interpretation are refined **together**. **The AF2 ablations (§6) confirm this is where most of the gain lives**: removing end-to-end structure gradients is among the largest losses, while removing templates costs little.

🧮 **The one-axis summary, worth memorising.** (cite index="181-1">RaptorX-Contact and trRosetta are MSA-based, two-stage, residual-CNN, SE(3)-invariant; AlphaFold 2 is MSA-based, end-to-end, Evoformer plus structure module, SE(3)-equivariant; RoseTTAFold is MSA-based, end-to-end, a three-track network, SE(3)-equivariant; ESMFold replaces the MSA with a language model and is end-to-end.</cite> Three axes separate every method in this table: **where the information comes from** (MSA or language model), **whether it is staged or end-to-end**, and **how it handles rotational symmetry** (invariant features versus equivariant coordinates).

⚖️ **RoseTTAFold, the independent confirmation.** Published alongside AF2, (cite index="178-1">RoseTTAFold uses a three-track neural architecture that processes amino-acid sequence features (1D), spatial relationships between residues (2D) and three-dimensional coordinate information (3D) in parallel channels; at CASP14 its global accuracy for distantly homologous proteins with under 25% sequence identity reached about 70 GDT_TS, roughly a 42% improvement over RosettaCM.</cite> **That it reached broadly comparable territory by a different route is important evidence**: it shows the leap was not a quirk of one architecture but a consequence of the end-to-end idea, which two independent groups arrived at simultaneously. AF2 remained ahead — (cite index="187-1">reported averages put AlphaFold 2 above RoseTTAFold on both all-target and high-difficulty GDT_TS, with TM-score above 0.9 on 94% versus 78% of targets</cite>, though such third-party comparison tables should be checked against the primary papers.

## 1. Inputs → outputs

| | Content |
|---|---|
| **Input** | Target sequence (length $L$); **MSA** ($N_{\text{seq}} \times L$) retrieved by searching genetic databases; **templates** (optional) — known structures of related proteins |
| **Internal representations** | MSA representation $N_{\text{seq}} \times L \times c_m$; **pair representation** $L \times L \times c_z$ (one vector per residue *pair*) |
| **Output** | 3D coordinates for all heavy atoms; **pLDDT** per residue (local confidence, 0–100); **PAE** (predicted aligned error for each residue pair); a distogram (distribution over pairwise distances) |

🧮 **Why there are two representations, which is the first thing to understand about the architecture.** The MSA representation is indexed by (sequence, residue) and holds evolutionary information — what appears at each position across homologues. The pair representation is indexed by (residue, residue) and holds **geometric** information — what is known about the relationship between two positions. These are different objects answering different questions, and the Evoformer's job is to pass information between them: evolution constrains geometry (covarying columns imply contact), and geometry constrains the reading of evolution (if $i$ and $j$ are known to be close, that changes what a correlation between them means). **The pair representation is effectively a learned, continuously refined contact map**, which is why the architecture can be read as "do contact prediction and folding simultaneously rather than in sequence".

⚖️ **Why pLDDT and PAE are not decoration.** A prediction without a confidence estimate cannot be used: a biologist needs to know which parts of the model to trust. **pLDDT** is per-residue and answers "is this region's local geometry right?"; **PAE** is per-pair and answers "if I align on domain A, how wrong is domain B's position?" — which is the question that matters for multi-domain proteins, because two domains can each be individually accurate while their relative orientation is unknown. pLDDT alone cannot express that, and reporting only pLDDT for a multi-domain protein is a standard error. A further consequence, discovered after publication: **low pLDDT is itself informative**, correlating with intrinsic disorder, so the model doubles as a disorder predictor.

---

## 2. Architecture

**1. Evoformer (48 blocks).** Row-wise MSA attention **biased by the pair representation**; column-wise attention (across sequences — this is where co-evolution is read); an **outer-product mean** sends MSA → pair. The pair is updated with **triangle multiplicative updates** and **triangle self-attention**: edge $(i,j)$ is updated from edges $(i,k)$ and $(k,j)$.

🧮 **Why the triangle updates, and why this is the most elegant idea in the paper.** Distances must satisfy the **triangle inequality**: if $i$ is close to $k$ and $k$ is close to $j$, then $i$ cannot be far from $j$. An unconstrained $L \times L$ array of pair features has no reason to respect that — it could assert a geometrically impossible set of distances. Updating edge $(i,j)$ from the two edges $(i,k)$ and $(k,j)$ for all $k$ builds the constraint into the computation, so the pair representation is pushed toward **geometric self-consistency** before any coordinates exist. This is the same principle as elsewhere in the course: a known constraint belongs in the architecture rather than being learned approximately — compare [Akita](papers/akita.md)'s output symmetrisation, [Caduceus](papers/dna-language-models.md)'s reverse-complement equivariance, and [Boltz steering](papers/alphafold3-boltz2.md)'s physics at sampling time.

**2. Structure module.** Each residue is a **rigid frame** (a rotation and a translation — the "residue gas"). **Invariant point attention** predicts updates to these frames, then torsion angles place the side chains.

🧮 **Why invariant point attention.** A protein's structure is defined up to global rotation and translation: rotating the whole molecule changes every coordinate but changes nothing physical. A network operating on raw coordinates would have to learn this invariance from data, wasting capacity and never achieving it exactly. IPA is constructed so that its output is **invariant to global rotation and translation by design**, so the model cannot be confused by an arbitrary choice of reference frame. Representing residues as frames rather than points also makes side-chain placement natural, since a side chain's position is best expressed relative to its own backbone.

**3. Recycling (≈3 iterations).** Outputs — the pair representation, MSA first row and predicted coordinates — are fed back as inputs and the whole network runs again.

🧮 **Why recycling works, and why it is cheap.** Folding is a chicken-and-egg problem: a better structure hypothesis would let you read the alignment better, and a better alignment reading would give a better structure. Recycling resolves it by alternating, giving the effect of a much deeper network **without additional parameters**, since the same weights are reused. Gradients are not propagated through all iterations, which keeps memory tractable. The ablations show this is one of the largest contributors (§6).

---

## 3. Training and losses

- **Data:** PDB structures with a date cut-off before CASP14, plus **self-distillation** (the "noisy student" step): the trained model predicts structures for ~350,000 unlabelled sequences from a sequence database, high-confidence predictions are retained, and the model is retrained on PDB plus these predictions.
- **FAPE (frame aligned point error):** the main structural loss. Predicted and true atom positions are compared **in each residue's local frame**, and errors are averaged over all frames.
- **Auxiliary losses:** distogram, **masked MSA** prediction (BERT-like), pLDDT prediction, and violation (clash and bond-geometry) losses.

🧮 **Why FAPE rather than RMSD.** RMSD requires a global superposition, and a single global alignment is dominated by the largest domain, so a correct domain in the wrong relative position may score similarly to a globally distorted structure. FAPE instead evaluates the structure from the point of view of **every residue in turn**: for each frame, are all other atoms where they should be relative to *me*? This makes the loss sensitive to local *and* relative-domain errors, is invariant to global orientation by construction, and — a subtle but important property — is **not invariant to reflection**, so it cannot be satisfied by a mirror-image structure, which a distance-based loss could.

🧮 **Why self-distillation helps, which is initially counter-intuitive.** Training on the model's own predictions appears to add no information. It helps for two reasons. First, **coverage**: the PDB is biased toward crystallisable proteins, while the sequence databases span far more of protein space, so distillation exposes the model to regions of sequence space with no experimental structures. Second, **confidence filtering is a real signal**: keeping only high-pLDDT predictions means the added data are enriched for cases the model gets right, so the student learns to be confident in that regime and the procedure amplifies reliable behaviour rather than noise. This is the standard noisy-student argument, and the ablations confirm a substantial contribution (§6).

---

## 4. Evaluation

| Metric | Meaning |
|---|---|
| **GDT_TS** | Percentage of Cα atoms within distance cut-offs (1, 2, 4, 8 Å) after superposition — the CASP headline; AF2 median ≈ **92** at CASP14 |
| **lDDT** | Superposition-free local distance agreement; the basis of pLDDT |
| **Backbone RMSD** | ≈ **1 Å** median Cα RMSD at 95% coverage at CASP14 |
| **TM-score** | Fold-level similarity, normalised for length |

⚖️ **Why two families of metric are needed.** GDT_TS and RMSD are **superposition-based**: they align the whole structure, then measure deviation, so they answer "is the global fold right?" but are dominated by the largest well-predicted part. lDDT is **superposition-free**: it compares the set of interatomic distances within a local neighbourhood, so a correctly folded domain scores well even if its placement relative to another domain is wrong. Reporting both separates "right fold" from "right local geometry", and the fact that pLDDT predicts lDDT rather than GDT is why pLDDT is a *local* confidence and must be paired with PAE for global questions.

⚖️ **Why ≈1 Å matters.** The width of a carbon atom is roughly 1.5 Å and typical coordinate uncertainty in a good crystal structure is a few tenths of an ångström, so a median backbone error around 1 Å is comparable to experimental uncertainty for well-determined regions. **That is what "near-experimental accuracy" means** — and it is a claim about the median, not about every target, which is why the limitations below matter.

---

## 5. Limitations

- **Needs deep MSAs.** Accuracy degrades as the number of homologous sequences falls, so orphan proteins, rapidly evolving proteins (many viral proteins), and *de novo* designed sequences with no natural homologues are poorly predicted. This is the limitation RGN2 and ESMFold target by replacing the MSA with a protein language model.
- **A single static structure.** No conformational ensemble, no dynamics, no allostery. Many proteins function by changing shape, and AF2 returns one shape — often the most populated or most crystallised one.
- **No ligands, cofactors, ions, nucleic acids or modified residues**; multimers came later (AlphaFold-Multimer), and arbitrary chemistry only with [AlphaFold 3](papers/alphafold3-boltz2.md).
- **Does not reliably predict the effect of point mutations** on stability or function. A single substitution usually changes the MSA negligibly, so the prediction barely moves — which means AF2 is **not** a variant-effect predictor, however tempting that use is.
- **Disordered regions** receive low pLDDT, which is useful as a disorder signal but is not a structure.
- **Training-set bias.** The PDB over-represents soluble, crystallisable, globular proteins; membrane proteins, large assemblies and transient states are under-represented.
- **Prediction is not explanation.** The model does not describe a folding *pathway*, so it says nothing about how folding happens or why a sequence misfolds — Levinthal's paradox is bypassed, not resolved.

---

## 6. Ablations: what actually mattered

The paper's ablation study (CASP14 domains, reported as GDT drop; **check Fig. 4a for exact values before quoting numbers**) is the most useful part of the paper for an exam, because it separates the genuinely load-bearing components from the decorative ones.

| Component removed | Effect | Interpretation |
|---|---|---|
| **End-to-end structure gradients** (structure module not trained jointly) | **Large** | The single most important design decision: coupling structure learning to MSA interpretation, rather than running contact prediction then folding, is where the gain lives |
| **Invariant point attention** (replaced by a plain MLP) | **Large** | Geometric inductive bias is doing real work, not cosmetic |
| **Recycling** | **Large** | Iterative refinement is worth more than extra parameters would be |
| **Self-distillation / noisy student** | **Substantial** | Coverage beyond the PDB matters |
| **Masked-MSA auxiliary loss** | **Moderate** | Forces genuine use of the alignment rather than of the query row alone |
| **Auxiliary distogram loss** | **Moderate** | Gives the pair representation a direct geometric target |
| **Raw MSA** (using only cluster centres) | **Moderate** | Full alignment depth carries information beyond representatives |
| **Templates** | **Small** | With a deep MSA, templates add little — surprising, and the headline ablation result |

🧮 **Why the templates result is the interesting one.** Templates are *known structures of relatives* — intuitively the most directly useful input imaginable, and the mainstay of classical homology modelling. That removing them costs little means the co-evolutionary signal in a deep MSA already contains what a template would supply, so the model is not performing homology modelling with extra steps. **This is the result that establishes AF2 as a genuinely different kind of method**, and it also explains the failure mode: when the MSA is shallow, templates become important again, which is why template availability matters most for exactly the orphan proteins where AF2 is weakest.

⚖️ **How to use an ablation table in an answer.** Note the pattern: the large effects are all about **how the model is trained and iterated** (end-to-end, recycling, distillation) and about **geometric inductive bias** (IPA), while the small effects are about **extra inputs** (templates). The general lesson, which transfers to every other model on this site, is that architecture and training procedure dominate input enrichment — and that a paper without an ablation table has not shown which of its ideas was responsible for its result. (Compare [Cerberus](papers/cerberus.md), which holds architecture and data fixed and swaps one block, and [Decima](papers/decima.md), which changes four things at once and cannot attribute its gain.)

---

## 7. Improvements proposed since

| Direction | Work | What it addresses |
|---|---|---|
| **Remove the MSA dependence** | RGN2, **ESMFold** — use a protein language model instead of an alignment | The central limitation: orphan proteins, designed sequences, speed (no database search) |
| **Complexes** | AlphaFold-Multimer | Protein–protein interfaces |
| **Arbitrary chemistry** | **[AlphaFold 3](papers/alphafold3-boltz2.md)** — diffusion decoder replacing the structure module | Ligands, nucleic acids, ions, modified residues |
| **Affinity, not just structure** | **[Boltz-2](papers/alphafold3-boltz2.md)** | For drug discovery the structure is instrumental; affinity is the endpoint |
| **Openness and reproduction** | **OpenFold**, and later Boltz/Chai-1/Protenix/OpenFold3 | Independent verification; OpenFold additionally revealed training dynamics and showed accuracy with far less training data than assumed |
| **Ensembles and dynamics** | MSA subsampling, AlphaFlow and related | The single-structure limitation |
| **Coverage** | AlphaFold Protein Structure Database | Predicted structures for whole proteomes — the proteome paper's contribution |

⚖️ **Which of these actually addresses the deepest limitation?** The MSA-free direction, because every other improvement extends scope while inheriting the same evidential foundation: AlphaFold 3 and Boltz-2 still use MSAs, so a target with a shallow alignment remains hard no matter how much chemistry the decoder can represent. **Scope and foundation are different axes**, and most of the progress since 2021 has been on scope.

---

## 8. Exam-style questions

**Q1.** What do the MSA and pair representations encode, and why are triangle updates needed?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The two representations are indexed differently and answer different questions. The MSA representation has dimensions of number of sequences by length by channels, so it is indexed by sequence and residue position, and it holds evolutionary information, namely which amino acids appear at each position across homologous proteins and how those appearances covary. The pair representation has dimensions of length by length by channels, so it is indexed by a pair of residues, and it holds geometric information about the relationship between two positions; it functions in effect as a learned and continuously refined contact map. The Evoformer's purpose is to pass information between them, because evolution constrains geometry, in that covarying columns imply contact, and geometry constrains the reading of evolution, in that knowing two residues are close changes what a correlation between them means. Triangle updates are needed because an unconstrained array of pairwise features has no reason to be geometrically realisable: distances must satisfy the triangle inequality, so if residue i is close to residue k and k is close to j then i cannot be far from j, yet nothing in a general attention mechanism enforces this and the representation could assert an impossible set of distances. Updating edge i-j using the two edges i-k and k-j for every intermediate k builds the constraint into the computation itself, pushing the pair representation toward geometric self-consistency before any coordinates are produced. This instantiates a principle recurring throughout the course, that a known constraint belongs in the architecture rather than being learned approximately, as with Akita's output symmetrisation and Caduceus's reverse-complement equivariance.

**Grading keywords:** MSA representation indexed by sequence and residue, holding co-evolutionary information (0.5); pair representation indexed by residue pairs, holding geometry, effectively a learned contact map (0.5); information passes both ways, evolution constraining geometry and geometry reframing evolution (0.5); the triangle inequality and why an unconstrained pair array can be geometrically impossible (0.75); updating i-j from i-k and k-j enforces consistency before coordinates exist (0.5); the general principle with a named parallel (0.25).

</details>

**Q2.** Why is FAPE preferable to plain coordinate RMSD as a loss?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because a plain coordinate root-mean-square deviation requires a single global superposition of the predicted and true structures, and that superposition is dominated by the largest well-predicted part of the molecule. The consequence is that a protein whose domains are each individually correct but wrongly positioned relative to one another can score similarly to one that is globally distorted, so the loss gives a poor training signal about exactly the errors that matter most. Frame aligned point error instead evaluates the structure from the point of view of every residue in turn: each residue is represented as a rigid frame comprising a rotation and a translation, and for each frame the loss asks whether all other atoms lie where they should relative to that residue, with the errors then averaged over all frames. This makes the loss sensitive simultaneously to local geometry and to the relative placement of distant parts, and it is invariant to global rotation and translation by construction, which is correct because a protein's structure is defined only up to a rigid motion and the model should not be penalised for an arbitrary choice of reference frame. A further and subtler property is that frame aligned point error is not invariant to reflection, so it cannot be satisfied by a mirror-image structure, whereas a loss defined purely on pairwise distances would be, since reflection preserves all distances; given that protein backbones have a definite handedness this matters. The choice therefore reflects the same reasoning as the triangle updates and invariant point attention, namely building the symmetries of the problem into the model while refusing the ones the problem does not have.

**Grading keywords:** RMSD needs one global superposition, dominated by the largest well-predicted part, so correct-but-displaced domains are not penalised properly (0.75); FAPE evaluates from every residue frame in turn and averages, capturing local and relative-placement error together (0.75); invariant to global rotation and translation by construction, which is correct since structure is defined up to a rigid motion (0.5); not invariant to reflection, so a mirror image cannot satisfy it, unlike a pure distance loss, and backbones are handed (0.5); the shared reasoning with triangle updates and IPA (0.25).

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

**Q10.** Why was protein structure prediction hard for fifty years, and what insight unlocked it?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Three obstacles. The search space is astronomical, since each residue has several rotatable backbone and side-chain angles and a protein of a few hundred residues therefore admits a number of conformations far beyond anything that can be enumerated; this is Levinthal's paradox, the observation that a protein folding in milliseconds cannot be searching randomly. The energy function is not accurate enough, because physics-based folding requires summing many small and largely cancelling contributions from hydrogen bonding, van der Waals interactions, hydrophobic burial and solvation, so small systematic errors accumulate and the predicted global minimum is the wrong one. And experimental structures are slow and biased, since crystallography, nuclear magnetic resonance and cryo-electron microscopy each take months to years per structure and work best on soluble, crystallisable proteins, leaving the Protein Data Bank both small relative to the number of known sequences and systematically unrepresentative. The insight that unlocked the problem is co-evolution. If two residues are in physical contact in the folded protein, a mutation at one is usually destabilising unless compensated by a mutation at the other, so over evolutionary time contacting pairs mutate in a correlated manner; collecting many homologous sequences and aligning them therefore allows candidate contacts to be read off as covarying columns. This converts structure prediction into a statistical problem about an alignment, and it explains in a single step both the method's central strength and its central weakness, namely that everything depends on having enough homologous sequences for the correlations to be visible. What distinguished AlphaFold 2 from earlier co-evolutionary methods is that those extracted contacts as a separate upstream step and then folded them, whereas AlphaFold 2 learns the alignment representation and the structure jointly and end-to-end with recycling, so the emerging structure feeds back to reinterpret the alignment.

**Grading keywords:** astronomical conformational space with Levinthal's paradox (0.5); energy functions summing near-cancelling terms so errors accumulate (0.5); experimental structures slow and biased, leaving the PDB small and unrepresentative (0.5); co-evolution, with the compensatory-mutation mechanism and covarying columns (0.75); the distinction from earlier methods, end-to-end joint learning rather than contacts then folding (0.75).

</details>

**Q11.** What do the ablations show, and why is the template result the interesting one?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The ablations separate the load-bearing components from the decorative ones, and they fall into a clear pattern. The largest losses come from removing end-to-end structure gradients, that is training the structure module jointly rather than separately, from replacing invariant point attention with a plain multilayer perceptron, and from removing recycling; self-distillation contributes substantially; the masked multiple sequence alignment loss, the auxiliary distogram loss and the use of the full alignment rather than cluster representatives contribute moderately; and removing templates costs least. The pattern is that the large effects concern how the model is trained and iterated, together with geometric inductive bias, while the small effect concerns an extra input. The template result is the interesting one because templates are known structures of related proteins, intuitively the most directly useful input imaginable and the entire basis of classical homology modelling; that removing them costs little means the co-evolutionary signal in a deep alignment already contains what a template would supply, so AlphaFold 2 is not performing homology modelling with additional steps but is a genuinely different kind of method. The same result also explains the failure mode, since when the alignment is shallow templates become important again, which is precisely the orphan-protein regime where the model is weakest. The transferable lesson is twofold: architecture and training procedure dominate input enrichment, and a paper without an ablation table has not established which of its ideas produced its result, which is why Cerberus, holding architecture and data fixed while swapping one block, is more informative than a model that changes several things at once.

**Grading keywords:** correctly ranks the large effects, end-to-end gradients, IPA and recycling, with distillation substantial (0.75); the moderate group and templates as smallest (0.5); the pattern, training and inductive bias over input enrichment (0.5); templates are the basis of homology modelling, so their dispensability shows the method is different in kind (0.75); shallow alignments restore template importance, matching the failure mode (0.5); the lesson about ablations, with the Cerberus contrast (0.25).

</details>

**Q12.** Trace the four stages of protein structure prediction and say what each added.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The first stage, running through the nineteen-nineties and two-thousands and represented by Rosetta and I-TASSER, assembled fragments of known structures and minimised an energy function; it was limited because energy functions are not accurate enough, since they require summing many small and largely cancelling terms, and because the conformational search space is astronomical. The second stage, from around 2011, applied statistical co-evolution analysis through methods such as direct coupling analysis, EVfold and PSICOV, extracting correlated mutations from a multiple sequence alignment to infer contacts and, importantly, disentangling direct couplings from indirect correlations transmitted through chains of contacts; it required very deep alignments and produced only a sparse contact map that still had to be folded by a separate procedure. The third stage, from 2017 to 2019, replaced the statistical estimator with a deep residual convolutional network predicting contacts or a full distogram from alignment features, as in RaptorX-Contact, TripletRes, AlphaFold 1 and trRosetta, after which a separate folding step built coordinates; the limitation was that this remained two-stage, so the folding step could not inform the distance prediction and an error in the first stage was uncorrectable. The fourth stage, from 2020, made the entire path from alignment to coordinates differentiable in one network, with the emerging structure feeding back to reinterpret the alignment, which is what AlphaFold 2 and RoseTTAFold did. The quantitative jump is striking: the best CASP13 method, which was AlphaFold 1, reached a global distance test score below sixty, with reported averages of about seventy-two on all targets and sixty on high-difficulty targets, whereas AlphaFold 2 exceeded ninety, which is comparable to experimental accuracy.

**Grading keywords:** stage one, fragments and energy functions, limited by inaccurate energies and search space (0.5); stage two, co-evolution with direct versus indirect coupling disentangling, needing deep MSAs and yielding only contacts (0.75); stage three, deep CNNs predicting contacts or distograms but still two-stage and uncorrectable (0.75); stage four, end-to-end with feedback (0.5); the numbers, below 60 at CASP13 against above 90 at CASP14 (0.5).

</details>

**Q13.** AlphaFold 1 already had a deep network, MSAs and distograms. What exactly did AlphaFold 2 add?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** End-to-end differentiability, and with it the ability for the structure to inform the interpretation of the alignment. AlphaFold 1 predicted a distogram, meaning a distribution over pairwise distances, from multiple sequence alignment features using a deep residual convolutional network, and its distance distributions at CASP13 were benchmarked against the two best-ranked contact prediction methods of that competition, RaptorX-Contact and TripletRes. It then converted that distogram into a differentiable potential and performed gradient descent on torsion angles to generate coordinates. So the deep network, the alignment and the distogram were all present. What was absent was a differentiable path from coordinates back to the alignment representation: the folding stage optimised against a frozen distogram, so an error in the distogram could not be corrected by anything downstream, and the emerging structure could not cause the network to reconsider how it read the alignment. AlphaFold 2 made the whole path differentiable and added recycling, in which the pair representation, the first row of the alignment representation and the predicted coordinates are fed back as inputs and the network runs again, so structure and alignment interpretation are refined jointly rather than sequentially. The paper's own ablations confirm this is where the gain lies, since removing end-to-end structure gradients is among the largest losses while removing templates costs comparatively little, and the ablation ranking generally shows that how the model is trained and iterated matters far more than what extra inputs it is given.

**Grading keywords:** AF1 had the CNN, MSA and distogram, benchmarked against RaptorX-Contact and TripletRes (0.75); AF1 built a potential from the frozen distogram and ran gradient descent on torsions (0.5); the missing piece is a differentiable path back, so distogram errors were uncorrectable and structure could not reinterpret the alignment (0.75); AF2 added end-to-end training plus recycling, refining jointly (0.5); the ablations confirm end-to-end gradients matter most while templates matter least (0.5).

</details>

**Q14.** Why does RoseTTAFold matter for assessing AlphaFold 2?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because it is independent confirmation that the leap was caused by an idea rather than by one group's particular architecture. RoseTTAFold was developed by the Baker laboratory and published alongside AlphaFold 2, using a three-track neural architecture that processes amino-acid sequence features in one dimension, spatial relationships between residues in two dimensions, and three-dimensional coordinate information, with the three channels exchanging information in parallel; at CASP14 its global distance test score for distantly homologous proteins with sequence identity below twenty-five per cent reached approximately seventy, about a forty-two per cent improvement over RosettaCM. That architecture is substantially different from AlphaFold 2's Evoformer plus structure module, yet it shares the decisive property of being end-to-end with coordinate information feeding back into the sequence and pair representations, and it reached broadly comparable territory. Two independent groups arriving simultaneously at the same structural insight, by different implementations, is much stronger evidence that end-to-end coupling of alignment interpretation and structure generation is the operative mechanism than either result alone would be. AlphaFold 2 nonetheless remained ahead, with third-party comparisons reporting higher averages on both all-target and high-difficulty global distance test scores and a template modelling score above zero point nine on ninety-four per cent of targets against seventy-eight per cent, although such third-party tables should be checked against the primary papers before being quoted. The broader methodological point is that independent reimplementation or reinvention is a stronger form of validation than peer review, which is the same argument that applies to the open reproductions of AlphaFold 3.

**Grading keywords:** independent confirmation that the idea rather than the architecture caused the leap (0.75); describes the three-track architecture and its CASP14 result of ~70 GDT_TS at <25% identity, a ~42% gain over RosettaCM (0.75); shares end-to-end feedback despite differing substantially, so simultaneous arrival is strong evidence (0.75); AF2 remained ahead per third-party figures, which should be checked against primaries (0.25); independent reinvention as validation, as with AF3's reproductions (0.25).

</details>

**Q15.** Explain SE(3) invariance versus equivariance and why it separates the generations.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The special Euclidean group in three dimensions comprises rotations and translations, and a protein structure is defined only up to such a transformation, since rotating the whole molecule changes every coordinate while changing nothing physical. A model is invariant if its output is unchanged by such a transformation of the input, and equivariant if its output transforms in the same way as the input. The earlier two-stage methods, such as RaptorX-Contact and trRosetta, were invariant: they predicted distances or contacts, which are scalar quantities unaffected by rotating the molecule, and therefore sidestepped the symmetry entirely by never producing coordinates. The cost is that distances are not a structure, so a separate non-differentiable folding step was required to convert them, which is precisely the two-stage limitation. AlphaFold 2 and RoseTTAFold are equivariant: they produce coordinates, which do transform under rotation, and so must handle the symmetry explicitly rather than avoiding it. AlphaFold 2 does this by representing each residue as a rigid frame comprising a rotation and a translation and by using invariant point attention, which is constructed so that its operation is unaffected by the global reference frame, meaning the model cannot be confused by an arbitrary choice of orientation and need not learn that invariance from data. The frame-based representation additionally makes side-chain placement natural, since a side chain's position is most simply expressed relative to its own backbone, and it is what the frame aligned point error loss operates on. So the invariance-to-equivariance shift is not a detail but the enabling condition for end-to-end prediction: producing coordinates differentiably requires a principled treatment of rotational symmetry, and that is what the structure module provides.

**Grading keywords:** SE(3) is rotations and translations, under which structure is defined only up to a transformation; defines invariance versus equivariance (0.75); earlier methods predicted rotation-insensitive distances, avoiding the symmetry but requiring a separate folding step (0.75); AF2 and RoseTTAFold produce coordinates and so must handle it, via residue frames and invariant point attention (0.75); frames also suit side chains and underpin FAPE (0.5); the shift is the enabling condition for end-to-end prediction (0.25).

</details>

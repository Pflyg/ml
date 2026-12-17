# AlphaFold 3 and Boltz-2: Diffusion, Complexes and Affinity

**Papers:** Abramson, J. *et al.* "Accurate structure prediction of biomolecular interactions with AlphaFold 3." *Nature* (2024) · Passaro, S., Corso, G. *et al.* **Boltz-2**, "Towards accurate and efficient binding affinity prediction," [bioRxiv 2025.06.14.659707](https://doi.org/10.1101/2025.06.14.659707) (June 2025) · **Boltz-1**, "Democratizing biomolecular interaction modeling" (Nov 2024) · related open reproductions: **Chai-1**, **Protenix**, **OpenFold3**.
**Lecture link:** L14 (structure) — the successors to [AlphaFold 2](papers/alphafold2.md). Two changes matter: the **diffusion decoder** and the move from *structure* to *affinity*. Compare [HiCDiffusion](papers/hicdiffusion.md) (diffusion for the same reason, with the same risk).
**Keywords:** AlphaFold 3, Boltz-1, Boltz-2, Chai-1, Protenix, OpenFold3, diffusion, co-folding, Evoformer, Pairformer, MSA, binding affinity, affinity module, PoseBusters, physical validity, Boltz steering, stereochemistry, open weights, non-commercial licence, Runs N' Poses

> **🔑 INPUT → OUTPUT**
>
> | | AlphaFold 2 | AlphaFold 3 / Boltz-2 |
> |---|---|---|
> | **Input** | Protein sequence + MSA (+ templates) | Protein sequence **plus** DNA, RNA, ligands (as SMILES or CCD codes), ions, modified residues — all co-folded together. (cite index="110-1">The AlphaFold and Boltz family use multiple sequence alignment to identify evolutionarily conserved regions.</cite> |
> | **Output** | All-atom coordinates of the protein, plus pLDDT/PAE confidence | All-atom coordinates of the **whole complex**, plus confidence — and in Boltz-2 additionally a **binding affinity** |
> | **Decoder** | (cite index="107-1">Co-evolutionary: MSA + Evoformer; high-accuracy monomer/multimer when the MSA is rich</cite> | (cite index="107-1">Diffusion (co-folding)</cite> — (cite index="110-1">a process called "diffusion" to stochastically explore structural space</cite> |
> | **Boltz-2 scope** | — | (cite index="107-1">Protein + nucleic-acid + ligand / SMILES; binding-affinity-aware</cite> |
> | **Licence** | Open | (cite index="110-1">AlphaFold 3 was released with an open-source, non-commercial license in November 2024</cite>; (cite index="103-1">Boltz-2 weights, inference and training code are released under a permissive open license</cite> |

> **TL;DR.** AlphaFold 2 solved the **protein monomer** and did it with an MSA-driven Evoformer and a deterministic structure module. The successors change two things. **First, scope**: a cell's chemistry is proteins *with* DNA, RNA, ligands, ions and modified residues, so the model must co-fold all of them — which required replacing the protein-specific structure module with a **diffusion decoder** that generates all-atom coordinates for arbitrary chemistry. **Second, the question**: for drug discovery, the structure of a protein–ligand complex is a means and the binding **affinity** is the end, and (cite index="103-1">Boltz-2's key distinctive feature is its ability to predict binding affinity, which measures how tightly small molecules attach to proteins.</cite> Alongside this runs a genuine scientific-process story: AF3's non-commercial licence provoked a wave of **fully open reproductions**.

> **🧭 EXAM USE.** Four things. (1) **Why diffusion was necessary** for arbitrary chemistry, and the **physical-validity price** it brought — this is the mechanistic heart. (2) **Structure versus affinity**, and why a correct pose does not give a binding constant. (3) **PoseBusters-style validity checks** and why accuracy metrics alone are insufficient for generative structure models. (4) **The openness story**, which is examinable as a point about reproducibility.

---

## 0. The problem, in plain terms

🧮 **AlphaFold 2 solved a problem that was not quite the biological one.** It predicts the structure of **a protein chain, alone**. But almost nothing in a cell is a protein chain alone:

- An enzyme works on a **substrate** — a small molecule sitting in its active site.
- A transcription factor works by binding **DNA**.
- A ribosome is protein **and RNA** together.
- Roughly half of all drugs act on a protein by occupying a pocket, so the object of interest is the **protein–ligand complex**, not the protein.
- Many proteins require **metal ions** (zinc fingers, haem iron) or carry **modified residues** (phosphorylation, glycosylation) without which the structure is wrong.

So the practical question after 2021 was not "can we fold a protein" but **"can we predict the structure of the actual assembly"** — protein with its partners, whatever they are. That is AlphaFold 3's problem.

🧮 **And a second problem, which is what Boltz-2 addresses.** Even a perfect protein–ligand structure does not tell a drug discoverer what they need. The question in drug discovery is **how tightly** a compound binds — the **affinity** — because that is what determines whether a compound is a lead or a dead end, and it is what medicinal chemists optimise over thousands of analogues. A structure says *where* a molecule sits; affinity says *whether it stays*. Those are different quantities (§3), and predicting the first does not give you the second.

⚖️ **Why these two problems have different characters.** Extending to arbitrary chemistry is an **expressiveness** problem: the old architecture literally had no way to represent a benzene ring, so the fix is architectural (§1). Predicting affinity is an **information** problem: the quantity is a free energy involving ensembles, entropy and the unbound state, none of which a single predicted structure contains, so the fix is a separate prediction head trained on measured affinities. **Recognising which kind of problem you face is a general diagnostic skill** — architectural problems are solved by changing the model, informational ones only by adding data or a new target.

## 0b. AlphaFold 2 → AlphaFold 3: what changed and why

| | AlphaFold 2 (2021) | AlphaFold 3 (2024) | Why |
|---|---|---|---|
| **Scope** | Protein chains (multimers later) | Proteins + DNA + RNA + ligands + ions + modified residues | The biological object is an assembly (§0) |
| **Trunk** | Evoformer: MSA representation + pair representation, with triangle updates | **Pairformer**: reduced MSA processing, pair representation retained | The MSA stack was expensive; most of the geometric reasoning lives in the pair representation |
| **Decoder** | Structure module: residue frames + invariant point attention + torsions | **Diffusion** over raw atom coordinates | Frames and torsions are protein-specific and cannot represent a ligand (§1) |
| **Output character** | Essentially deterministic | **Generative** — samples | A diffusion model samples from a distribution rather than emitting a mean |
| **Chemistry guarantees** | Built in by the parameterisation | **Learned, hence approximate** | The price of the decoder change (§1–2) |
| **Confidence** | pLDDT, PAE | pLDDT, PAE (plus complex-level measures) | Unchanged in kind |
| **MSA dependence** | Central | **Still present** | The epistemic foundation did not change |

⚖️ **The single most important row is the decoder**, because every other consequence follows from it: arbitrary chemistry becomes expressible, outputs become generative, and chemical validity stops being guaranteed. **If you remember one thing about AF3, remember that it traded a protein-specific parameterisation that guaranteed valid geometry for a general one that has to learn it.**

🧮 **What did *not* change, and why that bounds everything.** AlphaFold 3 still relies on multiple sequence alignments, so every limitation that followed from that in AlphaFold 2 persists unchanged: shallow-alignment targets, including orphan proteins, fast-evolving viral proteins and *de novo* designs, remain hard. It still outputs **one structure**, not an ensemble, so flexibility, allostery and induced fit remain unrepresented. And it still cannot predict the effect of a point mutation reliably, because a single substitution barely changes the alignment. **Scope expanded; the evidential foundation did not** — which is why the MSA-free direction (ESMFold, RGN2) addresses a deeper limitation than AF3 does, even though AF3 is the more celebrated advance.

## 1. Why the structure module had to go

AlphaFold 2's structure module is built around protein geometry: residues as frames, backbone torsions, side-chain rotamers, invariant point attention operating on residue frames. **That is a protein-specific parameterisation**, and it simply has no representation for a small molecule, a metal ion, or a modified nucleotide — there are no residue frames for a benzene ring.

🧮 **Why diffusion solves this, and what it gives up.** A diffusion decoder generates **atom coordinates directly**, starting from noise and denoising toward a structure. It makes no assumption about what the atoms belong to: a protein backbone atom, a ligand carbon and a magnesium ion are all just atoms with coordinates, so arbitrary chemistry is representable with one decoder. That is the enabling change, and it is why AF3 can do what AF2 structurally could not.

**The price is that the model no longer knows chemistry it used to get for free.** AF2's parameterisation guaranteed, by construction, that bond lengths and angles were physically sensible — it generated torsions within an idealised geometry, so a chemically impossible backbone was not expressible. A diffusion model over raw coordinates has **no such guarantee**: nothing stops it from placing two atoms in the same location, producing the wrong chirality, or generating a non-planar aromatic ring. The chemistry that was previously hard-coded must now be **learned from data**, and learned constraints are satisfied approximately rather than exactly.

⚖️ **This is exactly the [HiCDiffusion](papers/hicdiffusion.md) trade-off, one domain over.** There, a diffusion model produces sharper, more realistic-looking contact maps than a regression model, because a regression trained on MSE predicts a blurred conditional mean while a generative model samples from the distribution — and the risk is that a sharp, plausible output is more convincing without being more correct. Here the identical structure appears: the diffusion decoder produces complete, realistic all-atom structures including ligands, and the risk is **physically invalid structures that look like structures**. In both cases the remedy is the same: evaluate validity separately from accuracy.

---

## 2. Physical validity and Boltz steering

(cite index="106-1">Benchmarks report predicted structures, confidence scores, reference RMSD and lDDT-PLI measurements, PoseBusters checks and training-set similarity measures for AlphaFold3, Boltz-1, Boltz-1x, Boltz-2, Chai-1 and Protenix.</cite>

🧮 **Why PoseBusters-style checks are a different kind of metric.** RMSD and lDDT-PLI measure **accuracy** — how close the prediction is to the experimental structure. PoseBusters checks measure **validity** — whether the predicted structure is chemically possible at all: bond lengths and angles within tolerance, no steric clashes, correct stereochemistry, planar aromatic rings, the ligand not passing through the protein. These are orthogonal. A prediction can be accurate on average and invalid; it can also be valid and wrong. **Reporting accuracy alone is insufficient for a generative structure model**, because the failure mode introduced by generation is precisely invalidity, and an invalid pose is useless downstream however good its RMSD — you cannot run molecular dynamics or compute an interaction energy from a structure with clashing atoms.

(cite index="110-1">Boltz and Boltz-2 introduce "Boltz steering", a feature that applies simple phys[ics]</cite> constraints during sampling.

⚖️ **Why steering at inference rather than better training.** Physical constraints are **hard** constraints that a learned model satisfies only softly. Rather than hoping more data teaches chemistry exactly, steering intervenes during the denoising trajectory to push samples toward physically valid configurations — the knowledge that AF2 had hard-coded is reintroduced as an inference-time prior. This is a pragmatic and honest acknowledgement that **generative models should not be asked to learn things that can be stated exactly**, and the same argument applies to [Akita](papers/akita.md)'s symmetrisation and [Caduceus](papers/dna-language-models.md)'s reverse-complement equivariance: a known constraint belongs in the architecture or the sampler, not in the training data.

---

## 3. From structure to affinity

(cite index="104-1">Boltz-2 is a structural biology foundation model that exhibits strong performance for both structure and affinity prediction</cite>, and (cite index="103-1">its key distinctive feature is its ability to predict binding affinity, which measures how tightly small molecules attach to proteins.</cite>

🧮 **Why a correct pose does not give you an affinity — the conceptual point.** Binding affinity is a **free energy** difference between bound and unbound states: $\Delta G = \Delta H - T\Delta S$. A predicted structure gives one configuration of the bound state and says nothing about (i) the **ensemble** — binding involves distributions of conformations, not single poses; (ii) **entropy**, including the loss of ligand and side-chain flexibility on binding and the release of ordered water; (iii) **desolvation**, the energetic cost of stripping water from both partners; (iv) the **unbound state** at all, which is half the thermodynamic cycle and which structure prediction never models. Two ligands can bind in nearly identical poses with affinities differing by orders of magnitude. **So affinity is not readable off a structure, and an affinity module is a genuinely separate prediction task, not a post-processing step.**

⚖️ **Why this is the right target and why it is hard to evaluate.** For drug discovery the structure is instrumental: what matters is whether a compound binds tightly and selectively. But affinity data are messy — measured by different assays (IC₅₀, K_d, K_i) that are not interchangeable, in different laboratories, with systematic offsets, and heavily biased toward compound series around known chemotypes. A model can therefore score well by **recognising the series** rather than by understanding binding, which is the same retrieval-versus-prediction confound seen in [the perturbation literature](papers/virtual-cell-challenge.md) and in [GET](papers/get.md)'s nearest-cell-type baseline. **The decisive evaluation is prospective on chemotypes absent from training**, and training-set similarity must be reported — which is why benchmarks now include (cite index="106-1">training-set similarity measures</cite> alongside accuracy.

⚠️ Note the honest framing in the paper itself: (cite index="104-1">a moderate improvement of Boltz-2 over Boltz-1, narrowing the gap between the proposed open models and proprietary ones.</cite> "Moderate" and "narrowing the gap" are not "solved", and independent work on (cite index="112-1">the reliability of AI methods in drug discovery, evaluating Boltz-2 for structure and binding affinity prediction</cite> exists for a reason.

---

## 4. The openness story

(cite index="110-1">Google released AlphaFold3 with an open-source, non-commercial license in November 2024. That episode spurred the development of Boltz-1, the first iteration of which was published as a preprint on November 20, 2024. Loosely speaking, Boltz-1 can be thought of as a fully open-source version of AlphaFold3 with an additional "affinity prediction" branch added on. Boltz-2 was announced in June 2025.</cite>

| Model | Status |
|---|---|
| **AlphaFold 3** | Non-commercial licence; initially weights restricted |
| **Boltz-1 / Boltz-2** | (cite index="103-1">Weights, inference and training code under a permissive open license</cite> |
| **Chai-1** | (cite index="107-1">Diffusion, AF3-class; multi-chain protein complexes, ligands by CCD code</cite> |
| **Protenix** | (cite index="105-1">Advancing structure prediction through a comprehensive AlphaFold3 reproduction</cite> |
| **OpenFold3** | (cite index="107-1">Diffusion, AF3-class, open; same scope as Boltz, fully open weights</cite> |

🧮 **Why this belongs in a methods course and not just in a news item.** Three substantive points. **(i) Reproduction is validation.** Several independent groups rebuilding AF3 from its description and reaching comparable performance is strong evidence that the published method is correct and complete — a stronger form of verification than peer review. **(ii) Licensing determines who can evaluate.** A model whose weights cannot be freely run cannot be independently benchmarked, stress-tested or ablated, so claims about it rest on the authors' own evaluation; the open reproductions are what made the comparative benchmarks possible. **(iii) It changed the baseline.** Because open AF3-class models exist, any new method must now beat them, and the relevant comparison is no longer "better than AlphaFold 2" but "better than Boltz-2, OpenFold3, Chai-1 and Protenix on the same benchmark with the same validity checks". **Note the contrast with [State](papers/state.md)**, where non-commercial terms were flagged as a practical limitation — the structure field resolved that problem and the perturbation field has not.

---

## 5. Limitations

- **Physical validity is not guaranteed** by a diffusion decoder and must be checked separately; steering mitigates but does not prove correctness (§2).
- **MSA dependence persists** — (cite index="110-1">the AlphaFold and Boltz family use multiple sequence alignment to identify evolutionarily conserved regions</cite>, so targets with shallow alignments remain hard, which is the same limitation as [AlphaFold 2](papers/alphafold2.md).
- **One structure, not an ensemble**: a single predicted pose does not represent conformational flexibility, allostery or induced fit, and the biology of binding is ensemble biology (§3).
- **Affinity evaluation is confounded** by assay heterogeneity (IC₅₀, K_d and K_i are not interchangeable), laboratory offsets and chemotype bias, so training-set similarity must be reported and prospective evaluation on novel chemotypes is the only decisive test (§3).
- **Gains are described as moderate** by the authors themselves (§3).
- **Ligand input format matters in practice**: (cite index="107-1">Chai-1 rejects CCD codes and requires SMILES, whereas Boltz and OpenFold3 accept both</cite> — a mundane but real interoperability issue when comparing methods.
- **No kinetics, no mechanism**: neither on-rate nor off-rate nor the binding pathway is predicted, and these frequently matter more than affinity for drug behaviour.
- **Training data are structural databases**, which are biased toward crystallisable, soluble, well-behaved complexes — membrane proteins, disordered regions and transient interactions are under-represented.

---

## 6. Exam-style questions

**Q1.** Why did AlphaFold 2's structure module have to be replaced to handle ligands?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because AlphaFold 2's structure module is built around a protein-specific parameterisation and has no representation for anything that is not a protein. It treats residues as rigid frames, generates backbone torsion angles and side-chain rotamers within an idealised geometry, and applies invariant point attention operating on those residue frames; none of these constructs has a counterpart for a small molecule, a metal ion or a modified nucleotide, since there are no residue frames for a benzene ring and no rotamer library for an arbitrary ligand. A diffusion decoder solves the problem by generating atom coordinates directly, beginning from noise and denoising toward a structure, and because it makes no assumption about what an atom belongs to, a protein backbone atom, a ligand carbon and a magnesium ion are all simply atoms with coordinates, so arbitrary chemistry becomes representable within a single decoder. That is the enabling change and the reason AlphaFold 3 can co-fold proteins together with DNA, RNA, ligands, ions and modified residues whereas AlphaFold 2 structurally could not. The price is that the model loses chemical knowledge it previously obtained for free: the idealised-geometry parameterisation guaranteed by construction that bond lengths and angles were physically sensible, so a chemically impossible backbone was not even expressible, whereas a diffusion model over raw coordinates has no such guarantee and nothing prevents it from placing two atoms in the same position, producing the wrong chirality, or generating a non-planar aromatic ring. Chemistry that was hard-coded must now be learned from data, and learned constraints are satisfied approximately rather than exactly.

**Grading keywords:** AF2's residue frames, torsions, rotamers and invariant point attention are protein-specific with no ligand counterpart (0.75); diffusion generates atom coordinates directly with no assumption about what atoms belong to, so arbitrary chemistry is representable (0.75); this enables co-folding proteins with nucleic acids, ligands, ions and modified residues (0.25); the price is losing hard-coded geometry, so clashes, chirality errors and non-planar rings become expressible and constraints are only approximate (0.75).

</details>

**Q2.** Distinguish accuracy metrics from validity checks and say why both are needed.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Accuracy metrics such as root-mean-square deviation and lDDT-PLI measure how close a predicted structure is to an experimentally determined reference, so they answer whether the model got the right answer. Validity checks, of which PoseBusters is the standard example, measure whether the predicted structure is chemically possible at all, testing that bond lengths and angles lie within tolerance, that there are no steric clashes between atoms, that stereochemistry is correct, that aromatic rings are planar, and that the ligand does not pass through the protein. The two are orthogonal: a prediction can be accurate on average while being chemically invalid, and it can be perfectly valid while being entirely wrong. Both are needed, and specifically validity became necessary when the decoder became generative, because the failure mode that generation introduces is precisely invalidity, which the previous parameterisation had made impossible by construction. The practical reason this matters is that an invalid structure is useless downstream regardless of its root-mean-square deviation: one cannot run molecular dynamics from a structure with overlapping atoms, cannot compute an interaction energy, and cannot use the pose for structure-based design, so a model reporting good accuracy and poor validity has not delivered a usable product. This is why contemporary benchmarks report predicted structures, confidence scores, reference RMSD and lDDT-PLI measurements, PoseBusters checks and training-set similarity measures together, and why reporting accuracy alone for a generative structure model should be treated as an incomplete evaluation.

**Grading keywords:** accuracy, RMSD and lDDT-PLI, measures closeness to a reference (0.5); validity, PoseBusters, measures chemical possibility, naming at least three checks (0.75); the two are orthogonal, with both failure combinations possible (0.5); validity became necessary because generation introduces invalidity that parameterisation previously precluded (0.5); an invalid pose is unusable downstream regardless of RMSD (0.5).

</details>

**Q3.** Why is "Boltz steering" the right kind of fix?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because physical constraints are hard constraints, and a learned model can satisfy them only softly. Bond lengths, bond angles, planarity of aromatic rings and the impossibility of two atoms occupying the same space are not statistical regularities to be inferred from examples; they are facts that can be stated exactly. A diffusion model trained on structural data will approximate them well because its training data obey them, but approximation means occasional violation, and more training data reduces the violation rate without eliminating it. Boltz steering instead applies simple physical constraints during the sampling process itself, intervening in the denoising trajectory to push samples toward physically valid configurations, which reintroduces at inference time the knowledge that AlphaFold 2 had hard-coded in its parameterisation. The general principle, which recurs throughout the course, is that a known constraint belongs in the architecture or in the sampler rather than in the training data: Akita symmetrises its predicted contact maps because a contact matrix is symmetric by definition rather than hoping the network learns symmetry, and Caduceus builds in reverse-complement equivariance because which strand the reference records is arbitrary, obtaining the striking result of surpassing a five-hundred-million-parameter model with seven point seven million parameters. In each case imposing what is known frees capacity and guarantees rather than approximates the property. The honest caveat is that steering mitigates invalidity without proving correctness, so validity checks remain necessary after steering rather than being made redundant by it.

**Grading keywords:** physical constraints are exact facts, not statistical regularities, so learning satisfies them only approximately and more data does not eliminate violation (0.75); steering intervenes during denoising, reintroducing at inference what AF2 hard-coded (0.75); the general principle with the Akita symmetrisation and Caduceus equivariance parallels, including the parameter-efficiency result (0.75); steering mitigates but does not prove validity (0.25).

</details>

**Q4.** Why can affinity not be read off a predicted structure?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because binding affinity is a free-energy difference between the bound and unbound states, comprising an enthalpic and an entropic term, whereas a predicted structure supplies a single configuration of the bound state alone. Four things are therefore missing. First, the ensemble: binding involves distributions of conformations rather than single poses, and the relevant quantity is a difference between ensembles, so one configuration cannot determine it. Second, entropy, including the loss of ligand and side-chain conformational freedom on binding and the release or ordering of water molecules, none of which is visible in a static structure. Third, desolvation, that is the energetic cost of stripping solvent from both partners before they can contact one another, which can dominate and which depends on the unbound solvated states. Fourth, and most simply, the unbound state is not modelled at all, yet it is half of the thermodynamic cycle. The practical demonstration of all this is that two ligands can bind in almost identical poses while differing in affinity by orders of magnitude, so pose similarity does not imply affinity similarity. It follows that an affinity module is a genuinely separate prediction task rather than a post-processing step applied to a structure, which is why Boltz-2 adds an affinity branch rather than computing affinity from its predicted coordinates, and why its ability to predict binding affinity is described as its key distinctive feature.

**Grading keywords:** affinity is a free-energy difference between bound and unbound states, with enthalpy and entropy (0.75); the ensemble, since the quantity is a difference between distributions not configurations (0.5); entropy of ligand and side-chain freedom and water ordering (0.5); desolvation cost (0.25); the unbound state is unmodelled yet is half the cycle (0.5); identical poses can differ in affinity by orders of magnitude, so affinity is a separate task (0.5).

</details>

**Q5.** What confounds affinity evaluation, and what would settle it?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Three things. Assay heterogeneity: affinity data are reported as half-maximal inhibitory concentrations, dissociation constants and inhibition constants, which are not interchangeable, since an inhibitory concentration depends on substrate concentration and assay conditions whereas a dissociation constant does not, so pooling them introduces systematic error that no model can resolve. Laboratory offsets: the same compound measured in two laboratories can differ substantially, so a portion of the variance a model appears to explain is inter-laboratory structure. And chemotype bias: public affinity data are dominated by compound series developed around known scaffolds, with many close analogues of a few chemotypes, so a model can score well by recognising which series a compound belongs to and recalling the measured affinities of its neighbours rather than by understanding binding at all. That last confound is the serious one and is the same retrieval-versus-prediction problem that appears in the perturbation literature, where a small retrieval model with no pretraining matched a model trained on a hundred million cells, and in GET's evaluation, where the nearest-training-cell-type baseline reached a correlation of zero point eight three against the model's zero point nine four. What would settle it is prospective evaluation on chemotypes absent from training: commit predictions for compounds whose scaffolds have no close analogue in any public affinity dataset, then measure them, reporting the result stratified by similarity to training data. Short of that, reporting training-set similarity for every test compound is the minimum, which is why contemporary benchmarks include training-set similarity measures alongside accuracy, and performance should be reported as a function of that similarity rather than as a single aggregate.

**Grading keywords:** assay heterogeneity, IC50 versus Kd versus Ki not interchangeable and condition-dependent (0.75); inter-laboratory offsets (0.25); chemotype bias allowing success by series recognition rather than understanding (0.75); the retrieval parallel with perturbation models and GET's nearest-cell-type baseline (0.5); prospective evaluation on novel chemotypes, with training-set similarity reported and performance stratified by it (0.75).

</details>

**Q6.** Why does the AF3 licensing episode matter scientifically?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** For three substantive reasons rather than as a matter of commercial politics. First, reproduction is validation: AlphaFold 3 was released in November 2024 under an open-source but non-commercial licence, and that prompted several independent groups to rebuild it from its published description, producing Boltz-1 within days, followed by Chai-1, Protenix described as a comprehensive AlphaFold 3 reproduction, and OpenFold3. Several independent reimplementations reaching comparable performance is strong evidence that the published method is correct and completely described, which is a more demanding form of verification than peer review provides. Second, licensing determines who can evaluate: a model whose weights cannot be freely run cannot be independently benchmarked, stress-tested or ablated, so claims about it rest on the authors' own evaluation, and it is precisely the open reproductions that made the comparative benchmarks possible, including the joint reporting of accuracy, PoseBusters validity and training-set similarity across AlphaFold 3, the Boltz models, Chai-1 and Protenix. Third, it changed the baseline: because open AlphaFold-3-class models now exist with permissively licensed weights, inference and training code, any new method must beat them rather than merely beating AlphaFold 2, and the relevant comparison is against Boltz-2, OpenFold3, Chai-1 and Protenix on the same benchmark with the same validity checks. The contrast with the perturbation-prediction field is instructive, where non-commercial terms on State and similar models, and unreleased weights for others, have been noted as a practical obstacle: structural biology resolved this problem and perturbation prediction has not.

**Grading keywords:** reproduction as validation, naming Boltz-1, Chai-1, Protenix and OpenFold3, stronger than peer review (0.75); licensing determines who can evaluate, and open reproductions enabled the comparative benchmarks reporting accuracy, validity and training similarity (0.75); the baseline changed, so new methods must beat open AF3-class models not AF2 (0.5); the contrast with perturbation models' non-commercial terms and unreleased weights (0.5).

</details>

**Q7.** What has not changed from AlphaFold 2?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Most fundamentally, the dependence on multiple sequence alignments. The AlphaFold and Boltz families still use multiple sequence alignments to identify evolutionarily conserved regions, which means the central source of information remains co-evolutionary: the model infers which residues contact one another from the pattern of correlated substitution across homologous sequences. Consequently targets with shallow alignments remain hard, including orphan proteins, rapidly evolving regions, designed sequences with no natural homologues, and viral proteins under strong selection, and this is the same limitation that constrained AlphaFold 2. A second unchanged feature is that the output is a single structure rather than a conformational ensemble, so flexibility, allostery, induced fit and the existence of multiple functional states are not represented, which matters because binding is ensemble biology and because many proteins of pharmacological interest function through conformational change. Third, the training data are structural databases, which are biased toward complexes that crystallise or are otherwise tractable, so membrane proteins, intrinsically disordered regions and transient interactions remain under-represented and predictions there are correspondingly less reliable. Fourth, no kinetics or mechanism is predicted: neither association nor dissociation rates nor the binding pathway is modelled, and these frequently matter more than equilibrium affinity for how a drug behaves in practice. The accurate summary is therefore that the successors changed the scope of chemistry that can be modelled and added a new prediction target in affinity, while leaving the epistemic foundation, namely co-evolution over a static single structure, essentially intact.

**Grading keywords:** MSA dependence persists, so the information source is still co-evolutionary and shallow-alignment targets remain hard, naming examples (0.75); a single structure rather than an ensemble, so flexibility, allostery and induced fit are unrepresented (0.75); structural-database bias against membrane proteins, disorder and transient interactions (0.5); no kinetics or mechanism (0.5); the summary that scope and target changed while the epistemic foundation did not (0.25).

</details>

**Q8.** Draw out the parallel with HiCDiffusion.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Both replace a deterministic predictor with a generative diffusion model for the same reason and incur the same risk. The motivation in each case is that a model trained with a squared-error objective predicts the conditional mean of the target, which for a structured output is a blurred average over the possible outputs rather than any one of them; in Hi-C prediction this produces smooth contact maps lacking the sharp loops and boundaries that real maps contain, and in structure prediction the analogous problem is that a regression over coordinates cannot express the discrete, multimodal character of plausible conformations. A diffusion model instead samples from the conditional distribution, so individual samples look like real instances of the data rather than like averages, which is why HiCDiffusion produces visually realistic maps and why a diffusion decoder produces complete all-atom structures including arbitrary ligands. The shared risk is that realism is not correctness: a sharp, plausible-looking output is more convincing to a human reader without necessarily being more accurate, and in the structural case the specific manifestation is physically invalid structures that nonetheless look like structures, with clashing atoms, inverted stereocentres or non-planar rings. The shared remedy is also the same and is the transferable lesson: evaluate realism and correctness separately rather than conflating them. In structure prediction that means reporting PoseBusters validity checks alongside root-mean-square deviation, and in Hi-C prediction it means not accepting a Fréchet inception distance, which measures how realistic the distribution of outputs is, as evidence of accuracy, since a model can improve that metric while becoming no better at predicting the specific map for a specific locus.

**Grading keywords:** both replace a regression whose MSE objective yields a blurred conditional mean, with the Hi-C and structure manifestations named (0.75); diffusion samples from the distribution so outputs look like instances, giving realistic maps and complete all-atom structures (0.75); the shared risk that realism is more convincing without being more correct, manifesting as physically invalid structures (0.75); the shared remedy of evaluating realism separately from correctness, PoseBusters against RMSD and FID not being accuracy (0.5).

</details>

**Q9.** A chemist asks whether Boltz-2 can replace experimental affinity measurement. Answer.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** No, and the paper does not claim it can. The authors describe a moderate improvement of Boltz-2 over Boltz-1 that narrows the gap between open models and proprietary ones, which is a careful formulation and should not be read as solving affinity prediction; independent evaluations of the reliability of such methods for structure and binding affinity prediction exist precisely because the question is open. There are four substantive reasons for caution. The evaluation is confounded by chemotype bias, since public affinity data cluster around known scaffolds and a model can succeed by recognising a series rather than by understanding binding, so performance on a novel scaffold is not established by aggregate benchmark numbers and must be read stratified by training-set similarity. Affinity is a free-energy difference involving the ensemble, entropy, desolvation and the unbound state, so a model predicting it from structure-derived representations is approximating a thermodynamic quantity from incomplete information rather than computing it. The quantity itself is often not what determines a drug's behaviour, since association and dissociation kinetics, selectivity against related targets, and properties such as solubility and metabolic stability frequently matter more, and none of these is predicted. And assay heterogeneity means the training labels themselves carry systematic error. What it is genuinely good for is prioritisation: ranking a large virtual library so that experimental effort is concentrated on the most promising compounds, where even a moderate correlation delivers substantial value because the alternative is testing at random. I would therefore propose using it to triage, validating a sample of its top predictions and a matched random sample experimentally so that the enrichment is measured on this particular target series rather than assumed from a published benchmark, and reporting that enrichment as the basis for how much to trust subsequent predictions.

**Grading keywords:** no, and quotes the authors' own "moderate improvement" and "narrowing the gap" framing, noting independent reliability evaluations (0.75); chemotype bias means novel-scaffold performance is unestablished and must be stratified by training similarity (0.75); affinity is a thermodynamic quantity requiring ensemble, entropy, desolvation and the unbound state (0.5); kinetics, selectivity and ADME often matter more and are unpredicted; assay heterogeneity corrupts labels (0.5); the right use is triage, with measured enrichment against a matched random sample on this series (0.75).

</details>

**Q10.** What problem does AlphaFold 3 solve that AlphaFold 2 did not, and why did it matter?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** AlphaFold 2 predicts the structure of a protein chain in isolation, but almost nothing in a cell is a protein chain in isolation, so it solved a problem adjacent to the biological one. An enzyme acts on a substrate occupying its active site; a transcription factor functions by binding DNA; a ribosome is protein and RNA together; roughly half of all drugs act by occupying a pocket in a protein, so the object of interest in pharmacology is the protein–ligand complex rather than the protein; and many proteins require metal ions such as the zinc of a zinc finger or the iron of a haem group, or carry modified residues from phosphorylation or glycosylation, without which the predicted structure is simply wrong. The practical question after 2021 was therefore not whether a protein could be folded but whether the structure of the actual assembly could be predicted, with whatever partners it has, and that is what AlphaFold 3 addresses by co-folding proteins together with DNA, RNA, ligands, ions and modified residues in a single model. Why it mattered is that the applications people wanted were all assembly-level: structure-based drug design needs the ligand in the pocket, understanding gene regulation needs the protein on the DNA, and interpreting a disease mutation often needs the cofactor. A tool that predicts the apo protein leaves the biologically decisive part of the picture missing, so the extension was not an incremental convenience but the difference between a scientific curiosity and a usable instrument for the main applications.

**Grading keywords:** AF2 predicts an isolated chain, which is not the biological object (0.5); gives at least four concrete cases, substrate, DNA, RNA, drug pocket, ions or modified residues (0.75); the post-2021 question is the structure of the assembly, which AF3 co-folds (0.5); why it mattered, the wanted applications are all assembly-level, so apo prediction leaves the decisive part missing (0.75).

</details>

**Q11.** Give the AlphaFold 2 to AlphaFold 3 comparison, and say which change drives the rest.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The scope broadened from protein chains, with multimers added later, to proteins together with DNA, RNA, ligands, ions and modified residues. The trunk changed from the Evoformer, which jointly refined a multiple sequence alignment representation and a pair representation using triangle updates, to a Pairformer with reduced alignment processing while retaining the pair representation, on the reasoning that the alignment stack was expensive and most of the geometric reasoning resides in the pair representation. The decoder changed from a structure module built on residue frames, invariant point attention and torsion angles to a diffusion model over raw atom coordinates. The output character changed from essentially deterministic to generative, since a diffusion model samples from a distribution rather than emitting a mean. Chemical validity changed from being guaranteed by the parameterisation to being learned and therefore approximate. Confidence estimation remained unchanged in kind, still pLDDT and predicted aligned error, and dependence on multiple sequence alignments remained central. The decoder change drives everything else, which is the point to state explicitly: the structure module's residue frames, rotamers and torsions are a protein-specific parameterisation with no representation for a benzene ring or a magnesium ion, so arbitrary chemistry required a decoder that generates atom coordinates directly with no assumption about what the atoms belong to; that decoder is generative, hence the change in output character; and because it works on raw coordinates it no longer inherits the geometric guarantees that the idealised parameterisation provided for free, hence the loss of built-in chemical validity and the need for physics-based steering at sampling time.

**Grading keywords:** scope, trunk, decoder, output character, validity, confidence and MSA rows stated correctly with reasons (0.75); identifies the decoder as the driving change (0.5); frames and torsions are protein-specific with no ligand representation, so direct coordinate generation was required (0.75); generative character and loss of geometric guarantees both follow from it (0.75).

</details>

**Q12.** What did *not* change from AlphaFold 2, and why does that bound AlphaFold 3?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The evidential foundation did not change. AlphaFold 3 still relies on multiple sequence alignments to supply co-evolutionary information, so every limitation following from that in AlphaFold 2 persists unchanged: targets with shallow alignments remain hard, including orphan proteins with few detectable homologues, rapidly evolving proteins such as many viral antigens, and de novo designed sequences that have no natural homologues at all. It still outputs a single structure rather than a conformational ensemble, so flexibility, allostery and induced fit are unrepresented, which matters because many proteins of pharmacological interest function precisely through conformational change and because binding is ensemble biology. It still cannot reliably predict the effect of a point mutation, since a single substitution changes the alignment negligibly and so barely moves the prediction, which means that despite its expanded scope it remains unsuitable for variant effect prediction. And its training data remain structural databases, which are biased toward complexes that crystallise or are otherwise tractable, so membrane proteins, intrinsically disordered regions and transient interactions stay under-represented. The way to summarise this is that scope expanded while the foundation did not: AlphaFold 3 can represent far more kinds of molecular object, but it knows about them by the same means and with the same blind spots. That is why the alignment-free direction represented by ESMFold and RGN2, which substitutes a protein language model for the alignment, addresses a deeper limitation than AlphaFold 3 does, even though AlphaFold 3 is the more celebrated advance; most progress since 2021 has been along the scope axis rather than the foundation axis.

**Grading keywords:** MSA dependence persists, so shallow-alignment targets remain hard, naming orphans, viral proteins and designs (0.75); a single structure not an ensemble, so flexibility, allostery and induced fit are unrepresented and binding is ensemble biology (0.75); still not a variant-effect predictor, since a substitution barely changes the alignment (0.5); structural-database bias persists (0.25); scope expanded but the foundation did not, so MSA-free work addresses the deeper limitation (0.5).

</details>

**Q13.** Distinguish an expressiveness problem from an information problem using these two papers.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** An expressiveness problem is one where the needed answer cannot be represented by the model at all, and it is solved by changing the architecture. Extending structure prediction to ligands is of this kind: AlphaFold 2's structure module represents residues as rigid frames with backbone torsions and side-chain rotamers, a parameterisation that simply has no construct corresponding to a benzene ring or a magnesium ion, so no amount of additional data would have enabled it to place a ligand. The fix was accordingly architectural, replacing the structure module with a diffusion decoder that generates atom coordinates directly and makes no assumption about what an atom belongs to, after which arbitrary chemistry becomes representable. An information problem is one where the needed answer is not determined by the available input, and it is solved only by adding data or by predicting a different target. Binding affinity is of this kind: it is a free-energy difference between bound and unbound states, so it depends on the ensemble of conformations rather than a single pose, on entropy including the loss of ligand and side-chain freedom and the ordering of water, on desolvation, and on the unbound state, which structure prediction never models at all. Consequently two ligands can bind in almost identical poses while differing in affinity by orders of magnitude, and no architectural change to a structure predictor can recover affinity from a pose. Boltz-2 accordingly adds an affinity prediction branch trained on measured affinities rather than deriving affinity from its coordinates. Recognising which kind of problem one faces is a transferable diagnostic: architectural problems are solved by changing the model, informational ones only by changing what is measured or predicted.

**Grading keywords:** defines expressiveness as representability, solved architecturally, with the frames-cannot-encode-a-ligand example and the diffusion fix (0.75); defines information as not determined by the input, solved by new data or targets (0.5); affinity is a free energy requiring ensemble, entropy, desolvation and the unbound state, none in a pose (0.75); identical poses can differ in affinity by orders of magnitude, so no architecture recovers it; hence a separate trained branch (0.5); the transferable diagnostic (0.25).

</details>

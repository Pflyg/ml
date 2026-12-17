# The Challenge of Cell Segmentation in Spatially Resolved Transcriptomics

**Paper:** "The Challenge of Cell Segmentation in Spatially Resolved Transcriptomics", Ishaque, Kharchenko, Lazic, Sun, Yang, Emons, Heyl, Huber, Jones, Kuemmerle et al., arXiv 2606.09675 (2026) — a community review of the problem and its proposed solutions.
**Lecture link:** Spatial transcriptomics, foundational. Read **before** [Laminar](papers/laminar.md), [spaGFM](papers/spagfm.md), [NexuST](papers/nexust.md), [STORM](papers/storm.md); compare [SPInfer](papers/spinfer.md) (fixing it) and [VirTues](papers/virtues.md).
**Keywords:** cell segmentation, imaging-based spatial transcriptomics, transcript assignment, nuclear expansion, segmentation-free, FICTURE, spage2vec, baysor, cell boundary, spillover, doublets, neuropil, ground truth, annotation convention, benchmark

> **🔑 THE PROBLEM IN ONE TABLE**
>
> | | |
> |---|---|
> | **What is measured** | Individual transcripts: **gene identity + 2D position**. That is the datum |
> | **What analysis wants** | A **cell × gene matrix** |
> | **The gap** | Which transcript belongs to which cell — **this is not measured, it is inferred** |
> | **Why it is hard** | Cell boundaries are usually invisible in the data; nuclei are visible, cytoplasm often is not |
> | **Why it matters** | Every downstream result depends on it, and errors are **systematic, not random** |
> | **Why it persists** | **Ground truth barely exists**, so the error is rarely measured |

> **TL;DR.** This is the single most important page to read before any spatial transcriptomics method paper, because **every one of them either assumes this problem away or is a response to it.** The measurement produces a point cloud of labelled molecules; the analysis wants cells; the bridge between them is an **inference nobody validates**. The review's value is in laying out the solution space — better segmentation, segmentation-free, and probabilistic assignment — and in making clear that these are different *philosophies*, not competing implementations.

> **🧭 HOW TO USE THIS.** The conceptual foundation for the whole spatial block. Be ready to (i) state precisely what is and is not measured, (ii) enumerate the error modes and their distinct downstream consequences, (iii) lay out the three families of solution with their trade-offs, and (iv) explain why ground truth is genuinely hard rather than merely absent.

---

## 0. What is measured and what is not

🧮 **The datum.** Imaging-based platforms — MERFISH, Xenium, CosMx, seqFISH and relatives — detect **individual mRNA molecules** and report each one's **gene identity** and **position**. A section yields tens of millions of such points. There is no cell in the data.

🧮 **What is usually also available**, and what it does and does not give you:

| Also imaged | Gives | Does not give |
|---|---|---|
| **Nuclear stain** (DAPI) | Reliable nucleus locations and boundaries | The **cell** boundary — the cytoplasm extends an unknown distance |
| **Membrane stain** (sometimes) | Partial boundary information | Complete boundaries; staining is uneven and fails in dense tissue |
| **Total-RNA or cell-boundary channels** | Heuristic extent | Anything principled |

⚖️ **So the standard procedure — find nuclei, expand by a fixed radius, assign transcripts inside — is a guess with a tunable parameter.** The radius is not measured from the data; it is chosen. **Changing it changes every downstream result**, and papers rarely report sensitivity to it.

---

## 1. The error modes, which have different consequences

| Error | Mechanism | Downstream consequence |
|---|---|---|
| **Spillover** | A transcript from cell A assigned to adjacent cell B | **The worst one**: it makes neighbouring cells look more alike, which **manufactures the appearance of interaction** — exactly what spatial analysis looks for |
| **Merging** | Two cells in one mask | Chimeric profile, sometimes annotated as a **novel cell type** |
| **Splitting** | One cell in two masks | Inflated counts; two partial profiles that look like low-expressing cells |
| **Missed cells** | No nucleus detected, or expansion fails | **Composition bias**, non-uniform across types |
| **Unassigned transcripts** | Outside every mask | Often a large fraction; discarding them biases toward genes expressed near nuclei |

🧮 **Why spillover deserves its own argument.** Spatial transcriptomics exists to study how cells interact with their neighbours. Spillover creates a **false positive for exactly that question**, and it does so **systematically**: the more two cell types are adjacent, the more they exchange transcripts, so the artefactual similarity is **strongest precisely where the biology is most interesting**. **A detected "interaction signature" between two adjacent cell types is the single claim most likely to be a segmentation artefact**, and it should always be checked against a segmentation-free or spillover-corrected analysis.

⚖️ **And the structural reason none of this is noticed:** every error is **reproducible**. Run the pipeline again, get the same artefact. Run it on a replicate, get the same artefact. **Reproducibility is not validity**, and in this field the two are easily confused because the dominant quality check is consistency across replicates.

---

## 2. The three families of solution

🧮 **Family 1 — better segmentation.** Improve the masks: deep models trained on annotated data, foundation models fine-tuned per tissue ([SPInfer](papers/spinfer.md)), multi-channel approaches using membrane stains.

| For | Against |
|---|---|
| Keeps the cell × gene matrix, so the **entire existing ecosystem** of single-cell tools applies | Needs annotated ground truth per tissue, which barely exists |
| Directly serves cell-level questions | Reduces error, cannot eliminate it; a residual bias remains |

🧮 **Family 2 — segmentation-free.** Do not assign transcripts to cells at all. Represent the tissue as a field over molecules ([Laminar](papers/laminar.md)), or cluster transcript neighbourhoods directly (FICTURE, spage2vec-style approaches).

| For | Against |
|---|---|
| Removes the error **at source** — no assignment, no misassignment | Cell-level questions still need cells, so the need is **relocated to the query** |
| Frees the unit of analysis; scale can be chosen later | Most biology, tools and references are phrased in cells |

🧮 **Family 3 — probabilistic assignment.** Treat assignment as inference with uncertainty: a transcript has a **distribution** over cells, informed by expression coherence (a transcript is more likely to belong to a cell whose profile it fits).

| For | Against |
|---|---|
| Honest about uncertainty; propagates it downstream | **Circularity risk**: using expression to assign transcripts, then analysing the expression, can manufacture coherent-looking cells |
| Can correct spillover using statistical structure | Computationally heavy; needs a prior over cell types |

⚖️ **The honest summary of the field.** These are **three different answers to "what is a cell, operationally"** — a mask, a region you choose at query time, or a probabilistic assignment. **The choice is not an implementation detail; it determines what claims the analysis can support**, and a paper should be read by first asking which family it belongs to.

---

## 3. Why ground truth is genuinely hard

🧮 **It is not merely absent — it is difficult in principle**, for three reasons that compound:

1. **The boundary is partly conventional.** Where does a neuron end? Processes extend continuously. Any annotation is a convention, so two careful experts disagree, and **inter-annotator agreement bounds any achievable F1**.
2. **Annotating transcripts is harder than annotating pixels.** Even with a perfect boundary drawn, deciding which molecules belong to a cell requires knowing the true boundary **in three dimensions**, while the section is a thin slab and the image is 2D.
3. **The validation modalities have their own biases.** Comparing composition against snRNA-seq is a good orthogonal check ([SPInfer](papers/spinfer.md)) but the reference has dissociation bias, so it is **agreement between two biased estimates** — strong because the biases are unrelated, not because either is truth.

⚖️ **The practical consequence, and the recommendation this review supports.** **Segmentation accuracy should be a routinely reported quality-control statistic**, like sequencing depth or alignment rate, with the **error breakdown** (merge / split / miss / spillover) and **stratification by cell type**, since non-uniform error is what biases composition. At present most spatial papers depend on a step whose accuracy is unknown to the authors and unknowable to the reader.

---

## Understanding questions

**Q1.** State precisely what is measured and what is inferred.

<details>
<summary>Show answer & key points</summary>

**Answer.** What is measured is individual messenger RNA molecules, each reported with its gene identity and its two-dimensional position, so a tissue section yields a point cloud of tens of millions of labelled molecules and contains no cells at all. What analysis wants is a cell-by-gene matrix, and the bridge between the two is the assignment of each transcript to a cell, which is not measured but inferred. The inference is hard because cell boundaries are generally invisible in the data: a nuclear stain reliably reveals nucleus locations and boundaries, but the cytoplasm extends an unknown distance beyond the nucleus and that distance varies by cell type, state and orientation within the section. Membrane stains are sometimes acquired and give partial boundary information, but staining is uneven and tends to fail precisely in dense tissue where boundaries matter most. The standard procedure, which is to find nuclei and expand them by a fixed radius before assigning enclosed transcripts, is therefore a guess with a tunable parameter: the radius is chosen rather than measured, changing it changes every downstream result, and sensitivity to that choice is rarely reported. The consequence worth emphasising is that the cell-by-gene matrix which the entire single-cell ecosystem treats as data is, for this modality, a derived quantity produced by an unvalidated inference step, and every analysis performed on it inherits whatever that step got wrong.

**Key points:** the measurement is transcripts with gene identity and position, tens of millions per section, containing no cells; the analysis wants a cell-by-gene matrix and the bridge is assignment, which is inferred not measured; nuclei are visible but cytoplasmic extent is unknown and varies by type, state and orientation; membrane stains are partial and fail in dense tissue; nuclear expansion is a guess with a chosen radius whose sensitivity is rarely reported; the cell-by-gene matrix is therefore a derived quantity inheriting the inference's errors.

</details>

**Q2.** Why is spillover the worst error mode?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because it creates a false positive for exactly the question the modality exists to answer, and it does so systematically rather than randomly. Spatial transcriptomics is used to study how cells interact with their neighbours, and spillover, where a transcript belonging to one cell is assigned to an adjacent cell, makes neighbouring cells appear more similar to one another than they are, which is indistinguishable from the signature of genuine interaction or signalling between them. The systematicity is what makes it dangerous: the more two cell types are physically adjacent, the more transcripts they exchange through misassignment, so the artefactual similarity is strongest precisely where the biology is most interesting, at tumour margins, immune infiltration fronts and the boundaries between tissue compartments. It follows that a reported interaction signature between two adjacent cell types is the single claim most likely to be a segmentation artefact, and it should always be checked against a segmentation-free analysis or a spillover-corrected one before being believed. The structural reason this goes unnoticed is that the artefact is entirely reproducible: rerunning the pipeline reproduces it, and running it on a biological replicate reproduces it too, because the same cell types are adjacent in both. Since consistency across replicates is the dominant quality check in the field, a reproducible artefact passes the check, and reproducibility is routinely mistaken for validity. The appropriate diagnostic is therefore not replication but comparison across methods with different failure modes.

**Key points:** it produces a false positive for the modality's central question, neighbour interaction, and is indistinguishable from real signalling; it is systematic, scaling with adjacency, so it is strongest at the most interesting locations, naming margins, infiltration fronts and compartment boundaries; an interaction signature between adjacent types is the claim most likely to be artefact and needs a segmentation-free check; the artefact is reproducible across runs and replicates, so replication-based quality control passes it; reproducibility is not validity, and the diagnostic is cross-method comparison.

</details>

**Q3.** Lay out the three families of solution with their trade-offs.

<details>
<summary>Show answer & key points</summary>

**Answer.** The first family improves segmentation itself, using deep models trained on annotated data, foundation models fine-tuned per tissue, or additional channels such as membrane stains. Its advantage is that it preserves the cell-by-gene matrix, so the entire existing ecosystem of single-cell tools, references and annotations continues to apply, and it directly serves questions that are inherently about cells. Its costs are that it requires annotated ground truth in each tissue, which barely exists, and that it can only reduce error rather than eliminate it, so a residual and type-dependent bias remains. The second family avoids assignment entirely, either by representing the tissue as a field over individual molecules from which any region can be pooled, or by clustering transcript neighbourhoods directly without reference to cells. Its advantage is removing the error at source, since no assignment means no misassignment, and it frees the unit of analysis so that scale can be chosen when the question is asked. Its costs are that genuinely cell-level questions still require cells, so the need is relocated to the query rather than removed, and that most biology, tooling and reference data are phrased in cells. The third family treats assignment as probabilistic inference, giving each transcript a distribution over candidate cells informed by how well it fits each cell's emerging expression profile. Its advantage is honesty about uncertainty, which can be propagated downstream, and the ability to correct spillover using statistical structure. Its costs are computational weight, the need for a prior over cell types, and a circularity risk, since using expression to assign transcripts and then analysing that expression can manufacture coherent-looking cells.

**Key points:** family one improves masks, keeping the cell-by-gene matrix and the single-cell ecosystem, at the cost of needing per-tissue ground truth and leaving residual type-dependent bias; family two avoids assignment via molecular fields or neighbourhood clustering, removing error at source and freeing scale, but relocating the need for cells and clashing with cell-phrased tooling; family three assigns probabilistically using expression coherence, giving propagable uncertainty and spillover correction, at the cost of computation, a cell-type prior and circularity.

</details>

**Q4.** Why is the circularity risk in probabilistic assignment serious?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because the evidence used to assign transcripts is the same evidence the analysis subsequently interprets, so the assignment can create the structure that is later reported as a finding. A probabilistic method assigns a transcript to the cell whose expression profile it best fits, which is reasonable in principle since a transcript probably does belong to a cell expressing that gene, but the consequence is that every cell's profile is made more internally coherent than the raw data warrants: ambiguous transcripts are allocated so as to sharpen cell identities. Downstream, those cells will appear cleanly typed, with crisper cell-type separation and fewer ambiguous or intermediate cells than reality contains, and an analyst would naturally read that as evidence of well-defined cell types. The specific claims at risk are therefore those about cell-type purity and discreteness, about the existence or absence of intermediate states, and about rare populations, since a rare cell whose profile the prior does not anticipate may have its transcripts redistributed to common neighbours and effectively disappear. The effect is strongest exactly where the prior is strongest, so a well-specified prior improves assignment and simultaneously increases the risk of imposing itself. The mitigations are to report results under a deliberately weakened or uninformative prior and show which conclusions survive, to check that known intermediate or transitional populations are still recovered, to propagate assignment uncertainty into downstream analyses rather than taking maximum-probability assignments as fact, and to compare against a segmentation-free analysis which shares none of this mechanism.

**Key points:** the evidence used to assign is the evidence later interpreted, so assignment can create the reported structure; fitting transcripts to the best-matching profile sharpens every cell's coherence beyond what the data warrants; at-risk claims are cell-type purity and discreteness, absence of intermediates, and rare populations whose transcripts are redistributed; the risk scales with prior strength, so better priors are also riskier; mitigations of weakened-prior sensitivity, recovery of known intermediates, uncertainty propagation and segmentation-free comparison.

</details>

**Q5.** Why is ground truth hard in principle, not just absent?

<details>
<summary>Show answer & key points</summary>

**Answer.** For three reasons that compound. First, the boundary is partly conventional rather than factual: processes extend continuously from a neuronal soma, and in many cell types there is no sharp physical transition at which the cell demonstrably ends in the image, so any annotation encodes a convention. Two careful experts will therefore disagree, and inter-annotator agreement places an upper bound on any achievable score, meaning a model cannot be more correct than the consistency of the signal it is trained on and an F1 should always be read against that ceiling. Second, annotating transcripts is harder than annotating pixels: even granted a perfect boundary drawn on the image, deciding which molecules belong to a cell requires knowing the true boundary in three dimensions, whereas a tissue section is a thin slab and the image is two-dimensional, so a transcript near a boundary may belong to a cell whose soma lies above or below the section plane and is invisible. Third, the available validation modalities carry their own biases, so comparing inferred compositions against single-nucleus sequencing is a valuable orthogonal check but not a comparison against truth, since dissociation survival differs by cell type; what such agreement demonstrates is concordance between two biased estimates, which is strong evidence only because the biases are unrelated. The practical consequence is that segmentation accuracy should be reported routinely as a quality-control statistic, with an error breakdown into merges, splits, misses and spillover, and stratified by cell type, since non-uniform error is what biases composition and a single aggregate figure conceals it.

**Key points:** boundaries are partly conventional since processes extend continuously, so experts disagree and inter-annotator agreement caps achievable F1; transcript assignment needs three-dimensional boundaries while sections are slabs and images are 2D, so near-boundary molecules may belong to invisible somata; validation modalities are themselves biased, as with dissociation survival, so concordance is between biased estimates and is strong only because the biases are unrelated; routine reporting of accuracy with an error breakdown stratified by cell type.

</details>

**Q6.** Why does reproducibility fail as a quality check here?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because every segmentation error is deterministic given the data and the pipeline, so it reproduces perfectly and passes any check based on consistency. Rerunning the same pipeline on the same images reproduces the artefact exactly, since nothing stochastic is involved in the misassignment. Running it on a biological replicate also reproduces it, because the same cell types are adjacent in the replicate and therefore exchange transcripts in the same way, so a spillover-driven interaction signature appears in both samples and looks like a robust biological finding. Even running it across a cohort reproduces it, which means a compositional bias arising from type-dependent missed cells will appear consistently across individuals and may be reported as a stable property of the tissue. The confusion arises because consistency across replicates is the dominant quality check in the field and is a good check for stochastic error, which it was designed for, while being blind to systematic error by construction. The appropriate diagnostics are different in kind. Comparing methods with independent failure modes, for instance a mask-based pipeline against a segmentation-free analysis, exposes artefacts that any single method reproduces. Comparing against an orthogonal modality such as dissociated single-nucleus sequencing does the same for composition. Varying the arbitrary parameters, most obviously the nuclear expansion radius, and reporting which conclusions survive is a cheap and rarely performed check. And measuring segmentation accuracy directly against annotations, with an error breakdown, addresses the problem at source rather than inferring it from downstream consistency.

**Key points:** errors are deterministic given data and pipeline, so they reproduce across runs, replicates and cohorts; adjacency is preserved in replicates, so spillover signatures look robust, and type-dependent misses give consistent compositional bias across individuals; replicate consistency is a good check for stochastic error and blind to systematic error by construction; the right diagnostics are cross-method comparison with independent failure modes, orthogonal modality comparison, parameter sensitivity such as expansion radius, and direct accuracy measurement with an error breakdown.

</details>

**Q7.** How should this page change how you read a spatial method paper?

<details>
<summary>Show answer & key points</summary>

**Answer.** By making the first question of any such paper which family its treatment of cells belongs to, because that determines what its claims can support. If it uses masks, the questions are which segmentation method, whether its accuracy in this tissue was measured or assumed, what the nuclear expansion radius was and whether results are sensitive to it, and what fraction of transcripts went unassigned. If it is segmentation-free, the question is how cell-level claims are made, since the need for cells is relocated rather than removed, and whether the comparison against mask-based methods is like-for-like. If it uses probabilistic assignment, the question is how strong the prior is and whether conclusions survive weakening it. The second question concerns which claims are exposed to segmentation artefact: anything about interaction between adjacent cell types is the highest risk, anything about cell-type composition is at risk from non-uniform misses, anything about rare populations is at risk from assignment, and anything about cell-intrinsic expression in dense tissue is at risk from spillover. The third concerns validation: whether the paper reports any check with an independent failure mode, such as agreement with a dissociated modality or a segmentation-free reanalysis, rather than relying on replicate consistency, which cannot detect systematic error. A paper that reports none of this is not necessarily wrong, but its central claims rest on an unmeasured step, and the appropriate response is to treat the magnitude of its effects as uncertain rather than to dismiss them.

**Key points:** first ask which family the paper's treatment of cells belongs to, with the specific follow-up questions for masks, segmentation-free and probabilistic approaches; second identify exposed claims, adjacency interaction as highest risk, composition from non-uniform misses, rare populations from assignment, and cell-intrinsic expression in dense tissue from spillover; third ask for validation with an independent failure mode rather than replicate consistency; a paper reporting none of this rests on an unmeasured step, so treat effect magnitudes as uncertain.

</details>

**Q8.** What do the 2026 spatial foundation models do about this problem?

<details>
<summary>Show answer & key points</summary>

**Answer.** They divide along exactly the lines the problem defines, which is why their disagreement is informative rather than arbitrary. One line takes the transcript as the unit and builds a field over molecules from which any region is obtained by pooling, which removes the assignment step entirely and therefore eliminates merges, splits and spillover by construction, while also freeing the scale of analysis to be chosen at query time; its residual issue is that cell-level questions still require boundaries from somewhere. Another line takes the cell as the unit and serialises cell neighbourhoods into sequences so that a transformer can consume them at atlas scale, which inherits every segmentation error since the nodes are segmented cells, and the inheritance is particularly damaging for a spatial model because spillover manufactures the local similarity that the model is supposed to discover. A third interleaves gene-level and cell-level modelling to refine each with the other, which again presupposes cells. A fourth works at spot level with paired histology, where spots contain several cells so segmentation is bypassed but replaced by a mixture problem requiring deconvolution. The pattern worth stating is that the unit of analysis is the field's central unresolved question, and that models which presuppose cells are building on an inference step with measured accuracy as low as a third in difficult tissue. A reader comparing these models on a shared benchmark should therefore be aware that the benchmark's own labels were produced by some segmentation, which can favour methods whose assumptions match the one used.

**Key points:** the models divide along the problem's own lines; transcript-field approaches remove assignment and free scale but still need boundaries for cell questions; serialised cell-graph approaches inherit segmentation error, which is especially damaging since spillover manufactures the discovered local similarity; interleaved gene-and-cell approaches also presuppose cells; spot-level with histology bypasses segmentation but substitutes a mixture problem needing deconvolution; the unit of analysis is the central unresolved question, and benchmark labels themselves come from some segmentation, favouring matching assumptions.

</details>

**Q9.** What would resolve the problem as a field?

<details>
<summary>Show answer & key points</summary>

**Answer.** Three things, in increasing order of difficulty. First, measurement: segmentation accuracy should become a routinely reported statistic, with a small standard annotation protocol of a few hundred randomly sampled cells per study, inter-annotator agreement reported so readers know the ceiling, an error breakdown into merges, splits, misses and spillover because their downstream consequences differ, and stratification by cell type because non-uniform error is what biases composition. That is cheap and would immediately tell readers whether a study's first step worked. Second, shared resources: annotated reference sets per tissue and agreed annotation conventions, since the convention determines what is being measured and no amount of modelling resolves a definitional disagreement; this is a coordination problem rather than a research one and would be the highest-value community investment. Third, better measurement rather than better inference: the fundamental issue is that cell boundaries are not measured, so technologies that image membranes reliably, or that capture the section in three dimensions, would convert an inference problem into an observation, which no algorithm can do. In the interim the field should adopt the practice of reporting any spatial conclusion under at least two treatments of cells with independent failure modes, for instance a mask-based and a segmentation-free analysis, and reporting conclusions that differ between them as uncertain rather than choosing the more favourable. The underlying lesson generalises beyond this modality: when a pipeline's first step is an unvalidated inference, the correct response is to measure it, not to build more sophisticated analyses on top of it.

**Key points:** routine measurement via a small standard annotation protocol with inter-annotator agreement, error breakdown and type stratification; shared per-tissue reference sets and agreed conventions as a coordination problem, since conventions are definitional; better measurement of boundaries via membrane imaging or three-dimensional capture, converting inference into observation; interim practice of reporting conclusions under two independent treatments of cells and flagging disagreement as uncertainty; the general lesson to measure an unvalidated first step rather than build on it.

</details>

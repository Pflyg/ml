# STORM: A Multimodal Foundation Model of Spatial Transcriptomics and Histology

**Paper:** "A Multimodal Foundation Model of Spatial Transcriptomics and Histology for Biological Discovery and Clinical Prediction" (STORM), arXiv 2604.03630 (April 2026). Check the preprint for exact cohort composition and benchmark protocol before quoting figures.
**Lecture link:** Spatial transcriptomics × histology. Compare [Laminar](papers/laminar.md), [spaGFM](papers/spagfm.md), [NexuST](papers/nexust.md) (transcripts only) and [PAST](papers/past.md), [DeepSpot-M](papers/deepspot-m.md), [H&Enium](papers/henium.md), [mSTAR](papers/mstar.md), [SQUALL](papers/squall.md) (histology side).
**Keywords:** multimodal foundation model, spatial transcriptomics, H&E histology, spot encoder, spatial encoder, paired modalities, spatial domain detection, OmiCLIP, NOVAE, scGPT-spatial, pan-tissue, clinical prediction, modality complementarity, site confounding

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Inputs** | **Paired** spatial transcriptomics **and** H&E histology for the same tissue — the pairing is the whole point |
> | **Architecture** | Dedicated **spot encoders** extract local morphological and transcriptomic representations, then a **spatial encoder** integrates them with context from **neighbouring spots and their positions** |
> | **Pretraining** | **1.2 million** spatially resolved transcriptomic profiles with matched histology across **18 organs**, from **632 paired ST–H&E** sections |
> | **Output** | A unified multimodal embedding per spot and region |
> | **Evaluated on** | Spatial domain detection and clinical prediction, benchmarked against **2,000 HVGs**, ST foundation models (**NOVAE**, **scGPT-spatial**) and an H&E–ST model (**OmiCLIP**) |
> | **Claim** | Integrating morphology with molecular profile gives a richer representation than either alone |

> **TL;DR.** Spatial transcriptomics is expensive and low-throughput; H&E is cheap and universal. They are **routinely collected on the same section**, so the pairing is free, and the two modalities carry **different** information — morphology sees structure and tissue architecture, expression sees molecular state. STORM encodes each spot in both, then integrates across neighbours with their positions. The honest question to press is the one every multimodal paper must answer: **does the second modality actually add anything, or is one of them carrying the result?**

> **🧭 HOW TO USE THIS.** The page for **modality complementarity** and for **single-modality ablations**. Be ready to (i) say what morphology sees that expression cannot and vice versa, (ii) name the ablations a multimodal claim requires, (iii) explain why a spatial encoder over neighbours is not the same as a per-spot encoder, and (iv) apply the site-confounding argument from the pathology block.

---

## 0. The problem, in plain terms

🧮 **Two modalities, two kinds of blindness.**

| | What it sees well | What it cannot see |
|---|---|---|
| **Spatial transcriptomics** | Molecular state: which genes, how much, per spot | **Structure** below and between spots — a spot is typically 10–100 µm and contains several cells; nuclear morphology, tissue architecture, fibre orientation and the boundary of a gland are invisible |
| **H&E histology** | Structure at sub-micron resolution: nuclei, cytoplasm, stroma, architecture — and it is **cheap and universal** | **Molecular identity**: two cells with the same appearance and different transcriptional programmes are indistinguishable |

⚖️ **So the complementarity is genuine rather than rhetorical, and that is worth establishing before any architecture.** Morphology provides resolution the molecular modality lacks, and molecules provide identity the image lacks. **Crucially, they are already collected together** — spatial platforms image the H&E section before or after profiling — so the pairing costs nothing, which is what makes this a practical rather than merely attractive idea.

🧮 **And where the information is redundant, which is the risk.** Morphology is a *downstream physical consequence* of molecular state, so a great deal of what the image shows is also recoverable from expression. If the redundant part dominates, a multimodal model buys little, and this is exactly what the single-modality ablation is for (§3).

---

## 1. Architecture: spot encoders then a spatial encoder

🧮 **Two stages doing two different jobs.**

1. **Spot encoders** — separate encoders extract a morphological representation from the image patch at a spot and a transcriptomic representation from that spot's expression. At this stage each spot is treated independently.
2. **Spatial encoder** — integrates these with **context from neighbouring spots and their spatial positions**, so a spot's final representation depends on where it is and what surrounds it.

⚖️ **Why stage 2 is not optional, and the argument matters.** A per-spot multimodal encoder would already fuse image and expression, but it would represent each spot in isolation, and the biology of a spot depends on its surroundings — a spot at a tumour margin differs from an identical-looking spot in the tumour core. **Without the spatial stage the model is a multimodal *spot* model, not a *spatial* model**, and the distinction is exactly the one that separates this class of work from simple histology-to-expression prediction.

🧮 **Position, not just adjacency.** Using neighbours *and their positions* means the encoder can represent anisotropy — that a given neighbour lies toward the tumour rather than away from it. A permutation-invariant aggregation over neighbours would discard this, and direction matters in tissue, where gradients, fronts and layered structures are the norm.

---

## 2. The corpus and what it implies

**1.2 million profiles, 18 organs, 632 paired sections.**

🧮 **The binding constraint is pairing.** Image-only pathology corpora run to millions of slides from routine clinical archives; paired ST–H&E exists only where someone ran a spatial experiment. So this corpus trades **breadth for supervision richness**, which is the same trade [mSTAR](papers/mstar.md) makes on the histology side, and it has the same consequence: a corpus assembled from research studies is **concentrated in a limited set of institutions and protocols**.

⚖️ **Which means the pathology block's confounding argument applies in full.** Submitting site is predictable from an H&E image through scanner and staining signature, and is correlated with patient population. Any clinical prediction result therefore requires **site-stratified evaluation**, with both random-split and held-out-site numbers reported, and external validation for a clinical claim — see [HistoPrism](papers/histoprism.md) for the full treatment. **A multimodal model is if anything more exposed**, because it has two routes to site identity: the image's scanner signature *and* the expression data's batch structure, which in research cohorts tracks the contributing laboratory.

---

## 3. The ablation that decides the paper

🧮 **A multimodal claim is only as good as its single-modality controls.** Four numbers are needed on every task, under identical protocol:

| Model | What it establishes |
|---|---|
| **Expression only** | How much is achievable from molecules alone — the baseline that [NexuST](papers/nexust.md) showed to be surprisingly strong on spatial tasks |
| **Histology only** | How much from morphology alone |
| **Both, no spatial encoder** | Separates *multimodality* from *spatial context* |
| **Both, full model** | The claimed result |

⚖️ **The reading of the four.** If "both" barely exceeds the better single modality, the fusion is not working and the result is being carried by one modality. If "both without spatial context" already matches the full model, the spatial encoder is not contributing and the model is a multimodal spot model. **Only a result exceeding all three establishes the paper's thesis**, and the gaps between them are the informative quantities, not the absolute score. The reported comparison against 2,000 highly variable genes is the right instinct — a cheap expression-only control — and it should be read as the most important number in the benchmark table.

🧮 **The comparators chosen are well-selected**, which is worth noting: NOVAE and scGPT-spatial are spatial-transcriptomics foundation models, so they test whether multimodality adds over spatial modelling alone, and OmiCLIP is an H&E–ST model, so it tests whether this particular fusion beats an existing one. Together with the HVG baseline they cover the space of alternative explanations reasonably well.

---

## Limitations

- **Pairing restricts corpus breadth**, so 18 organs comes from research cohorts rather than clinical archives, with the institutional concentration that implies.
- **Site confounding applies twice over** — image signature and expression batch — so site-stratified and external validation are mandatory for clinical claims.
- **Spot resolution**, not single cell: a spot contains several cells, so the molecular side is a local mixture and cell-level claims need deconvolution.
- **Redundancy between modalities** may limit the achievable gain, since morphology is downstream of molecular state.
- **Expression-only baselines are strong** on spatial tasks generally, so the margin matters more than the score.
- **Platform dependence**: paired data comes overwhelmingly from sequencing-based platforms with their own spot geometry, so transfer to imaging-based data is a separate question.

---

## Understanding questions

**Q1.** What does each modality see that the other cannot?

<details>
<summary>Show answer & key points</summary>

**Answer.** Spatial transcriptomics sees molecular state, meaning which genes are expressed and at what level in each spot, but it cannot see structure below or between spots, because a spot is typically tens of micrometres across and contains several cells, so nuclear morphology, cytoplasmic texture, fibre orientation, tissue architecture and the precise boundary of a gland or vessel are all invisible to it. H&E histology sees exactly those things, at sub-micron resolution, and it is cheap and universally collected, but it cannot see molecular identity, so two cells that look alike while running different transcriptional programmes are indistinguishable in an image. The complementarity is therefore genuine rather than rhetorical: morphology supplies resolution the molecular modality lacks and molecules supply identity the image lacks. What makes this practical rather than merely attractive is that the two are already collected on the same section, since spatial platforms image the H&E before or after profiling, so the pairing costs nothing and no new experiment is required. The risk that must be stated alongside is redundancy: morphology is a downstream physical consequence of molecular state, since nuclear size and shape and tissue organisation reflect what cells are doing, so a substantial part of what the image shows is also recoverable from expression. If that redundant part dominates, a multimodal model buys little over the better single modality, which is precisely why single-modality ablations decide whether the fusion is doing anything.

**Key points:** ST sees molecular state but not sub-spot structure, since spots span tens of micrometres and contain several cells; H&E sees nuclei, texture and architecture at sub-micron resolution and is cheap and universal, but cannot see molecular identity; the complementarity is resolution versus identity; pairing is free because both are collected on the same section; redundancy is the risk, since morphology is downstream of molecular state, making ablations decisive.

</details>

**Q2.** What four numbers does a multimodal claim require?

<details>
<summary>Show answer & key points</summary>

**Answer.** On every task and under an identical protocol: an expression-only model, a histology-only model, a model using both modalities but without the spatial encoder, and the full model. Each isolates a different component of the claim. The expression-only number establishes how much is achievable from molecules alone, and it is the most important of the four because expression-only baselines have proved surprisingly strong on tasks described as spatial, through the chain from expression to cell type to region identity. The histology-only number does the same for morphology. The both-without-spatial-context number separates multimodality from spatial modelling, which are two distinct claims that a single headline conflates. The full model is the claimed result. The informative quantities are the gaps rather than the absolute scores: if the full model barely exceeds the better single modality then the fusion is not working and one modality is carrying the result, and if the both-without-spatial variant already matches the full model then the spatial encoder contributes nothing and what has been built is a multimodal spot model rather than a spatial one. Only a result exceeding all three supports the thesis as stated. The paper's reported comparison against two thousand highly variable genes is the right instinct and amounts to a cheap expression-only control, and its other comparators are well chosen, since spatial-transcriptomics foundation models test whether multimodality adds over spatial modelling alone and an existing H&E–ST model tests whether this particular fusion beats a prior one.

**Key points:** names the four controls under identical protocol; expression-only is the most important given the expression-to-type-to-region chain; histology-only for the other modality; both-without-spatial separates multimodality from spatial context; gaps rather than absolute scores are informative, with the two specific failure readings; only exceeding all three supports the thesis; the HVG and comparator choices are well judged.

</details>

**Q3.** Why is the spatial encoder not optional, and why do positions matter rather than just adjacency?

<details>
<summary>Show answer & key points</summary>

**Answer.** Without it the model would fuse image and expression at each spot independently, producing a multimodal representation of a spot rather than of a spot in a tissue, and the biology being targeted depends on surroundings: a spot at a tumour margin behaves differently from an identical-looking spot in the tumour core, and that difference lives entirely in the context. A model lacking the spatial stage is therefore a multimodal spot model, which is essentially histology-to-expression prediction with extra inputs, and not a spatial model at all; the distinction is what separates this class of work from the prediction-from-histology literature. Positions matter beyond mere adjacency because they allow the representation to be anisotropic, that is to distinguish a neighbour lying toward the tumour from one lying away from it. A permutation-invariant aggregation over neighbours would discard direction entirely and represent only the composition of the neighbourhood, whereas tissue is full of directional structure: gradients from a vessel outward, invasion fronts, layered epithelia and the polarity of glands. Encoding neighbours together with their relative positions lets the model represent where things are relative to one another rather than merely what is nearby, which is necessary for any claim about fronts, interfaces or gradients. The corresponding evaluation point is that these directional claims should be tested on tasks where direction is the answer, such as predicting distance to a margin or distinguishing the luminal from the basal side of an epithelium, since a composition-only representation would fail those while doing perfectly well on region classification.

**Key points:** without it the model represents spots in isolation, becoming a multimodal spot model rather than a spatial one; the biology depends on context, with the margin-versus-core example; positions enable anisotropy, distinguishing direction, which permutation-invariant aggregation discards; tissue is directionally structured, with gradients, fronts, layers and polarity; test directional claims on tasks where direction is the answer.

</details>

**Q4.** How does site confounding apply here, and why is a multimodal model more exposed?

<details>
<summary>Show answer & key points</summary>

**Answer.** The pathology argument applies in full: submitting institution is predictable from an H&E image through its scanner optics, colour profile and staining protocol, and institution is also correlated with patient population through referral patterns, stage at presentation and treatment, so site is associated with both the input and the clinical label, which is the textbook structure of a confounder. A model can therefore score well on a clinical task by recognising the institution and predicting its base rate, and a patient-level random split does not prevent this, since it keeps every site in both training and test; site-level splitting is required, with both numbers reported so the gap is visible, and external validation for any clinical claim. A multimodal model is more exposed rather than less, because it has two independent routes to site identity. The image supplies the scanner and staining signature, and the expression data supplies batch structure, which in research cohorts tracks the contributing laboratory, its library preparation and its sequencing run. Removing one route therefore does not remove the shortcut, and techniques that address only image appearance, such as stain normalisation, leave the molecular route intact. The corpus makes this worse rather than better: because pairing is the binding constraint, the data comes from research studies at a limited set of institutions, so site structure is concentrated compared with a broad clinical archive. The practical requirement is therefore site-stratified evaluation with both numbers, a check that control or vehicle-equivalent samples from different sites do not separate in the embedding, and external validation on an independent cohort.

**Key points:** site is predictable from the image and correlated with outcome through referral, stage and treatment, giving confounder structure; patient-level splits leave the shortcut available, so site-level splitting and dual reporting are required; two routes to site identity, image signature and expression batch tracking laboratory; removing one leaves the other, so stain normalisation is insufficient; pairing concentrates institutional structure; the required checks including embedding separation of controls and external validation.

</details>

**Q5.** What is the cost of requiring paired data?

<details>
<summary>Show answer & key points</summary>

**Answer.** It binds the corpus to where someone ran a spatial experiment, which is a far smaller and more selected set than either modality alone. Image-only pathology corpora draw on millions of slides from routine clinical archives, and expression-only corpora draw on tens of millions of cells, whereas paired spatial-and-histology data exists only for research cohorts, here six hundred and thirty-two sections across eighteen organs. The trade is richer supervision on fewer and more structured cases, the same trade multimodal pathology models make, and it carries three consequences. Institutional concentration, since research cohorts come from a limited set of centres with their own protocols, which intensifies site confounding. Selection bias, since tissue entering a spatial study tends to be larger, better preserved and from consenting patients at academic centres, so it is not representative of routine practice. And limited diversity in exactly the dimension that predicts transfer, since the effective number of distinct biological contexts is small even where the profile count is large. The constructive response is a staged design: pretrain the image encoder broadly on image-only archives, where data is abundant, then use the paired corpus only for the fusion and spatial components, which gets breadth where breadth is available and pairing where pairing is essential. Whether a paper does this is worth checking, because it is the design the constraint implies, and a model that trains everything from scratch on the paired corpus alone has forgone the one modality where large-scale data exists.

**Key points:** pairing restricts the corpus to research cohorts, against millions of archival slides and tens of millions of cells; richer supervision on fewer, more structured cases; the three consequences, institutional concentration, selection bias toward large well-preserved academic specimens, and low effective diversity; the staged remedy of broad image-only pretraining plus paired fusion training; checking whether the paper does this.

</details>

**Q6.** Spot resolution contains several cells. What does that prevent?

<details>
<summary>Show answer & key points</summary>

**Answer.** It prevents any claim about individual cells on the molecular side, because a spot's expression is a mixture of the cells it contains, so what is measured is composition multiplied by cell-type-specific expression summed over the cells present. Three specific consequences follow. A statement that a particular cell type expresses a gene in a particular region cannot be made directly, since the signal could come from any constituent cell type, and resolving it requires deconvolution with all the assumptions that entails, including a reference whose missing cell types bias the result. An apparent change in a spot between conditions may be a change in composition rather than a change in any cell's expression, which is the recurring confound of all bulk and near-bulk measurement and is the same issue as tumour purity dominating bulk profiles. And co-expression within a spot does not imply co-expression within a cell, so inferring that two genes act together from their spot-level correlation is unsound when they may be expressed by two different cell types that happen to co-occur. The image side is not subject to this, since it resolves individual nuclei, which creates an asymmetry worth noting: the model has single-cell structural information and multi-cell molecular information for the same location, and a natural use of the pairing is to let morphology inform the deconvolution of the spot, since the image reveals how many cells of what apparent type are present. Whether the model exploits that asymmetry, rather than merely concatenating the two representations, is a good question to ask of any such architecture.

**Key points:** spot expression is a mixture, so it is composition times cell-type expression; cell-level molecular claims need deconvolution with its reference assumptions; apparent changes may be compositional, as with tumour purity in bulk; within-spot co-expression does not imply within-cell co-expression; the image resolves nuclei, creating an asymmetry that could inform deconvolution; asking whether the model exploits it rather than concatenating.

</details>

**Q7.** Place STORM among the histology-to-molecular models.

<details>
<summary>Show answer & key points</summary>

**Answer.** They differ in which direction the inference runs and at what granularity. DeepSpot-M and similar histology-to-expression models predict molecules from the image, so at deployment only the image is needed, which is the clinically attractive configuration since H&E is universal, and the gene vocabulary can be opened by treating a gene as a query embedding rather than an output index. H&Enium is a method paper about the alignment objective, keeping both encoders frozen to isolate the question of whether the standard contrastive target is right when negatives are genuinely similar cells. PAST trains a morpho-molecular encoder on roughly twenty million exactly paired cell images and transcriptomes, giving single-cell granularity and genuine molecular grounding at the cost of segmentation dependence and a small patient-level sample. SQUALL aligns whole slides to spatial molecular programmes at a scale of nearly nine hundred patients, which makes its prognostic claims far better powered. mSTAR supervises a slide-level model with bulk transcriptomes and pathology reports, which is the richest supervision but brings purity and report-leakage confounds. STORM differs from all of these in requiring both modalities at inference rather than predicting one from the other: it is a joint representation, not a translation. That is more informative when both are available, which is the research setting, and less useful clinically, where the point of the whole area is usually to avoid needing the expensive modality. The sharpest way to state the distinction is that translation models buy cheapness and joint models buy completeness, and which is wanted depends on whether the deployment will have spatial data.

**Key points:** histology-to-expression models predict molecules from the image, needing only the image at deployment, with gene-as-query opening the vocabulary; H&Enium isolates the alignment objective with frozen encoders; PAST gives single-cell grounding at ~20 M pairs, limited by segmentation and patient n; SQUALL aligns to programmes at ~898 patients with better-powered prognosis; mSTAR uses bulk plus reports with purity and leakage confounds; STORM is a joint representation requiring both at inference, so translation buys cheapness and joint models buy completeness.

</details>

**Q8.** Design the evaluation that would establish STORM's thesis.

<details>
<summary>Show answer & key points</summary>

**Answer.** The thesis has two separable parts, that multimodality helps and that spatial context helps, so the evaluation must separate them. The core is the four-way ablation under one protocol, expression-only, histology-only, both without the spatial encoder, and the full model, reported on every task with the gaps as the headline quantities rather than the absolute scores. Tasks must include ones where each modality should individually fail, since a modality's contribution is only demonstrated where the other cannot substitute: morphology-dependent tasks such as distinguishing architectural patterns that share a molecular profile, and molecule-dependent tasks such as distinguishing transcriptionally distinct populations that look identical. Spatial claims need tasks where direction or context is the answer, such as distance to an invasion front or interface-versus-interior position, with an expression-only baseline reported to confirm the task is not solvable without context. Evaluation must be site-stratified with both random-split and held-out-site numbers, and any clinical claim needs external validation on an independent cohort, given that confounding has two routes here. Generalisation should be tested by holding out an entire organ and an entire platform, since spot geometry differs between platforms and transfer across them is the practical question. Finally, performance should be reported per organ rather than pooled, since eighteen organs from six hundred and thirty-two sections means some organs are represented by very few samples and a pooled average conceals that. The result that would convince me is a gain over the better single modality concentrated on tasks where that modality should fail, surviving held-out-site evaluation.

**Key points:** separate the two claims, multimodality and spatial context, via the four-way ablation with gaps as headline; include tasks where each modality should individually fail, naming morphology-dependent and molecule-dependent examples; spatial tasks where direction is the answer with expression-only verification; site-stratified with dual reporting plus external validation given two confounding routes; held-out organ and platform; per-organ reporting given thin organs; states the convincing outcome.

</details>

**Q9.** Four spatial foundation models appeared in 2026 with different abstractions. What does that tell you?

<details>
<summary>Show answer & key points</summary>

**Answer.** That the field has not settled what the unit of analysis should be, which is a marker of an immature area and is itself the most informative fact about it. Laminar embeds individual transcripts and lets scale be chosen at query time by pooling, requiring no segmentation. spaGFM embeds cells and their neighbourhoods, serialising graphs into sequences by random walks so a transformer can consume them at atlas scale. NexuST interleaves gene-level and cell-level modelling so each refines the other, while reporting that cell-intrinsic expression alone remains strong. STORM takes the spot together with its matched histology and integrates across neighbours with their positions. These are not variations on a shared design; they disagree about what the atom is, whether segmentation should be used at all, whether morphology belongs in the representation, and whether scale is a training commitment or a query. When a field converges, papers differ in architecture within a shared formulation, as happened with sequence-to-function models where everyone agreed the input is a one-hot window and the output is a track. Here the formulation itself is contested, which means benchmark comparisons between these models are partly comparisons between incommensurable things, and the honest reading of any ranking among them is that it reflects the benchmark's implicit choice of unit as much as model quality. The constructive response is that each model should be evaluated on questions natural to its own abstraction as well as on a shared benchmark, and that the shared benchmark should include tasks at several scales so that a model committed to one unit cannot win by the benchmark agreeing with its commitment.

**Key points:** the unit of analysis is unsettled, which marks an immature field; summarises the four abstractions, transcript field, serialised cell graphs, interleaved gene-and-cell, and spot-plus-histology; they disagree on the atom, on segmentation, on morphology and on whether scale is a commitment or a query; contrasts with converged fields like sequence-to-function where the formulation is shared; rankings partly reflect the benchmark's implicit unit; evaluate on native questions plus multi-scale shared benchmarks.

</details>

# scPRINT: Gene Networks from a Pretrained Cell Model

**Paper:** Kalfon, J., Samaran, J., Peyré, G. & Cantini, L. "scPRINT: pre-training on 50 million cells allows robust gene network predictions." *Nature Communications* 16, 3607 (16 April 2025). [doi:10.1038/s41467-025-58699-1](https://doi.org/10.1038/s41467-025-58699-1) · code: `cantinilab/scPRINT`
**Lecture link:** L7–L8 — **gene regulatory network inference** done by a foundation model instead of by a dedicated algorithm. Compare [scGPT](papers/scgpt.md) and [Geneformer](papers/geneformer.md) (same family, different purpose), [the zero-shot critique](papers/scfm-zeroshot.md), [the gene-embedding hub](papers/gene-embedding-hub.md), [GEARS](papers/gears.md) (uses a *given* network rather than inferring one), [TranscriptFormer](papers/transcriptformer.md).
**Keywords:** scPRINT, gene regulatory network, GRN inference, attention as network, cellxgene, 50 million cells, denoising, bottleneck reconstruction, cell label classification, zero-shot, batch effect correction, cell-type-specific network, genome-wide, SCENIC, atlas-level benchmark

**2026:** [the scFM GRN benchmark](papers/scfm-grn-benchmark.md) — the benchmark that tests this claim.


> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Input** | A cell's scRNA-seq expression profile (plus cell-label metadata during pretraining). (cite index="89-1">Pretrained on more than 50 million cells from the cellxgene database.</cite> |
> | **Primary output** | (cite index="89-1">Cell-type-specific genome-wide gene networks.</cite> A **gene × gene matrix per cell type** — not an embedding. |
> | **Secondary outputs** | (cite index="89-1">Predictions on many related tasks, such as cell annotations, batch effect correction and denoising, without fine-tuning.</cite> |
> | **Pretraining tasks** | (cite index="91-1">Denoising, bottleneck reconstruction, and cell-label classification.</cite> |
> | **The trick** | The network is read out of the model's **attention**, so a gene–gene matrix is obtained without ever being trained on one. |

> **TL;DR.** Most single-cell foundation models are built to produce **cell embeddings**; scPRINT is built to produce a **gene network**. (cite index="92-1">A cell is governed by the interaction of myriads of macromolecules, and inferring such a network of interactions has remained an elusive milestone in cellular biology.</cite> Classical GRN inference struggles because (cite index="88-1">inference methods do not scale to the number of genes and cells present in single-cell RNA datasets, and they need many cells.</cite> scPRINT's answer: pretrain a transformer over genes on 50 million cells with three complementary objectives, then read the gene–gene network out of the attention. (cite index="87-1">It demonstrates superior performance in gene network inference to the state of the art, as well as competitive zero-shot abilities in denoising, batch effect correction and cell label prediction.</cite>

> **🧭 EXAM USE.** Four things. (1) **Attention as a network** — the central move, and the one with the strongest objections. (2) **The three pretraining tasks** and why they are complementary rather than redundant. (3) **Why GRN inference is the task where a foundation model should help most**, which is a genuinely good argument. (4) **The ground-truth problem** — GRN benchmarks have no clean truth, which is why "superior to the state of the art" needs unpacking.

---

## 1. Why GRN inference is the right task for a foundation model

🧮 **The argument, which is better than it first appears.** Classical GRN inference estimates dependencies between genes from co-expression across cells, and it faces a hard statistical wall: with ~20,000 genes there are ~2×10⁸ possible pairs, and a single dataset has at most a few hundred thousand cells, so the problem is enormously under-determined — far more parameters than observations. Hence (cite index="88-1">methods do not scale to the number of genes and cells present and need many cells.</cite> The standard responses are to restrict to transcription factors, to a few thousand variable genes, or to impose sparsity.

A pretrained model attacks the wall differently. It estimates gene–gene relationships from **50 million cells across the whole cellxgene corpus**, that is across hundreds of tissues and conditions, and then conditions that global knowledge on a particular cell type. **The statistical problem is moved from "estimate 2×10⁸ parameters from one dataset" to "adapt a globally estimated structure to a local context"**, which is precisely the kind of problem transfer is good at, and which is why GRN inference is arguably a better fit for foundation-model pretraining than cell-type annotation is — annotation is already solved well by simple methods, whereas network inference is genuinely data-limited.

⚖️ **The counter-argument.** Co-expression across 50 million heterogeneous cells is dominated by cell-type composition: two genes appear correlated because both are high in the same cell types, which is confounding rather than regulation. Pretraining at scale amplifies that confound as readily as it amplifies signal, so **the cell-type conditioning is doing essential work and its adequacy is the thing to probe** — a "cell-type-specific" network that is largely the global network with small perturbations would reproduce the confound while appearing to resolve it.

---

## 2. The three pretraining tasks

(cite index="91-1">Denoising, bottleneck reconstruction, and cell-label classification.</cite>

| Task | What it forces | What it would miss alone |
|---|---|---|
| **Denoising** | Recover true expression from a corrupted profile — so the model must learn which genes predict which, which is exactly a conditional dependence structure | Could be solved by smoothing toward the cell-type mean, learning composition rather than regulation |
| **Bottleneck reconstruction** | Reconstruct the profile through a narrow representation — so the model must compress to the cell's essential axes of variation | Compression alone need not preserve gene-level dependencies, only the dominant factors |
| **Cell-label classification** | Predict the annotated cell type and other labels — so the representation must separate cell types | Says nothing about within-type gene relationships |

🧮 **Why three and not one — the design question.** Each objective constrains a different aspect, and crucially each one's shortcut is covered by another. Denoising alone can be gamed by predicting the cell-type average, which is the composition confound in §1; adding label classification means cell-type identity is handled explicitly by a dedicated head, so the denoising task has less incentive to spend capacity on it. Bottleneck reconstruction prevents the model from becoming a lookup table, which pure denoising permits since a near-identity map denoises well if noise is modest. **Together they target what the network read-out needs: dependencies that survive after cell identity is accounted for.** This is a much more careful objective design than the single masked-token objective of most scFMs, and it is the strongest part of the paper.

⚠️ **Note what the label task implies.** Using cell labels during pretraining means scPRINT is **not purely self-supervised** — it consumes curated annotations. That is defensible, since cellxgene is annotated, but it affects comparisons with purely self-supervised models and means the model inherits the annotation scheme's biases. It also sharpens the circularity question: a network validated against known biology, from a model trained partly on curated labels, is validated against something related to its training signal (see [TranscriptFormer](papers/transcriptformer.md) §1 and [GEARS](papers/gears.md)).

---

## 3. Attention as a network

The network is extracted from the model's attention over genes: a gene × gene matrix per cell type, genome-wide, with no network ever supplied as a training target.

🧮 **Why this is appealing.** The model was never asked to produce a network, so the network is not fitted to any existing database and cannot simply be reproducing one — which is a real advantage over supervised approaches that learn from a curated GRN and then recover it. And because attention is computed per input, the network is **conditioned on the cell**, giving cell-type specificity for free rather than requiring separate inference per cell type.

⚖️ **Why attention is nonetheless a contested read-out, and this is the main objection to have ready.**
- **Attention is not explanation.** A well-established result in NLP: attention weights can be altered substantially without changing predictions, so they are not a faithful account of what the model used. A high attention weight between two genes is evidence that the model's computation links them, not that a regulatory relationship exists.
- **Attention is symmetric in use, regulation is not.** Transcription is directional — a transcription factor regulates a target, not the reverse — whereas attention as read out gives an association. Direction, if claimed, must come from elsewhere, which is why [GET](papers/get.md) adds a LiNGAM step to orient edges rather than reading direction from attention.
- **Many heads, many layers.** Which attention is "the network" is a choice, and different aggregations give different networks — the paper's own phrasing about heads indicates this is a decision rather than a reading.
- **Correlation remains correlation.** Attention trained on observational expression can only encode association; nothing in the objective distinguishes regulation from co-regulation by a shared upstream factor. **This is the same limitation Arc states for [State](papers/state.md)**: observational data cannot establish causation, however much of it there is.

---

## 4. The ground-truth problem

(cite index="87-1">Superior performance in gene network inference to the state of the art</cite>, on (cite index="87-1">atlas-level benchmarks.</cite>

⚖️ **Unpack this carefully, because GRN benchmarking is the weakest-grounded evaluation in the course.** There is no clean ground-truth network. The available references each have a distinct defect:

| Reference | Defect |
|---|---|
| **Curated databases** (TF–target from literature) | Biased to well-studied factors; mostly not cell-type-specific; incomplete, so a correct novel edge counts as a false positive |
| **ChIP-seq of TF binding** | Binding is not regulation — most binding events have no functional consequence, the same gap as between a [Hi-C loop and an enhancer–gene link](papers/abc-crispri.md) |
| **Perturbation data** (Perturb-seq) | The best reference, being interventional, but sparse, cell-line-specific, and it measures *effects* including indirect ones rather than direct edges |
| **Co-expression** | Circular — it is essentially what the model computes |

🧮 **What follows for reading the claim.** "Superior to the state of the art" is a statement about agreement with a chosen reference, so **which reference was used determines what the claim means**, and a method can rank first against curated databases while ranking differently against perturbation data. The right things to ask are: which references, were multiple used, was performance consistent across them, and — the decisive one — **was any evaluation interventional?** A network whose edges predict what happens when a gene is perturbed is a network; one that agrees with a literature database is a hypothesis list correlated with existing knowledge. This is the identical argument to the [CRISPRi-versus-correlation](papers/abc-crispri.md) distinction for enhancers, and it is the single most transferable idea in this part of the course.

---

## 5. The zero-shot claims

(cite index="87-1">Competitive zero-shot abilities in denoising, batch effect correction, and cell label prediction</cite>, (cite index="89-1">without fine-tuning.</cite>

⚖️ **"Competitive" is the honest word, and note what it concedes.** These three tasks are not scPRINT's purpose; they are checks that the representation is sound. The relevant context is [the zero-shot evaluation of single-cell foundation models](papers/scfm-zeroshot.md), which found frozen scGPT and Geneformer embeddings often beaten by 2,000 highly variable genes, and scVI and Harmony beating them on batch metrics. Claiming *competitiveness* rather than superiority on exactly those tasks is consistent with that literature and is appropriately modest. **The strategic point is that scPRINT's case does not rest on them**: its claim is on networks, and the zero-shot results serve to show the representation is not degenerate. An answer that notes this — that the paper puts its weight on the task where a foundation model has a genuine statistical argument, and makes only modest claims elsewhere — is reading the paper correctly.

---

## 6. Limitations

- **Attention is not a faithful explanation**, is undirected, and requires a choice of aggregation across heads and layers (§3).
- **Observational data cannot establish causation**, so edges are associations; co-regulation by a shared factor is indistinguishable from regulation (§3).
- **No clean ground truth** for networks; the headline comparison depends on the reference chosen, and interventional evaluation is the gap to check (§4).
- **Not purely self-supervised** — cell labels are a pretraining task, so curated annotations enter and their biases are inherited (§2).
- **Composition confound**: co-expression across 50 million heterogeneous cells is dominated by cell-type composition, and the adequacy of cell-type conditioning in removing it is the thing to probe (§1).
- **cellxgene is the corpus**, so coverage follows what has been deposited and annotated — biased toward human, toward common tissues, and toward whatever the annotation ontology captures.
- **Zero-shot results are "competitive", not superior**, consistent with the broader scFM critique (§5).
- **Genome-wide networks are enormous** and almost entirely unvalidated; any practical use requires thresholding, and the threshold is a free parameter that determines the result.

---

## 7. Exam-style questions

**Q1.** State scPRINT's input and output, and say how its output differs from scGPT's.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The input is a cell's single-cell RNA sequencing expression profile, together with cell-label metadata during pretraining, and the model was pretrained on more than fifty million cells drawn from the cellxgene database. The primary output is a cell-type-specific genome-wide gene network, that is a gene-by-gene matrix for a given cell type, and this is what distinguishes the model: where scGPT, Geneformer and most of that family are built to produce a cell embedding to which a downstream task head is attached, scPRINT is built to produce a network, and the cell embedding is incidental rather than the product. Secondary outputs, obtained without fine-tuning, include cell annotations, batch effect correction and denoising. The mechanism by which the network is obtained is the distinctive technical move: it is read out of the model's attention over genes, so a gene-by-gene matrix is produced even though no network was ever supplied as a training target, and because attention is computed per input the network is conditioned on the cell, which delivers cell-type specificity without requiring separate inference for each cell type. The pretraining objectives are three, namely denoising, bottleneck reconstruction and cell-label classification.

**Grading keywords:** input is scRNA-seq expression plus labels in pretraining, >50 M cells from cellxgene (0.5); primary output is a cell-type-specific genome-wide gene-by-gene network, not an embedding, unlike scGPT (0.75); secondary zero-shot outputs named (0.25); the network is read from attention with no network as a training target, and is per-input hence cell-conditioned (0.75).

</details>

**Q2.** Why is GRN inference a better fit for foundation-model pretraining than cell-type annotation?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because network inference is genuinely data-limited in a way that annotation is not. With roughly twenty thousand genes there are about two hundred million possible gene pairs, while a single dataset contains at most a few hundred thousand cells, so estimating a network from one dataset is enormously under-determined, with far more parameters than observations; this is why classical methods do not scale to the numbers of genes and cells present in single-cell data and why they require many cells, and why the standard responses are to restrict attention to transcription factors or to a few thousand variable genes, or to impose sparsity. Pretraining attacks this differently by estimating gene-gene relationships across fifty million cells spanning hundreds of tissues and conditions and then conditioning that global structure on a particular cell type, which converts the problem from estimating two hundred million parameters from one dataset into adapting a globally estimated structure to a local context, and adaptation from a global prior is precisely the kind of problem transfer learning handles well. Cell-type annotation, by contrast, is already performed well by simple methods, including marker-based assignment and nearest-neighbour classification on highly variable genes, so there is little headroom for pretraining to add value; indeed the zero-shot evaluation literature found frozen foundation-model embeddings frequently beaten by selecting two thousand highly variable genes on exactly such tasks. The counter-argument that must be acknowledged is that co-expression across fifty million heterogeneous cells is dominated by cell-type composition, since two genes appear correlated merely because both are high in the same cell types, so scale amplifies that confound as readily as it amplifies signal and the cell-type conditioning is therefore doing essential work whose adequacy must be probed.

**Grading keywords:** ~2×10⁸ pairs against at most a few hundred thousand cells, so the problem is under-determined, with the classical restrictions named (0.75); pretraining converts estimation into adaptation of a global structure, which transfer suits (0.75); annotation is already solved by simple methods, with the HVG finding as evidence of low headroom (0.5); the composition confound counter-argument, so conditioning carries the weight (0.5).

</details>

**Q3.** Why three pretraining tasks rather than one?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because each objective constrains a different aspect of the representation and, more importantly, each one's shortcut is closed by another. Denoising requires the model to recover true expression from a corrupted profile, which forces it to learn which genes predict which and is therefore almost exactly a conditional dependence structure, the object a network is meant to capture; but denoising alone can be gamed by predicting the cell-type average, which is precisely the composition confound, so it risks learning composition rather than regulation. Bottleneck reconstruction requires the profile to be reconstructed through a narrow representation, forcing compression to the cell's essential axes of variation and preventing the model from becoming a near-identity lookup table, which pure denoising would permit since an approximate identity map denoises adequately when noise is modest; but compression alone need not preserve gene-level dependencies, only the dominant factors. Cell-label classification requires the representation to separate annotated cell types, which means cell identity is handled explicitly by a dedicated head so that the denoising objective has less incentive to spend capacity on it; but this task by itself says nothing about gene relationships within a type. Taken together the three target what the network read-out actually needs, namely dependencies that survive once cell identity has been accounted for. This is a considerably more deliberate objective design than the single masked-token objective used by most single-cell foundation models and is arguably the strongest part of the paper. One consequence should be noted: because cell labels are used in pretraining, scPRINT is not purely self-supervised, so it consumes curated annotations, inherits their biases, and is not strictly comparable with purely self-supervised models.

**Grading keywords:** denoising learns conditional dependence but can be gamed by the cell-type mean, the composition confound (0.75); bottleneck prevents a lookup-table solution but preserves only dominant factors (0.5); label classification handles identity explicitly so denoising need not, but says nothing within-type (0.5); together they target dependencies surviving cell identity, a more deliberate design than a single masked objective (0.5); the labels make it not purely self-supervised, inheriting annotation bias (0.25).

</details>

**Q4.** What are the objections to reading a gene network out of attention?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Four, and they are cumulative. First, attention is not explanation: it is well established, originally in natural language processing, that attention weights can be altered substantially without changing a model's predictions, so they are not a faithful account of what the model actually used; a high attention weight between two genes is therefore evidence that the model's computation links them, not that a regulatory relationship exists. Second, attention as read out is an association and is effectively symmetric, whereas transcriptional regulation is directional, since a transcription factor regulates a target and not the reverse; direction, if it is claimed, must come from somewhere else, which is exactly why GET adds a LiNGAM step to orient its edges rather than attempting to read direction from the model itself. Third, a transformer has many heads across many layers, so which attention constitutes the network is a choice rather than a reading, and different aggregation schemes yield different networks; this is a free parameter that affects the result. Fourth, and most fundamentally, attention trained on observational expression can only encode association, and nothing in the objective distinguishes a regulatory relationship from co-regulation of both genes by a shared upstream factor; this is the same limitation that Arc states explicitly for State, namely that observational single-cell data are generally insufficient for inferring causal relationships however much of them one has. Set against these there is one genuine advantage worth stating: because no network was ever supplied as a training target, the output cannot simply be reproducing a curated database, which is a real advantage over supervised approaches that learn from an existing network and then recover it.

**Grading keywords:** attention is not faithful, since weights can change without changing predictions (0.75); attention is symmetric while regulation is directional, hence GET's LiNGAM step (0.75); head and layer aggregation is a free choice yielding different networks (0.5); observational data give association not causation, as Arc states for State (0.75); credits the advantage that no network was a training target (0.25).

</details>

**Q5.** "Superior to the state of the art in gene network inference." What must you ask?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Which reference network the comparison was made against, because there is no clean ground truth for gene regulatory networks and each available reference has a distinct defect, so the claim means different things depending on the choice. Curated databases of transcription-factor-to-target relationships drawn from the literature are biased toward well-studied factors, are mostly not cell-type-specific, and are incomplete, which means a correct novel edge is scored as a false positive. Chromatin immunoprecipitation data on transcription factor binding suffer from the fact that binding is not regulation, since most binding events have no functional consequence, which is the same gap as between a Hi-C contact and a functional enhancer-gene link. Perturbation data such as Perturb-seq are the best reference because they are interventional, but they are sparse, specific to the cell lines in which they were generated, and they measure effects including indirect ones rather than direct edges. Co-expression is circular, being essentially what the model computes. Consequently I would ask whether multiple references were used, whether performance was consistent across them, and above all whether any evaluation was interventional, since that is the decisive question: a network whose edges predict what happens when a gene is perturbed is a network, whereas one that merely agrees with a literature database is a hypothesis list correlated with existing knowledge. I would also ask how the genome-wide network was thresholded, since an unthresholded gene-by-gene matrix contains hundreds of millions of entries and the threshold is a free parameter that determines precision and recall, and whether precision was reported at a fixed small top fraction rather than as an aggregate. This is the same argument as the distinction between CRISPR interference evidence and correlative evidence for enhancer-gene links.

**Grading keywords:** asks which reference, since there is no clean truth (0.5); names at least three references with their specific defects, curated bias and incompleteness, binding is not regulation, Perturb-seq sparse and indirect, co-expression circular (0.75); asks for multiple references and consistency, with interventional evaluation as decisive (0.75); thresholding as a free parameter and precision at a top fraction (0.5); the CRISPRi-versus-correlation parallel (0.25).

</details>

**Q6.** The zero-shot results are described as "competitive". Why is that the right word?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because it accurately reflects what is known about this model class on those particular tasks, and because those tasks are not what the paper is claiming. Denoising, batch effect correction and cell label prediction are checks that the learned representation is sound rather than the model's purpose, and the relevant context is the zero-shot evaluation of single-cell foundation models, which found that frozen scGPT and Geneformer embeddings were frequently beaten by the simple expedient of selecting two thousand highly variable genes, and that scVI and Harmony outperformed them on batch correction metrics for several datasets. Claiming competitiveness rather than superiority on exactly the tasks where that literature found foundation models to be no better is therefore both consistent with the evidence and appropriately modest, and it would have been a warning sign had the paper claimed to lead on them without addressing those baselines. The strategic reading, which is the point worth making, is that scPRINT places its weight on the one task where a foundation model has a genuine statistical argument, namely network inference, where the problem is genuinely under-determined from a single dataset and global pretraining converts estimation into adaptation; and it makes only modest claims on the tasks that simple methods already handle. That is a coherent position and a more defensible one than claiming broad superiority. The zero-shot results function to demonstrate that the representation is not degenerate, which matters because a model whose attention is to be read as a network must at least have learned a sensible representation of cells, and they should be read as a sanity check rather than as a contribution.

**Grading keywords:** the three tasks are soundness checks, not the model's purpose (0.5); the zero-shot literature found HVG beating frozen embeddings and scVI/Harmony leading on batch, so competitiveness is consistent and modest (0.75); the strategic reading, weight placed on the task with a real statistical argument and modest claims elsewhere (0.75); the results show the representation is not degenerate, a prerequisite for reading attention as a network (0.5).

</details>

**Q7.** How does the composition confound threaten the whole approach?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Co-expression measured across a heterogeneous population is dominated by cell-type composition rather than by regulation: two genes will appear strongly correlated across fifty million cells simply because both are highly expressed in the same cell types and low elsewhere, which reflects cell identity and not any regulatory relationship between them. The threat is that scale makes this worse rather than better, since a larger and more heterogeneous corpus contains more cell types and therefore more opportunity for identity-driven correlation, so pretraining at this scale amplifies the confound just as readily as it amplifies genuine dependence; a network read from such a model could consist largely of pairs of cell-type marker genes. The design feature intended to address it is cell-type conditioning, since attention is computed per input and the resulting network is therefore specific to the cell being processed, and the cell-label classification pretraining task further ensures that identity is captured explicitly by a dedicated head so that other parts of the model have less incentive to encode it. Whether that suffices is the thing to probe, and the specific diagnostic I would apply is to compare the cell-type-specific networks with one another and with a global network: if the per-cell-type networks are largely the global network with small perturbations, then the conditioning is cosmetic and the confound persists beneath an appearance of resolution, whereas genuinely cell-type-specific regulation should produce substantially different edge sets between distinct types. A complementary check is to verify that the networks are not enriched for pairs of canonical marker genes of the same cell type, which is what the confound would produce most visibly.

**Grading keywords:** co-expression across heterogeneous cells reflects composition, so marker pairs appear connected (0.75); scale amplifies the confound because more cell types mean more identity-driven correlation (0.75); conditioning per input plus the label head are the intended remedies (0.5); the diagnostic, compare per-type networks against each other and a global network; cosmetic conditioning means small perturbations of the global network (0.75); check for enrichment of same-type marker pairs (0.25).

</details>

**Q8.** How does scPRINT relate to GEARS, and what would combining them require?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** They stand in an inverse relationship with respect to the network. GEARS takes a gene-gene network as given, specifically one derived from Gene Ontology annotations, and uses a graph neural network over it to produce perturbation embeddings so that a gene never perturbed in training inherits a representation from its annotated neighbours; the network is an input and the prediction is the output. scPRINT produces the network as its output, inferring a cell-type-specific genome-wide gene network from expression via attention, with no network supplied. The natural combination is therefore to replace GEARS's Gene Ontology graph with an scPRINT-inferred network, and the motivation is substantial: GEARS's dependence on Gene Ontology is its principal weakness, since annotation is curated from published experiments and is sparse for poorly studied genes, so performance is highest exactly where biology is already known, and the resulting failures follow annotation structure systematically rather than at random. An inferred network would in principle cover all genes, including unannotated ones, and would be specific to the cell type rather than annotation-wide. What the combination would require is, first, that the inferred network be good enough, which returns to the ground-truth problem, so the substitution should be evaluated by whether it improves GEARS's predictions rather than by network quality metrics; second, careful attention to circularity, since an inferred network derived from expression in the same cells used for the perturbation evaluation could leak information; and third, honesty about the fact that it does not escape the deeper objection, because both an annotation-derived and an attention-derived network are associational, and the evaluation would still need to run against the mandatory baselines, meaning a train-mean predictor, a linear model, and a retrieval baseline, under per-perturbation metrics.

**Grading keywords:** GEARS takes a network as input while scPRINT produces one as output (0.75); the motivation, GO's sparsity and literature bias make GEARS strongest where biology is known with systematic failures (0.75); the combination must be judged by whether it improves predictions, not by network metrics (0.5); circularity risk if the network is inferred from the same cells (0.5); it does not escape the associational objection, and mandatory baselines still apply (0.5).

</details>

**Q9.** Design the evaluation that would establish scPRINT's networks are real.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The claim is that the inferred edges reflect regulation, so the evaluation must be interventional, because no agreement with an observational or curated reference can distinguish regulation from co-regulation. The decisive design uses perturbation data: take Perturb-seq or CRISPR interference screens in a cell type for which scPRINT can produce a network, and ask whether the predicted neighbours of a perturbed gene are enriched among the genes that actually change when it is perturbed, scored per perturbation and compared against two controls, namely edges sampled at random and edges matched for expression level and for cell-type specificity, since the composition confound predicts that marker genes of the same type will appear connected and those genes are also the ones most likely to move under any perturbation. I would restrict the primary analysis to direct effects where possible, since a perturbation screen measures indirect consequences too, and would report precision at a small top fraction rather than an aggregate over the whole genome-wide matrix, because the matrix contains hundreds of millions of entries and an aggregate is meaningless; I would also report how the threshold was chosen and show the result across a range of thresholds. Second, I would test the cell-type specificity claim directly by comparing per-cell-type networks against one another and against a global network, since conditioning that produces only small perturbations of the global network is cosmetic. Third, I would include the ablations that attribute the result to the design: the model with each of the three pretraining tasks removed in turn, a version trained without cell labels so that the contribution of curated annotation is isolated, and alternative attention aggregations across heads and layers, since that choice is free and currently unexamined. Fourth, I would compare against classical inference methods such as SCENIC run on the same cells with the same gene set, and against a plain co-expression network, which is the trivial baseline this entire literature must beat. Finally, since prediction is the point, I would require a prospective test: nominate edges absent from all curated references, perturb the implicated regulators, and report the hit rate, because that is the only evidence that cannot be obtained by agreement with prior knowledge.

**Grading keywords:** interventional evaluation with Perturb-seq or CRISPRi, scored per perturbation against random and expression-and-specificity-matched controls because of the composition confound (0.75); direct versus indirect effects, precision at a top fraction, threshold sensitivity (0.5); test cell-type specificity against a global network (0.5); ablate the three pretraining tasks, the label supervision, and attention aggregation (0.75); compare against SCENIC and a plain co-expression baseline (0.5); a prospective test of edges absent from references (0.5).

</details>

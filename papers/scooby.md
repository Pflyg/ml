# scooby: Multimodal Genomic Profiles from DNA Sequence at Single-Cell Resolution

**Paper:** Hingerl, J. C., Martens, L. D., Karollus, A., Manz, T., Buenrostro, J. D., Theis, F. J. & Gagneur, J. "scooby: modeling multimodal genomic profiles from DNA sequence at single-cell resolution." *Nature Methods* 22, 2275–2285 (2025). [doi:10.1038/s41592-025-02854-5](https://doi.org/10.1038/s41592-025-02854-5) · [Docs](https://scooby.readthedocs.io/)
**Lecture link:** L4/L7 bridge. This is the model [AlphaGenome](papers/alphagenome.md) names as the missing single-cell conditioning, and it is built directly on [Borzoi](papers/borzoi.md).
**Keywords:** single-cell resolution, scRNA-seq coverage, scATAC-seq insertions, Borzoi foundation model, LoRA, parameter-efficient fine-tuning, cell-state-specific decoder, cell embedding conditioning, 524 kb, 32 bp, hematopoiesis, in silico motif deletion, lineage transcription factors, eQTL decomposition, single-cell variant effects, pseudobulk, held-out genes, sequence-level splits

**Recent (2025–26):** [Decima](papers/decima.md), [GET](papers/get.md).


> **TL;DR.** Bulk sequence-to-function models predict an average over a tissue. scooby makes the prediction **cell-specific** by taking a pretrained **Borzoi** (524 kb → 32 bp coverage), adapting its stem with **LoRA**, and replacing its fixed output heads with a **decoder conditioned on a cell's position in a precomputed single-cell embedding**. The same sequence therefore yields different profiles for different cells. It predicts **scRNA-seq coverage and scATAC-seq insertion profiles** jointly, recovers cell-specific expression of held-out genes, identifies lineage transcription factors by in silico motif deletion, and **decomposes bulk eQTL effects into single-cell effects** across accessibility and expression.

---

## 1. Background: why bulk models are not enough

A bulk RNA-seq track is an average over a heterogeneous tissue. Two consequences follow. First, a model trained on it learns the average regulatory logic, so cell-type-specific regulation is systematically smoothed away; this is the "cell-type-specific patterns need further work" limitation that AlphaGenome lists. Second, variant-effect predictions are also averages, so a variant that raises expression in one lineage and lowers it in another can appear inert.

Earlier single-cell sequence models existed but were **local**: they predicted binarised or pseudobulked read-outs from short windows, so they could not capture the distal regulation that defines cell identity. scooby's premise is that the right move is not to train a single-cell model from scratch, for which data are far too sparse, but to **adapt a strong bulk model**.

## 2. Inputs → outputs

| | Content |
|---|---|
| Sequence input | **524,288 bp** of DNA (Borzoi's window), one-hot |
| Cell input | The cell's coordinates in a **precomputed single-cell embedding** (for example from a standard scRNA/scATAC integration), which is what makes the prediction cell-specific |
| Trunk | Borzoi stem, **frozen except for LoRA adapters**, producing sequence embeddings at **32 bp** resolution |
| Decoder | A **cell-state-conditioned** decoder (an MLP on the Borzoi embedding combined with the cell embedding) |
| Outputs | **scRNA-seq coverage** and **scATAC-seq insertion** profiles along the sequence, per cell |
| Splits | The **same sequence-level train/test splits as Borzoi**, so genomic regions cannot leak between pretraining and fine-tuning |

🧮 **Why LoRA?** Full fine-tuning of a model the size of Borzoi on a single-cell dataset would overfit and would be expensive. LoRA (low-rank adaptation) freezes the pretrained weights and learns small low-rank update matrices alongside them, so that the number of trainable parameters is a tiny fraction of the model while the adaptation can still change the representation substantially. It also preserves the pretrained behaviour as a fallback, which matters because the single-cell signal is extremely sparse.

⚖️ **The key design decision: condition on an embedding, not on a label.** Conditioning on a discrete cell-type label would limit the model to the annotated types and would force a hard assignment for cells on a continuum. Conditioning on a **position in a continuous embedding** means the model can be queried for any cell, including intermediate differentiation states and cells of types it was not explicitly trained on, which is what the authors mean by strong generalisation. The cost is that the embedding is computed externally, so its biases — which genes it used, how it was batch-corrected — are inherited.

## 3. What it was shown to do

- **Cell-specific expression of held-out genes.** Because the splits follow Borzoi's, the evaluated genes were never seen during pretraining or fine-tuning, and the comparison is made against informative references: single cells against their own pseudobulk, against scooby's prediction, and against the average of their 100 nearest neighbours. The nearest-neighbour comparison is the important control, since it asks whether scooby does better than simply borrowing from similar cells.
- **Assay adaptation.** Borzoi was not trained on scRNA-seq, yet scooby adapts to it, which is evidence that the pretrained sequence representation transfers across assay type.
- **Lineage regulators by in silico motif deletion.** Deleting a transcription-factor motif in silico and measuring the predicted change in each cell identifies which lineages depend on that factor, recovering known hematopoietic regulators and nominating putative target genes.
- **Decomposing bulk eQTLs.** Given a variant with a known bulk eQTL effect, scooby predicts its effect per cell, so a bulk effect can be attributed to particular cell populations, and its impact can be separated into a chromatin-accessibility component and an expression component. This is the paper's most distinctive application and the one that bulk models structurally cannot perform.

## 4. Limitations

- Depends on a **pretrained bulk model**, so it inherits Borzoi's biases, its 32 bp resolution and its blind spots, including weak tissue-specific splicing.
- Depends on an **externally computed cell embedding**; a poor or batch-confounded embedding propagates into the conditioning.
- Single-cell data are extremely **sparse**, so per-cell evaluation is noisy and much of the assessment necessarily uses neighbourhood aggregates.
- Demonstrated mainly on **hematopoiesis**; generalisation to other tissues and to disease states is not established at the same depth.
- In silico motif deletion reports model behaviour, so causal claims about regulators need perturbation validation.
- Predicts coverage and insertions, not the downstream phenotype; a predicted per-cell change is not a demonstrated cellular consequence.

## 5. Exam-style questions

**Q1.** What makes scooby's predictions cell-specific?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The sequence trunk is shared and would by itself give one prediction per sequence, so cell specificity comes from the decoder, which is conditioned on the cell's position in a precomputed single-cell embedding. Feeding the same DNA sequence together with different cell coordinates therefore yields different predicted coverage and insertion profiles, one per cell. Conditioning on a continuous embedding rather than on a discrete cell-type label is deliberate, because it allows the model to be queried for cells anywhere in the embedding, including intermediate differentiation states and cells whose type was not explicitly annotated.

**Grading keywords:** cell-state-conditioned decoder on top of a shared trunk (0.75); same sequence plus different cell coordinates gives different profiles (0.5); continuous embedding rather than discrete labels, covering intermediates (0.25).

</details>

**Q2.** Which pretrained model does scooby build on, and what does it predict?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It builds on Borzoi, a bulk sequence-to-profile model that takes five hundred and twenty-four thousand base pairs of DNA and predicts RNA-seq coverage and other genomic assays in thirty-two base pair bins. scooby reuses Borzoi's stem to obtain sequence embeddings at that same thirty-two base pair resolution and predicts, for each individual cell, single-cell RNA-seq coverage along the sequence together with single-cell ATAC-seq insertion profiles, so it is a multimodal single-cell counterpart of a bulk multiomic coverage model.

**Grading keywords:** Borzoi, 524 kb input and 32 bp resolution (0.75); outputs scRNA coverage and scATAC insertions per cell (0.75).

</details>

**Q3.** What is LoRA and why is it used here?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Low-rank adaptation freezes a pretrained network's weights and introduces small trainable low-rank matrices whose product is added to selected weight matrices, so that only a tiny fraction of the parameters is updated while the effective change to the representation can still be substantial. It is used here because fully fine-tuning a model of Borzoi's size on a single-cell dataset would both overfit, given how sparse single-cell coverage is, and be computationally expensive, whereas low-rank adaptation lets the sequence representation be retuned for the new assay and the single-cell setting while retaining the pretrained behaviour that the sparse data could not relearn.

**Grading keywords:** frozen weights plus small low-rank trainable updates (0.75); avoids overfitting on sparse single-cell data and is cheap (0.75).

</details>

**Q4.** Why is comparing scooby's prediction against the average of a cell's 100 nearest neighbours an important control?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A single cell's measured profile is extremely sparse and noisy, so almost any smoothing procedure will agree with it better than the raw data agree with themselves, and a model could appear to succeed merely by predicting something close to the local average of similar cells, which requires no sequence understanding at all. Comparing against the average of the hundred nearest neighbours in the embedding sets exactly that bar: it asks whether scooby's sequence-based prediction is closer to the cell's measurement than a prediction obtained by copying from its neighbours. Passing that comparison is what distinguishes genuine sequence-to-profile modelling at single-cell resolution from sophisticated neighbourhood smoothing.

**Grading keywords:** sparse data make any smoothing look good (0.75); neighbour average is the smoothing baseline requiring no sequence (0.5); passing it demonstrates sequence contribution (0.25).

</details>

**Q5.** Explain how scooby decomposes a bulk eQTL effect, and why a bulk model cannot do this.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** For a variant with a known bulk effect, scooby predicts the profiles of the reference and alternative sequences separately for every cell in the dataset, so the variant's predicted effect becomes a distribution across cells rather than a single number, and cells can be grouped by type or state to see which populations carry the effect; because the model predicts both expression coverage and accessibility insertions, the effect can additionally be separated into a chromatin component and a transcriptional component. A bulk model structurally cannot do this because it has only one output per track, which represents an average over the tissue, so it has no mechanism for assigning different effects to different cells and a variant acting in opposite directions in two lineages can appear to have no effect at all.

**Grading keywords:** per-cell ref versus alt prediction gives a distribution of effects, groupable by population (0.75); separation into accessibility and expression components (0.5); bulk has one averaged output, opposing effects cancel (0.5).

</details>

**Q6.** scooby conditions on an externally computed cell embedding. Describe the risk and how you would test for it.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The embedding defines what the model means by a cell state, so any distortion in it propagates directly into the conditioning: if the embedding is confounded by batch, scooby may learn to predict batch-associated profile differences as if they were biological, and if the embedding was built from a restricted gene set or over-corrected during integration, genuinely distinct states may be collapsed so that the model cannot distinguish them. I would test this by recomputing the embedding with different pipelines and parameters, for instance with and without batch correction and with different numbers of highly variable genes, and checking whether the predicted cell-specific profiles and the eQTL decomposition are stable; I would also check whether predicted differences between cells align better with batch labels than with cell-type labels, and whether holding out an entire batch or donor degrades predictions more than holding out random cells.

**Grading keywords:** embedding defines the conditioning, batch confounding or over-correction propagates (0.75); stability across embedding pipelines (0.5); alignment with batch versus biology, held-out batch or donor test (0.5).

</details>

**Q7.** AlphaGenome lists the absence of native single-cell conditioning as a limitation and names scooby. Explain what "native" would mean and what scooby's approach gives up by not being native.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Native single-cell conditioning would mean that the model is trained from the outset with a cell-state input, so that the shared trunk itself learns representations which interact with cell state, and the training objective is defined on single-cell measurements across many tissues. scooby instead adapts a model whose trunk was trained to predict bulk averages, so the representation it starts from encodes the average regulatory logic, and adaptation is restricted to low-rank updates plus a conditioned decoder. What this gives up is the possibility that cell state influences early, low-level feature extraction rather than only the read-out, and it means the model inherits whatever the bulk pretraining smoothed away, including cell-type-specific effects that were averaged out of the training targets. In exchange it gains an enormous amount of statistical strength from the bulk data, which is almost certainly the right trade given how sparse single-cell coverage is.

**Grading keywords:** native means cell state in training from the start, shaping the trunk (0.75); scooby's trunk encodes averages, adaptation only low-rank plus decoder (0.5); the trade buys statistical strength from bulk data (0.5).

</details>

**Q8.** You find that scooby predicts a strong effect of a variant in one rare cell population. What checks would you run before believing it?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** First I would check how that population is represented: how many cells it contains, how well-separated it is in the embedding, and whether its predicted profiles are supported by enough measured coverage to have constrained the model during training, since a rare population may be modelled largely by extrapolation from its neighbours. Second I would check robustness: whether the effect persists when the embedding is recomputed, across different random seeds and model replicates, and when the variant is scored with shifted sequence windows, since sequence models are known to be sensitive to window placement. Third I would check mechanism and consistency: whether the predicted effect coincides with a recognisable motif for a factor expressed in that population, whether the accessibility and expression components agree in direction, and whether the population-level effect is consistent with the known bulk eQTL effect size once population frequency is taken into account. Finally I would seek external evidence, such as allele-specific expression or accessibility in that population from single-cell data in heterozygous donors, which is the natural validation because the two alleles share the same cell.

**Grading keywords:** population size, separation and measured support, extrapolation risk (0.75); robustness to embedding, seeds and window shifts (0.5); motif and factor expression, accessibility–expression consistency, reconciliation with bulk effect (0.5); allele-specific single-cell validation (0.25).

</details>

**Q9.** Compare scooby, Borzoi and AlphaGenome as tools for answering "does this non-coding variant matter, and to which cells?", and say which you would use and why.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Borzoi answers the first half of the question for bulk tissues, predicting RNA-seq coverage over five hundred and twenty-four kilobases at thirty-two base pair resolution for many tissue tracks, which supports expression, polyadenylation and splicing-related scores but only at the granularity of whichever tissue tracks exist. AlphaGenome broadens the modalities and the context, reading a megabase and predicting eleven modalities down to single-base resolution with strong variant-effect performance, so it is the best single tool for asking which molecular process a variant perturbs, but its outputs are still fixed tracks representing bulk cell types, which is why its own authors list the absence of single-cell conditioning as a limitation. scooby is the only one of the three that answers the second half of the question directly, because its decoder is conditioned on a cell's position in an embedding and so returns a distribution of effects across individual cells, including a split between accessibility and expression. In practice I would screen with AlphaGenome to establish whether and how the variant acts, then use scooby on a single-cell dataset of the relevant tissue to attribute the effect to populations, treating scooby's per-cell numbers as hypotheses to be checked by allele-specific single-cell data because of its dependence on the pretrained trunk and the external embedding.

**Grading keywords:** correct characterisation of each model's inputs, outputs and granularity (0.75); only scooby resolves per-cell attribution with modality split (0.5); sensible combined workflow with stated caveats (0.75).

</details>

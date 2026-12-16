# Nicheformer: A Foundation Model for Single-Cell and Spatial Omics

**Paper:** Schaar, A. C., Tejada-Lapuerta, A., Palla, G., Gutgesell, R., Halle, L., Minaeva, M., Vornholz, L., Dony, L., Drummer, F., Bahrami, M., Theis, F. J. *et al.* "Nicheformer: a foundation model for single-cell and spatial omics." *Nature Methods* (published 30 October 2025). [doi:10.1038/s41592-025-02814-z](https://doi.org/10.1038/s41592-025-02814-z) · preprint [bioRxiv 2024.04.15.589472](https://doi.org/10.1101/2024.04.15.589472) · Helmholtz Munich / TUM
**Lecture link:** L11 (spatial) — the foundation-model answer to spatial transcriptomics' small-data problem. Compare [scGPT](papers/scgpt.md) and [Geneformer](papers/geneformer.md) (dissociated only), [SpatialGlue](papers/spatialglue.md), [cell2location](papers/cell2location.md) (deconvolution instead of representation), [the zero-shot scFM critique](papers/scfm-zeroshot.md) — which applies here too.
**Keywords:** Nicheformer, SpatialCorpus-110M, spatial transcriptomics, dissociated single-cell, gene-rank tokenizer, metadata tokens, modality token, organism token, assay token, masked token prediction, niche label, region label, neighborhood cell density, neighborhood composition, linear probing, label transfer, orthologous genes, MERFISH, cross-species

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Input** | (cite index="76-1">Each cell's gene expression profile and metadata are fed into a gene-rank tokenizer to obtain a tokenized representation for each cell.</cite> The metadata are (cite index="83-1">modality, organism and assay tokens</cite>. (cite index="81-1">Genes are harmonized and mapped to orthologous gene names, as well as human and mouse-specific genes, to create the input for pretraining.</cite> |
> | **Pretraining output** | (cite index="77-1">The tokenized cells serve as input for the Nicheformer transformer block to predict masked tokens.</cite> |
> | **Usable output** | A **cell embedding**, then a task head. (cite index="83-1">Nicheformer learns cell representations that capture spatial context, and excels in linear-probing and fine-tuning scenarios for a newly designed set of downstream tasks, in particular spatial composition prediction and spatial label prediction.</cite> |
> | **Tasks** | (cite index="75-1">Spatial cell-type, niche and region label prediction, neighborhood cell density and neighborhood composition prediction.</cite> |
> | **NOT an input** | **Spatial coordinates.** A cell's neighbours are not fed to the model; spatial properties are *predicted from expression* after pretraining on a corpus that contains spatial data. This is the key subtlety. |

> **TL;DR.** Spatial transcriptomics has a data problem: image-based assays measure a few hundred genes in a few tissues, so models trained on one slide generalise badly. Nicheformer's move is to **pretrain jointly on dissociated and spatial data** — (cite index="83-1">over 57 million dissociated and 53 million spatially resolved cells across 73 tissues</cite> — with **tokens naming the modality, organism and assay**, so the model can relate a dissociated cell to a spatial one. The payoff is **label transfer in both directions**: spatial niche and region labels can be predicted for cells that were never measured in a tissue context. (cite index="57-1">"With Nicheformer we can now transfer spatial information onto dissociated single-cell data at scale."</cite>

> **🧭 EXAM USE.** Four things. (1) **The metadata tokens** — the entire trick for joining modalities, and a clean example of putting a covariate in the input rather than removing it. (2) **Spatial coordinates are not an input**, which is counter-intuitive and the most likely thing to get wrong. (3) **The new task suite** (niche, region, density, composition) and why defining tasks is itself a contribution. (4) **Linear probing versus zero-shot** — the honest framing, and where the [scFM critique](papers/scfm-zeroshot.md) bites.

---

## 0. The paper section by section

| Section | What it does | Where |
|---|---|---|
| **Intro** | (cite index="51-1">Nicheformer is pretrained on large-scale single-cell and spatial transcriptomics data to enable predictions for spatially dependent tasks that are constrained by limited training data</cite> | §1 |
| **Corpus** | SpatialCorpus-110M: harmonisation, ontology terms, orthologue mapping | §2 |
| **Model** | Gene-rank tokenizer + metadata tokens; masked-token pretraining | §3 |
| **Tasks** | Niche, region, cell type, density, composition — a new benchmark suite | §4 |
| **Results** | Label transfer onto unseen data; linear probing and fine-tuning | §5 |
| **Discussion** | Modality gap, uncertainty | §6 |

**How the Results work as an argument.** The corpus is presented first because it *is* the contribution that enables everything else — (cite index="51-1">pretrained across both modalities jointly to capture cross-tissue, cross-technology and cross-disease variations.</cite> Then the tasks, which had to be invented: there was no standard benchmark for "does a representation know about spatial context", so the paper defines one. Then transfer, which is the claim. **The task definition is doing as much work as the model**, and a fair reading is that Nicheformer is as much a benchmark paper as a modelling paper.

---

## 1. The problem: why spatial data need a foundation model more than dissociated data do

| | Dissociated scRNA-seq | Image-based spatial |
|---|---|---|
| **Genes measured** | Whole transcriptome (~20,000) | A targeted panel (hundreds) |
| **Cells available** | Hundreds of millions, public | Far fewer, few tissues |
| **What you get** | Expression | Expression **and position** |

🧮 **Why this asymmetry forces the design.** The thing you want — spatial context — is only measured by the assay that has the least data and the narrowest gene panel. Training on spatial data alone means training on a small, panel-restricted, tissue-restricted corpus, which is exactly the regime where deep models fail. Meanwhile the enormous dissociated corpus has no spatial information at all, by construction: the tissue was dissociated, so position is destroyed.

**The bet Nicheformer makes** is that the relationship between a cell's expression and its spatial context is *learnable* and *transferable*: if a model sees enough paired examples (spatial cells, where expression and niche are both known), it can learn a mapping from expression to niche, and then apply it to dissociated cells where only expression is available. The dissociated data contribute not spatial information but **representational breadth** — full transcriptomes across many tissues — that regularises the representation the spatial mapping is built on.

⚖️ **Why this might not work, and what the paper must therefore show.** Dissociation changes expression: stress response, loss of cell–cell contact signalling, selective loss of fragile cell types. So the dissociated and spatial distributions differ for technical as well as biological reasons, and a joint model could simply learn to separate the two modalities and share nothing. **The metadata tokens are the mechanism intended to prevent this** (§3), and the transfer results are the evidence that it did not happen.

---

## 2. SpatialCorpus-110M

(cite index="83-1">Over 57 million dissociated and 53 million spatially resolved cells across 73 tissues</cite>, human and mouse. (cite index="80-1">For all datasets, metadata such as assay, sex, organism and tissue were curated based on the original publications using official ontology term identifiers.</cite> (cite index="81-1">The corpus is harmonized and mapped to orthologous gene names, as well as human and mouse-specific genes.</cite>

🧮 **Two curation decisions that matter more than they sound.**

**(i) Ontology term identifiers rather than free text.** "Lung", "lung tissue" and "pulmonary" are the same tissue and three different strings. Mapping to ontology identifiers makes the metadata a usable categorical variable rather than noise, which is a prerequisite for the metadata tokens to mean anything. This is unglamorous work and it is why the corpus is the contribution.

**(ii) Orthologue mapping with species-specific genes retained.** To train one model on human and mouse, genes must be put in a common vocabulary — hence orthologue mapping. But collapsing everything to orthologues would discard genes with no counterpart, which include many immune and lineage-specific genes that matter. Keeping species-specific genes alongside the orthologous vocabulary preserves those, at the cost of a larger, partly non-shared vocabulary. **The balance between a shared vocabulary and species-specific detail is the same problem [TranscriptFormer](papers/transcriptformer.md) faces at larger evolutionary distance**, and the two papers resolve it differently.

---

## 3. The tokenizer and the metadata tokens

(cite index="76-1">Each cell's gene expression profile and metadata are fed into a gene-rank tokenizer.</cite> (cite index="78-1">Nicheformer generalizes prior tokenization strategies by encoding sample covariates across technology modalities, enabling a unified framework for multimodal learning.</cite>

**Gene-rank tokenization** is Geneformer's scheme: order a cell's genes by expression rank and feed the ranked gene identities as a token sequence.

🧮 **Why rank rather than value, and why that matters doubly here.** Ranking discards absolute magnitude and keeps only ordering, which makes the representation invariant to sequencing depth and to any monotone normalisation — a cell sequenced twice as deeply has the same ranking. That is useful in general, and it is *essential* for Nicheformer, because dissociated and image-based assays have wildly different count scales and detection efficiencies; a value-based encoding would separate the modalities by magnitude alone before any biology was considered. **The cost is real**: a gene expressed at twice the level of another is only "one rank above", so quantitative differences are compressed, and for a targeted panel of a few hundred genes the ranking is over a much shorter list than for a whole transcriptome, so the same rank position means different things in the two modalities.

🧮 **The metadata tokens — the paper's actual mechanism, and the exam-grade point.** (cite index="83-1">By incorporating contextual information through modality, organism and assay tokens, Nicheformer is able to learn a joint representation of single-cell and spatial genomics.</cite>

Note what this does and compare it with the usual approach. The standard treatment of a technical covariate is to **remove** it — regress it out, adversarially suppress it, or supply it to a decoder so the latent space is invariant to it, which is what [scVI](papers/scvi.md) and [MrVI](papers/mrvi.md) do with batch. Nicheformer instead **declares it as an input token**, so the model knows which assay produced each cell and can learn assay-specific reading of the same gene ranking. The reasoning: the modality difference is not noise to be removed but a known, structured property of the measurement, and a model told explicitly "this cell came from MERFISH" can calibrate its interpretation rather than having to infer or ignore it. **This is the same architectural philosophy as [AlphaGenome 2](papers/alphagenome2.md)'s condition-as-input and the opposite of batch-correction** — and the generalisation benefit is the same: a new assay is a new token value, not a new model.

⚠️ **Spatial coordinates are not tokens.** The model never receives a cell's neighbours or position. Spatial properties — niche label, neighbourhood density, neighbourhood composition — are **prediction targets**, learned from the spatial portion of the corpus where they are known, and then predictable from expression alone. This is why transfer onto dissociated cells is possible at all: if position were an input, dissociated cells could not be processed. **Getting this backwards is the commonest error about this paper.**

---

## 4. The task suite

(cite index="75-1">Spatial cell-type, niche and region label prediction, neighborhood cell density and neighborhood composition prediction</cite>, with (cite index="79-1">niche labels for brain, liver and lung, and cell density for lung and colon.</cite>

| Task | What is predicted from expression alone |
|---|---|
| **Spatial cell type** | The cell-type label as defined in a spatial dataset |
| **Niche label** | Which multicellular niche the cell sits in |
| **Region label** | Which anatomical region |
| **Neighbourhood density** | How crowded the cell's surroundings are |
| **Neighbourhood composition** | Which cell types surround it |

🧮 **Why density and composition are the interesting tasks, and the ones to discuss.** Cell type and region are, in a sense, properties *of the cell* and might be readable from expression without any spatial understanding — a neuron is a neuron wherever it sits. Density and composition are properties of the cell's **surroundings**, so predicting them from the cell's own expression requires that the cell's state actually reflects its environment, through contact signalling, paracrine gradients, mechanical cues or hypoxia. **The tasks are therefore a test of a biological hypothesis as much as of a model**: if neighbourhood composition were not encoded in a cell's transcriptome, no model could predict it, and success is evidence that it is. That reframing is worth stating in an answer, because it explains why a task suite counts as a scientific contribution.

---

## 5. Results, and the honest caveat

(cite index="83-1">It excels in linear-probing and fine-tuning scenarios for a newly designed set of downstream tasks, in particular spatial composition prediction and spatial label prediction.</cite> (cite index="81-1">Cell-type labels defined in a MERFISH mouse brain dataset were transferred onto dissociated cells.</cite> (cite index="78-1">By evaluating the model in different spatially informed downstream tasks and assessing the model's prediction uncertainty, the authors demonstrate that Nicheformer captures complex relationships between gene expression and spatial context.</cite>

⚖️ **"Linear probing and fine-tuning", not zero-shot — and why that distinction decides how much this proves.** The preprint describes (cite index="79-1">zero-shot-like as well as fine-tuning scenarios</cite>, and the published abstract settles on linear probing and fine-tuning. The difference matters because [the zero-shot evaluation of single-cell foundation models](papers/scfm-zeroshot.md) found that **frozen** embeddings from scGPT and Geneformer were often beaten by selecting 2,000 highly variable genes — that is, the pretraining contributed little once a task head was allowed to do the work. A linear probe is a weak head, so strong linear-probing performance is meaningful evidence about the representation, and reporting it is the right choice. But two baselines must accompany it to make the comparison conclusive, and they are what to ask for: **highly variable genes with the same linear probe**, and **the same architecture randomly initialised and fine-tuned identically**. Without the second, the contribution of pretraining as opposed to architecture is unestablished; without the first, the contribution of the representation as opposed to the expression data is unestablished.

🧮 **Why the uncertainty assessment is a real strength.** Predicting a niche label for a dissociated cell is an extrapolation: that cell's tissue context was destroyed and is being inferred. A confident wrong niche label propagated into a downstream analysis is worse than an abstention, which is the same argument as on [RNA velocity](papers/rna-velocity.md) and [cell2location](papers/cell2location.md)'s 5% quantile. Reporting prediction uncertainty is therefore not decoration here but a requirement of the use case.

---

## 6. Limitations

- **The dissociation shift is not eliminated** — dissociated and spatial expression differ technically (stress response, loss of contact signalling, loss of fragile cell types) as well as biologically, and the metadata tokens let the model *account for* the difference rather than remove it (§1).
- **Panel restriction**: image-based assays measure a few hundred genes, so the spatial half of the corpus provides a narrow and assay-specific gene view, and rank positions are not comparable between a panel and a whole transcriptome (§3).
- **Rank tokenization discards magnitude** (§3).
- **Not zero-shot**: the published claims rest on linear probing and fine-tuning (§5), and the decisive baselines — HVG-with-same-probe and randomly-initialised-same-architecture — are what any reader should check.
- **Two species, two modality families**: human and mouse, dissociated plus image-based; sequencing-based spatial platforms such as Visium are a different regime, which is where [scGPT-spatial](papers/scgpt.md) sits with its (cite index="60-1">SpatialHuman30M corpus from Visium, Visium HD, Xenium and MERFISH, using a mixture-of-experts decoder to route samples through protocol-specific experts</cite>.
- **Niche and region labels are human-defined**, so the targets inherit whatever annotation scheme each source study used, and ontology harmonisation cannot fix disagreement about what a niche *is*.
- **Neighbourhood prediction has a ceiling** set by how much environment is genuinely encoded in a cell's transcriptome, which is unknown and tissue-dependent (§4).

---

## 7. Exam-style questions

**Q1.** State Nicheformer's input and output precisely, and say what is *not* an input.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The input is a tokenized representation of each cell produced by a gene-rank tokenizer applied to that cell's gene expression profile together with its metadata, the metadata being tokens for modality, organism and assay; genes across the corpus are harmonized and mapped to orthologous names, with human- and mouse-specific genes also retained, in order to create a common input vocabulary. During pretraining the tokenized cells are passed to the transformer block, which predicts masked tokens in a self-supervised objective. The usable output is a cell embedding, to which a task head is then attached, and the authors report that the model excels in linear-probing and fine-tuning scenarios on their new downstream tasks, in particular spatial composition prediction and spatial label prediction. The downstream tasks are spatial cell-type, niche and region label prediction together with neighbourhood cell density and neighbourhood composition prediction. What is emphatically not an input is spatial information itself: a cell's coordinates and its neighbours are never supplied to the model, and spatial properties are instead prediction targets learned from the spatially resolved portion of the corpus, where they are known, and subsequently predicted from expression alone. That design is precisely what makes transfer onto dissociated cells possible, since dissociated cells have no position to supply.

**Grading keywords:** gene-rank tokenizer over expression plus metadata tokens for modality, organism and assay (0.75); orthologue mapping with species-specific genes retained (0.25); masked-token pretraining, then a cell embedding with a task head, evaluated by linear probing and fine-tuning (0.5); names the five downstream tasks (0.25); spatial coordinates are not an input but a target, which is what enables transfer to dissociated cells (0.75).

</details>

**Q2.** Why does spatial transcriptomics need a foundation model more than dissociated data do?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because of an asymmetry between what the two kinds of assay measure and how much of each exists. Dissociated single-cell RNA sequencing measures the whole transcriptome, roughly twenty thousand genes, and hundreds of millions of cells are publicly available, but position is destroyed by dissociation so there is no spatial information at all. Image-based spatial assays measure both expression and position, which is what one wants, but they measure only a targeted panel of a few hundred genes and far fewer cells across far fewer tissues. The quantity of interest is therefore measured only by the assay with the least data and the narrowest gene coverage, which is exactly the regime in which deep models overfit and fail to generalise beyond the slide they were trained on. Nicheformer's bet is that the relationship between a cell's expression and its spatial context is learnable and transferable, so that a model seeing enough paired examples from spatial data can learn a mapping from expression to niche and then apply it where only expression is available. On this account the dissociated corpus contributes not spatial information, which it cannot, but representational breadth in the form of whole transcriptomes across many tissues, which regularises the representation on which the spatial mapping is built. The risk the design must overcome is that dissociation itself changes expression, through stress responses, loss of cell–cell contact signalling and selective loss of fragile cell types, so the two distributions differ technically as well as biologically and a joint model could simply learn to separate the modalities and share nothing between them.

**Grading keywords:** whole transcriptome and vast cell numbers but no position, versus position plus a narrow panel and few cells and tissues (0.75); the quantity of interest is measured only by the data-poor assay, the overfitting regime (0.5); the bet that the expression-to-context mapping is transferable, with dissociated data supplying breadth rather than spatial information (0.75); the risk that dissociation shifts expression so the model separates modalities instead of sharing (0.5).

</details>

**Q3.** Why rank-based tokenization, and what does it cost here specifically?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Gene-rank tokenization, inherited from Geneformer, orders a cell's genes by expression rank and feeds the ranked gene identities as a token sequence, discarding absolute magnitude and retaining only ordering. In general this makes the representation invariant to sequencing depth and to any monotone normalisation, since a cell sequenced twice as deeply yields the same ranking. For Nicheformer it is not merely convenient but essential, because dissociated and image-based assays have very different count scales and detection efficiencies, so a value-based encoding would separate the two modalities by magnitude alone before any biology entered, which would defeat the entire purpose of joint pretraining. The costs are specific and should be named. Quantitative information is compressed, since a gene expressed at twice the level of another registers only as one rank higher, so dose-like differences in expression are largely invisible. And the rank vocabulary is not comparable between modalities: a targeted panel of a few hundred genes produces a ranking over a much shorter list than a whole transcriptome, so the same rank position means different things in the two cases, and a gene that is tenth of three hundred panel genes is not equivalent to a gene tenth of twenty thousand. This is part of why the metadata tokens are necessary rather than optional, since the model needs to know which assay produced a ranking in order to interpret it correctly.

**Grading keywords:** rank ordering from Geneformer discards magnitude, giving depth and normalisation invariance (0.5); essential here because count scales differ between modalities and values alone would separate them (0.75); costs, compression of quantitative differences (0.5); rank positions not comparable between a panel and a whole transcriptome, which is why metadata tokens are needed (0.75).

</details>

**Q4.** Explain the metadata tokens and contrast them with batch correction.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Nicheformer supplies each cell with tokens naming its modality, organism and assay alongside its gene-rank tokens, and the authors state that by incorporating contextual information through these tokens the model is able to learn a joint representation of single-cell and spatial genomics; they describe this as generalising prior tokenization strategies by encoding sample covariates across technology modalities. The contrast with the standard treatment of technical covariates is instructive. The usual approach is to remove the covariate, whether by regressing it out, suppressing it adversarially, or supplying it to a decoder so that the latent space becomes invariant to it, which is what scVI does with batch and what MrVI does with its nuisance covariate entering downstream of both latent spaces. Nicheformer instead declares the covariate as an input, so that the model knows which assay produced each cell and can learn an assay-specific reading of the same gene ranking. The reasoning is that the modality difference is not unstructured noise but a known and systematic property of the measurement, and a model explicitly told that a cell came from MERFISH can calibrate its interpretation rather than having to infer the modality or pretend it does not exist. The generalisation consequence is the same as for other condition-as-input designs such as AlphaGenome 2: because the covariate is an input rather than a parameter, a new assay corresponds to a new token value rather than to a retrained model, at least in principle. The trade-off is that the representation is no longer invariant to assay, so embeddings from different assays are not guaranteed to be directly comparable without conditioning, which is exactly what batch correction was designed to guarantee.

**Grading keywords:** modality, organism and assay tokens alongside gene tokens, enabling a joint representation (0.5); contrast with removal approaches, regressing out, adversarial suppression, or decoder-side batch as in scVI and MrVI (0.75); the rationale that modality is structured and known, so conditioning beats removal (0.75); generalisation to a new assay as a new token value, as in AlphaGenome 2 (0.5); the trade-off that the representation is no longer assay-invariant (0.25).

</details>

**Q5.** Why are neighbourhood density and composition the scientifically interesting tasks?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because they test a biological hypothesis rather than merely a model's capacity. Cell type and anatomical region are in a meaningful sense properties of the cell itself and could in principle be read off its expression profile with no spatial understanding whatever, since a neuron expresses neuronal genes wherever it happens to sit, so success on those tasks is compatible with the model having learned nothing about spatial context. Neighbourhood cell density and neighbourhood composition are properties of the cell's surroundings rather than of the cell, so predicting them from that cell's own transcriptome requires that the cell's state genuinely reflects its environment, which would have to occur through contact-dependent signalling, paracrine gradients, mechanical cues or local conditions such as hypoxia. If neighbourhood composition were not encoded in a cell's transcriptome at all, then no model however large could predict it, and therefore success is evidence that such encoding exists and failure would be informative about its absence. This is also why defining the task suite counts as a scientific contribution and not merely as benchmarking infrastructure: before this work there was no standard way to ask whether a learned representation knows anything about spatial context, and the tasks make that question answerable. A corollary worth stating is that these tasks have a ceiling set by how much environmental information is actually present in a cell's expression, which is unknown and presumably varies by tissue, so a moderate score cannot be attributed to the model alone.

**Grading keywords:** cell type and region are properties of the cell, readable without spatial understanding, so success there proves little (0.75); density and composition are properties of the surroundings, requiring the cell's state to reflect its environment via contact, paracrine, mechanical or hypoxic cues (0.75); therefore the tasks test a biological hypothesis and define the contribution (0.5); the ceiling is set by how much environment is encoded, which is unknown and tissue-dependent (0.25).

</details>

**Q6.** The results rest on linear probing and fine-tuning rather than zero-shot. Why does that matter, and which baselines settle it?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It matters because of what the zero-shot evaluation literature established about single-cell foundation models, namely that frozen embeddings from scGPT and Geneformer were frequently beaten by the simple expedient of selecting two thousand highly variable genes, which is to say that the pretraining contributed little once a task head was permitted to do the work. The strength of the head therefore determines how much a result says about the representation. A linear probe is a deliberately weak head, so strong linear-probing performance is genuine evidence that the information is present in the representation in linearly accessible form, and reporting it rather than only fine-tuning results is the right methodological choice; fine-tuning results alone would be much weaker evidence, because a sufficiently flexible head can extract the needed information from almost any representation. Two baselines are nonetheless required to make the comparison conclusive, and they are what a reader should look for. The first is highly variable gene selection evaluated with the identical linear probe on the identical tasks and splits, which establishes whether the pretrained representation beats simply using the expression data; without it, one cannot tell whether the representation adds anything over the raw features. The second is the identical architecture randomly initialised and fine-tuned under identical conditions, which establishes how much of the performance comes from pretraining as opposed to from the architecture and the task head; without it, the contribution of the large corpus is unestablished. A further strength worth crediting is that the authors assess prediction uncertainty, which matters because predicting a niche label for a dissociated cell is an extrapolation from destroyed context, and a confidently wrong label propagated downstream is worse than an abstention.

**Grading keywords:** the scFM zero-shot finding that HVG selection beat frozen embeddings, so head strength determines what a result proves (0.75); a linear probe is weak, so linear-probe success is meaningful evidence about the representation (0.5); baseline one, HVG with the same probe, tests the representation against raw features (0.5); baseline two, random initialisation fine-tuned identically, isolates pretraining from architecture (0.75); credits the uncertainty assessment and why it is required for extrapolated niche labels (0.25).

</details>

**Q7.** What curation decisions make SpatialCorpus-110M usable, and why do they matter?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Two decisions carry most of the weight. The first is that metadata such as assay, sex, organism and tissue were curated from the original publications using official ontology term identifiers rather than the free text each study happened to use. This matters because the same tissue is described by many different strings across studies, so without ontology mapping the metadata would be noise rather than a usable categorical variable, and since the metadata are supplied to the model as tokens, their consistency is a precondition for those tokens to mean anything at all. The second is that genes were harmonized and mapped to orthologous names while human- and mouse-specific genes were nevertheless retained. Training a single model across two species requires a common gene vocabulary, which orthologue mapping provides, but collapsing everything to orthologues would discard genes lacking a counterpart, and those include many immune and lineage-specific genes of real biological importance; retaining them alongside the orthologous vocabulary preserves that information at the cost of a larger and partly non-shared vocabulary. The general point is that for a corpus-driven method the curation is the contribution, since the model architecture is a fairly standard masked transformer and could not have been trained usefully on uncurated data; the same tension between a shared vocabulary and species-specific detail recurs at much greater evolutionary distance in TranscriptFormer, which resolves it differently.

**Grading keywords:** ontology term identifiers rather than free text, since the same tissue has many strings and the tokens require consistency (0.75); orthologue mapping with species-specific genes retained, because collapsing would discard immune and lineage-specific genes (0.75); the cost is a larger partly non-shared vocabulary (0.25); the curation is the contribution for a corpus-driven method, with the TranscriptFormer parallel (0.5).

</details>

**Q8.** A collaborator says Nicheformer "predicts where a cell was in the tissue". Is that right?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It is close enough to be worth correcting carefully, because the imprecision hides the mechanism. Nicheformer does not receive spatial coordinates or neighbour identities as input and does not output a position: coordinates appear nowhere in the model. What it does is predict spatially defined properties from expression alone, specifically a niche label, a region label, a neighbourhood cell density and a neighbourhood composition, having learned the mapping from the spatially resolved portion of the pretraining corpus where those properties are known. So it predicts spatial context rather than location, and the distinction matters in three ways. First, it is the reason transfer onto dissociated data is possible at all, since a dissociated cell has no coordinates to supply and the model requires none. Second, the targets are human-defined annotations, so a predicted niche is a prediction of what an annotator would have called that cell's surroundings in a particular study's scheme, which inherits whatever disagreements exist about what a niche is; ontology harmonisation standardises the vocabulary but not the underlying definitions. Third, the achievable accuracy is bounded by how much environmental information is genuinely encoded in a transcriptome, which is unknown and varies by tissue, so a prediction should be treated as a hypothesis about context with its uncertainty attached rather than as a recovered coordinate. The practically correct phrasing is that the model infers, from a cell's expression, what kind of neighbourhood such a cell tends to be found in.

**Grading keywords:** coordinates and neighbours are not inputs and no position is output (0.75); it predicts spatially defined properties, naming them, learned from the spatial corpus (0.5); this is what enables transfer to dissociated cells (0.5); targets are human-defined annotations inheriting definitional disagreement (0.5); accuracy is bounded by how much environment is encoded, so treat predictions as hypotheses with uncertainty (0.25).

</details>

**Q9.** How does Nicheformer relate to scGPT-spatial, and what would a fair comparison require?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Both extend single-cell foundation models to spatial transcriptomics but they cover different assay regimes and solve the heterogeneity problem differently. Nicheformer pretrains jointly from scratch on dissociated and image-based spatial data, over fifty-seven million dissociated and fifty-three million spatially resolved cells across seventy-three tissues in human and mouse, and handles protocol heterogeneity by supplying modality, organism and assay as input tokens so that one model reads each assay's data in an assay-aware way. scGPT-spatial instead continues pretraining an existing scGPT model on a spatial corpus, SpatialHuman30M, comprising thirty million spatially resolved profiles from Visium, Visium HD, Xenium and MERFISH, and handles heterogeneity with a mixture-of-experts decoder that routes samples through protocol-specific experts. The architectural contrast is worth stating: conditioning tokens share all parameters across assays and let the model modulate its reading, whereas a mixture of experts allocates separate parameters per protocol, which is more expressive per protocol but shares less and scales in parameters with the number of protocols. The corpus contrast matters as much, since Nicheformer's spatial half is image-based while scGPT-spatial includes sequencing-based platforms such as Visium, where a spot contains several cells and the deconvolution problem arises, so they are not solving quite the same task. A fair comparison would therefore fix the evaluation tasks and splits, evaluate both on assays represented in both corpora, use an identical probe, preferably linear, and report highly variable gene selection and a randomly initialised architecture as baselines; it would also have to decide whether continued pretraining from a dissociated model and pretraining from scratch are compared at matched compute, since otherwise the comparison confounds initialisation with training budget.

**Grading keywords:** Nicheformer pretrains jointly from scratch with conditioning tokens; scGPT-spatial continues pretraining with a protocol-specific mixture-of-experts decoder (0.75); corpus figures for each (0.5); the architectural contrast, shared parameters with modulation versus separate parameters per protocol, and its scaling implication (0.75); image-based versus sequencing-based platforms are different tasks, Visium involving spot mixtures (0.5); a fair comparison fixes tasks, splits and probe, adds HVG and random-initialisation baselines, and matches compute (0.5).

</details>

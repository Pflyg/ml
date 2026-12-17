# DeepSpot-M: Querying Genes Through Foundation-Model Embeddings

**Paper:** "DeepSpot-M: a multimodal foundation model for transcriptome-wide virtual spatial transcriptomics from histology." medRxiv [10.64898/2026.06.19.26356060](https://doi.org/10.64898/2026.06.19.26356060) (June 2026). **A 2026 preprint — verify author list before quoting.**
**Lecture link:** L11/L13 — the model that makes [the gene-embedding hub](papers/gene-embedding-hub.md) operational, and the 2026 answer to transcriptome-wide prediction from H&E. Read with [pathology foundation models](papers/pathology-foundation-models.md), [PAST](papers/past.md) and [SQUALL](papers/squall.md), [H&Enium](papers/henium.md), [Nicheformer](papers/nicheformer.md), [TranscriptFormer](papers/transcriptformer.md).
**Keywords:** DeepSpot-M, virtual spatial transcriptomics, transcriptome-wide prediction, gene query, gene embeddings, multimodal foundation models, DNA RNA protein single-cell text embeddings, LoRA adaptation, pathology foundation model, 224×224 tile, spatial patch embeddings, open gene vocabulary, zero-shot genes

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Image input** | (cite index="163-1">A 224×224 H&E tile is tokenised into spatial patch embeddings by a LoRA-adapted pathology foundation model.</cite> |
> | **Gene input** | (cite index="163-1">It queries genes through biological embeddings derived from foundation models</cite> — (cite index="163-1">representing genes with embeddings from foundation models spanning DNA, RNA, proteins, single cells and biomedical text.</cite> |
> | **Output** | (cite index="163-1">Transcriptome-wide spatial gene expression from histology.</cite> |
> | **The key structural idea** | The gene is an **input**, not an output index — so the output vocabulary is open rather than fixed |
> | **Adaptation** | **LoRA** on the pathology backbone — low-rank adaptation rather than full fine-tuning |

> **TL;DR.** Every previous histology-to-expression model has a **fixed output layer**: one unit per gene in its training panel, so it predicts exactly those genes and no others. DeepSpot-M inverts this. The gene becomes a **query**, represented by an embedding drawn from foundation models across DNA, RNA, protein, single-cell and biomedical-text modalities, and the model answers "how much of *this* gene is here?" for any gene you can embed. That is what makes **transcriptome-wide** prediction possible from panels that only ever measured a few hundred genes — and it is the clearest instance on the site of the design principle that **conditioning-as-input beats indexing-in-output**.

> **🧭 HOW TO USE THIS.** Four things. (1) **Gene-as-query versus gene-as-output-index** — the central idea, and the same principle as [AlphaGenome 2](papers/alphagenome2.md). (2) **Why multiple modalities of gene embedding**, and what each contributes. (3) **Why LoRA** on the pathology backbone. (4) **What "transcriptome-wide" can and cannot mean** when the training data are a panel.

---

## 0. The method in full

🧮 **The complete forward pass, end to end.** Every design decision below follows from one goal: make the *gene* a thing you can ask about rather than a slot in a fixed output vector.

| Step | What happens | Shapes / specifics |
|---|---|---|
| **1. Tile** | A whole-slide image is tiled on a **224-pixel grid at ~20×**, background dropped | 224 × 224 × 3 per tile |
| **2. Tokenise** | The tile is encoded into **patch tokens** by **Midnight**, a pathology foundation model, **LoRA-adapted** (low-rank adapters trained on a frozen backbone) | A set of patch embeddings per tile |
| **3. Gene embeddings** | Each gene is represented by a **frozen embedding from a biological foundation model**, selectable at load time from five sources | **Evo 2** (DNA), **Orthrus** (RNA), **ProtT5** (protein), **scGPT** (single-cell), **Apertus** (text) |
| **4. Gene router hypernetwork** | A **hypernetwork** maps each gene embedding to a **gene-specific output projection** — the network *generates the weights* for that gene rather than storing them | One projection per queried gene, produced on demand |
| **5. Cross-attention decode** | Each gene, as a **query**, attends **independently** to the tile's patch tokens via multi-head cross-attention | Gene query × patch tokens → gene-specific pooled feature |
| **6. Predict** | Projection applied; output is expression for the queried genes | `(1, n_genes)`; panel ≈ **19 k** genes listed in `tokens.csv`; `predict_genes` computes **only requested genes** |
| **7. Slide level** | Per-tile predictions assembled into an **AnnData (.h5ad)** | Values are predicted **log1p-CPM** |

🧮 **Why the hypernetwork is the load-bearing part, and this is the thing to understand.** A conventional model's final layer is a weight matrix with **one row per output gene**, learned during training. That matrix is why the gene set is fixed: a gene absent from training has no row, and no row can be invented at test time. The hypernetwork replaces *storing* the rows with *generating* them: given a gene's embedding, it **computes** that gene's output projection. So a never-seen gene is handled exactly like a seen one, provided it has an embedding — **which converts the unseen-gene problem into the question of whether gene embeddings are informative**, and that is a question with an answer (§2) rather than a structural impossibility.

⚖️ **The cost that follows immediately.** Every queried gene requires its own cross-attention pass, so **cost scales with the number of genes requested**, which is why `predict_genes` exists. A conventional model emits all genes in one matrix multiply; this one trades that efficiency for an open vocabulary. For a whole-slide atlas over ~19 k genes that is a substantial difference, and it explains why the released atlas exists as a precomputed resource rather than something a user regenerates.

🧮 **Independence of gene queries, which is a real modelling assumption.** Each gene attends to the patch tokens **independently**, so the model does not represent the joint distribution over genes — there is no mechanism forcing two co-regulated genes to be predicted consistently. The prediction is a product of per-gene marginals in effect, not a coherent transcriptome. **For most uses this is harmless, and for any claim about co-expression or programme structure it is not**, since apparent co-expression in the output may be an artefact of two genes attending to the same morphological feature rather than of any modelled relationship.

🧮 **The released artefacts, which indicate what the method is actually for.** A **TCGA virtual spatial transcriptomics atlas** of **28,664 slides**, **32 cancer types**, **295.3 million spots**, **10,865 patients**; and virtual single-cell Xenium profiles for **59 HEST-1K samples**. **The published atlas used cancer-specific fine-tuned models**, while the base model used zero-shot produces visibly softer maps — a distinction that matters when reading any figure, because the headline atlas and the out-of-the-box model are not the same system.

⚖️ **What the public materials do *not* state**, and which a careful reader should look up in the preprint before relying on the method: the **loss function**, the **training procedure**, how HEST, Xenium and TCGA were **used in training** as opposed to released as outputs, and **quantitative accuracy metrics**. The model is **research use only**, with code under PolyForm Noncommercial and weights under CC-BY-NC-SA.

## 1. Gene as query, not as output index

🧮 **The problem with a fixed output layer, which this is the solution to.** A standard model mapping an H&E tile to expression has a final layer of width equal to the number of genes measured in training. Three consequences follow, and they are severe:
- **A gene absent from training has no output unit**, so it cannot be predicted at all — there is nowhere for the answer to appear.
- Image-based spatial platforms measure **targeted panels** of a few hundred genes, so the output vocabulary is small and platform-specific.
- **Models trained on different panels are incompatible**, so data cannot be pooled across platforms without intersecting panels down to their overlap.

**DeepSpot-M's inversion.** Supply the gene as an **input** — an embedding representing what that gene *is* — alongside the image, and ask the model for a scalar. The output is now one number per (tile, gene) query rather than a vector over a fixed vocabulary. So:
- Any gene with an embedding can be queried, **including genes never measured in any training panel**, provided the model has learned to map gene-embedding space to expression.
- Training data from **different panels become poolable**, because a panel is just a set of queries rather than an output format.
- The model's capacity does not grow with the gene vocabulary.

⚖️ **This is exactly the design principle that recurs across the course**, and being able to state it generally is worth more than the paper:

| Fixed output index | Conditioning as input |
|---|---|
| [Decima](papers/decima.md): ~8,850 pseudobulk contexts in the output layer; cannot predict an unseen context | [AlphaGenome 2](papers/alphagenome2.md): the condition is a joint input at every layer, so a new condition is a new input vector |
| [EpiAgent](papers/scatac-foundation-models.md): a fixed cCRE vocabulary | [ChromFound](papers/scatac-foundation-models.md): genome-aware tokenization of arbitrary regions |
| Standard histology-to-expression: one output per panel gene | **DeepSpot-M: the gene is a query** |

**Where you put the thing you want to vary determines what you can generalise to.** That single sentence answers a large class of questions in this area.

---

## 2. Why embeddings from five modalities

(cite index="163-1">Embeddings from foundation models spanning DNA, RNA, proteins, single cells and biomedical text.</cite>

🧮 **What each modality tells you about a gene, and why the combination is the point.**

| Source | What it encodes about a gene | Blind spot |
|---|---|---|
| **DNA** (e.g. [Evo 2](papers/evo2.md), [NT](papers/dna-language-models.md)) | Sequence context, regulatory architecture, conservation | Nothing about expression level or cell type |
| **RNA / single-cell** (e.g. [scGPT](papers/scgpt.md), [Geneformer](papers/geneformer.md)) | Co-expression structure, which genes behave alike across cells | Dominated by cell-type composition |
| **Protein** (e.g. ESM-family) | Structure, domain content, functional family | Says nothing about regulation |
| **Biomedical text** | Curated knowledge: pathway membership, disease links, what the gene is known for | Literature bias — rich for studied genes, empty otherwise |

**The combination is the mechanism by which an unmeasured gene becomes predictable.** For a gene never seen in any training panel, the model must infer its expression from what it *is*; a single embedding modality would make that inference only as good as that modality's coverage, and all four have complementary gaps. **This is the same complementarity argument as [TxPert](papers/txpert.md)'s multiple knowledge graphs and [MPRabc](papers/mprabc.md)'s two feature classes** — combining sources whose errors are uncorrelated buys more than improving any one.

⚖️ **And it is precisely what [the gene-embedding hub](papers/gene-embedding-hub.md) was built for.** That paper catalogued 67 gene embeddings across 11 modalities and asked how to validate them; DeepSpot-M is the downstream consumer that makes the catalogue useful, and incidentally supplies a far better validation than any intrinsic metric: **does the embedding help predict something measurable?** A gene embedding that improves transcriptome-wide spatial prediction has demonstrated utility in a way that cross-embedding consensus — with its blind spot that embeddings from the same literature agree for reasons unrelated to correctness — cannot.

⚠️ **The circularity to flag.** Text embeddings encode curated knowledge, so a gene's text embedding already contains statements about where it is expressed. If a text embedding says "expressed in hepatocytes", then predicting hepatocyte expression from it is partly retrieval of an annotation rather than inference from morphology. **The ablation that matters is therefore performance with the text modality removed**, and performance stratified by how well studied each gene is — the same stratification demanded of [GEARS](papers/gears.md) and [scPRINT](papers/scprint.md).

---

## 3. LoRA on the pathology backbone

(cite index="163-1">A 224×224 H&E tile is tokenised into spatial patch embeddings by a LoRA-adapted pathology foundation model.</cite>

🧮 **Why LoRA rather than full fine-tuning or a frozen encoder.** Three options exist and each fails differently:
- **Frozen encoder.** Cheap and preserves the pretrained representation, but the pathology backbone was trained on a purely visual objective and so, [as PAST argues](papers/past.md), has no molecular grounding; a frozen representation may simply lack the features needed.
- **Full fine-tuning.** Would adapt the features but requires enough paired data to update hundreds of millions of parameters without overfitting, and paired histology–expression data are scarce; it also destroys the pretrained representation if the paired corpus is narrow.
- **LoRA.** Freezes the backbone and learns small low-rank updates to its weight matrices, so the number of trainable parameters is a tiny fraction of the total. The pretrained representation is largely preserved while being steered toward molecular relevance.

**LoRA is therefore the right choice given the data regime**, and the reasoning is general: use low-rank adaptation when a strong pretrained backbone exists but the task-specific data are too few to retrain it. Note the appearance of **low rank** as a deliberate, beneficial constraint here, in contrast with [the low-rank decoder bottleneck](papers/low-rank-bottleneck.md), where an *unintended* low-rank layer bounds reliability — **the same mathematical property is a feature when chosen and a defect when accidental**, which is a nice observation to have ready.

---

## 4. What "transcriptome-wide" can mean

⚠️ **This needs care, because the claim is strong and the training data are panels.** Image-based spatial platforms measure a few hundred genes. So the model never observes measured expression for most of the transcriptome, and "transcriptome-wide prediction" means **extrapolation in gene space**: the model learned a mapping from (tile features, gene embedding) to expression on the panel genes, and applies it to genes whose embeddings it can compute but whose expression it never saw.

🧮 **When that extrapolation is justified and when it is not.** It is justified to the extent that gene-embedding space is **smooth with respect to expression**: if genes close in embedding space have similar spatial expression patterns, then interpolating to an unmeasured gene nearby is sound. It fails for a gene whose embedding has no close measured neighbours — the same **distance-to-training-data** argument as [the low-rank bottleneck](papers/low-rank-bottleneck.md) and [Zo-1](papers/zo1.md), transposed from perturbation space to gene space.

**So the evaluation must be stratified by distance in gene-embedding space to the nearest measured gene**, and the decisive stratum is genes with no close measured neighbour. Without that stratification, an impressive transcriptome-wide figure may reflect a test set dominated by genes resembling panel genes. **Panels are also not random**: they are chosen for markers and clinically relevant genes, so panel genes are systematically well studied and highly expressed, which means the unmeasured remainder differs from the training distribution in exactly the ways that matter.

⚖️ **Cross-platform validation is the strong test available.** Train on one panel, predict a gene absent from it, and compare against a *different* platform's measurement of that gene on adjacent tissue — ideally a sequencing-based platform such as Visium HD, which is untargeted and so covers the whole transcriptome. That directly tests the extrapolation claim with measured ground truth, and it is the arm to look for.

---

## 5. Limitations

- **"Transcriptome-wide" is extrapolation in gene space**, valid only where embedding space is smooth with respect to expression; stratification by distance to the nearest measured gene is essential (§4).
- **Panels are non-random** — enriched for markers, well-studied and highly expressed genes — so the unmeasured remainder is systematically different (§4).
- **Text embeddings create circularity**, since curated knowledge about where a gene is expressed is an input; the text-ablated arm and stratification by how well studied each gene is are the required checks (§2).
- **The pathology backbone's biases are inherited**, including whatever site, scanner and stain signatures it encodes, and [its pretraining corpus is typically proprietary and unauditable](papers/pathology-foundation-models.md).
- **224×224 tiles** fix the spatial scale; features spanning larger structures are not represented within one query.
- **Prediction is not measurement**: a virtual spatial transcriptome cannot discover expression that leaves no morphological trace, and nothing in the output flags which genes those are — the same caution as [PAST](papers/past.md)'s virtual IHC.
- **No cell-level resolution** reported, unlike [PAST](papers/past.md), so the unit is the tile.
- **A 2026 preprint**, on medRxiv, not peer-reviewed.

---

## 6. Understanding questions

**Q1.** Explain gene-as-query versus gene-as-output-index, and state the general principle.

<details>
<summary>Show answer & key points</summary>

**Answer.** A standard model mapping a histology tile to expression has a final layer whose width equals the number of genes measured in training, so the gene is an index into the output. Three consequences follow and they are severe: a gene absent from training has no output unit and therefore cannot be predicted at all, since there is nowhere for the answer to appear; image-based spatial platforms measure targeted panels of a few hundred genes, so the output vocabulary is small and platform-specific; and models trained on different panels are mutually incompatible, so data cannot be pooled across platforms except by intersecting panels down to their overlap. DeepSpot-M inverts this by supplying the gene as an input, namely an embedding representing what that gene is, alongside the image, and asking for a scalar, so the output is one number per tile-and-gene query rather than a vector over a fixed vocabulary. Consequently any gene with an embedding can be queried including genes never measured in any training panel, training data from different panels become poolable because a panel is simply a set of queries, and model capacity no longer grows with the gene vocabulary. The general principle, which recurs throughout the course, is that where you place the thing you want to vary determines what you can generalise to: Decima indexes about eight thousand eight hundred and fifty cellular contexts in its output layer and therefore cannot predict an unseen context, whereas AlphaGenome 2 supplies the condition as a joint input at every layer so that a new condition is a new input vector rather than a new parameter; and EpiAgent's fixed candidate cis-regulatory element vocabulary contrasts with ChromFound's genome-aware tokenisation of arbitrary regions in the same way.

**Key points:** output-index design means a width equal to the training gene count, with the three consequences stated; the inversion, gene embedding as input and one scalar per tile-gene query; the three gains, unmeasured genes queryable, panels poolable, capacity independent of vocabulary; the general principle with the Decima versus AlphaGenome 2 and EpiAgent versus ChromFound instances.

</details>

**Q2.** Why draw gene embeddings from five modalities?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because for a gene never seen in any training panel the model must infer its expression from what the gene is, and a single embedding modality would make that inference only as good as that modality's coverage, while the available modalities have complementary gaps. A DNA-based embedding, from a model such as Evo 2 or the Nucleotide Transformer, encodes sequence context, regulatory architecture and conservation, but says nothing about expression level or cell type. An RNA or single-cell embedding, from scGPT or Geneformer, encodes co-expression structure, meaning which genes behave similarly across cells, but is dominated by cell-type composition. A protein embedding, from an ESM-family model, encodes structure, domain content and functional family, but is silent about regulation. A biomedical-text embedding encodes curated knowledge including pathway membership and disease associations, but carries literature bias, being rich for well-studied genes and empty for others. Combining them is the mechanism by which an unmeasured gene becomes predictable, and it is the same complementarity argument that TxPert makes for combining multiple knowledge graphs and that MPRabc makes for combining reporter-derived activity with regulatory class probabilities: combining sources whose errors are uncorrelated buys more than improving any single one. It also makes the gene-embedding hub operational, since that paper catalogued sixty-seven embeddings across eleven modalities and asked how to validate them, and DeepSpot-M supplies a far better validation than any intrinsic metric by asking whether an embedding helps predict something measurable, which avoids the blind spot of cross-embedding consensus, namely that embeddings derived from the same literature agree for reasons unrelated to correctness.

**Key points:** an unmeasured gene must be inferred from what it is, so coverage of the embedding modality bounds the inference; all four modalities with what each encodes and its blind spot; the complementarity argument with the TxPert and MPRabc parallels; makes the gene-embedding hub operational and supplies utility-based validation avoiding the consensus blind spot.

</details>

**Q3.** What is circular about using text embeddings, and how would you check it?

<details>
<summary>Show answer & key points</summary>

**Answer.** A biomedical-text embedding encodes curated knowledge about a gene, and that knowledge very often includes statements about where the gene is expressed, since tissue and cell-type specificity is among the most commonly recorded facts about any gene. So if a gene's text embedding effectively contains the assertion that it is expressed in hepatocytes, then predicting hepatocyte expression from that embedding is partly retrieval of an annotation rather than inference from morphology, and the model's apparent ability to predict unmeasured genes may reflect how well documented those genes are rather than any learned mapping from tissue appearance to molecular state. The checks are specific. The most direct is an ablation removing the text modality entirely and reporting how much performance falls, which bounds the contribution of curated knowledge; if performance is largely unaffected the concern is moot, and if it collapses then the model is substantially a knowledge-retrieval system wearing a vision model's clothes. Second, performance should be stratified by how well studied each gene is, for instance by publication count or annotation density, because the prediction under the circularity hypothesis is that accuracy tracks documentation, which is exactly the stratification demanded of GEARS, whose Gene Ontology graph has the same problem, and of scPRINT. Third, the decisive stratum is genes that are poorly annotated yet measured in a held-out panel, since there the text embedding can contribute little and any accuracy must come from the image. Fourth, one should verify that the text corpora underlying the embeddings do not postdate or otherwise encode the specific datasets used for evaluation, which is the usual leakage check applied to an upstream model rather than to the model under test.

**Key points:** text embeddings encode curated expression-location knowledge, so prediction may be annotation retrieval; the text-ablation arm bounding the contribution, with what each outcome implies; stratify by how well studied each gene is, since accuracy tracking documentation is the prediction, as demanded of GEARS and scPRINT; the decisive poorly-annotated-but-measured stratum, plus upstream leakage checking.

</details>

**Q4.** Why LoRA rather than freezing or full fine-tuning?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because of the data regime. A frozen pathology encoder is cheap and preserves the pretrained representation, but that backbone was trained on a purely visual self-supervised objective and therefore has no molecular grounding, which is precisely the gap PAST identifies, so a frozen representation may simply lack the features the molecular task requires and no downstream head can recover information the encoder discarded. Full fine-tuning would adapt the features but requires enough paired histology and expression data to update hundreds of millions of parameters without overfitting, and paired data of that kind are scarce; it also risks destroying the pretrained representation if the paired corpus is narrow in tissue type or site, which would forfeit the very generality that made the backbone worth using. Low-rank adaptation freezes the backbone and learns small low-rank updates to its weight matrices, so the number of trainable parameters is a small fraction of the total; the pretrained representation is largely preserved while being steered toward molecular relevance, which is the correct compromise when a strong pretrained backbone exists but task-specific data are too few to retrain it. That reasoning generalises beyond this paper and is worth stating as a rule. It is also worth noticing that low rank appears here as a deliberate and beneficial constraint, in contrast with the low-rank decoder bottleneck in perturbation models, where an unintended low-rank attention layer confines predictions to a training-fixed subspace and bounds reliability by distance from training responses; the same mathematical property is a feature when chosen with the data regime in mind and a defect when it arises accidentally from architecture or optimisation.

**Key points:** frozen preserves the representation but the visual objective gives no molecular grounding, and a head cannot recover discarded information; full fine-tuning needs paired data that do not exist and risks destroying generality on a narrow corpus; LoRA learns small low-rank updates, preserving the backbone while steering it, the right compromise, stated as a general rule; the chosen-versus-accidental low-rank contrast with the decoder bottleneck.

</details>

**Q5.** What does "transcriptome-wide" mean when training data are panels?

<details>
<summary>Show answer & key points</summary>

**Answer.** It means extrapolation in gene space rather than prediction of something observed. Image-based spatial platforms measure targeted panels of a few hundred genes, so the model never sees measured expression for most of the transcriptome; what it learns is a mapping from tile features together with a gene embedding to an expression value, fitted on the panel genes, and transcriptome-wide prediction is the application of that mapping to genes whose embeddings can be computed but whose expression was never observed. That extrapolation is justified to the extent that gene-embedding space is smooth with respect to expression, meaning that genes lying close together in embedding space have similar spatial expression patterns, in which case interpolating to an unmeasured neighbour is sound. It fails for a gene whose embedding has no close measured neighbour, which is the same distance-to-training-data argument that bounds reliability in the low-rank decoder analysis and that explains why retrieval matches pretrained perturbation models, transposed from perturbation space into gene space. Two consequences follow for evaluation. Results must be stratified by distance in gene-embedding space to the nearest measured gene, with the decisive stratum being genes having no close measured neighbour, because without that stratification an impressive aggregate may reflect a test set dominated by genes resembling panel genes. And it matters that panels are not random: they are chosen for markers and clinically relevant genes, so panel genes are systematically well studied and highly expressed, which means the unmeasured remainder differs from the training distribution in precisely the respects that make prediction hard.

**Key points:** panels cover a few hundred genes, so most of the transcriptome is never observed and prediction is extrapolation in gene space; justified only where embedding space is smooth with respect to expression; fails without close measured neighbours, the same distance-to-training argument as the bottleneck and Zo-1; stratify by embedding distance with the no-neighbour stratum decisive; panels are non-random and enriched for studied, highly expressed genes.

</details>

**Q6.** What is the strongest available validation, and why?

<details>
<summary>Show answer & key points</summary>

**Answer.** Cross-platform validation against an untargeted measurement. The model is trained on a targeted panel, so the central claim, that it can predict genes outside that panel, cannot be tested using the same platform, since that platform measured only the panel. The strong test is therefore to train on one panel, predict a gene deliberately absent from it, and compare the prediction against a different platform's measurement of that gene on the same or adjacent tissue, ideally a sequencing-based platform such as Visium HD, which is untargeted and so covers the whole transcriptome. That directly tests extrapolation in gene space with measured ground truth rather than with held-out panel genes, which are not representative of the unmeasured remainder because panels are enriched for markers and for well-studied, highly expressed genes. The design has a complication worth stating, namely that a sequencing-based platform has lower spatial resolution and different noise characteristics, so disagreement could reflect the comparison platform rather than the prediction; the honest version reports the agreement between the two platforms on genes both measure as an upper bound, which is the same split-half-reliability logic that TxPert applies to perturbation prediction and that lets a score be read as a fraction of achievable rather than as an absolute. Supporting arms would include stratification by distance in gene-embedding space to the nearest panel gene, the text-ablated model to bound the contribution of curated knowledge, and evaluation on slides from an institution absent from training, since the pathology backbone may encode site, scanner and stain signatures and within-cohort validation cannot detect that.

**Key points:** the claim cannot be tested on the training platform, which measured only the panel; train on one panel, predict an absent gene, compare against an untargeted platform such as Visium HD; held-out panel genes are unrepresentative since panels are enriched for markers and studied genes; report cross-platform agreement on shared genes as an upper bound, the split-half logic from TxPert; supporting arms, embedding-distance stratification, text ablation, external-site slides.

</details>

**Q7.** Compare DeepSpot-M with PAST.

<details>
<summary>Show answer & key points</summary>

**Answer.** They innovate on opposite sides of the same problem. PAST innovates on the image and pairing side: it operates at single-cell resolution, training on about twenty million paired cell image and transcriptome instances from forty-nine sections, so each training example pairs one cell's appearance with that same cell's transcriptome exactly, which removes the mixture dilution that tile- or spot-level pairing suffers and enables outputs defined at cell resolution, namely per-cell expression prediction, virtual immunohistochemistry and multimodal survival analysis. Its cost is dependence on segmentation quality, since an error in segmentation or transcript assignment corrupts a training pair directly, and its molecular side remains bounded by the panel the spatial platform measured. DeepSpot-M innovates on the molecular side: its unit is a two hundred and twenty-four pixel tile rather than a cell, so it has no cell resolution, but it represents genes through embeddings drawn from foundation models spanning DNA, RNA, protein, single-cell and biomedical-text modalities and queries the model for a gene rather than reading it from a fixed output layer, which is what lets it aim at transcriptome-wide prediction beyond any measured panel. Its cost is that transcriptome-wide prediction is extrapolation in gene space whose validity depends on embedding-space smoothness, and that the text modality introduces a circularity requiring ablation. They are therefore complementary and in principle composable: PAST's exact cell-level pairing could supply the supervision while DeepSpot-M's gene-query formulation supplies the open output vocabulary, which would give cell-resolved transcriptome-wide prediction and is the obvious synthesis neither paper performs.

**Key points:** PAST innovates on pairing and granularity, with exact cell-level pairing removing dilution and enabling cell-resolved outputs, limited by segmentation and panel; DeepSpot-M innovates on the molecular side with gene-as-query via multi-modal embeddings, enabling transcriptome-wide aims, limited to tile resolution; their respective costs, segmentation versus extrapolation and text circularity; complementary and composable into cell-resolved transcriptome-wide prediction.

</details>

**Q8.** Why does this paper make the gene-embedding hub useful?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because it supplies a consumer, and with it a utility-based validation that the hub itself could not provide. The gene-embedding hub assembled sixty-seven gene embeddings across eleven modalities, harmonised to Ensembl identifiers with a master gene table, and proposed four validation strategies: global similarity, local similarity, cross-embedding consensus and cross-embedding predictability, each with an acknowledged blind spot. The deepest of those blind spots afflicts consensus, since embeddings derived from the same underlying literature will agree with one another for reasons entirely unrelated to correctness, so agreement cannot distinguish a good embedding from a conventional one. DeepSpot-M sidesteps this by asking a different question: does including a given embedding improve prediction of something independently measured, namely spatial gene expression? That is an extrinsic, falsifiable criterion, and an embedding that improves transcriptome-wide spatial prediction has demonstrated utility in a sense that no intrinsic similarity metric can establish. It also turns the hub from a catalogue into a design space, since the obvious experiment is to ablate modalities and individual embeddings and report which contribute, which would rank the sixty-seven embeddings by usefulness for a real task rather than by mutual agreement. The caveat is that utility is task-specific, so an embedding useful for predicting spatial expression from histology need not be useful for perturbation prediction or network inference, and a ranking derived from one consumer should not be presented as a general ordering; the constructive response is to evaluate embeddings across several downstream consumers, which is what would make the hub genuinely operational.

**Key points:** the hub's 67 embeddings, 11 modalities and four validation strategies, each with blind spots; the consensus blind spot, shared-literature agreement unrelated to correctness; DeepSpot-M's extrinsic utility criterion against independently measured expression; turns the catalogue into a design space via modality and embedding ablations; the caveat that utility is task-specific, requiring several consumers.

</details>

**Q9.** What can a virtual spatial transcriptome never do?

<details>
<summary>Show answer & key points</summary>

**Answer.** It can never recover expression that leaves no morphological trace. The entire approach rests on a causal chain running from molecular programme to physical appearance, since a cell's appearance under haematoxylin and eosin reflects nuclear size and shape, chromatin texture, cytoplasmic volume and staining properties, which are downstream consequences of molecular processes such as proliferation, secretion and differentiation state. Where a gene's expression has no such consequence, the information is simply absent from the image and no model, however large, can retrieve it. The dangerous feature is that the output gives no indication of which genes fall into that category: a prediction is produced for every queried gene with no accompanying signal distinguishing a gene whose expression is genuinely readable from morphology from one whose predicted value is confabulation driven by whatever the gene embedding happened to encode, which given the text modality may be a curated annotation rather than anything in the image. This is the same caution that applies to PAST's virtual immunohistochemistry and, in a different domain, to the warning that an imputed value looks like data while violating the assumptions of downstream tests. Two further things it cannot do are worth adding: it cannot establish mechanism, since a predicted expression value is an association between appearance and molecular state learned from paired data and identifies neither which process produced the appearance nor what would happen if the gene were perturbed; and it cannot substitute for measurement in any setting where the measurement is decision-relevant. The scientifically interesting use runs in the opposite direction, namely to map systematically which genes and programmes are predictable from morphology and which are not, since the unpredictable set is the informative result.

**Key points:** rests on a causal chain from molecular programme to appearance, naming concrete morphological features; expression without morphological consequence is unrecoverable in principle; no signal distinguishes readable genes from confabulation, which the text modality aggravates; the PAST virtual-IHC and imputation parallels; cannot establish mechanism or substitute for decision-relevant measurement; the informative inverse use.

</details>

**Q10.** Walk through the full forward pass, naming every component.

<details>
<summary>Show answer & key points</summary>

**Answer.** A whole-slide image is tiled on a two-hundred-and-twenty-four-pixel grid at roughly twenty times magnification with background tiles dropped. Each tile is tokenised into patch embeddings by Midnight, a pathology foundation model, which is adapted using low-rank adapters trained on an otherwise frozen backbone rather than being fully fine-tuned. Separately, every gene is represented by a frozen embedding taken from one of five biological foundation models spanning different modalities: Evo 2 for DNA, Orthrus for RNA, ProtT5 for protein, scGPT for single-cell expression, and Apertus for text, with the source selected when the model is loaded. A gene router hypernetwork maps each gene embedding to a gene-specific output projection, meaning the network generates that gene's final-layer weights on demand instead of storing them. In the decoder, each gene acts as a query and attends independently to the tile's patch tokens through multi-head cross-attention, producing a gene-specific pooled feature from that tile, to which the generated projection is applied. The output is a vector over the requested genes, drawn from a panel of roughly nineteen thousand, and a method exists to compute only the genes asked for, which is faster. For a whole slide the per-tile predictions are assembled into an AnnData file, with values as predicted log1p counts per million. The released TCGA atlas covers twenty-eight thousand six hundred and sixty-four slides across thirty-two cancer types, two hundred and ninety-five point three million spots and ten thousand eight hundred and sixty-five patients, and used cancer-specific fine-tuned models rather than the zero-shot base model.

**Key points:** 224-pixel tiles at ~20× with background dropped; Midnight backbone tokenises into patch tokens, LoRA-adapted on a frozen backbone; gene embeddings frozen from five named sources spanning DNA, RNA, protein, single-cell and text; the hypernetwork generates per-gene output projections rather than storing them; each gene queries patch tokens independently by cross-attention; ~19 k gene panel with selective computation, output log1p-CPM assembled to AnnData; the atlas scale and that it used fine-tuned not zero-shot models.

</details>

**Q11.** Why is the hypernetwork the load-bearing component?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because it is what converts a structural impossibility into an empirical question. In a conventional model the final layer is a weight matrix with one row per output gene, learned during training, and that matrix is precisely why the gene set is fixed: a gene absent from training has no row, and there is no way to invent one at test time, so the model cannot predict it even in principle. The hypernetwork replaces storing those rows with generating them, taking a gene's embedding as input and computing that gene's output projection on demand, so a gene never seen in training is handled by exactly the same mechanism as a seen one provided it has an embedding. The unseen-gene problem therefore stops being a question about architecture and becomes a question about whether gene embeddings carry information predictive of a gene's spatial expression, which is a question with an empirical answer rather than a hard limit. This is the same conditioning-as-input versus indexing-in-output distinction that runs through the course, where supplying a condition as a feature vector allows unseen conditions while enumerating conditions in an output layer forbids them, and it appears here applied to genes rather than to cell types or cellular contexts. The immediate cost is computational: because each gene is decoded by its own cross-attention pass and its own generated projection, cost scales with the number of genes requested, whereas a conventional model emits every gene in a single matrix multiplication, which is why a selective prediction method exists and why the large atlas is released precomputed rather than regenerated by users.

**Key points:** a conventional final layer stores one row per gene, which is why the vocabulary is fixed and unseen genes are impossible; the hypernetwork generates projections from embeddings, so unseen genes use the same mechanism; this converts a structural impossibility into the empirical question of whether gene embeddings are informative; it is the conditioning-as-input versus output-indexing distinction applied to genes; the cost is per-gene decoding, scaling with genes requested, motivating selective prediction and a precomputed atlas.

</details>

**Q12.** Genes are decoded independently. What does that prevent you from claiming?

<details>
<summary>Show answer & key points</summary>

**Answer.** Any claim about the joint structure of the predicted transcriptome. Because each gene attends to the patch tokens independently and is projected by its own generated weights, nothing in the architecture couples one gene's prediction to another's, so the output is effectively a collection of per-gene marginal predictions rather than a coherent sample from a joint distribution over genes. Three claims are therefore unsupported without further work. Co-expression in the output does not establish co-expression in the tissue, since two genes may be predicted together simply because both attend to the same morphological feature, which makes their apparent correlation an artefact of shared input rather than evidence of shared regulation. Programme or module structure derived from predicted profiles inherits the same problem, so clustering predicted genes into modules may recover the structure of the image rather than of the biology. And any downstream analysis assuming a realistic multivariate distribution, such as computing a covariance, fitting a model that uses gene-gene relationships, or treating a predicted profile as a sample from the transcriptome, is not justified. What remains well supported is per-gene spatial prediction, meaning where in the tissue a given gene's expression is high or low, which is what the method is for and what the atlas provides. The constructive test for anyone wanting the stronger claims is to compare predicted gene-gene correlations against measured ones on held-out paired data and to check whether predicted correlations exceed what shared morphological attention alone would produce, for instance by comparing against correlations between genes known to be regulated independently.

**Key points:** independent attention and per-gene projections mean no coupling, so outputs are per-gene marginals not a joint sample; co-expression in output may be shared morphological attention rather than shared regulation; module structure may recover image structure; covariance-based downstream analyses are unjustified; per-gene spatial prediction remains supported; the test is comparing predicted against measured gene-gene correlations with an independent-gene control.

</details>

**Q13.** The atlas used fine-tuned models; the base model is softer. Why does that matter?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because the figures that demonstrate the method and the model a user downloads are not the same system, so an impression formed from the published maps may not transfer to practice. The released atlas was produced with cancer-specific fine-tuned models, whereas the base model applied zero-shot produces visibly softer maps, meaning lower contrast and less sharply delineated spatial structure. Two separate things follow. First, as a matter of reading the paper, any visual impression of spatial precision should be attributed to fine-tuning on that cancer type rather than to the architecture in general, and a reader evaluating whether the method will work on their own tissue should be looking at zero-shot outputs, since that is the condition they will be in unless they have paired data to fine-tune with, which is usually the reason they wanted the method in the first place. Second, as a matter of what softness means, a smoother map is not merely less pretty: it indicates the model is hedging toward a conditional mean, which is the expected behaviour of a regression trained under a squared-error-like loss when the input is uninformative, so softness is a visible symptom of uncertainty rather than a cosmetic property. That makes it informative rather than embarrassing, and the right presentation would be to report calibrated uncertainty alongside predictions so that softness is quantified instead of judged by eye. The general lesson, which recurs with any released resource, is to check whether a headline artefact was produced by the same configuration that is distributed, since the gap between demonstration and distribution is a common and easily missed source of over-expectation.

**Key points:** the atlas used cancer-specific fine-tuned models while the distributed base model is zero-shot and softer, so demonstration and distribution differ; visual precision should be attributed to fine-tuning, and users without paired data are in the zero-shot condition; softness indicates hedging toward a conditional mean under a squared-error-like loss, so it is a visible symptom of uncertainty; the remedy is reporting calibrated uncertainty rather than judging by eye; the general lesson to check configuration behind headline artefacts.

</details>

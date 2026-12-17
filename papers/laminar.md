# Laminar: Tissue Embedding Fields for Spatial Transcriptomics at Any Scale

**Paper:** "Laminar: Querying Biology at Any Scale with Tissue Embedding Fields", arXiv 2612.12003 (December 2026). Check the preprint for exact architecture details and benchmark numbers before quoting them.
**Lecture link:** Spatial transcriptomics. Compare [Nicheformer](papers/nicheformer.md), [spaGFM](papers/spagfm.md), [NexuST](papers/nexust.md), [STORM](papers/storm.md), and on the segmentation question [SpatialGlue](papers/spatialglue.md) and [Seurat WNN](papers/seurat-wnn.md).
**Keywords:** imaging-based spatial transcriptomics, tissue embedding field, per-transcript embedding, segmentation-free, scale-free querying, quadtree, GATv2, neighbourhood attention, joint-embedding predictive architecture, JEPA, EMA target encoder, representation collapse, frozen transfer, Elo rating, pooling, iST

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Input** | Per **transcript**: its **gene identity** and its **2D coordinate**. Nothing else — **no cell segmentation, no images, no expression counts** |
> | **Output** | One **unit-length embedding per transcript** — the "tissue embedding field" |
> | **How a region is represented** | **Sum the vectors of the transcripts inside it and normalise once.** No re-encoding |
> | **Architecture** | (1) radius-capped kNN molecular graph with **GATv2**; (2) a **quadtree** compressing larger regions into fixed-size tokens with neighbourhood attention between tiles; (3) cross-attention readout returning multi-scale context to each transcript |
> | **Size** | **95.1 M** parameters, **1,024**-dimensional field; cost **linear** in transcript count |
> | **Pretraining** | **632** public iST sections, **76** studies, **13** organs — **22.2 billion transcripts**, **96.8 million cells** |
> | **Objective** | **JEPA**-style: predict regional embeddings at multiple physical scales from spatially or gene-masked views, with an EMA target encoder, an **anti-collapse** term, and a relative-gene-abundance loss |
> | **Evaluation** | **Seven frozen-transfer tasks at three scales** — cell (cell type, gene imputation), multicellular (pathology region, region composition, breast niche), tissue core (meningioma WHO grade, methylation subclass) |

> **TL;DR.** Every other spatial model commits to a unit of analysis — the cell, the spot, the niche — and that commitment is baked into training, so a model trained on cells cannot answer a question about tissue cores. Laminar refuses the commitment: it embeds **the individual transcript**, which is the thing actually measured, and lets you **choose the scale at query time** by pooling. The tissue is encoded once; a cell, a niche and a whole core are all just different sums over the same field. It also takes **no segmentation**, which sidesteps the largest single source of error in imaging-based spatial data.

> **🧭 HOW TO USE THIS.** This is the clearest example on the site of **choosing the right unit of analysis**, and of **segmentation-free** modelling. Be ready to (i) explain why segmentation is the field's weak point and what dropping it buys, (ii) say what "pool then normalise once" buys over re-encoding, (iii) explain JEPA and why an anti-collapse term is needed, and (iv) read the benchmark critically — including the authors' own admission about the region-composition task.

---

## 0. The problem, in plain terms

🧮 **What imaging-based spatial transcriptomics actually measures.** Platforms such as MERFISH, Xenium and CosMx do not measure "a cell's expression". They image **individual mRNA molecules** and report, for each detected transcript, **which gene it is and where it is**. That is the raw datum: a point cloud of labelled dots, tens of millions per section.

🧮 **And the step that everyone takes next, which is where the trouble starts.** To get a familiar cell × gene matrix, you must decide **which transcripts belong to which cell**. That requires **segmentation**: find cell boundaries, usually from a nuclear stain plus a guessed cytoplasmic radius, and assign each dot to one. Segmentation is the acknowledged weak point of the whole modality, and the failure modes are specific:

| Failure | Consequence |
|---|---|
| **Boundaries are guessed from nuclei** | The cytoplasm's true extent is unknown, so the radius is a parameter, not a measurement |
| **Transcript spillover** | A transcript from cell A assigned to neighbouring cell B creates expression that does not exist — and it does so **systematically**, between *adjacent* cell types |
| **Dense tissue is worst** | Exactly where cell–cell interaction is most interesting (tumour margins, immune infiltrate) is where segmentation is least reliable |
| **Errors are not random** | Spillover makes neighbouring cell types look more similar than they are, which **manufactures** the appearance of interaction |

⚖️ **So a segmentation-free model is not a convenience, it is a different scientific claim.** Laminar never assigns transcripts to cells, so none of the above can occur upstream of the representation. The cost is that the model cannot be told what a cell is either, so anything genuinely requiring cell boundaries must still get them from somewhere — Laminar relocates the problem to the query rather than solving it.

## 0b. The idea: a field rather than a table

🧮 **The structural move.** Most models produce **one vector per unit** (cell, spot, niche). Laminar produces **one vector per transcript**, so the output is not a table of units but a **field** over the tissue — a vector at every measured point.

**A region's representation is then simply the sum of the vectors inside it, normalised once.** Three consequences follow, and they are the whole argument:

1. **Scale is a query, not a training decision.** A cell, a 50 µm niche, a pathologist-drawn region and a whole tissue core are all sums over different subsets of the same field. One encoding serves all of them.
2. **Re-encoding is unnecessary.** Asking a new question at a new scale costs a pooling operation, not a forward pass, so an interactive analysis over many scales is cheap.
3. **Regions need not be cells, or even convex.** Any set of transcripts has an embedding, including an irregular pathologist annotation or a ring around a vessel.

⚖️ **And the price, which an honest answer must state.** Summing is a **permutation-invariant, additive** pooling: it discards the internal spatial arrangement of the region. Two regions with the same transcripts arranged differently pool identically. The model compensates by having already baked **local context into each transcript's vector** during encoding — a transcript sitting at a tumour–stroma interface has a different vector from the same gene deep in stroma — so arrangement is captured *within* the field rather than by the pooling. **This is the key mechanism to be able to explain**: the pooling is dumb precisely because the encoder is not.

---

## 1. Architecture (Methods)

🧮 **Three stages, each solving a different range problem.**

| Stage | Mechanism | What it is for |
|---|---|---|
| **Local** | Radius-capped **k-nearest-neighbour graph over transcripts**, with **GATv2** layers | Short-range molecular context: what is immediately around this transcript |
| **Hierarchical** | A **quadtree** recursively compressing larger regions into fixed-size tokens, with **neighbourhood attention** between adjacent tiles at each level | Mid- and long-range context without quadratic attention over tens of millions of points |
| **Readout** | **Cross-attention** returning multi-scale context to each transcript | Each transcript's final vector carries information from every level |

🧮 **Why the quadtree matters, and it is a cost argument.** Full attention over $N$ transcripts costs $O(N^2)$, and $N$ is in the tens of millions per section, so it is impossible. A quadtree summarises a region into a fixed number of tokens regardless of how many transcripts it contains, and attention operates between neighbouring tiles rather than globally, which makes **total cost linear in transcript count**. The trade is that long-range information is **compressed** — the authors say so explicitly — so a distant interaction is represented only through the summary tokens.

⚖️ **The honest reading of "95.1 M parameters".** This is a *small* model by current standards — roughly a thirtieth of the largest single-cell models. The claim is therefore not that scale produced the result; it is that **the representation choice did**. That makes the paper's argument cleaner than a scale paper's, because there is less room for the improvement to be attributed to compute.

---

## 2. The training objective: JEPA

🧮 **What a joint-embedding predictive architecture does.** Rather than reconstructing masked input (as a masked-autoencoder would), JEPA predicts the **embedding** of a masked region, as produced by a slowly-updated copy of the encoder (the **EMA target encoder**). The prediction happens in representation space, not in data space.

**Why that is the right choice here, and the reasoning is worth stating.** Reconstructing masked transcripts in data space would force the model to predict exactly which molecules were detected where — and detection is **stochastic**: whether a given mRNA is captured and called is partly chance. A reconstruction objective therefore spends capacity modelling detection noise. Predicting in embedding space lets the model predict the *character* of the masked region — what kind of tissue it is — without committing to which individual dots appear.

🧮 **The failure mode this creates, and the fix.** A predictor in embedding space has a trivial solution: **output the same vector everywhere**. Then prediction is perfect and the representation is worthless. This is **representation collapse**, and it is the characteristic risk of all non-contrastive joint-embedding methods. Laminar adds:

- an explicit **anti-collapse term**, keeping the embedding distribution spread out;
- a **relative-gene-abundance loss**, forcing each embedding to retain information about what genes are actually present, which collapse would destroy;
- multi-scale prediction targets, so the representation must be informative at several physical scales simultaneously.

⚖️ **How to check that collapse did not happen**, which is a fair question to ask of any such paper: look at the **rank or effective dimensionality** of the embeddings and at whether performance survives on tasks requiring fine distinctions. A collapsed field would still produce pleasant-looking tissue maps — smooth and regionally structured — while failing on cell-type identification, which is exactly why the cell-scale tasks matter in the evaluation.

---

## 3. Evaluation (Results)

🧮 **The design: seven tasks, three scales, frozen.** "Frozen transfer" means the encoder is not fine-tuned — a light head is trained on top of fixed embeddings. This is the right protocol for the claim being made, because the claim is about the **representation**, not about what the architecture can achieve when trained on a task.

| Scale | Tasks |
|---|---|
| **Cell** | Cell-type classification; gene imputation |
| **Multicellular** | Pathology region; region composition; breast niche |
| **Tissue core** | Meningioma WHO grade; methylation subclass |

**Headline results:** best **mean rank 1.86** versus **5.43** for the strongest published competitor (scGPT-spatial), highest **Elo (1674)**, and the only method in the **top three on all seven tasks**.

🧮 **Why "top three on all seven" is the most informative number here**, and this is worth spelling out. A model can achieve a good *mean* rank by winning two tasks spectacularly and failing elsewhere; that would indicate a specialist, not a general representation. Being top-three everywhere is a claim about **consistency across scales**, which is precisely the claim the paper needs — the whole premise is that one field serves every scale, so a scale where it collapsed would falsify the premise.

⚖️ **The authors' own caveat, which is unusually candid and should be quoted back.** They state that the **region-composition task can be largely solved by copying the surrounding tissue, scoring .963**, so that task partly measures **spatial smoothness** rather than biological understanding. Any model that produces locally smooth embeddings scores well. **Reporting this is good practice and the right response is to discount that task**, not to discard the benchmark — the remaining six still support the claim, and the admission increases rather than decreases trust in the rest.

🧮 **The ablation worth noting.** Replacing Laminar's attention block with three *other* spatial transformers still yields fields rated above every published method, while each ablation lowers the combined score. **The correct reading is that the gain comes mainly from the framework — per-transcript field, multi-scale JEPA objective, pooling-based querying — rather than from the specific attention module**, which is a stronger and more transferable claim than "our block is better".

---

## 4. Limitations

The authors list most of these themselves, which is the right way to read the paper:

- **2D only.** Tissue is three-dimensional and sections are thin slabs; a cell's neighbours above and below are not represented.
- **Context bounded by the crop**, with long-range information compressed by the quadtree, so interactions across a whole section are weakly represented.
- **Frozen transfer only** — no task-specific post-training was evaluated, so what the model achieves when fine-tuned is unknown, and competitors might benefit more from fine-tuning than Laminar does.
- **Limited pretraining breadth**: 13 organs and a limited set of technologies, so transfer to an unseen platform with different detection chemistry is untested.
- **The region-composition task is partly smoothness**, as above.
- **The meningioma cohort is in-house and unreleased**, so the two tissue-core tasks — the most clinically consequential ones — cannot be independently reproduced.
- **No images and no counts.** Morphology is informative and is discarded; a model with access to the matched image might do better, which is what [STORM](papers/storm.md) and [PAST](papers/past.md) pursue.
- **Additive pooling discards within-region arrangement**, mitigated but not eliminated by context-aware per-transcript vectors.

---

## Understanding questions

**Q1.** Why is segmentation the weak point of imaging-based spatial transcriptomics, and what does dropping it buy?

<details>
<summary>Show answer & key points</summary>

**Answer.** Imaging-based platforms do not measure a cell's expression; they image individual messenger RNA molecules and report each one's gene identity and position, so the raw datum is a point cloud of labelled dots. Producing the familiar cell-by-gene matrix therefore requires deciding which transcripts belong to which cell, which means segmenting cell boundaries, and those boundaries are not measured. They are usually inferred from a nuclear stain plus an assumed cytoplasmic extent, so the radius is a parameter rather than an observation. The resulting errors are damaging in a particular way: a transcript belonging to one cell but assigned to its neighbour creates expression that does not exist, and because spillover happens between adjacent cells it makes neighbouring cell types look more similar than they are, which manufactures the appearance of interaction between them. The problem is worst in dense tissue, which is exactly where the interesting biology sits, at tumour margins and in immune infiltrate. Dropping segmentation means none of this can occur upstream of the representation, since the model consumes transcripts and coordinates directly and never assigns them to cells. It also means the representation is not committed to the cell as the unit of analysis, which is what allows the same encoding to serve questions at niche and tissue scale. The honest qualification is that the problem is relocated rather than solved: anything genuinely requiring cell boundaries, such as counting cells of a type, still needs them from somewhere, and Laminar moves that requirement from the encoding step to the query step.

**Key points:** the measurement is per-transcript points, not per-cell expression; segmentation is required to build a cell-by-gene matrix but boundaries are inferred from nuclei with an assumed radius; spillover creates expression that does not exist and does so between adjacent cells, manufacturing apparent interaction; dense tissue is both the hardest case and the most interesting; dropping it removes the error upstream and frees the unit of analysis; the problem is relocated to the query, not eliminated.

</details>

**Q2.** What is a tissue embedding field, and what does "choose the scale at query time" mean?

<details>
<summary>Show answer & key points</summary>

**Answer.** A tissue embedding field is one unit-length vector per measured transcript, so instead of a table of units the model outputs a vector at every measured point in the tissue. A region is then represented by summing the vectors of the transcripts it contains and normalising once. Choosing the scale at query time means the tissue is encoded a single time and any spatial scale is obtained afterwards by pooling a different subset of the same field: a cell, a fifty-micrometre niche, a pathologist-drawn region and a whole tissue core are all sums over different subsets, with no re-encoding and no retraining. Three consequences follow. Scale becomes a query rather than a training decision, so a model is no longer committed to the unit it was trained on, which matters because a model trained on cells cannot otherwise answer a question about tissue cores. Asking a new question at a new scale costs a pooling operation rather than a forward pass, which makes interactive multi-scale analysis cheap. And regions need not be cells or even convex, since any set of transcripts has an embedding, including an irregular annotation or a ring around a vessel. The cost is that summation is permutation-invariant and additive, so it discards the internal spatial arrangement of a region, and two regions containing the same transcripts in different arrangements pool identically. The model compensates by baking local context into each transcript's vector during encoding, so that the same gene has different vectors at a tumour-stroma interface and deep in stroma; arrangement is therefore captured inside the field rather than by the pooling, which is why dumb pooling is adequate only because the encoder is not.

**Key points:** one unit-length vector per transcript, a field rather than a table; a region is the normalised sum of its transcripts' vectors; encode once, pool for any scale, with cell, niche, annotation and core as subsets; scale becomes a query not a training commitment; pooling is cheap and regions need not be cells or convex; additive pooling discards arrangement, compensated by context-aware per-transcript vectors.

</details>

**Q3.** Explain JEPA here and why an anti-collapse term is necessary.

<details>
<summary>Show answer & key points</summary>

**Answer.** A joint-embedding predictive architecture predicts the embedding of a masked region rather than reconstructing the masked input itself, with the target supplied by a slowly updated copy of the encoder maintained as an exponential moving average, so the prediction happens in representation space rather than in data space. That choice is well motivated for this data. Reconstructing masked transcripts would require predicting exactly which molecules were detected and where, and detection is stochastic, since whether any given messenger RNA is captured and called is partly chance, so a reconstruction objective would spend capacity modelling detection noise. Predicting in embedding space instead lets the model predict the character of the masked region, meaning what kind of tissue it is, without committing to which individual dots appear in it. The difficulty this creates is that prediction in embedding space has a trivial solution: if the encoder outputs the same vector everywhere, prediction becomes perfect and the representation is worthless. This is representation collapse, and it is the characteristic risk of every non-contrastive joint-embedding method, since nothing in the prediction loss itself rewards the embeddings for being different from one another. Laminar counters it in three ways: an explicit anti-collapse term keeping the embedding distribution spread, a loss predicting relative gene abundances so each embedding must retain information about which genes are present, and prediction targets at multiple physical scales so the representation must be informative simultaneously at several scales. A useful check that collapse did not occur is the effective dimensionality or rank of the embeddings, together with performance on tasks requiring fine distinctions, since a collapsed field would still produce smooth, regionally structured and visually convincing tissue maps while failing cell-type identification.

**Key points:** JEPA predicts embeddings of masked regions against an EMA target encoder, not reconstructed data; reconstruction would waste capacity on stochastic detection noise, whereas embedding-space prediction captures regional character; collapse is the trivial solution of a constant embedding and is the generic risk of non-contrastive methods; the three defences, anti-collapse term, gene-abundance loss, multi-scale targets; the diagnostic, effective dimensionality plus fine-grained tasks, since collapsed fields still look good as maps.

</details>

**Q4.** Why is the quadtree there, and what does it cost?

<details>
<summary>Show answer & key points</summary>

**Answer.** It exists to make long-range context affordable. Full attention over the transcripts in a section costs time quadratic in their number, and that number is in the tens of millions, so global attention is not merely expensive but impossible. The quadtree recursively compresses regions into a fixed number of tokens regardless of how many transcripts they contain, and attention is applied between neighbouring tiles at each level of the hierarchy rather than globally, which makes the total cost linear in transcript count. Combined with the local stage, a radius-capped nearest-neighbour graph over transcripts processed by graph attention layers, and a cross-attention readout returning multi-scale context to each transcript, the result is that every transcript's final vector carries information from short, medium and long ranges. The cost is that long-range information is compressed rather than represented in full, which the authors state explicitly: a distant structure is visible to a transcript only through summary tokens, so fine detail about what is far away is lost, and interactions spanning a whole section are weakly represented. Context is additionally bounded by the crop the model is run on, so anything outside the crop is invisible regardless of the hierarchy. The general principle this illustrates recurs throughout sequence and spatial modelling: range and resolution trade against one another under a fixed computational budget, and a hierarchical summary is the standard way to buy range at the price of detail, exactly as multiscale contact-map models buy chromosome-scale context by coarsening bins.

**Key points:** full attention is quadratic in tens of millions of transcripts, hence impossible (0); the quadtree gives fixed-size tokens per region and neighbourhood attention between tiles, making cost linear; the three stages combine so each transcript carries short, medium and long-range context; long-range information is compressed, so distant detail is lost and section-wide interactions are weak; context is also bounded by the crop; the general range-versus-resolution trade under fixed budget.

</details>

**Q5.** The region-composition task scores .963 by copying surrounding tissue. How should that change your reading?

<details>
<summary>Show answer & key points</summary>

**Answer.** It means that task largely measures spatial smoothness rather than biological understanding, because a predictor that simply copies the composition of the surrounding tissue already achieves nearly the ceiling, so any model producing locally smooth embeddings will score well and the task cannot discriminate between models that understand the tissue and models that merely interpolate. The correct response is to discount that task when assessing the headline claim and to re-read the aggregate numbers, the mean rank and the Elo rating, as resting on the remaining six tasks. It is not a reason to discard the benchmark, and the fact that the authors identified and reported it themselves should increase rather than decrease confidence in the rest, since a group willing to undermine one of its own results is more likely to have checked the others. The general principle is that every benchmark needs a trivial baseline computed and reported, because without it a reported score cannot be interpreted: this is exactly the role the mean-predictor baseline plays in perturbation prediction, the clinical-variables-only baseline plays in multi-omics survival, and the linear probe on highly variable genes plays for single-cell foundation models, and in each of those areas the trivial baseline turned out to be far stronger than the literature had assumed. The constructive extension here is that the remaining six tasks should each receive the same treatment, so that readers know how much of the cell-type or pathology-region performance is achievable by a nearest-neighbour or smoothness baseline, which would convert the benchmark from a ranking into a statement about how much genuine headroom each task has.

**Key points:** copying neighbours nearly saturates the task, so it measures smoothness and cannot discriminate; discount that task and re-read the aggregates as resting on the other six; self-reported weakness raises rather than lowers trust; every benchmark needs trivial baselines, as with mean predictors, clinical-only models and linear probes; the extension is to compute trivial baselines for all seven tasks to reveal real headroom.

</details>

**Q6.** Swapping in three other spatial transformers still beats every published method. What does that establish?

<details>
<summary>Show answer & key points</summary>

**Answer.** That the gain comes from the framework rather than from the specific attention module, which is a stronger and more transferable claim than a claim about a particular architectural component. The framework here consists of several decisions taken together: representing the tissue as a per-transcript field rather than as a table of units, training with a multi-scale joint-embedding predictive objective, obtaining regions by pooling rather than by re-encoding, and consuming raw transcripts without segmentation. If three substitutable attention blocks all produce fields rated above every published competitor, then the specific block is not what separates this work from the prior literature, and the comparison is effectively between design philosophies rather than between implementations. That matters for how the result generalises, because an architectural advantage is typically eroded within a year by the next architecture, whereas a framework advantage tells other groups what to do differently. It also strengthens the paper against the usual objection that a new model's gains reflect tuning effort concentrated on its own components, since a result that survives swapping the component cannot be attributed to that component's tuning. The accompanying observation that each ablation lowers the combined score tells you the components are contributing rather than redundant, so the framework is not a single idea with decoration around it. The appropriate scepticism is that all three substituted blocks are still spatial transformers, so what has been shown is robustness within a family rather than independence of architecture altogether, and a genuinely different encoder, for example a purely convolutional one, would be a stronger test.

**Key points:** the gain is attributable to the framework, named as field representation, multi-scale JEPA, pooling-based querying and segmentation-free input; framework claims transfer better and age better than architecture claims; it defends against the tuning-effort objection, since the result survives component swaps; the ablations show components contribute rather than being redundant; the caveat that all three substitutes are spatial transformers, so robustness is within a family.

</details>

**Q7.** Frozen transfer only. Is that a strength or a weakness?

<details>
<summary>Show answer & key points</summary>

**Answer.** Both, for different claims, and the distinction is the point. It is a strength for the claim the paper actually makes, which concerns the quality of the representation rather than the capability of the architecture. Freezing the encoder and training only a light head on top means that whatever the head achieves must already be present in the embeddings, so a good result demonstrates that the information is in the field rather than that the architecture can be optimised to the task, and it makes the comparison against other pretrained models like-for-like, since all are evaluated as representations. It is a weakness as a guide to practical deployment, because users will fine-tune, and relative performance under fine-tuning can differ substantially from relative performance frozen: a competitor with a weaker frozen representation but a more adaptable architecture could overtake Laminar once both are fine-tuned, and nothing in the reported evaluation rules that out. The authors note this limitation themselves. There is also a subtler asymmetry worth raising: frozen evaluation favours models whose pretraining objective happens to align with the evaluation tasks, so part of the ranking may reflect objective-task alignment rather than representation quality in any general sense. The complete evaluation would report both protocols, frozen and fine-tuned, for every model, since the gap between them is itself informative, indicating how much task-specific information the pretraining failed to capture. In the absence of that, the defensible conclusion is narrow but real: as a frozen, general-purpose, multi-scale representation of imaging-based spatial tissue, this is the best available, and nothing has been shown about fine-tuned performance.

**Key points:** frozen transfer is the right protocol for a representation claim, since any result must already be in the embeddings; it makes cross-model comparison like-for-like; it is weak as deployment guidance because fine-tuning can reorder models and adaptability is untested; the authors acknowledge it; frozen evaluation can favour objective-task alignment; the complete answer reports both protocols, with the gap itself informative; states the narrow defensible conclusion.

</details>

**Q8.** Compare Laminar with the other 2026 spatial foundation models on the unit-of-analysis axis.

<details>
<summary>Show answer & key points</summary>

**Answer.** They differ principally in what they treat as the atom of the representation, and that choice determines what each can be asked. Laminar takes the transcript, the thing actually measured, so it needs no segmentation and lets scale be chosen at query time by pooling; its risk is that additive pooling discards arrangement, mitigated by context-aware transcript vectors. spaGFM takes the cell and its neighbourhood, serialising neighbourhoods by random walks so that a graph becomes a sequence consumable by a transformer, which buys atlas-scale training but commits to cells and therefore inherits segmentation error. NexuST interleaves gene-level and cell-level modelling so that the two refine one another during pretraining, which addresses the observation that cell-intrinsic expression remains highly informative even for spatial tasks, but again presupposes cells. STORM takes the spot together with its matched histology image, so its atom is multimodal and it can exploit morphology, which none of the transcript-only models can, at the cost of requiring paired data and of spot-level rather than molecular resolution. The organising question is therefore whether the unit is given by the measurement, as for Laminar, or imposed by processing, as for the others, and the practical consequence is that a question posed at a scale other than the model's native unit requires re-encoding for the cell-based and spot-based models but only pooling for Laminar. A fair caveat is that most downstream biology is still phrased in terms of cells, so a cell-native model's commitment is not obviously wrong, and NexuST's finding that an expression-only baseline remains strong suggests the field has not yet established how much spatial context adds at all.

**Key points:** the atom determines what can be asked; Laminar's transcript atom needs no segmentation and gives query-time scale, risking loss of arrangement; spaGFM's random-walk serialised cell neighbourhoods buy scale but inherit segmentation; NexuST interleaves gene and cell levels but presupposes cells; STORM's atom is spot plus histology, exploiting morphology at the cost of paired data and coarser resolution; the organising question of measured versus imposed units, and the caveat that biology is phrased in cells and spatial context's value is unsettled.

</details>

**Q9.** Design the study that would convince you a tissue embedding field is the right representation.

<details>
<summary>Show answer & key points</summary>

**Answer.** I would test the three claims separately: that the per-transcript field is better than per-cell representations, that query-time pooling genuinely serves multiple scales, and that segmentation-free input is the source of the advantage. For the first, train the same architecture and objective on cell-level inputs derived by standard segmentation from the identical sections, and compare frozen transfer on identical tasks, which isolates the representational unit from everything else. For the second, evaluate at scales deliberately absent from training supervision, including an intermediate scale no task used, and compare against models that must re-encode, reporting both accuracy and cost; the claim is only supported if performance is preserved at scales the model was never asked about. For the third, run the segmentation-free model against the same model given segmentation-derived cell assignments, stratified by local cell density, since the prediction is that the advantage grows in dense tissue where segmentation fails, and a uniform advantage across densities would suggest something other than segmentation is responsible. Throughout, every task needs a trivial baseline, a nearest-neighbour or smoothness predictor, reported alongside, so that headroom is visible, after the region-composition lesson. I would add a held-out platform with different detection chemistry and a held-out organ to test generalisation beyond the thirteen organs pretrained on, and report both frozen and fine-tuned protocols so the gap between them is visible. Finally, the tissue-core tasks should be repeated on a public cohort, since the meningioma data is in-house and unreleased and those are the clinically consequential results. The outcome that would convince me is a dense-tissue-concentrated advantage over the segmentation-matched control, preserved at an unsupervised intermediate scale, on a held-out platform, with trivial baselines showing real headroom.

**Key points:** separate the three claims, field versus cells, query-time pooling, segmentation-free input; a segmentation-matched control trained identically isolates the unit; evaluate at scales absent from supervision, reporting accuracy and cost against re-encoding models; stratify by cell density, since the advantage should concentrate where segmentation fails; trivial baselines on every task after the composition lesson; held-out platform and organ, both protocols reported, public cohort for the clinical tasks; states the convincing outcome.

</details>

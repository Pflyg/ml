# NicheCompass: Interpretable Niche Embeddings from Communication Programs

**Paper:** "Quantitative characterization of cell niches in spatially resolved omics data" (NicheCompass), *Nature Genetics* 57:897–909 (2025). Name expands to *Niche Identification based on Cellular grapH Embeddings of COMmunication Programs Aligned across Spatial Samples*.
**Lecture link:** Spatial transcriptomics, GNNs. Read with [the GNN primer](papers/gnn-primer.md); compare [spaGCN](papers/spagcn.md), [SpatialGlue](papers/spatialglue.md), [Garfield](papers/garfield.md), [Laminar](papers/laminar.md), [spaGFM](papers/spagfm.md), [scVI](papers/scvi.md) (the VAE backbone).
**Keywords:** graph variational autoencoder, cell niche, cell-cell communication, ligand-receptor, spatial gene program, interpretable latent space, neighbourhood versus self component, graph decoder, adjacency reconstruction, gene program pruning, sparsity regularisation, multimodal, spatial atlas, reference querying

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Input graph** | A **spatial neighbourhood graph**: nodes are **cells or spots**, edges indicate **spatial proximity** |
> | **Node features** | An omics feature vector — gene expression, or **paired expression and chromatin accessibility** in multimodal data — plus **covariates** such as sample, to account for confounders |
> | **Encoder** | A **graph neural network** encoder into a latent space |
> | **The interpretability device** | Each latent dimension is incentivised to represent the activity of a **spatial gene program**, defined from prior knowledge of **inter- and intracellular interaction pathways** — ligand–receptor pairs with downstream regulation, and regulons |
> | **Decoders** | A **graph decoder** reconstructing the **adjacency matrix**, plus **omics decoders** reconstructing the node's expression and accessibility |
> | **The key asymmetry** | A **ligand**-encoding gene is reconstructed **in the neighbourhood**; its **receptor** and **target** genes are reconstructed **in the node** |
> | **Regularisation** | **Pruning** to remove redundant programs; **selective sparsity** regularisation within programs |
> | **Scale** | Spatial atlases across **millions of cells**, across technologies |

> **TL;DR.** Most spatial methods find niches by clustering cells on expression or histology, which tells you *that* a region is distinct without saying *why*. NicheCompass builds the explanation into the latent space: **each dimension is a communication programme**, so a niche is described by the signalling events that define it rather than by an uninterpretable embedding coordinate. The architectural device that makes this work is the **neighbourhood/self asymmetry** — a ligand must be reconstructed from the *neighbours*, its receptor from the *cell itself* — which encodes the direction of signalling into the loss.

> **🧭 HOW TO USE THIS.** The clearest example on the site of **building interpretability into an architecture** rather than attributing after the fact. Be ready to (i) explain the graph-VAE setup and what each decoder does, (ii) explain the ligand/receptor asymmetry and why it encodes signalling direction, (iii) say what prior knowledge buys and what it forecloses, and (iv) distinguish this from post-hoc interpretation.

---

## 0. What a niche is, and why clustering is not enough

🧮 **Definition.** A **niche** is a community of spatially co-located cells with coordinated function — small, diverse building blocks of tissue, shaped by the interactions among the cells in them.

🧮 **How niches were previously identified**, and the limitation that follows: by grouping cells on **histology** or on **gene-expression similarity**, optionally with spatial smoothing. That produces regions, and the regions may be correct — but the output is a **label**, and interpreting it requires a separate post-hoc step: take the cluster, run differential expression, inspect the gene list, guess what is happening.

⚖️ **The problem with post-hoc interpretation, stated generally.** It is a **different analysis from the one that produced the result**, so nothing guarantees the explanation corresponds to what the model used. This is the same **attribution-is-not-function** caution that applies to attention maps and gradient attributions throughout the site. **An architecture whose dimensions are interpretable by construction avoids the gap entirely**, because there is nothing to attribute — the model's own parameters are the explanation.

---

## 1. The architecture

🧮 **It is a graph variational autoencoder**, so it combines two things the site covers separately: the VAE structure of [scVI](papers/scvi.md) and message passing over a graph ([the primer](papers/gnn-primer.md)).

| Component | What it does |
|---|---|
| **Graph construction** | Nodes = cells or spots; edges = spatial proximity. **This is a constructed graph**, so the proximity threshold is a modelling choice |
| **Node features** | Expression, or expression **plus chromatin accessibility**; **covariates such as sample** are supplied to absorb batch effects |
| **GNN encoder** | Message passing aggregates each cell's own profile with its neighbours', producing a latent vector |
| **Latent space** | Each dimension incentivised to correspond to a **spatial gene program** |
| **Graph decoder** | Reconstructs the **adjacency matrix** — i.e. predicts which cells were neighbours |
| **Omics decoders** | Reconstruct the node's own expression and accessibility counts |

🧮 **Why reconstruct the adjacency matrix at all?** It forces the latent space to retain **spatial information**. Without it, the model could satisfy the omics decoders using expression alone and ignore the graph entirely — which is exactly the failure that [NexuST](papers/nexust.md)'s expression-only baseline exposes in spatial models generally. **The graph decoder is the term that makes the embedding genuinely spatial.**

---

## 2. The neighbourhood/self asymmetry — the central idea

🧮 **The construction.** For a given communication programme:

| Gene class | Reconstructed where | Why |
|---|---|---|
| **Ligand**-encoding gene | In the **neighbourhood** | A ligand acts on *other* cells, so its relevance to this cell is that **neighbours** express it |
| **Receptor**-encoding gene | In the **node** | The receiving cell must express the receptor |
| **Target** genes (downstream) | In the **node** | The response happens in the receiving cell |

⚖️ **Why this is more than bookkeeping.** It encodes the **direction of signalling into the loss function**. A programme is only satisfied when the ligand is present in the surroundings *and* the receptor and downstream targets are present in the cell — which is precisely the condition for that signalling event to be occurring. **So a high activity on that latent dimension is evidence of a specific, directional, mechanistic event**, not merely of co-occurrence.

🧮 **Contrast with correlative cell–cell communication inference.** Standard approaches score a ligand–receptor pair by co-expression between cell groups, which cannot distinguish genuine signalling from two cell types that merely co-occur. **Requiring the ligand in the neighbourhood and the response in the cell is a stronger condition**, though still observational: it remains consistent with correlation, and demonstrating that the signalling actually occurs requires perturbation.

---

## 3. Prior knowledge: what it buys and forecloses

🧮 **What is supplied.** Programmes are defined from existing knowledge of **inter- and intracellular interaction pathways** — ligand–receptor pairs together with downstream regulation, and **regulons**.

| Buys | Forecloses |
|---|---|
| **Interpretability by construction** — each dimension has a name before training | **A closed vocabulary**: a signalling mechanism not in the database cannot be represented as a named programme |
| Biologically plausible structure, which regularises a very underdetermined problem | **Literature bias**: well-studied pathways have better-curated programmes, so they are favoured |
| Comparability across datasets, since programmes mean the same thing everywhere | Programmes inherit the database's errors |

⚖️ **The paper's partial answer** is that it can also learn **novel spatially variable gene programs** alongside the knowledge-derived ones, which recovers some open-endedness. **The honest framing is a hybrid**: a mostly closed vocabulary with a learned extension, which is a reasonable position but should not be described as unbiased discovery. **This is the same closed-versus-open vocabulary tension as the [cCRE registry](papers/encode-ccres.md), [Decima](papers/decima.md)'s fixed contexts, and marker panels in [VirTues](papers/virtues.md).**

🧮 **Redundancy and sparsity.** Knowledge-derived programmes **overlap heavily** — pathway databases share genes, so many programmes would be near-duplicates. The model therefore **prunes** to prioritise informative programmes and applies **selective sparsity regularisation** within programmes. **Without this the latent space would be highly redundant and the "each dimension is a programme" claim would be hollow**, since many dimensions would mean the same thing.

---

## 4. Limitations

- **The spatial graph is constructed**, so the proximity threshold sets the definition of "neighbourhood" and results should be shown stable across it.
- **The programme vocabulary is largely closed** and literature-biased, mitigated but not removed by learned programmes.
- **Still observational**: satisfying a communication programme's conditions is evidence of signalling, not proof; perturbation is needed.
- **Segmentation is presupposed**, since nodes are cells ([the segmentation challenge](papers/cell-segmentation.md)).
- **Message-passing depth limits context** to a few hops ([the primer](papers/gnn-primer.md)), so large-scale organisation is reached only indirectly.
- **An expression-only baseline** is the control that establishes how much the spatial component adds.
- **Programme activity is a model quantity**, so a "niche defined by programme X" claim needs orthogonal support.

---

## Understanding questions

**Q1.** What is a niche, and why is clustering an insufficient way to find one?

<details>
<summary>Show answer & key points</summary>

**Answer.** A niche is a community of spatially co-located cells with coordinated function, a small and diverse building block of tissue whose character is shaped by the interactions among the cells composing it. Previous approaches identified niches by grouping cells on histological appearance or on gene-expression similarity, sometimes with spatial smoothing, which does produce regions and those regions may be correct. The insufficiency is that the output is a label: knowing that a region is distinct does not say why it is distinct, and interpreting it requires a separate post-hoc analysis in which the cluster is taken, differential expression is run against other clusters, the resulting gene list is inspected and a mechanism is guessed. That post-hoc step is a different analysis from the one that produced the clustering, so nothing guarantees the explanation corresponds to anything the model actually used, which is the same attribution-is-not-function caution that applies to attention maps and gradient-based attributions elsewhere. There is a further and more specific limitation: clustering on expression similarity identifies regions whose cells are similar, whereas a niche is defined by interaction, and cells that interact need not be similar. An interface where two different cell types signal to one another is a niche in the functional sense while being heterogeneous in expression, so similarity-based grouping may split it rather than find it. An architecture whose latent dimensions are interpretable by construction avoids the attribution gap entirely, because the model's own parameters constitute the explanation rather than requiring one to be reconstructed afterwards.

**Key points:** defines a niche as spatially co-located cells with coordinated function shaped by their interactions; prior methods cluster on histology or expression similarity and output a label; interpretation then requires a separate post-hoc differential-expression step whose explanation need not match what the model used, the attribution-is-not-function gap; a further limitation is that similarity-based clustering finds similar cells while niches are defined by interaction, so heterogeneous interfaces may be split; built-in interpretability removes the attribution gap since parameters are the explanation.

</details>

**Q2.** Describe the architecture and say what each decoder contributes.

<details>
<summary>Show answer & key points</summary>

**Answer.** It is a graph variational autoencoder operating on a spatial neighbourhood graph whose nodes are cells or spots and whose edges indicate spatial proximity. Each node carries an omics feature vector, gene expression alone or paired expression and chromatin accessibility in multimodal data, together with covariates such as sample identity that allow confounders to be absorbed rather than entering the latent space. A graph neural network encoder performs message passing so that each cell's latent representation aggregates its own profile with its neighbours', and the latent space is structured so that each dimension corresponds to the activity of a spatial gene program. There are then two kinds of decoder with distinct roles. The omics decoders reconstruct the node's own expression and accessibility counts, which is the usual autoencoder objective ensuring the latent representation retains the molecular content of the cell. The graph decoder reconstructs the adjacency matrix, predicting which cells were neighbours, and this is the term that makes the embedding genuinely spatial: without it the model could satisfy the omics decoders using expression alone and effectively ignore the graph, which is exactly the failure that expression-only baselines expose in spatial models generally, where cell type predicts region identity without any spatial information being used. Requiring the latent space to support reconstruction of the graph forces it to retain information about spatial arrangement rather than only about molecular content, so the two decoders together enforce that the representation is about cells in positions rather than cells alone.

**Key points:** a graph VAE on a spatial proximity graph with cells or spots as nodes; node features are expression or paired expression and accessibility plus covariates absorbing confounders; a GNN encoder aggregates self and neighbours into a latent space whose dimensions are gene-program activities; omics decoders reconstruct the node's own counts, the usual autoencoder term; the graph decoder reconstructs adjacency, which forces spatial information to be retained and prevents the expression-only shortcut that spatial baselines expose.

</details>

**Q3.** Explain the ligand/receptor asymmetry and why it matters.

<details>
<summary>Show answer & key points</summary>

**Answer.** Within a communication programme, genes are reconstructed in different places according to their role in signalling. A ligand-encoding gene is reconstructed in the neighbourhood, because a ligand acts on other cells, so what matters for a given cell is that its neighbours express it. The corresponding receptor-encoding gene and the downstream target genes are reconstructed in the node itself, because the receiving cell must express the receptor and because the transcriptional response occurs in that cell. This is more than bookkeeping, because it encodes the direction of signalling into the loss function. A programme's reconstruction objective is satisfied only when the ligand is present in the surroundings and the receptor and its downstream targets are present in the cell, which is precisely the configuration that would obtain if that signalling event were occurring. High activity on the corresponding latent dimension is therefore evidence of a specific, directional, mechanistic event rather than of mere co-occurrence. The contrast with conventional cell-cell communication inference is instructive: standard approaches score a ligand-receptor pair by co-expression between cell groups, which cannot distinguish genuine signalling from two cell types that happen to be present together, since co-expression follows from co-occurrence alone. Requiring the ligand in the neighbourhood and the response in the cell is a materially stronger condition. It remains observational, however, so it is consistent with correlation and does not establish that signalling occurs; demonstrating that requires perturbation, such as blocking the receptor and measuring whether the downstream response disappears.

**Key points:** ligands are reconstructed in the neighbourhood since they act on other cells, while receptors and downstream targets are reconstructed in the node since reception and response occur there; this encodes signalling direction into the loss, so a programme is satisfied only in the configuration implied by that event occurring; high activity is therefore evidence of a directional mechanistic event rather than co-occurrence; conventional co-expression scoring cannot separate signalling from co-occurrence; it remains observational and consistent with correlation, so perturbation such as receptor blockade is needed.

</details>

**Q4.** What does prior-knowledge programme definition buy and foreclose?

<details>
<summary>Show answer & key points</summary>

**Answer.** It buys interpretability by construction, since each latent dimension has a name and a defined gene membership before training begins, so there is no attribution step and the explanation is the model's parameterisation rather than a reconstruction of it. It also supplies biologically plausible structure that regularises what would otherwise be a severely underdetermined problem, and it makes dimensions comparable across datasets because a programme means the same thing everywhere, which is what allows atlases to be aligned and queried. What it forecloses is open-ended discovery, because the programme vocabulary is largely closed: a signalling mechanism absent from the pathway databases cannot be represented as a named programme, so it is either invisible or absorbed into whichever existing programme fits least badly. It also imports literature bias, since well-studied pathways have better-curated ligand-receptor and regulon definitions and will therefore be favoured over poorly characterised ones, which means a finding that well-studied signalling dominates a tissue is partly circular. And programmes inherit whatever errors the source databases contain. The paper's partial answer is that novel spatially variable gene programs can be learned alongside the knowledge-derived ones, which restores some open-endedness, so the honest description is a hybrid with a mostly closed vocabulary and a learned extension. That is a reasonable design but should not be presented as unbiased discovery. The tension is the same closed-versus-open vocabulary trade that recurs with fixed regulatory element registries, fixed cellular contexts in output layers, and fixed marker panels.

**Key points:** buys interpretability without attribution since dimensions are named before training, plausible structure regularising an underdetermined problem, and cross-dataset comparability enabling atlas alignment; forecloses discovery through a closed vocabulary where absent mechanisms are invisible or misassigned, imports literature bias making well-studied-pathway dominance partly circular, and inherits database errors; the learned novel programmes make it a hybrid, reasonable but not unbiased discovery; the recurring closed-versus-open vocabulary trade.

</details>

**Q5.** Why are pruning and sparsity regularisation necessary?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because knowledge-derived programmes overlap heavily, so without intervention the latent space would be highly redundant and the central interpretability claim would be hollow. Pathway databases share genes extensively, since the same ligand or transcription factor participates in many annotated pathways and related pathways are often defined with substantially overlapping membership, so a latent space with one dimension per programme would contain many dimensions that are near-duplicates of one another. If many dimensions mean effectively the same thing, then saying that each dimension represents the activity of a distinct programme is misleading, and a niche described by its top programmes would list several names for one underlying signal, giving an impression of mechanistic richness that the data does not support. Pruning addresses this by removing redundant programmes and prioritising informative ones, so the retained set is closer to a basis than to an arbitrary overlapping collection. Selective sparsity regularisation within programmes addresses a related problem, that a programme defined from a database may include genes that are not actually relevant in the tissue at hand, so encouraging sparsity lets the model use the subset of each programme's genes that carries signal rather than being forced to use all of them. Together these make the interpretability claim defensible rather than nominal. The general lesson is that interpretability by construction is not automatic: a latent space whose dimensions carry names is interpretable only if those dimensions are also distinct and if their named memberships are actually used, which requires explicit regularisation to enforce.

**Key points:** knowledge-derived programmes overlap heavily since databases share genes and related pathways have overlapping membership; without intervention many dimensions would be near-duplicates, making the one-dimension-per-programme claim hollow and inflating apparent mechanistic richness; pruning removes redundancy and prioritises informative programmes, moving toward a basis; sparsity lets a programme use only its tissue-relevant genes rather than all database members; interpretability by construction requires enforced distinctness and actual use of named memberships.

</details>

**Q6.** Why does the graph decoder matter?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because it is the term that forces the latent space to carry spatial information rather than molecular information alone. The omics decoders reconstruct a cell's own expression and accessibility, and a latent representation could satisfy them perfectly while encoding nothing about where the cell is or what surrounds it, since a cell's own profile is sufficient to reconstruct that profile. If the model were trained on the omics objective alone it could therefore ignore the graph entirely and would effectively become a non-spatial autoencoder that happened to have a message-passing encoder. That failure is not hypothetical: expression-only baselines have been shown to perform strongly on tasks described as spatial, because cell type dominates both a cell's expression and the composition of the regions it belongs to, so region identity is largely predictable from the cell's own profile without any spatial reasoning. Requiring the latent space to support reconstruction of the adjacency matrix, meaning to predict which cells were neighbours, makes spatial arrangement something the representation must encode in order to reduce the loss. The practical implication for evaluation is that the relative weighting of the two objectives is a meaningful hyperparameter, since weighting the omics term too heavily reproduces the non-spatial failure while weighting the graph term too heavily could produce a representation that encodes position at the expense of molecular content, and sensitivity to that balance should be reported rather than assumed.

**Key points:** omics decoders can be satisfied by a cell's own profile, so the latent space need encode nothing spatial; without the graph term the model becomes a non-spatial autoencoder with a message-passing encoder; the failure is real, since expression-only baselines perform strongly on supposedly spatial tasks because cell type dominates both expression and region composition; adjacency reconstruction makes spatial arrangement loss-reducing and therefore encoded; the objective weighting is a meaningful hyperparameter whose sensitivity should be reported.

</details>

**Q7.** Compare interpretability-by-construction with post-hoc attribution.

<details>
<summary>Show answer & key points</summary>

**Answer.** Post-hoc attribution takes a trained model whose internal quantities have no assigned meaning and tries to recover an explanation afterwards, whether by gradients, attention weights, or differential expression on resulting clusters. Its weakness is that the explanation is produced by a different analysis from the one that generated the result, so nothing guarantees correspondence between them: attention weights indicate which inputs an aggregator used under its training objective rather than which are causally responsible, and gradient attributions are unreliable where features overlap, as with overlapping sequence motifs. Interpretability by construction instead arranges the architecture so that internal quantities have meaning by design, here by making each latent dimension correspond to a named gene programme with defined membership and a reconstruction rule reflecting signalling direction. There is then nothing to attribute, because the parameters are the explanation. The costs are real and should be stated. The vocabulary of meanings must be fixed in advance, which makes it closed and literature-biased, so mechanisms outside it cannot be expressed. The constraint may reduce raw performance relative to an unconstrained latent space, since the model cannot use representations that do not fit the imposed structure. And the interpretation is only as good as the definitions supplied, so an erroneous pathway annotation yields a confidently mislabelled dimension. The general principle is that these are complementary rather than competing: construction is preferable where a trustworthy vocabulary exists, and attribution remains the only option where it does not, but attribution results should be treated as hypotheses while constructed dimensions can be treated as design.

**Key points:** post-hoc attribution recovers explanations from a different analysis than produced the result, so correspondence is not guaranteed, with attention showing objective-driven use not causation and gradients unreliable under feature overlap; construction assigns meaning by design through named programmes with membership and direction-reflecting reconstruction, leaving nothing to attribute; costs are a closed literature-biased vocabulary, possible performance loss from the constraint, and confident mislabelling from erroneous annotations; they are complementary, with construction preferred where a trustworthy vocabulary exists and attribution yielding hypotheses rather than design.

</details>

**Q8.** What would you check before believing a niche characterisation?

<details>
<summary>Show answer & key points</summary>

**Answer.** Five things. First, stability across graph construction, since the spatial neighbourhood graph is built from a proximity threshold or neighbour count chosen by the analyst, and that choice defines what a neighbourhood is; varying it and showing that the identified niches and their programme activities persist is a cheap check that is seldom reported. Second, an expression-only baseline, since cell type predicts both expression and regional composition, so a niche partition that an expression-only clustering also recovers has not demonstrated that spatial information contributed. Third, the behaviour at interfaces specifically, because message passing with averaging assumes homophily and performs worst where neighbours differ, yet interfaces between compartments are where interactions are most interesting, so performance should be reported separately there rather than pooled. Fourth, orthogonal support for any mechanistic claim, since a programme's activity is a model quantity and the claim that a niche is defined by a particular signalling event is observational; supporting evidence would include protein-level confirmation that the ligand and receptor are present, or ideally a perturbation showing the downstream response depends on the interaction. Fifth, the sensitivity to the programme vocabulary, since a niche characterised by well-studied pathways may reflect curation depth rather than biology, which can be probed by checking whether conclusions survive when heavily curated pathways are removed. A sixth, practical check is replication across samples and technologies, since the method is designed for atlas-scale alignment and a niche that does not reproduce across donors is unlikely to be a tissue-level structure.

**Key points:** stability across the proximity threshold defining neighbourhoods; an expression-only baseline, since cell type predicts regions without spatial reasoning; interface-stratified performance, since homophily-assuming averaging fails exactly where interactions matter; orthogonal support for mechanism, protein-level confirmation or perturbation, since programme activity is a model quantity; sensitivity to vocabulary curation depth by removing heavily curated pathways; replication across samples and technologies given the atlas-scale aim.

</details>

**Q9.** Where does NicheCompass sit among the site's spatial methods?

<details>
<summary>Show answer & key points</summary>

**Answer.** It occupies the interpretability position, which no other spatial method on the site claims. The spatial foundation models differ principally in their unit of analysis and in scale: one embeds individual transcripts and lets region scale be chosen at query time by pooling, avoiding segmentation entirely; another serialises cell neighbourhoods into sequences by random walks so a transformer can be trained at atlas scale; another interleaves gene-level and cell-level modelling; another combines spots with matched histology. All produce representations that are then clustered or probed, so interpretation remains post-hoc. NicheCompass instead constrains the latent space so that its dimensions are named communication programmes, trading representational freedom for the ability to say what a niche is in mechanistic terms. It is also distinctive in modelling direction, since the ligand-in-neighbourhood and receptor-in-node asymmetry encodes which way a signal travels, whereas most spatial representations are symmetric in the sense that they encode what is nearby without distinguishing sender from receiver. Against it, the constrained latent space may be less performant on generic tasks than an unconstrained one, it presupposes segmentation as cell-node methods do, its message-passing encoder has the usual shallow receptive field, and its vocabulary is closed and literature-biased. The useful way to state the comparison is that the foundation models are built to be general-purpose representations evaluated across many tasks, while this is built to answer one question, what signalling defines this niche, and should be compared on that question rather than on general benchmarks.

**Key points:** it occupies the interpretability position, uniquely among the site's spatial methods; the foundation models differ in unit and scale, naming transcript fields with query-time pooling, random-walk serialised cell graphs, interleaved gene-and-cell modelling and spot-plus-histology, all leaving interpretation post-hoc; NicheCompass constrains dimensions to named programmes, trading freedom for mechanistic description; it uniquely models signalling direction via the ligand/receptor asymmetry, where most representations are sender-receiver symmetric; against it, possible performance cost, presupposed segmentation, shallow receptive field and closed vocabulary; compare on its own question, not general benchmarks.

</details>

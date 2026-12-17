# spaGFM: A Scalable Graph Foundation Model for Spatial Transcriptomics

**Paper:** "spaGFM is a scalable graph foundation model for spatial transcriptomics analyses", Research Square preprint, September 2026 (rs.3.rs-11012643). Not yet peer reviewed — check the preprint for exact architecture, walk parameters and benchmark protocol before quoting figures.
**Lecture link:** Spatial transcriptomics. Compare [Laminar](papers/laminar.md), [NexuST](papers/nexust.md), [STORM](papers/storm.md), [Nicheformer](papers/nicheformer.md); for the graph-versus-sequence question compare [GLUE](papers/glue.md) and [GeneTrajectory](papers/genetrajectory.md).
**Keywords:** graph foundation model, spatial transcriptomics, random walk serialisation, neighbourhood reconstruction, message passing, over-smoothing, transformer, tissue context, higher-order spatial context, atlas-scale pretraining, image-based platforms, self-supervised, cell niche

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Input** | A **cellular graph**: cells as nodes with their expression, edges to spatial neighbours |
> | **Key trick** | **Serialise neighbourhoods by random walks** — a walk from a cell produces an ordered sequence of cells, which a transformer can consume directly |
> | **Objective** | **Augmented self-supervised neighbourhood reconstruction**, replacing classical graph message passing |
> | **Pretraining** | **43.9 million cells** from **132 image-based** spatial transcriptomics datasets |
> | **Output** | Representations at **cell and neighbourhood level**, transferable to downstream spatial tasks |
> | **Claim** | Captures **higher-order spatial context** while scaling to atlas size, which message-passing GNNs do not |

> **TL;DR.** Tissue is naturally a graph: cells connected to their spatial neighbours. The standard tool is a message-passing graph neural network, but message passing has two well-known defects that bite exactly here — it **over-smooths** as depth increases, so a deep GNN makes every cell look like the tissue average, and it is **awkward to scale** because neighbourhood expansion explodes. spaGFM's move is to **turn the graph into sequences by random walks** and hand them to a transformer, which has none of those problems and inherits every efficiency trick the sequence-modelling world has built.

> **🧭 HOW TO USE THIS.** The page for **graph versus sequence representation**. Be ready to (i) state the two defects of message passing precisely, (ii) explain what random-walk serialisation preserves and destroys, (iii) say why "higher-order context" is the claim and how you would test it, and (iv) connect it to the general pattern of converting an awkward structure into a sequence so that transformers apply.

---

## 0. The problem, in plain terms

🧮 **Why tissue is a graph and not a sequence or a grid.** A cell's biology depends on its neighbours — a T cell at a tumour margin behaves differently from the same T cell in a lymph node. The natural encoding is a graph: one node per cell, edges to spatially nearby cells, node features being expression. The question is how to learn on it.

🧮 **The standard answer and its two defects.** A message-passing graph neural network updates each node by aggregating its neighbours' features, repeated $L$ times so information travels $L$ hops. Both defects follow from that one mechanism:

| Defect | Mechanism | Consequence here |
|---|---|---|
| **Over-smoothing** | Repeated neighbour averaging is a diffusion process; as $L$ grows, node representations converge toward a common value | A deep GNN makes every cell look like the tissue average — precisely destroying the cell-level distinctions you need. So practical GNNs stay shallow (2–3 layers), which **caps the context radius at 2–3 cells** |
| **Scaling** | The $L$-hop neighbourhood grows combinatorially, so mini-batching requires sampling, and sampled neighbourhoods are inconsistent between epochs | Atlas-scale training is awkward; sampling adds variance |

⚖️ **So the field faces a genuine bind: shallow enough to avoid over-smoothing means a context radius of two or three cells**, which is smaller than a niche, let alone a tissue region. "Higher-order spatial context" is exactly what message passing cannot deliver, and that is the gap spaGFM targets.

## 0b. The move: serialise the graph

🧮 **What random-walk serialisation does.** Start at a cell and take a random walk along the spatial graph. The visited cells, in order, form a **sequence**. Do this many times per cell and you have a corpus of sequences describing the tissue's connectivity, which a transformer consumes exactly as it would consume text.

**What this buys, and each point is a real advantage:**

1. **Range without over-smoothing.** A walk of length 20 reaches far further than three message-passing hops, and attention over the sequence does not average neighbours together, so distant context is *attended to* rather than *diffused in*.
2. **Fixed-size inputs.** Every walk has the same length regardless of local density, so batching is trivial and no neighbourhood sampling variance is introduced.
3. **The whole transformer toolkit transfers** — efficient attention, scaling recipes, masked pretraining — none of which had to be reinvented.
4. **Density is encoded implicitly.** In a dense region, walks revisit the same cells; in a sparse region they wander. The *statistics* of walks carry information about local architecture.

⚖️ **And what it destroys, which an honest account must state.** A walk is **one sample of the neighbourhood**, not the neighbourhood. A single walk sees a thin thread through the tissue, so any one sequence is a biased, incomplete view, and the model must aggregate over many walks to recover the structure. Two further costs: the ordering a walk imposes is **arbitrary** — adjacency is symmetric, sequence is not, so the transformer sees a direction that is not in the biology; and **exact graph structure is not recoverable** from walks, so if a downstream question depends on the precise adjacency (how many cells of type X directly touch this one) the representation answers it only statistically.

🧮 **The generalisable pattern worth naming.** This is the same move as writing a cell as a sentence of ranked gene symbols in [C2S-Scale](papers/c2s-scale.md): take a structure that transformers cannot natively consume, **convert it into a sequence**, and inherit the entire sequence-modelling ecosystem. In both cases the conversion is lossy and the question is whether what is lost matters less than what is gained.

---

## 1. The objective: neighbourhood reconstruction

🧮 **What it asks the model to do.** Rather than passing messages, the model is trained to **reconstruct a cell's neighbourhood** from augmented views — given partial information about a cell and its surroundings, predict what else is there. The "augmented" part means views are perturbed (cells masked, walks truncated or resampled), so the model cannot simply memorise.

⚖️ **Why reconstruction is the natural objective, and where it can mislead.** It is natural because neighbourhood composition is genuinely predictable — tissue is organised, so knowing some of a neighbourhood constrains the rest — and because it requires no labels, which is what permits 43.9 million cells of pretraining. The danger is the one [Laminar](papers/laminar.md)'s benchmark exposed: **a great deal of neighbourhood structure is predictable by smoothness alone**, since tissue is locally homogeneous, so a model can score well on reconstruction by learning "my neighbours resemble me and each other". **The informative test is therefore performance at boundaries and interfaces** — tumour margins, vessel walls, immune infiltration fronts — where smoothness fails and genuine understanding is required. An aggregate reconstruction score pooled over whole sections is dominated by homogeneous interiors and says little.

---

## 2. Scale, and what it is evidence for

🧮 **43.9 million cells, 132 datasets, image-based platforms only.** The restriction to image-based platforms (MERFISH, Xenium, CosMx and relatives) is a real design decision, not an accident: these give single-cell resolution with a targeted gene panel, whereas sequencing-based platforms (Visium) give whole transcriptomes at multi-cell spots. Pretraining across image-based data means **consistent spatial resolution** but a **restricted and platform-dependent gene vocabulary**, since each panel measures a few hundred chosen genes and panels differ between studies.

⚖️ **The panel problem deserves emphasis, because it constrains everything downstream.** If study A measures 300 genes and study B measures a different 400, then a model trained across both must handle a **ragged, non-overlapping feature space**. Whatever solution is adopted — a shared vocabulary over the union, with missingness; projection to a common space; gene-identity embeddings — it introduces an assumption. **A reader should check which was used**, because performance on a new panel depends entirely on it, and a model that implicitly assumes the union vocabulary will degrade on a panel sharing few genes with pretraining.

---

## 3. What to check in the benchmarks

| Task type | What a good result shows | The baseline it must beat |
|---|---|---|
| **Cell-type annotation** | Representation quality at cell level | **Expression-only** classifier ignoring space entirely — the critical control, since [NexuST](papers/nexust.md) reports that cell-intrinsic expression is strongly informative even for spatial tasks |
| **Niche / domain identification** | Captures multicellular organisation | A smoothness baseline (majority label of neighbours) |
| **Cross-platform transfer** | Panel-independence | Performance on a panel sharing few genes with pretraining |
| **Boundary / interface regions** | Genuine spatial understanding | Interior-only performance, for comparison |

⚖️ **The single most important control is the expression-only baseline.** The entire premise of a spatial foundation model is that spatial context adds information beyond a cell's own expression. If an expression-only model matches it on a spatial task, the spatial machinery is not contributing, and this is not hypothetical — it is what a contemporaneous spatial foundation model reports about its own benchmarks.

---

## Limitations

- **Walks sample rather than represent neighbourhoods**, so exact adjacency is not recoverable and the representation answers structural questions only statistically.
- **Arbitrary ordering** is imposed on symmetric relations, so the model sees directionality that is not in the biology.
- **Image-based only**, so transfer to sequencing-based spatial data is untested and the gene vocabulary is panel-restricted.
- **Segmentation is presupposed**, since the nodes are cells — spaGFM inherits every segmentation error that [Laminar](papers/laminar.md) avoids by construction.
- **Reconstruction can be solved by smoothness**, so interface-stratified evaluation is required.
- **Not peer reviewed** at the time of writing.
- **The expression-only baseline** must be reported, or the central premise is untested.

---

## Understanding questions

**Q1.** State the two defects of message passing and why they bite here.

<details>
<summary>Show answer & key points</summary>

**Answer.** A message-passing graph neural network updates each node by aggregating its neighbours' features and repeats this some number of times, so information travels one hop per layer. The first defect is over-smoothing: repeated neighbour averaging is a diffusion process, so as depth increases node representations converge toward a common value and individual cells become indistinguishable. In tissue this is fatal, because the thing being destroyed, cell-level distinction, is exactly what the representation is for, and the standard mitigation of keeping the network shallow at two or three layers caps the context radius at two or three cells, which is smaller than a niche and far smaller than a tissue region. The field is therefore caught in a bind: deep enough for meaningful spatial context means over-smoothed, and shallow enough to preserve distinctions means almost no context. The second defect is scaling: the neighbourhood reachable in a given number of hops grows combinatorially with depth, so mini-batch training requires sampling neighbourhoods, and sampled neighbourhoods differ between epochs, which introduces variance and complicates training at atlas scale. Both defects follow from the single mechanism of iterated local aggregation, which is why changing the aggregation rule does not escape them. Since the stated goal is higher-order spatial context at atlas scale, message passing is precisely the wrong tool, and that is the gap the random-walk approach targets by replacing aggregation with attention over serialised neighbourhoods.

**Key points:** message passing aggregates neighbours iteratively, one hop per layer; over-smoothing is diffusion toward a common value, destroying the cell-level distinctions the representation exists for; the mitigation of shallow networks caps context at two or three cells, smaller than a niche; the bind between depth and distinction; combinatorial neighbourhood growth forces sampling, adding variance and complicating scale; both follow from iterated local aggregation, so they are not fixed by changing the aggregation rule.

</details>

**Q2.** What does random-walk serialisation preserve and destroy?

<details>
<summary>Show answer & key points</summary>

**Answer.** It preserves reachability and typical composition while destroying exact structure. A walk starting at a cell and stepping along spatial edges produces an ordered sequence of cells that a transformer can consume directly, and a walk of modest length reaches far further than two or three message-passing hops, with attention over the sequence attending to distant context rather than averaging it in, so range is obtained without over-smoothing. Every walk has the same length regardless of local density, which makes batching trivial and avoids neighbourhood-sampling variance, and the entire transformer toolkit transfers unchanged. Local density is encoded implicitly, since walks in dense regions revisit cells while walks in sparse regions wander, so walk statistics carry architectural information. What is destroyed matters too. A single walk is one sample of a neighbourhood rather than the neighbourhood itself, a thin thread through the tissue, so any individual sequence is a biased and incomplete view and the model must aggregate across many walks to recover structure. The ordering a walk imposes is arbitrary, because spatial adjacency is symmetric while a sequence is not, so the transformer is shown a direction that does not exist in the biology and must learn to be insensitive to it. And exact adjacency is not recoverable from walks, so a question depending on precise structure, such as how many cells of a given type directly touch this one, is answered only statistically. The move is the same one that writes a cell as a sentence of ranked gene symbols: convert an awkward structure into a sequence, inherit the ecosystem, and accept a lossy conversion.

**Key points:** walks give range without over-smoothing, since attention attends rather than averages; fixed-length inputs make batching trivial and remove sampling variance; the transformer toolkit transfers; density is implicit in walk statistics; one walk is a biased thin sample, requiring aggregation; ordering is arbitrary on symmetric adjacency; exact structure is unrecoverable, so structural questions are answered statistically; the same lossy sequence-conversion pattern as cell sentences.

</details>

**Q3.** Why could neighbourhood reconstruction be solved by smoothness, and how would you detect it?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because tissue is locally homogeneous, so a great deal of neighbourhood composition is predictable from the simple rule that a cell's neighbours resemble it and one another. A model trained to reconstruct neighbourhoods can therefore achieve a high score by learning local smoothness alone, without acquiring any representation of tissue architecture, and the score will look impressive because the homogeneous interiors of regions dominate any aggregate computed over whole sections. The detection strategy is to evaluate where smoothness fails. Interfaces are the informative locations: tumour margins, vessel walls, immune infiltration fronts and the boundaries between histological regions, where a cell's neighbours are systematically unlike it and a smoothness predictor must be wrong. Performance should therefore be reported stratified into interior and interface regions, with the interface number being the one that bears on the claim, and compared against an explicit smoothness baseline that simply predicts the local majority or the neighbourhood mean. A second detection route is to compare against an expression-only model that ignores space entirely, since if that matches the spatial model on a supposedly spatial task then the spatial machinery is contributing nothing regardless of how the first baseline comes out. This is the same lesson that a contemporaneous model's own benchmark produced when it reported that one of its multicellular tasks could be largely solved by copying surrounding tissue, and the general principle is that a self-supervised objective is only as meaningful as the trivial solutions it excludes, so every such paper should report what the trivial solution achieves.

**Key points:** tissue is locally homogeneous, so smoothness predicts much of neighbourhood composition; aggregate scores are dominated by homogeneous interiors; interfaces are where smoothness must fail, so stratify interior versus interface and report the interface number; include an explicit smoothness baseline predicting local majority or mean; include an expression-only baseline, which tests the premise independently; connects to the copy-the-surroundings finding and the general principle about trivial solutions.

</details>

**Q4.** What is the panel problem, and why does it constrain everything downstream?

<details>
<summary>Show answer & key points</summary>

**Answer.** Image-based spatial platforms measure a targeted panel of a few hundred chosen genes rather than the whole transcriptome, and panels differ between studies, so pretraining across a hundred and thirty-two datasets means training across a ragged feature space in which different cells have measurements for different, partly non-overlapping gene sets. Some assumption must be introduced to handle this, and the available options each carry a cost. A shared vocabulary over the union of panels requires treating unmeasured genes as missing, and missingness is not random but determined by which panel was used, so the model can learn to identify the study from its missingness pattern, which is a batch effect in disguise. Projecting all panels into a common space requires a mapping that is itself estimated and may not transfer. Using gene-identity embeddings so that a gene is a query rather than a position allows arbitrary panels but requires the embeddings to be informative about genes never seen in training. Whichever is adopted determines behaviour on a new panel, which is the practically important case, since a user's panel will generally not match any pretraining panel exactly, and a model implicitly assuming the union vocabulary will degrade sharply on a panel sharing few genes with pretraining. The right evaluation therefore holds out an entire panel rather than held-out cells from seen panels, and reports performance as a function of overlap between the test panel and the pretraining panels, since that curve is what tells a prospective user whether the model will work for them.

**Key points:** targeted panels of a few hundred genes differ between studies, giving a ragged non-overlapping feature space; union vocabulary creates panel-determined missingness that acts as a batch effect; projection requires an estimated mapping; gene embeddings allow arbitrary panels but must generalise to unseen genes; the choice determines new-panel behaviour, which is the practical case; evaluation should hold out whole panels and report performance against panel overlap.

</details>

**Q5.** spaGFM presupposes segmentation; Laminar does not. What follows?

<details>
<summary>Show answer & key points</summary>

**Answer.** spaGFM inherits every segmentation error, because its nodes are cells and cells are produced by assigning transcripts to inferred boundaries. The errors are not random: boundaries are typically inferred from a nuclear stain with an assumed cytoplasmic extent, and transcripts spilling from one cell to its neighbour create expression that does not exist, systematically between adjacent cells. For a spatial model this is a particularly damaging error, because it makes neighbouring cells look more similar than they are, which manufactures exactly the local correlation that a spatial model is supposed to discover; a model could therefore appear to learn that neighbouring cells are related when it has partly learned the artefact. The problem is worst in dense tissue, which is where the interesting biology is. Laminar avoids this by embedding transcripts directly and never assigning them to cells, so no such error enters upstream of the representation, and it additionally frees the unit of analysis so that scale is chosen by pooling at query time. The qualification is that segmentation-free is not free of consequences: anything genuinely requiring cells, such as counting cells of a type or producing a per-cell annotation to hand a biologist, still needs boundaries from somewhere, so Laminar relocates the requirement to the query rather than eliminating it, and most downstream biology is still phrased in terms of cells. The practical conclusion is that for questions about regions, niches and interfaces a segmentation-free field is the safer representation, while for questions explicitly about cells a cell-based model is answering the question that was asked, and the choice should be made on that basis rather than on benchmark averages.

**Key points:** cell nodes inherit segmentation error, which is systematic rather than random; spillover makes neighbours look similar, manufacturing the very correlation a spatial model should discover; worst in dense tissue where the biology matters; Laminar avoids it upstream and frees the unit of analysis; segmentation-free relocates rather than eliminates the need for cells, and biology is phrased in cells; the practical decision rule by question type rather than benchmark average.

</details>

**Q6.** Why is the expression-only baseline the critical control?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because it tests the premise of the entire enterprise. A spatial foundation model exists on the assumption that a cell's spatial context adds information beyond the cell's own expression profile, and an expression-only model that ignores space entirely measures exactly how much is achievable without that assumption. If the expression-only model matches the spatial model on a task described as spatial, then the spatial machinery contributed nothing to that task, whatever the absolute numbers look like, and no amount of architectural sophistication changes that conclusion. This is not a hypothetical concern: a contemporaneous spatial foundation model reports precisely this, that cell-intrinsic expression remains informative even for spatial tasks as shown by an expression-only principal-component baseline, which is a striking admission from a paper proposing a spatial model. The reason it happens is that cell type dominates expression variance and also dominates spatial organisation, since tissue regions are largely defined by which cell types are present, so predicting a region label from a cell's own expression works well because the cell's type is already most of the answer. The implication for evaluation is that spatial models must be assessed on tasks where context is demonstrably necessary, which means tasks whose labels cannot be predicted from single-cell expression, such as distinguishing the same cell type in two different micro-environments, or predicting a property of a neighbourhood that no constituent cell's profile reveals. Reporting the expression-only number alongside every result converts a ranking into a statement about how much spatial information was actually used.

**Key points:** it tests the premise that context adds beyond a cell's own expression; a match means the spatial machinery contributed nothing regardless of absolute numbers; this is reported by a contemporaneous spatial model via an expression-only PCA baseline; the mechanism is that cell type dominates both expression variance and spatial organisation, so region labels are largely predictable from type; evaluation must use tasks where context is demonstrably necessary, such as the same type in different micro-environments; reporting the baseline converts rankings into statements about information used.

</details>

**Q7.** Compare the sequence-conversion move here with cell sentences.

<details>
<summary>Show answer & key points</summary>

**Answer.** Both take a structure that transformers cannot natively consume and convert it into a sequence so that the entire sequence-modelling ecosystem applies unchanged. A cell is a set of gene-value pairs with no natural order, and writing it as a sentence of gene symbols in rank order of expression makes it text; a tissue is a graph of spatially adjacent cells, and walking it produces ordered sequences of cells. In both cases the gains are the same in kind: an unmodified or near-unmodified transformer can be used, every efficiency and scaling advance transfers for free, and the awkward native structure no longer requires a bespoke architecture. In both cases the conversion is lossy, and the interesting question is whether what is lost matters. For cell sentences the loss is quantitative expression magnitude and the truncated gene tail, with rank order surviving because ranking is depth-invariant. For random walks the loss is exact adjacency and the imposition of an arbitrary direction on symmetric relations, with reachability and typical composition surviving. The structural difference worth noting is that cell sentences are deterministic given a cell, whereas walks are stochastic, so a tissue has one sentence per cell but many walks per cell, which means the walk representation must be aggregated over samples and carries an inherent variance that the sentence representation does not. The general lesson for the course is that the dominant engineering pattern of this period is sequence conversion, and the right critical question for any instance of it is always the same: name precisely what the conversion discards, and give a reason to believe the discarded part does not matter for the intended task.

**Key points:** both convert a non-sequential structure so an unmodified transformer and its ecosystem apply; identifies each native structure, unordered gene sets and spatial graphs; both are lossy, with cell sentences losing magnitude and the tail while ranking survives, and walks losing exact adjacency while imposing arbitrary direction; the structural difference that walks are stochastic and must be aggregated, adding variance; the general critical question of naming what is discarded and justifying it.

</details>

**Q8.** How would you test the "higher-order spatial context" claim directly?

<details>
<summary>Show answer & key points</summary>

**Answer.** By constructing tasks whose answers are determined only by context beyond the two-or-three-cell radius that shallow message passing can reach, since the claim is specifically that longer-range context is captured. One construction uses the same cell type in deliberately different large-scale environments, for example a macrophage in a tumour core versus one in adjacent normal tissue a hundred micrometres away, where the cell's own profile and its immediate neighbours may be similar but the wider context differs, and asks the model to distinguish them. A second uses a property of a region that no individual cell reveals, such as the presence of a structure elsewhere in the field of view. A third varies the distance explicitly, measuring accuracy as a function of how far away the determining information lies, which produces a curve rather than a number and directly exposes the effective context radius; this is the most informative version, because the claim is about range and a range claim deserves a range curve. The necessary comparisons are a shallow message-passing network, representing the method being improved upon, a deep one to show that over-smoothing rather than depth is the limitation, an expression-only baseline to establish that context is needed at all, and a smoothness baseline. Walk length should be ablated, since it is the parameter controlling range, and if performance does not improve with longer walks then the claimed mechanism is not operating. Finally, performance should be reported at interfaces separately, since those are the locations where smoothness fails and genuine context is required.

**Key points:** build tasks whose answers depend only on context beyond the two-or-three-cell radius; same cell type in different large-scale environments; region properties no single cell reveals; vary determining distance explicitly to produce a range curve, the most informative form for a range claim; comparisons against shallow and deep message passing, expression-only and smoothness baselines; ablate walk length as the range parameter; report interface performance separately.

</details>

**Q9.** Is a graph foundation model the right abstraction for tissue at all?

<details>
<summary>Show answer & key points</summary>

**Answer.** It is a defensible abstraction but not obviously the right one, and the case against is worth making properly. In favour: a cell's biology genuinely depends on its neighbours, adjacency is the relation that mediates that dependence through contact signalling and local diffusion, and a graph is the natural encoding of adjacency, so the abstraction matches the mechanism. Against, three points. First, the graph is constructed rather than observed: edges come from a distance threshold or a nearest-neighbour rule chosen by the analyst, so the structure being learned on is partly an artefact of that choice, and results should be shown to be stable across reasonable thresholds. Second, the nodes are also constructed, since cells come from segmentation, so both the vertices and the edges of the supposedly natural structure are inferred, which is the argument for a representation built on transcripts, the things actually measured. Third, adjacency is not the only relevant relation, since diffusible signals act over distances larger than contact and vascular transport acts over longer distances still, so a graph of spatial neighbours encodes one mechanism well and others poorly. The constructive conclusion is that the abstraction should be chosen by the question: for contact-mediated interaction a spatial graph is apt, for gradient-driven processes a field representation is more natural, and for questions about tissue architecture at multiple scales a representation allowing scale to be chosen at query time avoids committing at all. The field has not settled this, which is why several 2026 models with quite different abstractions appeared within months of one another, and that disagreement is itself the most informative fact about the area's maturity.

**Key points:** in favour, adjacency mediates contact signalling and local diffusion, so the abstraction matches the mechanism; against, edges are constructed from analyst-chosen thresholds, requiring stability checks; nodes are constructed too via segmentation, so both vertices and edges are inferred, motivating transcript-level representations; adjacency encodes contact well but diffusible and vascular mechanisms poorly; choose the abstraction by the question, with fields for gradients and query-time scale for architecture; the field's disagreement is itself informative.

</details>

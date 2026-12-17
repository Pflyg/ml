# Garfield: Graph Contrastive Learning for Integration and Niche Transfer

**Paper:** "Graph-based contrastive learning enables unified integration and niche transfer across single-cell and spatial multi-omics" (Garfield — *Graph-based contrastive learning enables Fast single-cell embedding*), *Briefings in Bioinformatics* (2026).
**Lecture link:** Integration, spatial, GNNs. Read with [the GNN primer](papers/gnn-primer.md); compare [GLUE](papers/glue.md), [Harmony](papers/harmony.md), [Seurat WNN](papers/seurat-wnn.md), [SpatialGlue](papers/spatialglue.md), [NicheCompass](papers/nichecompass.md), [GAMMI](papers/gammi.md), [Nicheformer](papers/nicheformer.md).
**Keywords:** graph contrastive learning, variational graph autoencoder, VGAE, geometric deep learning, single-cell and spatial integration, shared embedding space, reference atlas, niche transfer, query mapping, tumour microenvironment, batch correction, positive and negative pairs, augmentation

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Input** | Single-cell and/or spatial omics, **single- or multi-modal**, from **diverse technologies** |
> | **Graph** | **Spatially or molecularly aware** — edges from spatial proximity where coordinates exist, from molecular similarity where they do not |
> | **Method** | **Graph contrastive learning** within a **variational graph autoencoder** framework |
> | **Output** | A **shared embedding space** across technologies |
> | **Use** | Construct and **query spatial reference atlases**; **niche transfer** — carry niche annotations from a reference onto a new query dataset |

> **TL;DR.** Two problems are usually solved separately: **integrating** datasets from different technologies into one space, and **annotating niches** in spatial data. Garfield's observation is that these are the same problem — if you have a shared space, annotating a new sample becomes *querying a reference* rather than re-running an unsupervised analysis. The mechanism is **contrastive learning on a graph**, which sidesteps the question that makes integration hard: it never needs to know which cells correspond across datasets, only which pairs should be **similar**.

> **🧭 HOW TO USE THIS.** The page for **contrastive objectives on graphs** and for the reference-query paradigm. Be ready to (i) explain contrastive learning and what defines its positives and negatives, (ii) say why a flexible graph definition (spatial *or* molecular) is the enabling trick, (iii) explain niche transfer and what can go wrong, and (iv) relate it to other integration methods.

---

## 0. The integration problem and why contrastive learning suits it

🧮 **What integration must achieve.** Datasets from different technologies, donors and batches must land in one space such that **the same biological state from two sources is in the same place**, while **genuinely different states stay apart**.

🧮 **Why this is hard.** There is usually **no ground-truth correspondence** — nobody labelled which cell in dataset A matches which in dataset B. So integration methods must infer correspondence while simultaneously using it.

⚖️ **Contrastive learning's answer, and why it fits.** It never requires correspondence. It requires only a rule saying which pairs should be **close** (positives) and which **apart** (negatives), and then optimises the embedding to satisfy it. **The entire scientific content of a contrastive method is in how it defines positives and negatives** — which is also exactly where contrastive methods fail, as [H&Enium](papers/henium.md) shows when it argues that treating all non-matching single-cell pairs as negatives is wrong because two T cells are genuinely similar.

🧮 **Natural positive pairs in this setting:**

| Positive pair | Rationale |
|---|---|
| A node and an **augmented view** of itself | Standard self-supervision: the same cell under perturbation of its features or neighbourhood |
| A node and its **graph neighbours** | Spatially or molecularly adjacent cells should be similar — **the homophily assumption** |
| The **same cell across modalities**, where paired | Genuine correspondence when it exists |

⚖️ **The homophily assumption is load-bearing and is where to apply pressure.** Treating neighbours as positives is right in a homogeneous region and **wrong at an interface**, where adjacent cells are genuinely different. Since interfaces are where the biology usually is, **a neighbour-as-positive rule actively damages exactly the regions of interest** by pulling distinct cell types together — the same homophily problem the [GNN primer](papers/gnn-primer.md) sets out.

---

## 1. The flexible graph: spatially *or* molecularly aware

🧮 **The enabling trick.** Edges come from **spatial proximity when coordinates exist** and from **molecular similarity when they do not**. That single choice is what lets dissociated single-cell data and spatial data live in one framework: both become graphs, differing only in how their edges were drawn.

⚖️ **What this buys and what it quietly assumes.**

| Buys | Assumes |
|---|---|
| One architecture for both data types; no separate pipelines | That spatial adjacency and molecular similarity are **interchangeable as a notion of "neighbour"** |
| Spatial data can be a **reference** for non-spatial queries, which is the basis of niche transfer | That a cell's molecular neighbours stand in for the spatial neighbours it would have had |

🧮 **That assumption is the method's strongest claim and deserves scrutiny.** A cell's molecular neighbours are cells *like it*; its spatial neighbours are cells *near it*, which in tissue are often of different types. **The two graphs encode different relations**, so a model trained to treat them equivalently may transfer the wrong structure. **The informative test is whether niche transfer works onto spatial queries where the true niche is known**, rather than only onto dissociated data where it cannot be checked.

---

## 2. Niche transfer

🧮 **What it is.** Build a reference atlas with annotated niches, embed a new dataset into the same space, and **carry the annotations across by proximity in that space** — the spatial analogue of reference-based cell-type annotation.

⚖️ **Why this is attractive.** Unsupervised niche identification gives clusters that must be interpreted afresh for every dataset, with no guarantee that cluster 3 here means what cluster 3 meant there. **Transfer makes niche labels comparable across studies**, which is a precondition for any meta-analysis.

🧮 **The three failure modes, which must be stated.**

| Failure | Mechanism |
|---|---|
| **Novel niches are mislabelled** | A query containing a niche absent from the reference gets the nearest available label rather than "unknown" — so transfer **cannot discover**, only recognise |
| **Reference bias propagates** | Whatever the reference's annotation got wrong is now applied at scale, with the appearance of consistency |
| **Confident wrong labels** | Nearest-neighbour transfer always returns an answer, so **calibration matters more than accuracy**: a label with no uncertainty attached cannot be checked |

⚖️ **This is the closed-vocabulary problem again**, in a third guise: the reference's niche set is an enumeration, and a query niche outside it cannot be represented. **The mitigation is an explicit "unassigned" option with a calibrated threshold**, and whether such a mechanism exists is the first thing to check.

---

## 3. Limitations

- **Homophily assumption** in neighbour-as-positive pairing damages interfaces, where the biology is.
- **Spatial and molecular graphs encode different relations**, yet are treated as interchangeable.
- **Transfer cannot discover**: novel niches are assigned existing labels unless an unassigned option exists.
- **Reference quality is a ceiling**, and its errors propagate at scale.
- **Graph construction choices** (neighbour count, threshold) set the result and need sensitivity reporting.
- **An expression-only baseline** is required to show spatial structure contributes.
- **Segmentation is presupposed** for spatial data with cell-level nodes.

---

## Understanding questions

**Q1.** Why does contrastive learning suit integration?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because it sidesteps the difficulty that makes integration hard, namely the absence of ground-truth correspondence. Integration must place the same biological state from different technologies, donors and batches at the same location in a shared space while keeping genuinely different states apart, but nobody has labelled which cell in one dataset corresponds to which in another, so a method must infer correspondence while simultaneously relying on it. Contrastive learning never requires correspondence. It requires only a rule stating which pairs should be close, the positives, and which should be apart, the negatives, and then optimises the embedding to satisfy that rule. The entire scientific content of a contrastive method therefore lies in how positives and negatives are defined, which is also precisely where such methods fail. Natural positives in this setting are a node together with an augmented view of itself, which is standard self-supervision applying perturbations to features or to the neighbourhood; a node together with its graph neighbours, which encodes the assumption that adjacent cells are similar; and the same cell across modalities where genuine pairing exists. The negatives are typically everything else in the batch, and that is the dangerous default, since in single-cell data two cells of the same type from different samples are genuinely similar and pushing them apart teaches the model something false, which is exactly the criticism levelled at one-hot contrastive targets in histology-expression alignment. A well-designed method therefore needs either soft targets or a negative-selection rule that avoids treating biologically similar cells as negatives.

**Key points:** integration lacks ground-truth correspondence, which must be inferred while being used; contrastive learning needs only a positive and negative rule, not correspondence; the scientific content lies entirely in that rule, which is also the failure point; names the natural positives, augmented self-views, graph neighbours encoding similarity, and genuine cross-modal pairs; batch-default negatives are dangerous since same-type cells from different samples are genuinely similar, as the one-hot contrastive critique shows; soft targets or negative selection are needed.

</details>

**Q2.** Why is the flexible graph definition the enabling trick, and what does it assume?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because it allows dissociated single-cell data and spatial data to be handled by one architecture: edges are drawn from spatial proximity where coordinates exist and from molecular similarity where they do not, so both data types become graphs differing only in how their edges were defined. That is what permits a shared embedding space spanning technologies, and in particular what allows spatial data to serve as a reference for non-spatial queries, which is the basis of niche transfer. The assumption it embeds is that spatial adjacency and molecular similarity are interchangeable as a notion of neighbourhood, and that assumption is the method's strongest claim rather than a technical detail. A cell's molecular neighbours are cells like it, selected by similarity of expression, whereas a cell's spatial neighbours are cells near it, which in real tissue are frequently of different types, since tissue is built from juxtaposed populations rather than from homogeneous blocks. The two graphs therefore encode different relations, one of resemblance and one of adjacency, and a model trained to treat them equivalently may transfer the wrong structure from reference to query. The informative test is whether niche transfer succeeds on spatial queries where the true niche is independently known, rather than only on dissociated data where no ground truth exists and the transferred labels cannot be checked. A secondary check is whether performance degrades as the reference and query graphs are built in increasingly different ways, which would expose the degree of dependence on the interchangeability assumption.

**Key points:** edges from spatial proximity where coordinates exist and from molecular similarity otherwise, making both data types graphs and enabling one architecture and a shared space; it permits spatial references for non-spatial queries, the basis of niche transfer; the assumption is interchangeability of adjacency and similarity as neighbourhood; molecular neighbours resemble each other while spatial neighbours are often different types, since tissue juxtaposes populations; the two graphs encode different relations, so wrong structure may transfer; test on spatial queries with known niches, and probe sensitivity to differing graph constructions.

</details>

**Q3.** What is niche transfer and what are its failure modes?

<details>
<summary>Show answer & key points</summary>

**Answer.** Niche transfer builds a reference atlas with annotated niches, embeds a new dataset into the same space, and carries the annotations across by proximity in that space, making it the spatial analogue of reference-based cell-type annotation. It is attractive because unsupervised niche identification produces clusters that must be interpreted afresh for every dataset with no guarantee that a given cluster means the same thing across studies, whereas transfer makes niche labels comparable, which is a precondition for meta-analysis. Three failure modes follow from its structure. Novel niches are mislabelled, because a query containing a niche absent from the reference receives the nearest available label rather than an indication that it is new, so transfer can recognise but cannot discover, and a genuinely novel microenvironment will be reported as an existing one. Reference bias propagates, so whatever the reference annotation got wrong is now applied at scale and acquires the appearance of consistency across studies, which makes the error harder rather than easier to detect. And labels are confidently wrong, because nearest-neighbour transfer always returns an answer, meaning calibration matters more than accuracy: a transferred label carrying no uncertainty cannot be checked by a downstream user. This is the closed-vocabulary problem in another guise, since the reference's niche set is an enumeration and a query niche outside it has no representation. The mitigation is an explicit unassigned option with a calibrated distance threshold, so that queries far from any reference niche are flagged rather than labelled, and whether such a mechanism exists is the first thing to check.

**Key points:** transfer embeds a query into a reference space and carries annotations by proximity, the spatial analogue of reference-based cell typing; it makes labels comparable across studies, enabling meta-analysis, unlike fresh unsupervised interpretation; novel niches get nearest labels so transfer recognises but cannot discover; reference errors propagate at scale with apparent consistency; nearest-neighbour always answers, so calibration matters more than accuracy; it is the closed-vocabulary problem, mitigated by a calibrated unassigned option.

</details>

**Q4.** Why does the homophily assumption damage interfaces?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because treating a node's graph neighbours as positive pairs instructs the model to make adjacent cells similar in the embedding, which is appropriate within a homogeneous region and actively wrong at an interface, where adjacent cells belong to genuinely different populations. At a tumour margin, an immune infiltration front or the boundary between tissue compartments, a cell's spatial neighbours are frequently of a different type, so a neighbour-as-positive rule pulls distinct cell types together in the embedding and blurs exactly the distinction that defines the interface. Since interfaces are typically where the interesting biology lies, the objective damages the regions of greatest interest while helping in regions that were never difficult. The problem compounds with the message-passing encoder, which averages over neighbours and is itself a homophily-assuming operation, so the architecture and the objective push in the same wrong direction at boundaries. Several responses are available and worth looking for in a paper. Soft or weighted positives, where the strength of the positive relation depends on measured similarity rather than being binary, avoid asserting that every neighbour is equivalent, which is the same correction that soft alignment targets make in contrastive image-expression alignment. Restricting positives to neighbours of the same inferred cell type preserves the spatial signal without forcing cross-type collapse. And evaluation should be stratified into interior and interface regions, with the interface number reported separately, since a pooled metric is dominated by homogeneous interiors and will look fine regardless.

**Key points:** neighbour-as-positive instructs adjacency to imply similarity, right in homogeneous regions and wrong at interfaces where neighbours differ by type; it blurs the distinction defining tumour margins, infiltration fronts and compartment boundaries, damaging the regions of interest while helping easy ones; message-passing averaging is also homophily-assuming, so architecture and objective compound; responses include soft or similarity-weighted positives as in soft contrastive alignment, same-type restriction of positives, and interface-stratified evaluation since pooled metrics are dominated by interiors.

</details>

**Q5.** How does this compare with other integration methods on the site?

<details>
<summary>Show answer & key points</summary>

**Answer.** They differ in what they assume about correspondence and in what they integrate. Harmony-style batch correction operates on an existing embedding and iteratively removes batch-associated variation, assuming that cells of the same type across batches should mix, which is effective and limited to the batch axis. Weighted nearest-neighbour approaches integrate modalities measured on the same cells, so correspondence is given rather than inferred, which makes the problem far easier and restricts applicability to paired data. Graph-linked embedding approaches integrate unpaired modalities by using a knowledge graph relating features across modalities, for instance linking genes to the regulatory regions near them, so correspondence is established at the feature level rather than the cell level. Graph contrastive approaches such as this one require no correspondence at all, only a rule for which pairs should be close, which is the most permissive requirement and is what allows spatial and dissociated data from many technologies to share a space. The cost is that the rule carries the assumptions, principally homophily, and a wrong rule degrades the embedding in ways that are hard to detect. Interpretability also differs: a programme-constrained graph autoencoder yields dimensions with mechanistic names, whereas a contrastive embedding yields coordinates that must be interpreted post hoc. The practical way to choose is by what is available and what is wanted: paired data favours the correspondence-based methods, unpaired multi-modal data favours feature-level graph linking, and heterogeneous technology collections with a reference-query workflow favour the contrastive approach.

**Key points:** Harmony corrects batch on an existing embedding, assuming same types should mix, limited to that axis; WNN integrates paired modalities where correspondence is given, easier but restricted; GLUE-style methods link features across unpaired modalities via a knowledge graph, establishing correspondence at feature level; graph contrastive needs no correspondence, only a closeness rule, which is most permissive and spans technologies; the cost is that the rule carries assumptions, mainly homophily, failing undetectably; interpretability differs from programme-constrained autoencoders; choose by data availability and workflow.

</details>

**Q6.** What does "unified integration and niche transfer" claim, and why are they one problem?

<details>
<summary>Show answer & key points</summary>

**Answer.** The claim is that integrating datasets into a shared space and annotating niches in new data are not two tasks but one, because once a shared space exists annotation becomes querying rather than fresh unsupervised analysis. Conventionally these are separate: an integration method produces a joint embedding so that datasets can be compared, and a niche-identification method clusters spatial data and leaves the resulting clusters to be interpreted, with the interpretation repeated for every new dataset and no guarantee of consistency between them. If instead a reference atlas carries annotated niches and a new sample can be embedded into the same space, then the new sample's niches are read off by proximity to the reference, which makes labels comparable across studies by construction and removes the per-dataset interpretation burden. The unification depends on the shared space actually being shared in the relevant sense, meaning that a cell's position reflects its biological state rather than its dataset of origin, which is the integration problem proper; if residual technology or batch structure remains, a query will sit near reference cells from the most similar technology rather than the most similar biology, and transfer will fail in a way that looks like a biological finding. That dependency is why the two problems are genuinely one rather than merely combinable: the quality of the transfer is a direct function of the quality of the integration, so a transfer result is also an integration test, and reporting transfer accuracy stratified by how different the query technology is from the reference would expose residual structure directly.

**Key points:** the claim is that a shared space turns annotation into querying rather than fresh analysis; conventionally integration and niche identification are separate, with per-dataset interpretation and no cross-study consistency; a reference with annotated niches makes query labels comparable by construction; unification depends on position reflecting biology not dataset of origin, which is the integration problem itself; residual technology structure makes queries match by technology rather than biology, failing in a way resembling a finding; transfer quality is a function of integration quality, so transfer is also an integration test, best reported stratified by technology distance.

</details>

**Q7.** What baselines must this report?

<details>
<summary>Show answer & key points</summary>

**Answer.** Four, given what the method claims. An expression-only or feature-only baseline that ignores the graph entirely, since the premise is that graph structure contributes beyond the cells' own profiles, and spatial models have repeatedly been matched by such baselines because cell type dominates both expression and regional composition; without this number, no claim about the graph's contribution is interpretable. A simpler integration baseline operating on the same data, since well-established batch-correction methods are strong and a new method must show it adds something; comparison only against other graph methods leaves open whether graphs were needed. A nearest-neighbour transfer baseline in a simpler shared space, for the niche-transfer claim specifically, because if transferring labels by proximity in a conventionally integrated embedding works comparably, the contrastive graph machinery is not what is doing the work. And a trivial niche baseline, such as assigning each query cell the most common niche label or the label of the most similar cell type, since niche distributions are typically unbalanced and a majority-class assignment can score surprisingly well on aggregate accuracy. Beyond baselines, three reporting requirements matter: stratification by whether the query technology matches the reference, since that is where transfer should fail; interface-versus-interior stratification, since homophily assumptions break at boundaries; and sensitivity to graph construction parameters, since neighbour counts and thresholds define the result. A method reporting all of these can be judged on its own terms, and one omitting the first cannot be judged at all.

**Key points:** feature-only baseline ignoring the graph, since the premise is that structure adds beyond profiles and spatial models are often matched by such baselines; a conventional integration baseline, since graph-only comparisons leave open whether graphs were needed; nearest-neighbour transfer in a simpler integrated space, testing whether contrastive machinery drives the transfer result; a trivial majority-niche baseline given unbalanced niche distributions; plus stratification by technology match, by interface versus interior, and sensitivity to graph construction parameters.

</details>

**Q8.** Why does calibration matter more than accuracy for transferred labels?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because nearest-neighbour transfer always returns a label, so the method cannot express that a query cell belongs to nothing it has seen, and a user receiving a confident label has no way to tell whether it reflects a genuine match or the least-bad option among irrelevant alternatives. Accuracy measured on queries whose niches are present in the reference says nothing about this, since by construction those queries have correct labels available; the failure occurs precisely on the cases the accuracy metric does not contain. In practice the queries of greatest scientific interest are often those containing something new, a disease-specific microenvironment or a tissue state absent from the reference atlas, so the regime where transfer is least reliable coincides with the regime where it would be most valuable, which is the same structure as imputation being least reliable for unusual biosamples and virtual staining being weakest for markers uncorrelated with the panel. Calibration addresses this by attaching a meaningful confidence to each transferred label, so that a distance-based threshold can flag queries far from any reference niche as unassigned rather than labelling them. Making this usable requires the confidence to be calibrated rather than merely monotone, meaning that labels assigned at a stated confidence are correct at approximately that rate, which must be demonstrated on held-out data including deliberately withheld niches. The practical test is to remove a niche from the reference, transfer onto queries containing it, and check that those cells are flagged rather than confidently mislabelled, which is a positive control the method either passes or fails.

**Key points:** nearest-neighbour always returns a label, so the method cannot say nothing matches, and users cannot distinguish genuine matches from least-bad options; accuracy on queries whose niches exist in the reference omits the failure case by construction; the interesting queries contain novel states, so unreliability coincides with value, paralleling imputation and virtual staining; calibration enables distance-thresholded unassigned flags; confidence must be calibrated not merely monotone, demonstrated on held-out data; the positive control is removing a niche and checking those cells are flagged.

</details>

**Q9.** Design the evaluation that would establish niche transfer.

<details>
<summary>Show answer & key points</summary>

**Answer.** It should test transfer where ground truth exists, test failure where it should fail, and separate the contribution of each component. For the first, transfer onto spatial queries whose niches have been independently annotated, rather than onto dissociated data where transferred labels cannot be checked, and report accuracy stratified by how far the query technology, tissue and donor are from the reference, since those distances are what transfer must survive. For the second, construct held-out-niche experiments in which a niche present in the query is deliberately removed from the reference, and report what fraction of those cells are flagged as unassigned rather than confidently mislabelled, which is the positive control for the method's most important failure mode; report calibration curves showing that stated confidences match observed accuracy. For the third, ablate the components: compare against transfer by nearest neighbour in a conventionally integrated space to test whether the contrastive graph machinery contributes, against a feature-only embedding to test whether the graph contributes at all, and against alternative positive-pair definitions to test whether the homophily assumption helps or hurts, with interface-stratified reporting since that is where it should hurt. Throughout, vary the graph-construction parameters and report sensitivity, since neighbour counts and thresholds define the neighbourhood the whole method rests on. Finally, since the stated application is atlas construction and querying, report whether transferred labels are consistent when the same query is mapped onto two different references, because inconsistency there would show that labels are properties of the reference rather than of the tissue.

**Key points:** transfer onto independently annotated spatial queries rather than uncheckable dissociated data, stratified by technology, tissue and donor distance; held-out-niche positive controls reporting the fraction flagged unassigned, with calibration curves matching stated confidence to accuracy; ablate against conventional-embedding nearest-neighbour transfer, feature-only embeddings and alternative positive definitions with interface stratification; vary graph construction and report sensitivity; check label consistency across two different references, since inconsistency shows labels are reference properties.

</details>

# Graph Neural Networks in Computational Biology: A Primer

**Scope:** The concepts underlying the graph-based methods across this site. Key references include reviews of GNNs for single-cell omics (*Briefings in Bioinformatics* 2025, doi:10.1093/bib/bbaf109) and graph representation learning for biological networks (*WIREs Comput Mol Sci*, 2026).
**Lecture link:** Cross-cutting. The pages that use these ideas: [GraphReg](papers/graphreg.md), [spaGCN](papers/spagcn.md), [spaGFM](papers/spagfm.md), [SpatialGlue](papers/spatialglue.md), [GLUE](papers/glue.md), [GEARS](papers/gears.md), [TxPert](papers/txpert.md), [GRASS-MIL](papers/grass-mil.md), [scPRINT](papers/scprint.md), [GeneTrajectory](papers/genetrajectory.md), [scTree](papers/sctree.md), [DriverOmicsNet](papers/driveromicsnet.md), [Laminar](papers/laminar.md), [NicheCompass](papers/nichecompass.md), [Garfield](papers/garfield.md), [GAMMI](papers/gammi.md).
**Keywords:** graph neural network, message passing, GCN, GAT, GraphSAGE, graph transformer, over-smoothing, over-squashing, Weisfeiler-Leman, expressivity, homophily, heterophily, inductive versus transductive, positional encoding, graph construction, equivariance

> **🔑 THE CORE IDEA**
>
> | | |
> |---|---|
> | **When a graph is the right object** | When the relationships between entities carry information that the entities' own features do not |
> | **The basic operation** | **Message passing**: each node updates its representation by aggregating its neighbours' representations, repeated $L$ times so information travels $L$ hops |
> | **In biology, nodes are** | Cells (spatial or similarity graphs), genes (regulatory or co-expression networks), proteins (interaction networks), tiles (whole-slide images), atoms or residues (molecules), regions (chromatin contacts) |
> | **The three structural limits** | **Over-smoothing**, **over-squashing**, and **expressivity bounded by the Weisfeiler-Leman test** |
> | **The thing most often got wrong** | **The graph is usually constructed, not observed** — so its edges are a modelling choice that determines the result |

> **TL;DR.** Nearly every spatial, network and structure method on this site is a GNN or a response to one. The ideas are few and recur constantly: **message passing**, its **three failure modes**, and the **graph-construction** decision that precedes all of it. Learning them once makes a dozen papers legible — and, more usefully, tells you **what to check** in any paper that says "we built a graph".

> **🧭 HOW TO USE THIS.** Read before any graph-based paper. Be ready to (i) write the message-passing update and name the variants, (ii) explain over-smoothing and over-squashing and distinguish them, (iii) state the Weisfeiler-Leman expressivity bound in plain terms, (iv) say why graph construction is the most consequential and least scrutinised choice.

---

## 1. Message passing

🧮 **The update, in one line.** Each node $v$ has a representation $h_v$. At each layer:

$$h_v^{(\ell+1)} \;=\; \phi\Big(h_v^{(\ell)},\; \bigoplus_{u \in \mathcal{N}(v)} \psi\big(h_u^{(\ell)}, h_v^{(\ell)}, e_{uv}\big)\Big)$$

where $\mathcal{N}(v)$ are $v$'s neighbours, $\psi$ builds a message, $\bigoplus$ is a **permutation-invariant** aggregator (sum, mean, max), and $\phi$ updates. **Permutation invariance is required** because neighbours have no canonical order — this is the graph analogue of a cell being a *set* of genes rather than a sequence ([C2S-Scale](papers/c2s-scale.md)).

🧮 **The main variants, and what each changes.**

| Variant | Aggregation | What it buys | What it costs |
|---|---|---|---|
| **GCN** | Degree-normalised **mean** over neighbours | Simple, stable, few parameters | All neighbours weighted equally — a cell cannot attend to its informative neighbours |
| **GAT** | **Attention-weighted** sum; weights learned from pairs of node features | Neighbours weighted by relevance; some interpretability | More parameters; attention weights are *not* explanations |
| **GraphSAGE** | **Sample** a fixed number of neighbours, then aggregate | Scales to large graphs; **inductive**, so it generalises to unseen nodes | Sampling adds variance; neighbourhoods differ between epochs |
| **Graph transformer** (e.g. GPS) | A local message-passing layer **plus global self-attention** over all nodes | Long-range dependence without depth | $O(n^2)$ attention; needs **positional encodings**, which must be designed per task |

⚖️ **Inductive versus transductive is the distinction most often missed.** A transductive model learns embeddings for the nodes in *this* graph and cannot embed a new node without retraining. An inductive model learns a *function* of a node's features and neighbourhood, so a new node — a new cell, a new patient — is handled directly. **For anything that will be applied to new samples, inductive is not optional**, and it is the same enumerate-versus-describe distinction that runs through the whole site: a transductive model enumerates its nodes.

---

## 2. Over-smoothing

🧮 **What it is.** Repeated neighbour averaging is a **diffusion** process. As depth $L$ grows, node representations converge toward a common value, and in the limit every node is identical — the graph's information has been averaged away.

🧮 **Why it is intrinsic rather than a bug.** The aggregation step is, in spectral terms, a **low-pass filter**: it suppresses high-frequency components, which are exactly the differences between neighbouring nodes. Stacking layers applies the filter repeatedly. **So a standalone message-passing GNN behaves as a low-pass filter by construction**, and over-smoothing is what that means after enough layers.

⚖️ **The consequence that matters in practice, and it is severe.** To avoid it, practical GNNs stay **shallow — typically 2–3 layers** — which **caps the receptive field at 2–3 hops**. In a spatial tissue graph that is a context radius of two or three cells, far smaller than a niche. **The field is therefore caught between depth and distinction**, which is the bind that motivates [spaGFM](papers/spagfm.md)'s random-walk serialisation and the graph-transformer line generally.

🧮 **The mitigations, and what each actually does.**

| Mitigation | Mechanism |
|---|---|
| **Residual connections** | Preserve each node's own signal alongside the aggregate; theoretical work argues they are **necessary to maintain universal approximation** in deep message-passing networks |
| **Normalisation** (e.g. group normalisation) | Prevents representations collapsing in scale |
| **Global attention** / graph transformers | Reach distant nodes **without depth**, so no repeated smoothing — though **transformers over-smooth too**, since repeated global attention is also Laplacian smoothing |
| **Gating** | Allows "no attention" to a neighbour, which plain softmax attention cannot express since its weights must sum to one |
| **High-pass / adaptive filters** | Explicitly retain the high-frequency components that smoothing destroys |

**The point worth carrying away: global attention does not escape over-smoothing, it only postpones it.** Graph transformers were adopted partly to avoid deep message passing, and were then found to suffer the same collapse.

---

## 3. Over-squashing

🧮 **A different problem, frequently conflated with over-smoothing.** As depth grows, the number of nodes in a node's receptive field grows **exponentially**, while the representation carrying that information stays a **fixed-length vector**. Information from an exponentially large neighbourhood is compressed into fixed capacity, and is therefore distorted.

| | Over-smoothing | Over-squashing |
|---|---|---|
| **What fails** | Nodes become **indistinguishable from each other** | A node cannot **receive** distant information faithfully |
| **Cause** | Repeated averaging (low-pass filtering) | Exponential receptive field into fixed-width representation, through graph **bottlenecks** |
| **Symptom** | Deep models perform worse than shallow | Long-range tasks fail regardless of depth |
| **Fixes** | Residuals, normalisation, high-pass filters | **Rewiring** the graph, adding shortcut edges, global attention |

⚖️ **Why bottlenecks matter biologically.** Over-squashing is worst where a graph has **narrow connections between dense regions** — exactly the topology of tissue with distinct compartments joined at interfaces, or of a protein interaction network with hub-connected modules. **So the structure that makes biological graphs interesting is the structure that makes them hard.**

---

## 4. Expressivity: the Weisfeiler-Leman bound

🧮 **The result, in plain terms.** Standard message-passing networks are **at most as powerful as the 1-dimensional Weisfeiler-Leman graph isomorphism test** at distinguishing graphs. WL iteratively refines node colours by hashing each node's colour together with the multiset of its neighbours' colours — which is exactly what message passing does. **So any two graphs WL cannot tell apart, a message-passing GNN cannot tell apart either, regardless of width, depth or training.**

🧮 **What this rules out concretely.** WL cannot count many substructures — notably **cycles** of a given length. A GNN therefore cannot reliably distinguish graphs differing only in, say, ring structure. **In molecular property prediction this is immediately material**, since rings are chemically decisive; in biological networks it means **motif structure** — feed-forward loops in a regulatory network, for instance — may be invisible.

⚖️ **The responses:** higher-order GNNs that pass messages between tuples of nodes, explicit **substructure counts** as features, **positional or structural encodings** that break the symmetry WL cannot, and graph transformers with such encodings. **Each adds expressivity at computational cost**, and the practical question for any application is whether the structures that matter for *that* task are within reach.

---

## 5. The decision that precedes all of this: building the graph

🧮 **In biology the graph is almost always constructed.** This is the most consequential and least scrutinised step, and it is the thing to check first in any paper.

| Graph | How edges are chosen | What the choice determines |
|---|---|---|
| **Spatial cell graph** | k-nearest neighbours, or a distance threshold | The context radius; whether interfaces are connected or cut |
| **Cell similarity graph** | kNN in PCA or embedding space | Which cells are "neighbours" depends on upstream normalisation and dimension reduction |
| **Gene regulatory / co-expression** | Correlation threshold, or a curated database | Thresholds control density; curated networks carry literature bias toward well-studied genes |
| **Protein interaction** | Curated database | Same literature bias; edges are *measured in some context*, not universal |
| **Hi-C / chromatin graph** | Contact frequency threshold | Inherits all the normalisation choices of the contact map |

⚖️ **Three consequences worth stating as rules.**

1. **A result must be shown stable across reasonable graph-construction choices.** Varying $k$ or the distance threshold and reporting sensitivity is cheap and rarely done.
2. **A curated-database graph imports that database's bias.** Well-studied genes have more edges, so a GNN on a literature network will find well-studied genes important — which is circular if that is the conclusion.
3. **Homophily is assumed by most architectures.** GCN-style averaging helps when neighbours are similar and actively hurts when they are not. **In tissue, interfaces are precisely where neighbours differ**, so the standard assumption fails where the biology is most interesting.

---

## 6. When *not* to use a graph

⚖️ **A graph is worth its cost only if relational structure carries information the node features do not.** Three checks:

| Check | Why |
|---|---|
| **Does a feature-only baseline match it?** | If a model ignoring the graph performs as well, the graph adds nothing — this is exactly the expression-only baseline finding in [NexuST](papers/nexust.md) |
| **Is the relation the right one?** | A spatial adjacency graph encodes contact-mediated interaction well and diffusible or vascular signalling poorly |
| **Are the nodes themselves inferred?** | A spatial cell graph has nodes produced by segmentation, so **both vertices and edges are inferred** — the argument for transcript-level representations ([Laminar](papers/laminar.md), [the segmentation challenge](papers/cell-segmentation.md)) |

---

## Understanding questions

**Q1.** Write the message-passing update and say what each component does.

<details>
<summary>Show answer & key points</summary>

**Answer.** Each node carries a representation, and at every layer that representation is updated as a function of the node's current representation together with an aggregate over its neighbours, where each neighbour contributes a message computed from its own representation, the receiving node's representation and any edge features. The aggregation must be permutation-invariant, typically a sum, mean or maximum, because a node's neighbours have no canonical ordering, and any function of them must give the same answer however they are listed; this is the graph analogue of a cell being a set of genes rather than a sequence, which is why single-cell models also need order-independent treatment. Stacking layers means information travels one hop per layer, so after a given number of layers a node's representation depends on all nodes within that many hops, which defines its receptive field. The components have distinct roles: the message function determines what a neighbour communicates and can incorporate edge information such as distance or interaction type, the aggregator determines how multiple messages are combined and therefore what is preserved, since a sum retains neighbourhood size while a mean discards it, and the update function determines how the aggregate is combined with the node's own state, which is where residual connections enter by ensuring the node's own signal is not swamped. Variants differ almost entirely in the aggregator: degree-normalised averaging gives a graph convolution, attention-weighted summation gives a graph attention network, and sampling a fixed number of neighbours before aggregating gives an inductive, scalable variant.

**Key points:** states the update as a function of the node's own representation and a permutation-invariant aggregate of neighbour messages with edge features; permutation invariance is required since neighbours are unordered, paralleling cells as sets of genes; one hop per layer defines the receptive field; the three components have distinct roles, message content including edge features, aggregator determining what is preserved with sum retaining degree and mean discarding it, and update where residuals enter; variants differ mainly in the aggregator.

</details>

**Q2.** Explain over-smoothing, including why it is intrinsic.

<details>
<summary>Show answer & key points</summary>

**Answer.** Over-smoothing is the convergence of node representations toward a common value as network depth increases, so that in the limit every node becomes indistinguishable from every other and the graph's information has been averaged away. It is intrinsic rather than an implementation flaw because the aggregation step is, in spectral terms, a low-pass filter: averaging over neighbours suppresses high-frequency components of the signal on the graph, and those high-frequency components are precisely the differences between adjacent nodes. Stacking layers applies that filter repeatedly, so a standalone message-passing network behaves as a low-pass filter by construction and over-smoothing is simply what that means after enough applications. The practical consequence is severe and shapes the whole field: to avoid it, networks are kept shallow, typically two or three layers, which caps the receptive field at two or three hops. In a spatial tissue graph that is a context radius of two or three cells, far smaller than a niche and vastly smaller than a tissue region, so practitioners are caught between depth, which destroys distinction, and shallowness, which provides almost no context. Mitigations address different parts of the mechanism: residual connections preserve each node's own signal alongside the aggregate and are argued to be necessary for deep message-passing networks to retain universal approximation; normalisation prevents collapse in scale; gating allows a neighbour to be ignored entirely, which plain softmax attention cannot express because its weights must sum to one; and adaptive or high-pass filtering explicitly retains the components smoothing destroys.

**Key points:** defines it as convergence to a common value with depth, destroying distinguishability; intrinsic because aggregation is a low-pass filter suppressing exactly the inter-node differences, applied repeatedly by stacking; the practical bind of shallow networks capping receptive fields at two or three hops, smaller than a niche; mitigations addressing different mechanisms, residuals preserving self-signal and supporting universal approximation, normalisation against scale collapse, gating expressing no-attention which softmax cannot, and high-pass or adaptive filters.

</details>

**Q3.** Distinguish over-smoothing from over-squashing.

<details>
<summary>Show answer & key points</summary>

**Answer.** They are different failures with different causes, symptoms and remedies, and conflating them leads to applying the wrong fix. Over-smoothing is about nodes becoming indistinguishable from one another: repeated neighbour averaging acts as a low-pass filter, so with depth all representations converge, and the symptom is that deeper models perform worse than shallow ones. Over-squashing is about a node being unable to receive distant information faithfully: as depth grows the number of nodes in a receptive field grows exponentially, while the representation carrying that information remains a fixed-length vector, so information from an exponentially large neighbourhood is compressed into fixed capacity and is distorted. The symptom is that long-range tasks fail regardless of depth, since adding layers enlarges the receptive field without enlarging the channel through which its information must pass. The causes imply different remedies: over-smoothing is addressed by residual connections, normalisation and filters that retain high-frequency components, whereas over-squashing is addressed by changing the graph itself through rewiring or adding shortcut edges, or by global attention that bypasses the bottleneck entirely. Over-squashing is worst where a graph has narrow connections between dense regions, which is the topology of tissue with distinct compartments joined at interfaces and of interaction networks with hub-connected modules, so the structure that makes biological graphs interesting is also what makes them hard. A model can suffer both simultaneously, which is why reporting that a deep GNN underperforms does not by itself identify which problem is operating.

**Key points:** over-smoothing makes nodes mutually indistinguishable via repeated low-pass averaging, with deeper models worse; over-squashing prevents faithful receipt of distant information, since exponentially growing receptive fields are compressed into fixed-width vectors through bottlenecks, with long-range failure regardless of depth; remedies differ, residuals, normalisation and high-pass filters versus rewiring, shortcuts and global attention; bottleneck topology matches tissue compartments and hub-connected modules, so interesting structure is hard structure; both can co-occur, so underperformance alone does not identify the cause.

</details>

**Q4.** State the Weisfeiler-Leman bound and what it rules out.

<details>
<summary>Show answer & key points</summary>

**Answer.** Standard message-passing networks are at most as powerful as the one-dimensional Weisfeiler-Leman graph isomorphism test at distinguishing graphs. That test iteratively refines node colours by hashing each node's current colour together with the multiset of its neighbours' colours, which is structurally the same operation message passing performs, so any two graphs the test cannot distinguish a message-passing network cannot distinguish either, regardless of its width, depth, training data or optimisation. The bound is therefore architectural rather than a matter of capacity, and more parameters cannot overcome it. What it rules out concretely is the reliable counting of many substructures, notably cycles of a given length, so a network cannot in general distinguish two graphs differing only in their ring structure. In molecular property prediction this is immediately material, since rings are chemically decisive and two molecules differing in ring arrangement can have quite different properties. In biological networks it means motif structure may be invisible, so a feed-forward loop in a regulatory network might not be distinguishable from a different three-node arrangement, which matters when motifs are the object of interest. The responses all add information the test cannot derive: higher-order networks that pass messages between tuples of nodes rather than single nodes, explicit substructure counts supplied as node or graph features, and positional or structural encodings that break the symmetries the test cannot. Graph transformers with such encodings fall into the last category. Each raises expressivity at computational cost, and the practical question is whether the structures that matter for the particular task fall within reach.

**Key points:** message-passing networks are bounded by the 1-WL isomorphism test, which refines colours by hashing a node's colour with its neighbours' multiset, the same operation; the bound is architectural, so width, depth and training cannot overcome it; it rules out reliable substructure counting, notably cycles, making ring structure indistinguishable; material for molecular properties where rings are decisive and for network motifs such as feed-forward loops; responses add information, higher-order message passing over tuples, explicit substructure counts, and positional or structural encodings including in graph transformers, each at computational cost.

</details>

**Q5.** Why is graph construction the most consequential step?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because in biology the graph is almost always constructed rather than observed, so its edges encode a modelling decision that determines what the network can learn, yet that decision is rarely scrutinised. A spatial cell graph's edges come from a nearest-neighbour count or a distance threshold chosen by the analyst, and that choice sets the context radius and determines whether cells across an interface are connected or cut apart, which directly controls whether the model can represent the interface at all. A cell similarity graph's edges come from nearest neighbours in a reduced space, so they inherit every upstream normalisation and dimension-reduction choice. A regulatory or co-expression graph comes from a correlation threshold, which controls density, or from a curated database, which carries literature bias because well-studied genes have more recorded edges. A protein interaction graph has the same bias and additionally treats as universal edges that were measured in particular contexts. A chromatin contact graph inherits all the normalisation choices of the underlying contact map. Three rules follow. Results should be shown stable across reasonable construction choices, which means varying the neighbour count or threshold and reporting sensitivity, a cheap check that is seldom performed. A curated-network graph imports that network's bias, so concluding that well-studied genes are important is circular. And most architectures assume homophily, meaning that averaging over neighbours helps when neighbours are similar and actively hurts when they are not, so in tissue the assumption fails precisely at interfaces, where neighbours differ and where the interesting biology usually is.

**Key points:** biological graphs are constructed not observed, so edges are a modelling decision determining what can be learned; spatial graphs' thresholds set context radius and whether interfaces are connected; similarity graphs inherit normalisation and dimension-reduction choices; correlation thresholds set density and curated databases carry literature bias; contact graphs inherit map normalisation; the three rules, demonstrate stability across construction choices, recognise circularity from literature-biased networks, and note that homophily assumptions fail at interfaces where the biology is.

</details>

**Q6.** What does inductive versus transductive mean, and why does it matter here?

<details>
<summary>Show answer & key points</summary>

**Answer.** A transductive model learns embeddings for the specific nodes present in the graph it was trained on, so those embeddings are parameters tied to particular nodes and a new node cannot be embedded without retraining. An inductive model instead learns a function of a node's features and its neighbourhood, so a node never seen during training is handled by applying that function, and no retraining is needed. The distinction matters in biology because almost every useful application involves new data: a new patient sample, a new tissue section, a new experiment. A transductive method can analyse the dataset it was fitted to and cannot serve as a tool others apply to their own data, which rules it out for reference atlases, for clinical deployment and for any workflow where data accumulates. Sampling-based architectures were introduced partly for this reason, learning aggregation functions rather than per-node embeddings. The distinction is also an instance of the pattern that recurs throughout this site: a transductive model enumerates its nodes in the way that an output layer enumerates genes, cellular contexts, cell types or marker channels, and in every case enumeration forbids instances outside the enumeration while a learned function of features permits them. Recognising that these are the same structural choice in different guises is more valuable than knowing either case alone, because it supplies the diagnostic question to ask of any new method, namely what it enumerates, which immediately identifies what it cannot do.

**Key points:** transductive models learn per-node embeddings as parameters, so new nodes require retraining; inductive models learn a function of features and neighbourhood, handling unseen nodes directly; biology constantly brings new samples, sections and experiments, so transductive methods cannot be tools others apply or deploy clinically; sampling-based architectures were introduced partly for this; it is the same enumerate-versus-describe pattern as gene output rows, context heads, cell-type heads and marker channels; the diagnostic question is what a method enumerates.

</details>

**Q7.** Graph transformers were adopted to avoid deep message passing. Did that work?

<details>
<summary>Show answer & key points</summary>

**Answer.** Partly, and the qualification is instructive. Global attention does let a node reach distant nodes in a single layer, so long-range dependence no longer requires depth, which addresses over-squashing by bypassing graph bottlenecks entirely, since information need not traverse a narrow connection to arrive. It does not escape over-smoothing, however, because repeated global attention is itself a form of Laplacian smoothing, so stacking attention layers drives representations toward a common value just as stacking message-passing layers does, and this has been shown both theoretically and empirically. The reason is that attention, being a convex combination of value vectors with weights summing to one, is an averaging operation, and averaging is low-pass regardless of whether the weights are learned or fixed; indeed a transformer can be viewed as a graph attention network on a fully connected graph, so it inherits the same behaviour. Several consequences follow. Attention weights that cannot express no attention are part of the problem, since the softmax constraint forces every neighbour to receive some weight, which is why gating mechanisms that allow genuine zeros have been proposed as a remedy. Adaptive filtering approaches that let the model behave as a high-pass filter where high-frequency information matters address the issue more directly. And the cost side must be stated: global attention is quadratic in the number of nodes, which is prohibitive for atlas-scale cell graphs, and it requires positional or structural encodings to convey graph structure, since a fully connected attention layer has discarded the adjacency that defined the problem.

**Key points:** global attention gives long-range reach without depth and bypasses bottlenecks, addressing over-squashing; it does not escape over-smoothing since repeated global attention is Laplacian smoothing, shown theoretically and empirically; attention is a convex combination and therefore averaging and low-pass regardless of learned weights, a transformer being graph attention on a complete graph; softmax cannot express zero attention, motivating gating, while adaptive high-pass filtering addresses it more directly; costs are quadratic scaling and the need for positional encodings since adjacency was discarded.

</details>

**Q8.** How would you decide whether a graph is helping at all?

<details>
<summary>Show answer & key points</summary>

**Answer.** By comparing against a model that ignores the graph entirely, on the same task, splits and tuning budget. If a feature-only baseline matches the graph model, the relational structure contributed nothing, whatever the architecture's sophistication, and that is not a hypothetical outcome: a spatial foundation model reported that an expression-only principal-component baseline remained informative on spatial tasks, because cell type dominates both expression and spatial organisation, so region labels are largely predictable without any spatial information. Three further checks sharpen the conclusion. Ask whether the relation encoded is the right one, since a spatial adjacency graph represents contact-mediated interaction well while representing diffusible gradients and vascular transport poorly, so a null result may reflect the wrong edges rather than irrelevant structure. Ask whether the nodes themselves are inferred, since a spatial cell graph has nodes produced by segmentation and edges from a threshold, meaning both vertices and edges are modelling choices, which is the argument for representations built on transcripts, the things actually measured. And test tasks constructed so that the graph is demonstrably necessary, such as predicting a property of a node's neighbours rather than of the node, or distinguishing cells of the same type in different environments, where a feature-only model must perform at chance by construction. The general principle is that a graph is worth its cost only when relational structure carries information the node features do not, and demonstrating that requires a task where the features alone cannot succeed.

**Key points:** compare against a feature-only baseline on identical tasks, splits and tuning, since a match means the graph contributed nothing; this is not hypothetical, given the expression-only PCA finding explained by cell type dominating both expression and spatial organisation; check whether the encoded relation is right, since adjacency suits contact but not gradients or vascular transport, so a null may mean wrong edges; check whether nodes are inferred too, as with segmentation, motivating transcript-level representations; construct tasks where features alone must fail, such as predicting neighbours' properties or same-type cells in different environments.

</details>

**Q9.** Which failure mode explains which design choice across the site's graph papers?

<details>
<summary>Show answer & key points</summary>

**Answer.** Most of the design choices in the site's graph-based papers are responses to one of the three structural limits, and mapping them is the most useful summary. Over-smoothing explains the shallowness of spatial graph models and therefore their small context radius, and it directly motivates serialising cell neighbourhoods by random walks so that a transformer attends over a sequence rather than averaging over neighbours, which obtains range without repeated smoothing. It also motivates the move to global attention in graph transformers generally, although that only postpones the problem. Over-squashing explains why long-range tasks on tissue graphs fail regardless of depth, since compartmentalised tissue joined at interfaces is exactly the bottleneck topology, and it motivates rewiring and shortcut edges. The expressivity bound explains why models whose object of interest is motif or ring structure need more than plain message passing, which matters for molecular property prediction and for regulatory motifs. Graph construction explains more disagreements than any of the architectural limits: whether nodes are cells or transcripts determines whether segmentation error is inherited, whether edges come from spatial proximity or from a curated database determines whether literature bias enters, and the homophily assumption determines whether interfaces are modelled or smoothed over. The useful habit this suggests is to read any graph paper by asking first what the nodes and edges are and how they were chosen, second how deep the network is and therefore what its receptive field is, and third whether a feature-only baseline was reported.

**Key points:** over-smoothing explains shallow spatial models with small context radii and motivates random-walk serialisation and global attention, which only postpones it; over-squashing explains depth-independent long-range failure in compartmentalised tissue and motivates rewiring and shortcuts; the expressivity bound explains the need for more than message passing where motifs or rings matter; graph construction explains the most disagreement, covering nodes as cells versus transcripts and segmentation inheritance, proximity versus curated edges and literature bias, and homophily determining whether interfaces are modelled; the reading habit of asking about nodes and edges, depth and receptive field, and feature-only baselines.

</details>

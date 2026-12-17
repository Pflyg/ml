# Week 9 — Trajectory Analysis from scRNA-seq

**Course week:** ML4Genomics, ETH Zürich — Week 9.
**Source:** structure and self-check questions from [julencw/ml4genomics-eth](https://github.com/julencw/ml4genomics-eth) (Autumn 2024 course notes), expanded here.
**Related pages:** [Trajectory benchmark](papers/trajectory-benchmark.md), [RNA velocity](papers/rna-velocity.md), [GeneTrajectory](papers/genetrajectory.md), [Chreode](papers/chreode.md), [Stories](papers/stories.md).
**Keywords:** trajectory inference, pseudotime, Monocle, minimum spanning tree, Kruskal, Prim, cell reprogramming, pluripotent stem cell, differentiation, PHATE, manifold learning, graph algorithms, branching, root selection, destructive assay

> **🔑 WHAT → WHY → HOW**
>
> | | |
> |---|---|
> | **What** | Infer the developmental trajectory cells follow, from a static snapshot |
> | **Why** | To study development, differentiation and cell-fate decisions |
> | **How** | Manifold learning and graph algorithms — in Monocle, a **minimum spanning tree** |

> **TL;DR.** Single-cell assays are **destructive**, so no cell can be measured twice and no true time course over individual cells exists. Trajectory inference substitutes **similarity for time**: cells are ordered along a graph through expression space and the position along it is called **pseudotime**. The inference is only as good as the assumption that transcriptional similarity tracks temporal progression.

> **🧭 HOW TO USE THIS.** The reference for pseudotime. Be ready to (i) say why trajectories are of interest, (ii) define a pluripotent stem cell, (iii) define and construct an MST, (iv) justify pseudotime over real age, and (v) solve the shuffled-video problem, which is the course's analogy for the whole method.

---

## 1. Why trajectories

🧮 **Reprogramming** is the conversion of one cell type into another: differentiated cells can be converted into **pluripotent stem cells** — cells able to differentiate into any cell type of the body, the best-known being embryonic stem cells from the inner cell mass of the early embryo — or directly into other cell types.

🧮 **The course's striking application:** *in vivo* reprogramming of tumour cells into **dendritic cells** to fight cancer, achieved by introducing a cocktail of transcription factors that switch on dendritic-cell genes in the tumour cells.

🧮 **PHATE** is a visualisation method for high-dimensional data designed to preserve **continuous trajectory structure**, which is where t-SNE and UMAP are weakest — they fragment a continuum into apparent clusters.

---

## 2. The method

🧮 **Pseudotime** is a continuous measure of a cell's progression along a trajectory, used to order cells even when the trajectory is not linear.

🧮 **Monocle, step by step:**

| Step | Operation |
|---|---|
| 1 | Project cells into a low-dimensional space by dimensionality reduction — originally **ICA** |
| 2 | Build a graph connecting cells by similarity in that space |
| 3 | Construct the **minimum spanning tree**: the shortest set of edges connecting all cells without cycles |
| 4 | Define pseudotime as the distance along the tree from a chosen **root** |

⚖️ **The tree is a modelling assumption, not a finding.** An MST connects *any* point cloud into a tree, whether or not the data has tree structure — noise, several unrelated cell types, or a cyclic process such as the cell cycle will all be fitted with a tree and will all produce a confident-looking pseudotime. **The method cannot tell you that there is no trajectory.** This is the central finding of the [trajectory benchmark](papers/trajectory-benchmark.md): method performance depends heavily on whether the true topology matches the one the method assumes.

⚖️ **The root is supplied by the analyst**, and the direction of the entire trajectory follows from it. Nothing in the expression data says which end is the beginning; that comes from prior biological knowledge, or from an orthogonal signal such as [RNA velocity](papers/rna-velocity.md), which estimates direction from the ratio of unspliced to spliced transcripts and is the main attempt to get directionality from the data itself.

---

## Understanding questions

**Q1.** Why are we interested in trajectories?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because many of the biological processes of greatest interest are continuous rather than categorical, and a classification into discrete cell types cannot represent them. Differentiation, reprogramming, immune activation, the response to a stimulus and the progression of a disease all involve cells passing through a series of intermediate configurations, and ordering cells along that progression reveals the intermediate states, which are often transient and absent from any catalogue of types, and identifies the genes whose expression changes at each transition, which is what points to the regulators driving it. This is the natural framing for questions about mechanism, since knowing which genes change and in what order constrains what causes what, in a way that knowing which clusters exist does not. There is also a practical motivation that gives the inference its necessity rather than merely its appeal: single-cell assays are destructive, so a cell is measured once and cannot be followed, which means no genuine time course over individual cells exists and any account of a process must be reconstructed from a static snapshot of a population whose members are at different stages. Trajectory inference is the reconstruction. Its deliverable is both descriptive, in the form of an ordering and the gene-expression dynamics along it, and predictive, in that the inferred intermediate states and candidate regulators are hypotheses that can be tested by perturbation, which is how the cancer application mentioned in the course arises, where introducing a cocktail of transcription factors converts tumour cells into dendritic cells.

**Key points:** the processes of interest are continuous rather than categorical, so discrete cell-type classification cannot represent differentiation, reprogramming, immune activation, stimulus response or disease progression; ordering cells reveals transient intermediate states absent from type catalogues and the genes changing at each transition, pointing to driving regulators; this frames questions about mechanism, since the order of changes constrains causation in a way cluster membership does not; single-cell assays are destructive so cells cannot be followed and no true time course exists, making reconstruction from a static snapshot necessary rather than merely useful; the output is descriptive ordering plus dynamics and predictive hypotheses testable by perturbation, as in the transcription-factor cocktail converting tumour cells to dendritic cells.

</details>

**Q2.** What does "pluripotent stem cell" mean?

<details>
<summary>Show answer & key points</summary>

**Answer.** A pluripotent stem cell is a cell that can differentiate into any cell type of the body and that can also self-renew, dividing to produce further cells of the same kind, so that the population is maintained while supplying differentiated descendants. Pluripotency specifically means the capacity to give rise to derivatives of all three embryonic germ layers, namely ectoderm, mesoderm and endoderm, which between them produce every tissue of the organism. The best-known example is the embryonic stem cell, derived from the inner cell mass of the early embryo. The qualifier matters because potency is graded: a totipotent cell can additionally form the extraembryonic tissues such as the placenta and so can give rise to a complete organism, which a pluripotent cell cannot, while a multipotent cell such as a haematopoietic stem cell can produce only the several cell types of one lineage, and a unipotent cell only one. The relevance to the week is that pluripotency sits at the root of the differentiation hierarchy, so it is the natural root of an inferred trajectory, and the direction of a trajectory is conventionally taken as running from less to more differentiated. It is also the destination of reprogramming in the reverse direction, since differentiated cells can be converted back to a pluripotent state by the introduction of defined transcription factors, which demonstrates that differentiation is not irreversible and that cell identity is maintained by a regulatory programme that can be overwritten, which is the conceptual basis for the direct conversion between cell types that the course's cancer application exploits.

**Key points:** a cell able to differentiate into any body cell type and to self-renew, maintaining the population while supplying differentiated descendants; pluripotency means giving rise to derivatives of all three germ layers, ectoderm, mesoderm and endoderm, with the embryonic stem cell from the inner cell mass the best-known example; potency is graded, with totipotent cells additionally forming extraembryonic tissue and a whole organism, multipotent cells restricted to one lineage such as haematopoietic, and unipotent cells to one type; relevance is that pluripotency sits at the root of the hierarchy and so is the natural trajectory root, with direction running from less to more differentiated; it is also reprogramming's destination, showing differentiation is reversible and identity is a regulatory programme that can be overwritten, the basis for direct conversion between types.

</details>

**Q3.** What is a minimum spanning tree and how is one constructed?

<details>
<summary>Show answer & key points</summary>

**Answer.** Given a connected weighted graph, a spanning tree is a subset of edges that connects every node while containing no cycles, and a minimum spanning tree is a spanning tree whose total edge weight is as small as possible. In the trajectory setting the nodes are cells, the weights are distances between cells in a reduced-dimensional expression space, and the tree is the cheapest set of connections joining all cells without redundancy, so that the path through it between any two cells passes through the intermediate cells most similar to each in turn. Two classical algorithms construct it, both greedy and both provably optimal. Kruskal's algorithm sorts all edges by increasing weight and considers them in order, adding each edge if and only if it joins two nodes that are not yet connected, which is to say if it does not create a cycle, with a disjoint-set structure used to test connectivity efficiently, and it terminates when the number of added edges is one fewer than the number of nodes. Prim's algorithm instead grows a single tree from an arbitrary starting node, repeatedly adding the lowest-weight edge that joins a node already in the tree to one not yet in it, with a priority queue maintaining the candidate edges. Both are correct because of the cut property, which states that for any partition of the nodes into two sets, the lowest-weight edge crossing between them belongs to some minimum spanning tree. The point worth adding is that the construction always succeeds on any connected graph, so obtaining a tree is not evidence that the data has tree structure, and a point cloud with no trajectory, several unrelated populations, or a cyclic process will each be fitted with a tree and yield a confident-looking ordering regardless.

**Key points:** a spanning tree connects all nodes without cycles, and the minimum one has the smallest total edge weight; here nodes are cells and weights are distances in reduced expression space, so paths pass through the most similar intermediates; Kruskal sorts edges by weight and adds each one that joins currently unconnected nodes, using disjoint sets for the connectivity test, stopping at one fewer edge than nodes; Prim grows one tree from an arbitrary node, repeatedly adding the lowest-weight edge from the tree to outside it via a priority queue; both are correct by the cut property, that the lowest-weight edge across any partition lies in some minimum spanning tree; crucially the construction succeeds on any connected graph, so obtaining a tree is not evidence of tree structure, and trajectory-free, multi-population or cyclic data all yield confident orderings.

</details>

**Q4.** Why calculate pseudotime instead of the cell's actual age?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because the actual age is not available and, even where a timestamp exists, it is not the quantity of interest. It is unavailable because single-cell assays are destructive: measuring a cell requires lysing it, so no cell can be observed twice and no individual cell's history can be recorded, which means that a population profiled at one moment contains cells at many different stages with no label saying which. Where experimental time is available, as in a series of samples collected on successive days, it is a property of the sample rather than of the cell, and cells within one sample progress at different rates, so cells collected on the same day occupy a range of stages while cells collected on different days overlap substantially; chronological time therefore mixes stages together and blurs the transitions one wants to resolve. Pseudotime instead measures position along the biological process itself, ordering cells by their transcriptional similarity so that a cell which has progressed further appears later irrespective of when it was collected, which is precisely the alignment needed to see what changes at each step. The assumption on which this rests should be stated, since it is the method's weak point: pseudotime equates transcriptional similarity with temporal proximity, which fails when cells pass through similar states at different times, when distinct trajectories converge on similar expression, or when a cell's transcriptome changes little during a period in which something important happens. Pseudotime is also arbitrary in scale and origin, being a monotone relabelling fixed by a root the analyst chooses, so it supports claims about order but not about duration or rate.

**Key points:** actual age is unavailable because assays are destructive, so no cell is observed twice and a snapshot contains unlabelled cells at many stages; where experimental time exists it is a sample property, not a cell property, and cells progress at different rates so same-day cells span stages and different-day cells overlap, blurring transitions; pseudotime measures position along the process by transcriptional similarity, so further-progressed cells appear later regardless of collection time, which is what resolves per-step changes; the assumption that similarity tracks temporal proximity fails when states recur at different times, when distinct trajectories converge, or when the transcriptome changes little during an important period; pseudotime is arbitrary in scale and origin, fixed by an analyst-chosen root, so it supports order claims but not duration or rate.

</details>

**Q5.** A 5,000-frame video has been shuffled. How would you reconstruct the original order?

<details>
<summary>Show answer & key points</summary>

**Answer.** Represent each frame by a feature vector, either raw pixels or, better, embedding features that are robust to small changes in lighting and noise, and compute pairwise similarities between frames. Build a graph whose nodes are frames and whose edges carry those similarities, and then recover an ordering from the graph, either by constructing a minimum spanning tree and reading the frames along its longest path, or by applying a trajectory-inference or manifold-learning method that embeds the frames in one dimension, since consecutive frames of a continuous video differ only slightly and so the frames lie near a one-dimensional curve in feature space. This is the course's analogy for trajectory inference and the mapping is exact: frames correspond to cells, visual similarity to transcriptional similarity, and the recovered ordering to pseudotime. The analogy is also instructive about the method's limits, which is why it is worth giving in full. The reconstruction recovers the order only up to reversal, since nothing in the similarities says which end is the beginning, exactly as a trajectory's direction must be fixed by an externally chosen root or by an orthogonal signal such as RNA velocity. It fails where the video revisits a scene, because two distant moments that look alike are placed adjacently, which is the same failure as two developmental stages with similar transcriptomes being merged. It fails during a static shot, since frames that barely differ cannot be ordered at all and pseudotime likewise cannot resolve periods in which the transcriptome changes little. And if the footage contains cuts between unrelated scenes, the method still returns a single connected ordering, just as a minimum spanning tree imposes a trajectory on data that has none.

**Key points:** featurise frames, preferring embeddings robust to lighting and noise, compute pairwise similarities, build a similarity graph and recover order from a minimum spanning tree's longest path or by one-dimensional manifold embedding, since consecutive frames differ slightly and lie near a one-dimensional curve; the mapping to trajectory inference is exact with frames as cells, visual as transcriptional similarity and ordering as pseudotime; limits transfer too, with order recovered only up to reversal since nothing marks the beginning, mirroring the need for an external root or RNA velocity; revisited scenes place distant moments adjacently as similar developmental stages merge; static shots cannot be ordered as pseudotime cannot resolve transcriptionally quiet periods; footage with cuts still returns one connected ordering, as an MST imposes a trajectory on data with none.

</details>

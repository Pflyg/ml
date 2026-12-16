# scTree: Cellular Hierarchies with Batch Correction Built In

**Paper:** Vandenhirtz, M., Barkmann, F., Manduchi, L., Vogt, J. E. & Boeva, V. "scTree: Discovering Cellular Hierarchies in the Presence of Batch Effects in scRNA-seq Data." ICML 2024 workshop / [arXiv:2406.19300](https://arxiv.org/abs/2406.19300). Built on **TreeVAE** (Manduchi *et al.*, NeurIPS 2023).
**Lecture link:** L8 (clustering and batch correction). Compare [scVI](papers/scvi.md) (same count likelihood and batch conditioning, flat latent space) and [Harmony](papers/harmony.md) (post-hoc correction of an embedding).
**Keywords:** TreeVAE, tree variational autoencoder, hierarchical clustering, binary tree, learned tree structure, routers, root-to-leaf path, leaf decoder, ELBO, path probability, batch conditioning, negative binomial likelihood, end-to-end, two-step pipeline, Leiden multiple resolutions, dendrogram, cell hierarchy

> **🧭 EXAM USE.** The examinable contrast is **joint versus two-step**: integrate-then-cluster inherits the integration's errors and imposes the hierarchy afterwards; scTree learns the hierarchy and the batch model together. Also know the structural limitation (binary splits) and the generative mechanics (routers, path probabilities, leaf decoders).

---

## 1. What the standard pipeline does and why it is unsatisfying

The usual workflow is:

1. Integrate and reduce dimensions (scVI, Harmony, …) → an embedding.
2. Cluster the embedding (Leiden/Louvain) at several resolutions.
3. Arrange the clusters into a hierarchy post hoc, e.g. by hierarchical clustering of cluster centroids.

Three problems:

| Problem | Why it matters |
|---|---|
| **Error inheritance** | Clustering treats the embedding as given, so any residual batch structure in it is read as biological signal and becomes a cluster |
| **The hierarchy is not a model** | Leiden at resolutions 0.4, 0.8 and 1.2 does not generally produce nested partitions, so the "hierarchy" drawn from them is not internally consistent; a dendrogram of centroids discards the within-cluster data |
| **No uncertainty** | Each cell gets a hard label at each resolution, with no statement of how confidently it belongs there |

## 2. TreeVAE, the underlying model

A variational autoencoder whose latent variables are arranged in a **binary tree $\mathcal{T}$ whose structure is learned during training**.

- Each node $i$ carries an embedding $z_i$; the **root** embedding is drawn from a standard Gaussian prior.
- At each internal node a small MLP **router** outputs the probability of descending left or right, given the current embedding. A cell therefore follows a **probabilistic root-to-leaf path** rather than being assigned hard.
- The generative path transforms the embedding as it descends, and each **leaf has its own decoder**, so leaves act as clusters while internal nodes represent the structure shared by their descendants.
- The variational posterior mirrors the tree. Training maximises an **ELBO summed over paths, weighted by the path probabilities**, so a cell that is genuinely ambiguous contributes to several leaves.
- The tree **grows during training** by splitting leaves, so depth and the number of clusters are learned rather than fixed in advance.

🧮 **What a path probability buys you.** Suppose a cell has 0.55 probability of going left and 0.45 right at the first split. A Leiden clustering would hand it one label and the ambiguity would be invisible. Here the cell contributes to both subtrees in proportion, the reconstruction loss is averaged accordingly, and at analysis time the near-even split is itself the finding: the cell sits between two states. Aggregated over cells, low path confidence at a node is evidence that the split is not well supported.

## 3. What scTree adds

| Addition | Why |
|---|---|
| **Count-based likelihood** suited to scRNA-seq (negative binomial-type, as in scVI) rather than a Gaussian | Counts are overdispersed with many zeros; a Gaussian loss is dominated by a few highly expressed genes |
| **Batch conditioning in the decoder** (scVI-style covariates) | Batch variation is explained by the batch covariate *outside* the tree, so the tree is free to encode biology |

⚖️ **Why joint is better in principle, and what it costs.** Because the batch covariate and the tree are fitted against the same objective, variation attributable to batch is absorbed by the covariate instead of forcing a split, so the hierarchy is not driven by provenance; and because the hierarchy is a single generative model it is internally consistent and comes with probabilistic assignments. The costs are a considerably more complex model with more hyperparameters and more ways to fail, sensitivity to the growth schedule and initialisation, and the restriction to **binary** splits.

**The binary restriction, precisely.** A progenitor giving rise to four fates at once must be represented as a sequence of binary splits, which imposes an arbitrary order and an arbitrary intermediate grouping that has no biological referent; and a population organised as a continuous gradient has no natural split at all, so it will be divided somewhere.

## 4. Evaluation

- **Seven scRNA-seq datasets.**
- Baselines: VAE/scVI embeddings followed by hierarchical or Leiden clustering, and **TreeVAE without batch handling** — the latter being the ablation that isolates scTree's own contribution.
- Metrics: clustering accuracy and NMI/ARI-type scores against known labels, plus inspection of the learned hierarchy for biological plausibility, for instance recovery of immune lineage structure.

## 5. Limitations

- **Binary splits only**; multifurcations and continuous gradients are misrepresented.
- A learned tree is a model selection, and trees are notoriously unstable: small data changes can reorder splits near the root, which changes the whole interpretation.
- More hyperparameters (growth schedule, depth limits, router capacity, KL weighting) and correspondingly more scope for tuning to the evaluation.
- Batch conditioning assumes batch acts in a way the covariate can express; it does not handle batch effects that change the biology itself.
- Workshop-scale evaluation: seven datasets, and comparison mainly against pipelines rather than against every hierarchical method.
- The hierarchy is a description of expression similarity, **not a lineage**: a tree of cell states is not a developmental tree, and inferring one from the other requires lineage evidence.

## 6. Exam-style questions

**Q1.** What is wrong with integrate-then-cluster?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** In the standard pipeline, batch correction and dimensionality reduction are performed first and clustering is applied to the resulting embedding as though it were the data, so any residual batch structure that the integration failed to remove is treated as biological signal and can become a cluster, and conversely any genuine biology that the integration over-corrected has already been destroyed before clustering begins. The hierarchy is then constructed after the fact, typically by running a graph clustering algorithm at several resolutions or by hierarchically clustering cluster centroids, but clusterings obtained at different resolutions are not generally nested, so the resulting diagram is not an internally consistent hierarchy, and clustering centroids discards the distribution of cells within each cluster. Finally, each cell receives a hard label with no indication of how confidently it belongs to it, so genuinely intermediate cells are indistinguishable from unambiguous ones.

**Grading keywords:** clustering treats the embedding as given, so residual batch becomes biology and over-correction is irreversible (0.75); multi-resolution clusterings are not nested, so the post-hoc hierarchy is inconsistent; centroids discard within-cluster data (0.75); hard labels give no uncertainty for intermediate cells (0.5).

</details>

**Q2.** Describe TreeVAE's generative model.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** TreeVAE is a variational autoencoder whose latent variables are organised as a binary tree whose structure is itself learned during training. The root embedding is drawn from a standard Gaussian prior, and at each internal node a small neural network called a router outputs the probability of descending to the left or the right child given the current embedding, so a cell follows a probabilistic root-to-leaf path rather than being assigned to a single branch. The embedding is transformed as it descends, and each leaf has its own decoder, so leaves function as clusters while internal nodes capture the structure shared by all of their descendants. The variational posterior mirrors the tree, and training maximises an evidence lower bound summed over paths and weighted by the path probabilities, so an ambiguous cell contributes to several leaves in proportion to its path probability. The tree grows during training by splitting leaves, which means the number of clusters and the depth of the hierarchy are learned from the data rather than specified in advance.

**Grading keywords:** VAE with latent variables on a learned binary tree, Gaussian prior at the root (0.5); routers giving left/right probabilities, probabilistic root-to-leaf path (0.5); per-leaf decoders, leaves as clusters, internal nodes as shared structure (0.5); ELBO summed over paths weighted by path probability (0.5); tree grows during training so depth and cluster number are learned (0.25).

</details>

**Q3.** What does scTree add to TreeVAE and why is each addition needed?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** scTree adds two things. The first is a count-based likelihood appropriate to single-cell RNA sequencing, of the negative binomial family as used in scVI, in place of a Gaussian reconstruction loss; this is needed because the data are overdispersed counts with a large fraction of zeros and an enormous dynamic range, so a squared-error loss would be dominated by a handful of highly expressed genes and would misrepresent the reliability of a gene observed with five counts relative to one observed with five thousand. The second is batch conditioning in the decoder, in which batch is supplied as a covariate so that batch-associated variation can be explained by that covariate rather than by the latent tree; this is needed because otherwise the model would have to represent batch somewhere, and the only place available is the hierarchy, so cells would be split by provenance and the resulting tree would describe which experiment a cell came from as much as what kind of cell it is.

**Grading keywords:** negative-binomial-type count likelihood, with the reason that counts are overdispersed and a Gaussian loss is dominated by high expressors (0.75); batch covariate in the decoder (0.5); the reason, that batch must be represented somewhere and would otherwise force splits in the tree (0.75).

</details>

**Q4.** Why is learning the hierarchy jointly with batch correction better than doing it in two steps?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because the two objectives constrain one another. When the batch covariate and the tree are fitted against a single likelihood, any variation that the batch covariate can account for is attributed to it, so the tree is not obliged to create a split in order to represent a technical difference, whereas in a two-step pipeline the clustering sees only an embedding and has no way to know which of its structure is technical. Joint fitting also means the representation is shaped by the task it will be used for: in two steps the embedding is optimised for reconstruction and the hierarchy is imposed on whatever that produced, while here the latent structure is a hierarchy by construction and is estimated to explain the data as a hierarchy. A further benefit is that the result is a single generative model rather than a collage, so it is internally consistent, assigns cells probabilistically with uncertainty over paths, and can be evaluated by likelihood on held-out cells. The price is a substantially more complex model with more hyperparameters, greater sensitivity to initialisation and the growth schedule, and more ways to fail silently, so the simpler pipeline remains a necessary baseline.

**Grading keywords:** a single objective lets the batch covariate absorb technical variation so the tree need not split on it (0.75); the representation is optimised for the hierarchy rather than having one imposed (0.5); one consistent generative model with path uncertainty and held-out likelihood (0.5); cost in complexity, hyperparameters and failure modes (0.5).

</details>

**Q5.** What is the structural limitation of a binary tree?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Every division in the latent hierarchy is into exactly two children, so any biological structure that is not binary has to be forced into a sequence of binary splits. A progenitor that gives rise to four fates simultaneously must be represented as, for example, a split into two groups of two followed by further splits, which asserts an intermediate grouping and an order of divergence that may have no biological referent and will be read by anyone looking at the tree as though it did. A population that is organised as a continuous gradient rather than as discrete types has no natural split at all, yet the model must place one somewhere, so an arbitrary boundary is introduced and the gradient is reported as two states. More generally the tree asserts that structure is nested, so a cell state that is genuinely intermediate between two branches, or a programme shared across branches such as proliferation or an interferon response, cannot be represented as such and will be distributed across the tree. The mitigation is to treat the tree as a convenient summary rather than a claim, to check whether splits are supported by confident path probabilities, and to compare against a flat embedding where gradients remain visible.

**Grading keywords:** binary splits force non-binary structure into an arbitrary order with spurious intermediate groupings (0.75); continuous gradients get an arbitrary boundary and are reported as discrete states (0.5); nestedness cannot express intermediate cells or cross-branch programmes (0.5); mitigations, check path confidence and compare with a flat embedding (0.25).

</details>

**Q6.** How would you check that the learned hierarchy is not driven by batch?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The direct check is compositional: for every node of the tree, and especially for the splits near the root that determine the overall interpretation, compute the batch composition of the cells routed to each child and ask whether the split separates batches rather than cell types, since a split in which one child is almost entirely one batch is a technical split however biologically it is labelled. I would complement this with the ablation the paper itself uses, namely fitting TreeVAE without batch conditioning on the same data and asking whether the tree changes, since a hierarchy that is identical with and without the batch covariate has either no batch problem or a batch problem the covariate cannot address. A third check is to hold out an entire batch, fit on the remainder and route the held-out cells, which tests whether the structure generalises across provenance rather than encoding it. I would also compute standard integration diagnostics on the latent representation, reporting batch mixing alongside biological conservation since either is trivially maximised alone, and inspect the genes that the routers rely on at each split for technical signatures such as mitochondrial, ribosomal or dissociation-stress genes. Finally I would verify stability across seeds and subsamples, because an unstable split near the root cannot support any interpretation whether or not it is batch-driven.

**Grading keywords:** per-node batch composition, especially at splits near the root (0.75); the no-batch-conditioning ablation (0.5); hold out a whole batch and route it (0.5); integration metrics reporting mixing and conservation together (0.5); inspect router genes for technical signatures; seed and subsample stability (0.5).

</details>

**Q7.** What does a path probability give you that a Leiden label does not?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A Leiden clustering assigns each cell to exactly one cluster, so a cell that sits genuinely between two states receives the same kind of label as a cell at the centre of a well-defined population and the difference between them is invisible in the output. A path probability instead records, at each split, how confidently the cell belongs on each side, so a cell with probabilities of around zero point five five and zero point four five at the first split is explicitly identified as ambiguous, and that ambiguity is itself a finding rather than a nuisance, since intermediate cells are often the biologically interesting ones in a differentiation. The probabilities also aggregate into evidence about the model: if the cells routed through a node are mostly near-even, the split is not supported by the data and should not be interpreted, which is a form of internal validation that a hard clustering cannot provide. During training the same quantity makes the objective well behaved, because a cell contributes to the reconstruction loss of several leaves in proportion to its path probability rather than being committed to one, which avoids the brittleness of hard assignment early in fitting.

**Grading keywords:** hard labels make ambiguous and unambiguous cells indistinguishable (0.5); path probabilities expose per-cell ambiguity, which is biologically informative for intermediates (0.75); aggregated low confidence at a node indicates an unsupported split, giving internal validation (0.75); soft assignment also stabilises training (0.25).

</details>

**Q8.** When would you prefer scVI plus Leiden over scTree?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** I would prefer the simpler pipeline whenever a hierarchy is not the object of interest, which covers most routine analysis: if the goal is to identify populations, transfer labels from a reference, or produce an integrated embedding for visualisation, then a flat clustering answers the question and a tree adds assumptions without benefit. I would also prefer it when the biology is not plausibly hierarchical, for instance when the dominant structure is a continuous gradient or when a shared programme such as proliferation or an interferon response cuts across cell types, since a binary tree misrepresents both. Practical considerations matter as well: scVI with Leiden has far fewer hyperparameters, is widely used and therefore better understood in its failure modes, is much cheaper to fit and to refit when parameters change, and is what reviewers and collaborators will expect as a baseline, so it should in any case be run alongside scTree rather than replaced by it. I would turn to scTree when a nested organisation is genuinely the question, for example when the aim is to describe an immune lineage structure or to obtain a single consistent multi-level annotation with uncertainty rather than a set of mutually inconsistent clusterings at different resolutions.

**Grading keywords:** prefer the simple pipeline when a hierarchy is not the question, naming concrete goals (0.75); prefer it when the structure is continuous or has cross-cutting programmes (0.5); practical reasons, fewer hyperparameters, cost, familiarity, and it should be run as a baseline regardless (0.5); scTree when nested structure with uncertainty is genuinely the object (0.5).

</details>

**Q9.** Design an evaluation that would convince you the learned hierarchy is biologically meaningful.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** I would require three kinds of evidence. The first is correspondence with an independent annotation: the leaves should recover known cell types, measured by adjusted Rand index or normalised mutual information against labels that were not used in fitting, and the internal nodes should group those types in a way that matches established relationships, for instance separating lymphoid from myeloid before separating their subsets, with the comparison made against labels derived from an orthogonal source such as protein measurement or sorting rather than from the same expression pipeline. The second is stability, since a tree is a model selection and trees are notoriously unstable: I would refit across seeds, across subsamples of the cells and with a held-out batch, and report how often each split is recovered, interpreting only the splits that are reproducible and explicitly declining to interpret those near the root that are not, because a reordering at the root changes the entire reading. The third is that the hierarchy must do work that a flat clustering cannot: I would check that the internal nodes correspond to coherent shared expression programmes rather than being arbitrary groupings, that cells with low path confidence at a node are genuinely intermediate by independent criteria, and that annotating a new dataset by routing it through the tree transfers labels at least as well as a flat reference-mapping approach. Throughout I would report batch composition per node and biological-conservation and batch-mixing metrics together, and I would state plainly that a hierarchy of expression similarity is not a lineage, so any developmental reading requires lineage-tracing evidence that this analysis does not provide.

**Grading keywords:** correspondence of leaves and internal nodes with independent, non-expression-derived annotation (0.75); stability across seeds, subsamples and a held-out batch, with per-split recovery frequency and refusal to interpret unstable root splits (0.75); the hierarchy must add value, coherent node programmes, validated intermediates, competitive label transfer (0.75); per-node batch composition with both metric families; the hierarchy-is-not-a-lineage caveat (0.5).

</details>

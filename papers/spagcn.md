# SpaGCN: Spatial Domains from Expression, Location and Histology

**Paper:** Hu, J., Li, X., Coleman, K., Schroeder, A., Ma, N., Irwin, D. J., Lee, E. B., Shinohara, R. T. & Li, M. "SpaGCN: integrating gene expression, spatial location and histology to identify spatial domains and spatially variable genes by graph convolutional network." *Nature Methods* 18, 1342–1351 (2021). [doi:10.1038/s41592-021-01255-8](https://doi.org/10.1038/s41592-021-01255-8)
**Lecture link:** **L10 (spatial) — the worked example of a graph convolutional network.** The other L10 worked example is [scDOT](papers/scdot.md) for optimal transport. Compare [STAGATE](papers/spatialglue.md) (graph *attention* autoencoder), [SpatialGlue](papers/spatialglue.md) (dual attention, multi-omics) and [GraphReg](papers/graphreg.md) (a GNN on a very different graph).
**Keywords:** SpaGCN, spatial domain, graph convolutional network, GCN, adjacency matrix, edge weight, length scale, z dimension, histology, H&E, RGB channels, Visium, Leiden initialisation, iterative clustering, deep embedded clustering, Student t similarity, auxiliary target distribution, KL divergence, self-training, spatially variable gene, SVG, meta-gene, domain-level differential expression, Moran's I

> **TL;DR.** Clustering spots by expression alone ignores the fact that neighbouring spots are usually the same tissue. SpaGCN fixes this in the *graph*, not in the loss: it builds a spot graph in which proximity combines $x$, $y$ **and a $z$ coordinate derived from the H&E image**, so that two spots are neighbours when they are both physically close and histologically similar. One graph-convolution layer averages each spot's expression with its neighbours' — smoothing in tissue space — and the smoothed representation is then clustered by **deep embedded clustering**: initialise with Leiden, compute a soft assignment to centroids with a Student-$t$ kernel, sharpen it into an auxiliary target distribution, and train the GCN and the centroids to minimise the KL divergence between the two. The resulting domains are contiguous by construction, and SpaGCN then reports the genes that mark each domain.

> **🧭 EXAM USE.** (1) The **$z$ dimension** — where histology enters and what it buys; (2) the **edge weight** and the role of the length scale $l$; (3) **why a GCN is the right inductive bias** for spatial data, and what it costs; (4) the **self-training loop** — $q$, $p$, and why you need the auxiliary distribution at all; (5) the standard criticism: smoothing methods are evaluated with smoothness metrics.

---

## 1. The problem

Spot-based spatial transcriptomics gives expression plus coordinates. A **spatial domain** is a contiguous tissue region with a coherent molecular profile — a cortical layer, a tumour core, an invasive margin — and having a discrete label for each gives you a vocabulary for comparing tissues: as the lecture puts it, one can then say that in a mouse with Alzheimer-like pathology the volume of one domain increases while two others retract.

Run Leiden on expression alone and you get clusters that ignore geometry: spots assigned to the same cluster can be scattered across the section, and a cortical layer that differs only subtly from its neighbour is lost in the noise of a single sparse spot. Conversely, clustering coordinates alone just partitions space.

The naive fix, shown in the lecture as the step from "Louvain on scRNA-seq" to "Louvain on spatial data", is to append $x$ and $y$ to the feature vector and build the similarity graph in the enlarged space. SpaGCN does something more deliberate, in two respects: the spatial information defines the **graph** rather than extra features, and the graph also carries **histology**.

---

## 2. Inputs → outputs

| | Object | Detail |
|---|---|---|
| **In** | Expression matrix | spots × genes (Visium in the worked example) |
| **In** | Coordinates | $(x,y)$ per spot |
| **In** | H&E image | the histology image of the same section |
| **In** | Hyperparameters | length scale $l$; number of clusters (or a resolution for the Leiden initialisation) |
| **Out** | Domain label | one per spot, spatially contiguous |
| **Out** | SVGs / meta-genes | genes marking each domain |

---

## 3. The $z$ dimension — where histology enters

Each spot becomes a vertex with coordinates $(x, y, z)$. The third coordinate is built from the image:

- take the image patch around the spot and compute the **mean of each RGB channel** over that patch;
- combine those into a single value, rescaled using the **variance of the mean channel values across all patches in the tissue**, so that $z$ is on a comparable scale to $x$ and $y$ and so that its influence adapts to how much histological variation the section actually contains.

$z$ therefore encodes **histological similarity**: two spots that are physically adjacent but sit on different sides of a tissue boundary — a stained lesion against normal parenchyma — get different $z$ and are pushed apart in the graph despite their physical proximity.

This is a cheap and rather elegant piece of multi-modality: the image is not encoded by a vision model, it contributes one scalar. The price is exactly that — one scalar from mean colour cannot represent texture, nuclear morphology or cell density, which is what a modern pathology foundation model ([UNI, Virchow, CONCH](papers/pathology-foundation-models.md), or [H&Enium](papers/henium.md)) would supply. If the staining is uneven across the slide, $z$ picks up the artefact.

---

## 4. The graph

Vertices are spots, joined by **undirected weighted** edges. The weight falls off with distance in the three-dimensional $(x,y,z)$ space:

$$w(u,v) \;=\; \exp\!\left(-\frac{d(u,v)^2}{2\,l^2}\right)$$

a Gaussian (radial basis) kernel, stored as an $N\times N$ **adjacency matrix** $A$.

**The length scale $l$ is the method's main knob.** It sets the physical radius over which expression is averaged. Too small and the graph is nearly diagonal, so the GCN does almost nothing and the result reverts to expression-only clustering; too large and every spot is averaged with half the section, domains merge and small structures disappear. $l$ is a user-tuned hyperparameter, which means the spatial scale of the answer is chosen by the analyst rather than learned — a fair point to raise in a critique, and one reason domain counts are not comparable across studies.

---

## 5. The GCN layer

A graph convolutional layer updates each vertex from its neighbours. In the compact form used in the lecture,

$$H^{(t+1)} \;=\; \mathrm{ReLU}\!\big(A\,H^{(t)}\,B\big)$$

with $H^{(t)}$ the matrix of vertex features (initialised from expression, in practice from its principal components), $A$ the weighted adjacency and $B$ a learned weight matrix. Two things are worth saying explicitly because they are standard exam material:

- **Multiplying by $A$ is a weighted average over neighbours.** That is the whole spatial inductive bias: the representation of a spot is pulled towards the representations of the spots around it, so nearby spots end up with similar embeddings and clusters come out contiguous *without any spatial term in the objective*.
- **$B$ is shared across all vertices**, exactly as a convolution filter is shared across positions in a CNN. That is what makes it a *convolution*: the same transformation is applied everywhere, so the number of parameters does not grow with the number of spots and the model generalises across the tissue.

The cost is the mirror image of the benefit: a GCN *is* a smoother. Stack too many layers, or use too large an $l$, and you get **over-smoothing** — all vertices converge to similar representations and real boundaries are erased. SpaGCN uses a shallow network for this reason.

---

## 6. Iterative clustering (deep embedded clustering)

Training is unsupervised and self-supervised in the DEC style. There are no labels, so the model bootstraps its own targets.

1. **Initialise** cluster assignments with **Leiden clustering in gene space**, and set the centroids $\mu_j$ to the means of those clusters.
2. **Soft assignment.** For embedded spot $h_i$ and centroid $\mu_j$, compute a similarity with a Student-$t$ kernel,
   $$q_{ij}=\frac{\big(1+\lVert h_i-\mu_j\rVert^2\big)^{-1}}{\sum_{j'}\big(1+\lVert h_i-\mu_{j'}\rVert^2\big)^{-1}},$$
   read as the probability that spot $i$ belongs to cluster $j$. The heavy-tailed kernel keeps gradients alive for spots far from every centroid, where a Gaussian would vanish.
3. **Auxiliary target distribution.** Sharpen $q$ into a target $p$ by squaring and normalising by cluster frequency,
   $$p_{ij}=\frac{q_{ij}^2/f_j}{\sum_{j'} q_{ij'}^2/f_{j'}},\qquad f_j=\sum_i q_{ij}.$$
   Squaring emphasises the assignments the model is already confident about; dividing by the cluster frequency stops large clusters from swallowing everything.
4. **Loss.** $\mathcal{L}=\mathrm{KL}(P\,\Vert\,Q)=\sum_i\sum_j p_{ij}\log\frac{p_{ij}}{q_{ij}}$, minimised with respect to **both the GCN parameters and the centroids**.

**Why an auxiliary distribution at all?** Minimising a divergence between $q$ and itself is vacuous; the model needs a target, and without labels the only available one is a sharpened version of its own current belief. $p$ is treated as fixed within an update, so the step is "move towards a more confident version of what you currently think", which is self-training. The known risk is **confirmation bias**: an initialisation error is reinforced rather than corrected, which is why the Leiden initialisation matters and why results depend on it.

---

## 7. Outputs beyond the labels

Having domains, SpaGCN reports what distinguishes them: genes enriched in one domain relative to its neighbouring domains, and **meta-genes** — combinations of genes built up to mark a domain when no single gene does so cleanly. Because the domains are spatially contiguous, these are effectively spatially variable genes defined with respect to a tissue structure, which is more interpretable than a global spatial-autocorrelation statistic such as **Moran's I** that reports only that a gene is spatially organised, not where.

---

## 8. Limitations and criticism

- **Smoothing method, smoothness metric.** Spatial-domain methods are routinely scored with Moran's I or with contiguity measures, which any smoother improves by construction. The honest evaluation is agreement with an *independent* annotation — manually annotated cortical layers in the DLPFC data are the standard — reported as ARI, and even that rewards methods whose spatial scale matches the annotator's.
- **$l$ and the number of clusters are both chosen by the user**, so the spatial scale and the granularity of the answer are inputs, not findings.
- **Histology is one scalar from mean RGB**: no texture, no morphology, and vulnerable to staining and illumination artefacts. Replacing $z$ with a pathology-foundation-model embedding is the obvious extension.
- **Self-training amplifies initialisation errors**; the Leiden starting point is doing more work than the GCN in easy cases.
- **One section at a time.** Nothing aligns domains across sections or samples, so comparing a condition against a control means matching domains after the fact.
- **Spots, not cells.** A Visium spot contains several cells, so a "domain" is a region of mixed composition; whether it corresponds to a cell type, a niche or an anatomical structure is left to interpretation.

---

## 9. Cheat sheet

| | |
|---|---|
| **Task** | Partition a tissue section into spatially contiguous molecular domains |
| **Inputs** | spots × genes, $(x,y)$, H&E image; hyperparameters $l$ and cluster number |
| **$z$** | mean RGB of the image patch per spot, scaled by the variance of patch means across the tissue |
| **Graph** | undirected, weighted; $w(u,v)=\exp(-d(u,v)^2/2l^2)$ in $(x,y,z)$; adjacency $A$, $N\times N$ |
| **Layer** | $H \leftarrow \mathrm{ReLU}(A H B)$; $A$ = neighbour averaging, $B$ shared across vertices |
| **Clustering** | DEC: Leiden init → Student-$t$ soft assignment $q$ → sharpened target $p$ → minimise $\mathrm{KL}(P\Vert Q)$ over GCN weights and centroids |
| **Outputs** | domain labels, domain-enriched genes, meta-genes |
| **Key knob** | length scale $l$ — sets the physical smoothing radius |
| **Failure modes** | over-smoothing, confirmation bias from the initialisation, staining artefacts entering $z$ |

---

## 10. Exam-style questions

**Q1. The three inputs (3 pts).** (a) Which three sources of information does SpaGCN use, and how does each enter the model? (2 pts) (b) What does the histology contribute that coordinates alone cannot? (1 pt)

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** SpaGCN uses gene expression, spatial location and histology. Gene expression provides the feature vector of each vertex, in practice after dimensionality reduction, and is what the graph convolution propagates and what the clustering ultimately acts on. Spatial location provides two of the three coordinates used to measure distance between spots, and therefore determines which spots are connected in the graph and how strongly. Histology enters as a third coordinate, $z$, computed from the H&E image by taking the mean of each colour channel over the image patch around a spot and rescaling it using the variance of those patch means across the whole tissue, so that the scale of $z$ is comparable to that of $x$ and $y$ and adapts to how much histological variation the section contains. The crucial structural point is that neither location nor histology ever becomes a feature of the model: both act only through the graph, by setting the edge weights, while the features that are transformed and clustered are purely transcriptomic. What histology contributes that coordinates cannot is a notion of tissue identity that is not a function of position. Two spots can be physically adjacent and yet lie on opposite sides of a boundary, for example a lesion abutting normal parenchyma or a tumour nest against stroma, and in a purely spatial graph they would be strong neighbours and would be averaged together, blurring exactly the boundary of interest. Because the image reflects that boundary through differences in staining, the two spots receive different $z$ values, their distance increases, the edge between them is downweighted and the boundary survives the smoothing. In effect the histology supplies a prior on where domains are allowed to end, obtained from a modality that is cheap, already acquired with every section, and independent of the sparse transcriptomic signal.

**Grading keywords:** three sources named (0.5); expression as vertex features, location and histology as graph structure only, not features (1.0); $z$ from mean RGB of the patch, rescaled by the variance of patch means across the tissue (0.5); histology separates physically adjacent spots across a tissue boundary, preserving boundaries that spatial smoothing would blur, from an independent and already-available modality (1.0).

</details>

**Q2. The graph and the length scale (3 pts).** (a) Write the edge weight and explain each part. (1.5 pts) (b) What happens to the result when $l$ is far too small, and when it is far too large? Why is it a problem that $l$ is chosen by the user? (1.5 pts)

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The edge weight between two spots $u$ and $v$ is $w(u,v)=\exp(-d(u,v)^2/2l^2)$, where $d$ is the Euclidean distance in the three-dimensional space formed by the two spatial coordinates and the histology-derived $z$ coordinate, and $l$ is a user-set length scale. This is a Gaussian or radial-basis kernel: the weight is one for coincident spots and decays smoothly towards zero with the square of the distance, so that spots which are both physically close and histologically similar are strongly connected, while distance in either space weakens the edge. The weights are collected into an $N \times N$ symmetric adjacency matrix, and because the decay is smooth rather than a hard cut-off, every pair of spots is formally connected, with distant pairs contributing negligibly. If $l$ is far too small the exponential collapses almost to zero for every pair except a spot with itself, so the adjacency matrix is effectively the identity, the graph convolution averages each spot with nothing but itself, and the method degenerates into clustering unsmoothed expression, which is the expression-only baseline it was built to improve on. If $l$ is far too large all weights approach one, every spot is averaged with the entire section, the embeddings of all spots converge, and the domains either merge into one or are driven by whatever faint structure survives, with small anatomical structures disappearing entirely. The problem with $l$ being a user hyperparameter is that it sets the physical scale at which the answer is produced, so the size of the domains that can be found is an input rather than a finding; an analyst who expects large domains can obtain them, the number of domains is also set by the user through the initialisation, and results are therefore not comparable across studies that chose differently. A more satisfactory design would select $l$ by an objective criterion, for example stability of the partition across a range of values, or treat the scale as something to be inferred rather than assumed.

**Grading keywords:** formula with the Gaussian/RBF form, $d$ in $(x,y,z)$, symmetric adjacency (1.0); smooth decay rather than hard cut-off (0.5); $l$ too small gives a near-identity adjacency and reverts to expression-only clustering (0.5); $l$ too large over-smooths and merges domains (0.5); the spatial scale is an input not a finding, results not comparable across studies, with a proposed fix (0.5).

</details>

**Q3. The GCN layer (3 pts).** (a) Write the layer and explain the role of $A$ and of $B$. (1.5 pts) (b) In what sense is this a convolution? (0.75 pts) (c) What is over-smoothing and why does it constrain the architecture? (0.75 pts)

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The layer computes $H^{(t+1)}=\mathrm{ReLU}(A H^{(t)} B)$, where $H^{(t)}$ holds the current feature vector of every vertex as rows, $A$ is the weighted adjacency matrix and $B$ is a learned weight matrix. Multiplying by $A$ replaces each vertex's feature vector by a weighted sum of its neighbours', so this step is a neighbourhood average and is the entire spatial inductive bias of the model: it pulls the representation of each spot towards those of the spots around it, which is why the resulting clusters come out spatially contiguous even though the clustering objective contains no spatial term at all. Multiplying by $B$ applies a learned linear transformation to the averaged features, mixing the feature dimensions, and the non-linearity follows. It is a convolution in the same sense that a CNN layer is one: the filter parameters in $B$ are shared across every vertex in the graph, exactly as a CNN's kernel is shared across every position in an image, so the same transformation is applied everywhere, the parameter count does not grow with the number of spots, and what is learned at one place in the tissue transfers to every other place. The difference from a CNN is only that the neighbourhood is defined by an irregular weighted graph rather than by a regular grid. Over-smoothing is the phenomenon that repeated neighbourhood averaging drives the representations of all vertices towards one another, since each application of $A$ is a diffusion step and iterating it converges towards a state in which connected vertices are indistinguishable. It constrains the architecture because the very operation that supplies the useful spatial prior destroys the signal when applied too often: a deep stack of graph convolutions would erase the boundaries the method exists to find, so SpaGCN uses a shallow network, and the same consideration limits how large the length scale can usefully be, since a wide kernel and a deep stack both amount to averaging over a larger neighbourhood.

**Grading keywords:** formula, $A$ = weighted neighbour average and the source of spatial contiguity without a spatial loss term, $B$ = learned feature transformation (1.5); convolution because $B$ is shared across all vertices, as a CNN kernel is shared across positions, with constant parameter count (0.75); over-smoothing defined as diffusion towards indistinguishable representations, forcing a shallow network and bounding $l$ (0.75).

</details>

**Q4. The clustering loop (4 pts).** (a) Describe the four steps of the iterative clustering. (2 pts) (b) What is $q_{ij}$, and why a Student-$t$ kernel? (1 pt) (c) Why is an auxiliary target distribution needed, and what is the risk of this scheme? (1 pt)

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The loop has four steps. First, cluster assignments are initialised by running Leiden clustering on the gene-expression data, and the cluster centroids are set to the means of the resulting groups in the embedding. Second, a soft assignment is computed: for each embedded spot $h_i$ and each centroid $\mu_j$, a Student-$t$ kernel gives $q_{ij}=(1+\lVert h_i-\mu_j\rVert^2)^{-1}$, normalised over $j$, which is read as the probability that spot $i$ belongs to cluster $j$. Third, an auxiliary target distribution $p$ is formed by squaring the $q$ values and dividing by the cluster frequencies before renormalising, which sharpens the confident assignments and prevents large clusters from dominating. Fourth, the Kullback–Leibler divergence from $Q$ to $P$ is minimised with respect to both the GCN parameters and the centroid positions, so that the embedding and the clusters are refined together, and the cycle repeats with a freshly computed $q$. The quantity $q_{ij}$ is a soft cluster membership, a similarity between a spot's embedding and a centroid turned into a distribution over clusters. The Student-$t$ kernel is used rather than a Gaussian because it is heavy-tailed: a spot far from every centroid still receives non-negligible similarity and therefore a usable gradient, whereas under a Gaussian its similarities would underflow and it would stop contributing to training, which matters precisely for the ambiguous spots at domain boundaries that the model most needs to resolve. An auxiliary distribution is needed because the training is unsupervised and there is no target to compare $q$ against; minimising a divergence between $q$ and itself is vacuous, so the only available target is a sharpened version of the model's own current belief, treated as fixed within an update. The procedure is therefore self-training, and the step amounts to moving towards a more confident version of what the model already thinks. The risk is confirmation bias: a mistake present in the initialisation, or an early error, is reinforced rather than corrected, because the target is derived from the belief being trained, so the method can converge confidently to a wrong partition, and this is why the quality of the Leiden initialisation matters so much and why the result depends on it.

**Grading keywords:** four steps in order, Leiden initialisation, soft assignment, sharpened target, KL minimised over GCN weights and centroids (2.0); $q_{ij}$ = soft membership; Student-$t$ is heavy-tailed so distant spots keep usable gradients, which matters at boundaries (1.0); no labels so the target must come from the model's own belief, self-training, risk of confirmation bias and dependence on the initialisation (1.0).

</details>

**Q5. Evaluation and fairness (3 pts).** How would you evaluate SpaGCN against competing spatial-domain methods, and which metrics would you avoid? Name one metric that is unfair here and explain why.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The only evaluation that can establish correctness is agreement with an annotation produced independently of any of the methods being compared, for example the manually annotated cortical layers of the dorsolateral prefrontal cortex sections that have become the standard benchmark in this area, scored with the adjusted Rand index or a similar chance-corrected partition-agreement measure, reported per section rather than pooled so that variability across sections is visible. All methods must receive the same preprocessing, the same number of clusters and, as far as possible, the same tuning effort, since the number of domains and the smoothing scale are user inputs here and an advantage obtained by tuning only one method is not an advantage of the method. I would also report stability, by rerunning each method across seeds and across a range of its spatial-scale parameter, because a partition that changes substantially under either is not a finding about the tissue. The metrics to avoid are the spatial-coherence measures, and Moran's I is the clearest example of an unfair one. Moran's I measures spatial autocorrelation and therefore rewards any procedure that makes neighbouring spots more similar; SpaGCN's entire mechanism is a weighted average over neighbours, so it increases spatial autocorrelation by construction, and a method that simply smoothed the data heavily and clustered the result would score better still while being less informative. Using it to compare a smoothing method against a non-smoothing one measures how much smoothing each does rather than how well either recovers tissue structure, which is the textbook case of a metric aligned with a method's inductive bias. The same objection applies to domain contiguity or compactness scores, and in a tissue that is genuinely disordered, such as a tumour, these metrics actively penalise the correct answer.

**Grading keywords:** independent manual annotation such as DLPFC layers, chance-corrected agreement such as ARI, reported per section (1.0); equal preprocessing, equal cluster number, equal tuning, plus stability across seeds and across the scale parameter (0.75); Moran's I named as unfair, because smoothing raises spatial autocorrelation by construction (0.75); the same objection extends to contiguity measures, and disordered tissue is penalised (0.5).

</details>

---

## Sources

- Hu, J. *et al.* *Nature Methods* 18, 1342–1351 (2021).
- ML4G lecture 10 (spatial), slides on the $z$ dimension, the edge weight, the GCN layer and the iterative clustering loop.
- Xie, J., Girshick, R. & Farhadi, A., "Unsupervised deep embedding for clustering analysis" (ICML 2016), for the $q$/$p$ self-training scheme SpaGCN's clustering follows.

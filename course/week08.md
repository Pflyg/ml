# Week 8 — Batch Correction, Clustering, Differential Expression and Annotation

**Course week:** ML4Genomics, ETH Zürich — Week 8.
**Source:** structure and self-check questions from [julencw/ml4genomics-eth](https://github.com/julencw/ml4genomics-eth) (Autumn 2024 course notes), expanded here.
**Related pages:** [Harmony](papers/harmony.md), [scVI](papers/scvi.md), [Seurat WNN](papers/seurat-wnn.md), [GAMMI](papers/gammi.md), [Garfield](papers/garfield.md), [ML pitfalls](papers/ml-pitfalls.md).
**Keywords:** batch effect, ComBat, empirical Bayes, Harmony, soft clustering, CCA, iNMF, MNN, scVI, conditional VAE, clustering, k-means, hierarchical clustering, community detection, Louvain, Leiden, modularity, cell type versus cell state, differential expression, Wilcoxon rank-sum, DESeq2, GSEA, enrichment score, permutation testing, FDR, marker-based annotation, reference-based annotation, GSVA

> **🔑 WHAT → WHY → HOW**
>
> | | |
> |---|---|
> | **What** | The four steps between a cleaned count matrix and a biological result |
> | **Why** | They are what turn a matrix into cell types, populations and gene-expression changes |
> | **How** | Batch correction → clustering → differential expression → annotation, in that order |

> **TL;DR.** The pipeline has one governing tension, stated by the course as the goal of batch correction: **mix batches well within a cluster, but conserve the biological signal across clusters.** Every method here is a point on that trade-off, and when batch and biology are confounded no method can satisfy both.

> **🧭 HOW TO USE THIS.** The pipeline reference. Be ready to (i) define batch effect and name three correction families, (ii) give the count model and which method uses it, (iii) say why traditional clustering fails and what replaces it, (iv) walk Louvain from matrix to clusters, (v) test differential expression, (vi) say what GSEA is for, and (vii) name the two annotation strategies with their caveats.

---

## 1. Batch correction

🧮 **What a batch effect is.** Technical variability arising from culturing and sequencing groups of cells separately, so the variation correlates with technical factors: laboratory, time of day, instrument, reagent lot. scRNA-seq is especially exposed because the technology is highly sensitive to conditions.

⚖️ **Why it must be addressed.** Uncorrected, it produces spurious associations between expression and technical factors, and in clustering it produces clusters that are batches rather than cell types.

### The three families

| Family | Methods | Mechanism |
|---|---|---|
| **Regression-based** | **ComBat** | Model expression as a function of the batch variable and subtract the batch term. ComBat uses an **empirical Bayes** framework, estimating batch effects and **shrinking them toward the overall mean**, which stabilises estimates when batches are small |
| **Dimensionality reduction / alignment** | **[Harmony](papers/harmony.md)**, **CCA**, **iNMF**, **MNN** | Harmony applies **soft clustering** in an embedding, then finds the correction minimising batch effect within each cluster by **maximising batch diversity within clusters**, iterating to convergence. CCA finds linear combinations maximally correlated across batches. iNMF decomposes into shared and batch-specific non-negative factors. MNN aligns using **mutual nearest neighbours** across batches |
| **Deep learning** | **[scVI](papers/scvi.md)** and conditional VAEs | Condition the model on batch so the latent space is independent of it; scVI additionally models counts with a negative binomial rather than correcting a transformed matrix |

⚖️ **Harmony's iterate-between-clustering-and-correction structure is the clever part.** Correcting globally would remove biology, because a global shift cannot distinguish batch from cell type. Correcting *within soft clusters* means the correction is applied where cells are comparable, and the soft assignment means a cell near a boundary is not forced into one group.

⚖️ **When none of this works.** If batch is **confounded with biology** — one batch mostly tumour, another mostly normal, which is common because studies are designed around conditions — then the batch direction and the biological direction are the same direction in the data, and any method that removes one removes the other. This is the [GAMMI](papers/gammi.md) argument, and the reason correction strength must be reported as a curve rather than a single operating point.

---

## 2. Clustering

🧮 **Four challenges:** high dimensionality (thousands of genes and cells); **rare cell types**, which small clusters make easy to miss; batch effects, which create spurious clusters; and dropout zeros.

| Strategy | Methods | Character |
|---|---|---|
| **k-means** | SC3, RaceID, SIMLR | Partitions into k clusters by means; **k must be specified in advance** |
| **Hierarchical** | CIDR, BackSPIN, pcaReduce | Each cell starts as its own cluster, most similar clusters merge iteratively until a stopping criterion |
| **Community detection** | **Louvain**, **Leiden** | Cells are nodes, expression similarity defines edges, and densely connected subgraphs are found |

### Louvain

🧮 **The algorithm.** Maximise **modularity** — the density of edges within clusters compared with what would be expected between them. Assign each node to its own cluster; repeatedly move nodes to a neighbouring cluster whenever this improves modularity; then **aggregate each cluster into a supernode** and repeat the whole procedure on the condensed graph, until no further improvement is possible.

### Leiden

🧮 **What it fixes.** After the node-moving phase, Leiden adds a **refinement step** that splits clusters into their connected components, guaranteeing every cluster is **internally well-connected**. This addresses Louvain's known failure of producing disconnected or poorly structured clusters, and is usually faster as well.

⚖️ **Why community detection won.** Traditional methods assume a geometry — k-means assumes roughly spherical, equally sized clusters in a metric space — that single-cell data violates: clusters are elongated, vary by orders of magnitude in size, and sit in a space where Euclidean distance is unreliable at high dimension. A k-nearest-neighbour graph keeps only the **local** distance comparisons, which are the ones that survive, and discards the global ones, which do not.

⚖️ **Resolution is the parameter that matters and is rarely reported honestly.** Modularity optimisation has a known resolution limit and a resolution parameter; changing it changes the number of clusters, so "we found 14 cell types" is a statement about a parameter as much as about the tissue.

---

## 3. Differential expression

🧮 **Cell types vs cell states.** **Types** are distinct categories sharing morphology, function and expression, defined by type-specific marker genes. **States** are functional conditions a cell can adopt — quiescent, proliferative, differentiated — are **more dynamic**, and change in response to environment or developmental signals.

🧮 **Testing.** The **Wilcoxon rank-sum test** is the common non-parametric choice for comparing a gene between two groups of cells; **DESeq2**'s negative-binomial-based test is the model-based alternative.

⚖️ **The double-dipping problem, which the course does not raise but which belongs here.** Clusters are defined by expression, and then the same expression data is tested for differences between clusters. The genes that defined a cluster are guaranteed to come out significant, so the p-values are not valid, and this is the single most common statistical error in single-cell analysis. Remedies include data splitting, selective-inference corrections, and treating marker p-values as descriptive rankings rather than as tests.

### GSEA

🧮 **Gene Set Enrichment Analysis, in four steps:**

| Step | Operation |
|---|---|
| **1. Rank** | Order all genes by differential expression between two conditions |
| **2. Enrichment score** | Walk the ranked list, adding when a gene is in the set and subtracting when not; the running maximum is the score, **normalised by gene-set size** |
| **3. Significance** | **Permutation testing**, then adjustment for multiple hypotheses to control the **false discovery rate** |
| **4. Interpret** | Enriched sets name processes and pathways differentially regulated between the conditions |

⚖️ **Why GSEA rather than a list of significant genes.** A threshold-based list discards the many genes with modest coordinated shifts, which is precisely the signature of a pathway being regulated; GSEA uses the whole ranking and so detects coordinated small changes that no individual gene's p-value would reveal. The cost is that results are only as good as the gene-set database, which is incomplete, redundant and biased toward well-studied biology.

---

## 4. Cell type annotation

| Strategy | How it works | When to use |
|---|---|---|
| **Marker-based** | Compare expression against a reference database of known marker genes; typically cluster first, then assign a type to each cluster from its markers. **GSVA** (Gene Set Variation Analysis) estimates gene-set activity per cell, letting marker-set activity be compared across cells | Cell types are **well characterised** with known markers |
| **Reference-based** | Compare each cell's profile against a reference dataset of annotated cells and assign the closest match | Types are **not well characterised** or markers are unknown |

⚖️ **The caveats, which mirror each other.** Reference-based annotation requires a high-quality reference and can only return types the reference contains, so a novel population is silently assigned to its nearest catalogued neighbour. Marker-based annotation inherits the cluster boundaries, so a rare type merged into a larger cluster is never annotated at all, and it depends on markers that are often not as specific as the database implies. Both are **closed-vocabulary**: neither can report "this is something not in the list", which is the recurring critique across this site's annotation and niche-transfer pages.

---

## Understanding questions

**Q1.** What is a batch effect and what are the three main ways to correct for it?

<details>
<summary>Show answer & key points</summary>

**Answer.** A batch effect is unwanted technical variability introduced when groups of cells or samples are cultured, prepared and sequenced separately, so that measured variation correlates with technical factors rather than with biology. Typical sources are the laboratory, the operator, the day or time of processing, the instrument, and the reagent lot, and single-cell data is particularly exposed because the protocols are highly sensitive to handling. It matters because uncorrected it produces spurious associations between expression and technical variables and, in clustering, produces clusters that correspond to batches rather than cell types. Three families of correction exist. Regression-based methods model expression as a function of the batch variable and remove the fitted batch term, with ComBat the standard example, using an empirical Bayes framework that estimates batch effects and shrinks them toward the overall mean so that estimates remain stable when batches contain few samples. Alignment and dimensionality-reduction methods instead match the data across batches in a lower-dimensional space: Harmony performs soft clustering in an embedding and then applies, iteratively, the correction that maximises batch diversity within each cluster, canonical correlation analysis finds linear combinations maximally correlated across batches, integrative non-negative matrix factorisation separates shared from batch-specific non-negative factors, and mutual-nearest-neighbour methods align using pairs of cells that are each other's nearest neighbours across batches. Deep learning methods condition a generative model on the batch variable so that the latent space is independent of it, with scVI the standard example, which additionally models raw counts with a negative binomial rather than correcting a transformed matrix. The governing constraint on all three is that correction must mix batches within a cluster while conserving biological differences between clusters, and where batch is confounded with biology no method can do both.

**Key points:** unwanted technical variability from separate culturing, preparation and sequencing, correlated with laboratory, operator, day, instrument and reagent lot, with single-cell especially sensitive; it causes spurious expression-technical associations and clusters that are batches not cell types; regression methods subtract a fitted batch term, ComBat using empirical Bayes shrinkage toward the overall mean for stability with small batches; alignment and dimensionality-reduction methods including Harmony's iterative soft clustering maximising within-cluster batch diversity, CCA, integrative NMF separating shared from batch-specific factors, and mutual nearest neighbours; deep learning conditioning a generative model on batch so the latent space is independent, as scVI does while modelling raw counts with a negative binomial; the constraint is mixing within clusters while conserving between-cluster biology, impossible where batch and biology are confounded.

</details>

**Q2.** How can one probabilistically model (sc)RNA-seq counts, and which batch correction method uses this?

<details>
<summary>Show answer & key points</summary>

**Answer.** With a negative binomial distribution, which has a mean giving the expected expression and a dispersion giving the variability across cells beyond what the mean implies, and which is used because counts are overdispersed relative to the Poisson distribution that pure sampling would produce, the Poisson having only one parameter and therefore forcing the variance to equal the mean. The negative binomial can be derived as a Poisson whose rate is gamma-distributed across cells, so it reads naturally as technical sampling noise layered on genuine biological variation in the underlying expression level, with the dispersion quantifying the latter. A zero-inflated variant adds a probability of a structural zero to model dropout explicitly, although whether the additional component is required for identifier-based protocols is contested. The method that uses this modelling as part of batch correction is scVI, a variational autoencoder whose decoder outputs the parameters of a negative binomial likelihood over raw counts rather than reconstructing a log-transformed matrix, and which is conditioned on batch so that the latent representation is independent of it while library size appears as an explicit latent variable rather than being divided out beforehand. The advantage of this formulation over subtracting a batch term from transformed data is that the noise model is appropriate to the data, so uncertainty at low counts and at zeros is represented rather than imputed away, and the same fitted model supports normalisation, correction, imputation and differential expression within one coherent probabilistic framework instead of a sequence of independent transformations whose errors compound.

**Key points:** a negative binomial with mean and dispersion, used because counts are overdispersed relative to Poisson, whose single parameter forces variance to equal the mean; derivable as a Poisson with gamma-distributed rate, reading as sampling noise on genuine biological variation with dispersion measuring the latter, with a contested zero-inflated variant for dropout; scVI uses it, being a variational autoencoder whose decoder emits negative binomial parameters over raw counts rather than reconstructing a log matrix, conditioned on batch for an independent latent space with library size as an explicit latent variable; advantages over subtracting a batch term are an appropriate noise model representing uncertainty at low counts and zeros, and one coherent framework for normalisation, correction, imputation and differential expression instead of compounding independent transformations.

</details>

**Q3.** Why can't traditional clustering methods be applied to scRNA-seq directly, and what is used instead?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because the assumptions behind traditional methods are violated by the data. The matrix is high-dimensional, with thousands of genes measured across thousands of cells, and in high dimension Euclidean distances concentrate so that the ratio between the nearest and farthest neighbour tends toward one, which makes global distance comparisons nearly uninformative. It is also extremely sparse, since dropout leaves most entries at zero, and a zero is ambiguous between a gene being off and being undetected, so distances computed on the raw matrix partly reflect sequencing depth rather than biology. Beyond this, k-means assumes clusters that are roughly spherical, comparably sized and separated in a metric space, whereas real cell populations are elongated along continuous state gradients and differ in abundance by orders of magnitude, so a partition minimising within-cluster variance tends to split large populations and absorb rare ones. Batch effects add spurious structure that can dominate the real signal. What is used instead is a two-stage approach. Dimensionality is first reduced, almost always by principal component analysis, which denoises and makes distances more meaningful, and a k-nearest-neighbour graph is then built in that reduced space, retaining only local distance comparisons, which are the ones that survive high dimension, and discarding global ones. Community detection is then run on the graph, with Louvain and Leiden the standard choices, finding densely connected subgraphs by optimising modularity. This handles the elongated and unequal clusters that k-means cannot, since a community need not be convex or of any particular size, and it has become the default pipeline in single-cell analysis.

**Key points:** high dimension makes Euclidean distances concentrate so nearest and farthest neighbours become indistinguishable, ruining global comparisons; sparsity from ambiguous dropout zeros makes distances partly reflect depth; k-means assumes spherical, comparably sized clusters in a metric space whereas populations are elongated along state gradients and differ in abundance by orders of magnitude, so variance minimisation splits large and absorbs rare populations; batch effects add dominating spurious structure; instead reduce dimension with PCA to denoise, build a k-nearest-neighbour graph keeping only locally reliable distances, and run community detection with Louvain or Leiden optimising modularity, which tolerates non-convex clusters of any size and is now the default pipeline.

</details>

**Q4.** Explain how one gets clusters using Louvain, starting from a gene expression matrix.

<details>
<summary>Show answer & key points</summary>

**Answer.** Start from the cleaned count matrix of cells by genes and normalise it by library size, scaling to a common total and applying a logarithm of one plus the value, then select highly variable genes to focus on informative features and reduce noise, and scale the genes. Reduce dimensionality with principal component analysis, retaining the leading components, typically a few tens, which denoises the data and makes distances more meaningful than they are in the full gene space. If batches are present, correct or integrate at this point, since clustering an uncorrected embedding yields batch clusters. In the reduced space compute, for each cell, its k nearest neighbours, and build a graph in which cells are nodes and an edge joins each cell to its neighbours, commonly weighted by shared-neighbour overlap to downweight spurious links. Then apply the Louvain algorithm to this graph. The algorithm optimises modularity, which compares the density of edges falling within clusters against the density expected if edges were placed at random given the degrees. It begins by placing every node in its own cluster, then repeatedly considers moving each node into the cluster of one of its neighbours, accepting any move that increases modularity, and continues until no single move improves it. It then aggregates each cluster into a supernode, with edge weights summed between supernodes and self-loops retaining within-cluster edges, and repeats the whole node-moving procedure on this condensed graph, iterating the two phases until modularity can no longer be improved. The resulting partition assigns every cell to a cluster. Two practical points belong with the answer: the resolution parameter controls how many clusters emerge, so the cluster count is partly a parameter choice rather than a property of the tissue, and Leiden is generally preferred because it adds a refinement step guaranteeing that every returned cluster is internally connected, which Louvain does not.

**Key points:** normalise by library size, log transform, select highly variable genes and scale; reduce with PCA to tens of components to denoise and make distances meaningful; integrate or correct batches first or clusters will be batches; build a k-nearest-neighbour graph in the reduced space, commonly weighting edges by shared-neighbour overlap; Louvain optimises modularity comparing within-cluster edge density against a degree-preserving random expectation, starting with each node in its own cluster, greedily moving nodes to neighbouring clusters while modularity improves, then aggregating clusters into supernodes with summed weights and self-loops and repeating both phases to convergence; the resolution parameter sets the cluster count so it is partly a parameter choice, and Leiden is preferred for guaranteeing internally connected clusters.

</details>

**Q5.** What purpose does differential expression serve, and how is significance computed?

<details>
<summary>Show answer & key points</summary>

**Answer.** It identifies genes whose expression differs between two groups of cells, such as two cell types, two states, or the same type under two conditions, and so converts a partition of cells into a biological characterisation: the genes that distinguish a cluster are what allow it to be named, and the genes that change between conditions are what indicate which processes responded. Significance is computed by a statistical test applied per gene followed by correction for multiple testing. The common non-parametric choice in single-cell work is the Wilcoxon rank-sum test, which compares the ranks of a gene's values between the two groups and so makes no distributional assumption, which suits data that are sparse and far from normal. The model-based alternative is a negative binomial generalised linear model, as used by DESeq2, which models the counts directly with a mean and a dispersion, shares dispersion information across genes by shrinkage because per-gene estimates are noisy, and tests the coefficient of the group variable. Because one test is run per gene across many thousands of genes, p-values must be adjusted, conventionally by controlling the false discovery rate with the Benjamini-Hochberg procedure. One warning is essential and is the most common error in this analysis. When the groups being compared are clusters derived from the same expression data, the genes that defined the clusters are guaranteed to separate them, so the p-values are invalid and the apparent significance is an artefact of having used the data twice. Remedies are to split the data so that clustering and testing use different cells or genes, to apply selective-inference corrections designed for this situation, or to treat marker p-values as a descriptive ranking rather than as hypothesis tests.

**Key points:** it identifies genes differing between cell types, states or conditions, which is what allows clusters to be named and responding processes to be identified; significance comes from a per-gene test plus multiple-testing correction, with the Wilcoxon rank-sum test the common distribution-free choice suiting sparse non-normal data, and a negative binomial generalised linear model as in DESeq2 the model-based alternative, modelling counts with mean and dispersion, shrinking dispersion across genes and testing the group coefficient; adjust p-values across thousands of genes by Benjamini-Hochberg false-discovery control; the essential warning is double dipping, since clusters derived from the same data are guaranteed to differ in the genes that defined them, invalidating the p-values, with remedies of data splitting, selective inference, or treating marker p-values as descriptive rankings.

</details>

**Q6.** What purpose does gene set enrichment analysis serve?

<details>
<summary>Show answer & key points</summary>

**Answer.** It determines whether a predefined set of genes, typically a pathway or functional category, shows a coordinated difference in expression between two conditions, and so supplies biological interpretation by connecting a differential-expression result to known processes rather than leaving it as a list of gene names. The procedure ranks all genes by their differential expression between the conditions, then walks down the ranked list computing a running score that increases when a gene belongs to the set and decreases when it does not, taking the running maximum as the enrichment score and normalising it by the size of the set so that sets of different sizes are comparable. Significance is assessed by permutation, comparing the observed score against scores obtained when labels or gene assignments are shuffled, and the resulting p-values are corrected for multiple hypotheses to control the false discovery rate across the many sets tested. The reason to use it rather than inspecting a list of individually significant genes is that a threshold-based list discards the many genes showing modest but coordinated shifts, which is precisely the signature of a pathway being regulated: a pathway may be clearly affected without any single member passing a genome-wide threshold, whereas the ranking-based statistic aggregates those small consistent changes into a detectable signal. The limitations should be stated alongside. Results are only as good as the gene-set database, which is incomplete, heavily redundant between overlapping sets, and biased toward well-studied biology, so absence of enrichment is weak evidence of absence and enrichment of a broad set is often uninformative; and because sets overlap, the significant results are correlated rather than independent findings.

**Key points:** it tests whether a predefined pathway or category shows coordinated change between conditions, supplying interpretation by linking differential expression to known processes rather than a gene list; rank all genes by differential expression, walk the list with a running score rising on set membership and falling otherwise, take the running maximum normalised by set size, assess by permutation and correct for false discovery across sets; preferred over a threshold list because the list discards the many modest coordinated shifts that signal pathway regulation, which the ranking aggregates into detectable signal even when no single gene passes threshold; limitations are database incompleteness, heavy redundancy between overlapping sets and bias toward well-studied biology, so absent enrichment is weak evidence of absence, broad-set enrichment is uninformative, and overlapping sets make results correlated rather than independent.

</details>

**Q7.** What are the two annotation strategies and their main caveats?

<details>
<summary>Show answer & key points</summary>

**Answer.** Marker-based annotation relies on known marker genes that are characteristic of particular cell types: cells are usually clustered first, each cluster's expression is compared against a database of markers, and the cluster is assigned the type whose markers it expresses, with methods such as gene set variation analysis used to estimate marker-set activity per cell so that activity can be compared across cells rather than only across clusters. Reference-based annotation instead compares each cell's whole expression profile against a reference dataset of previously annotated cells and assigns the type of the closest match, which suits settings where types are poorly characterised or markers are unknown. The caveats mirror one another. Marker-based annotation inherits the cluster boundaries, so a rare population merged into a larger cluster is never annotated separately and its presence is concealed rather than reported; it also depends on markers being as specific as the database claims, which is frequently untrue, since many canonical markers are expressed by several types or vary with state, and dropout means that a marker's absence in a cell is weak evidence. Reference-based annotation requires a high-quality reference that matches the tissue, condition and technology, and performance degrades when it does not, for example when a healthy reference is applied to diseased tissue whose cells have altered their expression. The deeper caveat that both share is that they are closed-vocabulary: each can only return a label from a fixed list, so a genuinely novel population is not flagged as novel but silently assigned to its nearest catalogued neighbour, which means the methods cannot discover what they were not told about. Practical mitigations are to inspect assignment confidence and leave low-confidence cells unlabelled, to check marker expression manually against assignments, and to treat annotation as a hypothesis to be confirmed.

**Key points:** marker-based annotation clusters first, compares cluster expression against a marker database and assigns the matching type, with gene set variation analysis giving per-cell marker-set activity; reference-based annotation matches each cell's full profile against annotated reference cells, suiting poorly characterised types or unknown markers; marker-based inherits cluster boundaries so rare populations merged into larger clusters are concealed, and depends on marker specificity that often fails since canonical markers are shared or state-dependent and dropout makes absence weak evidence; reference-based needs a reference matching tissue, condition and technology and degrades otherwise, as with a healthy reference on diseased tissue; both are closed-vocabulary, silently assigning novel populations to the nearest catalogued neighbour rather than flagging novelty; mitigations are confidence thresholds with unlabelled cells, manual marker checking and treating annotation as a hypothesis.

</details>

# GeneTrajectory: Gene Trajectories by Optimal Transport over the Cell Graph

**Paper:** Qu, R., Cheng, X., Sefik, E. *et al.* "Gene trajectory inference for single-cell data by optimal transport metrics." *Nature Biotechnology* 43, 258–268 (2025; online 2024). [doi:10.1038/s41587-024-02186-3](https://doi.org/10.1038/s41587-024-02186-3)
**Lecture link:** L9 (trajectories). The complement to cell-based pseudotime.
**Keywords:** gene trajectory, optimal transport, Wasserstein distance, cell kNN graph, gene distribution, diffusion map, gene programs, pseudotemporal order, myeloid maturation, hair follicle dermal condensate, multiple processes

> **TL;DR.** Instead of ordering **cells** along a pseudotime and then looking at genes, GeneTrajectory orders **genes**. Each gene's normalised expression is treated as a **distribution over cells**, and the distance between two genes is the **graph-based Wasserstein (optimal transport) distance** of their distributions over the **cell kNN graph**. Genes are then embedded (diffusion map) and organised into **gene trajectories**, which recovers sequential gene programmes, including **several independent processes** that a single cell pseudotime cannot separate.

## 1. Computation

1. **Cell graph:** build a kNN graph on cells (PCA space), which approximates the cell manifold.
2. **Gene as a distribution:** for gene $g$, define $p_g(c) = \frac{x_{gc}}{\sum_{c'} x_{gc'}}$ over cells $c$.
3. **Gene–gene distance:** graph-based Wasserstein distance $W(p_{g_1},p_{g_2})$, i.e. the minimal cost of transporting mass between the two gene distributions where cost = shortest-path distance **along the cell graph**.
   ⚖️ Using graph distance, not Euclidean distance in expression space, prevents transport "through" empty regions of the cell space and respects the manifold.
4. **Gene graph and embedding:** convert distances to affinities, embed genes (diffusion map), and extract trajectories as sequences of genes along the embedding; assign each gene a pseudotemporal order.

## 2. Why genes rather than cells

A single cell pseudotime forces all variation onto one axis. If two biological processes proceed concurrently and weakly coupled (for example maturation and an immune response), cell pseudotime mixes them. Gene trajectories can separate multiple programmes because each gene is positioned by *where in the cell manifold it is expressed*, not by a global one-dimensional cell ordering.

## 3. Results

Recovers progressive gene dynamics in **myeloid lineage maturation**, and deconvolves gene programmes in **mouse hair follicle dermal condensate differentiation** that cell trajectory methods could not resolve.

## 4. Limitations

Depends on the cell graph (kNN parameters, PCA); Wasserstein computation over graphs is expensive for many genes; genes with very sparse expression give noisy distributions; trajectories are descriptive, not causal regulatory models.

## 5. Exam-style question

**Q1 (2 pts).** Explain how GeneTrajectory measures the distance between two genes, and why graph-based transport is used.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Each gene's expression across cells is normalised into a probability distribution over the cells, and the distance between two genes is the Wasserstein, or optimal transport, distance between their distributions, where the cost of moving mass from one cell to another is the shortest-path distance along a k-nearest-neighbour graph built on the cells. Using graph distances rather than Euclidean distances in expression space means that mass is transported along the cell manifold instead of across empty regions of the ambient space, so two genes expressed in populations that are far apart on the manifold are correctly judged dissimilar even if they appear close in Euclidean terms.

**Grading keywords:** gene as distribution over cells (0.5); Wasserstein distance (0.5); cost = graph shortest path, respects manifold (1).

</details>

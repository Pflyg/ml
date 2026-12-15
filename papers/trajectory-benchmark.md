# A Comparison of Single-Cell Trajectory Inference Methods

**Paper:** Saelens, W., Cannoodt, R., Todorov, H. & Saeys, Y. *Nature Biotechnology* 37, 547–554 (2019). [doi:10.1038/s41587-019-0071-9](https://doi.org/10.1038/s41587-019-0071-9) · [dynbenchmark](https://github.com/dynverse/dynbenchmark/)
**Lecture link:** L9 (trajectories). Also covered: Monocle / Monocle 2 (reversed graph embedding), Slingshot, PAGA, PHATE, diffusion pseudotime.
**Keywords:** trajectory inference, pseudotime, topology, linear, bifurcation, tree, cycle, graph, MST, minimum spanning tree, Monocle, Slingshot, PAGA, TSCAN, PHATE, HIM, F1 branches, cordist, featureimp, scalability, stability, usability

> **TL;DR.** The authors benchmark **45 trajectory inference (TI) methods** on **110 real and 229 synthetic datasets** with four accuracy metrics (topology, branch assignment, cell positions, features), plus scalability, stability and usability. **No method is best for every topology.** Slingshot, TSCAN, PAGA and Monocle variants rank high, and the right choice depends on the expected topology and data size. They provide the *dynguidelines* app.

## 1. Background: how TI methods work

| Family | Idea | Examples |
|---|---|---|
| Graph / MST-based | Reduce dimension → cluster → MST over clusters → project cells to get pseudotime | Monocle (MST on ICA), TSCAN, Slingshot (MST + principal curves) |
| Principal graph | Learn a graph embedded in the data jointly with the projection | Monocle 2 (**reversed graph embedding**, DDRTree) |
| Graph abstraction | Connectivity between clusters in a kNN graph gives a coarse topology | **PAGA** |
| Diffusion / manifold | Random-walk distances (diffusion maps, DPT); visualise with PHATE | DPT, PHATE (potential of heat diffusion) |

**Pseudotime** is the position along the trajectory (e.g. geodesic distance from a root), used instead of real time because cells are sampled asynchronously.

## 2. Benchmark design

- **Datasets:** 110 real (gold standard from experimental time/sorting; silver from expert labels) + 229 synthetic (simulators: dyngen, PROSSTT, splatter, dyntoy) covering linear, bifurcating, multifurcating, tree, cycle, connected and disconnected graphs.
- **Metrics:**

| Aspect | Metric | Computation |
|---|---|---|
| Topology | **HIM** (Hamming–Ipsen–Mikhailov) | Distance between predicted and true milestone network adjacency + spectra |
| Branch assignment | **F1branches** | Match predicted ↔ true branches; harmonic mean of recovery and relevance (Jaccard-based) |
| Cell positions | **cordist** | Correlation of pairwise geodesic distances between cells (predicted vs true) |
| Features | **wcorfeatures / featureimp** | Agreement of genes important for the trajectory |

  Overall score = geometric mean of the metrics (so failing one aspect can't be compensated).
- **Also:** scalability (cells × features), stability (subsampling consistency), usability (software and documentation quality), and methods that crash or time out.

## 3. Key results

- Performance depends strongly on **topology**. Methods that assume a fixed topology (e.g. linear only) fail on others, and complex topologies (trees, graphs) are hard for all.
- Top performers overall included **Slingshot, TSCAN, PAGA (Tree), Monocle DDRTree**. Monocle 2 was much better than Monocle 1.
- Many methods struggle to scale to large datasets; the choice should balance accuracy, scalability and prior knowledge of the topology.

## 4. Limitations / critique

- Synthetic data may favour methods matching simulator assumptions.
- Real "gold standards" are coarse (sorted populations / time points).
- Default parameters for all methods (a fairness/realism trade-off).
- Static snapshots: no RNA velocity or lineage tracing in 2019. Newer methods (CellRank, Palantir) aren't covered.

## 5. Exam-style questions

**Q1 (2 pts).** Why use several metrics and a geometric mean rather than one score?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A trajectory has several aspects: topology, branch membership, ordering/positions and important features. A method can get one right and others wrong. The geometric mean penalises failing any one aspect (a zero kills the score), unlike the arithmetic mean. **Keywords:** multiple aspects (1), geometric mean penalises weak aspect (1).

</details>

**Q2 (1.5 pts).** Explain how Monocle-style MST pseudotime is computed.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Reduce dimensions (ICA/PCA), build a complete graph over cells or clusters weighted by distance, take the minimum spanning tree, find the longest path (backbone), choose a root, and assign each cell its geodesic distance from the root along the tree as pseudotime. **Keywords:** reduction (0.25), MST (0.5), root + geodesic distance (0.75).

</details>

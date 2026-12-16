# GeneTrajectory: Gene Trajectories by Optimal Transport over the Cell Graph

**Paper:** Qu, R., Cheng, X., Sefik, E., Stanley, J. S. III, Landa, B., Strino, F., Platt, S., Garritano, J., Odell, I. D., Coifman, R., Flavell, R. A., Myung, P. & Kluger, Y. "Gene trajectory inference for single-cell data by optimal transport metrics." *Nature Biotechnology* 43, 258–268 (2025; online 2024). [doi:10.1038/s41587-024-02186-3](https://doi.org/10.1038/s41587-024-02186-3)
**Lecture link:** L9/L10 (trajectories). The complement to cell-based pseudotime; see the [trajectory benchmark](papers/trajectory-benchmark.md) and [Waddington-OT](papers/waddington-ot.md) for optimal transport over *cells*.
**Keywords:** gene trajectory, optimal transport, Wasserstein distance, earth mover's distance, cell kNN graph, gene as distribution over cells, graph shortest path, diffusion map, gene programmes, pseudotemporal order, concurrent processes, myeloid maturation, hair follicle dermal condensate, sparse genes

**See also:** [RNA velocity](papers/rna-velocity.md).


> **🧭 EXAM USE.** The one-line idea: **transpose the problem** — order genes, not cells. The examinable mechanics are (i) a gene as a probability distribution over cells, (ii) Wasserstein distance with cost = shortest path **on the cell graph**, (iii) why this separates concurrent processes that a single pseudotime axis cannot.

---

## 1. Why order genes instead of cells

Conventional trajectory inference orders cells along a pseudotime and then asks which genes change along it. That forces **all** variation onto one axis (or a tree of axes). If two biological processes run concurrently and are only weakly coupled — maturation and an immune response in the same cells, say — a cell pseudotime mixes them: each cell has one position, which must summarise both processes at once.

GeneTrajectory positions each **gene** by *where in the cell manifold it is expressed*. Two genes belonging to different concurrent programmes are expressed over different, partially overlapping regions of the manifold, so they land in different places in the gene embedding and the two programmes come apart. The number of recoverable programmes is no longer capped by the dimensionality of a cell ordering.

## 2. The computation, step by step

### Step 1 — the cell graph
Normalise, reduce by PCA, build a $k$-nearest-neighbour graph on cells. This graph is the discrete approximation of the cell manifold, and **everything downstream inherits it**.

### Step 2 — a gene as a distribution over cells
$$
p_g(c) \;=\; \frac{x_{gc}}{\sum_{c'} x_{gc'}}
$$
Each gene becomes a probability distribution supported on the cells, normalised so that total expression level does not matter — only *which cells* express it. 

⚖️ This normalisation is deliberate and consequential: a lowly and a highly expressed gene with the same expression *pattern* are identical to the method, which is right for comparing programmes but means the method says nothing about magnitude. It also means a sparse gene expressed in five cells becomes a distribution concentrated on five points, which is extremely noisy.

### Step 3 — the gene–gene distance
$$
d(g_1, g_2) \;=\; W\!\left(p_{g_1},\, p_{g_2}\right), \qquad \text{cost}(c, c') = \text{shortest-path distance between } c \text{ and } c' \text{ on the cell graph}
$$

The Wasserstein (optimal transport, "earth mover's") distance is the **minimum total cost of moving the mass of one distribution onto the other**, where moving one unit of mass between two cells costs the graph distance between them.

🧮 **Why this is the right distance and Euclidean is not.** Suppose gene A is expressed only in naive T cells and gene B only in monocytes, two populations that are far apart along the manifold but may be close in some ambient coordinate. Under a correlation or Euclidean comparison of expression vectors, A and B are simply "not co-expressed", which is also what you would get for two genes expressed in *adjacent* states; the measure is binary-ish and ignores how far apart the expressing populations are. Under graph-based transport, the distance between A and B is the cost of carrying mass from the T-cell region to the monocyte region, which is large, whereas for two genes expressed in adjacent states along a differentiation it is small. The distance therefore **grades** gene similarity by manifold separation, which is exactly what is needed to order genes along a process. Using graph distance rather than Euclidean distance also prevents mass being transported "through" empty regions of expression space where no cells exist.

### Step 4 — the gene embedding and trajectories
Convert the gene–gene distances to affinities, embed the genes with a **diffusion map**, and extract trajectories as sequences of genes along the embedding; each gene receives a pseudotemporal order within its trajectory. Multiple trajectories can be extracted, which is the point.

## 3. Inputs → outputs

| | |
|---|---|
| **Input** | A single-cell expression matrix (no time points, no labels required) |
| **Intermediate** | Cell kNN graph; one distribution per gene; a gene-by-gene Wasserstein distance matrix |
| **Output** | A gene embedding; one or more gene trajectories, each an ordered sequence of genes constituting a programme |

## 4. Results

- Recovers progressive gene dynamics in **myeloid lineage maturation**.
- **Mouse hair-follicle dermal condensate differentiation**: deconvolves concurrent gene programmes that cell-trajectory methods could not resolve — the headline demonstration that the gene-side view separates processes a single cell ordering conflates.

## 5. Limitations

- **Everything depends on the cell graph**: the choice of $k$, the number of principal components, the normalisation and any residual batch effect all propagate into every gene distance, and a graph that bridges batches will place batch-driven genes together.
- **Cost**: computing Wasserstein distances between all gene pairs over a graph is expensive; genes must be filtered, and the filter (usually to variable genes) shapes the result.
- **Sparse genes give noisy distributions**, so the method is biased toward reasonably well-detected genes, which are not a random sample of the genome.
- Normalising away magnitude discards effect size.
- **Trajectories are descriptive, not causal**: an ordering of genes is not a regulatory model, and no perturbation evidence is involved.
- Like all pseudotime, the ordering is a geometric statement about a snapshot, not a measurement of time; direction must come from outside.

## 6. Exam-style questions

**Q1.** How does GeneTrajectory measure the distance between two genes?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Each gene's expression across cells is normalised to sum to one, turning it into a probability distribution over the cells, so that what characterises a gene is which cells express it rather than how strongly. The distance between two genes is then the Wasserstein, or optimal transport, distance between their two distributions, which is the minimum total cost of moving the mass of one distribution onto the other, where the cost of moving a unit of mass from one cell to another is the shortest-path distance between those cells along a k-nearest-neighbour graph built on the cells. The distance is therefore small when two genes are expressed in the same or in neighbouring regions of the cell manifold and large when their expressing populations are far apart on that manifold.

**Grading keywords:** gene normalised into a distribution over cells (0.5); Wasserstein distance as minimum transport cost (0.5); cost is shortest-path distance on the cell kNN graph (0.75); interpretation in terms of manifold separation (0.25).

</details>

**Q2.** Why graph-based rather than Euclidean transport cost?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Cells occupy a low-dimensional manifold within a very high-dimensional expression space, and Euclidean distance in that ambient space does not respect the manifold: two cells can be close in Euclidean terms while being separated by a region containing no cells at all, so transport along a straight line would move mass through states that do not exist. Using shortest-path distance on the cell nearest-neighbour graph confines transport to paths that pass through observed cells, which is the discrete analogue of travelling along the manifold, so the resulting distance reflects biological separation rather than ambient geometry. This matters specifically for the task at hand, because the method's purpose is to order genes along processes, and a process corresponds to a path through the manifold; grading gene similarity by how far apart their expressing populations are along that path is what makes the subsequent embedding interpretable as a progression, whereas a correlation-style comparison merely records whether two genes are co-expressed without distinguishing adjacent states from distant ones.

**Grading keywords:** cells lie on a manifold, Euclidean paths cut through empty regions (0.75); graph shortest paths confine transport to observed states (0.5); the method needs graded manifold separation, not binary co-expression, to order genes (0.75).

</details>

**Q3.** Why can gene trajectories separate processes that cell pseudotime cannot?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A cell pseudotime assigns one scalar position to each cell, so if two processes are proceeding concurrently in the same cells, that single number has to summarise both and the two become entangled; even a branching trajectory describes alternative fates rather than simultaneous programmes. GeneTrajectory instead places each gene according to the region of the cell manifold in which it is expressed, so two genes belonging to different concurrent programmes occupy different, only partially overlapping regions and therefore separate in the gene embedding, from which more than one trajectory can be extracted. The number of recoverable programmes is consequently not limited by the dimensionality of a cell ordering, which is why the paper is able to deconvolve concurrent programmes in hair-follicle dermal condensate differentiation that cell-based methods could not resolve. The corresponding loss is that no ordering of cells is produced, so the two views are complementary rather than substitutes.

**Grading keywords:** a cell has one pseudotime value, which must summarise all concurrent processes (0.75); genes are positioned by expressing region, so concurrent programmes separate into multiple trajectories (0.75); demonstrated on dermal condensate; complementary, no cell ordering produced (0.5).

</details>

**Q4.** What does normalising each gene to a probability distribution discard?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Dividing a gene's expression vector by its total makes two genes with the same expression pattern identical to the method regardless of their absolute levels, so all information about magnitude, dynamic range and fold change is discarded and only the shape of the distribution across cells is retained. This is appropriate for the stated goal, since a programme is defined by where genes act rather than by how loudly, and it prevents a few very highly expressed genes from dominating the distance matrix. The costs are that the method cannot say anything about effect size, so a gene expressed at a thousand counts and one expressed at ten counts in the same cells are placed together, and that the normalisation amplifies noise for sparsely detected genes, because a gene detected in only a handful of cells becomes a distribution concentrated on a handful of points whose position is determined by which few cells happened to capture a transcript. In practice this biases the analysis toward reasonably well-detected genes and makes the gene-filtering step a substantive analytical choice rather than a technicality.

**Grading keywords:** discards magnitude, dynamic range and fold change, retains only pattern (0.75); appropriate because programmes are about where, and it prevents domination by high expressors (0.5); amplifies noise for sparse genes, biasing toward well-detected genes and making filtering substantive (0.75).

</details>

**Q5.** How sensitive is the method to the cell graph, and what would you check?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The cell graph defines the transport cost, so every gene-gene distance, and hence the entire gene embedding, is a function of it, and the method inherits all of the graph's defects. A small k produces a fragmented graph in which shortest paths are long and unstable or infinite between components, inflating distances arbitrarily; a large k short-circuits the manifold by connecting states that are not adjacent, which collapses distances and merges programmes; the number of principal components determines which variation defines adjacency at all; and any residual batch effect makes cells group by provenance, so genes driven by batch are transported cheaply between one another and will appear as a coherent programme. I would therefore batch-correct before building the graph and verify in the corrected embedding that batches are mixed within cell types; recompute trajectories across a range of k and of principal-component counts and report only programmes that are stable across them; check graph connectivity explicitly, since disconnected components make transport costs meaningless; subsample cells to confirm the trajectories are not driven by a small group; and inspect the top genes of each recovered trajectory for batch or quality signatures such as mitochondrial and ribosomal genes before interpreting them biologically.

**Grading keywords:** the graph defines the transport cost so all distances inherit its defects (0.5); small k fragments, large k short-circuits, PCA choice sets adjacency, batch creates spurious programmes (0.75); batch-correct first and verify mixing (0.5); stability across k and PCs, connectivity check, subsampling, inspection for technical signatures (0.75).

</details>

**Q6.** Contrast GeneTrajectory's use of optimal transport with Waddington-OT's.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The two apply the same mathematical tool to entirely different objects. Waddington-OT transports distributions of cells between consecutive experimental time points, so the mass being moved is cells, the cost is a distance in expression space between cell states, and the inferred coupling is interpreted as which cells at one time gave rise to which cells at the next, which requires genuine time-course data and rests on the assumption that cells move as little as possible between adjacent time points. GeneTrajectory transports distributions of expression over a fixed cell graph, so the mass being moved is a gene's expression, the cost is graph distance between cells, and the resulting quantity is a distance between genes rather than a coupling between time points; it requires no time points at all, since the manifold itself supplies the geometry. The consequence is that Waddington-OT makes a claim about dynamics grounded in measured time, whereas GeneTrajectory makes a geometric claim about the organisation of gene programmes from a single snapshot, and only the former has any direct temporal evidence behind it.

**Grading keywords:** Waddington-OT transports cells between time points with expression-space cost, giving a coupling (0.75); GeneTrajectory transports gene expression over a cell graph with graph cost, giving gene distances (0.75); the former needs measured time and claims dynamics, the latter is geometric from a snapshot (0.5).

</details>

**Q7.** Why is the method computationally expensive and what follows practically?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Two costs compound. Computing shortest-path distances on a graph of tens or hundreds of thousands of cells is itself substantial, and the resulting cost matrix is large; then an optimal transport problem must be solved for every pair of genes, so the number of transport problems grows quadratically in the number of genes considered, and each is a linear program over the support of the two distributions. Practically this means the gene set must be filtered, usually to highly variable genes, and that filtering is a substantive analytical choice rather than housekeeping, because genes excluded cannot appear in any trajectory and a variability-based filter preferentially retains genes that differ strongly between the abundant populations. Cells are often also subsampled or coarse-grained into metacells to shrink the graph, which reduces resolution and can erase small populations. The honest consequences for reporting are that the gene filter and any cell coarse-graining be stated with their thresholds, that results be shown to be stable to reasonable changes in them, and that absence of a gene from a trajectory never be interpreted as evidence that it has no role.

**Grading keywords:** graph shortest paths on many cells plus a transport problem per gene pair, quadratic in genes (0.75); gene filtering becomes a substantive choice that shapes results (0.75); subsampling or metacells cost resolution (0.25); report thresholds, show stability, do not read absence as evidence (0.5).

</details>

**Q8.** A reviewer says the gene trajectories are just co-expression modules. Respond.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** There is a real overlap, since genes placed close together in the embedding are expressed in overlapping sets of cells, which is what co-expression means, and so the modules recovered will resemble those from clustering a correlation matrix. The difference is that a correlation matrix records only whether two genes vary together and treats every non-overlapping pair alike, whereas the transport distance grades dissimilarity by how far apart the expressing populations lie along the cell manifold, so it distinguishes two genes active in adjacent states of a differentiation from two genes active in unrelated lineages. That ordering information is exactly what turns a set of modules into a trajectory, and it is why the output is a sequence of genes with a pseudotemporal order rather than an unordered partition. The reviewer's challenge is nevertheless the right empirical test, and the answer should be demonstrated rather than asserted: one should show that the recovered trajectories are not reproduced by clustering a correlation or co-expression matrix on the same filtered gene set, that the ordering within a trajectory is consistent with independent evidence such as known stage markers or sampling times, and that the method separates concurrent programmes which co-expression clustering merges, which is the claim the hair-follicle application was designed to establish.

**Grading keywords:** concedes the overlap, close genes are co-expressed (0.5); the distinction is graded manifold separation versus binary co-variation, which supplies ordering (0.75); the output is an ordered sequence, not a partition (0.25); proposes the empirical test, comparison against correlation clustering plus external ordering evidence (0.75).

</details>

**Q9.** Design an analysis combining gene and cell trajectories.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** I would use the two as cross-checks on one another rather than running them in isolation. First I would build a single, carefully validated cell graph after batch correction, and use the same graph for both analyses so that any disagreement reflects the methods rather than different preprocessing. On the cell side I would infer a trajectory with a method chosen for the expected topology, fixing that topology where it is genuinely known, and establish direction from an externally justified root. On the gene side I would run GeneTrajectory on the same graph and extract the gene programmes. The first comparison is whether each gene trajectory's pseudotemporal order agrees with when its genes rise and fall along the cell pseudotime: agreement for one programme and disagreement for another is informative, since a programme that varies along the cell trajectory is captured by it while one that does not is a concurrent process the cell ordering has conflated. I would then test specifically for concurrency by asking whether two gene trajectories are independent conditional on cell pseudotime, for instance by examining whether their scores vary within narrow pseudotime windows. Finally I would seek evidence outside both analyses, by checking the programmes against known stage markers, sampling time points if available, or perturbation of the implicated regulators, and I would report both analyses with their robustness checks over k, principal components and seeds, stating explicitly that neither constitutes temporal measurement.

**Grading keywords:** one shared, batch-corrected cell graph for both so disagreement is methodological (0.5); cell trajectory with justified topology and root (0.5); compare gene-trajectory order with when genes vary along cell pseudotime, and read disagreement as concurrency (0.75); explicit conditional-independence test for concurrency (0.5); external validation and shared robustness checks, with the no-temporal-measurement caveat (0.5).

</details>

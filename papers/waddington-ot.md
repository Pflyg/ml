# Waddington-OT and moscot: Optimal Transport for Developmental Trajectories

**Papers:** Schiebinger, G. *et al.* "Optimal-transport analysis of single-cell gene expression identifies developmental trajectories in reprogramming." *Cell* 176, 928–943 (2019). [doi:10.1016/j.cell.2019.01.006](https://doi.org/10.1016/j.cell.2019.01.006) · Klein, D. *et al.* "Mapping cells through time and space with moscot." *Nature* 638, 1065–1075 (2025). [doi:10.1038/s41586-024-08453-2](https://doi.org/10.1038/s41586-024-08453-2)
**Lecture link:** L9 (trajectories), as the time-series alternative to pseudotime. Compare [trajectory benchmark](papers/trajectory-benchmark.md), [GeneTrajectory](papers/genetrajectory.md).
**Keywords:** optimal transport, Waddington landscape, time-course scRNA-seq, couplings, transport map, growth rates, unbalanced OT, entropic regularisation, Sinkhorn, ancestors, descendants, fate probabilities, moscot, Gromov-Wasserstein, spatial mapping, lineage tracing

> **TL;DR.** Cells are destroyed when measured, so a time course gives **unpaired snapshots**. Waddington-OT couples consecutive time points by solving an **optimal transport** problem: find the cheapest way to move the distribution of cells at time $t$ onto the distribution at $t+1$, where cost is expression distance. The resulting **coupling** gives ancestor and descendant distributions and fate probabilities. **Unbalanced OT** with per-cell **growth rates** accounts for proliferation and death. **moscot** generalises this to large atlases, and to space (Gromov-Wasserstein) and lineage-barcoded data, with GPU-accelerated solvers.

## 1. Problem and solution

Given empirical distributions $\mu_t$ (cells at time $t$) and $\mu_{t+1}$:
$$
\min_{\pi \in \Pi(\mu_t,\mu_{t+1})} \sum_{i,j}\pi_{ij}c(x_i,y_j) - \varepsilon H(\pi)
$$
- $c$: expression-space distance (often squared Euclidean in a reduced space).
- $\pi$: the **coupling**, i.e. how much mass goes from each early cell to each late cell. Row-normalising gives **descendant** distributions; column-normalising gives **ancestor** distributions.
- $-\varepsilon H(\pi)$: **entropic regularisation**, which makes the problem strictly convex and solvable by **Sinkhorn** iterations (fast, GPU-friendly), at the cost of blurrier couplings as ε grows.
- **Unbalanced OT:** replace the hard marginal constraints with penalties, so mass can be created or destroyed. This is how proliferation and apoptosis are modelled, with growth rates estimated from proliferation and apoptosis gene signatures.

⚖️ **Key assumption:** cells move *continuously and with minimal cost* in expression space between time points; the time spacing must be short enough for this to hold. Strong jumps, or two populations converging to the same state, break identifiability.

## 2. What you get

Ancestor/descendant trait distributions, fate probabilities towards terminal states (e.g. iPSCs vs stromal fates in reprogramming), **transition-driving genes** (correlating fate probability with expression), and regulatory models of fate.

## 3. moscot in one paragraph

moscot reformulates these tasks as a family of OT problems with a common interface: temporal (as above), **spatial mapping** of dissociated cells onto tissue using **Gromov-Wasserstein** (which matches *distance structures* when feature spaces differ), spatio-temporal problems, translation between modalities, and incorporation of **lineage barcodes** as an additional cost. Its solvers scale to millions of cells (low-rank and GPU implementations).

## 4. Limitations

Snapshot OT infers the *most parsimonious* coupling, not the true one; it is sensitive to the cost metric, the regularisation ε and growth-rate estimates; it cannot resolve transitions faster than the sampling interval; lineage tracing or metabolic labelling provides ground truth where available.

## 5. Exam-style questions

**Q1 (2 pts).** Why is optimal transport appropriate for time-course scRNA-seq, and what assumption does it make?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Single-cell sequencing destroys the cells it measures, so a time course yields independent snapshots of the population at each time point rather than trajectories of individual cells. Optimal transport reconstructs the link between consecutive snapshots by computing the coupling that moves the earlier distribution onto the later one at minimal total cost in expression space, which yields ancestor and descendant distributions and fate probabilities. Its central assumption is that cells change gradually, so that the true developmental flow is close to the least-cost mapping, which requires time points spaced closely enough relative to the speed of the biological process.

**Grading keywords:** unpaired snapshots because cells are destroyed (0.75); coupling of distributions with minimal cost (0.75); gradual change / sampling frequency assumption (0.5).

</details>

**Q2 (1.5 pts).** What do entropic regularisation and unbalanced OT each add?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Entropic regularisation adds an entropy term to the objective, which makes the problem strictly convex and allows it to be solved efficiently with Sinkhorn iterations on large datasets; the price is that larger regularisation produces blurrier, less specific couplings. Unbalanced optimal transport relaxes the requirement that all mass be preserved, replacing the marginal constraints with penalties, so that cell proliferation and death can be modelled through per-cell growth rates instead of forcing every early cell to have exactly matching descendants.

**Grading keywords:** convexity + Sinkhorn speed, blurring trade-off (0.75); growth/death via relaxed marginals (0.75).

</details>

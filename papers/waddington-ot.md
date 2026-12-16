# Waddington-OT and moscot: Optimal Transport for Developmental Trajectories

**Papers:** Schiebinger, G. *et al.* "Optimal-transport analysis of single-cell gene expression identifies developmental trajectories in reprogramming." *Cell* 176, 928–943 (2019). [doi:10.1016/j.cell.2019.01.006](https://doi.org/10.1016/j.cell.2019.01.006) · Klein, D. *et al.* "Mapping cells through time and space with moscot." *Nature* 638, 1065–1075 (2025). [doi:10.1038/s41586-024-08453-2](https://doi.org/10.1038/s41586-024-08453-2)
**Lecture link:** L9 (trajectories), as the time-series alternative to pseudotime. Compare [trajectory benchmark](papers/trajectory-benchmark.md), [GeneTrajectory](papers/genetrajectory.md).
**Keywords:** optimal transport, Waddington landscape, time-course scRNA-seq, couplings, transport map, growth rates, unbalanced OT, entropic regularisation, Sinkhorn, ancestors, descendants, fate probabilities, moscot, Gromov-Wasserstein, spatial mapping, lineage tracing

**See also:** [RNA velocity](papers/rna-velocity.md) — direction from splicing kinetics rather than from measured time.


> **TL;DR.** Cells are destroyed when measured, so a time course gives **unpaired snapshots**. Waddington-OT couples consecutive time points by solving an **optimal transport** problem: find the cheapest way to move the distribution of cells at time $t$ onto the distribution at $t+1$, where cost is expression distance. The resulting **coupling** gives ancestor and descendant distributions and fate probabilities. **Unbalanced OT** with per-cell **growth rates** accounts for proliferation and death. **moscot** generalises this to large atlases, and to space (Gromov-Wasserstein) and lineage-barcoded data, with GPU-accelerated solvers.

> **🧭 EXAM USE.** The transport-of-cells counterpart to GeneTrajectory's transport-of-genes. Know the coupling and what row- and column-normalising it gives, what entropic regularisation and unbalanced OT each buy, and the central assumption of minimal-cost movement between closely spaced time points.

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

**Q3.** What do entropic regularisation and unbalanced OT each add?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Entropic regularisation subtracts a multiple of the entropy of the coupling from the objective, which makes the problem strictly convex and solvable by Sinkhorn iterations consisting of alternating row and column rescalings; these are fast, parallel and GPU-friendly, which is what makes the method usable on datasets of hundreds of thousands of cells, and the regularisation additionally stabilises the solution so that it does not change discontinuously with small perturbations of the data. Its cost is that the coupling becomes blurrier as the regularisation strength grows, with mass spread over more partners than the unregularised solution would assign, so the parameter interpolates between a sharp but brittle and fragile solution and a smooth but uninformative one, and it must be reported and its influence checked. Unbalanced optimal transport replaces the hard constraint that the coupling's marginals equal the observed distributions with penalties for deviating from them, which permits mass to be created or destroyed; this is how proliferation and cell death are represented, since a cell that divides contributes more mass at the later time point and one that dies contributes none, and growth rates are estimated from proliferation and apoptosis gene signatures. Without it the method would be forced to match every early cell to late cells in fixed total proportion, so differential proliferation between lineages would be misread as differentiation.

**Grading keywords:** entropy term makes the problem strictly convex and solvable by Sinkhorn rescalings, fast and GPU-friendly, and stabilises the solution (0.75); cost is a blurrier coupling as epsilon grows, so it must be reported and checked (0.5); unbalanced OT replaces marginal constraints with penalties so mass can be created or destroyed, representing proliferation and death via signature-estimated growth rates (0.75); without it differential proliferation is misread as differentiation (0.5).

</details>

**Q4.** What exactly is the coupling, and what do row and column normalisation give?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The coupling is a non-negative matrix whose entry for an early cell and a late cell records how much probability mass is transported between them, so it is a joint distribution over pairs of cells at the two time points whose marginals are the observed distributions, up to the relaxation introduced by unbalanced transport. Normalising a row, that is dividing an early cell's entries by their sum, gives a probability distribution over late cells, which is interpreted as the descendant distribution of that early cell, so one can ask what a given progenitor is predicted to give rise to and, by aggregating, compute fate probabilities toward terminal states. Normalising a column likewise gives a distribution over early cells, interpreted as the ancestor distribution of a late cell, so one can ask where a mature population came from. Aggregating these distributions over sets of cells gives ancestor and descendant trait distributions, and correlating fate probability with expression across cells identifies candidate transition-driving genes. The essential caveat is that these are interpretations of a transport plan chosen for being cheapest, not measurements of descent, so an ancestor distribution states which early cells could most parsimoniously account for a late cell rather than which actually gave rise to it.

**Grading keywords:** coupling as a joint distribution over cell pairs with the observed marginals, relaxed when unbalanced (0.75); row normalisation gives descendant distributions and fate probabilities (0.5); column normalisation gives ancestor distributions (0.5); aggregation for trait distributions and transition-driving genes (0.25); the caveat that it is a parsimonious plan, not measured descent (0.5).

</details>

**Q5.** State the central assumption precisely and say when it breaks.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The assumption is that between consecutive sampling times cells move through expression space continuously and by as little as possible, so that the true correspondence between the two populations is approximated by the cheapest transport plan under an expression-space distance. It requires that the sampling interval be short relative to the timescale of the biological change, since the cheapest plan is only a good approximation if cells have not moved far. It breaks in several identifiable situations. If a population undergoes a rapid, large transition between samples, the cheapest plan will instead match its members to whichever cells happen to be nearby, which is the wrong answer and will look plausible. If two distinct populations converge on the same transcriptional state, the plan cannot attribute the late cells to the correct origin, because the cost function cannot distinguish them, so the problem is not merely difficult but unidentifiable. If proliferation differs strongly between lineages and growth rates are misestimated, mass is redistributed to compensate and apparent transitions are created. And because the cost is a distance in a reduced expression space, the result inherits every choice made in constructing that space, including the number of principal components and any residual batch effect, so cells separated by batch rather than biology can be matched or kept apart for technical reasons.

**Grading keywords:** cells move continuously and at minimal cost, so the cheapest plan approximates the truth, requiring short intervals (0.75); rapid large transitions produce confident wrong matches (0.5); converging populations are unidentifiable, not merely hard (0.75); growth-rate misestimation creates apparent transitions; dependence on the reduced space and batch (0.5).

</details>

**Q6.** How does moscot generalise this, and what is Gromov-Wasserstein for?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** moscot reformulates a family of mapping problems as optimal transport under a common interface and provides scalable solvers, including low-rank approximations and GPU implementations, so that the same machinery applies to temporal coupling as in Waddington-OT, to spatial mapping of dissociated cells back onto tissue, to combined spatio-temporal problems, to translation between modalities, and to the incorporation of lineage barcodes as an additional component of the cost. Gromov-Wasserstein is the tool that makes the spatial and cross-modal cases possible: ordinary optimal transport requires a cost between a point in one space and a point in the other, which does not exist when the two spaces have different features, as expression space and physical tissue coordinates do. Gromov-Wasserstein instead compares the internal distance structures of the two spaces, seeking a coupling under which pairs of points that are close in one space are matched to pairs that are close in the other, so it aligns geometries rather than points. That is exactly what is needed to place dissociated cells into a tissue section, and the same formulation allows lineage information, which defines distances between cells rather than a position, to be included as an additional structure to be respected.

**Grading keywords:** a common OT interface with scalable low-rank and GPU solvers across temporal, spatial, spatio-temporal, cross-modal and lineage problems (0.75); ordinary OT needs a cross-space cost, which does not exist for different feature spaces (0.75); Gromov-Wasserstein matches internal distance structures so that close pairs map to close pairs, aligning geometries (0.75); hence spatial placement and lineage-barcode inclusion (0.25).

</details>

**Q7.** Compare Waddington-OT with pseudotime methods.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Pseudotime methods take a single snapshot and order cells along a trajectory inferred from similarity in expression space, so the ordering is a geometric statement with no temporal evidence behind it, and direction must be supplied externally by designating a root; the benchmark literature further shows that recovering the topology, rather than the ordering, is the hard part and that free-topology methods frequently invent branches. Waddington-OT uses measured time points and asks a different question, namely which cells at one time correspond to which cells at the next, so its output is a coupling between populations rather than a coordinate on a curve, and the temporal direction is given by the experiment rather than assumed. That is a substantially stronger evidential position, because real elapsed time constrains the answer, and it permits quantities that pseudotime cannot provide, such as fate probabilities toward terminal states and growth-rate-aware accounting of proliferation and death. The costs are that it requires a time course, which is expensive and often unavailable, that it cannot resolve transitions faster than the sampling interval, and that the coupling is still inferred rather than observed, being the most parsimonious correspondence rather than the true one; lineage tracing or metabolic labelling supplies the ground truth that neither approach provides. The two are therefore complementary, with pseudotime applicable to any dataset and transport applicable where time was sampled.

**Grading keywords:** pseudotime orders a snapshot geometrically, needs an external root, and topology is the hard part with hallucinated branches (0.75); Waddington-OT couples measured time points, direction given by the experiment, output is a coupling not a coordinate (0.75); it enables fate probabilities and growth-aware accounting (0.5); costs, needs a time course, cannot resolve sub-interval transitions, coupling still inferred; lineage tracing as ground truth (0.5).

</details>

**Q8.** How would you validate an inferred coupling?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The claim is about descent, so the decisive evidence is a measurement of descent that the method never saw. Lineage tracing provides it directly: heritable barcodes introduced before the time course allow cells sharing an ancestor to be identified at the later time point, so the inferred ancestor and descendant distributions can be compared with the observed clonal relationships, and the comparison should be reported as how often the true ancestor falls within the inferred distribution rather than as an overall correlation. Metabolic labelling, which distinguishes newly synthesised from pre-existing transcripts, gives partial temporal information per cell and provides an independent check on direction. Internally, I would hold out an intermediate time point, couple the time points on either side of it, and ask whether the inferred intermediate distribution matches the withheld measurement, which tests the method without extra experiments. I would also test robustness to the choices the result depends on, namely the cost metric and the dimensionality of the reduced space, the entropic regularisation strength, and the growth-rate estimates, reporting conclusions only where they are stable across reasonable ranges, and I would verify that the coupling does not simply reflect batch structure by checking whether cells are matched across or within batches. Finally I would use a negative control, coupling time points after permuting cells within each, to establish what apparent structure the procedure manufactures on its own.

**Grading keywords:** lineage barcoding as direct independent evidence of descent, scored as truth within the inferred distribution (0.75); metabolic labelling for direction (0.25); held-out intermediate time point reconstructed from its neighbours (0.75); robustness to cost metric, dimensionality, epsilon and growth rates; batch check (0.5); permutation negative control (0.5).

</details>

**Q9.** Design a study using transport to find regulators of a fate decision.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** I would design a time course with sampling intervals short relative to the expected timescale of the decision, ideally dense around the point at which the fates diverge, since the method cannot resolve transitions faster than the interval, and I would include lineage barcoding from the outset so that the inferred couplings can be checked against observed clonal relationships rather than taken on trust. After batch-correcting and building a reduced space whose adequacy I have verified, I would compute couplings between consecutive time points with unbalanced transport and growth rates estimated from proliferation and apoptosis signatures, and derive fate probabilities toward each terminal state for cells at the earlier time points. The candidate regulators are then the genes whose expression in early cells correlates with fate probability, particularly transcription factors, and I would restrict attention to the time window in which fate probabilities first become informative, since correlations after the decision merely describe the outcome; I would also require candidates to be stable across regularisation strengths, cost metrics and seeds, and would use a permutation control to establish the correlation expected by chance. Because the whole analysis is correlational, the study must end in perturbation: for the leading candidates I would knock down or over-express the gene at the time point at which it first becomes predictive and measure whether the proportion of cells reaching each terminal state changes in the predicted direction, with the read-out again being a time course so that the mechanism and not merely the endpoint is observed. I would state explicitly that a confirmed effect establishes that the gene influences the decision in this system, not that it is the only or the proximate cause.

**Grading keywords:** dense sampling relative to the decision timescale with lineage barcoding built in for validation (0.75); batch-corrected reduced space, unbalanced transport with growth rates, fate probabilities from the couplings (0.5); candidates from correlation of early expression with fate probability, restricted to the informative window, with stability and permutation controls (0.75); perturbation at the predictive time point with a time-course read-out of fate proportions (0.75); scope caveat (0.25).

</details>

# Benchmarking Trajectory Inference Methods

**Paper:** Saelens, W., Cannoodt, R., Todorov, H. & Saeys, Y. "A comparison of single-cell trajectory inference methods." *Nature Biotechnology* 37, 547–554 (2019). [doi:10.1038/s41587-019-0071-9](https://doi.org/10.1038/s41587-019-0071-9)
**Lecture link:** L10 (trajectories / pseudotime). Companion to the [deconvolution benchmark](papers/deconvolution-benchmark.md) and the [perturbation baselines](papers/perturbation-baselines.md) — all three are "the field overclaims" papers. See also [Waddington-OT](papers/waddington-ot.md) and [GeneTrajectory](papers/genetrajectory.md).
**Keywords:** trajectory inference, pseudotime, topology, linear, bifurcating, multifurcating, cyclic, tree, graph, disconnected, 45 methods, 110 real datasets, 229 synthetic datasets, HIM score, F1 branches, cordist, wcor, dynverse, Slingshot, PAGA, Monocle, prior information, free topology, fixed topology, method guidelines

**See also:** [RNA velocity](papers/rna-velocity.md) — the attempt to recover direction, which pseudotime cannot.


> **🧭 EXAM USE.** This is the benchmark that reframed trajectory inference: **topology is the hard part, not pseudotime**. Know the four metric families, the headline result that no method wins everywhere, and the decision rule "if you know the topology, fix it".

---

## 1. What was benchmarked and why it was needed

By 2019 more than 70 trajectory-inference methods existed, almost all validated by their authors on datasets of their own choosing with no common metric. Saelens *et al.* evaluated **45 methods** on **110 real** and **229 synthetic** datasets along four axes — accuracy, scalability, stability, usability — and released everything as the `dynverse` framework with containerised methods so results were reproducible.

**The organising insight:** a trajectory has two parts, the **topology** (how many branches, in what arrangement) and the **ordering along it** (pseudotime). Most methods were evaluated only on ordering, which is the easier half. The benchmark showed that topology recovery is where methods differ most and fail most.

### The topology zoo

| Topology | Shape | Example |
|---|---|---|
| Linear | A → B | Maturation with no fate choice |
| Bifurcating | A → {B, C} | A single fate decision |
| Multifurcating | A → {B, C, D, …} | Several fates from one progenitor |
| Tree | Nested bifurcations | Haematopoiesis |
| Cyclic | A → B → C → A | Cell cycle |
| Connected graph | Loops and branches | Complex differentiation |
| Disconnected | Separate components | Multiple unrelated lineages in one sample |

Methods are divided by the topologies they *can* express: fixed-linear methods cannot represent a branch no matter the data, free-topology methods can represent anything and therefore can also hallucinate branches.

## 2. The four metric families (know all four)

| Family | Metric | What it measures | Computation |
|---|---|---|---|
| **Topology** | **HIM** (Hamming–Ipsen–Mikhailov) | Is the branching structure right? | A graph distance combining a Hamming term on the adjacency (edge agreement) with the Ipsen–Mikhailov term (spectral, Laplacian eigenvalue distance), so both local wiring and global shape count |
| **Branch assignment** | **F1 branches** | Are cells put on the right branches? | Branches are matched between prediction and truth, then an F1 over the cell sets: recall = fraction of a true branch's cells recovered, precision = fraction of a predicted branch's cells that belong |
| **Ordering** | **cordist** (correlation between geodesic distances) | Is the relative position of cells along the trajectory right? | Geodesic distances between cell pairs along the predicted trajectory are correlated with those along the true one — a global ordering measure insensitive to direction and scale |
| **Features** | **wcor** | Are the genes that change along the trajectory the right ones? | Weighted correlation between predicted and true feature importances |

The **overall score** is a geometric mean of the four, chosen deliberately: a geometric mean is zero if any component is zero, so a method that nails pseudotime while producing the wrong topology cannot score well. Arithmetic averaging would have hidden exactly the failure the benchmark exists to expose.

⚖️ **Trade-offs in the metrics themselves.** HIM is sensitive to the number of branches, so predicting one extra branch is penalised heavily even if cells are otherwise ordered correctly; cordist is insensitive to direction, so a perfectly reversed trajectory scores well and direction must be supplied separately (usually by a root cell); F1 branches depends on the branch-matching step, which is itself ambiguous when branch counts differ; and wcor depends on how "true" feature importance was defined in the synthetic data, which does not exist for real data.

## 3. Headline results

1. **No method wins everywhere.** Performance depends on the dataset's topology, so the recommendation is a decision tree, not a ranking.
2. **Topology is the discriminator.** Methods that free the topology often recover linear data as branching — they hallucinate.
3. **Prior information helps a lot.** Supplying a known start cell, the expected number of branches, or time-point labels improves performance substantially — and if you know the topology, **fix it**, because a method constrained to the correct topology beats a free method on that topology.
4. **Strong general performers:** PAGA, Slingshot, and PAGA Tree ranked highly across topologies in the published comparison, with Slingshot particularly good on simple topologies.
5. **Complexity does not buy accuracy.** Elaborate methods did not systematically beat simpler ones.
6. **Scalability, stability and usability vary enormously** and are reported separately: some accurate methods fail on large datasets, and many had poor documentation or crashed on real inputs.

## 4. Stability and usability — often forgotten

- **Stability** was measured by rerunning methods on subsampled data (and different seeds) and comparing trajectories. A method whose topology changes when 5% of cells are removed cannot support a biological claim, regardless of its accuracy on the full data.
- **Usability** was scored against a checklist covering documentation, availability, code quality, tutorials and behaviour on edge cases — unglamorous but the reason some accurate methods go unused.

## 5. Limitations of the benchmark

- **Synthetic data come from a simulator** whose assumptions may favour methods aligned with it; real datasets have **inferred rather than known** gold-standard topologies, usually from marker genes or sorted populations, so the reference is itself uncertain.
- Methods were run with **default or lightly tuned parameters**; expert tuning could change the ranking.
- Published in 2019, so methods and versions since are not covered — including RNA-velocity-based approaches.
- "Accuracy" against a reference topology is not the same as recovering the real biology; a trajectory can be topologically correct and still not be a differentiation process.
- **The deepest caveat, which should be stated in any answer:** a pseudotemporal ordering is a geometric statement about similarity in expression space, not evidence of a temporal process. Cells are captured at one instant; the trajectory is a hypothesis to be tested by lineage tracing, time courses or perturbation.

## 6. Exam-style questions

**Q1.** Name the topology classes a trajectory method may have to recover.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The benchmark distinguishes linear trajectories, in which cells progress from one state to another without a fate choice; bifurcating trajectories, in which one progenitor gives rise to two outcomes; multifurcating trajectories, with more than two outcomes from a single point; trees, which are nested bifurcations such as those seen in haematopoiesis; cyclic trajectories such as the cell cycle; connected graphs that contain both loops and branches; and disconnected trajectories, in which several unrelated lineages are present in the same dataset as separate components. Methods differ in which of these they are capable of expressing at all, so a method constrained to a linear topology cannot represent a branch regardless of the data, while a method with a free topology can represent anything and can therefore also invent branches that are not there.

**Grading keywords:** at least linear, bifurcating, multifurcating, tree, cyclic, graph, disconnected (0.75); the distinction between fixed and free topology and its consequences (0.75).

</details>

**Q2.** Explain the four metric families.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The topology metric is the Hamming-Ipsen-Mikhailov score, a graph distance that combines a Hamming component comparing the edges of the predicted and true trajectory graphs with the Ipsen-Mikhailov component comparing their Laplacian spectra, so that both local wiring and overall shape are assessed; it answers whether the branching structure is right. The branch-assignment metric is the F1 of branch membership, computed by matching predicted branches to true ones and then taking an F1 over the sets of cells assigned to them, so recall is the fraction of a true branch recovered and precision the fraction of a predicted branch that belongs there. The ordering metric, cordist, correlates the geodesic distances between pairs of cells measured along the predicted trajectory with those measured along the true one, which captures relative position globally and is insensitive to overall scale and to direction. The feature metric, wcor, is a weighted correlation between predicted and true feature importances, asking whether the genes identified as varying along the trajectory are the right ones. The overall score is the geometric mean of the four, so that a method scoring zero on any one of them cannot obtain a good total.

**Grading keywords:** HIM with both Hamming and spectral components (0.5); F1 branches with the matching step and the recall/precision reading (0.5); cordist as correlation of geodesic distances, direction-insensitive (0.5); wcor on feature importances (0.25); geometric mean and its consequence (0.5).

</details>

**Q3.** Why a geometric rather than an arithmetic mean of the four scores?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A geometric mean goes to zero whenever any one of its components is zero and is generally dominated by the weakest component, whereas an arithmetic mean allows a strong score on one axis to compensate for a failure on another. The benchmark's central finding is that methods frequently order cells correctly while getting the branching structure wrong, so under an arithmetic mean such a method would score respectably on the strength of its pseudotime alone and the failure the benchmark exists to expose would be averaged away. Using a geometric mean encodes the judgement that the four properties are conjunctive requirements rather than interchangeable ones: a trajectory with the wrong topology is not a partially correct answer, because the branches that downstream analysis would interpret do not exist, so no amount of accuracy in the ordering redeems it.

**Grading keywords:** geometric mean is zero if any component is zero and is dominated by the weakest (0.5); the failure mode is right ordering with wrong topology (0.75); the properties are conjunctive, wrong topology is not partially correct (0.5).

</details>

**Q4.** Why does fixing the topology help when it is known?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Freeing the topology means the method must infer the number and arrangement of branches from noisy, high-dimensional data as well as inferring the ordering, which is a far harder estimation problem and one in which noise can easily be read as structure; the benchmark observed that free-topology methods frequently return branching trajectories for data that are genuinely linear. Fixing the topology to the known truth removes that entire source of error and converts the task into the easier one of placing cells along a structure that is given, so the method's remaining capacity is spent on the ordering rather than on rediscovering what is already known. This is simply the standard statistical point that constraining a model with correct prior information reduces variance without introducing bias, and it is why the benchmark recommends supplying whatever is genuinely known, such as the starting cell, the number of expected fates or time-point labels; the obvious caveat is that fixing an incorrect topology forces the data into the wrong shape and the resulting trajectory will look confident and be wrong.

**Grading keywords:** free topology must infer structure from noise and tends to hallucinate branches (0.75); fixing removes that error source, leaving only the ordering (0.5); variance reduction from correct prior information (0.5); caveat that a wrong fixed topology is confidently wrong (0.5).

</details>

**Q5.** A collaborator reports that their method ranks first on their own data. What do you ask?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** I would ask which datasets were used and whether they span more than one topology, since the benchmark's central finding is that performance is topology-dependent and a method can win convincingly on bifurcating data while failing on linear or cyclic data. I would ask which metrics were reported, and specifically whether topology was scored at all or only ordering, because a method can order cells correctly while returning the wrong branching structure and reporting only pseudotime accuracy conceals that. I would ask how the baselines were configured, whether they received the same prior information, the same tuning effort and the same preprocessing, since comparisons in which the authors' method is tuned and the baselines are run with defaults are the norm and are not informative. I would ask whether the gold-standard topology was known or inferred, and if inferred, from what, since a reference derived from the same expression data it is used to judge is partly circular. Finally I would ask about stability under subsampling and across seeds, and whether the comparison can be reproduced in the dynverse containers so that it sits alongside the published results rather than beside them.

**Grading keywords:** which topologies, since performance is topology-dependent (0.5); was topology scored or only ordering (0.75); equal configuration, tuning and priors for baselines (0.5); provenance of the gold standard and circularity (0.5); stability and reproducibility in a common framework (0.25).

</details>

**Q6.** What does it mean that cordist is insensitive to direction, and why does that matter?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Cordist correlates pairwise geodesic distances along the predicted trajectory with those along the true one, and distances are symmetric, so reversing the trajectory end to end leaves every pairwise distance unchanged and the score identical; the metric therefore measures the geometry of the ordering but says nothing about which end is the beginning. This matters because almost every biological interpretation depends on direction, since whether a gene is switched on or off during a process, and which population is the progenitor, reverse completely under a reversal. Direction must therefore be supplied by information that is not in the ordering itself, most commonly by designating a root cell or root cluster from marker genes, by using sampling time points, or by using RNA velocity; the practical consequence is that a method reported as accurate by cordist may still be pointing the wrong way, and the root choice becomes a separate assumption that has to be stated and justified alongside the trajectory.

**Grading keywords:** distances are symmetric so reversal leaves cordist unchanged (0.75); direction determines all biological interpretation, including which population is the progenitor (0.75); direction must come from a root, time points or velocity, and is a separate stated assumption (0.5).

</details>

**Q7.** Why was stability measured, and how should it change what you report?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Stability was measured by rerunning methods on subsampled datasets and across random seeds and comparing the trajectories obtained, because a method can be accurate on a particular dataset and yet produce a different topology when a small fraction of the cells is removed, which means the structure is being driven by individual cells rather than by a reproducible signal. This matters more than accuracy for practical purposes: a biological claim that a progenitor bifurcates into two fates cannot rest on a branch that disappears when five per cent of the data are dropped, and reviewers cannot detect the problem from a single figure. It should change reporting in a direct way, namely that a published trajectory ought to be accompanied by evidence that the topology is reproducible, for instance by showing the trajectory recovered from several subsamples and several seeds, by reporting how often each branch appears across those runs, and by refraining from interpreting any branch that is not stable, rather than presenting a single run as the result.

**Grading keywords:** measured by subsampling and reseeding, comparing recovered trajectories (0.5); an unstable topology cannot support a biological claim (0.75); report multi-run reproducibility and branch frequency, do not interpret unstable branches (0.75).

</details>

**Q8.** Give three reasons a method might score well on the benchmark and still mislead on a new dataset.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** First, the benchmark's synthetic datasets come from a particular simulator whose generative assumptions, such as how expression changes along a branch and what the noise looks like, may happen to match the inductive bias of some methods, so a high score can partly reflect agreement with the simulator rather than general accuracy, and a new dataset whose biology violates those assumptions will not behave the same way. Second, performance is strongly topology-dependent and the aggregate score averages over the benchmark's mixture of topologies, so a method that is excellent on bifurcating data and poor on cyclic or disconnected data can rank highly overall and then fail outright on a dataset of the type it is bad at, which is precisely why the authors recommend a decision tree rather than a ranking. Third, the gold standards for the real datasets were inferred, typically from marker genes or sorted populations, so a method scoring well may be agreeing with the same kind of reasoning that produced the reference rather than with the underlying truth, and on a new system where that reasoning is unavailable or wrong the agreement does not transfer. A fourth reason worth adding is that the benchmark scores accuracy, stability and usability separately, so a method can score well on accuracy while being unstable under subsampling or impossible to run on a dataset of realistic size.

**Grading keywords:** simulator assumptions may match some methods' inductive biases (0.75); aggregate scores hide topology dependence, hence the decision tree (0.75); inferred gold standards risk agreement with the reference's own reasoning (0.75); optional fourth, accuracy scored separately from stability and scalability (0.25).

</details>

**Q9.** Write the paragraph you would include in a paper to justify your choice of trajectory method.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** I would state the expected topology and its biological basis first, for example that the system under study is a single differentiation from a known progenitor to two mature fates, supported by the marker genes and sorted populations that define those fates, and I would say that the method was therefore constrained to a bifurcating topology rather than left free, citing the benchmark's finding that free-topology methods frequently return branching structure for data of simpler topology and that supplying correct prior information improves recovery. I would name the method chosen together with the alternatives considered and the reason, referring to the benchmark's topology-specific guidelines rather than to an overall ranking, and I would record the prior information supplied, namely the root cell or cluster and its marker-based justification, since the ordering metric itself is insensitive to direction. I would then report the robustness checks: the trajectory recovered from several random subsamples and seeds to show that the topology is stable, agreement with at least one alternative method, and the sensitivity of the conclusions to the main preprocessing choices. Finally I would state plainly that pseudotime is an ordering in expression space rather than a measurement of time, that the inferred trajectory is a hypothesis about a dynamic process constructed from cells captured at a single instant, and I would name the orthogonal evidence that supports it, such as sampling time points, lineage tracing or perturbation of the implicated regulators.

**Grading keywords:** expected topology stated with biological basis and fixed accordingly, citing the hallucination finding (0.75); method and alternatives justified by topology-specific guidance, root and its justification recorded (0.5); robustness across subsamples, seeds, an alternative method and preprocessing (0.75); explicit statement that pseudotime is not time, with named orthogonal evidence (0.5).

</details>

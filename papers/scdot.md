# scDOT: Optimal Transport Informed by Deconvolution for Spatial Mapping

**Paper:** Nguyen, H. *et al.* "scDOT: optimal transport for mapping senescent cells in spatial transcriptomics." *Genome Biology* 25 (2024). [doi:10.1186/s13059-024-03426-0](https://doi.org/10.1186/s13059-024-03426-0)
**Lecture link:** **L10 (spatial) — the worked example of optimal transport.** The GCN example of the same lecture is [SpaGCN](papers/spagcn.md). The OT thread continues in [STORIES](papers/stories.md) (OT as a training loss), [Waddington-OT and moscot](papers/waddington-ot.md) (OT across time), [OmicsTweezer](papers/omicstweezer.md) (OT for domain adaptation) and [DOT](papers/dot.md) (a different multi-objective OT method); the deconvolution half connects to [CIBERSORT](papers/cibersort.md), [cell2location](papers/cell2location.md), [Tangram](papers/dot.md) and the [L6 benchmark](papers/deconvolution-14-years.md).
**⚠️ Note.** This page is written from the ML4G lecture-10 slides, which present the method in detail, plus the published abstract. Verify the experiments, baselines and quantitative results against the paper before quoting them.
**Keywords:** scDOT, optimal transport, transport plan, coupling matrix, conservation of mass, Monge, Kantorovich, cost matrix, cosine distance, entropic regularisation, Sinkhorn, deconvolution, NNLS, signature matrix, cell type proportions, spatial mapping, Visium, senescence, declarative neural network, joint optimisation

> **TL;DR.** Spot-based spatial data have every gene but no single cells; scRNA-seq has single cells but no location. scDOT maps the cells onto the spots with **optimal transport**, and couples that mapping to a **deconvolution** of the same spots. Deconvolution by non-negative least squares says what *fraction* of each spot is each cell type; OT says which *individual cells* go where. The constraint $\gamma \times C = P$ — the mass of cells of each type transported into a spot must equal the proportion inferred for that type in that spot — ties the two together, so each half corrects the other, and the whole thing is differentiable and solved by gradient descent.

> **🧭 EXAM USE.** This is the lecture's vehicle for the OT vocabulary, so know the definitions cold: **transport plan / coupling matrix**, the **admissible set** (conservation of mass), **cost matrix**, **entropic regularisation**, and why **cosine distance** is the right cost between two different technologies. Then the design point: what the joint constraint buys over running deconvolution and mapping separately.

---

## 1. The problem

The lecture frames it as a resolution-versus-coverage trade-off. Spot-based spatial transcriptomics (Visium) captures the full transcriptome but each spot pools several cells. Imaging-based platforms resolve single cells but measure a panel of a few hundred genes. Single-cell-resolved, genome-wide spatial data is, in the lecture's phrasing, very expensive — with Visium HD and similar platforms the exception, and still costly with limited capture efficiency.

Both scRNA-seq and Visium are individually affordable and both are genome-wide. So: **map the scRNA-seq cells onto the Visium spots** and obtain, computationally, single cells with locations and full transcriptomes.

A second motivation runs underneath, and gives the paper its title: rare and transcriptionally subtle populations such as **senescent cells** are precisely the ones that a spot-level average hides and that a small marker panel misses.

---

## 2. Optimal transport in one page

The lecture builds the vocabulary from scratch; these are the definitions to reproduce.

**Transport.** Monge (1781) asked for the cheapest way to move stones from quarries to fortifications. Mathematically: how to transform one point cloud into another. Here the point clouds are sets of cells and spots described by vectors in $\mathbb{R}^d$.

**Why genomics needs it.** The assays are **destructive** — you cannot measure the same cells twice — so there is never a correspondence between two datasets. OT provides a principled guess at an alignment between two sets of cells $X$ and $Y$.

**Why not something simpler.**

- *Nearest-neighbour matching* is the naive approach: each point takes its closest partner. Some points in $Y$ are never chosen and others are chosen many times, so it is not a correspondence and conserves nothing.
- *One-to-one matching* requires $Y$ to be a permutation of $X$, which needs equal cardinality — essentially never true of biological data.

**Transport plan (coupling matrix).** The generalisation of a permutation: a matrix $P \in \mathbb{R}_+^{n\times m}$, where $n=\lvert X\rvert$ and $m=\lvert Y\rvert$. $P_{ij}=0$ means no association between $x_i$ and $y_j$; $P_{ij}>0$ gives the strength of the association. The **admissible set** is defined by **conservation of mass**: the row sums must equal the source weights and the column sums the target weights,

$$\Pi(a,b)=\{P \in \mathbb{R}_+^{n\times m} : P\mathbf{1}_m = a,\; P^\top\mathbf{1}_n = b\}.$$

The lecture's picture is farmers with supplies $p_X$ and bakeries with demands $p_Y$: everything produced is delivered, and everyone's demand is met.

**Cost.** A cost function between a pair of points — Euclidean, cosine, and others; the lecture notes this is an active research area. The total cost of a plan is $\langle P, M\rangle = \sum_{ij}P_{ij}M_{ij}$, and optimal transport minimises it over the admissible set.

**Computation.** Exact solutions are expensive (roughly cubic in the number of points). Modern solvers use **entropic regularisation**, which adds $-\varepsilon H(P)$ to the objective and makes it solvable by the Sinkhorn algorithm — matrix–vector iterations, GPU-friendly, differentiable. The lecture adds that low-rank approximations of the cost and coupling matrices make the runtime **linear** in the size of the point clouds. The price of entropic regularisation is a blurrier plan: larger $\varepsilon$ spreads mass more widely, and a plan between a distribution and itself has non-zero cost unless the divergence is **debiased** (compare [STORIES](papers/stories.md)).

---

## 3. The deconvolution half

With $Y \in \mathbb{R}^{m\times p}$ the spatial profiles ($m$ spots, $p$ genes):

$$Y = P\,S,\qquad P \in \mathbb{R}^{m\times c},\; S \in \mathbb{R}^{c\times p}$$

where $S$ is the **signature matrix**, the known expression profile of each of $c$ cell types, defined by the scRNA-seq data, and $P$ holds the **cell-type proportions** to be estimated per spot. Solved by **non-negative least squares**.

*Note on notation:* the lecture warns that scDOT uses $P$ for the proportion matrix, whereas $P$ is the conventional symbol for the transport plan. scDOT writes the plan as $\gamma$. This page follows scDOT.

---

## 4. The mapping half

With $X \in \mathbb{R}^{n\times p}$ the scRNA-seq profiles and $Y$ the spatial profiles:

- **Cost matrix** $M \in \mathbb{R}_+^{m\times n}$ holds the distance between every spot and every cell.
- The chosen distance is **cosine distance**. The lecture gives the reason explicitly: it is **scale invariant**, so it can accommodate the differences in measurement sensitivity between the two technologies. Visium and scRNA-seq differ systematically in depth, capture efficiency and dynamic range; a Euclidean cost would be dominated by those global differences rather than by profile shape, and would map cells to spots by sequencing depth.
- The **transport plan** $\gamma \in \mathbb{R}_+^{m\times n}$ is found by minimising $\langle \gamma, M\rangle$ over the admissible set, with **entropic regularisation**.

---

## 5. The joint constraint — the idea of the paper

Deconvolution and mapping are two views of the same quantity, so scDOT ties them with

$$\gamma \times C \;=\; P$$

where $C$ is a **binary matrix giving the cell type of each cell** (cells × types, one-hot rows). Multiplying the plan by $C$ sums the transported mass by cell type, so the left-hand side is "how much mass of each cell type OT moved into each spot" and the right-hand side is "the proportion of each cell type that deconvolution inferred for that spot". Intuitively, as the lecture puts it, the mass of all cells moved to each spot must correspond to the proportions inferred in the deconvolution step, and vice versa.

The objective combines the two terms — the NNLS reconstruction error of the deconvolution and the regularised transport cost of the reconstruction — under this constraint. The whole problem is **differentiable** and is solved by gradient descent using declarative neural network layers, which is to say the solution of the inner optimisation is treated as a differentiable function of its inputs so gradients can be propagated through it.

**What the coupling buys.** Each half constrains the other's failure mode. OT alone has no reason to respect composition: it is free to pile cells of a type into a spot that contains none, since its only objective is profile similarity, and with a noisy spot it will happily do so. Deconvolution alone gives proportions and no identities, so it cannot say *which* macrophage is in a spot, only how much macrophage. Composing them in sequence propagates the first stage's errors into the second with no feedback. Solving them together means the proportions are constrained to be achievable by an actual assignment of real cells, and the assignment is constrained to reproduce the inferred composition — which is also how the method is intended to pick up rare populations such as senescent cells, since the deconvolution supplies a composition target the mapping must honour rather than smoothing them away.

---

## 6. Limitations and criticism

- **The signature matrix is a fixed input.** The deconvolution is reference-based, so a cell type or state absent from the scRNA-seq data cannot appear in $P$, and the constraint then propagates that gap into the mapping. For a method aimed at *senescent* cells, whose definition and markers are contested, this matters: the answer depends on whether senescent cells were annotated as a type in the reference.
- **Conservation of mass is a strong assumption.** The marginals have to be specified: each spot's demand and each cell's supply. If the scRNA-seq composition differs from the tissue's — and it does, because dissociation destroys cell types unevenly — the constraint forces cells into spots to balance the books. This is the same unmatched-mass problem that unbalanced OT exists to solve.
- **Cosine distance discards magnitude altogether**, which is the point, but it also means a spot dominated by one highly expressed programme and a cell expressing the same programme weakly are treated as equally good matches.
- **Entropic regularisation blurs the plan**, so $\gamma$ is a soft assignment; reading a single cell's location off it requires a threshold, and the result depends on $\varepsilon$.
- **Evaluation is the usual problem.** There is no ground truth for which cell was where. Validation is necessarily indirect: held-out gene imputation, concordance with an independent single-cell-resolution platform on an adjacent section, or marker-based plausibility — each with its own circularity.

---

## 7. Cheat sheet

| | |
|---|---|
| **Task** | Map scRNA-seq cells onto spatial spots and deconvolve those spots, jointly |
| **Inputs** | $X$ ($n$ cells × $p$ genes), $Y$ ($m$ spots × $p$ genes), $C$ (cell × type, binary), signature $S$ ($c$ × $p$) |
| **Deconvolution** | $Y = P S$, NNLS, $P$ = spot × cell-type proportions |
| **Mapping** | transport plan $\gamma \in \mathbb{R}_+^{m\times n}$ minimising $\langle\gamma, M\rangle$, entropically regularised |
| **Cost** | **cosine distance** — scale invariant, absorbs sensitivity differences between technologies |
| **Coupling** | $\gamma \times C = P$: transported mass per type per spot = inferred proportion |
| **Solver** | differentiable, gradient descent through declarative layers |
| **OT vocabulary** | plan/coupling $P$ or $\gamma$; admissible set = conservation of mass (row and column marginals); cost matrix $M$; Sinkhorn + entropic regularisation; low-rank → linear runtime |
| **Weaknesses** | reference-bound signature; mass conservation under dissociation bias; blurred soft plan; no ground truth |

---

## 8. Exam-style questions

**Q1. Optimal transport vocabulary (4 pts).** (a) Define a transport plan and the set of admissible plans. (1.5 pts) (b) Why are nearest-neighbour matching and one-to-one matching inadequate for single-cell data? (1.5 pts) (c) What is entropic regularisation for, and what does it cost? (1 pt)

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A transport plan, also called a coupling matrix, is a non-negative matrix $P$ of size $n \times m$, where $n$ and $m$ are the numbers of points in the two sets being related; the entry $P_{ij}$ is zero when there is no association between point $x_i$ and point $y_j$ and otherwise gives the strength of the association, so the plan generalises a permutation by allowing one point's mass to be split across several partners. The admissible set is defined by conservation of mass: the row sums of $P$ must equal the prescribed weights of the source points and the column sums must equal those of the targets, so that everything supplied is delivered and every demand is exactly met, which in the lecture's illustration means that every farmer's output reaches a bakery and every bakery receives what it needs. Nearest-neighbour matching is inadequate because it is not a correspondence at all: each point independently takes its closest partner, so some target points are chosen repeatedly and others never, nothing is conserved, and the result can map an entire population onto a single target. One-to-one matching is inadequate for a different reason: it requires the target set to be a permutation of the source set, hence equal cardinalities, which is essentially never true of biological data where the number of sequenced cells and the number of spatial locations are unrelated. Optimal transport sits between the two, allowing mass to be split and merged while still conserving it. Entropic regularisation adds a negative entropy term to the objective, which makes the problem strictly convex and solvable by the Sinkhorn algorithm as a sequence of matrix–vector operations rather than by a cubic-time linear program; it is also differentiable, which is what allows the transport cost to be used inside a gradient-based learning procedure, and combined with low-rank approximations of the cost and coupling matrices it brings the runtime down to linear in the number of points. The cost is that the regularised plan is blurred: mass is spread over more pairs than the true optimum would use, the blurring grows with the regularisation strength, and the regularised cost between a distribution and itself is not zero, which is why debiased variants such as the Sinkhorn divergence are used when the quantity is treated as a loss.

**Grading keywords:** plan defined as a non-negative matrix with $P_{ij}$ as association strength, generalising a permutation (0.75); admissible set = conservation of mass, row and column marginals (0.75); nearest neighbour is not a correspondence, points unmatched or reused, nothing conserved (0.75); one-to-one needs equal cardinality, false in biology (0.75); entropic regularisation gives Sinkhorn, cheap and differentiable, linear with low rank (0.5); cost is a blurred plan and non-zero self-cost, hence debiasing (0.5).

</details>

**Q2. The cost function (2 pts).** scDOT uses cosine distance as the cost between a cell and a spot. Why cosine rather than Euclidean, and what does the choice give up?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Cosine distance is used because it is scale invariant: it depends only on the direction of the expression vector, not its magnitude, so it compares the shape of a profile rather than its absolute level. The two datasets being matched come from different technologies, single-cell RNA sequencing and spot-based spatial transcriptomics, which differ systematically in sequencing depth, capture efficiency and dynamic range, and a spot moreover aggregates several cells so its total counts are larger by construction. A Euclidean cost would be dominated by these global differences in magnitude, with the consequence that the cheapest plan would align cells to spots according to total expression level rather than according to cell identity, and the systematic offset between platforms would have to be removed by normalisation before the cost was meaningful at all. Cosine distance absorbs that difference automatically, which is exactly what the lecture gives as the justification. What the choice gives up is all information carried by magnitude. A cell expressing a programme weakly and a spot dominated by the same programme expressed strongly have the same direction and are therefore treated as an equally good match, so the cost cannot distinguish a lowly expressing cell from a highly expressing one of the same type, and it cannot use overall transcriptional activity, which is itself biologically informative, for example in distinguishing proliferating from quiescent cells or, relevant to this paper's motivation, senescent cells with altered secretory output. The scale information is not entirely lost to the method, since the deconvolution half works on untransformed profiles and the mass-conservation constraint carries abundance information, but it is lost to the cost that decides which cell goes where.

**Grading keywords:** cosine is scale invariant, compares direction/shape not magnitude (0.5); the two technologies differ in depth, sensitivity and dynamic range, and spots aggregate cells, so a Euclidean cost would match by magnitude (0.75); gives up magnitude information, a weakly and a strongly expressing cell are indistinguishable, and overall transcriptional activity is biologically meaningful (0.75).

</details>

**Q3. The joint constraint (3 pts).** (a) State the constraint $\gamma \times C = P$ and explain what each factor is and what the equation asserts. (1.5 pts) (b) What would go wrong if deconvolution and mapping were run sequentially instead? (1.5 pts)

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** In the constraint, $\gamma$ is the transport plan, a non-negative matrix of spots by cells whose entries give how much of each single cell is assigned to each spot, $C$ is a binary matrix of cells by cell types in which each row has a single one marking that cell's annotated type, and $P$ is the proportion matrix of spots by cell types produced by the deconvolution. The product $\gamma C$ therefore sums the transported mass within each cell type, giving, for each spot, how much total mass of each type the transport plan placed there, and the equation asserts that this must equal the composition that deconvolution independently inferred for that spot. In the lecture's wording, the mass of all cells moved to a spot must correspond to the proportions inferred for that spot, and conversely. The two halves of the method thus solve the same quantity from two directions and are forced to agree. If they were run sequentially, two things would go wrong. First, errors would propagate in one direction with no feedback: whichever step ran first would fix its output, and the second step would be obliged to work around any mistake in it, so a misestimated proportion for a spot could never be corrected by the evidence that no cell in the reference actually resembles that spot. Second, and more fundamentally, the two steps answer complementary and individually incomplete questions. Deconvolution returns proportions without identities, so it can say how much of a spot is macrophage but not which macrophage, and in particular cannot give a single cell a location. Optimal transport returns identities without any constraint on composition, since its objective is only profile similarity under mass conservation, so nothing prevents it from piling cells of one type into a spot that contains none of that type whenever the profiles happen to be similar, which is a real risk with sparse and noisy spots. Solving them jointly means each half constrains the other's characteristic failure: the proportions must be achievable by an actual assignment of real cells, and the assignment must reproduce the inferred composition. This is also how the method is meant to retain rare populations such as senescent cells, since the deconvolution supplies a composition target that the mapping is obliged to honour rather than averaging them into a more abundant neighbour.

**Grading keywords:** $\gamma$ plan spots × cells, $C$ binary cell × type, $P$ spot × type proportions, $\gamma C$ sums transported mass by type (1.0); the equation asserts agreement between transported mass and inferred composition (0.5); sequential propagates errors with no feedback (0.5); deconvolution gives proportions without identity, OT gives identity without composition control and can pile a type into a spot that lacks it (0.75); joint solution makes each constrain the other, relevant to retaining rare populations (0.25).

</details>

**Q4. Critique (3 pts).** Name three limitations of scDOT and propose a validation strategy, saying what each strategy can and cannot establish.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The first limitation is that the deconvolution half is reference-based: the signature matrix is built from the single-cell data, so a cell type or state that is absent from the reference cannot appear in the estimated proportions, and because the joint constraint forces the transport plan to reproduce those proportions, the gap propagates into the mapping as well. For a method whose stated motivation is finding senescent cells this is particularly sharp, since senescence has no settled marker definition and whether it appears at all depends on how the reference was annotated. The second is that conservation of mass is a strong and possibly wrong assumption. The marginals must be specified in advance, and the single-cell composition is not the tissue's composition, because dissociation destroys cell types at different rates and quality-control filtering removes them unevenly; when the supplies do not match the demands, the constraint resolves the discrepancy by forcing cells into spots regardless, which is exactly the situation unbalanced optimal transport exists to handle. The third is that entropic regularisation makes the plan soft, so a cell is not placed at a location but spread over many, and extracting a definite assignment requires a threshold whose value, and therefore whose answer, depends on the regularisation strength. For validation, the most informative strategy is to profile an adjacent section of the same tissue on a single-cell-resolution platform such as MERFISH or Xenium and ask whether the predicted spatial distribution of each cell type matches the observed one; this can establish that compositions and spatial patterns are right at the population level, but it cannot establish that any individual cell was placed correctly, because the adjacent section contains different cells. A second strategy is held-out gene imputation: withhold genes from the mapping, predict their spatial pattern from the transported cells, and compare against the measured spatial pattern, scored by correlation per gene. This tests whether the plan carries real transcriptional information, but it is biased towards genes that vary with cell-type composition, which the deconvolution half already captures, so it is a weak test of the mapping specifically. The third is marker-based plausibility, checking that the predicted locations of known populations agree with the anatomy; this is the easiest to run and the weakest evidence, since it confirms expectation and cannot distinguish a correct mapping from one that reproduces the markers that drove the cost in the first place. Taken together they can bound the method's reliability at the population level, and none of them can validate it at the single-cell level, which no available experiment can do.

**Grading keywords:** reference-bound signature, missing states propagate through the constraint, acute for senescence (0.75); mass conservation with dissociation bias and mismatched marginals, unbalanced OT as the fix (0.75); entropic blurring and threshold-dependent assignment (0.5); at least two validation strategies with what each can and cannot establish, including the point that no experiment validates single-cell placement (1.0).

</details>

---

## Sources

- Nguyen, H. *et al.*, *Genome Biology* 25 (2024), doi:10.1186/s13059-024-03426-0.
- ML4G lecture 10 (spatial): slides on transport theory, transport plans and conservation of mass, transport cost, the scDOT deconvolution step, the mapping step and the joint constraint.
- Review of optimal transport in genomics referenced by the lecture: *Nature Reviews Methods Primers* (2024), doi:10.1038/s43586-024-00334-2.

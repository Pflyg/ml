# Fourteen Years of Cellular Deconvolution: Review and Benchmark of 53 Methods

**Paper:** Nguyen, H., Nguyen, H., Tran, D., Draghici, S. & Nguyen, T. "Fourteen years of cellular deconvolution: methodology, applications, technical evaluation and outstanding challenges." *Nucleic Acids Research* 52(9), 4761–4783 (2024). [doi:10.1093/nar/gkae267](https://doi.org/10.1093/nar/gkae267) · R package: [DeconBenchmark](https://github.com/tinnlab/DeconBenchmark)
**Lecture link:** **L6 (deconvolution) — the after-lecture paper, graded.** This is the benchmark the L6 questionnaire is about. For the methods it reviews see [CIBERSORT](papers/cibersort.md), [CIBERSORTx](papers/cibersortx.md), [BayesPrism](papers/bayesprism.md), [OmicsTweezer](papers/omicstweezer.md), [CDState](papers/cdstate.md), [Statescope](papers/statescope.md); for the spatial variant see [cell2location](papers/cell2location.md), [DOT](papers/dot.md), [SpaRank](papers/sparank.md). A second, differently scoped benchmark page is [Benchmarking Bulk Deconvolution Methods](papers/deconvolution-benchmark.md).
**Keywords:** deconvolution review, 53 methods, DeconBenchmark, reference-based, reference-free, semi-reference-free, signature matrix, proportion matrix, NNLS, weighted constrained least squares, W-CLS, DWLS, MuSiC, CIBERSORT, nu-SVR, Linseed, MCP-Counter, DSA, dtangle, scoring methods, NMF, non-uniqueness, validation strategies, pseudobulk simulation, cell line mixture, matched single-cell, flow cytometry, clinical enrichment, accuracy, scalability, consistency, stability, usability, MAE, Spearman, Tabula Sapiens, CELLxGENE, 283 cell types, 30 tissues, 63 individuals

> **TL;DR.** Fourteen years of deconvolution have produced 53 published methods, no agreement on how to validate them, and a literature in which every method is the best method in its own paper. This review does three things: it organises the methods by what they require as input and what algorithm they run; it catalogues the **five validation strategies** the field uses and states the bias of each; and it runs all of them on one common benchmark — 283 cell types from 30 tissues of 63 individuals (Tabula Sapiens and CELLxGENE) — scoring not only **accuracy** but **scalability, consistency, stability and usability**, because a method that crashes or cannot be installed is useless however accurate it is. The headline result is deflating in a useful way: **reference-based linear models win**, with **DWLS** and **MuSiC** at the top, both of which are weighted constrained least squares with a gene-weighting scheme.

> **🧭 EXAM USE.** The L6 questionnaire asks four things that map exactly onto this page: (1) the **motivation, the mathematical assumption and the supervised/unsupervised split** with a limitation for each — §1–§3; (2) the **two biases of the matched single-cell validation**, the "third approach" — §4; (3) how you would **evaluate a signature matrix**, not just proportions — §8; (4) **why NMF-style methods have no unique solution** — §3.

---

## 1. The problem and the assumption

Bulk RNA-seq is cheap, deep and abundant; it is also an average over an unknown mixture of cell types. A change in bulk expression between two conditions can mean that a gene's expression changed within a cell type, or that the *composition* changed with every cell type expressing exactly as before. Those are different biological claims and bulk data alone cannot distinguish them. Single-cell experiments resolve this directly but are expensive, so they exist for far fewer samples than the bulk archives already contain. Deconvolution exists to extract cell-type-level information from bulk data that has already been generated.

The mathematical assumption is **linear additivity**:

$$B \;=\; S \cdot P, \qquad B \in \mathbb{R}^{G \times N},\; S \in \mathbb{R}^{G \times K},\; P \in \mathbb{R}^{K \times N},\qquad \sum_{k} P_{kj} = 1,\;\; S,P \ge 0$$

- $B$ — bulk expression, genes × samples
- $S$ — the **signature matrix**: the expression profile of each cell type, genes × cell types
- $P$ — the **proportion matrix**: cell-type proportions per sample, cell types × samples, each column on the simplex

A bulk profile is the proportion-weighted sum of the cell-type profiles. Two consequences follow immediately and are worth saying in any exam answer. First, **the data must be in a linear space** — counts, CPM or TPM, never log-transformed, because $\log(\sum_k p_k s_k) \ne \sum_k p_k \log s_k$. Second, the estimated $P$ is a share of **mRNA**, not of cells, because $S$ is in units of expression; converting to cell fractions needs per-cell-type mRNA content.

---

## 2. The three families

| Family | What is given | What is estimated | Examples |
|---|---|---|---|
| **Reference-based (supervised)** | $S$, or a single-cell reference from which $S$ is built | $P$ | MuSiC, DWLS, CIBERSORT, CIBERSORTx, Scaden, DigitalDLSorter, AdRoit, spatialDWLS, SCDC, BayesPrism, EPIC, quanTIseq — 39 of the 53 |
| **Semi-reference-free** | marker genes only | $P$ (as scores) | MCP-Counter, DSA, Linseed, dtangle, TICPE — the "scoring" strategy |
| **Reference-free (unsupervised)** | nothing but $B$ (and often $K$) | $S$ **and** $P$ | NMF-based (9 methods), PCA-based (BisqueMarker, ReFACTor) — 11 in total |

**Limitation of the supervised family:** the answer is bounded by the reference. A cell type absent from $S$ has its signal distributed over the types that are present; a reference built on a different platform, tissue or patient population carries a platform effect straight into the proportions; and closely related types have nearly collinear signatures, so their individual proportions are poorly determined even when their sum is accurate.

**Limitation of the unsupervised family:** **non-uniqueness** plus **unlabelled output**. Six of the methods (debCAM, CellDistinguisher, deconf, ReFACTor, DeconICA, Deblender) return proportions with no cell-type labels at all, so an extra, manual step is needed to say what each component *is*.

---

## 3. Why matrix factorisation has no unique solution

This is the fourth L6 question and it has a two-line proof. If $B = SP$ and $Q$ is any invertible $K \times K$ matrix such that $SQ \ge 0$ and $Q^{-1}P \ge 0$ with columns still summing to one, then

$$B \;=\; S P \;=\; (SQ)(Q^{-1}P),$$

so $(SQ, Q^{-1}P)$ fits the data exactly as well as $(S,P)$. Non-negativity and the sum-to-one constraint shrink the set of admissible $Q$ but do not reduce it to the identity: the feasible region is a cone, and any rotation or shear that keeps both factors inside it is undetectable from $B$ alone. The review makes the same point geometrically, noting that the polygon defined by the constraints and objectives is **not convex**, so the optimisation has multiple local optima and the returned solution depends on initialisation.

Practical consequences: solutions vary across runs and seeds (which is why the benchmark scores **consistency** separately), the components need external anchoring — marker genes, sparsity, a sum-to-one constraint, cosine-similarity regularisation, or convex-hull/corner arguments — and the components are not automatically identifiable with real cell types.

---

## 4. The five validation strategies, and the bias of each

The heart of the review, and the source of the second L6 question.

| # | Strategy | Ground truth | Bias |
|---|---|---|---|
| **1** | **Simulate bulk from scRNA-seq or purified profiles** (pseudobulk) | exact, by construction | Simulated data embody the *same assumptions* the methods are built on, so any method is best on data simulated under its own assumptions. Large $N$ is cheap but unrealistic — no platform effect, no dissociation bias, no real noise structure. |
| **2** | **In vitro mixtures of cell lines** in known ratios | exact, physically | Realistic in principle, but low throughput: few samples and few cell types, so results overfit and generalise badly to complex tissues. |
| **3** | **Matched bulk + scRNA-seq from the same tissue sample** | proportions counted from the single-cell data | **Two biases to name:** (i) **dissociation bias** — cell types differ in how well they survive tissue dissociation (and in capture efficiency and mRNA content), so the single-cell "truth" is itself a distorted estimate of the real composition; (ii) **data leakage / circularity** — the same single-cell data commonly serves both as the ground truth *and* as the reference from which $S$ is built, so reference-based methods are scored against the very data they were given. The authors also note such matched data are scarce, and that the bulk and single-cell aliquots are different pieces of tissue, so genuine sampling differences add on top. |
| **4** | **Matched bulk + flow cytometry counts** | cell counts, not mRNA shares | Cytometry is available almost only for **blood**, so methods tuned on it overfit to blood and transfer poorly to solid tissue. Also limited to the handful of types the antibody panel covers. |
| **5** | **Enrichment against clinical variables** (survival, treatment, disease status) | none — expert interpretation | Indirect and circular: a plausible association (immunotherapy → more immune cells, type 2 diabetes → fewer beta cells) confirms expectation rather than accuracy, and cannot distinguish a good estimate from a biased one that happens to move in the right direction. The review calls it a last resort when no direct ground truth exists. |

---

## 5. The benchmark design

- **Data:** 30 tissues from two sources. **Tabula Sapiens** — tissues with at least two donors, giving 20 tissues, 15 donors, 135 cell types. **CELLxGENE** — tissues with at least five donors and ten cell types, giving 10 tissues, 48 donors, 148 cell types. In total **283 cell types, 30 tissues, 63 individuals**.
- **Construction:** for each tissue, one donor's cells build the **reference**, the remaining donors' cells build the **bulk samples** at pre-defined proportions. So the reference and the mixture come from *different people* — a deliberate step away from the usual circularity of approach 3, though it is still pseudobulk and therefore still approach 1 in kind.
- **Extra inputs** (number of cell types, single-cell data, signature matrix, marker genes) are supplied to whichever methods require them.
- **Software:** 50 of the 53 methods are containerised (Docker/Singularity) in the **DeconBenchmark** R package. Three (DCQ, TICPE, SMC) are excluded as unavailable or non-executing — itself a finding. The review also notes that **36 of 53** are not in a standard package index.

---

## 6. The five scoring axes

A benchmark that reported accuracy alone would mislead, because an accurate method that crashes, cannot be installed or needs heavy tuning will not be used.

| Axis | Question |
|---|---|
| **Accuracy** | Are the estimated proportions right? |
| **Scalability** | Does runtime stay acceptable as the number of bulk samples grows? |
| **Consistency** | Is the output robust to noise and to random initialisation? |
| **Stability** | How often does it crash or error out? |
| **Usability** | How hard is it to install and run? |

**Weighting:** accuracy is 50% of the overall score; scalability, consistency and (stability + usability) split the other 50% equally. The authors justify this explicitly: different users care about the non-accuracy axes to different degrees, but *everyone* cares about accuracy.

**Accuracy itself is a composite of four metrics**: mean absolute error (MAE); **sample-wise** Spearman correlation (within a sample, across cell types); **cell-type-wise** Spearman correlation (for one cell type, across samples); and the MAE between the two sample-pairwise Pearson correlation matrices. Because correlations live on $[-1,1]$ and errors on $[0,\infty)$, the four are not averaged directly — methods are **ranked** on each metric, the ranks rescaled to $[1,10]$, and the four scores averaged. That makes the accuracy score **ordinal**: it says who is better, not by how much.

The two correlation metrics answer genuinely different questions, and quoting both is a reliable mark-earner: sample-wise correlation asks whether the *composition of a sample* is right, which is dominated by the abundant cell types, while cell-type-wise correlation asks whether *variation of one cell type across samples* is tracked, which is what a differential-composition analysis actually needs. A method can be good at one and bad at the other.

---

## 7. Results

- **Reference-based > semi-reference-free > reference-free.** The extra information in a high-quality single-cell reference is worth more than any algorithmic sophistication without it.
- **Among reference-based methods, linear models dominate.** The top two, **DWLS** and **MuSiC**, both use **weighted constrained least squares** with a gene-weighting scheme that downweights outlier and noisy genes. The review's reading: the decisive factor is how a method handles noise and avoids overfitting, not how expressive its model is.
- **Best in each input class:** DWLS and MuSiC among methods taking a single-cell reference; **CIBERSORT** among methods taking a signature matrix; **DESeq2's `unmix`** among methods taking a full cell-type expression matrix; **Linseed** among reference-free; **MCP-Counter** among semi-reference-free.
- **Implementation details matter as much as the model.** CPM and CIBERSORT both use support vector regression, but CIBERSORT uses **ν-SVR** and restricts the signature to marker genes, and that is enough to separate them.
- **Scoring-based methods** (mean marker expression per cell type) do adequately on tissues with few cell types and degrade on the CELLxGENE tissues, which have more cell types with overlapping markers.
- **Ensembling is not automatically better:** SCDC uses MuSiC inside its ensemble and does not match MuSiC.
- **Most methods want raw counts:** 41 of 53 require integer counts, one (quanTIseq) wants FASTQ, the rest accept TPM or microarray data.

---

## 8. Evaluating the signature matrix, not just the proportions

The third L6 question points at a real gap: the benchmark scores $P$ and says almost nothing about $S$, even though semi-supervised and unsupervised methods return one. Two measures you can propose, with how you would use them:

1. **Agreement with an independent reference profile.** Correlate each estimated signature column with the mean profile of each annotated cell type in a held-out single-cell dataset (Spearman on the marker genes, or cosine similarity on the full profile), then read the resulting cell-types × components matrix: a good $S$ gives a matrix with one dominant entry per column, so you report both the best-match similarity *and* the margin to the second best. The margin is what detects a component that is a blend of two cell types, which the best-match score alone hides.
2. **Recovery of known marker genes.** For each estimated component, rank genes by their specificity to that component (for example the ratio of its value to the row's mean across components) and compute the enrichment of a curated marker set for the matched cell type — AUROC or a hypergeometric test. This asks whether the component is biologically interpretable rather than merely numerically close.

Two further possibilities worth a sentence: **reconstruction with a held-out signature**, i.e. fit $P$ with the estimated $S$ on new bulk samples and test whether the proportions still track the truth, which checks that $S$ generalises rather than fitting the training mixtures; and **stability across runs**, matching components across random initialisations, which directly probes the non-uniqueness of §3.

---

## 9. Limitations of the review itself

Worth having ready, since "name two shortcomings and propose a fix" is a standing question type.

- **The benchmark is pseudobulk**, i.e. validation strategy 1, whose bias the review itself describes. Using different donors for reference and mixture mitigates the circularity but not the absence of real platform effects, dissociation bias, ambient RNA or genuine biological mixing. *Fix:* include the cell-line mixtures and the flow-cytometry cohorts as secondary arms and report whether the ranking survives.
- **Proportions are generated, not observed.** How the pre-defined proportions were drawn determines how hard the problem is; a uniform-ish draw over many cell types is a different task from a realistic tissue with one dominant type and several rare ones. *Fix:* report accuracy stratified by true abundance, and separately for rare types.
- **The accuracy score is a rank average**, so it hides effect sizes and is sensitive to the set of methods included: adding or removing methods changes everyone's score. *Fix:* report the raw metrics alongside.
- **Ground truth is in cells, estimates are in mRNA.** The pseudobulk is built by selecting cells, so the true proportions are cell fractions, while the methods estimate mRNA fractions — a systematic mismatch that penalises types with unusual mRNA content, independently of the algorithm.
- **No parameter tuning.** Everything is run as configured, which is realistic practice but means the comparison is partly about default settings.
- **Scope:** bulk RNA only. Spatial deconvolution, methylation-based deconvolution and the question of cell *states* within types (see [CDState](papers/cdstate.md), [Statescope](papers/statescope.md)) are out of scope and the review says so.

---

## 10. Cheat sheet

| | |
|---|---|
| **What it is** | Review + benchmark of **53** deconvolution methods, 14 years of the field |
| **Model** | $B = S\cdot P$, columns of $P$ on the simplex, non-negative, **linear space only** |
| **Families** | 39 reference-based · 5 scoring / semi-reference-free · 11 matrix decomposition (9 NMF + 2 PCA) |
| **Benchmark data** | Tabula Sapiens (20 tissues, 15 donors, 135 cell types) + CELLxGENE (10 tissues, 48 donors, 148 cell types) = **283 cell types, 30 tissues, 63 individuals** |
| **Design** | one donor → reference, other donors → pseudobulk at known proportions |
| **Scores** | accuracy (50%) + scalability + consistency + stability + usability |
| **Accuracy metrics** | MAE, sample-wise Spearman, cell-type-wise Spearman, MAE between sample-pairwise correlations; rank-averaged to [1,10] |
| **Winners** | **DWLS, MuSiC** (single-cell reference) · **CIBERSORT** (signature matrix) · **DESeq2 unmix** (full CT expression) · **Linseed** (reference-free) · **MCP-Counter** (semi-reference-free) |
| **Why they win** | weighted constrained least squares, noise handling, marker restriction — not model complexity |
| **Validation strategies** | pseudobulk · cell-line mixtures · matched bulk+sc · flow cytometry · clinical enrichment |
| **Software** | DeconBenchmark R package, 50/53 methods containerised; 36/53 not in a standard package index |

---

## 11. Exam-style questions

**Q1. Motivation, assumption, families (4 pts).** (a) Give the practical motivation for cellular deconvolution. (1 pt) (b) State the mathematical assumption and write the model, defining every symbol and constraint. (1.5 pts) (c) Explain the difference between supervised and unsupervised deconvolution and state one limitation of each. (1.5 pts)

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The practical motivation is that bulk RNA-seq is cheap, deep and already available in enormous quantities, but it reports an average over all the cells in a sample, so a difference in bulk expression between two groups is ambiguous between a change in expression within cell types and a change in cellular composition with no change in per-cell expression; deconvolution recovers the composition, which both resolves that ambiguity and makes decades of existing bulk archives usable at cell-type resolution without new single-cell experiments. The mathematical assumption is linear additivity: the bulk profile of a sample is the proportion-weighted sum of the profiles of the cell types it contains, written $B = S\cdot P$, where $B$ is the bulk matrix of $G$ genes by $N$ samples, $S$ is the signature matrix of $G$ genes by $K$ cell types giving each cell type's expression profile, and $P$ is the proportion matrix of $K$ cell types by $N$ samples, with all entries non-negative and each column of $P$ summing to one. An immediate corollary is that the data must be in a linear space such as counts, CPM or TPM, because the logarithm of a sum is not the sum of logarithms, so log-transformed data break the additivity the model rests on. Supervised, or reference-based, methods are given $S$, or a single-cell reference from which $S$ is built, and estimate only $P$; unsupervised, or reference-free, methods estimate $S$ and $P$ jointly from $B$ alone. The limitation of the supervised family is that the result is bounded by the reference: a cell type missing from $S$ cannot be estimated and its signal is forced onto the cell types that are present, and a reference from a different platform or population carries its own biases into the proportions. The limitation of the unsupervised family is that the factorisation is not unique, so different runs can return different and equally well-fitting solutions, and the recovered components come out unlabelled, so an additional step is needed before anyone can say which cell type a component corresponds to.

**Grading keywords:** bulk averages over cells, composition versus expression ambiguity, reuse of existing bulk archives (1.0); $B=SP$ with all shapes, non-negativity, columns of $P$ sum to one (1.0); no log transform because log of a sum is not the sum of logs (0.5); supervised estimates $P$ given $S$, unsupervised estimates both (0.5); supervised limited by reference completeness and platform bias (0.5); unsupervised non-unique and unlabelled (0.5).

</details>

**Q2. The matched validation approach (3 pts).** One way to validate deconvolution uses matched single-cell and bulk data from the same sample but from two different pieces of tissue. Explain **two** potential biases in the matched single-cell data that affect this validation.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The first bias is that the single-cell data are not an unbiased census of the tissue. Generating them requires dissociating the tissue into a suspension, and cell types differ substantially in how well they survive that process: fragile or large cells such as neurons and adipocytes, and cells embedded in dense extracellular matrix, are systematically lost, while robust cells such as lymphocytes are over-recovered. Capture efficiency in the droplet or plate protocol and the subsequent quality-control filters, for example thresholds on detected genes or mitochondrial fraction, add further type-dependent losses. The proportions counted from the single-cell data are therefore already a distorted estimate of the true composition, so a deconvolution method that recovers the *true* proportions would be scored as wrong, and one that happens to reproduce the dissociation bias would be scored as right. The second bias is circularity, or data leakage: in this design the same single-cell dataset is commonly used both to construct the signature matrix given to reference-based methods and to define the ground-truth proportions. A method is then being evaluated against the very data it was given as input, which rewards faithfully reproducing that dataset's idiosyncrasies, including its dissociation bias and its annotation choices, rather than estimating the composition of the tissue; unsupervised methods, which never saw the reference, are disadvantaged by exactly the same arrangement. A third consideration, though it is a property of the design rather than of the single-cell data, is that the bulk and single-cell aliquots are different pieces of tissue, so genuine spatial heterogeneity contributes a difference in composition that no method could or should predict. A cleaner design would build the signature matrix from an independent donor or dataset, as the review's own benchmark does, and would quantify the dissociation bias separately, for example against single-nucleus data or in-situ counts.

**Grading keywords:** dissociation bias, cell types differ in survival and capture, plus QC filtering, so the "truth" is itself biased (1.25); circularity, the same data as reference and as ground truth, rewards reproducing that dataset rather than the tissue (1.25); consequence for the comparison, including the disadvantage to reference-free methods, or the different-piece-of-tissue point, or a proposed fix (0.5).

</details>

**Q3. Non-uniqueness (2.5 pts).** The authors note that NMF-based methods, which estimate $S$ and $P$ simultaneously from $B = S\cdot P$, may not return a unique solution. Explain why, and state two practical consequences.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The factorisation is under-determined because the product $SP$ does not pin down the factors individually. For any invertible $K \times K$ matrix $Q$ such that $SQ$ remains non-negative and $Q^{-1}P$ remains non-negative with columns still summing to one, we have $B = SP = (SQ)(Q^{-1}P)$, so the alternative pair reproduces the data exactly as well and nothing in the objective can distinguish them. The non-negativity and simplex constraints restrict the admissible transformations but do not reduce them to the identity, because the feasible set is a cone rather than a single point, and any rotation or shear that keeps both factors inside it is invisible from $B$. The review makes the same point by observing that the region defined by the constraints and objectives is not convex, so the optimisation has multiple local optima and the solution that is returned depends on the initialisation. The first practical consequence is that results are unstable: two runs with different random starts can return different signatures and different proportions, both fitting the data equally well, which is why a benchmark has to score consistency as a separate axis from accuracy. The second is that the components are not identifiable with real cell types and are returned without labels, so extra information is required to resolve the ambiguity and to name the output, whether that is marker genes, sparsity or sum-to-one constraints, geometric arguments about the corners of the data simplex, or an explicit matching step against a reference after the fact.

**Grading keywords:** $B=SP=(SQ)(Q^{-1}P)$ for admissible invertible $Q$ (1.0); constraints restrict but do not eliminate the ambiguity, non-convex feasible region, multiple local optima, initialisation-dependent (0.75); consequence 1: run-to-run instability, hence consistency scored separately (0.375); consequence 2: components unlabelled and not identifiable without external information (0.375).

</details>

**Q4. Evaluating signature matrices (3 pts).** The benchmark evaluates cell-type proportions, but semi-supervised and unsupervised methods also return a signature or source matrix. Propose **two** measures that could evaluate those matrices, and explain how you would use each.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The first measure is agreement with an independent reference profile. I would take a held-out single-cell dataset of the same tissue, compute the mean expression profile of each annotated cell type, and correlate every estimated signature column with every reference profile, using Spearman correlation on a common gene set or cosine similarity on the full profile. The output is a matrix of cell types by estimated components, and I would use it in two ways: by taking the best match per component, which gives a per-component accuracy and also a greedy assignment of labels to components, and by reporting the margin between the best and the second-best match. The margin is the important part, because a component that is a blend of two similar cell types has a high best-match score but a small margin, and the best-match score alone would hide exactly the failure mode that matters. The second measure is recovery of known marker genes. For each estimated component I would rank genes by their specificity to that component, for example the ratio of the gene's value in that column to its mean across columns, and then test whether a curated marker set for the matched cell type is enriched among the top of that ranking, reporting an AUROC or a hypergeometric p-value. This asks a different question from the first measure: not whether the numbers are close to a reference, but whether the component is biologically interpretable as a cell type at all, which is precisely what the unlabelled output of a reference-free method leaves open. Two further checks are worth adding. One is generalisation: fix the estimated signature matrix, use it to deconvolve a *new* set of bulk samples with known proportions, and see whether the proportions are still recovered, which distinguishes a signature that captures the cell types from one that has overfitted the mixtures it was estimated on. The other is stability: rerun the method from several random initialisations, match components across runs by correlation, and report the spread, which directly quantifies the non-uniqueness of the factorisation.

**Grading keywords:** measure 1 named with the computation, correlation or cosine against held-out reference profiles, matrix of components by cell types (1.0); use of the margin to the second-best match to detect blended components (0.5); measure 2 named with the computation, specificity ranking plus marker-set enrichment with AUROC or hypergeometric test (1.0); it tests interpretability rather than numerical closeness, or a sensible extra check such as generalisation to new bulk or stability across initialisations (0.5).

</details>

**Q5. Benchmark design (3 pts).** (a) Describe the data and the construction of the benchmark. (1.5 pts) (b) Which validation strategy does it belong to, and which bias of that strategy does the design mitigate, which does it not? (1.5 pts)

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The benchmark uses 30 tissues drawn from two atlases: Tabula Sapiens, restricted to tissues with at least two donors, giving 20 tissues, 15 donors and 135 cell types, and CELLxGENE, restricted to tissues with at least five donors and ten cell types, giving 10 tissues, 48 donors and 148 cell types, for a total of 283 cell types from 30 tissues and 63 individuals. For each tissue the single-cell data of one donor are used to build the reference, and the cells of the remaining donors are used to build bulk samples: proportions are drawn first, then cells are selected to match those proportions and summed, so the true composition of every synthetic bulk sample is known exactly. Methods that need extra inputs, such as the number of cell types, a signature matrix or marker genes, are supplied with them, and 50 of the 53 methods are containerised in an R package so that every method runs in a reproducible environment. This belongs to the first validation strategy, simulation of bulk from single-cell data, which is the one whose ground truth is exact and whose weakness is realism. The design mitigates the circularity that usually afflicts this strategy, because the reference comes from a different donor than the mixtures, so a reference-based method is not being scored against the very cells it was given; it also mitigates the small-sample problem of in-vitro mixtures, since many samples and many tissues can be generated cheaply. What it does not mitigate is that a pseudobulk sample is not a real bulk sample: there is no platform or library-preparation difference between reference and mixture, no ambient RNA, no amplification bias and no real noise structure, and above all the cells entering the mixture have already passed single-cell dissociation and quality control, so cell types that are systematically lost in dissociation are under-represented in both the mixture and the ground truth and the problem never arises. There is also a unit mismatch, in that the ground truth is a fraction of cells while the methods estimate a fraction of mRNA, which penalises cell types with unusual RNA content regardless of the algorithm.

**Grading keywords:** both sources with their inclusion criteria and the totals 283 cell types / 30 tissues / 63 individuals (0.75); construction: one donor for the reference, other donors for the mixtures, proportions drawn then cells summed, containerised implementations (0.75); strategy 1, simulated pseudobulk (0.5); mitigated: cross-donor design removes the reference-versus-truth circularity, scale is cheap (0.5); not mitigated: no platform effect or real noise, dissociation bias is baked into both sides, cell fraction versus mRNA fraction mismatch (0.5).

</details>

**Q6. Scoring and results (3 pts).** (a) Why does the review score scalability, consistency, stability and usability alongside accuracy, and how are they weighted? (1 pt) (b) Accuracy is itself a composite of four metrics. Name them and explain why two correlation metrics are needed rather than one. (1 pt) (c) What is the headline conclusion about which methods win, and what explanation do the authors give? (1 pt)

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The non-accuracy axes are scored because a method is only useful if it can actually be run: a method that is accurate but crashes on a third of the datasets, cannot be installed without manual dependency resolution, scales quadratically in the number of samples, or returns a different answer on every run, will not be adopted whatever its accuracy on a benchmark. The review quantifies this by defining scalability as behaviour as the number of bulk samples grows, consistency as robustness to noise and to random factors, stability as how often the method crashes, and usability as the difficulty of installation and use, and it weights accuracy at fifty per cent of the overall score with scalability, consistency and the sum of stability and usability sharing the remaining fifty per cent equally; the justification given is that users differ in how much they care about the other axes but all of them care about accuracy. Accuracy is a composite of mean absolute error, sample-wise Spearman correlation, cell-type-wise Spearman correlation, and the mean absolute error between the two sample-pairwise Pearson correlation matrices, and because correlations and errors live on different scales the methods are ranked on each metric, the ranks rescaled to a one-to-ten range and averaged. Two correlation metrics are needed because they ask different questions: the sample-wise correlation compares estimated against true proportions within a sample across cell types, so it measures whether the composition of a sample is right and is dominated by the abundant types, whereas the cell-type-wise correlation follows one cell type across samples, so it measures whether changes in that type's abundance are tracked, which is the quantity any downstream differential-composition or association analysis actually depends on. A method can score well on the first and poorly on the second, for example by predicting a near-constant plausible composition for every sample. The headline conclusion is that reference-based methods beat semi-reference-free and reference-free methods, and that within the reference-based family the best performers are linear models, with DWLS and MuSiC at the top, both of which use weighted constrained least squares with a gene-weighting scheme. The authors attribute this to noise handling and overfitting avoidance rather than model expressiveness, and they add that preprocessing and implementation matter as much: CIBERSORT and CPM both use support vector regression but differ in that CIBERSORT uses the nu variant and restricts the signature to marker genes, which is enough to separate their performance.

**Grading keywords:** usefulness requires runnability, the four axes defined (0.5); accuracy 50%, the other three components sharing 50% equally, with the stated justification (0.5); four accuracy metrics named, rank-rescaling to a common scale (0.5); sample-wise versus cell-type-wise ask composition-within-sample versus variation-across-samples, and a method can pass one and fail the other (0.5); reference-based wins, linear models win within it, DWLS and MuSiC top, W-CLS gene weighting (0.75); explanation is noise handling and overfitting, plus preprocessing and implementation, with the CIBERSORT versus CPM example (0.25).

</details>

**Q7. Critique (2.5 pts).** Name two shortcomings of this review and propose an improvement for each.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The first shortcoming is that the benchmark rests entirely on pseudobulk, which is the very validation strategy the review itself identifies as the least realistic. Drawing the reference and the mixtures from different donors removes the circularity, but a pseudobulk sample still has no platform difference between reference and mixture, no ambient RNA, no library-preparation or amplification bias, and no real noise structure, and both the mixture and its ground truth are built from cells that already survived dissociation and quality control, so the dissociation bias that the review names as a central problem is invisible by construction. The improvement is to add the other validation arms as secondary evidence — the in-vitro cell-line mixtures and the bulk-with-flow-cytometry cohorts, despite their own limitations — and to report whether the ranking of methods survives across arms, since a ranking that is stable across three biased evaluations is far more convincing than one derived from a single clean but artificial one. The second shortcoming is that the accuracy score is an average of ranks rather than of effect sizes, which hides how large the differences are and makes every method's score depend on which other methods were included, so that adding or removing a method shifts everyone's position; worse, a rank average cannot distinguish a field in which the top method is far ahead from one in which the top twenty are indistinguishable. The improvement is to report the raw metric values with confidence intervals across tissues alongside the ranks, and to test whether differences between adjacent methods are statistically meaningful, for example with a paired test across the 30 tissues. A third shortcoming worth noting is that accuracy is reported as an overall figure, while the difficulty of the problem depends strongly on cell-type abundance and on how similar the types are; results stratified by true abundance, and separately for rare types and for pairs of closely related types, would tell a user far more about whether a method suits their tissue than a single aggregate score does.

**Grading keywords:** shortcoming 1 pseudobulk only, with concrete missing factors including dissociation bias being invisible (0.75); fix 1 add the other validation arms and check rank stability (0.5); shortcoming 2 rank-averaged accuracy hides effect sizes and depends on the method set (0.75); fix 2 report raw metrics with variability and test adjacent differences, or stratify by abundance and by cell-type similarity (0.5).

</details>

---

## Sources

- Nguyen, H., Nguyen, H., Tran, D., Draghici, S. & Nguyen, T. *Nucleic Acids Research* 52(9), 4761–4783 (2024), including Figs. 2–5, Table 1 and the Supplementary Note.
- [DeconBenchmark](https://github.com/tinnlab/DeconBenchmark) for the containerised implementations.
- ML4G lecture 6 (deconvolution) for $B=S\cdot P$, NNLS, ICA/NMF, CIBERSORT and the after-lecture questions.

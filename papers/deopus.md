# DeOPUS: Deconvolution by Optimized Power-transformed Unmixing

**Paper:** DeOPUS, *Briefings in Bioinformatics* 27(5):bbag524 (2026), Wayne State University. Open-source R package.
**Lecture link:** Deconvolution. Compare [CIBERSORT](papers/cibersort.md) / [CIBERSORTx](papers/cibersortx.md), [BayesPrism](papers/bayesprism.md), [OmicsTweezer](papers/omicstweezer.md), [DOT](papers/dot.md), [StateScope](papers/statescope.md), [xCell-stack](papers/xcell-stack.md), [DECONVersation](papers/deconversation.md), and the deconvolution benchmark page.
**Keywords:** reference-based deconvolution, cell-type proportions, signature matrix, variance-stabilising power transform, hierarchical shrinkage transformation, quantile normalisation, L-BFGS-B, non-negativity, collinearity, pseudo-bulk simulation, CELLxGENE, donor pairing, Tabula Sapiens, DREAM Challenge

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Input 1** | A **bulk expression matrix** (genes × samples). Raw counts are ideal; **TPM or CPM also work** |
> | **Input 2** | A **reference signature matrix** (genes × cell types), usually from a single-cell or single-nucleus atlas |
> | **Training** | **None** — there is no training step; it fits each sample directly |
> | **Output** | Per sample, **non-negative cell-type proportions summing to one** |
> | **Core idea** | Match bulk and reconstructed mixture **in a transformed space** rather than in expression space |
> | **Optimiser** | **L-BFGS-B** with non-negativity constraints, **one sample at a time** |

> **TL;DR.** Deconvolution asks: given a bulk profile and a reference of cell-type profiles, what mixture of cell types produced it? The naive answer — least squares in expression space — fails because expression is **wildly heteroscedastic**: a handful of very highly expressed genes dominate the squared error, so the fit is determined by a few housekeeping and ribosomal genes that carry almost no information about composition. DeOPUS's answer is **not a new model of mixing but a new space to measure error in**: a four-step transform that stabilises variance and equalises distributions, after which plain constrained least squares works well.

> **🧭 HOW TO USE THIS.** The page for **why the error metric matters more than the model**. Be ready to (i) write the mixing equation and say why least squares on it is badly behaved, (ii) name all four steps of the transform and what each fixes, (iii) explain collinearity and why it produces negative estimates, and (iv) read a benchmark whose simulations were designed by the method's own authors.

---

## 0. The problem, in plain terms

🧮 **The mixing model, which every reference-based method shares.** A bulk sample is a mixture of cells, so its expression is approximately the proportion-weighted sum of cell-type profiles:

$$b_g \;\approx\; \sum_{k} p_k \, S_{gk}, \qquad p_k \ge 0, \;\; \sum_k p_k = 1$$

where $b_g$ is bulk expression of gene $g$, $S_{gk}$ the reference profile of gene $g$ in cell type $k$, and $p_k$ the unknown proportion. **This is a constrained linear system**, and the obvious estimator is non-negative least squares.

🧮 **Why that obvious estimator behaves badly, and this is the key insight.** Gene expression spans **five or six orders of magnitude**. A squared-error loss weights each gene by the square of its magnitude, so:

| Consequence | Detail |
|---|---|
| **A few genes dominate** | Ribosomal, mitochondrial and housekeeping genes are the most highly expressed and are expressed by *every* cell type, so they carry **almost no information about composition** — yet they determine the fit |
| **Informative genes are ignored** | Marker genes are usually expressed at moderate levels, so their contribution to the loss is negligible |
| **Variance scales with the mean** | Count data is heteroscedastic, so high-expression genes are also the **noisiest in absolute terms**: the loss is dominated by the genes with the largest errors *and* the least signal |
| **Platform differences bite hardest at the top** | The discrepancy between a single-cell reference and bulk is largest for the most abundant genes |

⚖️ **So the standard fixes — selecting marker genes, log-transforming, weighting — are all attempts to repair the same defect**, and they are what distinguishes the classical methods: CIBERSORT uses support-vector regression with feature selection, others use weighted least squares. **DeOPUS instead rebuilds the space in which error is measured**, which is a more systematic version of the same idea.

---

## 1. The method in full

🧮 **The hierarchical shrinkage transformation (HST), four steps, applied to *both* the bulk profile and the reconstructed mixture.** This symmetry matters: the transform is applied to both sides of the comparison, so it changes the metric rather than the data.

| Step | What it does | What it fixes |
|---|---|---|
| **1. Depth normalisation** | Puts samples on a common scale | Library-size differences between bulk samples and the reference |
| **2. Power transform** | A **variance-stabilising** power, whose exponent is modulated by a **global shrinkage factor** | The mean–variance relationship: after a well-chosen power, high- and low-expression genes contribute comparably |
| **3. Rank-based quantile normalisation** | Forces the two profiles to share a distribution | Residual platform and protocol differences between single-cell reference and bulk |
| **4. Blending / smoothing / log2 scaling** | Combines and compresses | Remaining outliers and extreme values |

🧮 **Then the fit, which is deliberately simple:**

$$\hat p \;=\; \arg\min_{p \ge 0} \; \big\lVert \mathrm{HST}(b) - \mathrm{HST}(Sp) \big\rVert_2^2$$

solved by **L-BFGS-B** (a quasi-Newton method supporting box constraints, here non-negativity), **one sample at a time**, with the estimates **normalised to sum to one** afterwards.

⚖️ **Three things to notice about this design, each worth understanding.**

1. **The model of mixing is unchanged.** The linear mixture equation is the same as CIBERSORT's. **The entire contribution is the metric**, which is a useful demonstration that in an ill-conditioned inverse problem the loss geometry can matter more than the forward model.
2. **No training means no training-distribution bias.** Unlike Scaden or TAPE, which train a network on simulated bulk mixtures and can inherit the simulator's assumptions, DeOPUS solves an optimisation per sample. The trade is that it cannot learn anything that is not in the transform.
3. **The sum-to-one constraint is imposed *after* fitting, not during.** This is a real modelling choice: it means the optimiser is solving an unnormalised non-negative problem, and renormalisation afterwards can mask systematic under- or over-estimation of total signal.

---

## 2. Evaluation

**Simulated:** **1,046 pseudo-bulk datasets** from **122 tissues** across **12 organ systems**, built from **CELLxGENE** single-cell data, with **donor pairing** so that reference and test come from different donors.

🧮 **Donor pairing is the single most important design detail here.** If the reference and the test mixture come from the **same** donor, the reference contains that individual's expression idiosyncrasies and the task becomes far easier than reality, since in practice a reference atlas never contains the patient. Separating donors makes the simulation honest, and a reader should check for this in any deconvolution benchmark, because it is the deconvolution analogue of the train/test leakage problems elsewhere in the course.

**Real:** **18 bulk datasets** with experimentally determined proportions — FACS, in vitro mixtures, the DREAM Challenge, GEO — plus a **Tabula Sapiens**-based reference.

**Baselines:** MuSiC, FARDEEP, AutoGeneS, AdRoit, CIBERSORT, Scaden, TAPE, DECODE — a good spread across classical regression, feature-selection and deep-learning approaches.

| Setting | DeOPUS | Comparator |
|---|---|---|
| **Simulated**, mean Pearson / Spearman | **0.82 / 0.77** | 0.75 / 0.68 (second best; MuSiC on medians) |
| Simulated mean MSE | **0.007** | — |
| Tissue-level wins (Pearson) | **first in 66 tissues**, top in **10 of 12** organ systems | — |
| **Complexity scaling** | stays near **0.8** Spearman as cell-type count rises | several baselines **decline** |
| **Real data**, mean Pearson / Spearman | **0.54 / 0.51** | 0.42 / 0.39 (AutoGeneS) |
| Real data top-1 accuracy | **62%** | 55% (TAPE) |

⚖️ **The gap between simulated (0.82) and real (0.54) is the most informative pair of numbers on the page**, and it is not a criticism of this method specifically — it is a property of the field. **Simulations are built by summing single cells, so they satisfy the linear mixing model exactly, by construction.** Real bulk does not: it has different RNA capture, different 3′ bias, cell-size differences that make proportions-by-cell differ from proportions-by-RNA, dissociation bias in the reference, and cell types absent from the reference entirely. **Every deconvolution method looks far better in simulation than in reality, and any paper reporting only simulations should be read with that in mind.**

🧮 **The complexity result deserves attention.** Holding near 0.8 Spearman as the number of cell types grows, while baselines decline, is the practically important property: real tissues have many cell types, and methods that work on five-type mixtures often fail on twenty. This bears directly on the **collinearity** issue below, because more cell types means more similar profiles competing to explain the same signal.

---

## 3. Limitations

- **Negative estimates in 2.3% of simulated datasets**, occurring mainly when **reference cell types are highly collinear** — see Q4.
- **Not top everywhere**: MuSiC wins in the endocrine system, TAPE in the muscular system, so the advantage is not uniform.
- **Seven hyperparameters**, with robustness reported in a sensitivity analysis — but seven is a lot, and sensitivity analyses are run by authors who know where the method works.
- **The real-data benchmark is small**: 18 datasets, with per-dataset correlations ranging from **0.28 to 0.94**, which is a very wide spread and means the mean conceals both successes and near-failures.
- **The simulated benchmark was designed by the authors**, which can favour their approach — not through bad faith but because design choices accumulate in a familiar direction.
- **Reference dependence is untouched.** Like every reference-based method, DeOPUS inherits whatever the reference gets wrong, and a cell type absent from the reference cannot be estimated at all; its signal is redistributed among the types that are present.

---

## Understanding questions

**Q1.** Write the mixing model and explain why plain least squares behaves badly.

<details>
<summary>Show answer & key points</summary>

**Answer.** The bulk expression of a gene is modelled as the proportion-weighted sum over cell types of that gene's expression in each type, with the proportions non-negative and summing to one, which is a constrained linear system whose obvious estimator is non-negative least squares. It behaves badly because gene expression spans five or six orders of magnitude and a squared-error loss weights each gene by the square of its magnitude. The consequence is that a small number of very highly expressed genes, typically ribosomal, mitochondrial and housekeeping genes, dominate the objective, and those are precisely the genes expressed by every cell type, so they carry almost no information about composition while determining the fit. Marker genes, which carry nearly all the compositional information, are typically expressed at moderate levels and therefore contribute negligibly to the loss. The problem compounds because count data is heteroscedastic, with variance scaling with the mean, so the high-expression genes that dominate the loss are also the noisiest in absolute terms, meaning the objective is driven by the genes with the largest errors and the least signal simultaneously. Platform differences between a single-cell reference and bulk measurement are also largest for the most abundant genes, so the dominating terms are additionally the most systematically biased. The classical responses, selecting marker genes, log-transforming, and weighting the least-squares problem, are all attempts to repair this one defect, and they are much of what distinguishes existing methods from one another, with support-vector regression and feature selection being one such response.

**Key points:** writes the proportion-weighted sum with non-negativity and sum-to-one; squared error weights genes by squared magnitude over five or six orders of magnitude; ribosomal and housekeeping genes dominate while carrying no compositional information; markers are moderately expressed and contribute negligibly; heteroscedasticity means dominating genes are noisiest; platform discrepancy is largest for abundant genes; classical fixes are all repairs of this defect.

</details>

**Q2.** Name the four steps of the transform and what each fixes.

<details>
<summary>Show answer & key points</summary>

**Answer.** The hierarchical shrinkage transformation is applied to both the bulk profile and the reconstructed mixture, which is important because applying it symmetrically to both sides changes the metric in which error is measured rather than changing the data being fitted. The first step is depth normalisation, which puts samples on a common scale and removes differences in library size between bulk samples and between bulk and the reference. The second is a variance-stabilising power transform whose exponent is modulated by a global shrinkage factor; this addresses the mean-variance relationship directly, so that after transformation highly expressed and moderately expressed genes contribute comparably to the loss rather than the former dominating. The third is rank-based quantile normalisation, which forces the two profiles being compared to share a distribution and thereby removes residual platform and protocol differences between a single-cell-derived reference and a bulk measurement, which are otherwise a systematic source of mismatch that no choice of proportions can absorb. The fourth is a blending, smoothing and log-two scaling step that compresses remaining extremes and limits the influence of outlier genes. The fit itself is then deliberately plain: minimise the squared Euclidean distance between the transformed bulk and the transformed reconstruction, subject to non-negativity, using a quasi-Newton method with box constraints, solving one sample at a time and normalising the resulting estimates to sum to one afterwards.

**Key points:** applied symmetrically to both sides, so it changes the metric not the data; depth normalisation for library size; variance-stabilising power with a global shrinkage factor for the mean-variance relationship, equalising gene contributions; rank-based quantile normalisation for platform and protocol differences that proportions cannot absorb; blending, smoothing and log2 scaling for outliers; then plain constrained least squares by L-BFGS-B per sample with post-hoc normalisation.

</details>

**Q3.** The mixing model is unchanged. What does that demonstrate?

<details>
<summary>Show answer & key points</summary>

**Answer.** That in an ill-conditioned inverse problem the geometry of the loss can matter more than the forward model. DeOPUS makes exactly the same assumption about how bulk arises as the classical methods, namely that it is a proportion-weighted linear mixture of cell-type profiles, and it uses an estimator no more sophisticated than constrained least squares. Everything that distinguishes it lives in the space in which the discrepancy between observed and reconstructed profiles is measured. That it outperforms methods with more elaborate forward models, including deep networks trained on simulated mixtures, indicates that the binding constraint in this problem was never the expressiveness of the mixing model but the fact that the default metric weights genes in inverse proportion to their informativeness. The general lesson transfers well beyond deconvolution: whenever a problem is an inverse problem with heteroscedastic observations, how error is weighted determines which observations drive the solution, and fixing that can outperform adding capacity. There is also a practical corollary specific to this method, which is that having no training step means no training-distribution bias, unlike approaches that learn from simulated bulk mixtures and can inherit the simulator's assumptions about how cells combine; the compensating cost is that the method cannot learn anything the transform does not express, so it has no route to capturing non-linear mixing effects such as RNA-content differences between cell types unless those are handled elsewhere.

**Key points:** same linear mixture assumption and a plain estimator, so the contribution is entirely the metric; outperforming more elaborate models shows the constraint was loss geometry, not model expressiveness; the default metric weights genes inversely to their informativeness; the general lesson for heteroscedastic inverse problems; no training means no training-distribution bias unlike simulation-trained networks, at the cost of being unable to learn beyond the transform.

</details>

**Q4.** Why does collinearity produce negative estimates?

<details>
<summary>Show answer & key points</summary>

**Answer.** Collinearity here means that two or more reference cell-type profiles are nearly proportional to one another, which happens when the types are biologically similar, for example two closely related T cell subsets or a progenitor and the cell it gives rise to. When profiles are nearly collinear, many different combinations of their proportions reconstruct the bulk almost equally well, so the problem is ill-conditioned: the objective has a long, nearly flat valley rather than a well-defined minimum, and small amounts of noise in the bulk or in the reference move the solution a long way along that valley. In an unconstrained least-squares solution this manifests as large positive and compensating large negative coefficients, since adding a lot of one profile and subtracting a lot of a nearly identical one leaves the reconstruction almost unchanged. Non-negativity constraints are supposed to prevent negative values appearing, which is why they are imposed, so negative estimates in a small fraction of simulated datasets indicate that the constraint is not being enforced exactly in every case, most plausibly through numerical tolerance in the optimiser near the boundary or through the post-hoc renormalisation step interacting with near-zero estimates. The practical consequences are that proportions for highly similar types should be interpreted as a group total rather than individually, since the split between them is poorly determined whatever the optimiser returns; that condition diagnostics on the reference matrix should be reported routinely; and that merging near-collinear types in the reference is a legitimate and often preferable response, trading resolution for stability.

**Key points:** collinearity means nearly proportional reference profiles from biologically similar types; many proportion combinations reconstruct the bulk equally well, giving a flat valley and noise-sensitive solutions; unconstrained fits show compensating large positive and negative coefficients; non-negativity should prevent negatives, so their appearance indicates boundary tolerance or renormalisation interaction; interpret similar types as a group total, report condition diagnostics, and consider merging types.

</details>

**Q5.** Why is donor pairing in the simulation important?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because without it the simulation is substantially easier than the real task and the reported performance is inflated. Pseudo-bulk is built by summing single cells, and if those cells come from the same donor whose cells also built the reference, then the reference contains that individual's particular expression idiosyncrasies, including their genotype-driven expression differences, their disease state and their sample handling, so the reconstruction problem is posed with a reference that matches the target far more closely than any real reference ever matches a real patient. In practice the reference is an atlas built from other people, and donor-to-donor variation in cell-type profiles is substantial, so a method that implicitly relies on reference-target correspondence will degrade on real data in a way the simulation cannot reveal. Pairing the simulation so that reference and test come from different donors makes the evaluation honest about this, and it is the deconvolution analogue of the leakage concerns elsewhere in the course, where held-out cells from the same perturbation or the same submitting site leave the shortcut available. A reader should check for this detail in any deconvolution benchmark, because it is easy to omit and its omission inflates every number. The same logic extends further: ideally the evaluation would also hold out tissue and platform, since a reference built with the same protocol as the target shares technical characteristics that a cross-protocol application would not, and reporting performance as a function of reference-target mismatch would be more informative than a single number.

**Key points:** same-donor reference contains the target's idiosyncrasies, genotype, disease state and handling, making the task unrealistically easy; real references are atlases from other people with substantial donor-to-donor variation; reliance on correspondence degrades invisibly without pairing; it is the deconvolution analogue of leakage from same-perturbation or same-site splits; readers should check for it since omission inflates everything; extends to holding out tissue and platform and reporting against mismatch.

</details>

**Q6.** Simulated 0.82 versus real 0.54. Explain the gap.

<details>
<summary>Show answer & key points</summary>

**Answer.** The gap is a property of the field rather than a criticism of this method, and its cause is that simulations satisfy the model being fitted exactly while real data does not. Pseudo-bulk is constructed by summing single-cell profiles, so by construction it is a proportion-weighted linear mixture of cell-type profiles, which is precisely the assumption every reference-based method makes; the simulation therefore tests the estimator under conditions where the forward model is exactly true. Real bulk violates it in several ways at once. RNA capture differs between bulk and single-cell protocols, and three-prime bias differs, so the same cell contributes a different profile in the two settings. Cell size and RNA content differ substantially between cell types, so the proportion of RNA contributed by a type is not the proportion of cells of that type, and most methods estimate the former while users want the latter. Dissociation bias means the reference under-represents cell types that survive dissociation poorly, such as neurons and adipocytes. And cell types absent from the reference entirely cannot be estimated, so their signal is redistributed among the types present, biasing everything. The practical consequences are that simulation-only evaluations should be heavily discounted, that absolute correlations on real data in the range of a half are the realistic expectation for current methods, and that comparative conclusions between methods are safer than absolute ones, since all methods face the same violations. The wide per-dataset range on real data, from about zero point two eight to zero point nine four, reinforces this: the mean conceals both near-failures and successes, and understanding which datasets fall where would be more useful than the average.

**Key points:** simulations satisfy the linear mixing assumption by construction, so they test the estimator under ideal conditions; real violations include capture and 3′ bias differences, cell-size and RNA-content differences making RNA proportions differ from cell proportions, dissociation bias against fragile types, and missing cell types whose signal is redistributed; discount simulation-only evaluations and expect real correlations near one half; comparative conclusions are safer than absolute; the wide per-dataset range means the mean conceals both tails.

</details>

**Q7.** Seven hyperparameters with an author-run sensitivity analysis. How much reassurance is that?

<details>
<summary>Show answer & key points</summary>

**Answer.** Some, but less than it appears, and the reason is structural rather than a suspicion of bad faith. A sensitivity analysis explores the neighbourhood of the chosen configuration, and the chosen configuration was arrived at by the authors through a process of development on the datasets they had, so the analysis demonstrates local robustness around a point that was itself selected using that data. That is genuinely informative about whether small perturbations break the method, which is worth knowing, but it does not establish that the configuration transfers to data unlike the development data, which is the question a user actually has. Seven parameters is also enough for substantial implicit tuning: with that many degrees of freedom, a configuration that performs well across the authors' benchmark can be found even if no single parameter was deliberately tuned to it, which is the same phenomenon that makes author-designed benchmarks favour their own methods without anyone intending it. The reassurance that would be stronger is performance with parameters fixed before seeing a held-out dataset family, ideally one contributed by another group, or a comparison in which every baseline receives the same parameter-search budget, since an unequal search budget is the commonest way a baseline is made to lose. For a practical user the pertinent question is narrower: whether default parameters work on their tissue without tuning, since most users will not tune, so performance at defaults across a diverse set of tissues matters more than the width of the robust region around the optimum. Reporting a per-tissue table at defaults would answer this directly.

**Key points:** sensitivity explores the neighbourhood of a configuration selected using the same data, so it shows local robustness, not transfer; seven parameters allow substantial implicit tuning without deliberate intent, the same mechanism that makes author-designed benchmarks favour their methods; stronger evidence is pre-registered parameters on externally contributed data, or equal search budgets for all baselines; the practical question is default performance per tissue, since users do not tune.

</details>

**Q8.** Compare DeOPUS with DECONVersation and with reference-free approaches.

<details>
<summary>Show answer & key points</summary>

**Answer.** All three are attacking the same ill-posed inverse problem but intervene at different points. DeOPUS keeps the classical linear mixture model, the classical reference and a plain constrained least-squares estimator, and changes only the space in which discrepancy is measured, using a four-step variance-stabilising and distribution-matching transform; its strengths are that it needs no training and therefore inherits no training-distribution bias, and that it holds up as the number of cell types grows, while its weaknesses are reference dependence and collinearity sensitivity. DECONVersation keeps least squares but changes the representation, replacing explicit marker-gene selection with embeddings from single-cell foundation models and solving non-negative least squares in embedding space, on the reasoning that learned embeddings reduce batch effects and remove the brittle marker-selection step; its risk is that the embedding was trained for other purposes and may discard the fine compositional distinctions deconvolution needs, and it inherits whatever biases the foundation model carries. Reference-free approaches change the problem itself, estimating cell-type profiles and proportions jointly without a supplied reference, which removes the dependence on a reference's completeness and platform match but makes identifiability much harder, since factorising a matrix into components and loadings has rotational freedom that must be broken by additional assumptions, and the resulting components require post-hoc annotation to be interpretable at all. The practical ordering is that reference-based methods are preferred wherever a good matched reference exists, because identifiability is far better, and reference-free methods earn their place when the tissue contains types no atlas covers.

**Key points:** DeOPUS changes the metric only, keeping model, reference and estimator, with no training bias and good complexity scaling but reference dependence and collinearity sensitivity; DECONVersation changes the representation to foundation-model embeddings, removing marker selection and reducing batch effects, risking loss of fine distinctions and inherited bias; reference-free changes the problem, removing reference dependence at the cost of identifiability and rotational freedom requiring extra assumptions and post-hoc annotation; the practical ordering by whether a matched reference exists.

</details>

**Q9.** Design the benchmark that would settle which deconvolution method to use.

<details>
<summary>Show answer & key points</summary>

**Answer.** It would be run by a third party, on data the method authors did not choose, with every method given equal tuning budget and run at defaults as well as tuned, and it would report structure rather than a single ranking. The evaluation must be dominated by real data with experimentally determined proportions, from flow cytometry, imaging or designed in vitro mixtures, because simulations satisfy the linear mixing assumption by construction and therefore cannot discriminate between methods on the violations that matter; simulations should be included only to isolate specific failure modes deliberately, by adding cell-size differences, removing a cell type from the reference, or introducing platform mismatch one at a time. Results should be stratified by the conditions that are known to matter: the number of cell types, since methods differ in how they degrade with complexity; the degree of collinearity in the reference, measured and reported as a condition number; whether every type present is in the reference, since missing types redistribute signal; and the degree of platform and protocol mismatch between reference and target. Reference and target must come from different donors, and ideally different studies, since same-donor pairing inflates every number. Each method should be reported with the proportion of estimates that are degenerate, such as negatives or boundary solutions, alongside its correlations, and with its runtime. Finally the benchmark should report what a trivial baseline achieves, for example assigning the reference's average composition to every sample, since in tissues with low compositional variation that baseline can be surprisingly competitive, which would recalibrate how impressive a given correlation is. A unified framework providing shared data, simulators and method wrappers is the right vehicle for this, and such frameworks now exist.

**Key points:** third-party, author-independent data, equal tuning budgets, defaults and tuned reported; real ground-truth data dominant with simulations only to isolate specific violations one at a time; stratify by cell-type count, reference condition number, missing types and platform mismatch; different donors and ideally different studies; report degenerate-estimate rates and runtime alongside correlations; include a trivial average-composition baseline to calibrate; a unified framework as the vehicle.

</details>

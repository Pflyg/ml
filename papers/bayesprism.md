# BayesPrism: Bayesian Deconvolution with a Single-Cell Reference

**Paper:** Chu, T., Wang, Z., Pe'er, D. & Danko, C. G. "Cell type and gene expression deconvolution with BayesPrism enables Bayesian integrative analysis across bulk and single-cell RNA sequencing in oncology." *Nature Cancer* 3, 505–517 (2022). [doi:10.1038/s43018-022-00356-3](https://doi.org/10.1038/s43018-022-00356-3)
**Lecture link:** L6 (deconvolution; reference-based with scRNA-seq). Compare [CIBERSORT](papers/cibersort.md) (fixed signature, nu-SVR), [CIBERSORTx](papers/cibersortx.md) (purification by regression) and the [deconvolution benchmark](papers/deconvolution-benchmark.md).
**Keywords:** Bayesian deconvolution, scRNA-seq reference, Dirichlet prior, multinomial likelihood, Gibbs sampling, posterior, cell-type-specific expression, malignant cells, patient-specific tumour profiles, embedding learning, batch effects, reference as prior, TCGA, glioblastoma, head and neck cancer, uncertainty quantification

**See also:** [cell2location](papers/cell2location.md) — the spatial analogue, with the same Bayesian logic plus absolute abundance.


> **🧭 EXAM USE.** BayesPrism is the **Bayesian** answer to deconvolution. The exam hook is *why the reference is a prior rather than a fixed matrix* — i.e. that malignant cells are patient-specific, so a fixed signature cannot be right for any patient. Also know that it returns **expression as well as proportions**, with posterior uncertainty.

---

## 1. The problem with a fixed signature matrix

Classical deconvolution solves $b = Sf$ with $S$ fixed. That presumes a cell type's expression profile is the same in the reference and in every bulk sample. For immune and stromal cells this is approximately true. **For malignant cells it is flatly false**: tumour cells carry patient-specific mutations, copy-number changes and expression programmes, so there is no universal "tumour cell" column. Forcing one in has two consequences:

1. The residual that the wrong malignant column cannot explain is redistributed over the other columns, so **every** proportion is biased, not just the malignant one.
2. Because malignant cells are usually the majority of the RNA in a biopsy, the error is large.

On top of this, a scRNA-seq reference and a bulk RNA-seq sample are measured on different platforms, so even non-malignant profiles carry a systematic platform offset.

**BayesPrism's response:** treat the reference as a **prior** on each sample's cell-type profiles, and infer those profiles jointly with the proportions.

## 2. The generative model

Read-level story: every read in bulk sample $n$ is first assigned to a cell type $t$ with probability equal to that type's proportion, then assigned to a gene according to that cell type's profile *in that sample*.

$$
\theta_n \sim \mathrm{Dirichlet}(\alpha), \qquad
X_{n\cdot} \mid \theta_n, \psi_n \;\sim\; \mathrm{Multinomial}\!\left(N_n,\; \sum_t \theta_{nt}\,\psi_{nt\cdot}\right)
$$

| Symbol | Meaning |
|---|---|
| $X_{ng}$ | Observed read count of gene $g$ in bulk sample $n$ |
| $N_n$ | Library size of sample $n$ |
| $\theta_{nt}$ | Proportion of cell type $t$ in sample $n$ — a simplex vector, the main quantity of interest |
| $\alpha$ | Dirichlet concentration: the prior on composition |
| $\psi_{nt\cdot}$ | Sample-specific expression profile of cell type $t$ (a distribution over genes), centred on the reference $\phi_t$ |
| $\phi_t$ | Reference profile for type $t$, from scRNA-seq — the **prior mean**, not a constraint |
| $Z_{ntg}$ | Latent: reads of gene $g$ in sample $n$ attributable to type $t$ — the purified expression |

⚖️ **Why multinomial and why Dirichlet?** The multinomial is the correct likelihood for allocating a fixed number of reads among genes, so it encodes sequencing depth honestly rather than treating counts as continuous; the Dirichlet is its conjugate prior, which makes the Gibbs updates for proportions closed-form and keeps $\theta$ on the simplex automatically — no post-hoc normalisation or non-negativity constraint is needed, unlike in constrained regression.

## 3. Inference

**Gibbs sampling** over read-to-cell-type allocations:

1. Given current $\theta$ and $\psi$, sample each gene's reads into cell types (a categorical draw per gene with probability $\propto \theta_{nt}\psi_{ntg}$).
2. Given the allocations $Z$, update $\theta_n$ from its Dirichlet posterior (conjugacy: add the allocated counts to $\alpha$).
3. Update the cell-type profiles from the allocated counts, shrunk toward the reference.

Non-malignant profiles are **shared** across samples (pooling strength, since those cell types are comparable between patients); malignant profiles are **sample-specific** (no pooling, since they are not). The output is a **posterior**, so credible intervals come for free — a method difference worth stating, because regression-based deconvolution gives a point estimate with no uncertainty.

🧮 **Worked intuition for shrinkage.** If a gene has 10,000 reads in a sample and the model allocates most of them to malignant cells, the data dominate and $\psi$ moves far from $\phi$; if a gene has 5 reads, the posterior stays near the reference. Shrinkage is therefore automatically strong for weakly expressed genes and rare cell types, which is exactly where you cannot afford to trust the data — this is the benefit of a prior over a free per-sample fit.

## 4. Inputs → outputs

| | |
|---|---|
| **Inputs** | Bulk RNA-seq count matrix; scRNA-seq reference with cell-type labels (and, for tumours, malignant-cell labels, ideally per patient) |
| **Outputs** | Posterior cell-type proportions per sample **with uncertainty**; per-sample, per-cell-type expression ($Z$) — in particular the malignant expression programme of each patient |
| **Scale** | Counts, in linear space (the multinomial is on counts; no log transform) |

## 5. Evaluation

- **Pseudobulk with held-out patients** — crucially, the reference comes from *different* patients than the bulk, which is the realistic setting and avoids the circularity of pseudobulk built from the same cells (see the [deconvolution benchmark](papers/deconvolution-benchmark.md)).
- Comparison with CIBERSORTx, MuSiC and others on proportion accuracy.
- Application to **TCGA** glioblastoma and head-and-neck cancer: recovery of malignant expression programmes per patient, and their association with microenvironment composition.
- Validation of inferred cell-type expression against matched single-cell data.

## 6. Limitations

- **A missing cell type still biases everything** — the prior does not solve the completeness problem; the simplex constraint forces the signal somewhere.
- Needs a scRNA-seq reference covering all relevant populations, which may not exist for the tissue.
- **Computationally heavy** relative to regression: MCMC over many samples and genes.
- Estimates **RNA fractions**, not cell fractions, unless mRNA content differences are corrected separately — the same caveat as every expression-based deconvolution method.
- Malignant-cell profiles are identifiable only when malignant cells are abundant; in a sample with little tumour content the posterior simply returns the prior.
- Cell-type labels in the reference define the question; merging or splitting labels changes the answer, and the method cannot tell you that the labelling was wrong.
- The inferred cell-type expression is an attribution of reads, not a measurement — it should be validated rather than assumed.

## 7. Exam-style questions

**Q1.** Write BayesPrism's generative model and define its symbols.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** BayesPrism models each bulk sample as a collection of reads, where every read is first assigned to a cell type with probability equal to that type's proportion in the sample and then assigned to a gene according to that cell type's expression profile in that sample. Formally the proportion vector for sample n is drawn from a Dirichlet distribution with concentration parameter alpha, and the observed gene counts for that sample are multinomial with the sample's library size as the number of trials and with cell-type-mixture probabilities given by the sum over cell types of the proportion times the sample-specific profile. Here theta-n-t is the proportion of cell type t in sample n, constrained to the simplex by the Dirichlet; psi-n-t is the expression profile of cell type t in sample n, a distribution over genes centred on the single-cell reference profile phi-t, which therefore acts as a prior mean rather than as a fixed constraint; and the latent variable Z-n-t-g counts the reads of gene g in sample n attributed to cell type t, which constitutes the inferred cell-type-specific expression.

**Grading keywords:** read-level generative story, type then gene (0.5); Dirichlet on theta, multinomial on counts with library size (0.5); psi sample-specific and centred on the reference prior phi (0.5); Z as the purified per-type expression (0.25).

</details>

**Q2.** Why is the reference treated as a prior rather than as a fixed signature matrix?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A fixed signature matrix asserts that each cell type's expression is identical in the reference and in every bulk sample, which is approximately true for immune and stromal populations but false for malignant cells, since tumour cells carry patient-specific mutations, copy-number alterations and expression programmes, so there is no universal malignant column that fits any patient. Forcing one in is costly in two ways: the expression the wrong column cannot explain is redistributed across the remaining columns, so every proportion in the output is biased rather than just the malignant one, and because malignant cells usually contribute most of the RNA in a biopsy the resulting error is large. There is a second, more general reason: a single-cell reference and a bulk sample are measured on different platforms, so even non-malignant profiles carry a systematic offset. Treating the reference as a prior mean and inferring each sample's own profiles absorbs both the patient-specific biology and the platform offset, and as a by-product yields the per-patient malignant expression programme.

**Grading keywords:** malignant expression is patient-specific, no universal column (0.75); the unexplained residual biases all proportions, and malignant cells dominate the RNA (0.75); platform mismatch affects even non-malignant profiles (0.25); the prior absorbs both and yields per-patient programmes (0.5).

</details>

**Q3.** Why multinomial and Dirichlet specifically?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The multinomial is the correct likelihood for the data-generating process, since sequencing allocates a fixed total number of reads among genes, so it represents library size explicitly and treats a gene with ten reads as far less informative than one with ten thousand, rather than treating counts as continuous quantities of equal reliability as a Gaussian or least-squares formulation would. The Dirichlet is the conjugate prior for the multinomial's category probabilities, which has two practical consequences: the posterior update for the proportions given the read allocations is available in closed form, which makes Gibbs sampling straightforward and fast per iteration, and the proportions are automatically confined to the probability simplex, so non-negativity and the sum-to-one constraint are properties of the model rather than constraints imposed on an optimiser afterwards, as they must be in constrained-regression approaches.

**Grading keywords:** multinomial matches read allocation and encodes library size, weighting genes by depth (0.75); Dirichlet conjugacy gives closed-form Gibbs updates (0.5); the simplex constraint is built in rather than imposed (0.5).

</details>

**Q4.** Explain why non-malignant profiles are shared and malignant profiles are not.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The choice reflects what can legitimately be pooled. Immune and stromal cell types are broadly comparable between patients, since a CD8 T cell is recognisably the same kind of cell in different individuals, so estimating one profile per type across all samples pools statistical strength and gives a much better-determined estimate than fitting a separate profile per sample would, especially for cell types present at low abundance. Malignant cells are not comparable in this way, because each tumour carries its own mutations, copy-number changes and expression programme, so pooling them would average away exactly the patient-specific biology that is of interest and would also force a single wrong profile onto every sample. Fitting malignant profiles per sample therefore buys accuracy and interpretability at the cost of having far fewer reads informing each estimate, which is acceptable because malignant cells usually dominate the library; the corollary is that in a sample with low tumour content the malignant profile is poorly identified and the posterior will largely return the prior.

**Grading keywords:** non-malignant types are comparable across patients, so pooling buys precision, especially for rare types (0.75); malignant cells are patient-specific, so pooling would destroy the signal of interest and misfit every sample (0.75); the cost is fewer reads per estimate, tolerable because tumour content is high, failing when it is low (0.5).

</details>

**Q5.** What does the posterior give you that a regression method does not?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A regression method such as nu-SVR returns a single point estimate of the proportions with no statement of how well determined it is, so a proportion of five per cent carries no indication of whether the data support five per cent, anything between one and fifteen, or essentially nothing. The posterior gives a full distribution, from which credible intervals follow directly, and this matters most precisely where deconvolution is weakest: rare cell types and closely related subsets whose signature columns are nearly collinear will show wide posteriors, so the uncertainty is visible rather than hidden behind a confident-looking number. It also propagates properly into downstream use, since one can ask whether the difference in a proportion between two groups of samples exceeds the uncertainty rather than testing point estimates as if they were measurements, and it exposes identifiability failures, for instance when the posterior for a cell type's expression simply reproduces its prior because no reads were informative about it.

**Grading keywords:** regression gives a point estimate with no uncertainty (0.5); posterior gives credible intervals, wide exactly where deconvolution is weak, rare and collinear types (0.75); supports honest downstream comparison and reveals non-identifiability, for example posterior equal to prior (0.75).

</details>

**Q6.** A collaborator deconvolves tumour biopsies with an immune-only reference. What will happen?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The proportions are constrained to be non-negative and to sum to one, so the malignant cells' expression, which typically accounts for the majority of the RNA in a biopsy, cannot be left unexplained and must be absorbed by whichever immune columns most resemble it. The result is that the immune proportions are inflated in a structured way, biased toward whichever populations share expression programmes with the tumour, and because inflating some proportions deflates others, every reported immune fraction is wrong rather than just one. The failure is not announced by the method, so the practical signals to look for are a poor or strongly gene-structured fit residual, implausibly high total immune content, and disagreement with an orthogonal measurement. The correct remedy is to include a malignant compartment in the reference, which BayesPrism is specifically designed to handle by estimating that profile per patient; a partial alternative is a method with an explicit unknown compartment, and the minimum acceptable response is to report that the reference is incomplete and that the absolute fractions cannot be interpreted.

**Grading keywords:** simplex constraint forces malignant signal into immune columns (0.75); structured inflation biased toward similar populations, with all proportions wrong (0.5); diagnostic signals, residual structure and orthogonal disagreement (0.5); remedy, include a per-patient malignant compartment or an unknown compartment (0.5).

</details>

**Q7.** How does shrinkage toward the prior behave for a lowly expressed gene versus a highly expressed one?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The posterior for a cell type's profile is a compromise between the prior, centred on the single-cell reference, and the read counts allocated to that cell type, with the weight of the data growing with the number of reads. For a highly expressed gene with thousands of allocated reads the likelihood dominates and the inferred profile can move far from the reference, which is what allows patient-specific tumour programmes to be recovered. For a weakly expressed gene with a handful of reads the likelihood is nearly flat and the posterior remains close to the reference, so the method does not claim to have learned something it cannot have learned. This behaviour is automatic and is one of the main advantages of a Bayesian formulation over fitting a free profile per sample, which would place enormous confidence in a few counts, but it has a corollary that must be remembered when interpreting results: for rare cell types and lowly expressed genes the output is largely the prior restated, so apparent agreement with the reference in those entries is not evidence about the sample.

**Grading keywords:** posterior interpolates prior and likelihood with weight growing in read count (0.5); high expression lets the profile move, enabling patient-specific programmes (0.5); low expression stays at the prior, avoiding overconfidence (0.5); corollary that rare or lowly expressed entries restate the prior and are not evidence (0.5).

</details>

**Q8.** Compare BayesPrism's purification with CIBERSORTx's.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Both recover cell-type-specific expression from bulk without sorting, but they do it in opposite directions. CIBERSORTx estimates the fractions first, treating them as known, and then solves a separate regression across many samples for the expression profiles that best explain the bulk given those fractions, with a high-resolution mode that borrows from samples of similar composition to obtain per-sample values. BayesPrism instead treats the proportions and the per-sample profiles as unknowns in a single generative model and infers them jointly, so uncertainty in the proportions propagates into the expression estimates and vice versa, and the reference enters as a prior that shrinks weakly supported entries rather than as a fixed input. The practical consequences are that BayesPrism naturally yields credible intervals and is designed from the outset for profiles that genuinely differ between samples, as malignant profiles do, whereas CIBERSORTx's two-stage procedure is faster and does not require MCMC but conditions on fraction estimates as if they were exact and is correspondingly less suited to strongly patient-specific compartments.

**Grading keywords:** CIBERSORTx is two-stage, fractions then regression, with a neighbourhood-based high-resolution mode (0.75); BayesPrism is joint inference with the reference as a prior, propagating uncertainty (0.75); consequences, credible intervals and suitability for patient-specific profiles versus speed and conditioning on exact fractions (0.5).

</details>

**Q9.** Design a validation of the inferred malignant expression programmes.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The claim to be tested is that the reads attributed to the malignant compartment really describe the tumour cells of that patient rather than being an artefact of the attribution. The strongest test uses matched data: for a subset of patients obtain single-cell RNA sequencing of the same specimen, identify the malignant cells directly, for instance by inferred copy-number alterations, and compare the inferred programme with the directly measured one gene by gene, reporting agreement separately for highly and lowly expressed genes since shrinkage means the latter largely reproduce the prior. I would add an orthogonal, non-sequencing check by immunostaining or in situ hybridisation for a handful of genes predicted to be malignant-specific, so that the validation does not rely entirely on the same measurement modality. Two controls are essential. First, a reference-swap control in which the malignant prior is taken from a different patient or a different tumour type, to confirm that the recovered programme is driven by the sample's data and not by the prior. Second, a dilution series, by constructing pseudobulk at known and progressively lower tumour content, to establish the tumour fraction below which the malignant profile is no longer identifiable and the posterior simply returns the prior. Finally I would ask whether the inferred programmes carry information the prior could not have supplied, for example whether they recover known patient-level genomic events or predict clinical outcome, since that cannot be explained by the reference.

**Grading keywords:** matched single-cell with malignant cells identified by CNV, compared by expression level (0.75); orthogonal non-sequencing validation such as staining (0.5); reference-swap control to prove the data drive the result (0.75); dilution series establishing the tumour-content limit of identifiability (0.5); test for information the prior could not supply (0.25).

</details>

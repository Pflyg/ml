# Statescope: Integrative Deconvolution for Discovering Cell States in Tumours

**Paper:** Janssen, J., Steketee, M. F. B., Bose, A., van Asten, S., Eijk, P. P., Dijk, F., Farina Sarasqueta, A., van Maldegem, F., Noske, D. P., Bahce, I., Koster, J., Garcia Vallejo, J. J., Schoonhoven, R., van de Wiel, M. A., Radonic, T., Ylstra, B. & Kim, Y. "Statescope: an integrative deconvolution framework for discovering cell states in tumors." *Nature Communications* 17, 8465 (2026). [doi:10.1038/s41467-026-74997-8](https://doi.org/10.1038/s41467-026-74997-8) · [R2 portal](https://hgserver1.amc.nl/cgi-bin/r2/main.cgi?dscope=STATESCOPE&option=about_dscope)
**Lecture link:** L6 (deconvolution). The closest comparison is [CDState](papers/cdstate.md) (Boeva lab, unsupervised NMF for malignant states) — read them together. Built on **BLADE**; compare [BayesPrism](papers/bayesprism.md) (reference as prior), [CIBERSORTx](papers/cibersortx.md) (two-stage purification), [SpaRank](papers/sparank.md), and the [deconvolution benchmark](papers/deconvolution-benchmark.md).
**Keywords:** deconvolution, cell states, BLADE, Bayesian, log-normal model, Dirichlet prior, collapsed variational inference, DNA-derived purity, ACE, copy-number aberrations, ABSOLUTE, refinement, inter-sample variation, gene importance, convex NMF, cNMF, state scores, state loadings, NSCLC, TCGA, CyTOF, FACS, Cox regression, treatment benefit, POPLAR, OAK

> **TL;DR.** Deconvolving **cell states** (not just cell types) from bulk tumour RNA-seq fails because malignant cells are heterogeneous and patient-specific, so a reference-based prior makes every sample's profiles look alike. Statescope fixes this in three stages: (I) **deconvolution with the malignant fraction pinned to a DNA-derived purity estimate**; (II) a **refinement** step that lets inter-sample residuals be absorbed into the cell-type-specific profiles; (III) **convex NMF** on those profiles, weighted by a gene-importance measure, to discover **cell states** as score/loading pairs. It is a multi-omic method in the literal sense: **DNA** copy number constrains the **RNA** deconvolution.

> **🧭 EXAM USE.** The examinable mechanics: (1) why a reference prior **over-homogenises** cell-type-specific profiles and why that specifically blocks *state* discovery; (2) how **DNA purity enters as a prior on the summed malignant fraction**, via an iteratively adjusted hyperparameter α; (3) the three stages in order. The sharpest comparison question in the course is **Statescope vs CDState** — both find malignant states from bulk, one supervised-by-purity and Bayesian, one unsupervised NMF with a cosine penalty.

---

## 0. The paper section by section

| Paper section | What it does | Covered in |
|---|---|---|
| **Abstract / Introduction** | Cell *states* carry the clinically relevant variation, but deconvolving them from bulk tumour RNA-seq is obstructed by malignant heterogeneity; existing methods estimate fractions well but return over-homogeneous cell-type-specific profiles, which is fatal for state discovery | §1 |
| **Results 1 — the framework** | Three stages: multi-omic deconvolution, refinement, state discovery; the BLADE extension and the α hyperparameter that pins the malignant fraction | §2–§4 |
| **Results 2 — fraction benchmarks** | 46 PBMC samples with **CyTOF** fractions and 8 PBMC samples with **FACS-sorted T-cell RNA-seq**; plus 114 pseudobulk NSCLC mixtures from 8 scRNA-seq studies | §5 |
| **Results 3 — expression benchmarks** | Accuracy of recovered cell-type-specific profiles, where the DNA-informed prior is expected to pay off | §5 |
| **Results 4 — state discovery** | cNMF-derived states in TCGA-NSCLC (n = 973), TCGA-PAAD (n = 166), HMF (n = 119); percentage of correctly recovered states | §4–§5 |
| **Results 5 — clinical association** | Cox regression and log-rank tests for survival; interaction tests for treatment benefit in POPLAR/OAK (n = 891) | §5 |
| **Discussion / Limitations** | Missing cell types, prior quality, ploidy errors, relative interpretation, cNMF's sample requirement, no clinical thresholds | §6 |

**How the Results work as an argument.** (1) Fractions are accurate against orthogonal CyTOF and FACS ground truth — necessary, and the part other methods already do; (2) the *expression profiles* are more accurate, which is the step DNA purity is supposed to buy; (3) states discovered from those profiles are recovered correctly in benchmarks; (4) those states associate with survival and with treatment benefit. The load-bearing link is (2): if the profiles were not improved, the states in (3) would be artefacts of the prior, so an exam answer should identify step 2 as the one to scrutinise.

---

## 1. The problem: states, not types (Introduction)

Deconvolution normally estimates **cell-type fractions**. But much of what matters clinically is **cell state**: whether the macrophages are pro- or anti-inflammatory, whether the T cells are exhausted, which transcriptional programme the malignant cells are in. States are *within*-cell-type variation, so recovering them requires not just fractions but accurate **cell-type-specific expression profiles per sample**, from which the state variation can be read.

**Why that fails with a standard reference-based method.** Methods such as BayesPrism place a prior on cell-type-specific expression that pulls each sample's profiles toward the single-cell reference signature. For *fractions* this is exactly right — shrinkage toward a sensible prior stabilises weakly supported entries. For *states* it is self-defeating: the prior makes the estimated profiles **rather homogeneous across samples**, and the between-sample variation in those profiles is precisely the signal that state discovery needs. The prior that makes the fractions good erases the states.

**Why malignant cells make it worse.** Tumour cells carry patient-specific mutations, copy-number changes and expression programmes, so there is no universal malignant profile (the same argument as in [BayesPrism](papers/bayesprism.md)). Heterogeneous malignant content therefore absorbs variation and destabilises everything else in the mixture.

🧮 **Statescope's key move.** Bring in information from **outside the RNA**: estimate the malignant fraction from **DNA copy-number aberrations**, and use it to pin down the one quantity that otherwise soaks up all the uncertainty. With the malignant fraction fixed by independent evidence, the remaining parameters are far better determined, and the refinement step can then be allowed to let profiles differ between samples *without* the model compensating by shifting fractions around.

---

## 2. Stage I — multi-omic deconvolution

**The generative model** extends **BLADE**. Bulk expression for each gene is modelled as the **log of a fraction-weighted sum of exponentiated cell-type expression**, plus Gaussian noise; fractions carry a **Dirichlet prior**; and scRNA-seq signatures act as priors on the cell-type expression. Inference is by **collapsed variational inference**.

⚖️ **Why a log-normal rather than a multinomial model.** This is the explicit contrast the authors draw with BayesPrism. A multinomial model treats each cell type's expression as a fixed probability vector and the bulk as a draw from the mixture, which captures sampling noise but **not within-cell-type heterogeneity**: it has no parameter for "macrophages in this patient express this gene differently from macrophages in that patient". BLADE's log-normal formulation gives each cell type's expression a variance, so within-type variability is part of the model rather than residual error — which is the statistical prerequisite for ever recovering a state.

**How DNA purity enters.** Malignant fractions are estimated from copy-number aberrations with **ACE**, and that malignant fraction is used as the prior for the **summed fraction of all malignant states**. The mechanism is a hyperparameter **α** that is **iteratively adjusted (default 100 iterations) until the posterior fractions match the predetermined fractions**. The authors report that ACE estimates agree closely with variant-allele-frequency estimates from **ABSOLUTE**.

🧮 **Why pin the *sum* over malignant states rather than each state.** The individual malignant states are exactly what the method is trying to discover, so they cannot be constrained individually without presupposing the answer. Their *total*, by contrast, is a quantity DNA can measure independently and which is unambiguous: purity is the fraction of malignant cells regardless of which programmes they occupy. Constraining the sum therefore injects the maximum external information compatible with leaving the question of interest open.

⚖️ **What this buys and what it costs.** It buys identifiability: the malignant compartment is the largest and most variable part of a tumour mixture, so fixing its total removes the dominant degree of freedom, and the non-malignant fractions and profiles become much better determined. It costs a **dependence on an orthogonal measurement that can be wrong** — the same structural dependence as [CDState](papers/cdstate.md)'s use of ABSOLUTE purity. ACE infers purity jointly with ploidy from copy-number data, so a **ploidy misassignment** (the classic failure mode of copy-number-based purity estimation, where a doubled genome at purity *p* can fit nearly as well as an undoubled genome at some other purity) propagates directly into the RNA deconvolution. And because DNA and RNA are typically taken from different pieces of a spatially heterogeneous tumour, there is a mismatch that is **biological rather than technical** and cannot be reduced by better estimation.

---

## 3. Stage II — refinement

A second step **absorbs inter-sample residuals into the cell-type-specific profiles**. The authors describe this as "largely similar to BayesPrism", with one important difference: Statescope applies it to **all cell types**, not only to the malignant ones.

🧮 **Why this stage exists, and why it must come second.** Stage I's prior deliberately shrinks profiles toward the reference, which is what makes the fractions reliable; stage II then releases that constraint and lets each sample's profiles move to explain its own residual. Doing it in this order means the fractions are already fixed by the time the profiles are allowed to vary, so profile variation cannot be traded against fraction variation — if both were free simultaneously, a change in a profile and a compensating change in a fraction would fit equally well and the model would be unidentifiable. Extending the refinement to all cell types, not just malignant, is what makes non-malignant states (macrophage polarisation, T-cell exhaustion) discoverable rather than only tumour-intrinsic ones.

---

## 4. Stage III — state discovery by convex NMF

**Convex NMF (cNMF)** is applied to the cell-type-specific profiles, **weighted by a gene-importance measure that reflects inter-sample variability**. The output is:

- **State scores** — the abundance of each state per sample;
- **State loadings** — the gene signature defining each state, which can additionally be **applied to external scRNA-seq or bulk data**.

⚖️ **Why weight by inter-sample variability?** Because a gene that is identical across all samples carries no information about state, however highly expressed it is, and would otherwise dominate the factorisation simply by magnitude. Weighting by variability directs the factorisation at the between-sample structure that stage II just liberated — and it makes stages II and III a matched pair, since the refinement creates the variation that the weighting then exploits.

⚖️ **Why *convex* NMF specifically.** In convex NMF the basis vectors are constrained to be convex combinations of the data columns, so each inferred state is expressible as a weighted average of observed profiles rather than an arbitrary non-negative vector. That makes the factors interpretable as real, attainable expression programmes and limits the non-uniqueness that plagues plain NMF (see [CDState](papers/cdstate.md), where the same non-identifiability is tackled instead with a cosine-similarity penalty and an annealing schedule).

⚖️ **The transferable loadings are the most useful output** and the most easily over-read: applying a loading vector to external data gives a score, but a score is only meaningful if the state exists in that dataset, and nothing in the procedure checks that it does.

---

## 5. Evaluation

| Purpose | Data |
|---|---|
| **Fraction accuracy** | 46 PBMC samples with **CyTOF** fractions; 8 PBMC samples with **FACS-sorted T-cell RNA-seq**; 114 **pseudobulk NSCLC** mixtures from 8 scRNA-seq studies |
| **Application / states** | **TCGA-NSCLC** (n = 973), **TCGA-PAAD** (n = 166), **HMF** (n = 119) |
| **Clinical** | **POPLAR/OAK** (n = 891) — immunotherapy trials, for treatment-benefit interaction tests |
| **Baselines** | **BayesPrism**, **TAPE**, **CIBERSORTx** |
| **Metrics** | Pearson *r* and RMSE for fractions; Pearson *r* for expression profiles; **percentage of correctly recovered states**; Cox regression, log-rank tests and **interaction p-values** for survival and treatment benefit |

⚖️ **Why CyTOF and FACS matter more than pseudobulk.** Pseudobulk is built by summing single-cell profiles, so the reference and the mixture share a platform and the measurement process is pure arithmetic — it tests the optimiser, not the application (see [deconvolution benchmark](papers/deconvolution-benchmark.md)). CyTOF and FACS counts are **independent measurements on real material**, so they test what the method will actually face. The FACS-sorted T-cell RNA-seq is the stronger of the two for this paper specifically, because it provides ground truth for **expression profiles**, which is the output the DNA prior is meant to improve — fractions alone would not test the paper's central claim.

⚖️ **Why interaction p-values, not just survival.** A state associated with survival may simply be prognostic — it predicts outcome whatever the treatment. A state that **interacts** with treatment predicts *who benefits*, which is a different and more clinically consequential claim, and it requires a trial with randomised arms, which is what POPLAR/OAK supplies. Reporting an interaction rather than a main effect is the appropriate standard and is worth naming in an answer.

🧮 **The honest number to quote.** Only **33 of 53 states (62%)** had a consistent hazard direction across all three cohorts. That is the paper's own figure and it is the right one to cite when asked how robust the clinical findings are: a majority reproduce, a substantial minority do not, and a state whose hazard flips sign between cohorts cannot support a clinical claim.

---

## 6. Limitations

- **Missing cell types** are not zeroed but **reassigned to similar types**, so their signal inflates the wrong compartments — the universal deconvolution failure, propagated here into the states as well as the fractions.
- **Prior quality matters**, and **ploidy errors** corrupt the ACE-based malignant fractions, which then corrupt everything downstream.
- Outputs should be read **in relative terms**, not as absolute abundances.
- **cNMF needs enough samples**, so small cohorts cannot support state discovery — HMF had only 67 samples with survival data, and some benchmark subsets had n = 3.
- **No established state-score thresholds**, so clinical use is not yet possible even where associations hold.
- Only **62% of states had consistent hazard direction** across cohorts.
- Estimates are **RNA-share-like** unless mRNA content is corrected (the universal caveat).
- DNA and RNA typically come from **different pieces** of a spatially heterogeneous tumour.

---

## 7. Exam-style questions

**Q1.** Why does a reference-based prior that improves fraction estimation block cell-state discovery?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A reference-based prior shrinks each sample's estimated cell-type-specific expression profile toward the single-cell reference signature, which is beneficial for fraction estimation because it stabilises weakly supported entries and prevents the optimiser from explaining the bulk with implausible profiles. The consequence, however, is that the estimated profiles become rather homogeneous across samples, since they are all pulled toward the same reference. Cell states are by definition within-cell-type variation, so discovering them requires exactly the between-sample variation in those profiles that the prior has removed: if every sample's macrophage profile has been shrunk toward the same reference macrophage, there is nothing left from which to infer that one patient's macrophages are polarised differently from another's. The prior that makes the fractions good therefore erases the signal the state analysis needs, which is why Statescope separates the two into different stages, constraining the profiles in stage one to get the fractions right and then releasing that constraint in stage two so the profiles can absorb inter-sample residuals.

**Grading keywords:** the prior shrinks profiles toward the reference, which stabilises fractions (0.75); it makes profiles homogeneous across samples (0.5); states are within-type between-sample variation, which is exactly what has been removed (0.75); hence the staged design, constrain then release (0.5).

</details>

**Q2.** How does DNA-derived purity enter the model, and why the sum rather than individual states?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Malignant fractions are estimated from DNA copy-number aberrations using ACE, and that estimate is used as the prior for the summed fraction of all malignant states; mechanically this is implemented through a hyperparameter alpha that is iteratively adjusted, by default over one hundred iterations, until the posterior fractions match the predetermined fractions. The sum rather than the individual states is constrained because the individual malignant states are precisely what the method sets out to discover, so constraining them individually would presuppose the answer, whereas their total is a quantity that DNA can measure independently and that is unambiguous, since purity is the fraction of malignant cells regardless of which transcriptional programmes they occupy. Constraining the sum therefore injects the maximum amount of external information compatible with leaving the question of interest open. The benefit is identifiability, since the malignant compartment is the largest and most variable part of a tumour mixture and fixing its total removes the dominant degree of freedom, so the non-malignant fractions and profiles become far better determined.

**Grading keywords:** ACE estimates malignant fraction from copy number, used as the prior on the summed malignant fraction (0.75); implemented via an iteratively adjusted alpha, default 100 iterations (0.5); the sum is constrained because individual states are the target and purity is state-agnostic (0.75); identifiability gain from removing the dominant degree of freedom (0.5).

</details>

**Q3.** Why a log-normal rather than a multinomial model?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A multinomial model, as used in BayesPrism, treats each cell type's expression as a fixed probability vector over genes and the observed bulk as a draw from the fraction-weighted mixture of those vectors, which correctly represents the sampling noise of sequencing but contains no parameter for within-cell-type heterogeneity: it cannot express that macrophages in one patient genuinely differ from macrophages in another, so any such difference is residual error rather than modelled variation. BLADE's log-normal formulation, which Statescope extends, models the bulk expression of each gene as the logarithm of a fraction-weighted sum of exponentiated cell-type expression with Gaussian noise, and gives each cell type's expression its own variance, so within-type variability is part of the model. That is the statistical prerequisite for state discovery, because a state is within-type variation, and a model with no term for it can never recover it however good its fractions are. The cost is the usual one of a richer model, namely more parameters to identify from the same data, which is part of why the externally supplied purity constraint matters so much here.

**Grading keywords:** multinomial treats profiles as fixed vectors and captures only sampling noise, with no within-type heterogeneity parameter (0.75); log-normal with per-type variance makes within-type variability part of the model (0.75); that is the prerequisite for states, since a model without the term cannot recover them (0.5); cost of more parameters, hence the value of the purity constraint (0.25).

</details>

**Q4.** Explain the refinement stage and why it must come after deconvolution.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The refinement stage lets inter-sample residuals be absorbed into the cell-type-specific expression profiles, so that each sample's profiles may move away from the reference to explain what the first stage could not. It must come second because of identifiability: in the first stage the prior deliberately shrinks the profiles toward the reference, which is what makes the fractions reliable, and only once those fractions are fixed can the profiles be released. If fractions and profiles were both free at the same time, a change in a profile could be offset by a compensating change in a fraction and the two would fit the data equally well, leaving the model unable to distinguish them. The ordering therefore assigns each stage one job: stage one determines composition under a stabilising prior, stage two determines profile variation given that composition. A detail worth stating is that the refinement is described as largely similar to BayesPrism's but is applied to all cell types rather than only the malignant ones, which is what makes non-malignant states such as macrophage polarisation or T-cell exhaustion discoverable rather than only tumour-intrinsic programmes.

**Grading keywords:** refinement absorbs inter-sample residuals into the profiles (0.5); it must follow deconvolution because simultaneous freedom makes profiles and fractions trade off, destroying identifiability (0.75); each stage gets one job (0.5); applied to all cell types unlike BayesPrism, enabling non-malignant states (0.5).

</details>

**Q5.** Why convex NMF, and why weight genes by inter-sample variability?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Convex non-negative matrix factorisation constrains the basis vectors to be convex combinations of the observed data columns, so each inferred state must be expressible as a weighted average of profiles that were actually observed rather than as an arbitrary non-negative vector; this makes the factors interpretable as attainable expression programmes and limits the non-uniqueness that afflicts plain NMF, where many different factorisations reconstruct the data equally well and similar sources are readily merged. CDState addresses the same non-identifiability by a different route, penalising the mean pairwise cosine similarity of the source profiles under an annealing schedule. The gene weighting by inter-sample variability exists because a gene whose expression is identical across all samples carries no information whatsoever about state, however highly expressed it is, and would otherwise influence the factorisation simply through its magnitude; weighting directs the factorisation at the between-sample structure that the refinement stage has just liberated. The two choices therefore make stages two and three a matched pair, since refinement creates the variation and the weighting is what exploits it.

**Grading keywords:** convex NMF restricts bases to convex combinations of observed columns, so factors are attainable programmes and non-uniqueness is limited (0.75); contrast with CDState's cosine penalty and annealing (0.5); invariant genes carry no state information and would dominate by magnitude (0.75); weighting and refinement are a matched pair (0.25).

</details>

**Q6.** Compare Statescope and CDState.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Both infer malignant cell states from bulk tumour RNA sequencing and both must cope with the non-identifiability of matrix factorisation, but they differ in how much external information they use and in how they resolve that non-identifiability. CDState is unsupervised and reference-free: it factorises the expression matrix with a sum-to-one constraint on the proportions and adds a penalty on the mean pairwise cosine similarity of the inferred source profiles, annealed up and then down, so that similar malignant states are separated rather than merged, and it uses an external purity estimate from ABSOLUTE only afterwards, to decide which components are malignant and to select the number of components. Statescope is reference-based and Bayesian: it extends BLADE with a log-normal model and a Dirichlet prior, uses single-cell signatures as priors on cell-type expression, and brings DNA-derived purity from ACE *into* the inference as a prior on the summed malignant fraction via an iteratively adjusted hyperparameter, then refines profiles and finally discovers states by convex NMF. The practical consequences are that Statescope recovers non-malignant as well as malignant states and provides uncertainty from its posterior, at the cost of requiring a single-cell reference and a copy-number-based purity estimate, whereas CDState needs neither a reference nor a malignant signature and can therefore be applied where no reference exists, at the cost of depending on purity for the two most consequential decisions it makes and of providing no uncertainty.

**Grading keywords:** both infer malignant states from bulk and face NMF non-identifiability (0.5); CDState unsupervised with sum-to-one plus annealed cosine penalty, purity used only afterwards for labelling and K (0.75); Statescope reference-based Bayesian BLADE extension with purity inside inference, refinement, then cNMF (0.75); consequences, non-malignant states and uncertainty versus no reference needed (0.5).

</details>

**Q7.** What goes wrong if ACE assigns the wrong ploidy?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Copy-number-based purity estimation infers purity and ploidy jointly from the same data, and the two are partially confounded, because a genome that has undergone whole-genome doubling at one purity can produce copy-number and allele-frequency patterns very similar to an undoubled genome at a different purity; choosing the wrong ploidy therefore yields a confidently wrong purity rather than a noisy one. In Statescope that wrong purity is used as the prior on the summed malignant fraction and the hyperparameter alpha is iteratively adjusted until the posterior fractions match it, so the error is not merely propagated but actively enforced: the model is driven to reproduce an incorrect malignant fraction. Because the fractions sum to one, inflating or deflating the malignant total shifts every non-malignant fraction in compensation, and because the refinement stage then absorbs residuals into the profiles given those fractions, the profiles and hence the discovered states inherit the distortion. The failure is also silent, since nothing in the RNA data contradicts the imposed fraction. The appropriate safeguards are to check ACE against an independent purity estimate such as ABSOLUTE or a pathology assessment, which the authors do report agreeing closely, to perturb the purity values and confirm that the states and their clinical associations are stable, and to treat results for samples with ambiguous ploidy solutions as provisional.

**Grading keywords:** purity and ploidy are jointly inferred and confounded, so a wrong ploidy gives a confidently wrong purity, notably via whole-genome doubling (0.75); alpha is tuned until the posterior matches it, so the error is enforced rather than merely propagated (0.75); the sum-to-one constraint shifts all other fractions and the refinement carries it into profiles and states, silently (0.5); safeguards, independent purity check, perturbation analysis, provisional treatment (0.5).

</details>

**Q8.** 33 of 53 states had consistent hazard direction across three cohorts. How do you interpret that?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It means that a clear majority, about sixty-two per cent, of the discovered states show a reproducible direction of association with outcome across cohorts, which is a meaningful level of reproducibility for an exploratory method applied to heterogeneous observational cohorts, but that roughly two in five do not, and a state whose hazard changes sign between cohorts cannot support any clinical claim. The right reading is therefore that the reproducible subset is the result and the remainder is a warning against treating the full state catalogue as validated. Several explanations for the inconsistency should be distinguished, because they call for different responses: some states may be genuinely cohort-specific, reflecting real differences in treatment, stage distribution or follow-up practice; some may be unstable outputs of the factorisation, which the authors note requires enough samples and which would be exposed by refitting across seeds and subsamples; and some may be underpowered, since the cohorts are small, with HMF having only sixty-seven samples with survival data. The constructive conclusion is to report per-state reproducibility rather than a pooled claim, to restrict interpretation to states that replicate, to prefer treatment-interaction evidence from the randomised POPLAR and OAK data over main-effect associations in observational cohorts, and to regard external validation in a further independent cohort as a precondition for any clinical use, which in any case is blocked by the absence of established state-score thresholds.

**Grading keywords:** 62 per cent reproduce, which is meaningful, but a sign-flipping state supports no claim (0.75); distinguishes genuine cohort specificity, factorisation instability and low power, with HMF's 67 survival samples (0.75); report per-state reproducibility and interpret only replicating states (0.5); prefer randomised interaction evidence; external validation and missing thresholds block clinical use (0.5).

</details>

**Q9.** Design the experiment that would establish Statescope's states are real.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The claim has two separable parts — that a recovered component corresponds to a real transcriptional state of a real cell type, and that its abundance means what the clinical analysis says — and each needs its own evidence. For the states themselves the decisive test is matched measurement: for a subset of tumours obtain single-cell or single-nucleus RNA sequencing of the same specimen, assign cells to types and, within each type, cluster to obtain observed states, then ask whether each inferred loading vector matches an observed programme and whether the inferred state score matches the observed fraction of cells in it; the comparison should be stratified by cell-type abundance, since states of rare types are least identifiable. I would add an orthogonal, dissociation-free check for a few marker genes by immunostaining or spatial transcriptomics, because dissociation itself distorts both composition and state. Internal robustness must be established before any of this is interpreted: refit across random seeds, numbers of components and subsamples of the cohort, reporting how often each state recurs, and confirm that states are not driven by technical covariates such as sequencing centre, batch or purity itself. A control specific to this method is to perturb the DNA-derived purity within its plausible error and re-run, which quantifies how much of each state is attributable to the imposed malignant fraction rather than to the expression data; and a negative control in which purity is deliberately misspecified calibrates what the pipeline manufactures. For the clinical part I would re-analyse with the state score as a continuous covariate in a survival model adjusted for stage, age and the established prognostic variables rather than relying on dichotomisation, require replication in an independent cohort, and prefer the randomised-trial interaction test over observational main effects, reporting both discrimination and calibration. Finally I would state plainly that an association is not causation and that linking a state to a driver alteration requires perturbation experiments.

**Grading keywords:** matched single-cell with types then within-type clustering, comparing loadings and scores, stratified by cell-type abundance (0.75); orthogonal dissociation-free validation such as staining or spatial (0.5); robustness across seeds, component numbers and subsamples, plus technical-covariate checks (0.75); purity-perturbation and misspecified-purity controls specific to this method (0.75); continuous adjusted survival analysis with independent replication and randomised interaction evidence; association is not causation (0.5).

</details>

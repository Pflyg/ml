# scSurv: Single-Cell Survival Analysis by Deconvolving Bulk Cohorts

**Paper:** Mizukoshi, C., Kojima, Y., Hayashi, S., Abe, K., Kasugai, D. & Shimamura, T. "scSurv: a deep generative model for single-cell survival analysis." *Bioinformatics* 42(1), btaf671 (2026). [doi:10.1093/bioinformatics/btaf671](https://doi.org/10.1093/bioinformatics/btaf671) · code: [github.com/3254c/scSurv](https://github.com/3254c/scSurv) · [Zenodo](https://doi.org/10.5281/zenodo.17793054)
**Lecture link:** L12 (survival analysis) × L6 (deconvolution) × L7–L8 (VAEs) × L10 (spatial). It is the survival-analysis counterpart of [MrVI](papers/mrvi.md): both refuse to summarise a sample by a pseudobulk or by cluster proportions. Compare [CIBERSORTx](papers/cibersortx.md), [BayesPrism](papers/bayesprism.md), [cell2location](papers/cell2location.md) for the deconvolution half, and [sparsesurv](papers/sparsesurv.md), [SurvBoard](papers/survboard.md) for the survival half.
**⚠️ One of the three candidate papers for the 2026 closed-internet part**, together with [scooby](papers/scooby.md) and [MrVI](papers/mrvi.md). Note that the official exam-information PDF links the wrong journal for this one; the paper is *Bioinformatics* 42(1) btaf671, not a PLoS Genetics article.
**Keywords:** scSurv, single-cell survival analysis, Cox proportional hazards, partial likelihood, Breslow, Efron, hazard, censoring, c-index, concordance index, Integrated Brier Score, IBS, deconvolution, bulk RNA-seq, conditional variational autoencoder, cVAE, DeepCOLOR, Poisson likelihood, negative binomial, capture rate, cellular contribution, beta, cell abundance, identifiability, permutation importance, TCGA, melanoma, SPP1, TNFSF10, renal cell carcinoma, Visium, spatial hazard, NicheNet, pan-cancer, myeloid, COVID-19, IMPACC, classical monocytes

> **TL;DR.** Bulk cohorts have survival times but no cells; single-cell atlases have cells but almost never enough patients or follow-up to fit a survival model. scSurv bridges the two. It (1) learns a latent space over a single-cell reference with a conditional VAE, (2) **deconvolves each bulk sample down to individual reference cells** — not to cell types — giving every cell $c$ an abundance $m(z_c)_b$ in every bulk sample $b$, and (3) fits a Cox model whose linear predictor is $\eta_b=\sum_c \beta(z_c)\,m(z_c)_b$: each *cell* is a covariate, its abundance is the covariate value, and its **contribution** $\beta(z_c)$ is the coefficient. Because $\beta$ and $m$ are neural functions of the latent state $z_c$, similar cells get similar contributions, which is both the regulariser that makes ~10,000 covariates tractable and the reason the result is a smooth map of prognosis over the single-cell embedding.

> **🧭 EXAM USE.** Five things carry most of the marks: (1) the **three sequential, frozen stages** and why that is both the engineering trick and the main methodological weakness; (2) the **hazard equation** $\eta_b=\sum_c \beta(z_c)m(z_c)_b$ and what each symbol is; (3) the **identifiability argument** — why $\beta$ is only interpretable *relatively*; (4) **c-index versus IBS** and why a 95% CI crossing 0.5 is the paper's own honest negative result; (5) the **reference-dependence** limitation, which is the single best "criticism you identified yourself" answer.

---

## 0. The paper section by section

| Section | What it does | Where covered |
|---|---|---|
| **Abstract / Intro** | Single-cell work shows tumour heterogeneity; no method links that heterogeneity to patient survival at single-cell resolution | §1 |
| **Methods, stage 1** | Conditional VAE over the scRNA-seq reference, Poisson likelihood | §3 |
| **Methods, stage 2** | Single-cell-resolution deconvolution of bulk (and Visium spots), NB likelihood, capture rate and offset | §4 |
| **Methods, stage 3** | Extended Cox model, partial likelihood, identifiability | §5 |
| **Fig. 1** | Simulation study, then 12 TCGA cancer types, c-index and IBS | §7 |
| **Fig. 2** | Melanoma: prognostic cells, correlated genes, SPP1 vs TNFSF10 macrophages | §8 |
| **Fig. 3** | Renal cell carcinoma with Visium: spatial hazard mapping, NicheNet | §8 |
| **Fig. 4** | Pan-cancer stromal analysis across six cancers, permutation importance | §8 |
| **Fig. 5** | COVID-19 (IMPACC): two competing outcomes, classical monocytes | §8 |
| **Discussion** | Reference dependence, cohort size, future work | §9 |

**How the Results work as an argument.** The simulation is the only arm with ground truth for both proportions *and* coefficients, so it establishes that the estimator can work at all. TCGA establishes that it generalises to held-out patients in some cancers and, honestly, not in others. Melanoma establishes that the cells it flags reproduce a published, independently derived classification (SPP1⁺ versus TNFSF10⁺ macrophages) — this is literature concordance, not validation. The spatial and pan-cancer arms are demonstrations of what the output enables. COVID-19 shows the framework is not cancer-specific.

---

## 1. The problem

A Cox model on bulk RNA-seq treats a tumour as one vector of gene expression. But survival is driven by *which cells* are present: an immunosuppressive macrophage population and a cytotoxic T-cell population can both raise total expression of overlapping genes while pushing prognosis in opposite directions, and in a bulk average they partly cancel.

The obvious fix is to deconvolve the bulk into cell-type proportions and use those as Cox covariates. That is what the existing pipeline (any of [CIBERSORTx](papers/cibersortx.md), MuSiC, [BayesPrism](papers/bayesprism.md), followed by `lifelines`) does, and it has two defects:

1. **It is only as fine as the labels.** Proportions are computed per annotated cell type, so all within-type heterogeneity — exactly the thing single-cell papers spend their time describing — is averaged away before the survival model sees it. If SPP1⁺ and TNFSF10⁺ macrophages were not separated at annotation time, they cannot be separated at analysis time.
2. **It is two unconnected steps**, so nothing in the deconvolution knows that the downstream task is survival.

The other obvious fix — run a survival analysis directly on single-cell data — fails for a different reason: there is no single-cell cohort with several hundred patients *and* follow-up. Bulk cohorts with survival (TCGA and friends) are abundant. scSurv therefore uses the single-cell data as a **reference of cell states** and the bulk data as the **cohort**.

---

## 2. Inputs → outputs

| | Object | Shape | Notes |
|---|---|---|---|
| **In** | scRNA-seq reference counts | cells $C$ × genes $G$ | $C \approx 10{,}000$ after subsampling; same tissue, usually *different patients* from the bulk cohort |
| **In** | Bulk RNA-seq counts | samples $B$ × genes $G$ | raw counts, not log |
| **In** | Survival data | $(t_b,\delta_b)$ per bulk sample | follow-up time and event indicator |
| **In** *(optional)* | Visium spot counts + coordinates | spots $S$ × genes $G$ | for the spatial arm |
| **Out** | Latent states $z_c$ | $C \times M$, $M=20$ | the cell embedding everything is a function of |
| **Out** | Abundances $m(z_c)_b$ | $C \times B$ | each column sums to 1 over cells: the share of bulk sample $b$ made of cell $c$ |
| **Out** | Contributions $\beta(z_c)$ | $C$ | the per-cell hazard coefficient — **the headline output** |
| **Out** | Risk scores $\eta_b$ | $B$ | linear predictor per patient |
| **Out** *(optional)* | Spatial hazard $\eta_s$ | $S$ | per-spot risk, mapped back onto the H&E image |

---

## 3. Stage 1 — the conditional VAE over the reference

A conditional VAE in the [scVI](papers/scvi.md) mould, conditioned on the patient of origin $p_c$ so that donor effects are absorbed by the conditioning rather than by the latent space:

$$z_c \sim \mathcal{N}(0, I_M), \qquad x_{cg} \sim \mathrm{Poisson}\!\big(\ell_c\, f_\theta(z_c, p_c)_g\big)$$

with $\ell_c$ the cell's library size and $f_\theta$ a decoder whose output is simplex-valued over genes. Trained by maximising the **ELBO**. $M = 20$.

**Why Poisson and not ZINB?** UMI counts are adequately described by a Poisson (or NB) mean-parameterised model; the zero-inflation component is largely unnecessary for UMI data, and a simpler likelihood is one fewer thing for the two downstream stages to inherit.

**Why a latent space at all?** Because every later quantity is defined as a *function of $z_c$*. That is what shares statistical strength between similar cells and what makes the final result a smooth field over the embedding rather than 10,000 independent coefficients.

---

## 4. Stage 2 — deconvolution to single cells

Now freeze the VAE and explain each bulk sample as a mixture over the *individual reference cells*:

$$y_{bg} \sim \mathrm{NB}\big(\mu_{bg}, \phi_g\big), \qquad \mu_{bg} \;=\; r_g \sum_{c=1}^{C} f(z_c)_g \, m_\theta(z_c)_b \;+\; o_g$$

- $f(z_c)_g$ — the reference cell's expression profile, from the frozen decoder.
- $m_\theta(z_c)_b$ — a neural network mapping a cell's latent state to its **abundance** in sample $b$, with a softmax over cells so that $\sum_c m(z_c)_b = 1$. This is the deconvolution proper, and it is at **single-cell**, not cell-type, resolution.
- $r_g$ — a per-gene, positive **capture-rate** factor, absorbing the systematic difference in how bulk and single-cell protocols capture each gene (gene length, 3′ bias, dissociation).
- $o_g$ — a per-gene positive **offset**, absorbing ambient and background signal.
- $r_g$ and $o_g$ are **shared across all samples**, which is what keeps them identifiable: a per-sample capture rate would be indistinguishable from a rescaling of the abundances.
- **NB, not Poisson, here**, because bulk samples from different patients are genuinely overdispersed relative to a Poisson.

The same construction is applied to Visium spots, where each spot's "mixture" is over the few cells it contains. This is how the spatial arm works at all — it is the *same* abundance model with $S$ spots in place of $B$ samples.

The architecture follows **DeepCOLOR**, the authors' earlier single-cell-to-spatial mapping method.

---

## 5. Stage 3 — the extended Cox model

Freeze the deconvolution and fit

$$h_b(t) \;=\; h_0(t)\,\exp(\eta_b), \qquad \boxed{\;\eta_b \;=\; \sum_{c=1}^{C} \beta(z_c)\, m(z_c)_b\;}$$

Read it as an ordinary Cox model in which **the covariates are cells**: the covariate value for cell $c$ in patient $b$ is that cell's abundance $m(z_c)_b$, and the regression coefficient is that cell's **contribution** $\beta(z_c)$, produced by a neural network on the latent state. Positive $\beta$ = higher hazard = worse prognosis.

Fitted by maximising the **Cox partial likelihood**

$$L(\beta)=\prod_{b:\,\delta_b=1}\frac{\exp(\eta_b)}{\sum_{b'\in R(t_b)}\exp(\eta_{b'})},$$

with **Breslow** or **Efron** handling of tied event times. The baseline hazard $h_0$ is never specified — that is what "semi-parametric" buys.

### The identifiability argument (a very likely exam question)

Because the abundances are a simplex, $\sum_c m(z_c)_b = 1$ for every $b$. Adding a constant $\epsilon$ to every contribution therefore adds the *same* constant to every patient's linear predictor:

$$\sum_c (\beta(z_c)+\epsilon)\,m(z_c)_b \;=\; \eta_b + \epsilon \sum_c m(z_c)_b \;=\; \eta_b + \epsilon .$$

A constant shift of all $\eta_b$ cancels in every numerator-over-denominator ratio of the partial likelihood, so the likelihood is **invariant** to it. Consequence: $\beta$ is identified only **up to an additive constant**, so a single cell's contribution has no absolute meaning and only *differences between cells* do. For display the authors shift $\beta$ so that its minimum is zero. Anyone quoting an absolute $\beta$ as "this cell multiplies the hazard by $e^{\beta}$" is over-reading the model.

### Training protocol

- **Splits:** cells 85 / 10 / 5 (train / validation / test); bulk samples 60 / 20 / 20, with events balanced across the splits.
- **Optimiser:** AdamW, learning rate 0.01 for the VAE and deconvolution stages, $10^{-4}$ for the Cox stage.
- **Early stopping** on the validation objective; for the Cox stage, on the **validation c-index**.
- **Sequential and frozen:** stage 2 does not update stage 1, stage 3 does not update stage 2. This keeps each optimisation well-posed and cheap — and means errors propagate forwards with no chance of correction, and the deconvolution never learns anything from the survival signal.

---

## 6. Metrics

| Metric | How it is computed here | Reading |
|---|---|---|
| **c-index** (Harrell, via `lifelines`) | Share of comparable patient pairs ranked correctly by $\eta$. A pair is comparable when censoring still determines who had the event first. | 0.5 = random, 1 = perfect. **Discrimination only** — a perfectly ranking model can still be badly calibrated. Depends on the censoring distribution, so values are not comparable across cohorts. |
| **95% CI from 100 random splits** | The whole pipeline is refit on 100 different train/validation/test partitions and the interval of the test c-index reported. | A CI **crossing 0.5** means "not demonstrably better than random on this cancer" — and the paper reports several such cancers. |
| **IBS** (Integrated Brier Score) | Time-averaged squared error between predicted survival probability and the observed event status, with IPCW for censoring. | Lower is better. Added precisely because it scores **calibration as well as discrimination**, which the c-index cannot. |
| **Pearson correlation** (simulation only) | Between estimated and true cell-type proportions, and between estimated and true coefficients. | The only arm with ground truth for $\beta$. |
| **Permutation importance** | Shuffle the estimated $\beta$ **among the cells within one cluster**, refit nothing, and record the drop in c-index. | Measures how much the *within-cluster heterogeneity of contributions* matters — not how important the cluster is overall. That distinction is the point: it is a test of the paper's own central claim. |

---

## 7. The benchmark

**Simulation.** 300 pseudobulk samples built from a breast-cancer single-cell dataset, with the cells split into a reference half and a pseudobulk half, and a hazard simulated at the cluster level.

- When the baselines are given **the same cell-type labels** used to generate the data, they estimate *proportions* better than scSurv does.
- When they are given **different labels**, scSurv wins on proportions.
- On the *coefficients*, scSurv wins in **both** settings.

That is an honest result and an obvious fairness target: the baselines' deconvolution step is handed the correct labels in the first setting and plausibly wrong ones in the second, so the comparison is really about label quality, which is the axis scSurv was designed to sidestep.

**TCGA.** Twelve cancer types with more than 300 patients. Baselines: (i) conventional cell-type deconvolution followed by a Cox model in `lifelines`, (ii) PCA on the bulk expression followed by `CoxPHFitter` (penalizer 0.01).

- scSurv reaches a test c-index whose 95% CI lies above 0.5 in **KIRC, BLCA, SKCM, LUAD, LIHC and HNSC**.
- In the remaining cancers, the CI crosses 0.5 — **and so does every baseline's**, including bulk PCA. The authors' own reading is the right one: in those cohorts the bulk expression simply does not carry enough prognostic signal, so this is a property of the data, not a failure specific to scSurv.

---

## 8. What the biology arms show

- **Melanoma.** Permutation testing points at cancer cells and macrophages. Genes correlated with the contributions recover the published prognostic split: **SPP1⁺** macrophages as adverse and **TNFSF10 (TRAIL)⁺** macrophages as favourable, with interferon-γ signalling on the favourable side. Reproducing a classification that was derived independently is the strongest biological evidence in the paper — and it is still concordance, not experiment.
- **Renal cell carcinoma + Visium.** The spatial hazard of a spot is $\eta_s=\sum_c \beta(z_c)\,m_{\text{spot}}(z_c)_s$, divided by its mean so that the unidentifiable baseline drops out; mapped onto the H&E image it localises a high-risk region containing proliferative Ki-67⁺ CD8 T cells, with NicheNet suggesting CCL4/CCL5, IFNG and CXCL10 signalling.
- **Pan-cancer (six cancers).** Myeloid cells carry the largest contributions among common stromal types; antigen-presentation programmes associate with favourable contributions; liver and kidney behave in opposite directions for some programmes (for example Slit/Robo).
- **COVID-19 (IMPACC).** Bulk cohort plus a 12-patient single-cell reference, with **two competing endpoints** — death and discharge — whose contributions come out close to inverse, which is a useful internal consistency check. Classical monocytes with high S100A8/9/12 and low HLA-DR carry the adverse contribution.

---

## 9. Limitations and the criticisms worth writing down

**Stated or clearly implied by the authors**

- **Reference dependence.** A cell state that is absent from the single-cell reference cannot receive an abundance or a contribution; its signal is forced onto whichever reference cells resemble it. The reference usually comes from *different patients*, often a different study, so this is not a corner case.
- **Cohort size.** Roughly 300 patients are needed; with few events the partial likelihood has little to go on.
- $\beta$ is only relatively interpretable (§5).

**Criticisms you can add yourself — these are where the marks are**

- **The proportional-hazards assumption is never tested.** No Schoenfeld residuals, no time-varying coefficient check. Immune-related effects on survival are a standard example of hazards that are *not* proportional over time.
- **Sequential, frozen training.** Three separately optimised stages are not a joint model: no uncertainty propagates, the deconvolution cannot adapt to the survival task, and a systematic deconvolution error becomes a confident, biologically plausible-looking contribution map.
- **Deconvolution accuracy is never validated against ground truth on real data** — only in simulation. In the real cohorts the abundances are an unvalidated intermediate on which everything else rests.
- **"Single-cell resolution" is a statement about the model, not about the data.** The bulk sample contains no per-cell information; the resolution comes from the reference plus the smoothness of $\beta(\cdot)$ and $m(\cdot)$ in $z$. Two reference cells with nearly identical $z$ *must* receive nearly identical contributions, whatever the data say.
- **Biological validation is literature concordance.** No perturbation, no prospective cohort.
- **Simulation fairness.** The hazard is simulated at cluster level, which is the regime a cluster-based baseline is built for and still loses in — but it also means the simulation never tests the within-cluster heterogeneity the method is sold on.

---

## 10. Cheat sheet

| | |
|---|---|
| **Task** | Estimate each reference cell's contribution to patient survival, using bulk cohorts for the outcome |
| **Inputs** | scRNA-seq reference counts; bulk counts; $(t_b,\delta_b)$; optionally Visium |
| **Stages** | cVAE (Poisson) → single-cell deconvolution (NB) → extended Cox (partial likelihood); **each frozen before the next** |
| **Latent dim** | $M=20$; about 10,000 reference cells |
| **Hazard** | $h_b(t)=h_0(t)\exp\big(\sum_c \beta(z_c) m(z_c)_b\big)$ |
| **Bulk mean** | $\mu_{bg}=r_g\sum_c f(z_c)_g m(z_c)_b + o_g$, $\;\sum_c m(z_c)_b=1$, $r_g,o_g$ shared across samples |
| **Losses** | ELBO; NB negative log-likelihood; Cox partial log-likelihood (Breslow / Efron) |
| **Optimiser** | AdamW, lr 0.01 (stages 1–2), $10^{-4}$ (stage 3); early stopping, Cox stage on validation c-index |
| **Splits** | cells 85/10/5; bulk 60/20/20, events balanced; 100 random splits for CIs |
| **Metrics** | c-index, IBS, Pearson (simulation), permutation importance |
| **Works in** | KIRC, BLCA, SKCM, LUAD, LIHC, HNSC (test c-index CI > 0.5 in 12 TCGA cancers) |
| **Baselines** | cell-type deconvolution + Cox (`lifelines`); bulk PCA + `CoxPHFitter` (penalizer 0.01) |
| **Identifiability** | $\beta$ only up to an additive constant, because $\sum_c m=1$ and the partial likelihood is shift-invariant |
| **Headline biology** | SPP1⁺ macrophages adverse, TNFSF10⁺ favourable (melanoma); myeloid dominant pan-cancer; classical monocytes in COVID-19 |
| **Biggest weakness** | reference dependence; three frozen stages; PH never tested |

---

## 11. Exam-style questions

**Q1. The two data types (3 pts).** (a) What does bulk RNA-seq measure, what does scRNA-seq measure, and why does scSurv need both rather than either alone? (1.5 pts) (b) What is the survival information attached to, and what would go wrong if you tried to fit the Cox model on the single-cell reference directly? (1.5 pts)

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Bulk RNA-seq measures the total abundance of each transcript across all the cells in a tissue sample, so each sample is a single expression vector that averages over every cell type and cell state present, with high depth and low cost. Single-cell RNA-seq measures counts per individual cell, giving a cells-by-genes matrix that resolves cell types and states, but at a far higher cost per sample, with sparse per-cell coverage, and in practice for a small number of donors. scSurv needs both because the two data types carry complementary halves of the problem: the survival times and event indicators are attached to the bulk samples, since those are the cohorts that are large enough and have long enough follow-up to support a survival model, while the information about which cell states exist and what they express is only available in the single-cell reference. The reference supplies the vocabulary of cell states, the bulk cohort supplies the outcome, and the deconvolution is what connects a patient's outcome to the cells the model believes were present in that patient. Fitting a Cox model directly on the single-cell reference is not possible because survival is a property of a patient, not of a cell, so the number of statistical units would be the number of donors in the reference, typically a handful to a few dozen, with correspondingly few events; the partial likelihood would be estimated from almost no comparable pairs and the model would not be identifiable, quite apart from the fact that single-cell datasets rarely come with clinical follow-up at all.

**Grading keywords:** bulk = average over all cells, one vector per sample, deep and cheap (0.5); single cell = per-cell counts, resolves states, sparse, few donors (0.5); complementary: outcome lives on bulk, cell-state vocabulary lives on single cell (0.5); survival times attached to bulk samples (0.5); units would be donors not cells, too few events, no clinical follow-up in sc data (1.0).

</details>

**Q2. The hazard model (4 pts).** (a) Write down the scSurv hazard function and define every symbol, including the shapes. (2 pts) (b) In what sense is this still an ordinary Cox model, and what plays the role of the covariate and of the coefficient? (1 pt) (c) Why are $\beta$ and $m$ defined as functions of $z_c$ rather than as free parameters per cell? (1 pt)

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The hazard for bulk sample $b$ is $h_b(t)=h_0(t)\exp(\eta_b)$ with $\eta_b=\sum_{c=1}^{C}\beta(z_c)\,m(z_c)_b$. Here $h_0(t)$ is the unspecified baseline hazard shared by all samples, $c$ indexes the $C$ cells of the single-cell reference (about ten thousand), $z_c\in\mathbb{R}^{20}$ is the latent state of cell $c$ from the conditional variational autoencoder, $m(z_c)_b$ is the estimated abundance of that cell in bulk sample $b$ with the constraint that the abundances sum to one over cells within each sample, and $\beta(z_c)$ is the scalar contribution of that cell to the hazard, positive meaning adverse prognosis. Both $\beta$ and $m$ are neural networks taking $z_c$ as input. This is an ordinary Cox proportional hazards model in which the covariate vector of a patient is the vector of cell abundances and the regression coefficient vector is the vector of cell contributions, so the linear predictor is the usual inner product between covariates and coefficients; the only unusual thing is that the covariates are individual reference cells rather than genes or cell-type fractions, and that the coefficients are produced by a network rather than estimated freely. Defining $\beta$ and $m$ as functions of the latent state rather than as free per-cell parameters is what makes the model estimable: with ten thousand free coefficients and a few hundred patients the partial likelihood would be hopelessly underdetermined and would overfit, whereas tying the coefficient to a smooth function of a twenty-dimensional state forces cells with similar transcriptomes to receive similar contributions. This amounts to a strong regularisation by the geometry of the latent space, and it is also what makes the output interpretable, since the contributions then form a smooth field over the single-cell embedding that can be read off a UMAP.

**Grading keywords:** correct formula $h_0(t)\exp(\sum_c \beta(z_c)m(z_c)_b)$ (1.0); every symbol defined with shapes, including $\sum_c m=1$ and $z_c\in\mathbb{R}^{20}$ (1.0); covariate = cell abundance, coefficient = cell contribution, same inner product as standard Cox (1.0); smoothness in $z$ as regularisation against ~10,000 covariates with ~300 patients, plus interpretability as a field over the embedding (1.0).

</details>

**Q3. Identifiability (3 pts).** The authors state that the estimated contributions are only interpretable relative to one another. (a) Prove this from the partial likelihood. (2 pts) (b) What do they do about it, and what claim does it forbid you from making? (1 pt)

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Suppose every contribution is shifted by the same constant, $\beta'(z_c)=\beta(z_c)+\epsilon$. The linear predictor becomes $\eta'_b=\sum_c(\beta(z_c)+\epsilon)m(z_c)_b=\eta_b+\epsilon\sum_c m(z_c)_b$, and because the abundances are constrained to sum to one within each sample this equals $\eta_b+\epsilon$ for every sample. The Cox partial likelihood is a product of terms $\exp(\eta_b)/\sum_{b'\in R(t_b)}\exp(\eta_{b'})$; multiplying every linear predictor's exponential by the same factor $e^{\epsilon}$ multiplies each numerator and each denominator by $e^{\epsilon}$, so every term, and hence the whole partial likelihood, is unchanged. The data therefore contain no information about the additive level of $\beta$, only about differences between cells, and the same holds for the baseline hazard, which absorbs any such shift. In practice the authors remove the ambiguity by convention, shifting the estimated contributions so that the minimum is zero before plotting them. What this forbids is any absolute statement about a single cell: you may say that one cell's contribution is higher than another's, and you may compare populations, but you may not say that a given cell multiplies a patient's hazard by $e^{\beta}$, because that number changes if the arbitrary constant changes. The same caveat is why the spatial hazard map is divided by its mean before it is displayed.

**Grading keywords:** substitute $\beta+\epsilon$, use $\sum_c m=1$ to get $\eta_b+\epsilon$ (1.0); numerator and denominator both scale by $e^\epsilon$, partial likelihood invariant (1.0); shifted so minimum is zero for display, only relative comparisons are legitimate, no absolute hazard-ratio statement (1.0).

</details>

**Q4. Metrics (4 pts).** (a) Define the c-index and state its range and its interpretation. (1 pt) (b) The authors also report the Integrated Brier Score. What does it add that the c-index cannot give? (1 pt) (c) The 95% confidence intervals are obtained from 100 random splits, and in several cancers they cross 0.5. What does that mean, and what do the authors conclude from the fact that the baselines' intervals cross 0.5 in the same cancers? (1 pt) (d) Explain the permutation test on the contributions and say precisely what it measures. (1 pt)

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The concordance index is the proportion of comparable patient pairs that the model orders correctly, where a pair is comparable if censoring still allows us to say which of the two had the event first, and is concordant if the patient who had the event earlier was assigned the higher predicted risk. It ranges from zero to one, with 0.5 being the value expected from random ranking and 1 being perfect ranking, and it measures discrimination only. The Integrated Brier Score adds calibration: it is the squared error between the predicted survival probability and the observed status, with inverse probability of censoring weighting, averaged over a range of time points, so it penalises a model whose predicted probabilities are systematically wrong even when its ranking is good. Since the c-index is invariant to any monotone transformation of the risk score, a model can score well on it and still produce survival curves that are useless for a clinician, which is exactly the gap the Brier score closes. The confidence intervals come from refitting the whole pipeline on a hundred different train, validation and test partitions and taking the interval of the resulting test c-index; an interval that crosses 0.5 means the method is not demonstrably better than random on that cancer type, and the authors report several such cancers rather than hiding them. Because the baselines, including simple PCA on the bulk expression followed by a Cox model, also fail in those same cancers, the authors conclude that the limitation lies in the bulk data, which in those cohorts carry too little prognostic signal for any method to extract, rather than in scSurv specifically. The permutation test takes the estimated contributions of the cells belonging to one cluster and shuffles them among those cells, leaving every other quantity untouched, then recomputes the c-index and records the drop. Because the set of contributions within the cluster is unchanged and only their assignment to cells is destroyed, what the drop measures is how much the model's performance depends on the heterogeneity of contributions *within* that cluster, not on the importance of the cluster as a whole, which makes it a direct test of the paper's central claim that sub-cell-type resolution matters.

**Grading keywords:** c-index definition with comparable and concordant pairs, range 0.5–1, discrimination only (1.0); IBS = squared error on survival probabilities with IPCW, integrated over time, adds calibration, c-index invariant to monotone transforms (1.0); CI from 100 splits, crossing 0.5 = not better than random, baselines fail too, so the bulk data lack signal (1.0); shuffle contributions within a cluster, measures reliance on within-cluster heterogeneity, not cluster importance (1.0).

</details>

**Q5. Training design (3.5 pts).** (a) Describe the three stages of training, including the likelihood used at each one and the order in which parameters are frozen. (2 pts) (b) Give one advantage and two disadvantages of training them sequentially instead of jointly. (1.5 pts)

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The first stage fits a conditional variational autoencoder to the single-cell reference, conditioning on the patient of origin, with a Poisson likelihood on the counts whose mean is the cell's library size times a decoded, gene-simplex-valued profile, trained by maximising the evidence lower bound; this produces the twenty-dimensional latent states. The second stage freezes those parameters and fits the deconvolution: each bulk sample's counts are modelled with a negative binomial whose mean is a per-gene capture rate times the sum over reference cells of the decoded profile weighted by the cell's abundance in that sample, plus a per-gene offset, with the abundances constrained by a softmax to sum to one over cells and the capture rate and offset shared across samples so that they remain identifiable. The third stage freezes the deconvolution and fits the contribution network by maximising the Cox partial likelihood with Breslow or Efron handling of ties, using early stopping on the validation concordance index. The advantage of this sequential scheme is that each optimisation is well-posed and cheap on its own: the autoencoder sees only the reference, the deconvolution has a fixed expression basis to work against rather than chasing a moving target, and the survival stage fits a small network against a fixed design matrix, which is what makes a model with ten thousand effective covariates trainable at all. The first disadvantage is that errors propagate forward without any possibility of correction, so a systematic bias in the deconvolution becomes a confident and biologically plausible-looking contribution map, and no uncertainty from the earlier stages is carried into the survival estimates. The second is that the deconvolution is never informed by the survival signal, so the latent space and the abundances are optimised for reconstruction rather than for prognosis, and a cell state that matters clinically but contributes little to reconstruction may be poorly resolved precisely where it matters most.

**Grading keywords:** stage 1 cVAE conditioned on patient, Poisson, ELBO, $z\in\mathbb{R}^{20}$ (0.75); stage 2 NB deconvolution, capture rate and offset shared, softmax abundances summing to one, VAE frozen (0.75); stage 3 Cox partial likelihood, Breslow/Efron, early stopping on validation c-index, deconvolution frozen (0.5); advantage: each sub-problem well-posed and cheap, fixed basis (0.5); disadvantages: error propagation and no uncertainty, plus deconvolution blind to the survival task (1.0).

</details>

**Q6. Benchmark fairness (4 pts).** (a) Which methods was scSurv compared against, and how do they split into groups? (1 pt) (b) In the simulation, the baselines beat scSurv on proportions when given the same cell-type labels used to generate the data, and lose when given different labels. Is this comparison fair? Give one argument on each side. (1.5 pts) (c) Propose an experiment that would make the evaluation more convincing, and state which shortcoming it addresses. (1.5 pts)

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The comparators fall into two groups. The first is the conventional two-step pipeline: a cell-type deconvolution method applied to the bulk data, whose output proportions are then used as covariates in a standard Cox model fitted with lifelines. The second is a reference-free bulk baseline: principal component analysis of the bulk expression followed by a penalised Cox model, with a penalizer of 0.01. The first group isolates the contribution of resolving cells rather than cell types; the second asks whether any cellular decomposition is needed at all, or whether the bulk expression already contains whatever prognostic signal exists. The simulation comparison is fair in the sense that both label settings are realistic and the authors report both rather than only the favourable one: in practice an analyst does choose an annotation, and sometimes it matches the biology that drives outcome and sometimes it does not, so showing performance under both is more informative than showing either alone. It is unfair in the sense that what is being varied is the quality of the baselines' input rather than anything about the methods: the baseline is handed the generating labels in one setting and mismatched labels in the other, while scSurv never uses labels, so the experiment measures label sensitivity rather than deconvolution quality, and the setting in which scSurv wins is the setting in which its competitor has been handicapped. A further problem is that the hazard is simulated at the cluster level, which means the simulation never tests the within-cluster heterogeneity that the method exists to capture. A more convincing experiment would simulate the hazard as a smooth function of the latent state *within* clusters, so that two subsets of the same annotated cell type carry opposite contributions, and then compare scSurv against the two-step pipeline given the best available annotation; this directly tests the paper's central claim instead of its competitor's label sensitivity. In addition, the deconvolved abundances should be validated against an external ground truth in real data, for example on bulk samples with matched flow-cytometry or matched single-cell profiling of the same tumour, since in the real cohorts the abundances are an entirely unvalidated intermediate on which every downstream claim rests.

**Grading keywords:** two groups named, deconvolution + Cox in lifelines, and bulk PCA + CoxPHFitter with penalizer 0.01, with what each isolates (1.0); fair because both label regimes are realistic and both are reported (0.5); unfair because the varied quantity is the baseline's input, so it measures label sensitivity, and the hazard is simulated at cluster level (1.0); proposed experiment: within-cluster opposing contributions tests the actual claim (1.0); external validation of abundances against FACS or matched single-cell data (0.5).

</details>

**Q7. The spatial extension (3 pts).** (a) How is the spatial hazard of a Visium spot computed, and why is the same machinery able to handle spots and bulk samples? (1.5 pts) (b) Why is the map divided by its mean before display, and what does that tell you about what the map can and cannot say? (1.5 pts)

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A Visium spot is treated exactly as a very small bulk sample: its counts are explained by the same negative binomial mixture over the reference cells, giving per-spot abundances, and the spot's hazard is then the same linear predictor, $\eta_s=\sum_c\beta(z_c)m_{\text{spot}}(z_c)_s$, with the contributions carried over unchanged from the Cox model fitted on the bulk cohort. The machinery transfers because nothing in the deconvolution stage assumes that a mixture contains many cells; it assumes only that an observed expression profile is a weighted sum of reference-cell profiles with weights summing to one, which is as true of a spot containing a handful of cells as of a biopsy containing millions. The map is divided by its mean because the contributions are identified only up to an additive constant, so the absolute level of $\eta_s$ is arbitrary and only the variation across spots is meaningful; dividing by the mean removes the arbitrary level and leaves a relative risk surface, and the authors additionally clip the extreme 2.5% tails so that outlier spots do not dominate the colour scale. What this means is that the map can legitimately say which regions of the tissue are at higher risk relative to the rest of that section, and can be read alongside the H&E image to identify the cell populations in those regions, but it cannot say that a region carries a particular absolute hazard, and because the contributions were learned from a different cohort entirely, the map is a projection of a population-level model onto one tissue section rather than a prediction about that patient.

**Grading keywords:** spot treated as a small mixture, same NB deconvolution, $\eta_s=\sum_c\beta(z_c)m_{\text{spot}}(z_c)_s$, contributions carried over (1.0); mixture model is agnostic to how many cells are in a mixture (0.5); division by the mean removes the unidentifiable additive constant, clipping of extremes (0.75); relative risk only, and it is a projection of a cohort-level model onto one section (0.75).

</details>

**Q8. Limitations (3 pts).** Name three limitations of scSurv — at least one not stated by the authors — and explain for each which specific claim of the paper it weakens.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The first limitation, acknowledged by the authors, is dependence on the single-cell reference: a cell state absent from the reference cannot be assigned an abundance or a contribution, so its signal is forced onto whichever reference cells resemble it most. Because the reference typically comes from different patients and often a different study than the bulk cohort, this weakens every claim of the form "population X drives prognosis", since the populations available to the model were fixed before the survival data were seen. The second, also acknowledged, is the requirement of roughly three hundred patients with enough events; this weakens the generality claim, because it rules out exactly the rare cancers and small cohorts where single-cell resolution would be most valuable. The third, which the authors do not raise, is that the proportional hazards assumption is never tested: no Schoenfeld residual check and no time-varying coefficient is reported, yet immune-mediated effects on survival are a textbook case of hazard ratios that change with time, and if proportionality fails the estimated contributions are a time-averaged artefact rather than a stable property of a cell state. A fourth, also unstated, is that "single-cell resolution" describes the model and not the data: the bulk sample contains no per-cell information, so the resolution is produced by the reference together with the smoothness of the contribution and abundance networks in the latent space, which guarantees by construction that two cells with nearly identical latent states receive nearly identical contributions whether or not the data support that. Finally, the deconvolved abundances are validated against ground truth only in simulation, so in every real analysis they are an unverified intermediate quantity on which all the biological conclusions depend.

**Grading keywords:** reference dependence, states absent from the reference, reference from other patients, weakens population-level claims (1.0); cohort size and event count, weakens generality to rare cancers (0.5); proportional hazards never tested, with a concrete reason it is likely violated (0.75); resolution is a property of the model's smoothness, not of the data, or unvalidated abundances in real data (0.75).

</details>

**Q9. Design (3 pts).** You have a single-cell atlas of a tumour type with 40 patients and no follow-up, and a bulk cohort of 500 patients with survival. You want to know whether a particular macrophage subpopulation is prognostic. Describe how you would use scSurv, what you would check before believing the answer, and what independent evidence would convince you.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** I would use the atlas as the reference and the bulk cohort as the outcome data, subsampling the atlas to the order of ten thousand cells while making sure the macrophage subpopulation of interest is represented in proportion to its real abundance rather than being lost to subsampling, and conditioning the variational autoencoder on the patient of origin so that donor effects do not enter the latent space. After fitting the three stages I would read off the contributions of the cells in that subpopulation and compare them with the contributions of the other macrophage states, remembering that only differences are interpretable, and I would run the permutation test on the macrophage cluster to see whether the within-cluster spread of contributions actually carries predictive weight. Before believing any of it I would check several things. First, whether the model discriminates at all in this cohort: the test concordance index over a hundred random splits must have a confidence interval above 0.5, and the integrated Brier score should be reported alongside it, because a model that does not predict survival cannot be used to attribute survival to a cell type. Second, stability: whether the sign and the ranking of the subpopulation's contribution survive different random seeds, different subsamples of the reference, and a reference built from a disjoint set of donors, since a conclusion that depends on which forty patients were profiled is not a conclusion about the biology. Third, whether the deconvolved abundance of that subpopulation across bulk samples agrees with an independent estimate, for example a marker-gene signature score or a conventional deconvolution method, because the contribution is multiplied by an abundance that nothing in the real data has validated. Fourth, whether the proportional hazards assumption holds for the resulting risk score, using Schoenfeld residuals. The independent evidence that would convince me is of three kinds: replication of the sign of the association in a second, independent bulk cohort with the same pipeline; a conventional analysis showing that a marker-gene signature for that subpopulation stratifies survival in both cohorts, which is cruder but does not depend on the model at all; and ideally an experimental or clinical observation, such as outcome differences in patients treated with a therapy that depletes or reprograms that population, since everything the model offers is associational.

**Grading keywords:** reference and cohort assigned correctly, subsampling with the population preserved, conditioning on donor (0.75); read contributions as differences, permutation test on the cluster (0.5); check discrimination with c-index CI and IBS before attributing anything (0.5); stability across seeds, subsamples and disjoint donor references (0.5); independent check of the abundance, and PH check (0.25); independent cohort replication, model-free signature analysis, and a perturbational or clinical observation (0.5).

</details>

---

## Sources

- Mizukoshi, C. *et al.* "scSurv: a deep generative model for single-cell survival analysis." *Bioinformatics* 42(1), btaf671 (2026), and its supplementary material (Supplementary Figs. S1–S5).
- Kojima, Y. *et al.*, **DeepCOLOR**, for the single-cell-resolution mapping architecture that stage 2 follows.
- Cox, D. R. (1972) for the partial likelihood; `lifelines` for the c-index and the baseline Cox fits.
- ML4G lecture 12 (survival analysis) for hazard, censoring, partial likelihood, c-index and the Brier score; lecture 6 for deconvolution.

# scVI: Deep Generative Modelling for Single-Cell Transcriptomics

**Paper:** Lopez, R., Regier, J., Cole, M. B., Jordan, M. I. & Yosef, N. "Deep generative modeling for single-cell transcriptomics." *Nature Methods* 15, 1053–1058 (2018). [doi:10.1038/s41592-018-0229-2](https://doi.org/10.1038/s41592-018-0229-2)
**Lecture link:** L7–L8, paper presentation 6. Baseline in nearly every later paper (scGPT, zero-shot scFM evaluation, SpatialGlue's totalVI/MultiVI cousins).
**Keywords:** variational autoencoder, VAE, conditional VAE, zero-inflated negative binomial, ZINB, library size, batch correction, ELBO, KL divergence, latent space, imputation, differential expression, Bayes factor, scalability

**See also:** [MrVI](papers/mrvi.md) — the cohort-level extension: two latent spaces, so the sample becomes a variable of interest rather than a nuisance to remove.


> **TL;DR.** scVI is a **conditional VAE** with a **ZINB likelihood**. Each cell has a latent state $z$ (≈10-d) and a latent library size $\ell$, conditioned on its batch $s$. The decoder outputs gene-wise ZINB parameters. One model handles normalisation, **batch correction**, visualisation, clustering, imputation and **differential expression** (Bayes factors), and scales to >1M cells via minibatch stochastic variational inference.

## 1. Generative model

$$
z_n\sim\mathcal N(0,I),\quad \ell_n\sim \text{LogNormal}(\mu_\ell,\sigma_\ell^2)
$$
$$
\rho_n = f_w(z_n, s_n)\ \ (\text{softmax over genes}),\quad
x_{ng}\sim \text{ZINB}\big(\mu=\ell_n\rho_{ng},\ \theta_g,\ \pi_{ng}=f_h(z_n,s_n)\big)
$$

- $\rho$: normalised expression (fractions); $\ell\rho$: expected counts.
- $\theta_g$: gene-specific inverse dispersion (overdispersion).
- $\pi$: dropout probability (zero-inflation).
- Batch $s$ enters the **decoder**, so $z$ is encouraged to be batch-free.

## 2. Inference and loss

Encoders $q(z\mid x,s)$ and $q(\ell\mid x,s)$ (neural networks, Gaussian). Maximise the **ELBO**:
$$
\mathcal L = \mathbb E_{q}\big[\log p(x\mid z,\ell,s)\big] - \text{KL}\big(q(z\mid x,s)\,\Vert\, p(z)\big) - \text{KL}\big(q(\ell\mid x,s)\,\Vert\, p(\ell)\big)
$$
Reconstruction = ZINB log-likelihood on raw counts (no log transform). The KL terms regularise the latent space toward the prior.

⚖️ **Why ZINB on raw counts?** Counts are discrete and overdispersed (variance > mean), and zeros come from both biology and capture. Modelling counts directly avoids arbitrary log(x+1) choices and lets library size be explicit. Trade-off: zero-inflation may be unnecessary for UMI data, where NB alone often suffices.

## 3. Inputs → outputs

| | Content |
|---|---|
| Input | Raw UMI counts (cells × genes, often HVGs) + batch labels |
| Output | Latent $z$ (embedding for clustering/UMAP), denoised $\rho$, imputed means, DE Bayes factors, batch-corrected expression |

## 4. Evaluation

- **Datasets:** CORTEX (3k), PBMC, RETINA, HEMATO, BRAIN-LARGE (1.3M cells) and others.
- **Baselines:** factor analysis, ZIFA, ZINB-WaVE, SIMLR, DCA/MAGIC-style imputers, ComBat, MNN (batch).
- **Metrics:** held-out log-likelihood; **imputation**: corrupt 10% of non-zero entries, measure median L1 error on them; **clustering**: ASW, ARI, NMI; **batch mixing**: entropy of batch mixing in kNN neighbourhoods; **DE**: AUROC vs bulk-derived references; runtime scaling.

## 5. Limitations

- Unsupervised VAEs can **over-correct** (merge biology aligned with batch) or under-correct; batch and biology are not identifiable when confounded.
- The latent space is not directly interpretable (vs linear scVI variants / LDVAE).
- Needs retraining per dataset (or scArches-style transfer).
- Hyperparameters (latent dim, layers) matter.

## 6. Exam-style questions

**Q1 (2 pts).** Write the scVI loss and explain each term.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** ELBO = E_q[log ZINB(x | ℓρ(z,s), θ, π)] − KL(q(z|x,s)‖N(0,I)) − KL(q(ℓ|x,s)‖LogNormal). Reconstruction keeps the latent informative about counts; KL regularises toward the prior (smooth, generative latent). Batch is conditioned in the decoder to remove it from $z$. **Keywords:** ZINB reconstruction (0.75), KL terms (0.75), batch conditioning (0.5).

</details>

**Q2 (1 pt).** Why does conditioning the decoder on batch help batch correction?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The decoder can explain batch-specific shifts using $s$, so the encoder doesn't need to store batch information in $z$. The KL pressure removes redundant information, making $z$ more batch-invariant. **Keywords:** decoder explains batch (0.5), z batch-free (0.5).

</details>

**Q3.** How does scVI remove dropout and what distribution does it use for the counts?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** scVI does not remove dropout by filling in values as a preprocessing step; instead it models it explicitly inside a generative model of the raw counts. The likelihood is a zero-inflated negative binomial, in which the negative binomial component captures the overdispersed counts, with a gene-specific inverse dispersion parameter, and the zero-inflation component gives an extra probability of observing a zero that is predicted from the cell's latent state and batch. Denoised or imputed expression is then obtained as the model's expected expression for a cell, namely the normalised rate multiplied by library size, which is a posterior quantity rather than an edited data matrix, so the raw counts are never overwritten and downstream uncertainty remains available.

**Grading keywords:** zero-inflated negative binomial on raw counts (0.75); NB for overdispersion with gene-specific dispersion, zero-inflation predicted from latent state and batch (0.5); imputation as expected expression, not data editing (0.5).

</details>

**Q4.** Why is the library size modelled as a latent variable rather than divided out beforehand?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Dividing counts by the observed total and treating the result as data discards the information that a cell with few counts carries less evidence than a cell with many, so all cells are treated as equally reliable, and it also converts integer counts into continuous values whose noise structure no longer matches any simple distribution. scVI instead keeps the raw counts as the observed data and introduces a latent library-size variable with a log-normal prior, inferred per cell, which multiplies a normalised expression rate to give the expected counts. The consequence is that shallowly sequenced cells automatically receive wider posteriors rather than noisy point estimates, that the count likelihood remains well specified, and that library size is explicitly separated from biological state so it does not leak into the latent representation.

**Grading keywords:** division discards evidence weighting and breaks the count noise model (0.75); latent library size with log-normal prior multiplying a normalised rate (0.5); shallow cells get appropriate uncertainty, size separated from biology (0.75).

</details>

**Q5.** How does scVI perform differential expression, and how does that differ from a t-test on normalised data?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** scVI samples from the posterior over the latent variables for cells in each of the two groups, maps those samples through the decoder to obtain posterior samples of the normalised expression rate of each gene in each group, and then estimates the probability that the rate differs by more than a chosen threshold, summarising the comparison as a Bayes factor between the hypotheses of differential and non-differential expression. This differs from a t-test on normalised data in three ways: it operates on a model of raw counts so it respects the count noise structure and the varying evidence contributed by cells of different depth, it conditions on batch so the comparison is not confounded by it, and it reports a posterior probability of an effect exceeding a biologically chosen size rather than a p-value against a point null, which avoids declaring vanishingly small but statistically detectable differences significant simply because there are many cells.

**Grading keywords:** posterior sampling of latent variables, decode to rates, Bayes factor for a threshold effect (0.75); respects count noise and depth, conditions on batch (0.5); effect-size-based posterior rather than p-value against a point null (0.5).

</details>

**Q6.** Why can a conditional VAE over-correct batch, and how would you detect it?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The latent variable is pushed toward the prior by the Kullback-Leibler term while the decoder is given the batch label, so any variation the decoder can explain using the batch label is cheaper to represent there than in the latent space; if a cell type is present in only some batches, the difference between those batches is partly biological, and the model can nonetheless absorb it into the batch effect, merging distinct populations. Detection requires metrics on both sides of the trade-off rather than mixing alone: a high integration local inverse Simpson index for batches together with a cell-type index that rises above one, or a drop in adjusted Rand index and normalised mutual information against known labels, indicates that mixing was bought with biology. Practical checks are to confirm that known marker genes still separate the populations in the latent space, to hold out a cell type present in a single batch and verify that it remains distinct, and to compare against a model trained without batch conditioning so that the cost of correction is visible.

**Grading keywords:** KL pressure plus batch-conditioned decoder makes it cheap to absorb variation as batch (0.75); unequal composition makes batch and biology partly confounded (0.5); report both mixing and conservation metrics, marker checks, single-batch cell-type holdout (0.75).

</details>

**Q7.** State scVI's generative model in full and name each component's role.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A cell's latent biological state is drawn from a standard normal prior and its latent library size from a log-normal prior whose parameters are set per batch. A neural network takes the latent state together with the batch label and produces, through a softmax over genes, a normalised expression rate, so the rates form a composition summing to one; multiplying that rate by the library size gives the expected counts for each gene. The observed count for a gene is then drawn from a zero-inflated negative binomial whose mean is that expected count, whose inverse dispersion is a gene-specific learned parameter, and whose zero-inflation probability is produced by a second network from the latent state and batch. The roles are therefore: the latent state carries the biology that downstream analysis uses, the library size absorbs sequencing depth, the batch label gives the decoder a way to explain technical differences so they need not enter the latent state, the softmax enforces that only relative composition is biological, the negative binomial captures overdispersion, and the zero-inflation captures excess zeros beyond what the count model predicts.

**Grading keywords:** priors on latent state and library size (0.5); decoder with softmax giving rates, multiplied by library size (0.5); ZINB with gene-specific dispersion and predicted dropout (0.5); correct role for each component (0.5).

</details>

**Q8.** Is zero-inflation necessary for UMI data? Discuss.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** For data with unique molecular identifiers the case for zero-inflation is much weaker than for earlier read-based protocols, because unique molecular identifiers remove amplification duplicates and the remaining zeros are largely explained by sampling: a gene expressed at a low rate in a cell sequenced to modest depth will often be observed zero times, and a negative binomial already predicts exactly that. Several analyses have accordingly reported that a plain negative binomial fits droplet-based unique molecular identifier data about as well as a zero-inflated one, and that the inflation parameter is estimated near zero for most genes, so including it adds parameters and can even hurt by absorbing genuine biological absence. The counter-argument is that zero-inflation is harmless when unnecessary, since it collapses to the negative binomial, and remains useful for protocols or features where true technical dropout exists. The practical answer is to fit both and compare held-out likelihood for the dataset at hand rather than assuming.

**Grading keywords:** UMIs remove amplification, sampling alone explains zeros and NB predicts them (0.75); evidence that NB fits droplet UMI data comparably, inflation near zero (0.5); collapses harmlessly, still useful elsewhere, decide by held-out likelihood (0.75).

</details>

**Q9.** A collaborator runs MAGIC and then scVI on the same data. What is wrong and what should they do?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The two are alternative treatments of the same problem and must not be composed. MAGIC replaces each cell's expression by a diffusion-weighted average over its neighbours, which produces dense, continuous, strongly correlated values; feeding those into scVI breaks every assumption of its likelihood, because the input is no longer integer counts, the library size no longer means sequencing depth, the overdispersion and excess zeros that the zero-inflated negative binomial is designed to model have been smoothed away, and neighbouring cells are no longer independent observations, so the inferred posterior and any Bayes factors from it are meaningless. The correct procedure is to give scVI the raw unique-molecular-identifier counts with batch labels and to use its own denoised expectation if denoising is wanted, since scVI already performs imputation as a posterior quantity; if MAGIC output is wanted for visualisation of a gene-by-gene trend, it should be produced separately from the raw data and never used as input to a count model or for differential expression.

**Grading keywords:** MAGIC output is not counts, library size and noise structure destroyed (0.75); smoothing induces dependence between cells, invalidating inference and Bayes factors (0.5); feed raw counts to scVI and use its own denoised expectation, keep MAGIC for visualisation only (0.75).

</details>

# scVI: Deep Generative Modelling for Single-Cell Transcriptomics

**Paper:** Lopez, R., Regier, J., Cole, M. B., Jordan, M. I. & Yosef, N. "Deep generative modeling for single-cell transcriptomics." *Nature Methods* 15, 1053–1058 (2018). [doi:10.1038/s41592-018-0229-2](https://doi.org/10.1038/s41592-018-0229-2)
**Lecture link:** L7–L8, paper presentation 6. Baseline in nearly every later paper (scGPT, zero-shot scFM evaluation, SpatialGlue's totalVI/MultiVI cousins).
**Keywords:** variational autoencoder, VAE, conditional VAE, zero-inflated negative binomial, ZINB, library size, batch correction, ELBO, KL divergence, latent space, imputation, differential expression, Bayes factor, scalability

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

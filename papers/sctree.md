# scTree: Cellular Hierarchies with Batch Correction Built In

**Paper:** Vandenhirtz, M., Barkmann, F., Manduchi, L., Vogt, J. E. & Boeva, V. "scTree: Discovering Cellular Hierarchies in the Presence of Batch Effects in scRNA-seq Data." ICML 2024 workshop / [arXiv:2406.19300](https://arxiv.org/abs/2406.19300). Built on **TreeVAE** (Manduchi *et al.*, NeurIPS 2023).
**Lecture link:** L8 (clustering and batch correction); compare [scVI](papers/scvi.md), [Harmony](papers/harmony.md).
**Keywords:** TreeVAE, tree variational autoencoder, hierarchical clustering, binary tree, latent variables, batch effects, end-to-end, two-step pipeline, dendrogram, cell hierarchy, ELBO

> **TL;DR.** The usual workflow is two steps: integrate and reduce dimensions (e.g. scVI), then cluster at several resolutions. scTree instead learns **hierarchical clustering and batch correction jointly**, by extending **TreeVAE** to scRNA-seq. The model is a VAE whose latent variables are arranged in a **binary tree whose structure is learned during training**; each cell follows a probabilistic root-to-leaf path, so leaves are clusters and internal nodes capture their hierarchy. Batch covariates are built into the model, so the discovered hierarchy is not driven by batch.

## 1. Model

- **TreeVAE:** a probabilistic binary tree $\mathcal T$; each node $i$ has an embedding $z_i$. The root embedding is sampled from a standard Gaussian; small MLPs ("routers") give the probability of going left or right at each node; the generative path down the tree produces a leaf-specific decoder.
- **Inference** mirrors the tree. Training maximises an ELBO summed over paths, weighted by path probabilities; the tree **grows** during training by splitting leaves.
- **scTree additions:** a count-based likelihood suited to scRNA-seq and **batch conditioning** in the decoder (as in scVI), so batch variation is explained outside the tree structure.

⚖️ **Why joint?** In a two-step pipeline, clustering inherits whatever the integration step got wrong, and the hierarchy is imposed afterwards (e.g. Leiden at multiple resolutions is not a consistent tree). Learning the tree end-to-end gives a single consistent hierarchy with uncertainty over paths. The cost is a more complex model with more hyperparameters, and trees are restricted to binary splits.

## 2. Evaluation

Seven scRNA-seq datasets; compared with established baselines (VAE/scVI embeddings + hierarchical or Leiden clustering, and TreeVAE without batch handling). Metrics: clustering accuracy, NMI/ARI-type scores, plus inspection of the learned hierarchy for biological plausibility (e.g. immune lineage structure).

## 3. Exam-style question

**Q1 (2 pts).** What does scTree gain by integrating batch correction into clustering, and what is the structural limitation of a TreeVAE?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** In the standard two-step pipeline, batch correction and dimensionality reduction are performed first and clustering is applied to the resulting embedding, so any residual batch structure is interpreted as biological signal and the hierarchy is constructed post hoc rather than learned. scTree learns the latent hierarchy and the batch-conditioned generative model jointly, so batch variation is explained by the batch covariate in the decoder while the tree captures biological structure, and the resulting hierarchy is a single consistent model with probabilistic assignments of cells to paths. Its structural limitation is that the latent hierarchy is a binary tree, so cell populations that are better described by continuous gradients or by more than two subdivisions at one level are forced into a sequence of binary splits.

**Grading keywords:** two-step inherits batch errors, post hoc hierarchy (0.75); joint learning with batch in decoder (0.5); binary-tree restriction / continuous structure (0.75).

</details>

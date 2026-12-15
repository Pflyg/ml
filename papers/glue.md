# GLUE: Graph-Linked Unified Embedding for Unpaired Multi-omics

**Paper:** Cao, Z.-J. & Gao, G. "Multi-omics single-cell data integration and regulatory inference with graph-linked embedding." *Nature Biotechnology* 40, 1458–1466 (2022). [doi:10.1038/s41587-022-01284-4](https://doi.org/10.1038/s41587-022-01284-4) · [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC9546775)
**Lecture link:** L11, after-lecture paper. Direct ancestor of SpatialGlue (the name!).
**Keywords:** unpaired integration, guidance graph, prior knowledge, variational graph autoencoder, feature embeddings, linear decoder, negative binomial, adversarial alignment, discriminator, weighted adversarial alignment, cell-type proportions, integration consistency score, metacells, FOSCTTM, scRNA-seq, scATAC-seq, snmC-seq, regulatory inference, triple-omics

> **TL;DR.** Unpaired omics layers (RNA, ATAC, methylation) have **different feature spaces**. GLUE encodes prior regulatory knowledge as a **guidance graph** over features (genes, peaks, methylation features). A graph VAE learns **feature embeddings** $v$, which act as the weights of **linear decoders** for each layer's autoencoder. All layers therefore share a cell embedding $u$ with a consistent "semantic" orientation. An **adversarial discriminator** aligns the cell embeddings across layers.

## 1. Guidance graph

- **Vertices:** features of all layers (genes, ATAC peaks, gene-body methylation).
- **Edges:** signed (+1/−1) and weighted (0, 1], with self-loops. Standard RNA–ATAC: connect a peak to a gene if it overlaps the gene body or promoter (positive). Long-range variant: peaks within 150 kb, weighted by a power-law distance decay. **Methylation → genes: negative edges** (gene-body mCH/mCG anticorrelates with expression).
- Robust: GLUE changed least when up to 90% of edges were randomly corrupted.

## 2. Model

| Component | Function |
|---|---|
| Data encoder per layer $k$ | $q(u\mid x_k)$: cell embedding $u$ (shared latent space) |
| Graph encoder (GCN, VGAE) | Feature embeddings $v_i$ from the guidance graph |
| Data decoder (linear) | $p(x_{ki}\mid u, v_i)$ via **inner product $u^\top v_i$** → softmax × library size → NB (RNA, ATAC) or zero-inflated log-normal (methylation) |
| Graph decoder | $p(\text{edge}_{ij}) = \sigma(s_{ij}\, v_i^\top v_j)$ with negative sampling |
| Discriminator $D$ | Predicts which layer a cell embedding came from; encoders try to fool it |

**Loss** = Σ data reconstruction (ELBO per layer) + λ_G · graph ELBO − λ_D · discriminator loss (adversarial, minimax).

**Assumption behind shared $u$:** the same cell state yields related profiles in all layers, linked through the guidance graph (a gene's expression relates to the accessibility of its linked peaks *in the same direction*, every cell type). **Where it fails:** poised/primed chromatin (accessible but not yet transcribed, e.g. bivalent promoters in progenitors), enhancers acting on distant non-adjacent genes, repressive accessible elements, or time lags between chromatin opening and transcription during differentiation.

## 3. Weighted adversarial alignment

- An unweighted discriminator minimises a (generalised) **Jensen–Shannon divergence between the marginal distributions** of embeddings from each layer.
- If **cell-type proportions differ** between layers (e.g. 30% vs 5% of type X), perfectly matching marginals forces mass from abundant types onto other types, so it **actively causes misalignment**.
- **Fix:** **reweight cells** in the adversarial loss so that cluster or cell-type proportions are balanced across layers (weights estimated iteratively from preliminary clustering of the joint embedding). The divergence is then computed between reweighted distributions.

## 4. Evaluation

- **Datasets:** paired (SNARE-seq, SHARE-seq, 10x Multiome) **used as unpaired** (so the true pairing is available for evaluation), plus unpaired atlases (nephron, MOp triple-omics).
- **Metrics:** **FOSCTTM** (fraction of samples closer than the true match; alignment error); bio-conservation (mean average precision, cell-type ASW, neighbour conservation) and omics mixing (Seurat alignment score, omics-layer ASW, graph connectivity); overall = 0.6 × bio + 0.4 × mixing.
- **Baselines:** Seurat v3, LIGER / online iNMF, bindSC, Harmony, UnionCom, Pamona, MMD-MA, etc.
- **Results:** best overall accuracy and robustness; scales to millions of cells (human fetal atlas).

## 5. Integration consistency score and metacells

- **Metacells:** aggregate many similar cells (k-means clusters in the joint embedding) into pseudo-bulk units to reduce sparsity. Each metacell has RNA from RNA cells and ATAC from ATAC cells assigned to it.
- **Consistency score:** correlation between expression and gene activity (from linked peaks) across metacells. Integrated layers should show positive correlation for guidance-graph-linked pairs; near 0 suggests inconsistent or failed integration (e.g. unrelated tissues).
- **Limitations of regulatory conclusions from metacell correlations:** correlation ≠ causation; metacells mix different cells (no true paired measurement); aggregation inflates correlation (Simpson-type artefacts); confounding by cell type means co-variation across types ≠ regulation within a type; circularity, since the graph prior was used in integration.

> ⚠️ *The reweighting procedure and the exact consistency-score formula are summarised from the Methods. Re-check the Methods section and Extended Data before quoting equations in the exam.*

## 6. Limitations (authors)

Linear decoders limit capacity; performance drops below ~1,000 cells; imputed values may contain artefacts; the guidance graph is multipartite only (no feature–feature edges within a layer).

## 7. Exam-style questions

**Q1 (2 pts).** Explain why an unweighted discriminator misaligns when proportions differ, and the fix.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The discriminator objective drives the *marginal* embedding distributions to match (JS divergence). With different cell-type proportions, matching marginals requires mapping some cells of abundant types onto other types' regions: wrong correspondence. Fix: reweight cells to balance cluster/cell-type proportions across layers (iteratively estimated), then align. **Keywords:** marginal matching (0.75), proportions → forced mismatch (0.75), reweighting (0.5).

</details>

**Q2 (1.5 pts).** How is the guidance graph built for RNA + ATAC + methylation?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Nodes = genes, peaks, methylation features. Positive edges peak → gene if the peak overlaps the gene body or promoter (optionally distance-weighted within 150 kb). Negative edges methylation → gene. Weights in (0,1], self-loops. **Keywords:** nodes (0.25), peak–gene rule (0.5), signed methylation edges (0.5), weights (0.25).

</details>

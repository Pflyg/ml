# GLUE: Graph-Linked Unified Embedding for Multi-omics Integration

**Paper:** Cao, Z.-J. & Gao, G. "Multi-omics single-cell data integration and regulatory inference with graph-linked embedding." *Nature Biotechnology* 40, 1458–1466 (2022). [doi:10.1038/s41587-022-01284-4](https://doi.org/10.1038/s41587-022-01284-4) — check the Methods before quoting exact hyperparameters.
**Lecture link:** L9 (multi-omic integration). Compare [Seurat WNN](papers/seurat-wnn.md) (paired data, no graph) and [scVI](papers/scvi.md) (single modality, same VAE machinery).
**Keywords:** unpaired integration, diagonal integration, guidance graph, prior knowledge, variational autoencoder, modality-specific encoder, modality-specific decoder, ZINB, Bernoulli, adversarial discriminator, graph variational autoencoder, feature embedding, regulatory inference, triple-omics, FOSCTTM, cell-type transfer, Seurat v3 anchors, LIGER, scMoMaT

**Recent (2025–26):** [single-cell epigenome foundation models](papers/scatac-foundation-models.md).


> **🧭 EXAM USE.** GLUE is *the* unpaired multi-omic integration method. The exam hook is the **guidance graph**: why unpaired integration is impossible without prior knowledge, how the graph supplies it, and that the graph is itself learned and therefore gives regulatory inference for free.

---

## 1. The problem: diagonal integration

| Setting | Shared cells? | Shared features? | Example |
|---|---|---|---|
| **Horizontal** | No | Yes | Two scRNA-seq batches |
| **Vertical** | Yes | No | 10x Multiome: RNA + ATAC in the same nucleus |
| **Diagonal (GLUE's problem)** | **No** | **No** | scRNA-seq of one sample, scATAC-seq of a different sample |

Diagonal is the hard case and also the common one, because most published datasets measure one modality per cell. The features are not merely different names for the same things: RNA gives ~20,000 genes with counts, ATAC gives ~100,000+ peaks with near-binary accessibility, methylation gives per-region ratios. There is no column correspondence to align on.

**The impossibility argument.** With no shared cells and no shared features, the two datasets are two point clouds in two unrelated spaces. Any invertible map between them is as good as any other as far as the data are concerned, so alignment is **unidentifiable**; a method that nevertheless produces an alignment has smuggled in an assumption. Methods that assume the two datasets have matching cell-type proportions are smuggling in exactly that, and they fail when the proportions differ. GLUE's response is to make the assumption **explicit, biological and modifiable**.

## 2. The guidance graph

A knowledge graph over **features**, not cells:

- **Nodes:** every feature of every modality — genes, ATAC peaks, methylation regions.
- **Edges:** prior regulatory relations. A peak is linked to a gene if it lies in or near the gene body or promoter (genomic-distance rule); edges carry a **sign** (positive for accessibility-promotes-expression, negative for methylation-suppresses-expression) and a **weight**.
- **Self-loops** so every feature has at least one edge.

⚖️ **Why a feature graph and not a cell graph?** Features are the only thing the two modalities share any knowledge about. A link saying "this peak probably regulates this gene" is exactly the missing column correspondence, stated as soft prior knowledge rather than as a hard identity. Converting ATAC to "gene activity scores" by summing peaks near genes — the Seurat/LIGER route — is the hard-coded, unweighted, unsigned, unlearnable special case of this idea; GLUE instead keeps the peaks and **learns** how much each link matters.

## 3. Architecture

Three coupled pieces:

**(a) Modality-specific VAEs.** Each modality $m$ has its own encoder $q_m(u \mid x)$ and decoder, mapping cells into a **shared** low-dimensional space $u$. Decoder likelihoods match the data type:

| Modality | Likelihood | Why |
|---|---|---|
| RNA | **Negative binomial / ZINB** | Overdispersed counts, excess zeros |
| ATAC | **Bernoulli** | Essentially binary accessibility per peak |
| Methylation | Normal on ratios | Bounded continuous |

Crucially, the decoder for modality $m$ reconstructs feature $j$ using the **inner product of the cell embedding with that feature's embedding** $v_j$:
$$
\text{logit or mean of } x_{ij} \;\propto\; u_i^{\top} v_j
$$
This is the join: cells and features live in the **same** space.

**(b) Graph VAE.** A separate variational autoencoder over the guidance graph produces the feature embeddings $v_j$, trained to reconstruct the graph's edges (an edge between $j$ and $k$ should be predictable from $v_j^\top v_k$ with the right sign). So the prior knowledge enters by constraining where feature embeddings sit, which in turn constrains where cell embeddings sit through the decoders.

**(c) Adversarial discriminator.** A classifier tries to predict a cell's modality from its embedding $u$; the encoders are trained to defeat it. This removes the residual modality signal that the reconstruction objective alone would leave, because each modality's reconstruction only ever needs its own cells.

**Total objective** (schematically): data reconstruction for every modality + graph reconstruction + KL terms + adversarial modality-alignment term, with weights balancing them.

🧮 **Why both the graph and the adversary are needed.** The adversary alone would align the modalities, but *arbitrarily* — it is satisfied by any mixing, including one that maps T cells onto monocytes. The graph alone gives correspondence but no pressure to actually overlap the clouds. Together: the graph says *which* alignment is biologically plausible, the adversary says *that* an alignment must happen.

## 4. Regulatory inference, for free

Because the graph is a **variational** autoencoder, the posterior edge weights differ from the prior ones: training updates them against the expression and accessibility data. A peak–gene edge that the data support is strengthened; one it contradicts is weakened. Reading out the posterior therefore yields **data-refined cis-regulatory predictions**, validated in the paper against Hi-C contacts, eQTL associations and ChIP-seq. This is the paper's second contribution and a favourite exam question: the prior graph is a hypothesis, the posterior graph is an inference.

## 5. Evaluation

| Axis | How |
|---|---|
| Alignment accuracy | **FOSCTTM** (fraction of samples closer than the true match) on datasets with known pairing, held out from training — lower is better, 0 is perfect |
| Biology conservation | Cell-type ASW, ARI/NMI, label transfer accuracy |
| Modality mixing | Modality ASW, graph connectivity, iLISI |
| Scalability | Millions of cells |
| Triple-omics | RNA + ATAC + methylation jointly — a genuinely harder test |
| Regulatory inference | Overlap of posterior edges with Hi-C, eQTL, ChIP-seq |
| Baselines | Seurat v3 anchors, LIGER, bindSC, scMoMaT, Pamona, UnionCom |

**FOSCTTM, precisely.** For each cell $i$ with a known counterpart $i'$ in the other modality, compute the fraction of cells in the other modality that are closer to $i$ than $i'$ is; average over all cells and both directions. Random alignment gives ≈ 0.5. It requires ground-truth pairing, so it can only be computed on paired data **used as if it were unpaired** — the pairing is withheld from the method and used only for scoring.

## 6. Limitations

- **The results inherit the prior.** A distance-based peak–gene rule misses distal enhancers and long-range loops, so those relationships cannot be recovered; a wrong prior misleads the alignment.
- **Circularity risk in validation:** if the prior graph was built from genomic proximity and the posterior is validated against Hi-C, part of the agreement is built in; the honest test is whether posterior edges beat prior edges.
- Adversarial training is unstable and sensitive to the weighting of its term; too strong and it over-mixes, erasing genuine modality-specific biology.
- Cell types present in only one modality can be forced to align with something, since the adversary rewards mixing.
- Regulatory predictions are **correlational** — no perturbation evidence.
- Requires a usable graph, so a modality with no prior links to the others cannot be integrated.

## 7. Exam-style questions

**Q1.** Define horizontal, vertical and diagonal integration with an example of each.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Horizontal integration combines datasets that share features but not cells, for example two separate scRNA-seq experiments measuring the same genes in different samples, so the task is to remove the batch effect across a common feature space. Vertical integration combines datasets that share cells but not features, for example a 10x Multiome experiment in which RNA and ATAC are measured in the very same nucleus, so the correspondence between modalities is known exactly and only has to be exploited. Diagonal integration combines datasets that share neither cells nor features, for example scRNA-seq of one sample and scATAC-seq of a different sample, which is the situation GLUE addresses and the most common one in practice because most published experiments measure a single modality per cell.

**Grading keywords:** horizontal, shared features not cells, batch example (0.5); vertical, shared cells not features, Multiome example (0.5); diagonal, neither shared, separate RNA and ATAC experiments (0.5).

</details>

**Q2.** What is the guidance graph and what does it contain?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The guidance graph is a knowledge graph whose nodes are the features of every modality, meaning genes, ATAC peaks and methylation regions, rather than cells. Its edges encode prior regulatory relationships between those features, most commonly linking an ATAC peak to a gene when the peak lies within or near that gene's body or promoter according to a genomic-distance rule, and each edge carries a sign indicating whether the relationship is expected to be positive, as for accessibility promoting expression, or negative, as for methylation suppressing it, together with a weight; self-loops ensure every feature has at least one edge. Its purpose is to supply the correspondence between feature spaces that diagonal integration lacks, stated as soft, modifiable prior knowledge rather than as a hard identity between columns.

**Grading keywords:** nodes are features of all modalities, not cells (0.5); edges are prior regulatory links, typically peak-to-gene by genomic distance (0.5); signed and weighted edges, self-loops (0.25); purpose is to supply the missing feature correspondence (0.5).

</details>

**Q3.** Why is diagonal integration impossible without prior knowledge?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** With no shared cells and no shared features, the two datasets are two point clouds living in two unrelated spaces, and nothing in the data themselves indicates which region of one corresponds to which region of the other, so any invertible map between them explains the data equally well and the alignment is formally unidentifiable. It follows that any method which nonetheless returns an alignment must have introduced an assumption, and the question is only whether that assumption is explicit. Methods that implicitly assume the two datasets contain matching cell types in matching proportions, and that therefore align the clouds by overall shape, break down when the proportions genuinely differ or when a population is present in only one modality. GLUE's contribution is to make the required assumption explicit, biological and modifiable by stating it as a graph of prior regulatory links between features, which can be inspected, replaced and ultimately corrected by the data.

**Grading keywords:** no shared cells or features means the alignment is unidentifiable, any map fits (0.75); therefore every method smuggles in an assumption (0.5); implicit matched-composition assumptions fail when composition differs (0.5); GLUE makes the assumption explicit and modifiable (0.25).

</details>

**Q4.** Why does each modality get its own decoder likelihood?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The modalities have fundamentally different data types, so a single likelihood would be wrong for at least one of them and would make the reconstruction loss a poor measure of fit. RNA counts are overdispersed with many zeros and are therefore modelled with a negative binomial or zero-inflated negative binomial; ATAC accessibility at a peak in a single cell is essentially a binary presence or absence, so a Bernoulli likelihood is appropriate; methylation is a bounded ratio and is modelled with a continuous likelihood on that scale. Using the correct likelihood matters because the gradient of a mismatched loss is dominated by the wrong features, for example a Gaussian loss on counts would be driven by a handful of highly expressed genes, which would distort the shared embedding that the whole method depends on; modality-specific decoders also let each modality keep its own dispersion and scaling parameters while still writing into one common latent space.

**Grading keywords:** NB/ZINB for overdispersed RNA counts, Bernoulli for near-binary ATAC, continuous for methylation ratios (0.75); a mismatched likelihood distorts the gradient and hence the shared embedding (0.75).

</details>

**Q5.** Explain the role of the adversarial discriminator and why the graph alone is not enough.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The discriminator is a classifier that tries to predict which modality a cell came from given only its latent embedding, and the encoders are trained to defeat it, so that the embedding retains no information about modality of origin. It is necessary because the reconstruction objective alone never requires the two clouds to overlap: each modality's decoder only ever reconstructs its own cells, so the encoders could place the modalities in two disjoint regions of the latent space and still achieve a perfect reconstruction. The graph constrains feature embeddings and hence, through the inner-product decoders, constrains where cells may sit, but it provides no direct pressure for the clouds to coincide. The two components are therefore complementary: the adversary insists that an alignment occur, while the graph determines which alignment is biologically plausible, since an adversary on its own is satisfied by any mixing, including one that superimposes T cells on monocytes.

**Grading keywords:** discriminator predicts modality, encoders trained adversarially to remove it (0.5); reconstruction alone permits disjoint clouds (0.75); graph constrains which alignment, adversary forces that there be one (0.75).

</details>

**Q6.** How does GLUE produce regulatory predictions and what are they worth?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because the guidance graph is itself fitted by a variational autoencoder rather than held fixed, the posterior over its edges is updated during training against the expression and accessibility data: a prior peak-to-gene link whose accessibility pattern across cells is consistent with the gene's expression pattern is strengthened, while one the data contradict is weakened. Reading out the posterior edge weights therefore yields data-refined cis-regulatory predictions as a by-product of integration, and the paper validates them against Hi-C contacts, eQTL associations and ChIP-seq occupancy. Their value is real but bounded: they are correlational rather than causal, since no perturbation is performed, and they can only refine relationships that the prior proposed, so distal enhancers excluded by the distance rule cannot be recovered; the validation also risks circularity if the prior was built from genomic proximity and is then assessed against a proximity-correlated assay, so the meaningful comparison is whether posterior edges outperform the prior edges they started from.

**Grading keywords:** graph VAE means posterior edges differ from prior, refined by the data (0.75); validated against Hi-C, eQTL, ChIP-seq (0.5); correlational, limited to proposed edges, circularity risk, must beat the prior (0.75).

</details>

**Q7.** Define FOSCTTM and explain how it can be computed for an unpaired method.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** FOSCTTM is the fraction of samples closer than the true match: for each cell in one modality whose true counterpart in the other modality is known, one computes the proportion of cells in the other modality that lie closer to it in the shared embedding than its true counterpart does, and averages this over all cells and over both directions. A value of zero means every cell's true partner is its nearest neighbour, a perfect alignment, while random alignment gives approximately one half, so lower is better. It can be applied to a method designed for unpaired data by taking a genuinely paired dataset, such as a 10x Multiome experiment, splitting it into its two modalities and presenting them to the method as if the pairing were unknown, then using the withheld pairing only at evaluation time to compute the score. The pairing must never enter training, and the resulting number measures alignment quality at single-cell resolution rather than at cluster resolution, which is what distinguishes it from cluster-level metrics such as ARI.

**Grading keywords:** definition with the fraction-closer-than-true-match computation, averaged both directions (0.75); 0 perfect, 0.5 random, lower better (0.5); paired data used as if unpaired with the pairing withheld from training (0.75).

</details>

**Q8.** A cell type is present in the ATAC data but absent from the RNA data. What does GLUE do and why is this dangerous?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The adversarial term rewards an embedding in which modality cannot be predicted, so any region of the latent space occupied by ATAC cells alone is penalised, and the optimiser is pushed to move those cells into regions where RNA cells also sit; the guidance graph constrains which region that is but cannot create an RNA population that does not exist. The likely outcome is that the ATAC-only population is absorbed into the nearest transcriptionally similar RNA population, so it disappears as a distinct entity and any label transferred to it is wrong. This is dangerous precisely because the integration metrics will look good: modality mixing improves because the offending unmatched region has been eliminated, and biological conservation metrics computed against the labels that do exist are unaffected, so the artefact is invisible unless specifically sought. The mitigations are to down-weight the adversarial term, to check whether clusters are supported by cells from both modalities before trusting a transferred label, to compare against an unintegrated analysis of each modality separately, and to report per-cluster modality composition rather than only a global mixing score.

**Grading keywords:** adversary penalises modality-exclusive regions and forces absorption into the nearest population (0.75); label transfer becomes wrong and the population vanishes (0.5); metrics improve, so the artefact is invisible (0.5); mitigations: weaken the adversary, per-cluster composition, compare to unintegrated (0.5).

</details>

**Q9.** Design an experiment to show whether GLUE's alignment depends on the guidance graph being correct.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The design is a graph-perturbation series against a fixed evaluation. I would take a paired dataset so that FOSCTTM can be computed, present it as unpaired, and run GLUE with a sequence of graphs: the standard distance-based graph; graphs in which an increasing fraction of edges is rewired at random while preserving the degree distribution, so connectivity is held constant and only correctness varies; a fully randomised graph; a graph of self-loops only, which removes all cross-modality information; and, as an upper bound, a graph enriched with experimentally supported links such as Hi-C contacts or eQTLs. Plotting FOSCTTM and label-transfer accuracy against the fraction of corrupted edges gives the sensitivity curve, and the position of the self-loop-only point shows how much of the alignment the graph is actually responsible for as opposed to the adversary. I would additionally ask whether the posterior recovers from a corrupted prior by measuring how many of the rewired edges are down-weighted during training, which tests whether the graph VAE can repair bad prior knowledge or merely inherits it, and I would hold every other hyperparameter, seed count and training schedule fixed so that only the graph varies.

**Grading keywords:** paired data presented as unpaired so FOSCTTM is computable (0.5); graded rewiring preserving degree, plus random, self-loop-only and knowledge-enriched arms (0.75); sensitivity curve on FOSCTTM and label transfer, self-loop point isolates the adversary's contribution (0.5); test whether the posterior down-weights corrupted edges (0.5); everything else held fixed (0.25).

</details>

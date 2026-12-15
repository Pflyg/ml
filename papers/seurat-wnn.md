# Seurat v3/v4: Anchors, CCA and Weighted Nearest Neighbours

**Papers:** Stuart, T. *et al.* "Comprehensive integration of single-cell data." *Cell* 177, 1888–1902 (2019) (**Seurat v3**: CCA + anchors) · Hao, Y. *et al.* "Integrated analysis of multimodal single-cell data." *Cell* 184, 3573–3587 (2021) (**Seurat v4**: WNN). [doi:10.1016/j.cell.2021.04.048](https://doi.org/10.1016/j.cell.2021.04.048)
**Lecture link:** L11 (integration). Seurat is the first baseline in SpatialGlue's benchmark.
**Keywords:** CCA, canonical correlation analysis, mutual nearest neighbours, MNN, anchors, anchor scoring, label transfer, gene activity, scATAC, CITE-seq, ADT, weighted nearest neighbour, WNN, modality weights, multimodal reference, Azimuth, supervised PCA

> **TL;DR.** **v3 (unmatched data):** project two datasets with **CCA**, find **mutual nearest neighbours ("anchors")** in that shared space, score and filter anchors, then use them to correct batches or transfer labels (e.g. scRNA → scATAC via gene activity). **v4 (matched multimodal data, e.g. CITE-seq):** learn **per-cell modality weights** from how well each modality predicts a cell's neighbours, and build a **weighted nearest-neighbour graph** combining RNA and protein.

## 1. v3: CCA + anchors (unpaired)

1. Normalise; select shared variable features; for scATAC compute **gene activity** (accessibility summed over gene body + promoter) to get a shared feature space.
2. **CCA** finds projections maximising correlation between datasets: $\max_{u,v}\ \text{corr}(X u, Y v)$. Shared biological axes align, dataset-specific variation is downweighted. L2-normalise the canonical vectors.
3. **Anchors:** mutual nearest neighbours across datasets in CCA space.
4. **Anchor scoring/filtering:** keep anchors consistent in the original high-dimensional space; score by shared-neighbourhood overlap.
5. **Integration:** correction vectors (differences between anchor pairs) are smoothed to all cells by weighted kNN. **Label transfer:** anchors carry labels or features (predicted RNA for ATAC cells) with prediction scores.

⚖️ Assumes shared cell states across datasets. Dataset-specific types can be wrongly forced onto anchors; the gene-activity proxy is crude for ATAC.

## 2. v4: Weighted nearest neighbours (paired)

For each cell $i$ and modality $m$ (RNA, protein):

1. Build kNN graphs per modality (PCA for RNA, APCA for ADT).
2. **Within- and cross-modality prediction:** predict cell $i$'s RNA profile as the average of its RNA neighbours (within) and of its protein neighbours (cross); same for protein.
3. Convert prediction errors to **affinities** with an exponential kernel scaled by the cell's local bandwidth (distance to its nearest neighbours).
4. **Modality weight** = softmax of the ratio of within- vs cross-modality affinities: a modality gets high weight when it predicts the cell's own neighbourhood better than the other modality does.
5. **WNN similarity** $\theta_{\text{WNN}}(i,j)=w_i^{\text{RNA}}\theta_{\text{RNA}}(i,j)+w_i^{\text{ADT}}\theta_{\text{ADT}}(i,j)$ → kNN graph → clustering / UMAP.

**Data:** CITE-seq PBMC atlas (≈211k cells, 228 antibodies). Result: finer T-cell subsets (CD8 / Treg / MAIT states) that RNA alone blurs. Weights are interpretable per cell type (high ADT weight for T-cell subsets).

**Reference mapping:** supervised PCA on the multimodal reference projects query datasets (Azimuth).

## 3. Benchmark notes

Compared to MOFA+, totalVI and RNA- or ADT-only analysis. WNN gives better separation of known populations and robustness to noisy modalities. **Critique:** weights are learned per cell but the kNN-based prediction is noisy for rare types; WNN requires matched data and offers no generative model (no imputation or uncertainty).

## 4. Exam-style questions

**Q1 (2 pts).** How are WNN modality weights computed, intuitively and formally?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Intuitively, each cell should trust the modality that best describes its own local neighbourhood, so a T cell whose subtype is resolved by surface protein receives a high protein weight while a cell distinguished mainly by transcription receives a high RNA weight. Formally, for every cell and every modality the method predicts that cell's profile twice: once by averaging its nearest neighbours within the same modality, and once by averaging the cells that are its nearest neighbours in the other modality. The two prediction errors are converted into affinities with an exponential kernel whose bandwidth is set by the cell's own distance to its nearest neighbours, and the modality weights are obtained as a softmax over the ratio of the within-modality to the cross-modality affinity. The final weighted-nearest-neighbour similarity between two cells is then the sum of each modality's similarity multiplied by that cell's weight for that modality, and the weights sum to one. **Keywords:** intuition (0.5), within vs cross prediction (0.75), softmax/weighted sum (0.75).

</details>

**Q2 (1.5 pts).** Why does Seurat v3 use CCA before finding anchors?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Direct neighbours across datasets are dominated by batch/technology differences. CCA projects both into a space of maximal shared correlation, so biological states align and mutual nearest neighbours become meaningful anchors. **Keywords:** batch dominates raw space (0.5), shared correlated axes (0.5), MNN anchors (0.5).

</details>

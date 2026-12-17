# Course Notes: ML4Genomics, ETH Zürich

**Keywords:** course notes, lecture notes, ML4Genomics, ETH Zurich, weekly overview, self-check questions, curriculum, syllabus, lecture map, course structure

**12 weeks · 75 understanding questions.** A lecture-by-lecture spine for the site. Each week page frames the lecture the way the course does — **what**, **why**, **how**, and the underlying biological intuition — covers the classical methods the paper pages assume but do not derive, links out to the relevant papers, and answers **the course's own self-check questions**.

> **Source and credit.** The week structure and the self-check questions come from [julencw/ml4genomics-eth](https://github.com/julencw/ml4genomics-eth), a fellow student's notes for the same course (Autumn 2024), used here as a lecture map. The answers, the computation and trade-off boxes, and the links to the paper pages are this site's own. Where that source is truncated (weeks 4, 10, 11 and 12 in part), the material is reconstructed and the page says so.

## The weeks

| Week | Topic | Questions | What it covers that the paper pages do not |
|---|---|---|---|
| **1** | [Introduction to Genomics](course/week01.md) | 3 | the causal chain the whole course models; the terms that get confused |
| **2** | [Working with DNA: Variation and TF Binding Prediction](course/week02.md) | 7 | enumeration, IUPAC consensus, **PWM construction and scoring**, information content; GWAS vs eQTL; PBM/SELEX/ChIP-seq |
| **3** | [Working with DNA II: Better Encodings, Recurrence and Attention](course/week03.md) | 5 | k-mer and Word2Vec encodings, RNN/LSTM mechanics, DanQ, TBiNet; DNase/ATAC/FAIRE; mappability |
| **4** | [Working with Chromatin: Accessibility and Genome Annotation](course/week04.md) | 4 | **HMM and LDA genome annotation** side by side; what a chromatin state is |
| **5** | [Chromatin Folding and Protein Folding](course/week05.md) | 9 | Hi-C, Hi-ChIP and ChIA-PET compared; DeepC, **DeepTACT's negative-set failure**, TransEPI; RaptorX and what an MSA buys |
| **6** | [Deconvolution of Mixed Transcriptomic Signals](course/week06.md) | 7 | **ICA vs NMF** and why the assumption *is* the model; CIBERSORT, MuSiC, EPIC; choosing k |
| **7** | [Single-Cell Transcriptomics and Dropout Imputation](course/week07.md) | 5 | UMIs, library size, the negative binomial; **MAGIC step by step**; why VAEs over autoencoders; MMD and HSIC |
| **8** | [Batch Correction, Clustering, Differential Expression and Annotation](course/week08.md) | 7 | ComBat, Harmony's soft clustering, MNN; **Louvain and Leiden**; GSEA's four steps; the double-dipping problem |
| **9** | [Trajectory Analysis from scRNA-seq](course/week09.md) | 5 | **minimum spanning trees**, Kruskal and Prim; why the tree is an assumption; the shuffled-video analogy |
| **10** | [Spatial Transcriptomics](course/week10.md) | 8 | spot vs single-cell resolution; spaGCN; **why optimal transport over nearest neighbours** |
| **11** | [Multi-Omics Integration](course/week11.md) | 8 | matched vs unmatched; **early / middle / late integration**; Seurat anchors and per-cell modality weighting |
| **12** | [Survival Analysis](course/week12.md) | 7 | **censoring**, Kaplan–Meier steps, the log-rank null, the hazard function, Cox partial likelihood, C-index, DeepSurv |

## How this fits the rest of the site

| Page | Role |
|---|---|
| [All papers + question index](papers/index.md) | The paper pages, by lecture and A–Z |
| [Playbook](playbook.md) | How to read a method paper critically |
| [Glossary](glossary.md) | Every biological, assay, method and metric term |
| **These week pages** | The lecture spine: what the course taught, in order, with the classical methods |

## Threads that run across the weeks

- **Imputation is reliable where it is least needed.** Epigenomic imputation ([EpiMap](papers/epimap.md)), dropout imputation ([week 7](course/week07.md)), spatial reconstruction ([GraphPathology](papers/graphpathology.md)), virtual staining ([VirTues](papers/virtues.md)) and cross-modality translation ([week 11](course/week11.md)) all predict the unmeasured from what correlates with it, so all fail on exactly the independent features that justified measuring.
- **The assumption is the model.** Blind deconvolution is unidentifiable without independence or non-negativity ([week 6](course/week06.md)); an MST imposes a tree on any point cloud ([week 9](course/week09.md)); a graph's edges decide a GNN's output ([GNN primer](papers/gnn-primer.md)).
- **Measured inputs raise accuracy and narrow applicability.** Supplying accessibility or CTCF improves prediction ([weeks 3](course/week03.md) and [5](course/week05.md)) but confines the model to profiled cell types and risks transcribing the input.
- **Parameters masquerading as findings.** Cluster count, chromatin-state count, component count, diffusion time, neighbourhood size and resolution all change the answer and all belong in a sensitivity curve, not a sentence.
- **Evaluation is where the field fails.** Whole-chromosome hold-out ([week 3](course/week03.md)), negative-set construction ([week 5](course/week05.md)), double dipping ([week 8](course/week08.md)), distance stratification ([C.Origami](papers/corigami.md)) and baselines that are too strong to report ([BiPert](papers/bipert.md)).


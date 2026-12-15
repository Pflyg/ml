# All Papers: Searchable Overview

**Keywords:** paper list, overview, index, lectures, topics, after-lecture papers, paper presentations, exam candidates

Use the **search box in the sidebar** to search across all pages, or the **Find on page** box above to filter this table as you type. Each row lists the concepts the paper is most likely to be examined on.

| Lecture | Paper | Year / venue | Topic | Exam-relevant concepts |
|---|---|---|---|---|
| L2 DNA | [ChromBPNet](papers/chrombpnet.md) | bioRxiv 2024/25 | Base-resolution accessibility, bias correction | Tn5/DNase bias model, multinomial + count loss, DeepLIFT, TF-MoDISco, logFC/JSD/IPS, dsQTL AP |
| L3 DNA | [ML pitfalls in genomics](papers/ml-pitfalls.md) | Nat Rev Genet 2022 | Evaluation methodology | Distributional shift, dependent examples, confounding/collider, leakage, class imbalance |
| L4 Chromatin | [Basenji](papers/basenji.md) | Genome Res 2018 | Seq → tracks | Dilated CNN, 128 bp, Poisson loss, SAD |
| L4 Chromatin | [Enformer](papers/enformer.md) | Nat Methods 2021 | Seq → expression | Transformer, 196 kb, CAGE, enhancer–gene, ABC comparison (2022 exam) |
| L4 Chromatin | [Borzoi](papers/borzoi.md) | Nat Genet 2025 | Seq → RNA-seq coverage | 524 kb, 32 bp U-Net, squashed scale, splicing/polyA scores, gradients vs ISM |
| L4 Chromatin | [AlphaGenome](papers/alphagenome.md) | Nature 2026 | Unified seq2func | 1 Mb → 1 bp, distillation, LFC, 25/26 VEP |
| L5 Folding | [Karollus: promoters vs enhancers](papers/karollus-enhancers.md) | Genome Biol 2023 | Benchmarking seq2exp models | Observational vs interventional, CRISPRi, MPRA, effective receptive field, class imbalance |
| L5 Folding | [C.Origami](papers/corigami.md) | Nat Biotech 2023 | 3D chromatin | CTCF + ATAC + DNA, 2 Mb Hi-C, insulation score, in silico genetic screening |
| L5 Folding | [AlphaFold 2](papers/alphafold2.md) | Nature 2021 | Protein structure | MSA, Evoformer, triangle updates, IPA, FAPE, pLDDT |
| L6 Deconvolution | [CIBERSORT](papers/cibersort.md) | Nat Methods 2015 | Reference-based deconvolution | ν-SVR, LM22, linear mixture, RMSE/Pearson, unknown content |
| L6 Deconvolution | [Deconvolution review + benchmark](papers/deconvolution-benchmark.md) | NAR 2024 | 53-method benchmark | Reference-based / -free, NMF non-uniqueness, validation biases |
| L7 Single cell I | [MAGIC](papers/magic.md) | Cell 2018 | Imputation | Markov diffusion $M^tX$, adaptive kernel, oversmoothing |
| L7 Single cell I | [scVI](papers/scvi.md) | Nat Methods 2018 | Generative model | Conditional VAE, ZINB, ELBO, batch, DE |
| L7 Single cell I | [scFoundation](papers/scfoundation.md) | Nat Methods 2024 | Foundation model | RDA objective, T/S tokens, value embedding vs binning/rank |
| L8 Single cell II | [Harmony](papers/harmony.md) | Nat Methods 2019 | Batch correction | Soft k-means + diversity penalty, LISI |
| L8 Single cell II | [scGPT](papers/scgpt.md) | Nat Methods 2024 | Foundation model | Attention-mask generative pretraining, value binning, GEPC/ECS/DAR |
| L8 Single cell II | [Zero-shot scFM evaluation](papers/scfm-zeroshot.md) | Genome Biol 2025 | Benchmark | HVG beats scFMs, AvgBIO, batch score, pretraining overlap, fairness |
| L9 Trajectories | [Trajectory inference benchmark](papers/trajectory-benchmark.md) | Nat Biotech 2019 | Benchmark | 45 methods, topology, HIM/F1/cordist, MST/Monocle/Slingshot/PAGA |
| L9 Trajectories | [Perturbation linear baselines](papers/perturbation-baselines.md) | Nat Methods 2025 | Benchmark | Additive / no-change baselines, buffering/synergy, linear model with embeddings |
| L11 Integration | [Seurat v3/v4 (CCA, anchors, WNN)](papers/seurat-wnn.md) | Cell 2019/2021 | Multimodal integration | CCA, MNN anchors, label transfer, modality weights |
| L11 Integration | [GLUE](papers/glue.md) | Nat Biotech 2022 | Unpaired multi-omics | Guidance graph, linear decoder, weighted adversarial alignment, metacells |
| L11 Integration | [SpatialGlue (2024 exam)](papers/spatialglue.md) | Nat Methods 2024 | Spatial multi-omics | Dual attention, Moran's I, Jaccard, recon + correspondence loss |
| Extra | [TACTiCS](papers/tactics.md) | Bioinformatics 2023 | Cross-species cell types | ProtBERT gene matching, transfer learning, ADS, recall |

## Cross-paper themes (good for "compare" questions)

- **Context vs resolution:** Basenji (≈40 kb, 128 bp) → Enformer (196 kb, 128 bp) → Borzoi (524 kb, 32 bp) → AlphaGenome (1 Mb, 1 bp). ChromBPNet (2 kb, 1 bp) is the local extreme.
- **Capacity ≠ use:** Karollus shows large receptive fields are underused, and AlphaGenome still lists >100 kb effects as a limitation.
- **Simple baselines win more often than claimed:** HVG vs scFMs (Kedzierska), additive/linear vs perturbation DL (Ahlmann-Eltze).
- **Leakage and circularity:** pretraining overlap (scGPT), labels from HVG/PCA pipelines, ground truth from BLAST one-to-one orthologs (TACTiCS), CTCF input vs Hi-C target (C.Origami).
- **Attention as interpretation:** SpatialGlue modality weights, Seurat WNN weights, Enformer attention. All are confounded by feature counts and noise levels.
- **Alignment objectives:** CCA (Seurat), adversarial alignment (GLUE, scGPT's DAR), correspondence loss (SpatialGlue), diversity-penalised clustering (Harmony).

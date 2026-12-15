# EpiMap: Regulatory Genomic Circuitry of Human Disease Loci

**Paper:** Boix, C. A., James, B. T., Park, Y. P., Meuleman, W. & Kellis, M. "Regulatory genomic circuitry of human disease loci by integrative epigenomics." *Nature* 590, 300–307 (2021). [doi:10.1038/s41586-020-03145-z](https://doi.org/10.1038/s41586-020-03145-z)
**Lecture link:** L4 (chromatin states, ChromHMM, epigenome imputation).
**Keywords:** epigenome imputation, ChromImpute, ChromHMM, chromatin states, histone marks, H3K27ac, H3K4me1, enhancers, enhancer–gene links, GWAS enrichment, ENCODE, Roadmap, biosamples, modules

> **TL;DR.** EpiMap integrates **>800 biosamples** of ENCODE/Roadmap epigenomic data, **imputes** missing marks (thousands of datasets) to obtain complete profiles, annotates **chromatin states** (ChromHMM), defines **enhancers** and groups them into **modules**, links enhancers to genes, and uses these annotations to interpret **GWAS loci**: trait-associated variants are enriched in enhancers of relevant tissues, which helps identify the tissues, regulators and target genes behind disease loci.

## Pipeline (computations)

1. **Uniform processing** of observed histone ChIP-seq/DNase across biosamples.
2. **Imputation (ChromImpute-style):** predict each missing mark–biosample track from observed marks in the same biosample and the same mark in similar biosamples (regression ensembles). This gives a complete matrix of biosamples × marks.
3. **Chromatin states** via an HMM (ChromHMM) over the marks (e.g. active promoter, strong enhancer, poised, Polycomb, heterochromatin).
4. **Enhancer modules:** cluster enhancers by activity pattern across biosamples.
5. **Enhancer–gene links:** correlation of enhancer activity with gene expression across biosamples, plus distance.
6. **GWAS:** enrichment of trait variants in tissue/module enhancers; prioritise regulators and genes.

## Trade-offs and limitations

- ⚖️ Imputation completes the matrix and denoises, but imputed tracks can smooth away sample-specific signal and propagate biases; evaluation needs held-out observed tracks.
- Correlation-based enhancer–gene links are not causal (validate with CRISPRi, eQTL).
- Biosample coverage is biased toward cell lines and common tissues.

## Exam-style question

**Q1 (1.5 pts).** Why does EpiMap impute missing epigenomic tracks, and what is the main risk of doing so?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Most biosamples have only a few of the possible histone marks measured, so comparing chromatin states or enhancers across hundreds of biosamples requires a complete and uniform matrix. EpiMap imputes each missing track from the other marks measured in the same biosample and from the same mark in similar biosamples, which fills the gaps and also reduces noise. The main risk is that imputed tracks reflect patterns learned from other samples rather than the actual biosample, so sample-specific or rare regulatory activity can be smoothed away and downstream conclusions may partly depend on the imputation model.

**Grading keywords:** incomplete measurements / uniform matrix (0.75); risk: smoothing, propagated bias (0.75).

</details>

# Sei: A Sequence-Based Global Map of Regulatory Activity

**Paper:** Chen, K. M., Wong, A. K., Troyanskaya, O. G. & Zhou, J. "A sequence-based global map of regulatory activity for deciphering human genetics." *Nature Genetics* 54, 940–949 (2022). [doi:10.1038/s41588-022-01102-2](https://doi.org/10.1038/s41588-022-01102-2)
**Lecture link:** L4 (chromatin). The successor of **DeepSEA** (2015), which the lecture covers as the first CNN for chromatin profiles.
**Keywords:** DeepSEA, multi-task CNN, 21,907 chromatin profiles, 4 kb input, sequence classes, Louvain clustering, regulatory vocabulary, variant effect, sequence class score, GWAS heritability enrichment, pathogenic variants, ENCODE, Roadmap, Cistrome, promoter, enhancer, CTCF-cohesin, Polycomb, heterochromatin

> **TL;DR.** Sei is a large multi-task CNN that predicts **21,907 chromatin profiles** (TF binding, histone marks and accessibility across many cell types) from **4 kb of DNA**. Twenty-two thousand outputs are impossible to interpret for a single variant, so the authors tile roughly **30 million sequences across the genome**, predict all profiles for each, and **cluster the prediction vectors into 40 "sequence classes"** such as promoter, several enhancer types, CTCF-cohesin, Polycomb and heterochromatin. A variant is then summarised by **how much it shifts the sequence-class scores**, which connects non-coding variants and GWAS heritability to named regulatory programmes.

---

## 1. Problem and context

**DeepSEA (2015)** showed that a CNN could predict hundreds of chromatin features from sequence and score variants by the predicted difference between alleles. Two problems remained. First, **coverage**: a few hundred profiles capture only a fraction of regulatory diversity. Second, and more seriously, **interpretability at scale**: if a model outputs thousands of correlated tracks, the difference vector between two alleles is itself a thousands-dimensional object, and summarising it by "the maximum change in any track" is arbitrary and noisy.

Sei addresses the first by scaling to 21,907 profiles, and the second by introducing an intermediate, human-readable layer between raw predictions and variant interpretation.

## 2. Inputs → outputs

| | Content |
|---|---|
| Input | One-hot DNA, **4,096 bp** × 4 |
| Output | Predicted probability for each of **21,907 chromatin profiles** (multi-label classification) |
| Derived layer | **40 sequence classes** with per-sequence scores |
| Variant score | Change in each sequence-class score between alternative and reference allele |
| Training data | ENCODE, Roadmap Epigenomics and Cistrome: TF ChIP-seq, histone ChIP-seq, DNase/ATAC across many biosamples |

## 3. Method

**3.1 The network.** A deep convolutional network with residual and dilated blocks maps the 4 kb window to the full set of profile probabilities. Loss is a sum of binary cross-entropies over all labels. Multi-task training is essential: individual profiles are sparse and noisy, but sharing a trunk across 22,000 of them yields a representation of "regulatory potential" that transfers.

**3.2 Constructing sequence classes.**
1. Tile the genome into windows (about 30 million sequences).
2. Predict the full 21,907-dimensional profile vector for each.
3. Build a similarity graph over these vectors and run **Louvain community detection**.
4. Each community becomes a **sequence class**, named by inspecting which assays and cell types dominate it and where in the genome its members lie.

The result is a **vocabulary of 40 regulatory programmes**: promoter-like classes, multiple tissue-specific enhancer classes, CTCF-cohesin, transcription, Polycomb repression, heterochromatin, and so on.

**3.3 Scoring a variant.** Predict for reference and alternative sequence, take the difference vector, and **project it onto each sequence class** (the class's characteristic direction in profile space). The result is a small, signed, named vector: this variant *increases* promoter-like activity and *decreases* a particular enhancer class, for example.

🧮 **Why projection rather than per-track maxima?** The difference vector is dominated by whichever tracks happen to be noisiest. Projecting onto a class direction averages over the many correlated tracks that define that class, which both denoises and makes the answer interpretable.

## 4. Applications and results

- **GWAS heritability partitioning:** stratified LD-score-style analysis shows which sequence classes are enriched for the heritability of each trait, linking traits to specific regulatory programmes and tissues.
- **Variant prioritisation:** pathogenic non-coding variants show characteristic sequence-class shifts; the class decomposition explains *how* a variant acts rather than only that it is predicted to act.
- The sequence classes themselves constitute a genome annotation that can be compared with ChromHMM-style chromatin states (see [EpiMap](papers/epimap.md)) but is derived purely from sequence.

## 5. Limitations

- Sequence classes are produced by **unsupervised clustering of model predictions**, not by experiment, so their number and boundaries depend on the clustering resolution; a different resolution gives a different vocabulary.
- Classes inherit the biases of the training compendium: cell types and assays that are over-represented in ENCODE dominate.
- The 4 kb window is local, so distal regulation and the question of which gene a variant affects are outside the model.
- Predicting chromatin profiles is still a proxy for function; a predicted change in accessibility is not a measured change in expression.
- Like all sequence-only models, it is trained on the reference genome and inherits the caveats about personal-genome prediction.

## 6. Exam-style questions

**Q1 (2 pts).** What problem do sequence classes solve, and how is a variant scored with them?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A model that predicts almost twenty-two thousand chromatin profiles produces, for a single variant, a difference vector of the same dimension, which is both impossible to read and dominated by whichever individual tracks are noisiest, so summarising it by the largest single-track change is arbitrary. Sei therefore tiles about thirty million sequences across the genome, predicts the full profile vector for each, and clusters these vectors with Louvain community detection into forty sequence classes, each of which corresponds to a recognisable regulatory programme such as a promoter, a tissue-specific enhancer type, CTCF-cohesin binding, Polycomb repression or heterochromatin. A variant is scored by predicting the profiles of the reference and alternative sequences, taking the difference, and projecting that difference onto each sequence-class direction, which averages over the many correlated tracks defining the class and yields a short, signed and interpretable summary of which regulatory programmes the variant strengthens or weakens.

**Grading keywords:** thousands of correlated outputs are uninterpretable and noisy (0.75); clustering of predictions over tiled genome into 40 named classes (0.75); alt − ref difference projected onto class directions (0.5).

</details>

**Q2 (1.5 pts).** Give one reason to be cautious about treating the 40 sequence classes as biological ground truth.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The classes are not measured entities but clusters of the model's own predictions, so their number and their boundaries are a consequence of the clustering algorithm and its resolution parameter rather than of biology, and running the procedure with a different resolution would yield a different vocabulary with different names. They also inherit the composition of the training compendium, so cell types and assays that are heavily represented in ENCODE and Roadmap shape which programmes are resolved as separate classes, while poorly sampled tissues may be merged into broader classes or missing altogether. A sound use of them is as an interpretable coordinate system for comparing variants, not as a claim that the genome contains exactly forty regulatory programmes.

**Grading keywords:** clusters of predictions, resolution-dependent (0.75); training-compendium bias (0.5); appropriate interpretation (0.25).

</details>

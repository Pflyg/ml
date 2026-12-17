# Week 2 — Working with DNA: Variation and TF Binding Prediction

**Course week:** ML4Genomics, ETH Zürich — Week 2.
**Source:** structure and self-check questions from [julencw/ml4genomics-eth](https://github.com/julencw/ml4genomics-eth) (Autumn 2024 course notes), expanded here.
**Related pages:** [DeepBind](papers/deepbind.md), [BPNet](papers/bpnet.md), [TF binding architectures](papers/tf-binding-architectures.md), [ENCODE cCREs](papers/encode-ccres.md), [Week 3](course/week03.md) for the architectures that improve on the CNN.
**Keywords:** SNP versus mutation, germline versus somatic, coding versus non-coding variants, GWAS, eQTL, TFBS, binding motif, enumeration method, IUPAC consensus, position weight matrix, PFM, PPM, sequence logo, information content, CNN for TFBS, PBM, SELEX, ChIP-seq

> **🔑 WHAT → WHY → HOW**
>
> | | |
> |---|---|
> | **What** | Where transcription factors bind, predicted from DNA sequence |
> | **Why** | Non-coding variants cause disease by changing binding; TAL1 in T-ALL is the course's worked example |
> | **How** | Enumeration → IUPAC consensus → **PWM** → **CNN**, each fixing a specific limitation of the last |

> **TL;DR.** TFs bind 6–20 bp motifs with high specificity, and the history of modelling them is a sequence of relaxed assumptions: exact matching, then ambiguity codes, then **per-position probabilities** (the PWM), then **learned features that drop the independence assumption** (the CNN). Knowing which assumption each model relaxes is the point — it tells you what each one still cannot do.

> **🧭 HOW TO USE THIS.** The reference for the classical TFBS models, which the site's paper pages assume but do not derive. Be ready to (i) build a PWM from a set of bound sequences and score a new one, (ii) state the three limitations of PWMs and say which the CNN fixes, (iii) justify filter width and filter count biologically, and (iv) distinguish GWAS from eQTL.

---

## 1. Genomic variation: the four distinctions

| Pair | Distinction |
|---|---|
| **SNP vs mutation** | A SNP is a single-nucleotide variant present in **> 1 %** of the population, common enough to serve as a genetic marker; a mutation is rarer (**< 1 %**) and more likely to have functional impact, though most have none |
| **Germline vs somatic** | Germline changes are in sperm or egg, are heritable and present in every cell of the offspring, and cause inherited disorders; somatic changes arise in a non-germ cell, are not heritable, and are present only in that cell's descendants — the basis of cancer |
| **Coding vs non-coding** | Coding variants change the amino acid sequence and are the most studied but least frequent (≈ 5 % of all variants); non-coding variants affect expression, splicing and regulation, are far more frequent, and are where ML is needed |
| **SNP ⊂ either** | A SNP can be germline *or* somatic depending on when and where it arose — the categories are orthogonal |

⚖️ **Why non-coding variants need ML and coding variants do not.** For a coding variant the genetic code gives the consequence directly. For a non-coding variant there is no code: whether it matters depends on whether it falls in a regulatory element that is *active in the relevant cell type*, which is precisely what a sequence model is trained to predict.

### Validating non-coding variants: GWAS vs eQTL

🧮 **GWAS.** Compare allele frequencies at each SNP between cases and controls; SNPs significantly more frequent in cases are "associated" with the trait. Significance threshold conventionally **p < 5 × 10⁻⁸** (a Bonferroni-style correction for roughly a million independent tests).

🧮 **eQTL.** Collect genotype *and* expression from a cohort; find variants whose genotype correlates with the expression level of a nearby (cis) or distant (trans) gene.

| | Links | Gives mechanism? | Use when |
|---|---|---|---|
| **GWAS** | SNP → **phenotype** (trait, disease) | No — association, not causation, and not a molecular route | The goal is to find risk loci for a trait |
| **eQTL** | SNP → **expression level** | More: it names a gene whose regulation changed | The goal is to understand how a non-coding variant acts |

⚖️ **Neither establishes causation.** GWAS hits sit in linkage disequilibrium blocks, so the associated SNP is usually a tag for a haplotype, not the causal base. This is the reason models predicting variant effect from sequence are evaluated against eQTLs and MPRAs rather than GWAS alone, and the reason [fine-mapped](papers/brain-caqtl.md) sets are preferred over raw association.

---

## 2. The worked example: TAL1 in T-ALL

🧮 In T-cell acute lymphoblastic leukaemia, the oncogene **TAL1** is overexpressed. The cause in many patients is not a mutation in TAL1 itself but a **somatic non-coding mutation upstream of it that creates a new TF binding site**, forming a de-novo enhancer that switches TAL1 on.

⚖️ **Why the course opens with it.** It is the cleanest possible argument for the whole field: the mutation is invisible to any coding-sequence analysis, its mechanism is the creation of a binding site, and a model that predicts binding from sequence would in principle have flagged it. Every variant-effect claim in the later pages is implicitly measured against this standard.

---

## 3. The four models, and what each one fixes

### 3a. Enumeration

🧮 Collect sequences known to be bound; at inference, check whether a new sequence **exactly matches** one of them.

⚖️ **Two fatal limitations:** it cannot generalise to unseen variants of the site, since any site absent from the training set is missed; and **binding affinity is not binary**, so a model with a yes/no output cannot represent the graded reality and a probabilistic model is needed.

### 3b. IUPAC consensus

🧮 Represent the site as one consensus sequence using ambiguity codes — **R** for purine (A or G), **Y** for pyrimidine (C or T), and so on — then match allowing that variability.

⚖️ **More flexible than enumeration, but still wrong in one specific way:** it says which nucleotides are *permitted* at a position but **not which is most likely**. A position that is A 95 % of the time and G 5 % of the time is written identically to one that is A 50 % and G 50 %.

### 3c. Position weight matrix (PWM)

🧮 **Construction, in three steps.** All matrices are 4 × k, rows A/C/G/T, columns the k positions:

| Matrix | What it holds |
|---|---|
| **PFM** (frequency) | Raw counts of each nucleotide at each position among known sites |
| **PPM** (probability) | Columns normalised to sum to 1 — the probability $p_{ij}$ of nucleotide $i$ at position $j$ |
| **PWM** (weight) | $\log_2$ of the ratio of $p_{ij}$ to the **background frequency** of that nucleotide in the genome |

The background correction matters because some nucleotides are simply more common genome-wide; without it, a GC-rich motif scores highly on GC-rich sequence for no biological reason.

🧮 **Scoring.** The PWM score of a candidate site is the **sum of the log-likelihood ratios** across positions — a sum, because the logs turn the product of independent per-position probabilities into addition. To call sites, slide the matrix along **both the forward strand and the reverse complement**, take the highest-scoring window, and threshold it, yielding strong and weak sites.

🧮 **Sequence logo.** Letter height at position $j$ is the **information content**

$$\text{IC}_j = 2 + \sum_{i \in \{A,C,G,T\}} p_{ij} \log_2 p_{ij}$$

where the 2 is the maximum entropy in bits for a four-letter alphabet. A fully conserved position contributes 2 bits and is drawn tall; a uniform position contributes 0.

⚖️ **The three limitations of PWMs:**

| Limitation | What it means |
|---|---|
| **Independence assumption** | Each position is assumed to contribute independently and additively, but positions interact in reality |
| **Need for multiple PWMs** | A TF with two blocks separated by a variable spacer cannot be captured by one matrix |
| **Fixed length** | k is fixed, so TFs binding variable-length sites are not representable |

### 3d. CNN

🧮 **The pipeline.** One-hot encode the sequence as 4 channels → convolutional layer applies learned filters, sliding along the sequence to detect local patterns → pooling aggregates and reduces dimension → fully connected layers → output, either per-position or a binary "contains a site" classification.

⚖️ **What the CNN fixes, and what it inherits.** It drops the independence assumption, since a filter sees a whole window at once and later layers compose filters, and it accommodates variable-length and multi-block sites. **But the first convolutional layer is itself a bank of PWMs** — a filter scanning a one-hot sequence computes precisely a position-weight sum — which is why PWMs can be used to *initialise* filters, and why the first layer's learned filters can be read out as motifs. The CNN also inherits translation invariance as an inductive bias, which [Week 3](course/week03.md) argues is not always wanted.

🧮 **Why several filters for a single TF.** Biologically, one TF can bind several distinct sequence variants corresponding to **different binding conformations**, to dimer versus monomer binding, or to partner-dependent composite sites. One filter captures one such variant; a bank captures the repertoire.

### Where the training data comes from

| Assay | What it measures | Character of the data |
|---|---|---|
| **PBM** (protein binding microarray) | Binding affinity of one TF to **all possible sequences** of a fixed length (typically 8–10 bp) on an array | Quantitative, exhaustive, **in vitro** — a complete affinity profile |
| **SELEX** | Iterative enrichment: incubate a random pool with the TF, keep and amplify binders, repeat | Enriched high-affinity sequences; an evolutionary/genetic-algorithm-like selection, **in vitro** |
| **ChIP-seq** | Where the TF actually binds genome-wide: cross-link, immunoprecipitate the TF with its DNA, sequence | **In vivo**, in real chromatin context — positive regions for training |

⚖️ **The in-vitro / in-vivo gap is the central tension.** PBM and SELEX give clean affinity but ignore chromatin: a high-affinity site in closed chromatin is not bound. ChIP-seq gives real occupancy but confounds intrinsic affinity with accessibility and with indirect binding via partners, so a model trained on ChIP-seq peaks partly learns "where is this cell type's chromatin open". This is exactly why [Week 3](course/week03.md) adds DNase-seq as an input and why pure-sequence accessibility models ([Week 4](course/week04.md)) are the natural next step.

---

## Understanding questions

**Q1.** Why is it important to be able to predict TF binding to a given DNA region?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because transcription factor binding is the step at which most regulatory information in the genome is read, so predicting it converts an uninterpretable stretch of sequence into a statement about gene regulation. Concretely, it tells us which genes a region controls and under what conditions, which makes it possible to ask what a non-coding variant does: the overwhelming majority of disease-associated variation lies outside coding sequence, where no genetic code gives the answer, and the dominant mechanism by which such a variant acts is the creation, destruction or modulation of a binding site. The course's example is TAL1 in T-cell acute lymphoblastic leukaemia, where a somatic mutation in a non-coding region upstream of the gene creates a new binding site and thereby a de-novo enhancer that drives overexpression of the oncogene, a mechanism entirely invisible to analysis of the coding sequence. Beyond variant interpretation, prediction supports understanding of regulatory mechanism in general, since binding patterns define the regulatory programme distinguishing cell types, and it supports therapeutic development, since manipulating the expression of a target requires knowing which factors control it. There is also a practical argument: experimental profiling by ChIP-seq must be repeated for every factor in every cell type and condition, which does not scale to the combinatorial space of interest, whereas a model that predicts binding from sequence generalises across loci and, with appropriate inputs, across cell types.

**Key points:** binding is the step at which regulatory information is read, so prediction turns sequence into statements about regulation; most disease variation is non-coding where no code applies, and the dominant mechanism is creation, destruction or modulation of a binding site; the TAL1 example of a somatic non-coding mutation creating a de-novo enhancer invisible to coding analysis; understanding of cell-type-specific regulatory programmes and support for therapeutic manipulation; experimental profiling does not scale across factors, cell types and conditions whereas a sequence model generalises.

</details>

**Q2.** Given sequences bound by a TF from SELEX or ChIP-seq, how would you construct a model that predicts binding to an unseen sequence?

<details>
<summary>Show answer & key points</summary>

**Answer.** The classical route is to build a position weight matrix. Align the bound sequences, count each nucleotide at each position to form a 4 × k position frequency matrix, normalise each column to probabilities to obtain the position probability matrix, and take the logarithm of the ratio of each probability to that nucleotide's genomic background frequency to obtain the weight matrix, where the background correction prevents a composition-biased motif from scoring highly on composition-biased sequence. To score an unseen sequence, slide the matrix along both the forward strand and its reverse complement, since a site is present on the duplex regardless of the strand it is written on, sum the per-position log ratios within each window because the logarithm turns the product of assumed-independent probabilities into a sum, take the maximum-scoring window and compare it against a threshold, which yields a call and a graded notion of strong versus weak sites. The modern route is a convolutional network: one-hot encode the sequence into four channels, apply a bank of learned filters that detect local patterns, pool, and pass to fully connected layers that output either a per-position prediction or a binary classification of whether the sequence contains a site. The two are closely related, since a filter scanning a one-hot encoding computes exactly a position-weight sum, so the first convolutional layer is a learned bank of PWMs and can be initialised from known matrices. The network's advantage is that it drops the independence assumption, accommodates variable-length and multi-block sites, and learns multiple sequence variants of the same factor. Crucially, training needs negatives as well as positives, usually drawn by matching the positives on GC content, repeat content and accessibility, since mismatched negatives let the model separate classes on composition rather than on the motif, and evaluation should hold out entire chromosomes rather than random windows to prevent nearly identical neighbouring regions from appearing in both splits.

**Key points:** build a PFM by counting aligned bound sequences, normalise to a PPM, log-ratio against genomic background to get the PWM; score by sliding over forward and reverse-complement strands, summing per-position log ratios, taking the maximum window and thresholding; alternatively a CNN on one-hot encoding with learned filters, pooling and dense layers; the first conv layer is a learned bank of PWMs and can be PWM-initialised; the CNN drops independence and handles variable-length, multi-block and multi-variant sites; negatives must be matched on GC, repeat and accessibility or the model separates on composition; hold out whole chromosomes to avoid near-duplicate leakage.

</details>

**Q3.** When training a CNN to predict the binding affinity of a single TF, why does one usually use several filters, from the biological perspective?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because a single transcription factor does not recognise a single sequence. The same factor can bind a family of related sequence variants corresponding to different binding conformations of the protein, and these variants may differ enough that one filter cannot score all of them well: a filter is in effect one position weight matrix, and the limitation of a single matrix is precisely that it cannot represent a factor with alternative recognition modes. Several biological situations produce such alternatives. A factor may bind as a monomer or as a homodimer, giving a single block or two blocks with a characteristic spacing. It may heterodimerise with different partners, in which case the composite site contains the partner's half-site and differs between partnerships. It may bind variable-length or variably spaced two-block sites, which no fixed-length single matrix can accommodate. And its binding may depend on flanking sequence context that modulates DNA shape and hence affinity, so that the same core sequence in different surroundings binds differently. A bank of filters lets the network allocate different filters to different members of this repertoire, and lets later layers combine filter activations, which is how the architecture escapes the independence assumption that limits a single matrix. There is also a practical dimension, in that redundant and partially overlapping filters make optimisation easier and the resulting representation more robust, though the biological argument is the one the question asks for.

**Key points:** one factor recognises a family of sequence variants, not one sequence, and a filter is effectively one PWM which cannot represent alternative recognition modes; the variants arise from different binding conformations, monomer versus dimer binding, heterodimerisation with different partners giving different composite sites, variable spacing or length of two-block sites, and flanking context modulating DNA shape and affinity; a bank allocates filters across the repertoire and later layers combine activations, escaping the single-matrix independence assumption; redundancy also aids optimisation and robustness.

</details>

**Q4.** When training a CNN on ChIP-seq data over sequences of 100–1000 bp, what filter size makes sense for the first layer and why?

<details>
<summary>Show answer & key points</summary>

**Answer.** Roughly the width of a binding motif, which is to say in the region of eight to twenty-four base pairs, with values around fifteen to twenty being typical. The reasoning is that the first layer's job is motif detection, a filter scanning a one-hot encoded sequence computes exactly a position-weight sum over its window, and transcription factor binding sites are characteristically six to twenty base pairs long, so the filter should be wide enough to span a whole site including some flanking context that carries shape information, and no wider. The consequences of getting it wrong are asymmetric and worth stating. Too narrow, say four or six base pairs, and no single filter can see a complete site, so the motif must be assembled across positions by later layers, which both wastes capacity and makes the first layer's filters uninterpretable as motifs, forfeiting one of the main reasons for choosing this architecture. Too wide, say one hundred base pairs, and each filter spans far more than a site, so most of its weights fall on irrelevant positions, the parameter count per filter grows without benefit, and the filter tends to learn diffuse composition such as local GC content rather than a crisp motif. Slightly wider than the motif is the safer error, since surplus flanking positions can be driven toward zero weight during training whereas missing positions cannot be recovered. Two related choices follow from the same reasoning: filters should be initialised from known position weight matrices where these are available, since the first layer is a bank of PWMs and the initialisation starts it near a good solution, and the layer should contain many filters rather than one, for the repertoire reasons given above.

**Key points:** about the width of a motif, roughly 8 to 24 bp with 15 to 20 typical, because the first layer does motif detection and a filter is a position-weight sum while sites are 6 to 20 bp plus useful flanking context; too narrow means no filter sees a whole site, forcing assembly in later layers, wasting capacity and destroying interpretability of first-layer filters as motifs; too wide means most weights fall on irrelevant positions, parameters grow without benefit and filters learn diffuse composition such as GC content; erring slightly wide is safer since surplus positions can be zeroed but missing ones cannot be recovered; relatedly, initialise from known PWMs and use many filters.

</details>

**Q5.** Distinguish GWAS from eQTL analysis, and say when each is preferred.

<details>
<summary>Show answer & key points</summary>

**Answer.** A genome-wide association study compares allele frequencies at each variant between individuals with a trait and controls without it, and reports variants significantly more frequent in cases as associated with the trait, conventionally at a threshold of five times ten to the minus eight to correct for the roughly one million effectively independent tests. It therefore links a variant to a phenotype, which is an observable trait or disease, but says nothing about the molecular route by which the link arises. An expression quantitative trait locus analysis collects both genotype and gene expression from a cohort and identifies variants whose genotype correlates with the expression level of a nearby or distant gene, thereby linking a variant to a specific gene's regulation and supplying considerably more mechanistic insight, which is why it is the more useful of the two for non-coding variants. The choice follows the research goal: association studies are preferred when the aim is to discover which loci carry risk for a trait, which is what they were designed for and where their large cohorts give power, while expression studies are preferred when the aim is to understand how a non-coding variant acts, since they name the affected gene. A caveat applies to both and particularly to association studies, namely that neither establishes causation. Variants are inherited in linkage disequilibrium blocks, so an associated variant is usually a tag for a haplotype containing the causal base rather than the causal base itself, which is why sequence models of variant effect are evaluated against fine-mapped expression variants and reporter assays rather than against raw association hits, and why a model that appears to predict association signal may be predicting haplotype structure.

**Key points:** GWAS compares case-control allele frequencies with a 5 × 10⁻⁸ threshold correcting for about a million independent tests, linking variant to phenotype without mechanism; eQTL correlates genotype with a gene's expression in a cohort, naming the affected gene and giving mechanistic insight, which suits non-coding variants; GWAS is preferred for discovering risk loci, eQTL for understanding how a variant acts; neither establishes causation since linkage disequilibrium means the associated variant usually tags a haplotype rather than being causal, hence evaluation of sequence models against fine-mapped eQTLs and MPRAs rather than raw association.

</details>

**Q6.** State the three limitations of PWMs and say which the CNN actually fixes.

<details>
<summary>Show answer & key points</summary>

**Answer.** The first is the independence assumption: the score is a sum of per-position contributions, so positions are assumed to contribute independently and additively, whereas in reality positions interact, both through protein structure, where the base accepted at one position depends on what sits beside it, and through DNA shape, where local geometry depends on the combination of bases. The second is the need for multiple matrices: a factor whose site consists of two blocks separated by a spacer of variable length cannot be written as one matrix, so several must be maintained and reconciled. The third is fixed length: k is set in advance, so factors binding sites of varying length are not representable. A convolutional network addresses all three, though to different degrees and with a caveat. It addresses independence genuinely, because a filter responds to a whole window as a unit rather than summing independent contributions, and because later layers compose filter activations non-linearly, so interactions both within and between motifs can be represented. It addresses the multi-block and variable-length problems because different filters can capture different blocks while pooling and subsequent layers tolerate varying spacing between their activations, so one network covers a repertoire that would require a family of matrices. The caveat is that the first convolutional layer is itself a bank of position weight matrices, since a filter scanning a one-hot encoding computes exactly a position-weight sum, so the independence assumption is not removed at the level of an individual filter but only at the level of the network, which is also why known matrices can sensibly be used to initialise the first layer and why its filters can be read back as motifs. A further point is that the network introduces a new assumption of its own, translation invariance through pooling, which later weeks argue is not always desirable since position relative to the transcription start site carries information.

**Key points:** independence of positions, which interact through protein contacts and DNA shape; the need for several matrices to cover two-block sites with variable spacers; fixed length k excluding variable-length sites; the CNN addresses independence through whole-window filters and non-linear composition in later layers, and addresses multi-block and variable-length sites through multiple filters plus pooling tolerant of spacing; the caveat that the first layer is itself a bank of PWMs, so independence falls at network level rather than filter level, which is why PWM initialisation and motif read-out work; the CNN adds its own assumption of translation invariance, which is not always wanted.

</details>

**Q7.** Compare PBM, SELEX and ChIP-seq as training data, and state the tension between them.

<details>
<summary>Show answer & key points</summary>

**Answer.** A protein binding microarray measures the affinity of one factor for all possible sequences of a fixed length, typically eight to ten base pairs, by applying the protein to an array containing every such sequence and reading out binding at each spot, which yields a quantitative and exhaustive affinity profile. Systematic evolution of ligands by exponential enrichment incubates the factor with a random pool of sequences, separates and amplifies those that bind, and repeats, progressively enriching for high-affinity binders in a manner closely analogous to a genetic algorithm, and yields a collection of strongly bound sequences from which motifs are extracted. Chromatin immunoprecipitation followed by sequencing instead reports where the factor actually binds in a living cell: proteins are cross-linked to DNA, the factor is immunoprecipitated together with the DNA it occupies, and that DNA is sequenced to locate genome-wide binding, yielding regions usable as positive examples in their natural context. The tension is that the first two are in vitro and the third in vivo. The array and selection assays isolate intrinsic sequence preference, which is exactly what one wants a sequence model to learn, but they ignore chromatin entirely, so a high-affinity site that lies in closed chromatin will be scored as bound when in the cell it is not. Immunoprecipitation reports true occupancy but confounds intrinsic affinity with accessibility and with indirect binding, where the factor is captured because it is tethered to a partner that contacts the DNA rather than binding itself, so a model trained on these peaks partly learns where this cell type's chromatin is open and which partners are present rather than what the factor recognises. The practical consequences are that in-vitro data suits learning a motif while in-vivo data suits predicting occupancy in a given cell type, that peaks should be interpreted with accessibility as a covariate, and that the natural next step, pursued in the following weeks, is to supply accessibility data as an input or to model accessibility from sequence directly.

**Key points:** PBM gives exhaustive quantitative affinity over all fixed-length sequences in vitro; SELEX iteratively enriches high-affinity binders in a genetic-algorithm-like selection, also in vitro; ChIP-seq cross-links, immunoprecipitates and sequences to give genome-wide in-vivo occupancy in natural context; the tension is that in-vitro assays isolate intrinsic preference but ignore chromatin so high-affinity closed sites are wrongly scored, while ChIP-seq confounds affinity with accessibility and with indirect tethered binding, so models partly learn where chromatin is open; in-vitro suits motif learning and in-vivo suits occupancy prediction, peaks need accessibility as a covariate, and the resolution is to supply or model accessibility.

</details>

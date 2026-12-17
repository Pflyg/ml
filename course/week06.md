# Week 6 — Deconvolution of Mixed Transcriptomic Signals

**Course week:** ML4Genomics, ETH Zürich — Week 6.
**Source:** structure and self-check questions from [julencw/ml4genomics-eth](https://github.com/julencw/ml4genomics-eth) (Autumn 2024 course notes), expanded here.
**Related pages:** [CIBERSORT](papers/cibersort.md), [BayesPrism](papers/bayesprism.md), [cell2location](papers/cell2location.md), [Deconvolution benchmark](papers/deconvolution-benchmark.md), [14 years of deconvolution](papers/deconvolution-14-years.md), [Statescope](papers/statescope.md), [CDState](papers/cdstate.md), [DeOPUS](papers/deopus.md), [DECONVersation](papers/deconversation.md).
**Keywords:** deconvolution, bulk RNA-seq, cell type proportions, cocktail party problem, matrix factorisation, ICA, FastICA, NMF, alternating least squares, CIBERSORT, support vector regression, MuSiC, weighted least squares, EPIC, reference-based deconvolution, blind source separation, tumour microenvironment, log transformation, choosing k

> **🔑 WHAT → WHY → HOW**
>
> | | |
> |---|---|
> | **What** | Recover cell-type proportions (and profiles) from a bulk measurement that averages over a mixture |
> | **Why** | Tissue composition carries clinical signal — **tumour microenvironment composition correlates with outcome and therapy response** |
> | **How** | Matrix factorisation: **blind** (ICA, NMF) when no reference exists, **reference-based** (CIBERSORT, MuSiC, EPIC) when one does |

> **TL;DR.** Bulk RNA-seq measures the **average** over a mixture, so the model is $X = SP$: observed expression equals cell-type-specific profiles times proportions. If $S$ is known you solve a regression for $P$; if neither is known you have blind source separation — the **cocktail party problem** — and must add an assumption (independence for ICA, non-negativity for NMF) to make the factorisation identifiable at all.

> **🧭 HOW TO USE THIS.** The reference for the classical deconvolution methods the site's paper pages assume. Be ready to (i) say what the inferred sources correspond to, (ii) justify linearity, (iii) decide raw versus log-transformed input and explain the tension, (iv) choose k, and (v) say when blind beats reference-based.

---

## 1. Why bulk at all

| | Bulk RNA-seq | scRNA-seq |
|---|---|---|
| **Measures** | Average expression over the sample | Expression per individual cell |
| **Cost / depth** | Cheaper, less sequencing depth needed | More expensive |
| **Resolution** | Cannot identify individual cell types | Identifies cell types and cell-to-cell variability |
| **Logistics** | **Samples can be stored long before library prep** | Needs fresh or carefully preserved material |

⚖️ **That last row is why deconvolution still matters** even though single-cell exists. Decades of archived bulk samples — including every large clinical cohort with survival follow-up, such as TCGA — cannot be re-run as single-cell. Deconvolution is how composition is recovered from data that already exists and whose outcomes are already known.

---

## 2. The model

🧮 **Matrix factorisation.** $X = SP$, where $X$ is genes × samples (observed bulk), $S$ is genes × cell types (**signature** / cell-type-specific profiles), $P$ is cell types × samples (**proportions**).

| Setting | Known | Solve for | Name |
|---|---|---|---|
| **Supervised / reference-based** | $S$ (from scRNA-seq or sorted references) | $P$ | A constrained regression |
| **Blind / unguided** | Neither | Both | Blind source separation |

🧮 **The cocktail party problem.** Several speakers, several microphones, each microphone records a mixture; recover the individual voices. Transcriptomics is the same algebra with cell types for speakers and genes for microphones.

---

## 3. Blind deconvolution

### ICA

🧮 **Independent Component Analysis** assumes the sources — the cell-type expression profiles — are **statistically independent**, and finds the unmixing that maximises independence (equivalently, non-Gaussianity). **FastICA** is the standard efficient implementation.

### NMF

🧮 **Non-negative Matrix Factorisation** instead requires both factors to be **non-negative**, and that constraint alone is enough to make the factorisation nearly unique and the parts additive. Usually solved by **Alternating Least Squares**: fix $S$, solve for $P$; fix $P$, solve for $S$; repeat.

⚖️ **NMF is the better-motivated of the two biologically**, because expression levels and proportions are both non-negative quantities and nothing can subtract from a mixture. ICA's independence assumption is biologically false — cell types share housekeeping programmes and co-vary with tissue state — whereas non-negativity is biologically true by construction.

⚖️ **What the assumption is actually doing.** $X = SP$ is not identifiable without one: for any invertible $A$, $(SA)(A^{-1}P)$ fits equally well. **Independence or non-negativity is what picks one factorisation out of an infinite family**, so the assumption is not a technical convenience — it *is* the model, and the recovered components are only meaningful to the extent it holds.

---

## 4. Reference-based deconvolution

| Method | Estimator | Designed for |
|---|---|---|
| **[CIBERSORT](papers/cibersort.md)** | **Support vector regression** against a signature matrix of known cell types | General use; heavily used in cancer research for immune composition of the tumour microenvironment. Robust **when the reference profiles are well matched** |
| **MuSiC** | **Weighted least squares** using scRNA-seq as the reference, weighting genes to account for inter-sample variability and cross-tissue heterogeneity of cell types | Settings where the reference and the target differ in state |
| **EPIC** | Probabilistic model with reference profiles that **include immune and cancer-associated cell types**, and an explicit allowance for an uncharacterised fraction | **Tumour samples** specifically |

⚖️ **The shared failure mode is reference mismatch.** All three assume the signature describes the cells actually present. Malignant cells differ between patients, so no reference profile fits them — which is why EPIC allows an unknown fraction, why [BayesPrism](papers/bayesprism.md) models malignant cells separately, and why [CDState](papers/cdstate.md) drops the reference for malignant states altogether. The [benchmark page](papers/deconvolution-benchmark.md) quantifies how much of the apparent difference between methods is really reference choice.

---

## Understanding questions

**Q1.** What do the sources inferred by blind deconvolution of bulk RNA-seq correspond to?

<details>
<summary>Show answer & key points</summary>

**Answer.** Nominally they correspond to cell-type-specific gene expression profiles, that is, the columns of the signature matrix, each being the transcriptional signature of one component of the mixture, with the accompanying coefficients giving the proportion in which each component contributes to each sample. In practice the honest answer is that they correspond to independent or non-negative axes of variation in the data, which may or may not be cell types. A component may capture a cell type, but it may equally capture a cell state shared across several types such as proliferation or hypoxia, a technical artefact such as a batch or a library-size effect that survived normalisation, a tissue-level programme such as an immune infiltration gradient, or a mixture of two cell types that always co-occur in the sampled tissue and are therefore not separable from the data. This matters because interpretation of blind components is not part of the model: the components emerge unlabelled and are identified as cell types afterwards by checking which marker genes load onto them, exactly as chromatin states are named after the fact. There is a further consequence for the proportions. Because the factorisation is determined only up to scaling between the two factors, a component's coefficients are proportional to abundance rather than equal to it unless a normalisation is imposed, so blind methods generally give relative rather than absolute proportions and cannot distinguish a cell type being twice as abundant from its profile being twice as highly expressed. Reference-based methods avoid both problems by fixing the signature, at the cost of being confined to the cell types the reference contains.

**Key points:** nominally cell-type-specific expression profiles with coefficients as proportions; in practice independent or non-negative axes of variation that may instead be cell states such as proliferation or hypoxia, surviving technical artefacts, tissue-level programmes such as infiltration gradients, or inseparable always-co-occurring type pairs; components emerge unlabelled and are identified afterwards by marker loading, as with chromatin states; scaling indeterminacy between factors means coefficients are relative not absolute, so abundance and expression magnitude are confounded; reference-based methods fix the signature and avoid both issues but are confined to the reference's cell types.

</details>

**Q2.** Why does a linear decomposition make sense here?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because of how the measurement is physically produced. A bulk RNA-seq library is prepared from a lysate of many cells, so the transcripts counted for a gene are the sum of the transcripts contributed by every cell in the sample. If the cells belong to a small number of types, each with a characteristic per-cell expression profile, then the total for a gene is the sum over types of that type's per-cell level multiplied by the number of cells of that type, which after normalisation is exactly a weighted sum of type profiles with the weights being proportions. The linear model is therefore not an approximation chosen for convenience but a direct consequence of the additivity of molecule counts, which is also why the weights are constrained to be non-negative and to sum to one, and why non-negative matrix factorisation is considered the biologically appropriate blind method. Three qualifications complete the answer. First, additivity holds for counts, so it holds on the raw or linearly normalised scale and is broken by the logarithm, since the log of a sum is not the sum of logs, which is the source of the tension in the next question. Second, cells differ in total RNA content, so a cell type with more RNA per cell contributes disproportionately and the recovered weights are proportions of messenger RNA rather than of cells unless cell-size factors are supplied, which is a known bias when, for example, large tumour cells are mixed with small lymphocytes. Third, the model assumes each type's profile is the same in the mixture as in the reference, whereas cells alter expression in response to their environment, so the linearity of the mixing is sound while the constancy of the profiles is the assumption that actually fails.

**Key points:** bulk libraries come from a lysate so counts for a gene are the sum over cells, giving a weighted sum of per-type profiles with proportions as weights; additivity of molecule counts makes linearity a consequence rather than an approximation, which also justifies non-negativity and the sum-to-one constraint and motivates NMF; qualifications are that additivity holds on the count scale and is broken by the logarithm since the log of a sum is not the sum of logs; cells differ in RNA content so weights are mRNA proportions not cell proportions without size factors, biasing mixtures of large tumour cells and small lymphocytes; and the mixing linearity is sound while the assumption that profiles are constant between reference and mixture is what fails.

</details>

**Q3.** For blind deconvolution, should one decompose raw values (FPKM/RPKM) or log-transformed values?

<details>
<summary>Show answer & key points</summary>

**Answer.** The course's answer is the log-transformed values, because the logarithm stabilises variance and reduces the dominance of highly expressed genes, making the data better suited to statistical modelling, and because it corrects the strong right skew of raw RNA-seq measurements, which otherwise lets a handful of extremely abundant transcripts determine the factorisation. In practice this is the usual recommendation for blind methods such as independent component analysis, whose non-Gaussianity objective is badly served by a few enormous values, and it is why the transformation is standard across exploratory analysis of expression data. The tension worth stating explicitly is that the transformation conflicts with the mixing model. Mixing is additive on the count scale, since a bulk measurement is a sum over cells, but the logarithm does not commute with addition, so a strictly linear decomposition of log-transformed data no longer corresponds to the physical mixture and the recovered coefficients are not proportions in the arithmetic sense. The practical resolution depends on the purpose. If the goal is to discover and interpret axes of variation, which is the usual goal of blind decomposition, the log scale is right because numerical behaviour and interpretability of components dominate. If the goal is to estimate quantitative proportions, the linear scale is right because that is the scale on which the model holds, which is why reference-based methods that report proportions, such as support-vector-regression and weighted-least-squares approaches, operate on linear-scale data. A reasonable summary is therefore to use log-transformed values for blind exploration and linear-scale values whenever the numbers reported are intended as abundances.

**Key points:** log-transformed, because it stabilises variance, reduces dominance of highly expressed genes and corrects right skew, which particularly matters for ICA's non-Gaussianity objective; the tension is that mixing is additive on the count scale while the logarithm does not commute with addition, so a linear decomposition of logged data no longer matches the physical mixture and coefficients are not arithmetic proportions; resolve by purpose, using the log scale for discovering and interpreting axes of variation and the linear scale for quantitative proportion estimation, which is why reference-based methods reporting proportions work on linear-scale data.

</details>

**Q4.** If three cell types were experimentally mixed, what k should be used for blind deconvolution?

<details>
<summary>Show answer & key points</summary>

**Answer.** Three, because the number of components should match the number of sources in the mixture, and in a controlled experiment where the mixture was constructed from three purified populations that number is known. Setting it correctly matters in both directions. Too few components forces the method to merge sources, so one component becomes a blend of two cell types and neither is recovered cleanly, and the proportions attributed to the blend are uninterpretable. Too many components forces the method to split sources, so a single cell type is divided across two components, often along an axis that reflects a state gradient or residual technical variation within that population rather than any real distinction, and the apparent proportions are then divided arbitrarily between them. A complete answer should add two practical points. First, even with the correct number, a controlled three-way mixture may still not be separable if two of the populations have highly similar expression profiles, since similarity rather than count is what limits identifiability, and the recovered components will then be rotations within the shared subspace rather than the true profiles. Second, the controlled setting is exactly where blind methods should be validated, because the ground-truth proportions are known by construction, and reporting recovery of known mixing ratios is far stronger evidence than any internal consistency measure; this is why synthetic and experimental mixtures of sorted populations are the standard benchmark for deconvolution and why benchmark studies build their evaluation on them.

**Key points:** three, since the component count should match the number of sources, which is known by construction in a controlled mixture; too few merges sources into uninterpretable blends, too many splits one type across components along a state gradient or residual technical axis with arbitrarily divided proportions; even with the right number, highly similar profiles limit identifiability so components become rotations within a shared subspace; the controlled setting is where blind methods should be validated since ground-truth ratios are known, making recovery of known mixing ratios far stronger evidence than internal consistency, which is why sorted-population mixtures are the standard benchmark.

</details>

**Q5.** Do we generally know how many components to expect in real settings?

<details>
<summary>Show answer & key points</summary>

**Answer.** No. In real tissue the number of distinct cell types present is not known in advance, partly because tissues are more heterogeneous than any annotation admits, partly because the boundary between a cell type and a cell state is itself a matter of definition rather than fact, so the question of how many types there are has no unique answer, and partly because rare populations may be present at proportions too low to be recoverable at all, which means the effective number of separable components is smaller than the number of types actually present. Methods such as non-negative matrix factorisation and independent component analysis can be used to help infer the number during the decomposition, typically by fitting across a range of values and choosing by reconstruction error, by stability of the components across resampling, or by cophenetic-correlation-style consistency criteria, and this is the course's stated answer. But the limits of those criteria should be acknowledged, since reconstruction error decreases monotonically with the number of components and so cannot by itself identify a correct value, and stability criteria favour conservative solutions that merge genuinely distinct but correlated populations. The practical consequence, and the honest conclusion, is that the component count is a tuning parameter whose value changes the interpretation, so results should be reported across a range rather than at a single chosen value, and conclusions that hold only at one setting should be treated as artefacts of that setting. This is the same structural problem as choosing the number of chromatin states or clusters, and it has the same resolution: report the sensitivity curve, not the point estimate.

**Key points:** no, because tissue heterogeneity exceeds annotation, the type-versus-state boundary is definitional rather than factual so the count has no unique answer, and rare populations may be unrecoverable, making the separable number smaller than the number present; NMF and ICA can help infer it by fitting across a range and selecting on reconstruction error, resampling stability or cophenetic consistency; but reconstruction error falls monotonically and cannot identify a value, and stability criteria favour conservative solutions merging correlated populations; the component count is a tuning parameter that changes interpretation, so report across a range and distrust conclusions holding at one setting, the same problem and resolution as choosing chromatin-state or cluster numbers.

</details>

**Q6.** When would blind deconvolution be a better choice than a reference-based method like CIBERSORT?

<details>
<summary>Show answer & key points</summary>

**Answer.** Whenever a trustworthy reference does not exist or cannot be assumed to describe the cells present. The clearest cases are tissues and organisms that have not been characterised at single-cell resolution, rare diseases where no matched reference cohort exists, and novel or engineered experimental systems such as organoids or perturbed cultures whose cells do not correspond to any catalogued type. A second and practically more common case is a sample containing cells whose profiles cannot be referenced in principle: malignant cells differ substantially between patients because each tumour carries its own alterations, so no fixed signature describes them, which is why tumour-oriented methods allow an uncharacterised fraction and why reference-free approaches to malignant state exist. A third case is when the question itself concerns the unexpected, since a reference-based method can only report proportions of the types in its signature and is structurally incapable of revealing a population that is not there, so any genuinely unknown component will be silently redistributed among the reference types and appear as a shift in their proportions rather than as a new entity. A fourth is when the reference and the sample differ in condition, because cells change expression with their environment and a signature derived from healthy or cultured cells may misfit cells in diseased tissue, in which case blind decomposition at least does not impose the mismatched profiles. The trade-off should be stated: blind methods buy this openness at the cost of identifiability and interpretation, since components emerge unlabelled, up to scaling, and may correspond to states or artefacts rather than types, so where a well-matched reference does exist it is generally the stronger choice.

**Key points:** when no trustworthy reference exists or it cannot be assumed to describe the cells present, as in uncharacterised tissues or organisms, rare diseases, and novel systems such as organoids or perturbed cultures; when cells are unreferenceable in principle, notably patient-specific malignant cells, hence uncharacterised fractions and reference-free malignant-state methods; when the question concerns the unexpected, since reference-based methods can only report their signature's types and silently redistribute an unknown population as shifts in the others; when reference and sample differ in condition since cells change expression with environment; the trade-off is that blind methods gain openness but lose identifiability and interpretability, with unlabelled components up to scaling that may be states or artefacts, so a well-matched reference is generally stronger.

</details>

**Q7.** Describe, in your own words, the strategies available for deconvolving bulk transcriptomic signals.

<details>
<summary>Show answer & key points</summary>

**Answer.** All of them start from the same model, that the observed bulk expression matrix is the product of a matrix of cell-type-specific profiles with a matrix of proportions, and they differ in what is assumed known. Reference-based deconvolution fixes the profiles from an external source, typically single-cell data or sorted populations, and solves a constrained regression for the proportions, with support vector regression used by one widely adopted method, weighted least squares using single-cell references and gene weighting to handle cross-sample and cross-tissue variability used by another, and a probabilistic formulation including immune and cancer-associated profiles together with an allowance for an uncharacterised fraction used by a third for tumours. Blind deconvolution assumes neither factor and must impose an assumption to make the factorisation identifiable at all, since the product is invariant to inserting any invertible matrix and its inverse between the factors: independent component analysis imposes statistical independence of the sources, while non-negative matrix factorisation imposes non-negativity on both factors, which is the biologically truer constraint since expression and proportions cannot be negative and nothing subtracts from a mixture, and is typically solved by alternating least squares. Hybrid strategies sit between the two, using single-cell data to build or refine references, allowing the signature to be adjusted during fitting so that reference profiles can adapt to the sample's condition, modelling some populations with a reference and others without, as tumour methods do for malignant cells, or combining supervised estimates with unsupervised residual analysis to detect what the reference missed. The choice is governed by whether a reference exists and whether it can be trusted to match the sample, and the recurring failure across the whole family is reference mismatch rather than estimator choice, which benchmark studies find explains much of the apparent difference between methods.

**Key points:** all share the model of bulk expression as profiles times proportions, differing in what is assumed known; reference-based methods fix profiles from single-cell or sorted data and regress for proportions, with support vector regression, weighted least squares with gene weighting for cross-sample and cross-tissue variability, and a probabilistic tumour-oriented model with an uncharacterised fraction; blind methods assume neither and must impose an assumption for identifiability since the product is invariant to an inserted invertible matrix, using independence for ICA or non-negativity for NMF, the latter biologically truer and solved by alternating least squares; hybrids build or refine references from single-cell data, let signatures adapt to condition, model some populations referenced and others not as tumour methods do, or add residual analysis to catch what the reference missed; the choice turns on reference existence and trustworthiness, and reference mismatch rather than estimator choice is the recurring failure, explaining much of the apparent between-method difference in benchmarks.

</details>

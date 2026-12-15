# Basset: Learning the Regulatory Code of the Accessible Genome

**Paper:** Kelley, D. R., Snoek, J. & Rinn, J. L. "Basset: learning the regulatory code of the accessible genome with deep convolutional neural networks." *Genome Research* 26, 990–999 (2016). [doi:10.1101/gr.200535.115](https://doi.org/10.1101/gr.200535.115)
**Lecture link:** L4 ("Basset (2016): learning the regulatory code of the accessible genome"). Same author line as [Basenji](papers/basenji.md) and [Borzoi](papers/borzoi.md); contemporaneous with [DeepSEA](papers/deepsea.md).
**Keywords:** DNase I hypersensitivity, DHS, chromatin accessibility, 600 bp input, 164 cell types, multi-task CNN, Bayesian hyperparameter optimisation, Spearmint, first-layer filters as PWMs, motif annotation, in silico saturation mutagenesis, latent potential, GWAS variant scoring, causal versus LD SNPs, cell-type-specific accessibility

> **TL;DR.** Basset trains a **multi-task CNN** to predict, from **600 bp** of DNA around a DNase hypersensitive site, whether that site is accessible in each of **164 cell types** profiled by ENCODE and Roadmap. It is the accessibility counterpart of DeepSEA, with two contributions that mattered for the field: **Bayesian hyperparameter optimisation** instead of hand-tuning, and the demonstration that **first-layer filters can be read as PWMs and annotated against motif databases**. Predicted accessibility differences between alleles were larger for **likely causal GWAS SNPs** than for neighbouring SNPs in linkage disequilibrium with them.

---

## 1. Background: why accessibility

Proteins can only act on DNA they can reach. **DNase I hypersensitivity** marks nucleosome-depleted, protein-bound regulatory DNA, and the set of hypersensitive sites differs strikingly between cell types, which is why accessibility is the single most informative cheap assay about cell-type-specific regulation. The biological question Basset asks is whether the *code* for accessibility — which sequences are open in which cell types — is learnable from sequence alone.

The practical motivation is variant interpretation: a non-coding variant that changes accessibility in a disease-relevant cell type is a candidate causal variant, and a model that predicts accessibility per cell type gives that annotation for **every possible** variant, including those never observed.

## 2. Inputs → outputs

| | Content |
|---|---|
| Input | One-hot DNA, **600 bp** × 4, extracted around the **midpoint of each DHS** (hg19) |
| Output | **164** sigmoid outputs, one per cell type: is this site accessible here? |
| Labels | The union of DHSs across experiments defines the example set; each example is labelled positive in the cell types whose peaks it overlaps |
| Loss | Sum of binary cross-entropies across the 164 tasks |
| Architecture | Three convolution + ReLU + max-pool blocks → two fully connected layers → 164 outputs |
| Split | Held-out chromosomes |

⚖️ **Why centre on DHS midpoints rather than tile the genome?** Tiling would produce overwhelming class imbalance and spend nearly all compute on inert sequence. Centring on the union of DHSs turns the problem into the sharper and more useful question *given that this is a regulatory site somewhere, where is it active?* The cost is that the model never learns to distinguish regulatory from non-regulatory sequence, so applying it to arbitrary genomic windows is out of distribution.

## 3. Method details worth knowing

**3.1 Bayesian hyperparameter optimisation.** Rather than hand-tuning, the authors used Gaussian-process-based optimisation (Spearmint, co-authored by Snoek) over filter counts, filter widths, pooling widths, layer count, dropout and learning rate. This was a methodological statement: for this problem the architecture *search* contributes more than architectural novelty, a point later confirmed systematically (see [CNN architecture optimisation](papers/cnn-architecture-optimization.md) and [ASAP](papers/asap.md)).

**3.2 Filters as motifs.** Each first-layer filter is converted to a PWM by collecting the sequence windows that activate it above a threshold and computing the position frequency matrix of those windows, then compared with known motifs (for example with TOMTOM against JASPAR/CIS-BP). A substantial fraction of filters match known TF motifs, and the rest include composite or low-complexity patterns. The **influence** of a filter is measured by setting its output to its mean (nullifying it) and recording the loss in predictive accuracy per cell type, which links specific motifs to specific cell types.

**3.3 In silico saturation mutagenesis.** Every base of a region is substituted with each alternative and the model re-run, producing a per-base, per-cell-type map of predicted accessibility change. This both localises the driving motifs and provides the variant score.

**3.4 "Latent potential".** Because the model predicts accessibility in all 164 cell types for any sequence, it reports not only what a variant does in the observed cell type but also what it would do in cell types where the site is currently closed, which the authors call annotating a mutation's influence on **latent potential** for accessibility.

## 4. Results

- Accurate prediction of cell-type-specific accessibility on held-out sequence, with performance varying by cell type and by how distinctive its accessibility landscape is.
- Learned filters recapitulate known motifs, and filter-influence analysis assigns the expected lineage-defining factors to the expected cell types.
- **GWAS analysis:** for trait-associated loci, SNPs that are likely causal (by fine-mapping) show larger predicted accessibility changes than nearby SNPs in high linkage disequilibrium with them. This is the paper's key variant-level evidence, and it is a good example of a well-chosen control: the comparison is *within* a locus, so it cannot be explained by which loci are regulatory.

## 5. Limitations

- **600 bp local window:** no distal context and no target-gene assignment.
- Trained on **DHS-centred** examples, so predictions on arbitrary sequence are out of distribution.
- **Binary peak labels** per cell type: no quantitative signal, no profile shape, no footprints. (Basenji moved to quantitative coverage; BPNet and ChromBPNet to base resolution.)
- No correction for **DNase cleavage bias**, so learned filters may partly reflect enzyme preference; this is exactly what ChromBPNet later factorises out.
- Cell-type coverage is uneven and dominated by cell lines; tasks are correlated, so the effective number of independent tasks is far below 164.
- Accessibility is a proxy: a predicted change in openness is not a measured change in transcription.

## 6. Exam-style questions

**Q1.** What is the input and output of Basset, and what biological question does that framing answer?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The input is a six-hundred-base-pair one-hot encoded DNA sequence taken around the midpoint of a DNase hypersensitive site, and the output is one hundred and sixty-four probabilities, one for each profiled cell type, giving the model's estimate that the site is accessible in that cell type. Because the example set consists of the union of hypersensitive sites across experiments, the framing does not ask whether a piece of sequence is regulatory at all, but rather, given that it is a regulatory site in some cell type, in which cell types it is open, which is the question of cell-type-specific regulatory activity.

**Grading keywords:** 600 bp around DHS midpoint (0.5); 164 per-cell-type accessibility probabilities (0.5); framing is where a known site is active, not whether sequence is regulatory (0.5).

</details>

**Q2.** How are first-layer filters converted into interpretable motifs?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** For each first-layer filter the authors collect the sequence windows across the data whose activation of that filter exceeds a threshold, align them by the position of maximal activation, and compute the position frequency matrix of the aligned windows, which yields a position weight matrix and hence a sequence logo representing what the filter detects. These matrices are then compared against curated motif databases with a motif-similarity tool, so filters can be annotated with the transcription factors whose motifs they match, while filters without a database match are inspected directly and often correspond to composite or low-complexity patterns.

**Grading keywords:** collect high-activation windows (0.5); build PFM/PWM and logo from them (0.5); compare to motif database, unmatched filters inspected (0.5).

</details>

**Q3.** Define "latent potential" as Basset uses it.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because the model predicts accessibility simultaneously in all one hundred and sixty-four cell types for any input sequence, it can be queried about cell types in which the site in question is currently closed. Latent potential refers to a variant's predicted effect on accessibility in those cell types: a mutation may leave the site unchanged in the cell type where it is already open, yet be predicted to create or destroy accessibility in another lineage, revealing a potential regulatory consequence that would only become manifest in that cellular context.

**Grading keywords:** model covers all cell types including closed ones (0.5); effect in cell types where the site is not currently open (0.5); interpretation as context-dependent potential consequence (0.5).

</details>

**Q4.** Why did the authors compare predicted effects of likely causal GWAS SNPs against SNPs in linkage disequilibrium with them, rather than against random SNPs?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Trait-associated loci are not a random sample of the genome: they are enriched for regulatory regions, for accessible chromatin and for particular sequence composition, so comparing associated variants with random genomic variants would mostly measure that enrichment rather than the model's ability to pinpoint the causal base. Variants in strong linkage disequilibrium with the lead variant sit in the same locus and share essentially all of these locus-level properties while differing in whether they are themselves causal, so comparing within the linkage-disequilibrium block holds the confounders fixed and tests precisely the claim of interest, namely that the model ranks the causal base above its equally associated neighbours.

**Grading keywords:** associated loci differ from the genome in many ways (0.75); LD partners share locus-level properties, isolating causality (0.75).

</details>

**Q5.** Basset centres examples on DHS midpoints. Explain the consequence for applying the model genome-wide.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because every training example is a regulatory site in at least one cell type, the model has never seen the vast majority of the genome, which is inert, and so it has not learned the distinction between regulatory and non-regulatory sequence. Applied to an arbitrary genomic window it is therefore operating out of distribution and will tend to assign non-trivial accessibility probabilities to sequences that merely resemble regulatory elements in composition. Any genome-wide scan with such a model needs either retraining with genomic background negatives or a separate first-stage classifier that decides whether a window is regulatory at all, and reported performance from the DHS-centred evaluation should not be quoted as genome-wide performance.

**Grading keywords:** no inert sequence in training, no regulatory-versus-not distinction learned (0.75); out-of-distribution genome-wide, false positives (0.5); remedy: background negatives or a first-stage model (0.25).

</details>

**Q6.** Basset uses Bayesian hyperparameter optimisation. What is it, and what evaluation hazard does it create here?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Bayesian hyperparameter optimisation fits a probabilistic surrogate model, typically a Gaussian process, to the mapping from hyperparameter configuration to validation performance, and uses it to propose the next configuration to try by balancing exploration of untested regions against exploitation of promising ones, so good settings are found with far fewer training runs than a grid or random search would need. The hazard is selection bias: the best validation score across many proposed configurations is an optimistically biased estimate of true performance, and in genomics the bias is amplified because sequences in the validation set are often related to training sequences through repeats, paralogues or overlapping regions. The control is to run the entire search on training and validation chromosomes only and to evaluate the single chosen configuration once on held-out test chromosomes, with baselines given a comparable search budget.

**Grading keywords:** surrogate model proposing configurations, sample-efficient (0.75); best-of-many validation score is biased, dependent sequences worsen it (0.5); untouched test chromosomes and equal budget for baselines (0.25).

</details>

**Q7.** Both Basset and DeepSEA appeared in 2015–2016 with multi-task CNNs. State the substantive difference in what they predict and why it matters for variant interpretation.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** DeepSEA predicts nine hundred and nineteen chromatin features spanning transcription-factor binding, histone marks and DNase hypersensitivity across cell types from a one-kilobase window, whereas Basset predicts a single kind of read-out, DNase accessibility, across one hundred and sixty-four cell types from a six-hundred-base-pair window centred on hypersensitive sites. For variant interpretation the difference is one of breadth against focus: DeepSEA tells you which molecular feature a variant perturbs, including which specific factor's binding may be affected, but leaves the analyst to combine hundreds of correlated changes, whereas Basset gives a cleaner, directly comparable cell-type profile of a single interpretable quantity, which makes it straightforward to ask in which tissue a variant acts but silent about the mechanism, since many different factors can open the same site.

**Grading keywords:** many feature types versus one feature across cell types (0.75); interpretation trade-off, mechanism versus clean cell-type profile (0.75).

</details>

**Q8.** Basset's learned filters are claimed to recover transcription-factor motifs. Give two reasons such filters can be misleading as biology.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** First, the model is trained on DNase data whose cleavage has a sequence preference of its own, and because Basset contains no explicit bias model, filters can capture the enzyme's preferred cut context rather than a transcription-factor binding site; this is precisely the artefact that ChromBPNet later removes by fitting a frozen bias model on non-peak background. Second, a motif logo recovered from a filter shows what activates a unit, not what the network relies on for its prediction: a filter can match a well-known motif yet contribute little, while important sequence features can be distributed across several filters and deeper layers and therefore never appear as a clean first-layer logo, which is why later work uses contribution-based methods such as DeepLIFT with TF-MoDISco instead. A further caveat is that paralogous factors share motifs, so a matched logo identifies a motif family rather than the specific factor acting in that cell type.

**Grading keywords:** uncorrected enzyme cleavage bias (0.75); activation is not contribution, distributed representations, contribution-based alternatives (0.75); motif families rather than specific factors (0.25).

</details>

**Q9.** You must predict, for a new primary cell type with only ATAC-seq available, which of a set of candidate variants will change accessibility. Explain how you would proceed with the models on this site and what you would trust.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Basset itself cannot be applied directly, because it has a fixed set of output cell types and no mechanism for conditioning on a new one, so I would use it only if the new cell type is well represented by one of its existing tasks. The better approach is a model that takes the new cell type's own accessibility as input or that can be fitted to it: ChromBPNet can be trained directly on the new ATAC data and scores variants at base resolution with its bias model removed, which is the most defensible route for local accessibility changes, while EPCOT or UniversalEPI can take the ATAC track as input if a question about downstream expression or contacts is also needed. In interpreting results I would trust the relative ranking of variants within a locus more than absolute effect sizes, I would require that the predicted effect be concentrated on a recognisable motif of a factor expressed in that cell type, and I would check read depth, since ChromBPNet's performance degrades substantially at shallow coverage. Validation would come from allele-specific accessibility in heterozygotes and, for top candidates, a reporter assay or base editing.

**Grading keywords:** Basset has fixed cell-type outputs, cannot condition on a new one (0.5); train ChromBPNet on the new ATAC, or use ATAC-conditioned models for other questions (0.75); trust within-locus ranking, require motif and expression consistency, check depth, validate allele-specifically (0.75).

</details>

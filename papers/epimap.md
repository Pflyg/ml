# EpiMap: Regulatory Genomic Circuitry of Human Disease Loci

**Paper:** Boix, C. A., James, B. T., Park, Y. P., Meuleman, W. & Kellis, M. "Regulatory genomic circuitry of human disease loci by integrative epigenomics." *Nature* 590, 300–307 (2021). [doi:10.1038/s41586-020-03145-z](https://doi.org/10.1038/s41586-020-03145-z)
**Lecture link:** L4 (chromatin states). Built on [ChromHMM](papers/chromhmm.md); the data resource companion to [ENCODE cCREs](papers/encode-ccres.md).
**Keywords:** epigenome imputation, ChromImpute, ChromHMM, chromatin states, histone marks, H3K27ac, H3K4me1, H3K4me3, H3K27me3, enhancers, enhancer modules, enhancer-gene links, GWAS enrichment, heritability partitioning, ENCODE, Roadmap, 800 biosamples, tissue of action, upstream regulators, target genes

**2026:** [the brain enhancer caQTL cohort](papers/brain-caqtl.md).


> **🧭 EXAM USE.** EpiMap is the **imputation-then-annotation** resource. Know (i) why imputation is needed (the biosample × mark matrix is mostly empty), (ii) how imputation works and its central risk, (iii) the chain from enhancer modules to GWAS interpretation — tissue, regulator, target gene.

---

## 0. The paper section by section

| Paper section | What it does | Covered in |
|---|---|---|
| **Abstract / Introduction** | Most GWAS variants are non-coding and uninterpretable from annotation alone; interpreting them needs chromatin annotation across *many* biosamples, but the biosample × mark matrix is mostly empty, so comparative analysis is blocked before it starts | §1 |
| **Results 1 — uniform processing and imputation** | Reprocess all observed histone ChIP and DNase data through one pipeline, then impute every missing mark–biosample track, yielding a complete matrix of ~8,000 tracks over ~800 biosamples | §2, steps 1–2 |
| **Results 2 — chromatin states** | Run an HMM (ChromHMM) over the now-complete marks to label the genome in each biosample: active promoter, strong and weak enhancer, transcribed, Polycomb-repressed, heterochromatin, quiescent | §2, step 3 |
| **Results 3 — enhancer modules** | Cluster enhancers by their activity pattern **across biosamples**, giving tissue- and programme-level units rather than isolated elements | §2, step 4 |
| **Results 4 — enhancer–gene links** | Correlate enhancer activity with gene expression across biosamples, combined with genomic distance, to nominate candidate target genes | §2, step 5 |
| **Results 5 — GWAS interpretation** | Test trait-associated variants for enrichment in each tissue's and module's enhancers, producing the **tissue of action → upstream regulator → target gene** chain for a locus | §2, step 6 |
| **Discussion** | A comprehensive resource for mechanistic interpretation of disease loci, with imputation as the enabling compromise | §3 |
| **Methods** | ChromImpute-style regression ensembles, state model parameters, module clustering, link scoring, enrichment testing | §2 |

**How the Results work as an argument.** Each stage is a *prerequisite* for the next rather than an independent finding, which is unusual and worth saying: imputation exists only to make states comparable across biosamples; comparable states exist only to make modules definable; modules exist to give enrichment testing enough power and an interpretable unit; and the whole stack exists to produce the three-part mechanistic hypothesis in Results 5. The consequence is that **the imputation's weaknesses propagate all the way to the GWAS conclusions**, so the honest critique of this paper attacks step 2 rather than step 6 — which is why §3's first limitation is the one to lead with.

---

## 0b. The problem, in plain terms

🧮 **Picture the data as a matrix.** Rows are **biosamples** (cell types, tissues, states); columns are **assays** (DNase accessibility, H3K27ac, H3K4me1, H3K4me3, H3K27me3, and so on). Each cell of the matrix is one experiment someone did or did not perform. **The matrix is mostly empty**: a few biosamples are richly profiled, most have two or three assays, and the pattern of what exists is driven by what was cheap, available and fashionable — not by what would be scientifically informative.

🧮 **Why emptiness is fatal for the questions people want to ask.** Almost every use of this data is **comparative**: in which tissues is this enhancer active, which marks distinguish these two cell states, does this GWAS variant fall in an element active in the relevant cell type. A comparison across biosamples requires the **same assays** in each, and the matrix does not supply them. So the analysis is forced down to the small complete sub-matrix, discarding most of the data and most of the biosamples.

⚖️ **EpiMap's move is to fill the matrix by prediction.** Learn, from the biosamples where several assays exist, how assays relate to one another and how biosamples relate to one another, then **impute the missing entries**. The outputs are a complete biosample × assay matrix of tracks, and on top of it enhancer modules and enhancer–gene links.

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Input** | The observed, **incomplete** matrix of epigenomic tracks across many biosamples and a panel of assays |
> | **Step 1 — imputation** | Predict every missing biosample × assay track, exploiting correlation **across assays within a biosample** and **across biosamples for an assay** |
> | **Step 2 — elements** | Call enhancers on the completed matrix, giving a comparable element set across all biosamples |
> | **Step 3 — modules** | Cluster enhancers by their **activity pattern across biosamples** into modules with shared tissue specificity |
> | **Step 4 — links** | Connect enhancers to genes by **correlating enhancer activity with gene expression across biosamples** |
> | **Output** | Completed tracks, a comparable enhancer set, enhancer modules, and enhancer–gene links usable to interpret GWAS loci |
> | **Status of each output** | Tracks are **predictions**; links are **correlative** — neither is a measurement |

🧮 **What imputation is and is not.** It is **not** inventing data: the prediction for a missing entry is constrained by the real measurements in that biosample's other assays and by that assay's behaviour in similar biosamples. It **is** an interpolation, and it inherits a specific bias that must be stated: because the model learns that biosamples resembling one another in measured assays also resemble one another in unmeasured ones, **imputation systematically predicts that a biosample is like its neighbours**, so it will under-represent whatever is genuinely unique about a poorly-profiled biosample. **The imputed track is most reliable exactly where it is least needed, and least reliable exactly where it would be most informative.**

## 0c. Where EpiMap sits among the alternatives

| Resource | Produces | Coverage | Evidence status | Best for |
|---|---|---|---|---|
| **Raw per-experiment peak calls** | One peak set per experiment | Only what was measured | **Measured** | Anything where measurement is required |
| **[ChromHMM](papers/chromhmm.md) / Segway** | A state label at every position, per biosample | Complete *within* a profiled biosample | Measured, but states are model-defined categories | Asking what kind of chromatin a locus is in |
| **[ENCODE cCRE registry](papers/encode-ccres.md)** | A fixed list of elements with stable identifiers | Union across profiled biosamples; **closed vocabulary** | Measured; "candidate" status explicit | A shared reference and a feature space for models |
| **EpiMap** | Completed tracks + modules + **enhancer–gene links** | Extends to **unprofiled** biosample × assay combinations | **Imputed** tracks; **correlative** links | Generating hypotheses, especially tissue-of-action for GWAS loci |
| **[ABC](papers/abc-crispri.md)** | Enhancer–gene scores from activity × contact | Needs accessibility and contact per cell type | Mechanistic model, still predictive | Ranking which enhancer acts on which gene |
| **[CRISPRi](papers/abc-crispri.md)** | Measured effect of silencing one element on one gene | Tiny, one element at a time | **Interventional** — the gold standard | Establishing that a link is real |

⚖️ **How to use the table.** The registry and EpiMap are **complements, not competitors**: the registry is conservative and therefore the better *reference*, while EpiMap is complete and therefore the better *hypothesis generator*, and it additionally supplies the linking step the registry does not attempt. The decisive question to ask of any paper is **whether its claim requires measurement or tolerates inference** — an enrichment analysis over many loci tolerates imputation because errors average out, whereas a claim about one enhancer in one tissue does not, because that single entry may be the one the imputation got wrong.

---

## 1. The problem: a sparse matrix of experiments

ENCODE and Roadmap together measured many histone marks across many biosamples, but **not every mark in every biosample**. The matrix of biosamples × marks is mostly empty: a typical sample has a handful of marks, often only H3K4me3 and H3K27ac, while comprehensive characterisation needs a dozen.

This blocks comparative analysis. ChromHMM assigns a chromatin state by reading the *combination* of marks at a position, so a biosample missing H3K27me3 cannot be given a Polycomb-repressed state at all, and its states are not comparable with a fully measured sample's. Any cross-biosample comparison — which enhancers are active where, which tissue a GWAS signal acts in — therefore requires a **complete, uniformly processed matrix**.

🧮 **Scale of the gap.** With ~800 biosamples and ~10 marks, a complete matrix would need ~8,000 tracks; the observed data cover a fraction of that, so most of the matrix is filled by imputation. That ratio is the reason the imputation risk below is not a technicality.

## 2. The pipeline

### Step 1 — uniform processing
Reprocess all observed histone ChIP-seq and DNase data through one pipeline, so that differences between tracks are not pipeline artefacts.

### Step 2 — imputation (ChromImpute-style)
Predict each missing mark–biosample track from two sources of information:

- **the other marks measured in the same biosample** (marks are correlated: H3K27ac and H3K4me1 co-occur at active enhancers), and
- **the same mark in similar biosamples** (a liver sample's H3K27me3 is informative about another liver sample's).

Regression ensembles combine the two. The result is a complete matrix of ~8,000 tracks.

⚖️ **The central risk, stated precisely.** An imputed track is a prediction from what is typical, so it is **regressed toward the consensus**. Sample-specific or rare regulatory activity — exactly the thing that makes a biosample interesting — is the part least predictable from other samples and is therefore smoothed away. Biases in the observed data propagate into every imputed track that borrows from them. The only honest evaluation is on **held-out observed tracks**, and any downstream result should be checked for whether it survives when restricted to observed data.

### Step 3 — chromatin states
Run an HMM (ChromHMM) over the (now complete) marks to label the genome in each biosample with states: active promoter, strong enhancer, weak/poised enhancer, transcribed, Polycomb-repressed, heterochromatin, quiescent.

🧮 **Why an HMM and not independent per-position labelling.** Chromatin state is spatially correlated — an enhancer is a contiguous stretch of several hundred base pairs, not an isolated position — so a model with a transition structure, in which the state at one bin depends on the state at the previous one, produces coherent segments rather than a speckled annotation, and borrows statistical strength along the genome. The emission model is multivariate over the marks, which is exactly why the complete matrix is required: the state is defined by the *combination* of marks present, so a biosample missing one mark has a different emission space and its states are not the same objects as another biosample's.

⚖️ **What the state layer buys and costs.** It compresses ten continuous tracks into one categorical label per position per biosample, which makes cross-biosample comparison tractable and interpretable. The cost is that the number of states and their interpretation are modelling choices, and that a categorical label discards the quantitative signal — a weak and a strong enhancer may share a state, or be split by a threshold that has no biological referent.

### Step 4 — enhancer modules
Cluster enhancers by their **activity pattern across biosamples**. A module is a set of enhancers that are active in the same tissues, which makes it a tissue- or programme-level unit rather than a single element.

### Step 5 — enhancer–gene links
Correlate enhancer activity with gene expression **across biosamples**, combined with genomic distance. If an enhancer is active in precisely the biosamples where a gene is expressed, it is a candidate regulator of that gene.

🧮 **Why correlation across biosamples rather than within one.** Within a single biosample there is nothing to correlate: the enhancer is either active or not and the gene is either expressed or not, giving one observation. The hundreds of biosamples supply the variation that makes a correlation computable at all, and this is simultaneously the method's power and its sharpest limitation — an enhancer active in *every* biosample has no variance, so it cannot be linked to any gene, and the absence of a link is therefore uninformative rather than evidence against regulation. Constitutively active enhancers, which include many housekeeping promoters' partners, are systematically invisible to this approach.

### Step 6 — GWAS interpretation
Test trait-associated variants for enrichment in the enhancers of each tissue and module. This yields three things for a locus:

| Output | How obtained |
|---|---|
| **Tissue of action** | Which tissue's enhancers the trait's variants are enriched in |
| **Upstream regulators** | Which transcription-factor motifs are enriched in those enhancers |
| **Target gene** | Which gene the implicated enhancer is linked to |

## 3. Limitations

- **Imputation smooths and propagates bias** (above); the fraction of the matrix that is imputed is large.
- **Enhancer–gene links are correlational**, built from co-variation across biosamples plus distance; they do not establish that the enhancer regulates the gene, and they are confounded by the fact that nearby genes in the same tissue co-vary for many reasons. Validation requires CRISPRi, eQTL or reporter evidence.
- **Biosample coverage is biased** toward cell lines and commonly studied tissues, so a trait acting in an under-represented tissue cannot be assigned to it — absence of enrichment is not evidence of absence.
- Chromatin state is a **biochemical** annotation, not proof of function (same caveat as cCREs).
- Correlation across biosamples requires variation across biosamples: an enhancer active everywhere cannot be linked to any gene by this method.
- GWAS enrichment inherits linkage disequilibrium: the enriched enhancer may simply be in LD with the causal variant.

## 4. Exam-style questions

**Q1.** Why does EpiMap impute missing epigenomic tracks?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The matrix of biosamples by histone marks is mostly empty, because most biosamples have only a few marks measured, often just H3K4me3 and H3K27ac, while a comprehensive chromatin annotation requires around ten. This blocks comparative analysis for a specific reason: a chromatin-state model such as ChromHMM assigns a state by reading the combination of marks present at a position, so a biosample lacking H3K27me3 cannot be assigned a Polycomb-repressed state at all and its state annotation is not comparable with that of a fully measured sample. Since the purpose of the resource is to compare enhancer activity across hundreds of biosamples and to ask in which tissue a disease variant acts, a complete and uniformly processed matrix is a prerequisite, and imputing each missing track from the other marks in the same biosample and from the same mark in similar biosamples is how that completeness is obtained; imputation additionally reduces noise in the resulting tracks.

**Grading keywords:** the biosample-by-mark matrix is mostly empty, few marks per sample (0.5); state models read mark combinations, so missing marks make states incomparable, with an example (0.75); comparison across biosamples requires a complete uniform matrix (0.5); imputation also denoises (0.25).

</details>

**Q2.** How does the imputation work?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Each missing track, meaning one mark in one biosample, is predicted using two complementary sources of information. The first is the other marks that were measured in the same biosample, which is informative because marks are correlated with one another: H3K27ac and H3K4me1 co-occur at active enhancers, H3K4me3 marks active promoters, and accessibility accompanies both, so the presence of some marks constrains the likely level of another at the same position. The second is the same mark measured in biosamples similar to the target one, which is informative because related tissues share much of their regulatory landscape, so another liver sample's H3K27me3 predicts a great deal about this liver sample's. Regression ensembles combine predictions from these two sources across the genome, following the ChromImpute approach, and the output is a complete matrix of roughly eight thousand tracks over about eight hundred biosamples and ten marks.

**Grading keywords:** other marks in the same biosample, justified by mark correlation with a concrete example (0.75); the same mark in similar biosamples, justified by shared regulatory landscape (0.75); regression ensembles combining both, ChromImpute-style, yielding a complete matrix (0.5).

</details>

**Q3.** What is the main risk of imputation and how would you assess it?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** An imputed track is a prediction of what is typical given the other marks and similar samples, so it is regressed toward the consensus of the data it was learned from; the consequence is that activity peculiar to one biosample, which is precisely what makes that biosample biologically interesting, is the least predictable component and is therefore the part most likely to be smoothed away, while systematic biases in the observed tracks propagate into every imputed track that borrows from them. There is also a circularity risk in downstream analysis, since clustering biosamples by imputed profiles can recover the similarity structure that the imputation itself used. Assessment requires held-out observed tracks: measured tracks are withheld, imputed, and the imputation compared with the truth, reported not as a single genome-wide correlation, which would be dominated by the easy agreement at constitutive regions, but separately for sample-specific regions, for regions of low signal and for each mark. Beyond that, any substantive downstream conclusion should be repeated using only observed data for the biosamples that have the relevant marks, and should be reported as robust only if it survives.

**Grading keywords:** imputation regresses toward the consensus, so sample-specific activity is smoothed away (0.75); observed-data biases propagate; circularity in clustering (0.5); evaluation on held-out observed tracks stratified by region type and mark, not a single global correlation (0.75); repeat key conclusions on observed data only (0.5).

</details>

**Q4.** What is an enhancer module and why cluster at all?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** An enhancer module is a group of enhancers whose activity pattern across the biosamples is similar, meaning they are active in the same tissues and inactive in the same tissues. Clustering is useful for three reasons. First, it moves the unit of analysis from the single element, whose activity estimate is noisy, to a set of elements whose shared pattern is far better determined, so enrichment tests gain power. Second, a module corresponds to a tissue or a regulatory programme rather than to an arbitrary genomic interval, which makes it interpretable: one can ask which transcription-factor motifs are enriched within a module and thereby identify candidate upstream regulators of that programme. Third, it is the natural unit for GWAS interpretation, since asking whether a trait's variants are enriched in a module answers the question of which programme the trait acts through, whereas asking about individual enhancers would be underpowered and would not generalise.

**Grading keywords:** definition as enhancers sharing an activity pattern across biosamples (0.5); aggregation reduces noise and gains power over single elements (0.5); modules are interpretable as tissues or programmes, enabling motif-based regulator inference (0.75); the natural unit for GWAS enrichment (0.25).

</details>

**Q5.** How are enhancer–gene links derived and why are they not causal?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Links are derived by correlating an enhancer's activity with a gene's expression across the hundreds of biosamples, combined with a constraint on genomic distance, so that an enhancer active in precisely those biosamples in which a gene is expressed becomes a candidate regulator of that gene. They are not causal for several reasons. The evidence is co-variation across samples, and co-variation has many explanations other than regulation: an enhancer and a gene in the same tissue-specific locus will co-vary because both respond to the same upstream tissue identity programme, without the enhancer acting on that gene at all, and neighbouring genes in a co-regulated domain co-vary with each other. The distance constraint means the nearest gene is favoured, which is known frequently to be the wrong target. The method also cannot detect a link for an enhancer that is active in all biosamples, since there is no variation to correlate, so the absence of a link is uninformative. Establishing causality requires perturbation, specifically CRISPR interference or deletion of the enhancer in its native context with measurement of the candidate gene, supported where available by eQTL evidence and reporter assays.

**Grading keywords:** correlation of enhancer activity with gene expression across biosamples plus a distance constraint (0.75); co-variation confounded by shared upstream tissue programmes and co-regulated neighbourhoods (0.75); distance bias toward the nearest gene, which is often wrong; invariant enhancers unlinkable (0.5); causality requires CRISPRi or deletion, with eQTL and reporter support (0.5).

</details>

**Q6.** Explain the chain from a GWAS locus to a mechanistic hypothesis.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The starting point is a set of trait-associated variants, most of which lie in non-coding sequence and therefore have no interpretation from the genome annotation alone. The first step is to ask in which tissue the trait acts, by testing whether the variants are enriched in the enhancers annotated as active in each biosample or module, which converts a statistical association into a statement about a tissue; a trait enriched in liver enhancers is acting through liver regulation. The second step is to ask which upstream regulators are involved, by testing which transcription-factor binding motifs are over-represented in the implicated enhancers, which nominates the factors whose activity the variants plausibly modulate. The third step is to ask which gene is affected, by following the enhancer-gene links from the implicated enhancer to its candidate target. The product is a mechanistic hypothesis of the form that a variant in an enhancer active in a named tissue disrupts a named factor's binding and thereby alters a named gene's expression. Every step is enrichment and correlation rather than demonstration, so the output is an ordered set of hypotheses for experimental testing, and it is constrained by linkage disequilibrium, since the enriched enhancer may merely be in linkage with the causal variant.

**Grading keywords:** tissue of action from enrichment of variants in biosample or module enhancers (0.75); upstream regulators from motif enrichment in those enhancers (0.5); target gene from the enhancer-gene links (0.5); the composite hypothesis stated, and the caveat that each step is correlational and LD-limited (0.5).

</details>

**Q7.** Why does biosample coverage bias matter for the conclusions?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The method can only assign a trait to a tissue that is represented in the collection, and coverage is uneven, being richer for immortalised cell lines and commonly studied tissues than for rare, hard-to-obtain or developmental tissues and for specific cell types within complex organs. The consequence is an asymmetry in what the results can support: enrichment in a well-covered tissue is evidence that the trait acts there, but the absence of enrichment in a tissue is not evidence that the trait does not act there, since it may simply be absent or thinly sampled, so a null result must never be reported as a negative finding. The bias is also positive rather than merely absent, because a trait acting in an unrepresented tissue will tend to be assigned to whichever represented tissue is most similar to it, producing a confident but wrong tissue attribution. Imputation compounds this, because a thinly sampled tissue's tracks are imputed largely from the better-covered tissues it resembles and therefore look more like them than they should. The practical requirements are to report coverage per tissue alongside the enrichment, to treat attributions in sparsely covered areas as provisional, and to check whether a result depends on imputed rather than observed tracks.

**Grading keywords:** coverage is uneven, favouring cell lines and common tissues (0.5); absence of enrichment is not evidence of absence (0.75); traits in unrepresented tissues are misassigned to similar represented ones (0.75); imputation compounds it by pulling sparse tissues toward well-covered ones; report coverage and check observed-only (0.5).

</details>

**Q8.** How does EpiMap relate to the ENCODE cCRE registry?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Both convert the same kind of raw epigenomic data into a reusable annotation of candidate regulatory elements, and both are explicit that their elements are defined by biochemical signal rather than by demonstrated function, but they differ in emphasis. The ENCODE registry defines elements from observed data only, taking representative DNase hypersensitive sites and requiring high accessibility together with high H3K4me3, H3K27ac or CTCF signal, and classifies each element by its signal combination and its distance to a transcription start site, with activity in each biosample annotated separately. EpiMap instead fills in the missing marks by imputation so as to obtain a complete, uniform matrix across around eight hundred biosamples, then applies a chromatin-state model, groups enhancers into modules by their cross-biosample activity patterns, links them to genes by correlation, and uses the result to interpret GWAS loci. The trade-off is therefore comprehensiveness against directness: EpiMap can compare all biosamples at once and supports the tissue-regulator-target chain, but a large fraction of its matrix is predicted rather than measured, whereas the registry is observed throughout but cannot support comparisons that require marks nobody measured. In practice they are complementary, and a result that holds in both is considerably more secure than one that holds in either alone.

**Grading keywords:** both are biochemical candidate-element resources, not functional (0.5); registry built from observed rDHS plus marks with distance-based classes (0.5); EpiMap imputes to completeness, then states, modules, links and GWAS interpretation (0.75); trade-off comprehensiveness versus directness, and the value of agreement between them (0.5).

</details>

**Q9.** Design a validation of an EpiMap enhancer–gene link.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The claim is that a specific enhancer regulates a specific gene in a specific tissue, so the validation has to perturb the enhancer in a cell type where it is annotated as active and measure that gene. The decisive experiment is CRISPR interference, or deletion with Cas9, targeted to the enhancer in its native genomic context in a relevant cell line or primary cell, with quantification of the candidate gene's expression and of the other genes within the surrounding domain, since a real link should move the nominated target and leave neighbours comparatively unaffected. Several controls are needed: non-targeting and distant-locus guides to establish the baseline effect of the perturbation itself; the same perturbation in a cell type in which the enhancer is annotated as inactive, where no effect should be seen, which tests the tissue specificity rather than merely the existence of a link; and perturbation of the nearest gene's promoter-proximal region as a comparison, because distance-based links are biased toward the nearest gene. I would seek converging evidence that does not share the same assumptions, namely whether a variant in the enhancer is an eQTL for the gene in the matching tissue, whether the two regions are in physical contact according to Hi-C or a capture-based assay, and whether the enhancer drives expression in a reporter assay, noting that a reporter tests sufficiency out of context rather than necessity in context. Finally I would state the limits of a positive result: a confirmed link in one cell line is not a claim about every tissue, and the effect size matters, since a statistically detectable but very small change may not be the mechanism behind the disease association.

**Grading keywords:** CRISPRi or deletion of the enhancer in its native context in an active cell type, measuring the target and its neighbours (0.75); controls, non-targeting guides, an inactive cell type for specificity, nearest-gene comparison (0.75); orthogonal convergence from eQTL, physical contact and reporter assays with the sufficiency caveat (0.75); limits of a positive result, cell-type scope and effect size (0.25).

</details>

**Q10.** Describe the data as a matrix and say why its emptiness is fatal.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The data is a matrix whose rows are biosamples, meaning cell types, tissues and states, and whose columns are assays such as DNase accessibility, H3K27ac, H3K4me1, H3K4me3 and H3K27me3, with each cell being one experiment that was or was not performed. The matrix is mostly empty: a small number of biosamples are richly profiled, most have only two or three assays, and the pattern of what exists was determined by what was cheap, available and of interest at the time rather than by what would be scientifically informative, so the missingness is structured rather than random. Emptiness is fatal because almost every use of this data is comparative. Asking in which tissues an enhancer is active, which marks distinguish two cell states, or whether a disease-associated variant falls in an element active in the relevant cell type all require the same assays to be present in every biosample being compared, and the matrix does not supply them. An analyst is therefore forced down to the small complete sub-matrix, discarding most of the data and, more importantly, most of the biosamples, which typically means discarding exactly the primary tissues that motivated the question and retaining the cell lines that were easy to profile. EpiMap's response is to complete the matrix by prediction, learning from biosamples where several assays exist how assays relate within a biosample and how biosamples relate for a given assay, then imputing every missing entry, after which enhancers can be called comparably across all biosamples, clustered into modules by activity pattern, and linked to genes by correlation.

**Grading keywords:** rows are biosamples, columns are assays, cells are experiments performed or not (0.75); mostly empty with structured, convenience-driven missingness (0.75); uses are comparative and require the same assays across biosamples (0.75); the fallback to a complete sub-matrix discards primary tissues and retains easy cell lines (0.5); EpiMap imputes using within-biosample and across-biosample correlation, then calls, clusters and links (0.5).

</details>

**Q11.** What exactly is imputation doing, and what bias does it necessarily have?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Imputation is interpolation under constraints rather than invention. The prediction for a missing biosample-assay entry is constrained from two directions: by the real measurements of other assays in that same biosample, since histone marks and accessibility are correlated with one another at a given locus, and by the behaviour of that assay in biosamples that resemble this one in the assays both have. The necessary bias follows directly from the second constraint. The model learns that biosamples resembling one another in measured assays also resemble one another in unmeasured ones, so its prediction for a poorly profiled biosample is essentially a weighted combination of its better-profiled neighbours, and it will therefore systematically under-represent whatever is genuinely unique about that biosample. The consequence is uncomfortable and should be stated plainly: the imputed track is most reliable exactly where it is least needed, in biosamples that are already well profiled and surrounded by similar ones, and least reliable exactly where it would be most informative, in rare or unusual biosamples whose distinctive biology is the reason anyone wants the data. A second bias compounds this, namely that the reference set of well-profiled biosamples is itself skewed toward cell lines and easily obtained tissues, so the neighbourhood structure the imputation relies on is built from an unrepresentative sample. The assessment procedure is to hold out measured tracks and compare imputation against them, but this must be reported stratified by how well profiled the biosample is and how many similar biosamples exist, because an aggregate accuracy figure is dominated by the easy cases and conceals failure precisely in the regime of interest.

**Grading keywords:** constrained interpolation using within-biosample assay correlation and across-biosample similarity (0.75); the bias is predicting that a biosample resembles its neighbours, under-representing what is unique (0.75); most reliable where least needed and least reliable where most informative (0.75); the reference set is itself skewed toward cell lines, compounding it (0.5); held-out evaluation must be stratified by profiling depth and neighbourhood density (0.5).

</details>

**Q12.** Compare EpiMap with the cCRE registry, ABC and CRISPRi on the evidence scale.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** They occupy four distinct positions. The candidate cis-regulatory element registry is the most conservative: it enumerates a fixed list of elements with stable identifiers, derived from measured accessibility and histone marks, annotates per-biosample activity separately, and makes no claim about which gene any element acts on; its weakness is that it is a closed vocabulary, so anything absent from it is invisible downstream, and its coverage is limited to profiled biosamples. EpiMap sits one step further toward inference: it imputes tracks for unprofiled biosample-assay combinations, which extends coverage beyond measurement, and it supplies enhancer-gene links, which the registry does not attempt, but both additions are inferences and the links in particular are correlative, derived from co-variation of enhancer activity with gene expression across biosamples, which is weak evidence because both quantities are downstream of cell identity and any element open where a gene is expressed will correlate whether or not it acts on that gene. The activity-by-contact model is a further step: it is still predictive, but it is mechanistic rather than purely correlative, scoring a candidate enhancer for a gene by combining the enhancer's activity with its contact frequency with the promoter, which encodes an actual hypothesis about how enhancers work and yields a ranking over candidate elements for a gene. CRISPR interference is the only interventional evidence: it silences one element and measures the effect on one gene, which establishes a causal link, at the cost of being extremely low-throughput and of applying only to elements someone chose to test. The practical reading is that these form a pipeline rather than a competition, with the registry supplying the vocabulary, EpiMap and ABC generating and ranking hypotheses, and CRISPRi testing the ones that matter.

**Grading keywords:** the registry enumerates measured elements with no linking and a closed vocabulary (0.75); EpiMap imputes and links, both inferences, with links correlative and confounded by cell identity (0.75); ABC is predictive but mechanistic, combining activity and contact into a ranking (0.75); CRISPRi is interventional, causal, low-throughput and selection-limited (0.75); they form a pipeline rather than competitors (0.25).

</details>

**Q13.** When does an EpiMap-based conclusion survive the imputation caveat, and when does it not?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The decisive question is whether the claim averages over many entries or depends on one. An enrichment analysis over many loci survives, because errors in individual imputed entries are partly independent and average out, so a finding that disease-associated variants are enriched in enhancers of a particular tissue module can be robust even if any one imputed track is unreliable; the appropriate check is whether the enrichment persists when the analysis is restricted to measured rather than imputed entries, and whether it persists when the most poorly profiled biosamples are excluded. A claim about a single enhancer in a single tissue does not survive, because that one entry may be precisely the one the imputation got wrong, and the imputation's bias means that a distinctive element in an unusual biosample is exactly the case most likely to be mispredicted, since the model will have assigned it the behaviour of its better-profiled neighbours. A third category sits between: a claim about a module's tissue specificity is intermediate, surviving if the module is defined across many biosamples and many elements but not if it rests on a few imputed entries in the tissue of interest. Two practical requirements follow for anyone using the resource. Any specific claim should state whether the entries it depends on are measured or imputed, which the resource makes checkable, and should be followed up with a measurement in the tissue concerned. And any claim about an enhancer-gene relationship, whether or not the tracks were measured, remains correlative regardless, so the imputation question and the causality question are separate and both must be answered: an enhancer-gene link based entirely on measured tracks is still only a correlation and still needs CRISPR interference or an equivalent intervention to become a causal claim.

**Grading keywords:** the test is averaging over many entries versus depending on one (0.75); enrichment analyses survive, with restriction-to-measured and exclusion-of-poorly-profiled checks (0.75); single-enhancer single-tissue claims do not, and are the most likely to be mispredicted given the neighbour bias (0.75); module claims are intermediate (0.25); imputation and causality are separate questions, so measured tracks still give only correlative links (0.75).

</details>

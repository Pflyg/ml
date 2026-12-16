# ENCODE Phase III and the Registry of Candidate cis-Regulatory Elements (cCREs)

**Paper:** The ENCODE Project Consortium *et al.* "Expanded encyclopaedias of DNA elements in the human and mouse genomes." *Nature* 583, 699–710 (2020). [doi:10.1038/s41586-020-2493-4](https://doi.org/10.1038/s41586-020-2493-4) · SCREEN web portal.
**Lecture link:** L4 (chromatin). The source of training data for most models on this site — [Basenji](papers/basenji.md), [Enformer](papers/enformer.md), [Borzoi](papers/borzoi.md), [AlphaGenome](papers/alphagenome.md), [DeepSEA](papers/deepsea.md). Compare [EpiMap](papers/epimap.md) (imputation-based).
**Keywords:** ENCODE, cCRE, registry, rDHS, representative DHS, DNase-seq, H3K4me3, H3K27ac, CTCF, promoter-like signature, PLS, proximal enhancer-like, pELS, distal enhancer-like, dELS, CTCF-only, DNase-H3K4me3, Z-score, SCREEN, biosample-specific activity, MPRA, CRISPRi validation

**Recent (2025–26):** [single-cell epigenome foundation models](papers/scatac-foundation-models.md) — which use cCREs as a vocabulary.


> **🧭 EXAM USE.** The word that carries the whole exam point is **"candidate"**. Know the four construction steps, the five classes and their rules, and the "biochemical signal is not function" argument with its validation experiments. This is also the answer to "where does your model's training data come from and what is wrong with it".

---

## 1. What the resource is

ENCODE phase III generated thousands of new experiments and distilled them into a **Registry of candidate cis-regulatory elements**:

| | |
|---|---|
| **Human cCREs** | ≈ 926,535 |
| **Mouse cCREs** | ≈ 339,815 |
| **Basis** | A representative DNase hypersensitive site (rDHS) with high **H3K4me3**, **H3K27ac** and/or **CTCF** signal |
| **Classified by** | Which marks are high + distance to an annotated TSS |
| **Portal** | SCREEN |

## 2. How a cCRE is defined, step by step

1. **Call DHSs** in every DNase-seq experiment independently. A DNase hypersensitive site is a region of open chromatin — accessible to nuclease — which is the generic signature of a region bound by something rather than wrapped in a nucleosome.
2. **Merge into representative DHSs (rDHSs).** The same regulatory region is called at slightly different coordinates in different experiments; collapsing them gives one coordinate per region across the whole collection, which is what makes cross-biosample comparison possible at all.
3. **Score each rDHS**: compute the maximum **Z-score** across biosamples for DNase, H3K4me3, H3K27ac and CTCF signal. Using the *maximum* across biosamples is deliberate — an element only has to be active *somewhere* to enter the registry.
4. **Filter:** keep rDHSs with high DNase **plus** high signal of at least one other mark.

### The five classes

| Class | Rule (simplified) | Interpretation |
|---|---|---|
| **PLS** — promoter-like signature | High H3K4me3, within ±200 bp of an annotated TSS | Promoters |
| **pELS** — proximal enhancer-like | High H3K27ac, within 2 kb of a TSS, low H3K4me3 | Enhancers near genes |
| **dELS** — distal enhancer-like | High H3K27ac, >2 kb from a TSS | Distal enhancers |
| **CTCF-only** | High CTCF, low H3K4me3 and H3K27ac | Insulators / loop anchors |
| **DNase-H3K4me3** | High H3K4me3 but not near an annotated TSS | Unannotated promoters, or promoter-like elements acting as enhancers |

**Biosample-specific activity is annotated separately.** This is the essential structural point: the registry is a *catalogue of positions* defined by maximum activity anywhere, and *whether a given cCRE is active in a given cell type* is a second, separate annotation. Confusing the two is the standard error — a dELS in the registry is not an active enhancer in your cell type.

## 3. Why "candidate"

Every mark used is **correlated with** regulatory activity, not identical to it:

- Accessibility marks regions bound by something — which includes elements bound but inactive, and regions open for reasons unrelated to transcription.
- **H3K27ac** marks active chromatin but is also found at active promoters and over gene bodies, and its presence does not establish that any gene is affected.
- **CTCF** binding can be structural, and many CTCF sites have no measurable effect when deleted.
- A threshold on a Z-score is a choice, and elements just above and just below it are not biologically different.

So a cCRE is a **hypothesis about a position**, and function must be tested:

| Experiment | What it establishes | What it does not |
|---|---|---|
| **MPRA** (massively parallel reporter assay) | **Sufficiency**: the sequence can drive expression when placed next to a minimal promoter on a plasmid or integrated construct | Not necessity, and not in the native chromatin context |
| **CRISPRi / CRISPR deletion** | **Necessity in context**: silencing or removing the element changes expression of a nearby gene in its own locus | Limited to the cell type tested; small effects are hard to detect; CRISPRi spreads over a few hundred bp |
| **eQTL** | A natural genetic variant in the element associates with expression | Confounded by linkage disequilibrium |

## 4. Limitations

- **Biochemical, not functional** (above). Validation across the registry is partial.
- **Uneven biosample coverage**, biased toward cell lines and commonly assayed tissues; rare cell types and developmental stages are under-represented, so their elements may be absent.
- **Thresholds are somewhat arbitrary**, and the class boundaries (±200 bp, 2 kb) are conventions, not biology — a "proximal" and a "distal" enhancer differ by a coordinate rule.
- Class assignment depends on the **TSS annotation**, which is itself incomplete, which is precisely why the DNase-H3K4me3 class exists.
- An element inactive in every assayed biosample does not enter the registry at all.
- **Consequences for the models trained on it:** a model trained to predict cCRE-derived labels inherits all of the above, so its "ground truth" is a thresholded biochemical annotation; apparent errors may be annotation errors, and high accuracy may mean the model has learned the annotation pipeline rather than regulation.

## 5. Exam-style questions

**Q1.** Why are these elements called *candidate* cis-regulatory elements?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because they are defined entirely by biochemical signals, namely chromatin accessibility measured by DNase-seq together with high H3K4me3, H3K27ac or CTCF signal, and those signals are correlated with regulatory activity without being identical to it. Accessibility indicates that something is bound at a position, which includes elements that are bound but inactive and regions open for reasons unconnected with transcription; H3K27ac marks active chromatin but occurs at promoters and over gene bodies as well as enhancers and does not establish that any particular gene is affected; and CTCF binding is frequently structural, with many sites showing no measurable effect when removed. In addition the definition rests on thresholds applied to Z-scores, so elements just above and just below the cut-off are not biologically distinct. A cCRE is therefore a hypothesis that a particular position is regulatory, and the hypothesis has to be tested experimentally before the element can be called functional.

**Grading keywords:** defined by biochemical signal, which correlates with but is not activity (0.75); concrete reasons per mark, bound-but-inactive, H3K27ac at promoters and gene bodies, structural CTCF (0.75); thresholds are arbitrary at the boundary (0.25); a cCRE is a positional hypothesis (0.25).

</details>

**Q2.** Describe the four steps that define a cCRE.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** First, DNase hypersensitive sites are called independently in every DNase-seq experiment, identifying regions of open chromatin that are accessible to nuclease rather than packaged into nucleosomes. Second, those site calls are merged across experiments into representative DNase hypersensitive sites, so that the same regulatory region, which is called at slightly different coordinates in different experiments, receives a single set of coordinates across the whole collection, which is what makes comparison across biosamples possible. Third, for each representative site the maximum Z-score across all biosamples is computed for DNase, H3K4me3, H3K27ac and CTCF signal, the maximum being used deliberately so that an element qualifies if it is active in any biosample at all. Fourth, sites are retained as cCREs if they have high DNase signal together with high signal for at least one of the other three marks, and are then classified according to which marks are high and how far they lie from an annotated transcription start site.

**Grading keywords:** call DHSs per experiment, with what a DHS is (0.5); merge into rDHSs for common coordinates enabling cross-biosample comparison (0.75); maximum Z-scores across biosamples for the four marks, with the reason for the maximum (0.5); filter on DNase plus at least one other mark, then classify (0.5).

</details>

**Q3.** Give the five classes and their rules.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A promoter-like signature element has high H3K4me3 and lies within about two hundred base pairs of an annotated transcription start site, and is interpreted as a promoter. A proximal enhancer-like element has high H3K27ac, lies within two kilobases of a transcription start site and has low H3K4me3, and is interpreted as an enhancer close to a gene. A distal enhancer-like element has high H3K27ac and lies more than two kilobases from any transcription start site, and is interpreted as a distal enhancer. A CTCF-only element has high CTCF signal with low H3K4me3 and low H3K27ac, and is interpreted as an insulator or loop anchor. Finally, a DNase-H3K4me3 element has high H3K4me3 but is not close to an annotated transcription start site, which may indicate an unannotated promoter or a promoter-like element functioning as an enhancer; that class exists precisely because the transcription start site annotation on which the distance rules depend is itself incomplete.

**Grading keywords:** all five named with their mark requirements (0.75); the distance thresholds, 200 bp and 2 kb (0.5); correct interpretations including CTCF-only as insulator (0.5); DNase-H3K4me3 explained via incomplete TSS annotation (0.25).

</details>

**Q4.** Why is biosample-specific activity annotated separately?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because the registry answers two different questions and they must not be conflated. The registry itself is a catalogue of genomic positions that behave as candidate regulatory elements somewhere, which is why the construction takes the maximum signal across all biosamples: an element qualifies if it is active in any assayed cell type. Whether a given element is active in a given cell type is a separate matter, since regulatory elements are overwhelmingly cell-type-specific and only a minority of the roughly nine hundred thousand human cCREs are active in any one cell type. Annotating activity per biosample keeps the catalogue of positions stable and comparable while allowing the activity layer to vary, which is what makes cross-biosample comparison possible at all. The standard error that this structure guards against is treating membership of the registry as a claim about one's own cell type: a distal enhancer-like element in the registry is not an active enhancer in the cell type under study unless the biosample-specific annotation says so, and using the registry as a label set without that distinction will attribute activity that is not there.

**Grading keywords:** the registry catalogues positions active somewhere, hence the maximum across biosamples (0.75); activity is cell-type-specific, only a minority active in any one type (0.5); separating the layers keeps positions stable and comparable (0.5); the error it prevents, reading registry membership as activity in your cell type (0.5).

</details>

**Q5.** How would you test a cCRE's function, and what does each test establish?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A massively parallel reporter assay places the candidate sequence next to a minimal promoter in a construct and measures the expression it drives, typically for thousands of sequences at once with barcoded read-outs, and it establishes sufficiency, namely that the sequence can activate transcription; it does not establish necessity, and because the sequence is tested outside its native chromatin context the result may differ from its behaviour in the genome. CRISPR interference, or deletion with Cas9, targets the element in its own locus and measures the expression of nearby genes, and it establishes necessity in context, namely that removing or silencing the element changes expression where it actually sits; its limitations are that the result holds only for the cell type tested, that small effects are hard to detect against expression noise, and that CRISPR interference spreads over a few hundred base pairs so neighbouring elements can be affected. Expression quantitative trait locus evidence shows that a natural variant within the element associates with expression of a gene in a tissue, which has the advantage of concerning real human genetic variation, but it is confounded by linkage disequilibrium, so the associated variant may not be the causal one. The three are complementary, testing sufficiency, necessity and natural variation respectively, and agreement among them is much stronger evidence than any one alone.

**Grading keywords:** MPRA establishes sufficiency, out of native context, not necessity (0.75); CRISPRi or deletion establishes necessity in context, with cell-type, effect-size and spreading caveats (0.75); eQTL concerns natural variation but is LD-confounded (0.5); they are complementary and convergence matters (0.25).

</details>

**Q6.** What follows for models trained on cCRE-derived labels?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Such a model is not learning to predict regulatory function; it is learning to predict a thresholded biochemical annotation produced by a specific pipeline, and it inherits every property of that pipeline. Concretely, the labels depend on peak-calling parameters, on Z-score thresholds and on class boundaries defined by distance conventions, so part of what the model learns is the annotation procedure rather than biology, and high accuracy against those labels is therefore not evidence of understanding regulation. Apparent model errors may be annotation errors, especially near thresholds where elements just above and just below the cut-off are not biologically different, which means that error analysis has to consider the label rather than only the prediction. The biosample coverage of the registry also propagates: cell types that were not assayed contribute no labels, so a model cannot learn their regulatory logic and will extrapolate from the cell types that happen to be represented. The practical consequences are to evaluate against functional read-outs such as reporter assays, CRISPR screens or variant effects wherever possible rather than only against the annotation, to report performance stratified by signal strength so that performance on marginal elements is visible, and to describe the model's output as predicted biochemical signal rather than as predicted function.

**Grading keywords:** the model predicts a thresholded annotation from a pipeline, not function (0.75); dependence on peak calling, thresholds and distance conventions, so accuracy is partly learning the pipeline (0.5); model errors may be label errors, especially near thresholds (0.5); coverage bias propagates; evaluate on functional read-outs, stratify by signal, describe outputs honestly (0.75).

</details>

**Q7.** Why does the registry use the maximum Z-score across biosamples?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The purpose of the registry is to be a comprehensive catalogue of positions that are candidate regulatory elements anywhere in the organism, and regulatory elements are overwhelmingly cell-type-specific, so an element that is strongly active in one tissue and silent in every other would have a low average signal and would be excluded by a mean-based criterion even though it is a genuine and important element. Taking the maximum across biosamples makes the inclusion criterion that the element be active somewhere, which is exactly the intended semantics and is what allows the registry to serve as a common coordinate system onto which per-biosample activity can afterwards be mapped. The cost of this choice is a systematic asymmetry in the errors: because the maximum of many noisy measurements is biased upward, a position that is merely noisy in one of hundreds of experiments can clear the threshold, so the registry is inclusive and will contain false positives, which is one more reason the elements are labelled candidates. The corresponding gap at the other end is that an element inactive in every assayed biosample does not enter the registry at all, so absence from it is not evidence that a position is not regulatory.

**Grading keywords:** elements are cell-type-specific, so a mean would exclude genuine tissue-restricted elements (0.75); the maximum encodes active-somewhere, giving a shared coordinate system for later activity annotation (0.5); the maximum of many noisy measurements is biased upward, so false positives are expected (0.75); absence from the registry is not evidence of non-function (0.25).

</details>

**Q8.** Compare the registry with EpiMap.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Both turn the same kind of epigenomic data into a reusable annotation of candidate regulatory elements and both state explicitly that their elements are biochemical rather than demonstrated, but they resolve the incompleteness of the data differently. The ENCODE registry uses observed data only: it merges DNase hypersensitive sites into representative sites, requires high accessibility together with high H3K4me3, H3K27ac or CTCF signal, classifies each element by its marks and its distance to a transcription start site, and annotates activity per biosample separately. EpiMap instead imputes the missing mark-by-biosample combinations so as to obtain a complete uniform matrix over roughly eight hundred biosamples, then applies a chromatin-state model, clusters enhancers into modules by their activity patterns, links them to genes by correlation across biosamples, and uses the result to assign GWAS loci to tissues, regulators and target genes. The trade-off is comprehensiveness against directness: EpiMap can compare all biosamples simultaneously and supports mechanistic chains that the registry does not, but much of its matrix is predicted and therefore regressed toward what is typical, whereas the registry is measured throughout but cannot support comparisons requiring marks that were never assayed. They are complementary, and a conclusion supported by both is considerably more secure than one resting on either.

**Grading keywords:** both biochemical candidate resources, not functional (0.5); registry observed-only, rDHS plus marks plus distance classes, separate activity layer (0.5); EpiMap imputes to completeness, then states, modules, gene links and GWAS interpretation (0.75); trade-off comprehensiveness versus directness, and value of agreement (0.5).

</details>

**Q9.** A collaborator says "this variant is in a dELS, so it is an enhancer variant." Respond.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The statement overreaches in three distinct ways and each has to be addressed separately. First, membership of the registry means the position had high accessibility and high H3K27ac in at least one assayed biosample, which is a hypothesis about the position rather than a demonstration of function, so the correct statement is that the variant lies in a candidate distal enhancer-like element; whether that element does anything requires reporter, CRISPR or eQTL evidence, which should be checked and, where absent, acknowledged. Second, the registry's activity annotation is per biosample and must be consulted: a distal enhancer-like element active in, say, lymphoblastoid cells says nothing about the tissue relevant to the phenotype in question, so the first thing to look up is whether the element is annotated active in a plausible tissue, and if it is not, the variant has no enhancer interpretation in that context. Third, even granting that the element is a real and active enhancer, nothing follows yet about this variant, since the variant must plausibly alter the element's function, which means asking whether it disrupts or creates a transcription-factor motif and whether it is the causal variant at the locus rather than merely in linkage disequilibrium with it, and nothing follows about which gene is affected, since the nearest gene is frequently not the target and a link requires contact or perturbation evidence. The constructive version of the claim is therefore a testable hypothesis naming a tissue, a factor and a target gene, with the experiments that would establish each part.

**Grading keywords:** registry membership is a candidate, not a function, and asks for reporter, CRISPR or eQTL evidence (0.75); activity is per biosample and must be checked in a relevant tissue (0.75); the variant must plausibly disrupt a motif and be causal rather than in LD (0.5); the target gene is not the nearest gene without contact or perturbation evidence (0.5); reformulate as a named testable hypothesis (0.25).

</details>

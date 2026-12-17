# ENCODE Phase III and the Registry of Candidate cis-Regulatory Elements (cCREs)

**Paper:** The ENCODE Project Consortium *et al.* "Expanded encyclopaedias of DNA elements in the human and mouse genomes." *Nature* 583, 699–710 (2020). [doi:10.1038/s41586-020-2493-4](https://doi.org/10.1038/s41586-020-2493-4) · SCREEN web portal.
**Lecture link:** L4 (chromatin). The source of training data for most models on this site — [Basenji](papers/basenji.md), [Enformer](papers/enformer.md), [Borzoi](papers/borzoi.md), [AlphaGenome](papers/alphagenome.md), [DeepSEA](papers/deepsea.md). Compare [EpiMap](papers/epimap.md) (imputation-based).
**Keywords:** ENCODE, cCRE, registry, rDHS, representative DHS, DNase-seq, H3K4me3, H3K27ac, CTCF, promoter-like signature, PLS, proximal enhancer-like, pELS, distal enhancer-like, dELS, CTCF-only, DNase-H3K4me3, Z-score, SCREEN, biosample-specific activity, MPRA, CRISPRi validation

**Recent (2025–26):** [single-cell epigenome foundation models](papers/scatac-foundation-models.md) — which use cCREs as a vocabulary.


> **🧭 EXAM USE.** The word that carries the whole exam point is **"candidate"**. Know the four construction steps, the five classes and their rules, and the "biochemical signal is not function" argument with its validation experiments. This is also the answer to "where does your model's training data come from and what is wrong with it".

---

## 0. The problem, in plain terms

🧮 **Why a registry needs to exist at all.** Suppose you have a non-coding variant and want to know whether it lands in something regulatory. To answer, you need a **list of the genome's regulatory elements**. There is no such list in nature — there is no sequence feature that says "enhancer", the way a start codon says "coding". Regulatory elements are defined **operationally**, by the measurements that detect them.

**So the problem is one of coordination.** Hundreds of labs have measured accessibility and histone marks in hundreds of biosamples, each producing peak calls with their own thresholds, pipelines and coordinates. Without a shared reference, every analysis defines its own element set, and no two analyses are comparable. A registry solves this by producing **one fixed list, with stable identifiers**, so that "this variant is in cCRE EH38E1234567" means the same thing in every paper.

🧮 **What that buys, and the three distinct uses.**

| Use | Why a fixed list is needed |
|---|---|
| **Annotation** | "Is this variant regulatory?" requires a reference set to intersect against |
| **A feature space** | Models need a fixed vocabulary of elements: [ABC](papers/abc-crispri.md) needs candidate elements to score, [MPRabc](papers/mprabc.md) inherits that set, and [EpiAgent](papers/scatac-foundation-models.md) uses cCREs as its **token vocabulary** |
| **Aggregation** | Comparing accessibility across experiments requires the same coordinates, or peak-boundary differences masquerade as biological differences |

⚖️ **And the cost, which is the conceptual heart of the resource.** A fixed list is a **closed vocabulary**, and every closed vocabulary has the same consequence: **anything not on the list is invisible to everything built on it.** An element active only in a biosample ENCODE never profiled is absent from the registry, so a variant falling in it is annotated as non-regulatory, a model using cCREs as a vocabulary cannot represent it, and an ABC-style analysis never scores it. **The registry's biases therefore propagate into every downstream method**, which is why understanding how a cCRE is defined (§2) matters far beyond the resource itself. This is the same closed-versus-open vocabulary trade-off as [Decima](papers/decima.md)'s fixed contexts against [AlphaGenome 2](papers/alphagenome2.md)'s condition-as-input, and as [EpiAgent](papers/scatac-foundation-models.md)'s cCRE tokens against [ChromFound](papers/scatac-foundation-models.md)'s genome-aware tokenisation.

## 0b. How it compares with the alternatives

| Resource | What it produces | Granularity | Strength | Weakness |
|---|---|---|---|---|
| **Individual peak calls** | One peak set per experiment | Per experiment | Closest to the data | Not comparable across experiments; no shared identifiers |
| **[ChromHMM](papers/chromhmm.md)** segmentations | A **state label** for every genomic position, per biosample | Whole genome, per biosample | Covers everything; states are learned from mark combinations | States are a model's categories, not elements; label meanings shift between runs and biosamples |
| **ENCODE cCRE registry** | A **fixed list of elements** with stable identifiers and per-biosample activity | Element-level, union across biosamples | Comparable, citable, reusable as a vocabulary | Closed vocabulary; "candidate" status; biosample coverage bias |
| **[EpiMap](papers/epimap.md)** | Imputed tracks across many biosamples plus **enhancer–gene links** | Links, not just elements | Extends to biosamples lacking assays by imputation; provides linking | Links are **correlative**, and imputed tracks are predictions |

🧮 **The key conceptual distinction, which is examinable.** ChromHMM **segments** — it partitions the whole genome into states, so every base has a label and nothing is omitted, but a "state" is a cluster of mark combinations defined by a model, and two runs can produce states that do not correspond. The cCRE registry **enumerates** — it produces a discrete list of objects with names, so elements can be referred to and reused, at the price that the list is finite and anything outside it does not exist as far as downstream work is concerned. **Segmentation gives coverage without identity; enumeration gives identity without coverage**, and which you want depends on whether your analysis needs to name elements or to classify positions.

⚖️ **Why EpiMap is the most instructive comparison.** EpiMap addresses exactly the coverage gap — by imputing tracks for biosample-assay combinations that were never measured, it extends beyond what was directly profiled — and it additionally provides enhancer–gene links, which the registry does not. But both of its additions are inferences: imputed tracks are predictions rather than measurements, and the links are **correlative**, derived from co-variation of activity with expression across biosamples, which is the weakest form of enhancer–gene evidence and sits at the opposite end of the scale from [CRISPRi](papers/abc-crispri.md). **The registry is more conservative and therefore more trustworthy as a reference; EpiMap is more complete and therefore more useful as a hypothesis generator.** Knowing which one a paper used, and whether its claims require measurement or tolerate inference, is the right question to ask.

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

**Q10.** Why does a registry of regulatory elements need to exist?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because there is no list of the genome's regulatory elements in nature and no sequence feature that identifies one, in the way a start codon identifies the beginning of a coding sequence. Regulatory elements are defined operationally, by the measurements that detect them, which means that in the absence of a shared reference every analysis defines its own element set from its own peak calls, with its own thresholds, pipelines and coordinates, and no two analyses are comparable. The registry solves a coordination problem by producing one fixed list with stable identifiers, so that a statement locating a variant in a particular candidate element means the same thing in every paper that cites it. The resulting resource serves three distinct uses, which are worth separating. It supports annotation, since asking whether a variant is regulatory requires a reference set to intersect against. It supplies a feature space, since models require a fixed vocabulary of elements: the activity-by-contact model needs candidate elements to score, MPRabc inherits that candidate set, and EpiAgent uses candidate elements directly as its token vocabulary. And it supports aggregation, since comparing accessibility measurements across experiments requires identical coordinates, without which differences in peak boundaries masquerade as biological differences between samples. The cost, which is the conceptual heart of the resource, is that a fixed list is a closed vocabulary, so anything not on the list is invisible to everything built upon it: an element active only in a biosample that was never profiled is absent, a variant within it is annotated as non-regulatory, a model using the vocabulary cannot represent it, and an activity-by-contact analysis never scores it.

**Grading keywords:** no natural list and no sequence feature marking an enhancer, so elements are defined operationally (0.75); the coordination problem, incomparable per-experiment peak sets, solved by stable identifiers (0.75); the three uses, annotation, feature space with named consumers, and aggregation requiring shared coordinates (0.75); the closed-vocabulary cost, with the propagation into annotation, models and ABC-style analysis (0.5).

</details>

**Q11.** Distinguish segmentation from enumeration, using ChromHMM and the registry.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** ChromHMM segments: it partitions the whole genome into states, assigning a label to every genomic position in each biosample, so coverage is complete and nothing is omitted. The cost is that a state is a cluster of histone-mark combinations defined by a fitted model rather than an object, so the number of states is a user choice, state labels have no inherent meaning until interpreted post hoc by inspecting their mark composition, and two runs or two biosamples can produce states that do not correspond to one another, which makes cross-study comparison of state labels unreliable. The candidate cis-regulatory element registry enumerates: it produces a discrete list of elements, each with a stable identifier and with per-biosample activity annotated separately, so elements can be referred to, cited and reused as a vocabulary across papers and as a feature space for models. The cost is that the list is finite, so anything outside it does not exist as far as downstream work is concerned. The compact way to put the distinction is that segmentation gives coverage without identity while enumeration gives identity without coverage, and which is wanted depends on whether the analysis needs to name elements or to classify positions. A model consuming a fixed vocabulary, such as EpiAgent with its candidate-element tokens, requires enumeration and inherits the coverage limitation; an analysis asking what kind of chromatin a particular locus is in requires segmentation and inherits the interpretability limitation. The two are complementary rather than competing, and in practice the registry's definitions rest on the same underlying signals that a segmentation would use, so the difference lies in the output format rather than in the evidence.

**Grading keywords:** ChromHMM partitions every position, giving complete coverage (0.5); states are model-defined clusters with user-chosen number, post-hoc interpretation and non-corresponding labels across runs (0.75); the registry enumerates discrete identified elements reusable as a vocabulary and feature space (0.75); coverage without identity versus identity without coverage, with the choice depending on naming versus classifying (0.5); complementary, with consumers of each inheriting the respective limitation (0.25).

</details>

**Q12.** Compare the registry with EpiMap and say which you would trust for what.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** EpiMap addresses exactly the registry's coverage gap and adds something the registry lacks. By imputing tracks for biosample and assay combinations that were never measured, it extends beyond what was directly profiled, and it additionally provides enhancer-to-gene links rather than only elements. Both additions are inferences rather than measurements, however, and that is the decisive difference. Imputed tracks are model predictions, so an element called active in a biosample by imputation has not been observed to be active there, and the imputation is learned from correlations across biosamples, which means it will tend to predict that a biosample resembles the biosamples it resembles in the assays that were measured. The enhancer-to-gene links are correlative, derived from co-variation of element activity with gene expression across biosamples, which is the weakest form of enhancer-gene evidence, since both quantities are downstream of cell identity and any element open where a gene is expressed will correlate whether or not it acts on that gene; this sits at the opposite end of the evidential scale from CRISPR interference, which intervenes on one element and measures one outcome. The practical conclusion is that the registry is more conservative and therefore more trustworthy as a reference, so it is what I would use to define a feature space, to annotate variants in a way other groups can reproduce, or to supply candidate elements to a model. EpiMap is more complete and therefore more useful as a hypothesis generator, so I would use it to propose candidate enhancer-gene relationships for follow-up, while being explicit that those are correlative. The question to ask of any paper is which it used and whether its claims require measurement or tolerate inference.

**Grading keywords:** EpiMap imputes tracks and adds enhancer–gene links, addressing coverage (0.5); imputed tracks are predictions learned from cross-biosample correlation, so activity is inferred not observed (0.75); the links are correlative and confounded by cell identity, the opposite end from CRISPRi (0.75); the registry is conservative and better as a reference and feature space; EpiMap is better as a hypothesis generator (0.5); ask which was used and whether the claim tolerates inference (0.25).

</details>

**Q13.** What does the closed vocabulary cost downstream, and what design escapes it?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It costs invisibility for anything absent from the list, and the cost compounds because the registry is consumed as a vocabulary by other methods. An element active only in a biosample the project never profiled is not in the registry, so a variant falling within it is annotated as non-regulatory rather than as unknown, a model that uses candidate elements as its tokens cannot represent that region at all, and an activity-by-contact analysis never enumerates it as a candidate and therefore never scores it. The error is not random but structured, since biosample coverage is biased toward tissues and cell lines that are easy to obtain and culture, so the invisible elements are concentrated in the cell types that are hardest to study, which are frequently the ones in which disease-associated variants act. The design that escapes this is to represent elements by their genomic position rather than by membership of a fixed list, which is exactly the contrast between EpiAgent, which adopts a candidate-element vocabulary and thereby inherits the registry's coverage, and ChromFound, which uses genome-aware tokenisation so that arbitrary regions remain representable including ones no catalogue contains. The same trade recurs throughout the course: Decima indexes roughly eight thousand eight hundred and fifty cellular contexts in its output layer and therefore cannot predict an unseen context, whereas AlphaGenome 2 supplies the condition as a joint input at every layer so that a new condition is a new input vector; and a standard histology-to-expression model has one output per panel gene, whereas DeepSpot-M supplies the gene as a query embedding. The general statement is that a fixed vocabulary buys comparability, reusability and a shared language at the cost of coverage, while an open representation buys coverage at the cost of the free alignment that a shared vocabulary provides.

**Grading keywords:** absent elements become invisible, with variants mis-annotated as non-regulatory, models unable to represent them and ABC never scoring them (0.75); the error is structured, since coverage bias concentrates invisibility in hard-to-study and often disease-relevant cell types (0.75); position-based representation escapes it, with the EpiAgent versus ChromFound contrast (0.75); the recurring trade, with the Decima/AlphaGenome 2 and panel-gene/DeepSpot-M instances and the general statement (0.5).

</details>

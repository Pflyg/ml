# The ABC Model and the CRISPRi Enhancer Screens (Fulco, Gasperini)

**Papers:** Fulco, C. P. *et al.* "Activity-by-contact model of enhancer–promoter regulation from thousands of CRISPR perturbations." *Nature Genetics* 51, 1664–1669 (2019) — **ABC model** · Gasperini, M. *et al.* "A genome-wide framework for mapping gene regulation via cellular genetic screens." *Cell* 176, 377–390 (2019) — the **genome-wide CRISPRi screen** · Nasser, J. *et al.* "Genome-wide enhancer maps link risk variants to disease genes." *Nature* 593, 238–243 (2021) — ABC applied at scale · Fulco, C. P. *et al.* "Systematic mapping of functional enhancer–promoter connections with CRISPRi." *Science* 354, 769–773 (2016) — CRISPRi-FlowFISH.
**Lecture link:** L4/L5 — **the interventional ground truth** that every sequence-to-function and 3D-genome model is now judged against. Referenced on [AlphaGenome](papers/alphagenome.md), [AlphaGenome 2](papers/alphagenome2.md), [Cerberus](papers/cerberus.md), [Borzoi](papers/borzoi.md), [Enformer](papers/enformer.md), [Karollus](papers/karollus-enhancers.md), [UniversalEPI](papers/universalepi.md), [C.Origami](papers/corigami.md), [ChromaFold](papers/chromafold.md).
**Keywords:** CRISPRi, dCas9-KRAB, FlowFISH, enhancer–promoter link, ABC score, activity, contact, Hi-C, power law, effect size, distal enhancer, false negative, statistical power, interventional benchmark, Gasperini screen, Fulco screen, ENCODE-rE2G, causal versus correlative, shadow enhancer, nearest-gene heuristic, FlowFISH

**2026:** [MPRabc](papers/mprabc.md) — ABC with measured enhancer activity · [HERMES](papers/hermes.md) — a learned rulebook with compatibility.


> **TL;DR.** Every model on this site that claims to predict regulation is ultimately scored against **CRISPR interference screens**: silence a candidate element with dCas9–KRAB, measure the change in a gene's expression, and you have a **causal** enhancer–gene link rather than a correlative one. Gasperini *et al.* built the genome-wide framework; Fulco *et al.* used thousands of such perturbations to fit the **ABC model** — a formula so simple it is almost embarrassing:
> $$\text{ABC score}_{E\to G} = \frac{A_E \times C_{E,G}}{\sum_{e \in \text{neighbourhood}} A_e \times C_{e,G}}$$
> where **Activity** $A$ is the geometric mean of an accessibility signal (ATAC or DNase) and H3K27ac at the element, and **Contact** $C$ is the Hi-C contact frequency between element and promoter (or a power-law estimate of it). **No machine learning, no training beyond one threshold — and it remains competitive with deep models on distal enhancers.** That is the single most important fact in this part of the course.

> **🧭 EXAM USE.** Four things. (1) **What CRISPRi measures and why it is different in kind** from an eQTL or a correlation. (2) **The ABC formula**, including why it is *normalised over the neighbourhood* — the part people forget and the part that does the work. (3) **Why a trivial model competes with deep ones**, which is the honest framing of every benchmark result on this site. (4) **The false-negative problem**: a screen's non-hits are not proven non-enhancers, and the models are being scored against a benchmark with limited power.

---

## 0. The papers section by section

| Paper | Contribution |
|---|---|
| **Fulco 2016 (Science)** | **CRISPRi-FlowFISH**: tile dCas9–KRAB across a locus, sort cells by the target gene's RNA level using fluorescence *in situ* hybridisation and flow cytometry, then sequence the guides in each bin — effect size per element from guide enrichment |
| **Gasperini 2019 (Cell)** | Scales it genome-wide: a pooled CRISPRi screen in K562 with single-cell RNA-seq as the read-out, so **every gene** is measured for every perturbation rather than one gene at a time |
| **Fulco 2019 (Nat Genet)** | Assembles thousands of perturbations into a benchmark and fits the **ABC model** to it; shows the simple product of activity and contact, normalised locally, predicts which elements regulate which genes |
| **Nasser 2021 (Nature)** | Applies ABC across 131 cell types to build genome-wide enhancer maps, then links GWAS risk variants to their target genes — the intended payoff |
| **ENCODE-rE2G (2024–25)** | The successor: a supervised model over ABC-like features plus additional assays, now the standard benchmark arm |

**How the Results work as an argument.** The chain is: (i) CRISPRi gives causal links at scale, which nothing before it did; (ii) the links show that the common heuristic — assign each element to its **nearest** gene — is wrong a large fraction of the time; (iii) a two-factor model fitted to the data explains the links well; (iv) therefore the determinants of enhancer–promoter regulation are, to first order, *how active the element is* and *how often it touches the promoter*, with competition from other elements. Step (iv) is the biological claim, and steps (i)–(iii) are what licenses it.

---

## 1. What CRISPRi measures, and why it is different in kind

dCas9 is catalytically dead Cas9 — it binds where the guide directs but does not cut. Fused to the **KRAB** repressor domain it deposits repressive chromatin locally, silencing whatever regulatory element it is targeted to. Measure the gene's expression with and without the guide and the difference is the element's **causal contribution** to that gene in that cell type.

🧮 **Why "causal" is not a rhetorical upgrade.** Three other kinds of evidence are used for enhancer–gene links, and each has a confound that CRISPRi does not:

| Evidence | The confound |
|---|---|
| **Correlation of accessibility with expression across cell types** | Both are downstream of cell identity, so any element that is open where the gene is on will correlate, whether or not it acts on that gene — this is the issue in [EpiMap](papers/epimap.md)'s linking and why its links are explicitly correlative |
| **Physical contact (Hi-C loop)** | Contact is necessary-ish but far from sufficient; most loops do not correspond to a functional dependency, which is why [C.Origami](papers/corigami.md)'s and [ChromaFold](papers/chromafold.md)'s predicted structures need separate functional validation |
| **eQTL** | A natural variant tags a haplotype, so the association is with a region rather than an element; effect sizes are confounded by linkage disequilibrium and selection against large-effect variants, which systematically depletes exactly the strong enhancers one wants to find |

CRISPRi instead **intervenes**: it changes one element and measures one outcome, which is the structure of a controlled experiment. That is why [AlphaGenome 2](papers/alphagenome2.md), [Cerberus](papers/cerberus.md) and [Borzoi](papers/borzoi.md) all report CRISPRi benchmarks alongside eQTL ones, and why a disagreement between the two benchmarks — as happens for Cerberus, which improves on eQTLs but not on the distal CRISPRi set — is informative rather than merely inconvenient.

⚖️ **What CRISPRi cannot do.** It silences a *region*, typically a few hundred base pairs, so it gives element-level rather than nucleotide-level resolution: it cannot say which base matters, which is what a variant-effect question asks. It is run in **cell lines**, overwhelmingly K562, so the links are cell-type-specific and the benchmark's cell-type coverage is narrow. KRAB spreads, so neighbouring elements may be affected. And the read-out is steady-state RNA, so an element acting only transiently or under stimulation is invisible.

---

## 2. The ABC model

$$
\text{ABC}_{E \to G} = \frac{A_E \times C_{E,G}}{\sum_{e} A_e \times C_{e,G}}
$$

**Activity** $A_E = \sqrt{\text{ATAC}_E \times \text{H3K27ac}_E}$ — the geometric mean of an accessibility signal and an enhancer-activity mark at the element. **Contact** $C_{E,G}$ — Hi-C contact frequency between element and promoter, or, when no Hi-C is available, a **power-law function of genomic distance** fitted from average Hi-C.

🧮 **The three design choices, each with a reason.**

**(a) Why a product.** An element that is highly active but never contacts the promoter should not regulate it, and an element in constant contact but inactive likewise should not. A product is zero if either factor is zero, whereas a sum would let one compensate for the other. The model therefore encodes the claim that **both are necessary**.

**(b) Why the geometric mean for activity.** The two signals have different dynamic ranges and units; a geometric mean is scale-free in each factor, so multiplying one assay's values by a constant — which is what a difference in sequencing depth or antibody efficiency does — rescales the activity by a constant rather than distorting the ranking. An arithmetic mean would let whichever assay has the larger numeric range dominate.

**(c) Why normalise over the neighbourhood — the important one.** The denominator sums activity-times-contact over all candidate elements near the gene, making the score a **share** rather than an absolute quantity. This encodes **competition**: a promoter has finite regulatory input, so what matters is an element's contribution *relative to* the other elements competing for the same promoter. The consequence is testable and is tested — adding a strong competing enhancer nearby should reduce an element's effect, and removing competitors should increase it. **This normalisation is where much of the model's accuracy comes from, and it is the part most often omitted when people describe ABC as "activity times contact".**

⚖️ **Why the power-law fallback matters so much practically.** Hi-C in the cell type of interest is expensive, and ABC's headline application is 131 cell types. Substituting an average power-law contact profile makes the model runnable anywhere accessibility and H3K27ac exist, at the cost of discarding cell-type-specific structure. That it still works reasonably well is itself a finding, and an uncomfortable one for the 3D-genome field: **it says that for enhancer–gene assignment, most of the usable contact information is distance**. That is the same lesson as Akita's and UniversalEPI's distance-stratified evaluations, and it is why any claim that a predicted contact map improves enhancer–gene prediction must be shown against a distance-only control.

---

## 3. Why a trivial model competing with deep ones is the key fact

Across this site the pattern recurs: a large sequence model improves on eQTL benchmarks, and then the CRISPRi distal-enhancer benchmark shows little or no gain over ABC.

| Result | Where |
|---|---|
| Cerberus improves GTEx eQTL AUPRC to 0.692 from Borzoi's 0.668, but an independent CRISPRi benchmark finds no improvement on distal enhancers | [Cerberus](papers/cerberus.md) |
| AlphaGenome 2 leads on Gasperini (r ≈ 0.54 versus 0.45) but is tied with Cerberus and AlphaGenome 1 on Fulco, with no gain beyond roughly 100 kb | [AlphaGenome 2](papers/alphagenome2.md) |
| Enformer's attention does not confer genuine long-range enhancer sensitivity; predictions are dominated by promoter-proximal sequence | [Karollus](papers/karollus-enhancers.md) |

🧮 **Three readings, and how to argue between them.**

1. **The models genuinely have not solved distal regulation.** Supported by the consistency of the result across architectures — attention, Mamba, diffusion — which suggests the limitation is not architectural. Supported too by Karollus's direct demonstration that long-range capacity is not used.
2. **The benchmark is underpowered and the ceiling is the data, not the models.** A screen's effect-size estimates are noisy, especially for weak distal elements; a correlation against a noisy target is bounded by the target's reliability, so all methods may be near a ceiling set by measurement error rather than by their own limits.
3. **The evaluation is cell-type-mismatched.** The screens are mostly K562; a model trained across many cell types must predict in the screened one, and errors in which cell type a prediction is for will look like errors in enhancer prediction.

**The honest position is that all three contribute and the field cannot currently separate them**, which is why the right thing to demand of a new paper is not a better headline number but (i) a distance-stratified breakdown, (ii) an explicit ABC baseline run on the same data, and (iii) a statement of the benchmark's own reliability — ideally a test–retest correlation between screen replicates, which bounds what any model can score.

---

## 4. The false-negative problem

A CRISPRi screen reports elements whose perturbation produced a statistically significant change. Everything else is a **non-hit**, and benchmarks treat non-hits as negatives.

⚖️ **Why that is a problem.** A non-hit can arise because the element is not an enhancer, or because: the effect was real but below the detection threshold; the guides were inefficient or the element inaccessible to dCas9; the gene is buffered so that reducing one input changes little; the element acts redundantly with others, so silencing it alone has no effect (**shadow enhancers**); or the element acts in a condition or cell type not assayed. A model that correctly predicts such an element is then **penalised for being right**.

🧮 **The consequence for metric choice, which is exam-grade.** With unreliable negatives, a metric that depends heavily on them is unreliable. AUROC is especially vulnerable because the false-positive rate is computed over the negative set; AUPRC is somewhat better because precision at high recall is dominated by the positives, which is one reason the sequence-to-function papers report AUPRC. Better still is to evaluate on **effect-size correlation among tested positives**, which uses only elements with a measured quantitative effect and avoids the negative set entirely — and indeed the Gasperini and Fulco comparisons cited above are reported as correlations $r$ rather than as classification metrics. The same argument appears in [the metrics glossary](exam-playbook.md) and in the discussion of why [UniversalEPI](papers/universalepi.md) reports variance.

---

## 5. Limitations

- **Cell-type coverage**: overwhelmingly K562, with some other lines; the benchmark is not representative of tissues.
- **Resolution**: element-level, not nucleotide-level, so it cannot validate variant-effect predictions directly.
- **Statistical power**: weak and distal effects are under-detected, so negatives are unreliable (§4).
- **Redundancy**: shadow enhancers are systematically invisible to single-element perturbation.
- **KRAB spreading** may silence neighbours, blurring assignment.
- **ABC needs Hi-C** for its contact term, or falls back to a power law that discards cell-type specificity (§2).
- **ABC has no sequence input at all**, so it cannot score a variant, predict a new cell type from sequence, or explain *why* an element is active — it takes activity as given from assays. It answers "which element regulates which gene" and nothing else.
- **ABC is fitted on, and evaluated against, the same kind of screen data**, so its apparent strength is partly a match between model and benchmark; this is the standard circularity concern and the reason [C.Origami](papers/corigami.md)'s five-test treatment of the same issue is worth imitating.

---

## 6. Exam-style questions

**Q1.** What does a CRISPRi enhancer screen measure, and why is it different in kind from a correlation?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A CRISPRi screen uses catalytically dead Cas9 fused to the KRAB repressor domain, which binds where a guide RNA directs it without cutting and deposits repressive chromatin locally, thereby silencing the targeted regulatory element; the change in a gene's expression between cells carrying that guide and control cells is the element's causal contribution to that gene in that cell type. It differs in kind from correlative evidence because it intervenes on one element and measures one outcome, which is the structure of a controlled experiment, whereas correlative evidence is confounded. Correlation of accessibility with expression across cell types is confounded because both are downstream of cell identity, so any element open where the gene is on will correlate whether or not it acts on that gene. Physical contact from Hi-C is confounded because contact is close to necessary but far from sufficient and most loops do not correspond to a functional dependency. Expression quantitative trait loci are confounded because a natural variant tags a whole haplotype, so the association is with a region rather than an element, and effect sizes are distorted by linkage disequilibrium and by selection against large-effect variants, which systematically depletes exactly the strong enhancers one wants to identify.

**Grading keywords:** dCas9–KRAB binds without cutting and deposits repressive chromatin, giving a causal effect size per element (0.75); intervention on one element with one outcome is a controlled experiment (0.5); names and explains the confound in at least two of accessibility correlation, Hi-C contact and eQTLs (0.75); notes selection depletes strong-effect variants in eQTLs (0.25).

</details>

**Q2.** Write the ABC score and define every term.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The activity-by-contact score for an element acting on a gene is the product of that element's activity and its contact with the gene's promoter, divided by the sum of the same product over all candidate elements in the gene's neighbourhood. Activity is the geometric mean of an accessibility signal at the element, measured by ATAC-seq or DNase, and the H3K27ac signal at the element, which marks active enhancers. Contact is the Hi-C contact frequency between the element and the promoter, or, where cell-type-specific Hi-C is unavailable, a power-law function of genomic distance fitted from average Hi-C data. The denominator is the sum of activity times contact over the neighbourhood, which converts the score into a share of the gene's total regulatory input rather than an absolute quantity. There is no machine learning in the model and essentially no training beyond setting a threshold on the score, which is the fact that makes its competitiveness with deep sequence models so significant.

**Grading keywords:** correct formula with the neighbourhood normalisation in the denominator (0.75); activity as the geometric mean of accessibility and H3K27ac (0.5); contact as Hi-C frequency or a distance power law (0.5); the score is a share of total regulatory input (0.25); no machine learning (0.25).

</details>

**Q3.** Justify each of the three design choices in ABC.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The product form encodes the claim that activity and contact are both necessary: an element that is highly active but never contacts the promoter should not regulate it, and an element in constant contact but transcriptionally inactive likewise should not, and a product is zero whenever either factor is zero, whereas a sum would allow one factor to compensate for the absence of the other. The geometric mean for activity is chosen because the two input signals have different dynamic ranges and units, and a geometric mean is scale-free in each factor, so multiplying one assay's values by a constant — which is exactly what a difference in sequencing depth or antibody efficiency does — rescales the activity by a constant rather than distorting the ranking between elements, whereas an arithmetic mean would let whichever assay has the larger numeric range dominate. The neighbourhood normalisation is the most consequential choice and encodes competition: a promoter has finite regulatory input, so what matters is an element's contribution relative to the other elements competing for the same promoter, which makes the prediction for an element depend on its context rather than on its own properties alone. That claim is testable and is tested, since adding a strong competing enhancer nearby should reduce an element's measured effect and removing competitors should increase it; it is also the part most often omitted when people describe the model merely as activity times contact, even though much of its accuracy comes from it.

**Grading keywords:** product because both factors are necessary and a product vanishes if either does, unlike a sum (0.75); geometric mean because it is scale-free, so depth or antibody differences rescale rather than distort, unlike an arithmetic mean (0.75); normalisation encodes competition for finite promoter input, making the score contextual, with the testable prediction about competitors (0.75).

</details>

**Q4.** Why does ABC still work when Hi-C is replaced by a distance power law, and why is that uncomfortable?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It works because contact frequency between two loci is dominated by their genomic separation: the polymer behaviour of chromatin produces a steep, roughly power-law decay with distance that accounts for most of the variance in a contact map, and the cell-type-specific structure that distinguishes one map from another is a comparatively small modulation on top of it. Substituting an average power-law profile therefore retains most of the information the contact term was carrying, which is what makes the model runnable in any cell type where accessibility and H3K27ac have been measured and is why it could be applied across one hundred and thirty-one cell types to build genome-wide enhancer maps. It is uncomfortable for the three-dimensional genome field because it amounts to saying that, for the specific task of assigning enhancers to genes, most of the usable contact information is simply distance, which means a predicted cell-type-specific contact map adds comparatively little to this task. The methodological consequence is the one to state in an exam: any claim that a predicted contact map improves enhancer–gene prediction must be demonstrated against a distance-only control, exactly as Akita's and UniversalEPI's distance-stratified evaluations insist, because otherwise the apparent improvement may be nothing more than the distance decay that any method reproduces.

**Grading keywords:** distance decay dominates contact-map variance, cell-type structure is a small modulation (0.75); the fallback makes ABC runnable anywhere, enabling the 131-cell-type application (0.5); uncomfortable because it implies distance carries most of the usable contact information for this task (0.5); demand a distance-only control, as in Akita and UniversalEPI (0.5).

</details>

**Q5.** A deep model improves on eQTL benchmarks but not on distal CRISPRi. Give three readings.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The first reading is that the models genuinely have not solved distal regulation, which is supported by the consistency of the result across very different architectures — attention in Enformer and AlphaGenome, state-space blocks in Cerberus, diffusion in HiCDiffusion — suggesting the limitation is not architectural, and supported more directly by Karollus and colleagues' demonstration that Enformer's nominal long-range capacity is not actually used, with predictions dominated by promoter-proximal sequence. The second is that the benchmark is underpowered and the ceiling is set by the data rather than by the models, since a screen's effect-size estimates are noisy, particularly for weak distal elements, and a correlation against a noisy target is bounded by the target's own reliability, so every method may be sitting near a ceiling imposed by measurement error. The third is cell-type mismatch: the screens are performed overwhelmingly in K562, so a model trained across many cell types must predict in the screened one, and any error in which cell type a prediction corresponds to will appear as an error in enhancer prediction rather than as what it is. The honest position is that all three contribute and the field cannot currently separate them, which is why what should be demanded of a new paper is not a better headline figure but a distance-stratified breakdown, an explicit ABC baseline run on the same data, and a statement of the benchmark's own reliability, ideally a test–retest correlation between screen replicates that bounds what any model could possibly score.

**Grading keywords:** models have not solved distal regulation, supported by architecture-independence and Karollus (0.75); benchmark noise sets a ceiling via target reliability (0.75); cell-type mismatch with K562 screens (0.5); the three demands, stratification, ABC baseline, benchmark reliability (0.75).

</details>

**Q6.** Explain the false-negative problem and its consequence for metric choice.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A screen reports as hits those elements whose perturbation produced a statistically significant change, and benchmarks then treat everything else as a negative; but a non-hit can arise for many reasons other than the element not being an enhancer. The effect may have been real but below the detection threshold, the guides may have been inefficient or the element inaccessible to dCas9, the gene may be buffered so that reducing one input changes little, the element may act redundantly with others as a shadow enhancer so that silencing it alone has no measurable effect, or it may act only in a condition or cell type that was not assayed. A model that correctly predicts such an element is therefore penalised for being right. The consequence for metrics is that any measure which depends heavily on the negative set becomes unreliable. The area under the receiver operating characteristic curve is especially vulnerable because the false-positive rate is computed over exactly that unreliable set, while the area under the precision–recall curve is somewhat more robust because precision at high recall is dominated by the positives, which is one reason the sequence-to-function papers report it. The most defensible choice is to evaluate the correlation of predicted with measured effect sizes among the tested positives, since that uses only elements with a measured quantitative effect and avoids the negative set entirely, which is why the Gasperini and Fulco comparisons are reported as correlations rather than as classification metrics.

**Grading keywords:** lists at least four reasons a true enhancer can be a non-hit, including shadow enhancers and limited power (0.75); a correct prediction is penalised (0.25); AUROC is most vulnerable because FPR uses the negative set; AUPRC is better because precision is positive-dominated (0.75); effect-size correlation among positives avoids negatives, as the papers in fact report (0.5).

</details>

**Q7.** What can ABC not do, and what follows about its role?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** ABC has no sequence input at all: it takes activity as given from measured accessibility and H3K27ac, so it cannot score a genetic variant, cannot predict what would happen in a cell type where those assays have not been performed, and cannot explain why an element is active, only use the fact that it is. It also requires Hi-C for its contact term or must fall back on a distance power law that discards cell-type-specific structure, and it is fitted on and evaluated against the same kind of screen data, so part of its apparent strength is a match between model and benchmark rather than a general truth. What follows is that ABC and the sequence models are not competitors on the same task: ABC answers which measured element regulates which gene in a cell type that has been assayed, and answers it well; the sequence models answer what a sequence or a variant would do, including in the absence of assays, which ABC cannot address at all. The correct role for ABC in any evaluation is therefore as the baseline that establishes how much of the enhancer-assignment task is explained by activity, distance and competition alone, so that a deep model's contribution is measured as what it adds beyond that, and a deep model that does not beat ABC on assignment has not shown that its sequence modelling helps with assignment, whatever else it may be good for.

**Grading keywords:** no sequence input, so no variant scoring, no unassayed cell types, no explanation of activity (0.75); needs Hi-C or loses cell-type specificity, and shares its data with its benchmark (0.5); the two answer different questions, stated explicitly (0.5); ABC's proper role is as the baseline establishing what activity, distance and competition alone explain (0.5).

</details>

**Q8.** Why does the nearest-gene heuristic fail, and what did the screens show?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The nearest-gene heuristic assigns each regulatory element, or each non-coding variant, to whichever gene's transcription start site is closest in linear sequence. The screens showed it is wrong a substantial fraction of the time, for several reasons that all follow from the same fact, namely that regulation operates through three-dimensional contact rather than linear adjacency. An enhancer can skip over an intervening gene entirely, because contact depends on chromatin folding and on insulation: a CTCF-anchored boundary between an element and its nearest gene can prevent them from interacting while permitting contact with a more distant gene in the same domain. Gene density varies, so in a dense region the nearest gene is nearest by only a small margin and carries little evidence; and the promoter the element competes most successfully for may not be the closest, since ABC's normalisation shows assignment depends on competition among elements and not on distance alone. The practical significance is large because the heuristic is the default in genome-wide association interpretation, where the output of a study is a set of variants and the question is which genes they act on; Nasser and colleagues' application of ABC across one hundred and thirty-one cell types to link risk variants to target genes exists precisely to replace it, and the reassignments it produces change which genes are nominated as disease-relevant.

**Grading keywords:** states the heuristic and that the screens showed it fails often (0.5); regulation is by three-dimensional contact, so elements skip genes, with insulation and boundaries as the mechanism (0.75); gene density and competition both undercut distance as evidence (0.5); the GWAS interpretation stake and Nasser's application (0.5).

</details>

**Q9.** Design the benchmark that would fairly compare ABC with a sequence model.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because the two take different inputs, the comparison must be defined on a task both can perform, which is element-to-gene assignment and effect size in a cell type where the assays ABC requires have been measured; anything involving variants or unassayed cell types is outside ABC's scope and should be reported separately rather than folded into a single number. I would fix the candidate element set, the gene set and the neighbourhood definition identically for both methods, since changing which elements are considered changes ABC's denominator and therefore its predictions. I would evaluate primarily by the correlation of predicted with measured effect sizes among tested elements with a quantitative measurement, avoiding the unreliable negative set, and report classification metrics only secondarily and with the caveat about false negatives; I would also report the test–retest correlation between screen replicates, since that bounds what any method can achieve and tells the reader how much of the remaining gap is even available. Results would be stratified by distance to the transcription start site, because the whole question is distal regulation and an aggregate figure is dominated by proximal elements, and a distance-only predictor would be included as a third arm so that both methods are measured against the trivial baseline. Cell type would be held fixed and the evaluation repeated in at least one non-K562 line, since a result in a single cell line cannot distinguish method quality from fit to that line. Finally the sequence model's training data would be audited for overlap with the screened loci, since an element whose measured activity was in the training tracks is not a held-out test, and the comparison would be repeated with those loci excluded.

**Grading keywords:** define the task both can do, assignment and effect size in an assayed cell type, reporting variant tasks separately (0.75); fix candidate elements, genes and neighbourhood identically, since they change ABC's denominator (0.5); effect-size correlation among positives, with replicate test–retest bounding the ceiling (0.75); distance stratification plus a distance-only arm (0.5); a second cell line and an audit for training overlap with the screened loci (0.5).

</details>

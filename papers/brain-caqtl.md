# Brain Enhancer caQTLs: Sequence Models Meet a Population Cohort

**Paper:** "Modeling cis-regulatory variation in human brain enhancers across a large Parkinson's Disease cohort." bioRxiv [10.64898/2026.03.15.711881](https://doi.org/10.64898/2026.03.15.711881) (March 2026). **A 2026 preprint — verify author list and details before quoting.**
**Lecture link:** L4 — what sequence-to-function models are *for*, tested on a real disease cohort rather than a benchmark. Compare [AlphaGenome](papers/alphagenome.md) and [AlphaGenome 2](papers/alphagenome2.md), [Sei](papers/sei.md), [ChromBPNet](papers/chrombpnet.md), [the ABC model](papers/abc-crispri.md), [EpiMap](papers/epimap.md), [Karollus](papers/karollus-enhancers.md).
**Keywords:** caQTL, chromatin accessibility QTL, meQTL, allele-specific chromatin accessibility, ASCA, cis-regulatory variation, Parkinson's disease cohort, cell-type-specific enhancer, sequence-to-function prediction, explainability, transcription factor binding site disruption, variant stratification, non-coding variation, brain regions

> **🔑 INPUT → OUTPUT (of the study, not a single model)**
>
> | | Specification |
> |---|---|
> | **Data integrated** | (cite index="126-1">Chromatin accessibility quantitative trait loci (caQTL), DNA methylation QTL (meQTL), and allele-specific chromatin accessibility (ASCA)</cite>, across two brain regions in a large Parkinson's disease cohort |
> | **Resource produced** | (cite index="126-1">53,841 high-confidence cis-acting genetic variants that modulate cell type-specific enhancer accessibility in one or both brain regions</cite> |
> | **Model role** | (cite index="126-1">Sequence-to-function models can accurately predict the impact of these variants directly from the genomic sequence.</cite> |
> | **Interpretation layer** | (cite index="126-1">Novel explainability approaches allowed stratifying these variants according to their regulatory function, with the majority disrupting specific transcription factor binding sites in a cell type specific manner.</cite> |
> | **Stated contribution** | (cite index="126-1">A unique resource and new sequence modeling strategies to interpret functional non-coding variation in the human brain.</cite> |

> **TL;DR.** Almost every sequence-to-function evaluation on this site runs against a *benchmark* — GTEx eQTLs, CRISPRi screens, MPRA libraries. This paper instead builds the ground truth itself: a large Parkinson's cohort, two brain regions, three orthogonal kinds of evidence for regulatory variation (**caQTL**, **meQTL**, **allele-specific accessibility**), and 53,841 variants that survive all of it. Then it asks whether sequence models can predict their effects — and answers yes — before using explainability to **sort the variants by mechanism**, finding that most disrupt specific transcription-factor binding sites in a cell-type-specific way. It is the application paper the L4 block needs, because it shows what the models are actually good for and in which tissue.

> **🧭 EXAM USE.** Four things. (1) **Why three orthogonal evidence types beat one** — the convergent-evidence design, which is the paper's methodological core. (2) **Why allele-specific accessibility is the cleanest of the three** — a within-individual control. (3) **Why brain is the hard and important tissue** for this. (4) **Stratifying variants by mechanism**, which is what turns a list into a resource.

---

## 1. Three kinds of evidence, and why all three

🧮 **What each measures, and its specific confound.**

| Evidence | What it shows | Confound |
|---|---|---|
| **caQTL** | A genotype at a variant associates with accessibility at a nearby peak, across individuals | A **between-individual** association, so it inherits linkage disequilibrium: the causal variant may be any of several in the haplotype, and population structure or batch can mimic the signal |
| **meQTL** | A genotype associates with DNA methylation at a nearby CpG | Same LD problem; methylation is also partly a *consequence* of accessibility rather than an independent read-out, so meQTL and caQTL are not fully orthogonal |
| **ASCA** | Within a **single heterozygous individual**, the two alleles at the same locus show different accessibility in the same nuclei | Needs heterozygotes and sufficient read depth over the variant; subject to reference-mapping bias, which must be corrected |

⚖️ **Why ASCA is the strongest and why it is listed third anyway.** Allele-specific accessibility is a **within-individual, within-cell** comparison: both alleles sit in the same nucleus, the same chromatin environment, the same individual's genetic background, the same batch. So every confound that acts at the level of the person — ancestry, age, medication, dissection, library prep — is controlled *by design*, because it affects both alleles equally. That is a far stronger design than a cross-individual QTL, and it is the same logic as [MrVI](papers/mrvi.md)'s counterfactual (hold the cell fixed, vary the label) and [Zo-1](papers/zo1.md)'s within-cell framing. Its weakness is coverage: it only works where an individual is heterozygous *and* reads overlap the variant, so it cannot be computed genome-wide.

🧮 **Hence the combination, and this is the design argument to give.** caQTL and meQTL give **breadth** — every variant with sufficient minor allele frequency, genome-wide — at the cost of LD ambiguity. ASCA gives **precision** on the subset it can reach, resolving which variant in a haplotype is causal because only the actual variant creates an allelic imbalance at that site. Requiring convergence across the three therefore yields a set that is both large and credible: 53,841 variants described as **high-confidence** precisely because they are not resting on a single association. **Convergent evidence from methods with uncorrelated confounds is the only way to get both coverage and reliability**, and it is the same argument as [TxPert](papers/txpert.md)'s multiple graphs and [MPRabc](papers/mprabc.md)'s complementary features.

---

## 2. Why brain, and why it is hard

🧮 **Three reasons this tissue is the test case that matters.**

**(i) Most GWAS signal for neurological disease is non-coding and brain-specific.** Parkinson's, Alzheimer's and psychiatric disease loci overwhelmingly fall outside genes, so interpreting them requires knowing what the variant does to regulation *in brain cell types* — and a model trained predominantly on cell lines has no relevant output. This is the clearest instance of the closed-vocabulary problem discussed on [Decima](papers/decima.md) and [AlphaGenome 2](papers/alphagenome2.md).

**(ii) Brain is cell-type-heterogeneous and the cell types are not interchangeable.** Neurons, astrocytes, oligodendrocytes and microglia have profoundly different regulatory landscapes, and a variant may alter an enhancer in microglia and nothing elsewhere — which matters enormously for Parkinson's and Alzheimer's, where microglial regulation is strongly implicated. A bulk measurement averages this away, which is why the paper's variants are explicitly **cell-type-specific**.

**(iii) It cannot be assayed experimentally the way cell lines can.** There is no CRISPRi screen in primary human neurons at the scale of the K562 screens, and no reporter library covering brain enhancers comparably. **So brain is exactly the setting where prediction must substitute for perturbation** — which makes it both the most valuable place to validate a sequence model and the place where validation is hardest.

⚖️ **And the cohort design caveat.** A Parkinson's cohort is not a healthy population: disease status, medication, age and post-mortem interval all vary and may correlate with genotype through population structure or with accessibility directly. For a *cis*-regulatory QTL this is less damaging than for a case–control analysis, because the comparison is within-locus and genotype is randomised at meiosis — but any claim that a variant's effect differs by disease status requires much more care than the main caQTL analysis does.

---

## 3. What the sequence models contribute

(cite index="126-1">Sequence-to-function models can accurately predict the impact of these variants directly from the genomic sequence.</cite>

🧮 **Read this claim carefully, because its structure matters.** The models are *not* being used to discover the variants — the variants come from measured QTLs and allelic imbalance. The models are being used to **predict effects that were independently measured**, which is a genuine held-out test: the measurement exists, the model never saw it, and agreement is therefore evidence about the model rather than a circular fit.

**Why that is more informative than a GTEx eQTL benchmark.** An eQTL associates a variant with *expression*, several mechanistic steps downstream, so a model predicting accessibility is evaluated against an outcome it does not directly predict. A caQTL associates a variant with *accessibility* — which is exactly what models like [ChromBPNet](papers/chrombpnet.md), and the accessibility heads of [AlphaGenome](papers/alphagenome.md), output. **The prediction and the measurement are the same quantity**, which removes a layer of mechanistic slack and makes the comparison much tighter. It also means a failure is more interpretable: the model got accessibility wrong, rather than possibly getting accessibility right and the downstream consequence wrong.

⚠️ **What "accurately" needs qualifying with.** The claim requires the usual three things before it can be compared with anything: performance **stratified by distance** to the transcription start site, since aggregate figures are dominated by proximal variants; **matched negatives** chosen on allele frequency and local accessibility, since otherwise a model can score by exploiting those; and an explicit **conservation baseline**, because a phyloP-style score is free and is what a sequence model partly recapitulates. **Check the paper for these before quoting the accuracy.**

---

## 4. Stratification by mechanism: what makes it a resource

(cite index="126-1">Novel explainability approaches allowed stratifying these variants according to their regulatory function, with the majority disrupting specific transcription factor binding sites in a cell type specific manner.</cite>

🧮 **Why a mechanism label is worth more than a score.** A ranked list of 53,841 variants with effect sizes tells you *which* variants matter. A stratification tells you *how* each one acts — this one destroys a CTCF site, that one creates a new SOX motif, another alters accessibility without touching any recognisable motif. Three consequences:

1. **Testability.** "Disrupts a specific TF binding site" is a falsifiable claim with an obvious experiment — knock down or perturb that factor and the variant's effect should change — whereas "has a large predicted effect" suggests no experiment at all.
2. **Triage for follow-up.** If the implicated factor is expressed in the relevant cell type and has known disease links, the variant is a strong candidate; if the implicated factor is not expressed there, the prediction is probably wrong, which is a **free internal consistency check**.
3. **It identifies the residual.** Variants that change accessibility *without* disrupting a recognisable motif are the interesting failures — they may act through mechanisms the model's motif vocabulary does not contain, and they are where the next method is needed.

⚖️ **The standing caution about attribution.** Explainability methods identify which sequence the *model* used, not which sequence *functions* — the point made on [Decima](papers/decima.md) §5 and [scPRINT](papers/scprint.md) §3. Here the position is better than usual, because the variant effects being explained were independently measured, so the attributions are explaining a real signal rather than a model artefact. But "disrupts a TF binding site" remains a hypothesis about mechanism, and the motif vocabulary used to make the call carries its own bias: families with near-identical motifs cannot be resolved, exactly as on [GET](papers/get.md) §2.

---

## 5. Limitations

- **A Parkinson's cohort, not a healthy population**: disease, medication, age and post-mortem interval vary (§2), which is tolerable for *cis* QTLs and much less so for any disease-interaction claim.
- **Two brain regions**, so regional coverage is limited and cell types present elsewhere are unrepresented.
- **ASCA coverage is partial** — heterozygotes and read depth over the variant are required — so the strongest evidence type reaches only a subset (§1).
- **meQTL is not fully independent of caQTL**, since methylation is partly downstream of accessibility, so "three orthogonal types" overstates the independence slightly.
- **Accessibility is not function**: an altered peak is not a demonstrated change in gene expression, let alone in phenotype — the standing gap that only [CRISPRi-style perturbation](papers/abc-crispri.md) closes, and which cannot currently be closed at scale in primary brain tissue.
- **Attribution identifies model use, not function**, and motif vocabularies cannot resolve paralogous factors (§4).
- **No prospective validation** of the stratification is reported in the abstract; the designed test would perturb an implicated factor and check that the variant's effect changes.
- **A 2026 preprint.**

---

## 6. Exam-style questions

**Q1.** Why integrate caQTL, meQTL and allele-specific accessibility rather than using one?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because they trade breadth against precision in opposite directions and their confounds differ. A chromatin accessibility quantitative trait locus shows that a genotype associates with accessibility at a nearby peak across individuals, which is computable for every variant above a minor allele frequency threshold and therefore gives genome-wide breadth, but it is a between-individual association and inherits linkage disequilibrium, so the causal variant may be any of several on the haplotype, and population structure or batch effects can mimic the signal. A methylation quantitative trait locus has the same linkage problem and additionally is not fully independent, since methylation is partly a consequence of accessibility rather than an independent read-out. Allele-specific chromatin accessibility instead compares the two alleles at the same locus within a single heterozygous individual, so both alleles sit in the same nucleus, the same chromatin environment, the same genetic background and the same batch, which means every confound acting at the level of the person — ancestry, age, medication, dissection, library preparation — is controlled by design because it affects both alleles equally; its weakness is coverage, since it requires heterozygosity and reads overlapping the variant and therefore cannot be computed genome-wide. Combining them yields a set that is both large and credible, which is why the fifty-three thousand eight hundred and forty-one variants are described as high-confidence: they do not rest on a single association. The general principle is that convergent evidence from methods whose confounds are uncorrelated is the only way to obtain coverage and reliability simultaneously.

**Grading keywords:** caQTL gives breadth but is a between-individual association with LD ambiguity and population-structure confounding (0.75); meQTL shares the LD problem and is partly downstream of accessibility, so not fully orthogonal (0.5); ASCA is within-individual and within-nucleus, controlling person-level confounds by design, but limited by heterozygosity and depth (0.75); convergence gives size plus credibility, hence "high-confidence" (0.5).

</details>

**Q2.** Why is allele-specific accessibility the strongest design?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because it is a within-individual and within-cell comparison, so the two things being compared differ only in the variable of interest. The two alleles at a heterozygous locus occupy the same nucleus, experience the same trans environment of transcription factors and chromatin regulators, belong to the same individual with the same ancestry, age, disease status and medication history, and were processed in the same library preparation, so any factor operating at the level of the person or the sample affects both alleles identically and cancels in the comparison. By contrast a cross-individual quantitative trait locus compares people, so every difference between those people is a potential confound and must be controlled statistically rather than by design. Crucially, allelic imbalance also resolves the linkage disequilibrium ambiguity that afflicts quantitative trait loci, because only the actual variant present on a given read creates an allelic difference at that site, whereas a neighbouring variant in linkage would be inherited together across individuals and so could not be distinguished in a population association. The logical structure is the same as two other designs in this course: MrVI's counterfactual holds a cell's latent state fixed and varies only the sample label in order to avoid comparing different cells, and Zo-1 and State both frame prediction as a within-cell or within-population comparison for the same reason. The weakness is coverage, since the method requires an individual to be heterozygous at the variant and requires reads to overlap it at sufficient depth, so it reaches only a subset of variants and cannot be used genome-wide, which is precisely why it is combined with the broader but weaker quantitative trait locus evidence.

**Grading keywords:** within-individual and within-nucleus, so trans environment, background, disease, medication and batch all cancel (0.75); cross-individual QTLs must control confounds statistically instead (0.5); allelic imbalance resolves LD ambiguity because only the actual variant creates imbalance at that site (0.75); the MrVI counterfactual and within-cell parallels (0.5); coverage limits require heterozygosity and depth (0.25).

</details>

**Q3.** Why is brain the hard and important tissue here?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** For three reasons. First, the great majority of genome-wide association signal for neurological disease is non-coding and brain-specific, so interpreting a Parkinson's, Alzheimer's or psychiatric locus requires knowing what the variant does to regulation in brain cell types, and a model whose outputs cover predominantly cell lines has no relevant output at all; this is the clearest instance of the closed-output-vocabulary limitation that affects Decima, whose cellular contexts are fixed by its training atlas, and which conditioning-as-input designs such as AlphaGenome 2 are intended to escape. Second, brain is profoundly cell-type-heterogeneous and its cell types are not interchangeable, since neurons, astrocytes, oligodendrocytes and microglia have very different regulatory landscapes and a variant may alter an enhancer in microglia and nowhere else, which matters a great deal given how strongly microglial regulation is implicated in both Parkinson's and Alzheimer's disease; a bulk measurement averages this away, which is why the paper's variants are explicitly cell-type-specific. Third, brain cannot be assayed experimentally in the way cell lines can, since there is no CRISPR interference screen in primary human neurons at anything like the scale of the K562 screens and no reporter library covering brain enhancers comparably, so brain is precisely the setting in which prediction must substitute for perturbation. That makes it simultaneously the most valuable place to validate a sequence model, because it is where the models would actually be used, and the place where validation is hardest, because the interventional ground truth that would settle matters elsewhere is unavailable.

**Grading keywords:** neurological GWAS signal is non-coding and brain-specific, and cell-line-trained models have no relevant output, linking to the closed-vocabulary problem (0.75); cell-type heterogeneity with named cell types and microglial relevance to PD and AD, averaged away by bulk (0.75); no CRISPRi or reporter resources at cell-line scale, so prediction must substitute for perturbation (0.75); hence most valuable and hardest to validate simultaneously (0.25).

</details>

**Q4.** Why is a caQTL a tighter test of a sequence model than a GTEx eQTL?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because the predicted quantity and the measured quantity are the same thing. An expression quantitative trait locus associates a variant with gene expression, which lies several mechanistic steps downstream of anything a chromatin model outputs: the variant must alter transcription factor binding, which must alter accessibility, which must alter promoter activity, which must alter transcript abundance, and any of those steps can break the chain or be compensated. So a model predicting accessibility evaluated against an expression association is being tested on an outcome it does not directly predict, and a failure is ambiguous between the model being wrong about accessibility and the model being right about accessibility while the downstream consequence differs. A chromatin accessibility quantitative trait locus instead associates a variant with accessibility, which is exactly what ChromBPNet outputs and what the accessibility heads of AlphaGenome output, so the mechanistic slack is removed and the comparison is much tighter; a failure localises cleanly to the model's accessibility prediction. It is also worth noting the structure of the evaluation: the models are not being used to discover the variants, which come from measured quantitative trait loci and allelic imbalance, but to predict effects that were independently measured, which is a genuine held-out test because the measurement exists and the model never saw it, so agreement is evidence about the model rather than a circular fit. The accuracy claim nonetheless needs the usual three qualifications before it can be compared with anything, namely stratification by distance to the transcription start site, negatives matched on allele frequency and local accessibility, and an explicit conservation baseline such as phyloP, which is free and which a sequence model partly recapitulates.

**Grading keywords:** eQTLs are several mechanistic steps downstream, so failure is ambiguous between accessibility and downstream steps (0.75); caQTLs measure the same quantity models output, as in ChromBPNet and AlphaGenome's accessibility heads, localising failure (0.75); the evaluation is genuinely held out since the models predict independently measured effects rather than discovering them (0.5); the three qualifications, distance stratification, matched negatives, conservation baseline (0.75).

</details>

**Q5.** Why is stratification by mechanism worth more than a ranked list?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because a mechanism label converts a prediction into something that can be acted upon and checked. A ranked list of fifty-three thousand variants with effect sizes tells a reader which variants matter but suggests no experiment and offers no internal check. A stratification states how each variant acts, for example that it destroys a CTCF site, creates a new SOX motif, or changes accessibility without touching any recognisable motif, and three things follow. First, testability: the claim that a variant disrupts a specific transcription factor binding site is falsifiable by an obvious experiment, since perturbing or depleting that factor should change the variant's effect, whereas a large predicted effect size implies no such experiment. Second, triage: if the implicated factor is expressed in the relevant cell type and has known disease associations the variant becomes a strong candidate, while if the implicated factor is not expressed in that cell type the prediction is probably wrong, which is a free internal consistency check requiring no new data. Third, it identifies the residual, since variants that alter accessibility without disrupting any recognisable motif are the interesting failures: they may act through mechanisms absent from the model's motif vocabulary, such as changes to nucleosome positioning, DNA shape or methylation context, and they mark where the next method is needed. The standing caution is that explainability identifies which sequence the model used rather than which sequence functions, although the position here is better than usual because the effects being explained were independently measured, so the attributions explain a real signal rather than a model artefact; and the motif vocabulary itself carries bias, since families with near-identical position weight matrices cannot be resolved, exactly as in GET.

**Grading keywords:** a ranked list suggests no experiment and offers no check (0.5); testability, since a named factor gives a perturbation experiment (0.75); triage plus the free consistency check from whether the factor is expressed in that cell type (0.75); the no-motif residual as the interesting failure, naming candidate alternative mechanisms (0.5); attribution identifies model use, mitigated here by independent measurement, with motif-family resolution limits (0.5).

</details>

**Q6.** What are the risks of using a Parkinson's cohort?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The cohort is not a healthy population, so disease status, medication history, age and post-mortem interval all vary across individuals and may correlate either with genotype, through population structure, or directly with chromatin accessibility. Several of these have plausible direct effects on the measurement: post-mortem interval degrades nuclei and alters apparent accessibility, dopaminergic medication changes neuronal and glial state, and advanced disease changes cell-type composition, with dopaminergic neuron loss being the defining pathology, so the mixture of cells contributing to a bulk or pseudobulk accessibility measurement differs systematically between individuals. For a cis-regulatory quantitative trait locus this is considerably less damaging than for a case–control comparison, because the analysis is within-locus and genotype is randomised at meiosis, so a confounder would have to be associated with genotype specifically rather than merely with accessibility in order to create a false positive, and standard practice controls for ancestry with genetic principal components. It is nonetheless not harmless, because cell-type composition differences can produce apparent cell-type-specific caQTLs if deconvolution or cell-type assignment is imperfect, and because allele-specific analysis is protected from all of this by design, which is an additional argument for weighting that evidence most heavily. Where the design becomes genuinely fragile is in any claim that a variant's regulatory effect differs between cases and controls, since that is an interaction test requiring far greater power and much stricter control of every confound than the main quantitative trait locus analysis, and such a claim should not be accepted on the same evidence that supports the main catalogue.

**Grading keywords:** disease, medication, age and post-mortem interval vary and may correlate with genotype or accessibility (0.75); names direct mechanisms, PMI degradation, medication, composition shifts from neuron loss (0.75); less damaging for cis QTLs since genotype is randomised at meiosis and a confounder must track genotype (0.75); composition shifts can fake cell-type-specific caQTLs, and ASCA is protected by design (0.5); disease-interaction claims are far more fragile (0.25).

</details>

**Q7.** Accessibility is not function. What follows?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** That the catalogue establishes a necessary rather than a sufficient condition. A variant shown to alter chromatin accessibility at a cell-type-specific enhancer has been shown to change the chromatin state of a candidate regulatory element, but not that any gene's expression changes, nor which gene, nor that any cellular phenotype follows. Several things can break the chain: the element may be redundant with others acting as shadow enhancers, so losing it changes nothing measurable; the gene may be buffered, so a reduced regulatory input produces little expression change; the element may contact no gene whose expression matters; and accessibility changes of small magnitude may be below any functional threshold. This is the same gap that separates Hi-C contact from functional enhancer–gene linkage and that separates transcription factor binding from regulation, and in every case only interventional evidence closes it, which for enhancers means CRISPR interference. The difficulty specific to this study is that such evidence cannot currently be obtained at scale in primary human brain tissue, since there is no screen in primary neurons comparable to the K562 screens, so the gap cannot be closed with existing technology and must instead be acknowledged. What can be done is to narrow it by convergence: link the variant to a gene using orthogonal evidence such as expression quantitative trait loci in the same tissue or activity-by-contact-style predictions, check that the implicated transcription factor is expressed in the implicated cell type, and prioritise variants where several independent lines agree. The honest framing of the resource is therefore that it is a high-confidence catalogue of variants that change enhancer chromatin state in specific brain cell types, which is a strong basis for prioritisation and not a set of established disease mechanisms.

**Grading keywords:** a necessary not sufficient condition, with the chain to expression and phenotype unestablished (0.75); names breaking points, redundancy, buffering, no relevant target, sub-threshold magnitude (0.75); the same gap as contact-versus-linkage and binding-versus-regulation, closed only by intervention (0.5); CRISPRi is unavailable at scale in primary brain, so the gap must be acknowledged (0.5); narrowing by convergence and honest framing of the resource (0.5).

</details>

**Q8.** How would you validate the mechanistic stratification?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The stratification's central claim is that a majority of these variants act by disrupting specific transcription factor binding sites in a cell-type-specific manner, which makes three testable predictions and each suggests an experiment. The first and cheapest is an internal consistency check requiring no new data: the implicated factor should be expressed, and ideally its motif should be enriched in accessible chromatin, in the cell type where the variant's effect was observed; the fraction of calls failing this check bounds the stratification's error rate from below and can be computed immediately from the same single-nucleus data. The second is a direct test of the mechanism: perturb or deplete the implicated factor and verify that the variant's allelic effect diminishes, since if the variant acts by disrupting that factor's site then removing the factor should abolish the difference between alleles; this is feasible in an induced pluripotent stem cell-derived neuronal or microglial model even though it is not feasible at cohort scale. The third is a sequence-level test: a reporter assay comparing the reference and alternative alleles, together with constructs in which the implicated motif is ablated independently, should show that the allelic difference disappears when the motif is already destroyed, which isolates the motif as the mediator. Beyond these I would hold out a subset of variants from whatever tuning informed the explainability method and report the stratification's accuracy on them, since attribution methods have free choices that can be tuned to produce interpretable-looking output; and I would report the no-recognisable-motif class explicitly with its size, because an unusually small residual suggests the motif vocabulary is being stretched to fit, while a large one marks the limit of current mechanistic coverage and is the honest place to direct future work.

**Grading keywords:** the free internal check that the implicated factor is expressed in the implicated cell type, bounding the error rate from existing data (0.75); deplete the factor and verify the allelic effect diminishes, feasible in an iPSC-derived model (0.75); a reporter assay with motif-ablated constructs isolating the motif as mediator (0.75); hold out variants from any tuning of the explainability method (0.5); report the no-motif residual's size and interpret both extremes (0.25).

</details>

**Q9.** What does this paper show about the state of sequence-to-function models?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It shows that they work well enough to be useful on a real problem in a tissue where the alternative is nothing, which is a different and in some ways more informative statement than a benchmark ranking. The models are reported to predict accurately the effects of variants whose effects were measured independently, on the same quantity the models output, namely chromatin accessibility, so the test is genuinely held out and mechanistically tight rather than mediated by several downstream steps as a GTEx expression comparison would be. At the same time the paper implicitly delineates what the models cannot do. They did not find the variants, which came from measured quantitative trait loci and allelic imbalance, so discovery still required the cohort; they predict accessibility rather than function, so the gap to gene expression and phenotype remains and cannot be closed experimentally in primary brain at present; and the mechanistic interpretation required new explainability work on top of the predictions rather than falling out of them. The broader lesson for the course is that the useful framing is complementary rather than competitive: population-scale measurement supplies ground truth and discovery, sequence models supply prediction where measurement is impossible and a mechanistic hypothesis for each variant, and the combination is stronger than either, in the same way that activity-by-contact needs measured assays while sequence models can score variants that no assay covers. It also reinforces the point that the field's hardest remaining problem is not accuracy on benchmarks but coverage of cell types that matter, since the reason this work is valuable is precisely that brain cell types are poorly represented in the atlases those models were trained on.

**Grading keywords:** the models predict independently measured effects on the quantity they output, a tight held-out test unlike a GTEx comparison (0.75); delineates limits, they did not discover the variants, predict accessibility not function, and needed added explainability (0.75); the complementary framing, measurement for truth and discovery, models for prediction and mechanism where assays are impossible (0.75); the remaining hard problem is cell-type coverage, which is why this work matters (0.5).

</details>

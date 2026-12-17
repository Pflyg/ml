# multiCAsp: Multi-Task Modelling of Alternative Splicing from Sequence

**Paper:** multiCAsp (arXiv 2611.20580, 2026) — multi-task prediction of alternative splicing outcomes across tissues/conditions from sequence. Check the preprint for the exact event types, tissue panel and splits before quoting figures.
**Lecture link:** L4–L6 (sequence-to-function), as the **non-expression** output modality. Compare [AlphaGenome](papers/alphagenome.md) and [AlphaGenome 2](papers/alphagenome2.md) (which added splicing to a multi-modal output), [Borzoi](papers/borzoi.md) (RNA coverage, hence implicit splicing), [SpliceAI](papers/spliceai.md)-style predictors, and [Enformer](papers/enformer.md).
**Keywords:** alternative splicing, percent spliced in, PSI, exon skipping, splice site prediction, multi-task learning, tissue-specific splicing, cryptic splice site, RNA binding protein motifs, branch point, variant effect, deep intronic variants, cassette exon, mutually exclusive exons

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Input** | DNA (pre-mRNA) **sequence** around the splice event, typically the exon plus flanking intronic context |
> | **Output** | Splicing **quantities**, principally **percent spliced in (PSI)** per event, predicted jointly across **multiple tissues or conditions** (the multi-task part) |
> | **Event types** | Cassette-exon skipping, alternative 5′/3′ sites, intron retention, mutually exclusive exons |
> | **Why multi-task** | Splicing is tissue-specific; sharing a trunk across tissues lets the model learn shared splicing grammar while a per-tissue head captures the differences |
> | **Use** | Variant interpretation: which variants create, destroy or shift splice-site usage, including **deep intronic** ones |

> **TL;DR.** Splicing is where sequence-to-function prediction works best, because the code is relatively local and the output is a well-defined ratio. **Two questions are distinct and routinely conflated**: *where* are the splice sites (a classification problem, largely solved by SpliceAI-class models) and *how much* is each used in a given tissue (a quantitative, condition-dependent problem). multiCAsp targets the second with multi-task learning across tissues. The clinical motivation is sharp: a large fraction of pathogenic variants act by disrupting splicing, including deep intronic variants that no coding-focused analysis would flag.

> **🧭 EXAM USE.** Use this to show you can handle a **non-expression output modality** and the **classification-versus-quantification** distinction. Be ready to (i) define PSI and say why it is a good target, (ii) explain why splicing is more predictable than expression, (iii) say what multi-task buys across tissues, and (iv) discuss variant interpretation including the ascertainment problem in training on known pathogenic variants.

---

## 0. The problem, in plain terms

🧮 **What splicing is, mechanically.** A pre-mRNA contains exons and introns; the spliceosome removes introns and joins exons, guided by the 5′ splice site (donor, at the intron's start), the 3′ splice site (acceptor, at its end), the branch point and the polypyrimidine tract, plus **splicing enhancers and silencers** — short motifs bound by RNA-binding proteins that promote or suppress use of a nearby site. Because RBP expression differs between tissues, **the same sequence is spliced differently in different cells**.

🧮 **Percent spliced in, and why it is an unusually good prediction target.** For a cassette exon, PSI is the fraction of transcripts that include the exon:

$$\mathrm{PSI} = \frac{\text{inclusion reads}}{\text{inclusion reads} + \text{exclusion reads}}$$

| Property | Consequence |
|---|---|
| It is a **ratio** | Sequencing depth and gene expression level largely cancel, so the target needs far less normalisation than expression |
| Bounded in $[0,1]$ | Well-defined scale, comparable across genes and tissues |
| **Locally determined** | The relevant sequence is mostly within a few hundred to a few thousand bases, unlike enhancers at hundreds of kilobases |
| **Measurable per event** | Junction reads give a direct readout, with a quantifiable sampling error |

⚖️ **Why that makes splicing the success story of sequence-to-function.** Expression depends on distal enhancers whose reachability is cell-type-specific and must be inferred, which is why expression models plateau. Splicing depends mostly on local motifs within a window a model can see entirely. **So the comparison "splicing prediction is better than expression prediction" is not about model quality but about how far the causal information sits from the output** — the single most useful framing for this page.

---

## 1. Classification versus quantification

🧮 **Two problems, routinely conflated.**

| Problem | Formulation | Status |
|---|---|---|
| **Where are the splice sites?** | Per-base classification: donor / acceptor / neither | Largely solved — SpliceAI-class models reach high accuracy, and crucially this is **tissue-independent**, since a splice site is a property of the sequence |
| **How much is each used, here?** | Regression on PSI, per tissue/condition | **Not solved** — this is tissue-dependent, since it depends on RBP concentrations, and it is what multiCAsp targets |

⚖️ **Why the second is harder in a specific way.** A site's usage depends on **competition**: a strong site nearby suppresses a weak one, so PSI is a function of the *relative* strength of alternatives, not of any one site's intrinsic score. It also depends on **trans factors** (RBP levels) that are not in the input sequence at all — the same identity problem as for enhancers, one level down. **Multi-task learning across tissues is the response: the tissue is handled by indexing an output head** rather than by supplying RBP levels as input.

🧮 **And that is a recognisable design choice with a known cost.** A per-tissue output head means the model **cannot predict a tissue it was not trained on**, exactly as Akita cannot predict an unseen cell type and Decima cannot predict an unseen context. The alternative — supplying RBP expression as an *input*, making a new tissue a new input vector — is the AlphaGenome 2 / C.Origami strategy and is what a successor to this model would do. **Stating that upgrade path is a good way to show command of the course's central axis.**

---

## 2. What multi-task buys

🧮 **The argument for sharing.** Splicing grammar — what a strong donor looks like, how a polypyrimidine tract contributes — is **shared across tissues**, while the modulating RBP motifs differ in effect. A shared trunk learns the grammar once from all tissues' data, and per-tissue heads learn only the deviations, which is far more data-efficient than training one model per tissue. It also **regularises**: tissues with few measured events borrow strength from those with many.

⚖️ **And the costs.** Shared trunks can **average away** genuinely tissue-specific mechanisms if the heads are too small; negative transfer is possible when tissues differ systematically; and the shared representation makes per-tissue error harder to attribute. **The diagnostic is per-tissue reporting rather than a pooled number**, plus comparison against single-tissue models for the data-rich tissues, where sharing should help least and may hurt.

---

## 3. Variant interpretation

🧮 **The clinical case.** A substantial share of pathogenic variants act through splicing, and the ones that matter most for diagnosis are those a coding analysis misses:

- **Deep intronic variants** creating a cryptic splice site, so a pseudo-exon is included.
- **Synonymous** variants disrupting an exonic splicing enhancer — invisible to protein-level reasoning because the amino acid does not change.
- **Branch point** variants, far from the canonical sites.

🧮 **Why PSI prediction specifically helps.** A classifier says "this creates a site"; a quantitative model says **how much** of the transcript pool will use it, which is what determines whether a variant is pathogenic or tolerated, since partial disruption of a non-essential isoform may be harmless while a 90% shift is not. **The quantitative target is the clinically relevant one**, which is the strongest argument for this paper's framing.

⚖️ **The ascertainment problem, which must be raised.** Models evaluated on known pathogenic splicing variants are evaluated on a set assembled **because** the variants were recognised as splice-affecting, typically by proximity to canonical sites or by prior tools. Training or validating on them therefore inherits that bias, and performance on deep intronic or branch-point variants — the cases of real interest — is estimated from very few examples. **The informative evaluations are therefore experimental**: saturation mutagenesis of splicing reporters or MPRA-style assays, which give unbiased, quantitative measurements across all variants in a window, including the ones no clinician ever flagged. This is the identical argument made for enhancer-variant models and MPRA evaluation elsewhere in the course.

---

## Limitations

- **Tissue is indexed, not conditioned**, so unseen tissues are unreachable; supplying RBP expression as input is the upgrade.
- **PSI is noisy at low coverage**, since it is a ratio of small counts, so low-expression events have wide error bars and a model should be scored against that measurement error, not against a point estimate.
- **Bulk PSI averages over cells**, so a cell-state-specific isoform shift is diluted; single-cell and long-read measurement address this.
- **Short reads assign junctions, not isoforms** — PSI per event is well defined but full isoform structure is not, so coordinated multi-event splicing is weakly constrained.
- **Ascertainment bias** in pathogenic-variant benchmarks.
- **Competition between sites** means an event cannot always be modelled in isolation, and windows that cut off a competing site mis-specify the problem.

---

## Exam-style questions

**Q1.** Define PSI and explain why it is a good prediction target.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** For a cassette exon, percent spliced in is the fraction of transcripts that include the exon, computed from RNA sequencing as the inclusion junction reads divided by the sum of inclusion and exclusion junction reads. It is an unusually good prediction target for four reasons. Being a ratio of reads from the same locus, sequencing depth and the gene's overall expression level largely cancel, so the target requires far less normalisation than expression does and is comparable across genes and samples without the depth corrections that dominate single-cell and bulk expression modelling. Being bounded between zero and one, it has a well-defined scale that is comparable across genes and tissues, so a model's errors mean the same thing everywhere. Being locally determined, the sequence that causes it lies mostly within a few hundred to a few thousand bases around the event, comprising the donor and acceptor sites, the branch point, the polypyrimidine tract and nearby splicing enhancers and silencers, so a model with a modest window can see essentially all the causal sequence. And being measurable per event from junction reads, it has a direct readout with a quantifiable sampling error, which means the measurement uncertainty can be estimated and a model can be scored against it rather than against a point estimate. The caveat attached to the last point is that PSI is a ratio of small counts at low-coverage events, so its variance is large where expression is low, and an evaluation that treats all events equally will be dominated by noise in exactly the events where the measurement is least reliable.

**Grading keywords:** defines PSI as inclusion over inclusion plus exclusion junction reads (0.75); the ratio cancels depth and expression, needing little normalisation (0.75); bounded scale comparable across genes and tissues (0.5); locally determined, with the named cis elements within a short window (0.75); direct per-event readout with quantifiable sampling error, and the low-coverage variance caveat (0.5).

</details>

**Q2.** Why is splicing more predictable from sequence than expression?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because the causal sequence sits much closer to the output. Expression depends on enhancers that can be hundreds of kilobases from the promoter, and whether a given enhancer acts depends on whether it physically contacts that promoter, which is determined by three-dimensional folding that is cell-type-specific and is not identified by sequence at all, since DNA is identical in every cell. An expression model must therefore implicitly solve the folding problem from an input that does not contain the answer, which is why such models plateau and why supplying measured contacts or accessibility is the recurring fix. Splicing, by contrast, is determined mostly by local elements, the donor and acceptor sites, the branch point, the polypyrimidine tract and nearby enhancer and silencer motifs, nearly all within a window that a model can see in full, so the model is not being asked to infer anything that lies outside its input. The framing that follows, and it is the most useful one for comparing these literatures, is that the apparent superiority of splicing prediction is not a statement about model quality but about how far the causal information sits from the output. Two qualifications keep the answer honest. Splicing is not entirely local, since long-range secondary structure and co-transcriptional kinetics influence site choice, so very long introns are harder. And splicing does share one problem with expression, namely trans factors: RNA-binding protein concentrations differ between tissues and are not in the sequence, which is the same cell-identity problem one level down, handled here by per-tissue output heads rather than solved.

**Grading keywords:** expression depends on distal enhancers whose reachability requires cell-type-specific folding not present in sequence (0.75); so expression models must infer what their input lacks, hence the plateau and the measured-input fixes (0.5); splicing is determined by local elements inside the model's window (0.75); the framing that distance of causal information, not model quality, explains the gap (0.75); qualifications, long-range structure and trans factors as the shared identity problem (0.5).

</details>

**Q3.** Distinguish splice-site classification from PSI quantification.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Classification asks where the splice sites are, formulated as per-base prediction of whether each position is a donor, an acceptor or neither. It is largely solved by SpliceAI-class models, and crucially it is tissue-independent, because whether a position can function as a splice site is a property of the sequence and does not change between cell types. Quantification asks how much each site is used in a given tissue, formulated as regression on percent spliced in, and it is not solved, because it depends on factors outside the sequence. Two things make it harder in specific ways. First, competition: a site's usage depends on the relative strength of the alternatives available, so a strong nearby site suppresses a weak one and percent spliced in is a function of the competitive landscape rather than of any single site's intrinsic score, which means an event cannot always be modelled in isolation and a window that truncates a competing site mis-specifies the problem. Second, trans factors: usage depends on the concentrations of RNA-binding proteins that bind the enhancer and silencer motifs, and those concentrations differ between tissues while being entirely absent from the input sequence, which is the same cell-identity problem that afflicts expression models, one level down. The paper's response to the second is multi-task learning with per-tissue output heads, which handles tissue by indexing rather than by conditioning, and therefore carries the familiar cost that an unseen tissue cannot be predicted. The clinically important point is that quantification is the question that matters, since whether a variant is pathogenic depends on how much of the transcript pool shifts, not merely on whether a site exists.

**Grading keywords:** classification is per-base donor/acceptor/neither and is tissue-independent as a sequence property (0.75); quantification is per-tissue PSI regression and is unsolved (0.5); competition makes PSI depend on relative strengths, so events resist isolation and windows matter (0.75); trans factors are absent from sequence, the cell-identity problem one level down (0.75); per-tissue heads index rather than condition, and quantification is the clinically relevant question (0.5).

</details>

**Q4.** What does multi-task learning across tissues buy and cost?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It buys data efficiency and regularisation by exploiting a real structural fact, that splicing grammar is shared across tissues while only its modulation differs. What a strong donor looks like, how a polypyrimidine tract contributes, how branch-point distance affects usage: these are properties of the spliceosome and are the same in every cell, so a shared trunk can learn them once from the pooled data of all tissues, while per-tissue heads need only learn the deviations attributable to differing RNA-binding protein concentrations. This is far more data-efficient than training a separate model per tissue, and it regularises, since tissues with few measured events borrow strength from those with many, which matters because event coverage is very uneven across tissues. The costs are three. A shared trunk can average away genuinely tissue-specific mechanisms if the per-tissue heads lack the capacity to express them, so a mechanism present in one tissue alone may be suppressed in favour of the consensus. Negative transfer is possible where tissues differ systematically, so adding a dissimilar tissue can degrade performance on others. And the shared representation makes error attribution harder, since a per-tissue failure may originate in the trunk or in the head. The diagnostics that address these are per-tissue reporting rather than a pooled number, and comparison against single-tissue models trained on the data-rich tissues, where sharing should help least and may actively hurt; if the multi-task model loses there while winning on data-poor tissues, the benefit is correctly characterised as statistical borrowing rather than as better modelling.

**Grading keywords:** shared grammar is a real structural fact, spliceosome properties identical across tissues (0.75); shared trunk plus per-tissue heads is data-efficient and regularises uneven coverage (0.75); averaging away tissue-specific mechanisms when heads are too small (0.5); negative transfer from dissimilar tissues; harder error attribution (0.5); per-tissue reporting and single-tissue comparison on data-rich tissues as the diagnostics (0.75).

</details>

**Q5.** Why are per-tissue output heads a limitation, and what is the upgrade?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because they index tissues rather than representing them, so the model can only predict tissues present at training time: a new tissue has no head, and nothing in the input selects one for it. This is exactly the limitation that recurs throughout the course, in Akita's per-cell-type contact-map heads, in Decima's indexing of roughly eight thousand eight hundred and fifty cellular contexts in its output layer, and in models whose vocabulary is a fixed list of candidate regulatory elements. The upgrade is to supply the tissue as an input rather than selecting an output, and for splicing the natural input is biologically motivated and readily available: the concentrations of RNA-binding proteins and core spliceosomal components, measured as expression in the tissue of interest. Since those proteins are the actual mechanism by which tissue specificity arises, conditioning on their levels is not an arbitrary embedding but the causal variable, and a new tissue then becomes a new input vector rather than a new parameter, making zero-shot prediction in unprofiled tissues possible in principle. This is precisely the strategy that C.Origami adopted for folding, supplying measured CTCF and accessibility tracks, and that AlphaGenome 2 adopted for expression, supplying the cellular condition jointly at every layer. The costs are the familiar ones: it requires an expression measurement per tissue, so prediction is no longer sequence-only; and it introduces a circularity question, since RNA-binding protein expression is measured in the same RNA sequencing data from which percent spliced in is computed, which means the input and the target come from one experiment and any shared technical structure can inflate apparent performance. The control is to supply the protein levels from an independent sample of the same tissue.

**Grading keywords:** heads index rather than represent, so unseen tissues have no head and nothing selects one (0.75); names the recurring parallels, Akita, Decima, fixed vocabularies (0.5); the upgrade is conditioning on RBP and spliceosome expression, which is the causal variable not an arbitrary embedding (0.75); a new tissue becomes an input vector, enabling zero-shot, paralleling C.Origami and AlphaGenome 2 (0.5); costs, an assay per tissue and shared-experiment circularity, with the independent-sample control (0.75).

</details>

**Q6.** Which pathogenic variants does splicing prediction catch that coding analysis misses?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Three classes, all invisible to reasoning at the protein level. Deep intronic variants create a cryptic splice site far from any annotated exon, causing a pseudo-exon to be included in the mature transcript, which typically introduces a frameshift or a premature stop; a coding-focused analysis never examines these positions at all, so such variants are systematically missed in diagnostic pipelines. Synonymous variants can disrupt an exonic splicing enhancer, a short motif bound by an RNA-binding protein that promotes inclusion of the exon containing it, so a change that leaves the amino acid sequence untouched can cause exon skipping and a severe protein consequence; protein-level reasoning classifies these as benign by construction, since the encoded residue is unchanged. Branch-point variants affect the adenosine and surrounding sequence used for lariat formation, typically several tens of bases upstream of the acceptor, which falls outside the canonical splice-site windows that conventional annotation rules examine. Quantitative prediction matters specifically here rather than classification alone, because pathogenicity depends on how much of the transcript pool shifts: a variant that marginally reduces inclusion of a non-essential isoform may be tolerated, whereas one that shifts ninety per cent of transcripts to a frameshifted form is not, and a classifier reporting only that a site has been created cannot distinguish those cases. That is the strongest argument for targeting percent spliced in rather than site presence, and it is why the clinical value of such models rests on their calibration rather than on their ranking alone.

**Grading keywords:** deep intronic cryptic sites causing pseudo-exon inclusion, never examined by coding analysis (0.75); synonymous variants disrupting exonic splicing enhancers, classified benign by construction (0.75); branch-point variants outside canonical windows (0.5); quantification matters because pathogenicity depends on the magnitude of the shift, with the tolerated-versus-severe contrast (0.75); calibration rather than ranking is what clinical value rests on (0.25).

</details>

**Q7.** Explain the ascertainment problem in pathogenic-variant benchmarks.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Benchmarks of known pathogenic splicing variants consist of variants that were recognised as splice-affecting, and the mechanism by which they were recognised is the bias. Historically they were flagged by proximity to a canonical splice site, by matching a known consensus, or by an earlier computational tool, so the set is enriched for variants that simple rules already catch and depleted of exactly the cases of interest, namely deep intronic, branch-point and splicing-enhancer-disrupting variants that no rule flagged and that therefore were never tested in the clinic. Training or validating on such a set inherits the bias twice over: performance looks high because the easy cases dominate, and the estimate for the hard classes rests on very few examples, so a reported accuracy on deep intronic variants may be computed over a handful of instances and carries almost no information. There is a second, subtler issue: pathogenic variants in such databases are enriched in well-studied genes associated with recognised syndromes, so gene-level features correlate with the label and a model can score well by recognising the gene rather than the splicing consequence, which is a confounding structure of the same kind as site identity in pathology cohorts. The remedy is experimental and unbiased measurement: saturation mutagenesis of splicing reporters, or massively parallel assays that measure the splicing consequence of every variant in a window regardless of whether anyone ever suspected it, which provides quantitative measurements across the whole space including the classes clinical ascertainment omits. This is the identical argument made for enhancer-variant models evaluated against MPRA data elsewhere in the course, and the conclusion is the same: clinical variant sets are useful for relevance and unsuitable for estimating accuracy.

**Grading keywords:** the set was assembled by the very rules being tested, proximity, consensus or earlier tools (0.75); enriched for easy cases and depleted of deep intronic, branch-point and ESE variants (0.75); hard-class estimates rest on few examples (0.5); gene-level confounding from well-studied syndrome genes (0.5); saturation mutagenesis and MPRA as unbiased quantitative remedies, paralleling enhancer-variant evaluation (0.75).

</details>

**Q8.** How does this relate to AlphaGenome's multi-modal output?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** AlphaGenome predicts many functional modalities jointly from one sequence trunk, splicing among them, which makes multiCAsp's output a subset of AlphaGenome's. The relationship raises the question of whether a specialist is worth building when a generalist already covers the task, and there are arguments both ways that should be given. For the generalist: a shared trunk learns sequence features useful across modalities, so splicing benefits from gradients supplied by accessibility, expression and contact prediction, and a single model gives a coherent account of a variant's effects across modalities, which is what variant interpretation actually needs since a variant may affect expression and splicing together. For the specialist: splicing has particular requirements that a general model may serve poorly, including fine base-pair resolution at the splice site, attention to competing sites within the same event, and calibration of a bounded ratio rather than of a coverage track, and a specialist can allocate all its capacity and its loss function to these. The empirical question is which wins, and the comparison must be like-for-like on the same events, splits and metrics, with per-event-type breakdown, since a generalist may match on cassette exons while losing on intron retention or mutually exclusive exons. A second difference concerns how condition enters: AlphaGenome 2 supplies the cellular condition as a joint input, enabling unseen conditions, whereas per-tissue output heads cannot, so on the course's central axis the generalist line has already taken the step this paper has not. The honest conclusion is that the specialist's contribution lies in quantification quality and per-tissue calibration, and it should be evaluated on precisely those axes.

**Grading keywords:** AlphaGenome's output subsumes multiCAsp's, raising the specialist-versus-generalist question (0.5); for the generalist, shared features, cross-modal gradients and coherent multi-modal variant interpretation (0.75); for the specialist, base-pair resolution, competing sites and calibration of a bounded ratio (0.75); like-for-like comparison with per-event-type breakdown (0.5); AlphaGenome 2 conditions on context while heads index, so the generalist line leads on that axis (0.75).

</details>

**Q9.** Design the evaluation that would make this clinically trustworthy.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The evaluation must be unbiased in its variant sampling, calibrated in its predictions, and stratified in its reporting. For sampling, the primary benchmark should be experimental rather than clinical: saturation mutagenesis of splicing reporters covering whole windows including deep intronic and branch-point positions, and massively parallel splicing assays, so that every variant is measured regardless of whether anyone suspected it, which removes the ascertainment bias that makes clinical sets unsuitable for estimating accuracy. Clinical variant sets should still be reported, for relevance, but presented as such rather than as accuracy estimates, and with gene-level confounding addressed by holding out whole genes so that the model cannot score by recognising well-studied syndrome genes. For calibration, predictions of percent spliced in should be compared against measurements with their sampling error quantified, so the model is scored against measurement uncertainty rather than against point estimates, and low-coverage events should be down-weighted or reported separately since their variance dominates. Predicted effect sizes should be calibrated too, with reliability curves showing that a predicted shift of a given magnitude corresponds to that magnitude in measurement, because clinical use depends on magnitude rather than ranking. For stratification, report by event type, by tissue, by intron length, and by distance from the canonical site, since performance is expected to vary across all four and a pooled figure conceals the deep intronic performance that matters most. Finally, evaluate on a tissue not seen in training to expose the output-head limitation honestly, and test whether conditioning on independently measured RNA-binding protein expression recovers performance there, which would both demonstrate the upgrade and avoid the shared-experiment circularity.

**Grading keywords:** saturation mutagenesis and MPRA as the primary unbiased benchmark covering deep intronic and branch-point positions (0.75); clinical sets reported as relevance not accuracy, with gene-level held-out splits (0.75); calibration against measurement sampling error, with low-coverage events separated (0.75); reliability curves for effect size since clinical use needs magnitude (0.5); stratification by event type, tissue, intron length and distance; unseen-tissue test with independent RBP conditioning (0.75).

</details>

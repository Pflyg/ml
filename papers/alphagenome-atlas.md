# AlphaGenome Atlas: In Silico Mutagenesis of the Entire Human Genome

**Paper:** "AlphaGenome Atlas: in silico mutagenesis of the entire human genome improves prioritization of variant effects", medRxiv 2026.09.16.26363192. Check the preprint for the exact AVI definition and benchmark list before quoting figures.
**Lecture link:** L4–L6 and variant interpretation. Builds directly on [AlphaGenome](papers/alphagenome.md) and [AlphaGenome 2](papers/alphagenome2.md); compare [Sei](papers/sei.md), [Enformer](papers/enformer.md), [Borzoi](papers/borzoi.md), [FiberTron](papers/fibertron.md), [Watershed-DL](papers/watershed-dl.md), [ABC/CRISPRi](papers/abc-crispri.md), [MPRabc](papers/mprabc.md).
**Keywords:** in silico mutagenesis, ISM, AlphaGenome Variant Impact score, AVI, genome-wide precomputation, variant prioritisation, attribution, cis-regulatory motif map, rare disease diagnosis, epileptic encephalopathy, population-level power, indels, resource paper

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Method** | **In silico mutagenesis** applied to the **entire human genome** with [AlphaGenome](papers/alphagenome.md): mutate a position, re-predict, measure the change |
> | **Primary output** | The **AlphaGenome Variant Impact (AVI) score** for every variant, genome-wide, plus **many observed indels** |
> | **Secondary output** | **Attributions for every AVI score**, decomposing a variant's impact into coding and non-coding components, and a **genome-wide map of *cis*-regulatory motifs** |
> | **Nature of the contribution** | A **precomputed resource**, not a new model — the model is AlphaGenome; the contribution is running it exhaustively and packaging the result |
> | **Demonstrated uses** | Improved prioritisation of deleterious non-coding variants across benchmarks; helping solve an **epileptic encephalopathy** rare-disease case; **increased statistical power** to detect rare non-coding variants in population analyses |

> **TL;DR.** A sequence-to-function model can score any variant you ask about, but asking is the bottleneck: each query is a pair of forward passes over a megabase of sequence, so nobody runs it at the scale of "every possible variant". This paper does exactly that **once**, for everyone, and ships the result. That changes what the model is *for*: a scoring function you must invoke becomes a **lookup table you can join against**, which turns genome-wide analyses that were computationally out of reach — enrichment, burden testing, motif mapping — into table operations.

> **🧭 HOW TO USE THIS.** The page for **what precomputation changes** and for **ISM as a method**. Be ready to (i) define in silico mutagenesis and give its cost, (ii) explain why a precomputed score enables analyses a query API does not, (iii) say what an attribution does and does not establish, and (iv) state the circularity risk in using model scores for population genetics.

---

## 0. The method in plain terms

🧮 **In silico mutagenesis, precisely.** Take a reference sequence, run the model, record the predicted outputs. Change one base. Run the model again. The **difference between the two predictions** is the variant's predicted effect. Nothing more conceptually — the entire technique is "two forward passes and a subtraction", the same procedure DeepSEA introduced (see [Sei](papers/sei.md)).

🧮 **Why doing it genome-wide is a real undertaking rather than a trivial extension.** The cost is the product of three large numbers:

| Factor | Magnitude |
|---|---|
| Positions in the genome | ~3.1 × 10⁹ |
| Alternative alleles per position | 3 substitutions, plus indels |
| Cost per query | Two forward passes over **~1 Mb** of context, producing **multi-modal, base-resolution** output |

**This is why nobody had done it**, and why the contribution is legitimate even though the model is unchanged. Doing it once centrally and distributing the result is a genuine service, in the same way that reference genomes, variant databases and precomputed conservation scores are.

⚖️ **The conceptual shift this produces, which is the key point.** A model behind an API is a **scoring function**: you must know which variant to ask about, so it supports *interpretation* of candidates someone else nominated. A precomputed genome-wide table is a **dataset**: it supports *discovery*, because you can now ask questions over all variants at once — which regions are most sensitive, how impact is distributed, whether a set of variants is enriched for high impact — none of which are feasible when each query costs two megabase forward passes. **The model has not changed; its epistemic role has.**

---

## 1. The AVI score and its attributions

🧮 **The AVI score** collapses AlphaGenome's many predicted modalities into a single number per variant, so variants are comparable and rankable genome-wide. **That collapse is both the point and the main loss**: a single number is what makes a genome-wide table usable, and it discards the information that a variant acts through splicing rather than accessibility, in one tissue rather than another.

🧮 **Attributions are the compensation.** The resource reports attributions for every AVI score, **decomposing impact into coding and non-coding components** and mapping variants to underlying regulatory motifs. So the single number can be unpacked: a high AVI is accompanied by an account of what drove it.

⚖️ **What an attribution establishes, and this requires care.** An attribution says **which input features the model used** to produce its output. It does **not** say which features are biologically causal. The two coincide only if the model is right, and a model can be right about a variant's effect while attributing it to the wrong motif — particularly where motifs overlap, which is common. **So an attribution is a hypothesis about mechanism, generated by the model, and it is testable rather than established.** This is the same *attribution-is-not-function* caution that applies to BPNet-style contribution scores and to attention maps, and it is the discipline that separates careful use of this resource from over-reading it.

🧮 **The genome-wide motif map is the more interesting secondary product**, because it is derived from *the model's own sensitivity* rather than from matching consensus strings. A conventional motif map asks "where does this sequence pattern occur"; an ISM-derived map asks "where does changing the sequence change the prediction", which **captures context-dependence** — the same motif matters in one place and not another — that string matching cannot.

---

## 2. The three demonstrated uses, and what each shows

| Use | What it demonstrates | What to check |
|---|---|---|
| **Benchmark prioritisation** of deleterious non-coding variants | The scores carry signal relative to existing methods | **Ascertainment**: benchmark variants were found by earlier methods, so the set is biased toward what those methods catch (see [Sei](papers/sei.md) Q12) |
| **Solving an epileptic encephalopathy case** | Clinical utility in a real diagnostic setting | A single case is an **anecdote**, however compelling; it shows possibility, not rate. The question is how often it works and how often it misleads |
| **Increased power for rare non-coding variants** in population analysis | The scores are useful as **weights** in burden testing | **Circularity and calibration** — see below |

🧮 **Why the population-genetics use is the most consequential and the most delicate.** Rare-variant burden tests aggregate variants within a region because individually they are too rare to test. Weighting variants by predicted impact increases power **if the weights are informative**, because signal concentrates on the variants likely to matter. Two cautions:

- **Calibration matters more than ranking here.** For prioritising a shortlist, only the order matters. For weighting a statistical test, the **relative magnitudes** enter the test statistic, so a score that ranks well but is poorly calibrated can distort inference.
- **The weights must be independent of the outcome being tested.** AVI is computed from sequence alone, with no knowledge of the phenotype, so this holds — **which is exactly why it is legitimate**, and worth stating explicitly, because weights derived from any phenotype-associated data would invalidate the test.

⚖️ **The subtler circularity to watch.** AlphaGenome was trained on functional genomics data from reference individuals. If a variant's predicted impact is high partly because the model has learned which regions are constrained — and constraint is estimated from population data — then using AVI to weight a population analysis **reintroduces population information** into a test that is supposed to be independent of it. Whether this matters depends on what AlphaGenome's training data contains, and **it is the right question to ask of any sequence model used as a prior in population genetics.**

---

## 3. Limitations

- **The model's limitations are inherited wholesale.** The atlas is as good as AlphaGenome, no better: every failure mode of the underlying model — context limits, training-data biases, cell types not represented — is present in every number in the table.
- **A single score per variant** discards modality and tissue specificity, mitigated but not resolved by attributions.
- **Attributions are hypotheses**, not mechanisms, and are unreliable where motifs overlap.
- **Benchmarks are ascertainment-biased**, so reported prioritisation performance overstates performance on the variants nobody has flagged — which are the ones the resource exists to find.
- **One clinical case is an anecdote.** Rate and false-discovery behaviour are unknown.
- **Calibration for statistical weighting** is a distinct requirement from ranking performance and needs its own evidence.
- **Staleness**: a precomputed table is fixed at a model version, so improvements to the model require regenerating the entire resource, and users may be working from an outdated table without knowing.

---

## Understanding questions

**Q1.** Define in silico mutagenesis and explain why genome-wide ISM is a real undertaking.

<details>
<summary>Show answer & key points</summary>

**Answer.** In silico mutagenesis takes a reference sequence, runs the model and records the predicted outputs; changes one base; runs the model again; and takes the difference between the two predictions as the variant's predicted effect. Conceptually it is two forward passes and a subtraction, exactly the procedure introduced when sequence models were first used for variant scoring. Doing it for the entire genome is nonetheless a substantial undertaking because the cost is the product of three large quantities: roughly three point one billion positions, three alternative substitutions at each plus insertions and deletions, and a per-query cost of two forward passes over about a megabase of context producing multi-modal output at base resolution. That product is why nobody had done it, and why the contribution is legitimate even though the underlying model is unchanged: performing the computation once centrally and distributing the result is a service of the same kind as a reference genome, a variant database or a precomputed conservation track. The conceptual consequence is more interesting than the engineering. A model behind a query interface is a scoring function, so a user must already know which variant to ask about, which means it supports interpretation of candidates somebody else nominated. A precomputed genome-wide table is a dataset, so questions can be asked across all variants simultaneously, such as which regions are most sensitive, how predicted impact is distributed, or whether a variant set is enriched for high impact, none of which is feasible when each query costs two megabase-scale forward passes. The model has not changed, but its epistemic role has, moving from interpretation to discovery.

**Key points:** defines ISM as reference prediction, single-base change, re-prediction and difference, the same two-passes-and-a-subtraction procedure as earlier models; the cost product of ~3.1 billion positions, three substitutions plus indels, and two megabase-context passes with multi-modal base-resolution output; precomputation is a service comparable to reference genomes and conservation tracks; the shift from scoring function supporting interpretation to dataset supporting discovery, with examples of newly feasible questions.

</details>

**Q2.** What does the AVI score gain and lose by being a single number?

<details>
<summary>Show answer & key points</summary>

**Answer.** It gains comparability and therefore usability at genome scale. A single number per variant means variants can be ranked against one another anywhere in the genome, joined against other tables, used as weights in statistical tests and thresholded for shortlists, none of which is straightforward when each variant carries a high-dimensional vector of predicted changes across modalities and tissues. The loss is precisely the information that vector contained: that a variant acts through splicing rather than through accessibility, that its effect is confined to one tissue, or that it changes expression in opposite directions in two contexts. Those distinctions are often the biologically and clinically decisive ones, since a variant with a large effect in an irrelevant tissue matters less than a smaller effect in the disease-relevant one. The resource compensates by reporting attributions for every score, decomposing impact into coding and non-coding components and mapping variants to underlying regulatory motifs, so a high score can be unpacked into an account of what produced it. That compensation is partial rather than complete, because an attribution explains which inputs the model used rather than restoring the full modality-and-tissue profile. The general pattern is the familiar trade between a summary that is usable and a representation that is complete, the same trade that sequence classes make when collapsing thousands of chromatin tracks into forty interpretable directions, and the correct practice is the same: use the summary for ranking and triage, and consult the underlying decomposition before making any mechanistic or tissue-specific claim.

**Key points:** gains comparability, rankability, joinability, usability as weights and thresholds at genome scale; loses modality and tissue specificity, including direction and context-dependence, which are often the decisive distinctions; attributions partially compensate by decomposing coding versus non-coding and mapping to motifs, but do not restore the full profile; the general usable-versus-complete trade, paralleling sequence classes collapsing chromatin tracks; practice is summary for triage, decomposition before mechanistic claims.

</details>

**Q3.** What does an attribution establish, and what does it not?

<details>
<summary>Show answer & key points</summary>

**Answer.** It establishes which input features the model used in producing its output, and nothing more. It does not establish which features are biologically causal, because those coincide only to the extent the model is correct, and a model can predict a variant's effect accurately while attributing it to the wrong feature. The situation where this is most likely is also the most common one in regulatory sequence, namely overlapping motifs: when two recognition sites overlap, a change affecting both will have its effect attributed to whichever the model weights more heavily, and that weighting reflects the model's training rather than the underlying biology. An attribution should therefore be read as a hypothesis about mechanism, generated by a model and testable experimentally, rather than as a finding. This is the same caution that applies to contribution scores from base-resolution binding models and to attention maps in any architecture, and it has a name worth using, that attribution is not function. The practical discipline follows directly: an attribution is a reason to design an experiment, such as mutating the implicated motif specifically and measuring the consequence in a reporter assay, or comparing against a factor-specific binding measurement, rather than a reason to assert a mechanism in a paper. The genome-wide motif map derived from these attributions is nonetheless more interesting than a conventional one, because a conventional map asks where a sequence pattern occurs while an attribution-derived map asks where changing the sequence changes the prediction, which captures context-dependence that string matching cannot, namely that the same motif matters in one genomic context and not in another.

**Key points:** attributions identify the features the model used, not the causally responsible features; they coincide only if the model is right, and overlapping motifs are the common failure case where weighting reflects training not biology; read as a testable hypothesis, not a finding; names attribution-is-not-function and the parallels to contribution scores and attention; the discipline of designing a targeted experiment; the motif map is superior to string matching because it captures context-dependence.

</details>

**Q4.** Why is the population-genetics application both the most consequential and the most delicate?

<details>
<summary>Show answer & key points</summary>

**Answer.** Most consequential because rare non-coding variants are individually too rare to test, so burden tests aggregate them within a region, and weighting variants by predicted impact concentrates the signal on those most likely to matter, which increases power. Since the limiting factor for discovery in rare non-coding variation is statistical power, a well-founded weighting is a genuine advance rather than a convenience. Most delicate for two reasons. First, calibration becomes necessary where it was not before: for shortlisting candidates only the ranking matters, so a monotone distortion of the scores is harmless, but weights enter a test statistic through their relative magnitudes, so a score that ranks correctly while being poorly calibrated can distort inference and produce incorrect significance. Calibration therefore requires separate evidence from ranking performance. Second, the weights must be independent of the phenotype being tested, and here the resource is on firm ground because the impact score is computed from DNA sequence alone with no access to phenotype, which is exactly why its use is legitimate and is worth stating explicitly, since weights derived from any phenotype-associated data would invalidate the test. The subtler risk is indirect: the underlying model was trained on functional genomics data, and if its predictions encode which regions are evolutionarily constrained, and constraint is itself estimated from population data, then using these scores as weights can reintroduce population information into an analysis meant to be independent of it. Whether that matters depends on what the training data contains, and it is the right question to ask of any sequence model used as a prior in population genetics.

**Key points:** rare variants are individually untestable so burden tests aggregate, and informative weights concentrate signal and raise power, which is the limiting factor for discovery; calibration is newly required since weights enter through magnitudes, unlike ranking where monotone distortion is harmless; phenotype-independence holds because scores come from sequence alone, which is what makes the use legitimate; the indirect circularity if the model encodes constraint estimated from population data; the general question for any sequence prior in population genetics.

</details>

**Q5.** A single solved rare-disease case. What does that establish?

<details>
<summary>Show answer & key points</summary>

**Answer.** That the resource can contribute to a diagnosis, which establishes possibility rather than rate. A solved case is a compelling demonstration and is the kind of result that motivates adoption, but it says nothing about how often the approach works when applied prospectively, and nothing at all about how often it misleads, which is the more important quantity clinically. There is also a selection effect that must be acknowledged: cases presented in a methods paper are cases where the method worked, and the denominator, meaning how many cases were examined without success, is typically not reported, so a reader cannot form any estimate of yield from the example. Two further issues matter for interpreting a single case. Confirmation is required beyond the model's score, since the appropriate standard for a diagnostic claim is functional evidence such as a splicing or reporter assay demonstrating the predicted consequence, together with segregation within the family, and a prediction alone is a hypothesis prioritising which experiment to run. And the counterfactual is unknown, since the case might have been solved by other means, so the specific contribution of this resource is hard to isolate from a single example. What would establish clinical value is a prospective study on a cohort of unsolved cases, reporting diagnostic yield with a defined protocol, the false-positive burden created by scoring every variant, and the increment over existing prioritisation tools, since the practical question for a diagnostic laboratory is not whether the method can solve a case but how many additional cases it solves per unit of extra review effort.

**Key points:** establishes possibility, not rate, and says nothing about misleading frequency; the selection effect that successful cases are the ones reported and the denominator is absent; diagnostic claims need functional confirmation and segregation, with a prediction being a hypothesis about which experiment to run; the unknown counterfactual of whether other means would have solved it; what would establish value, a prospective cohort with yield, false-positive burden and increment over existing tools per unit of review effort.

</details>

**Q6.** Why does a precomputed resource have a staleness problem?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because a table is fixed at the model version that generated it, while the model continues to improve. The value of precomputation comes precisely from the computation being done once, but that means the entire resource must be regenerated when the model changes, and regeneration costs as much as the original generation, which is substantial for a genome-wide multi-modal computation. In the interval, users are working from scores produced by a superseded model, often without knowing, since a downloaded table carries no indication of how it compares with current capability and analyses built on it do not announce their vintage. This creates several practical problems. Results from different research groups may not be comparable if they used different versions, which is a reproducibility issue that version-tagged releases can address but only if users record the version they used. A successor model with a different architecture may produce scores on a different scale, so thresholds and weighting schemes calibrated on one version do not transfer. And the incentive structure discourages regeneration, since producing the resource is expensive and unglamorous relative to publishing a new model, so resources tend to persist longer than their underlying models remain state of the art. The mitigations are standard but worth stating: version the resource explicitly and require citation of the version, publish the generating code so others can regenerate for a new model, report how scores from successive versions correlate so users can judge whether an update would change their conclusions, and where possible provide a lightweight query path for the current model alongside the bulk table for the frozen one.

**Key points:** the table is fixed at a model version while the model improves, and regeneration costs as much as generation; users unknowingly work from superseded scores with no indication of vintage; cross-group comparability breaks without version recording; successor scales differ so thresholds and weights do not transfer; incentives discourage regeneration since resource maintenance is unglamorous; mitigations of explicit versioning and citation, published generating code, cross-version correlation reporting, and a live query path alongside the bulk table.

</details>

**Q7.** How does this change what AlphaGenome is for?

<details>
<summary>Show answer & key points</summary>

**Answer.** It moves it from an instrument of interpretation to an instrument of discovery. As a model behind a query interface, AlphaGenome answers questions about variants a user already has: a clinician with a candidate from a patient's genome, or a researcher with a variant from an association study. That is interpretation, and it requires someone else to have nominated the variant, so the model's reach is bounded by the existing pipeline of candidates and inherits that pipeline's biases, including the systematic bias that candidates were nominated by earlier methods and therefore resemble what earlier methods detect. As a precomputed genome-wide table, it supports questions posed over all variants simultaneously. One can ask which regions of the genome are most sensitive to mutation according to the model, how predicted impact is distributed and whether that distribution matches evolutionary constraint, whether a set of variants from an experiment is enriched for high predicted impact relative to matched controls, and which motifs the model treats as functionally important and where. None of those is feasible when each answer requires two megabase-scale forward passes per variant. The deeper point is that this is a general pattern rather than a fact about one model: exhaustive precomputation converts a function into data, and data supports classes of analysis that functions do not, particularly those requiring the full distribution rather than individual values. The same move would be valuable for other sequence models, and its absence is why many such models remain tools for interpreting candidates rather than instruments for generating them.

**Key points:** from interpretation of nominated candidates to discovery over all variants; query-mode reach is bounded by an existing candidate pipeline and inherits its ascertainment bias; precomputation enables sensitivity maps, impact distributions compared with constraint, enrichment against matched controls, and genome-wide motif importance; these are infeasible at two megabase passes per variant; the general pattern that exhaustive precomputation converts a function into data, supporting distribution-level analysis; applicable to other sequence models.

</details>

**Q8.** What does the resource inherit from the underlying model?

<details>
<summary>Show answer & key points</summary>

**Answer.** Everything, including every failure mode, because the atlas contains no new modelling and is an exhaustive application of a fixed model. Four inherited limitations matter most. Context is bounded at roughly a megabase, so a variant whose target gene lies beyond that window cannot have its effect on that gene represented at all, and the score will reflect only nearer consequences, which is a systematic blind spot rather than noise. Training-data representation determines where the model is reliable, so cell types, tissues and conditions poorly covered in training are poorly predicted, and because the score is a single summary a user cannot tell from the number whether their tissue of interest was well represented. The model predicts molecular readouts rather than phenotypes, so a high impact score means a predicted change in a molecular quantity, not that the variant causes disease, and the step from molecular effect to clinical consequence is not modelled. And the model's notion of effect is defined by its training objectives, so mechanisms it was never trained to predict, for example effects acting through three-dimensional genome reorganisation if folding is not among its outputs, are invisible regardless of magnitude. The practical consequence is that the atlas should be read as the model's opinion rendered exhaustively, which is precisely its value since opinions at genome scale enable new analyses, but it is not an oracle, and every systematic bias in the model becomes a systematic bias distributed uniformly across the genome-wide table, where it is harder to notice than it would be in a handful of individual queries.

**Key points:** inherits everything since it is exhaustive application of a fixed model with no new modelling; the ~1 Mb context bound creates a systematic blind spot for distant targets; training representation determines reliability and the single score hides whether the user's tissue was covered; molecular readouts are not phenotypes, so the step to disease is unmodelled; mechanisms outside the training objectives are invisible regardless of magnitude; the atlas is the model's opinion rendered exhaustively, with biases distributed uniformly and therefore harder to notice.

</details>

**Q9.** Design the validation that would establish the atlas's prioritisation claim.

<details>
<summary>Show answer & key points</summary>

**Answer.** The central difficulty is ascertainment, so the validation must avoid benchmark sets assembled by the methods being compared against. The primary evidence should be experimental and unbiased: massively parallel reporter assays and saturation mutagenesis measure the consequence of every variant in a window regardless of whether anyone suspected it, so correlating predicted impact against measured activity across a whole window tests the score where it matters, including the deep intronic and distal positions that clinical ascertainment omits. Clinical variant sets should still be reported, for relevance, but presented as such rather than as unbiased accuracy estimates, and with whole genes held out so that the model cannot score well by recognising well-studied disease genes, which is a confounder of the same kind as site identity in pathology cohorts. Performance should be stratified by variant class, separating substitutions from indels, and by distance from the nearest gene and from the nearest annotated regulatory element, since the practical value of the resource lies in the classes existing methods miss and an aggregate figure is dominated by the easy ones. For the statistical-weighting use, calibration must be demonstrated separately from ranking, by checking that scores of a given magnitude correspond to effects of that magnitude in measured data, since weights enter test statistics through magnitudes. For the clinical use, a prospective cohort of unsolved cases is required, reporting diagnostic yield, the false-positive review burden, and the increment over existing tools. And for the population use, a check that weighting does not reintroduce constraint information estimated from population data, by comparing against weights derived from a model trained without such signals.

**Key points:** avoid ascertained benchmarks; primary evidence from MPRA and saturation mutagenesis covering all variants in a window including deep intronic positions; clinical sets reported as relevance with whole genes held out to block well-studied-gene confounding; stratify by variant class and by distance from genes and regulatory elements, since value lies where existing methods fail; calibration demonstrated separately for the weighting use; prospective cohort with yield, false-positive burden and increment for the clinical claim; a constraint-circularity check for the population use.

</details>

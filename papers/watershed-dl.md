# Watershed-DL: Combining Sequence Predictions with Personal Multi-Omic Outliers

**Paper:** "Integrating sequence-to-omics predictions and personal multi-omics for rare variant prioritization", medRxiv 2026.10.24.26366361. Not yet peer reviewed.
**Lecture link:** Variant interpretation. Compare [AlphaGenome](papers/alphagenome.md) and [AlphaGenome Atlas](papers/alphagenome-atlas.md), [FiberTron](papers/fibertron.md), [Sei](papers/sei.md), [ABC/CRISPRi](papers/abc-crispri.md), [MPRabc](papers/mprabc.md).
**Keywords:** rare variant prioritisation, sequence-to-omics, S2O, molecular outlier, personal multi-omics, Watershed, rare disease diagnosis, GREGoR, 1000 Genomes, recessive disease genes, ancestry representation, ClinVar bias, evidence integration, molecular effect matching

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Input 1 — prediction** | **Sequence-to-omics (S2O) variant-effect predictions** from **DNA and protein** sequence — what a model says a variant *should* do |
> | **Input 2 — observation** | **Multi-omic outliers** in the individual: where that person's measured expression, splicing or protein levels are **extreme relative to a population** |
> | **Output** | Prioritised **large-effect rare variants**, with the two lines of evidence integrated rather than used separately |
> | **Applied to** | **1000 Genomes** individuals, for candidate variants in **recessive disease genes**, including **non-coding** regions and **ancestry groups under-represented in ClinVar**; then to **solved and unsolved rare disease patients** from **GREGoR** |
> | **Gap addressed** | Prediction and outlier evidence are **complementary** but existing approaches **do not integrate both** |

> **TL;DR.** There are two ways to argue that a rare variant matters. **Predict** its effect from sequence — available for every variant, but it is a model's opinion. **Observe** a molecular outlier in the person — real measurement, but outliers are common, mostly not causal, and say nothing about *which* nearby variant produced them. Each compensates exactly for the other's weakness: prediction has no observational support, observation has no attribution. Watershed-DL integrates them, so a variant is prioritised when **a model says it should do something and the person's own molecular data shows that something happening**.

> **🧭 HOW TO USE THIS.** The page for **evidence integration** and for **why prediction alone is not enough**. Be ready to (i) say why each line of evidence is insufficient alone, (ii) explain what an outlier is and why most are not causal, (iii) explain the ancestry argument, which is the paper's most socially consequential point, and (iv) state what the integration does and does not establish.

---

## 0. The two kinds of evidence

🧮 **Prediction: what a model says a variant does.** A sequence-to-omics model takes DNA (or protein) sequence and predicts molecular consequences — expression change, splicing disruption, protein destabilisation.

| Strength | Weakness |
|---|---|
| Available for **every** variant, including ones never seen before | It is a **model's opinion**, with the model's biases and blind spots |
| Mechanistic — says *how* the variant acts | Says what *should* happen in a reference context, not what *did* happen in this person |
| Cheap, exhaustive | Poorly calibrated for rare, large-effect variants, which are under-represented in training |

🧮 **Observation: a molecular outlier in this individual.** Measure the person's transcriptome (or proteome) and find where they are extreme relative to a population — a gene expressed far below everyone else, an aberrant splice junction, a missing protein.

| Strength | Weakness |
|---|---|
| **Real measurement** in the actual person | Outliers are **common** — everyone has many, most are not caused by rare variants at all |
| Captures effects of mechanisms nobody modelled | **No attribution**: an outlier says *something* is wrong near this gene, not *which* variant did it |
| Agnostic to variant class | Requires the **relevant tissue**, which for most diseases is inaccessible |

⚖️ **The integration argument in one line, and this is the core of it.** **Prediction has mechanism without observation; observation has evidence without attribution.** A variant predicted to abolish splicing, in a gene where this individual shows an aberrant splicing outlier, is supported in a way neither line of evidence achieves alone — the prediction attributes the outlier to a specific variant, and the outlier confirms the prediction occurred in this person.

🧮 **Why this is more than a conjunction.** Naively one could intersect: take predicted-damaging variants, keep those in outlier genes. Integration does better because it can **weight**: a weak prediction supported by a strong outlier may be more credible than a strong prediction with no molecular signal, and the relative reliability of each source can be learned rather than assumed. **The statistical question is how to combine two non-independent, differently-calibrated sources**, which is harder than it sounds because a prediction and an outlier for the same gene are correlated through the underlying biology.

---

## 1. Why prediction alone fails for rare disease

🧮 **The calibration problem.** Variant-effect models are trained predominantly on common variation and on functional genomics from reference individuals. **Rare, large-effect variants are exactly the under-represented tail**, so the regime where the model is least well calibrated is the regime where diagnosis happens.

🧮 **The volume problem.** A genome carries millions of variants and tens of thousands of rare ones. Even an excellent predictor produces a long list, because at that scale a small false-positive rate yields many false positives. **Prioritisation is a precision problem at extreme class imbalance**, and adding an orthogonal filter is the most effective way to improve precision — which is what the outlier evidence provides.

🧮 **The reference-context problem.** A prediction says what a variant does in the model's reference context. The patient's context differs — genetic background, modifiers, tissue state — and for recessive disease the **second allele** matters, so the predicted effect of one variant in isolation may not reflect the person's actual state.

⚖️ **And why outliers alone fail.** Outliers are common and mostly technical or environmental; they have no attribution; and they require the right tissue, which is why blood and fibroblasts dominate practice even when the disease is neurological or cardiac. **The combination is not a convenience but a necessity: neither source is usable alone at the precision diagnosis requires.**

---

## 2. The ancestry argument

🧮 **The problem.** ClinVar and similar databases are **heavily skewed toward European-ancestry individuals**, so a variant common in an under-represented population may be absent from the database, or present and misclassified, and the clinical interpretation pipeline that depends on such databases works less well for those patients. **This is a well-documented equity failure in clinical genomics, not a hypothetical.**

🧮 **Why this approach helps specifically.** Both evidence sources are **database-independent in the relevant sense**:

| Source | Why it does not inherit ClinVar's skew |
|---|---|
| **S2O prediction** | Computed from sequence; a variant absent from every database still gets a prediction |
| **Molecular outlier** | Measured in the individual; being the first person studied with this variant does not prevent observing their own aberrant expression |

⚖️ **The honest qualification, which must accompany the claim.** "Database-independent" is not "bias-free". Outlier detection requires a **reference population** to define what is extreme, and if that reference is itself ancestry-skewed, then an individual from an under-represented group may appear as an outlier for reasons of **normal population variation** rather than pathology, producing false positives exactly where the method is supposed to help. **So the ancestry benefit is real but conditional on the outlier reference being appropriately diverse**, and that is the thing to check. Similarly, the S2O model's training data has its own representation profile.

**Applying the framework to 1000 Genomes individuals, including non-coding regions and under-represented ancestry groups, is the right demonstration**, because it tests the claim where the existing pipeline is weakest rather than where it is already adequate.

---

## 3. From 1000 Genomes to GREGoR

🧮 **The two-stage evaluation is well designed, and the logic is worth stating.**

1. **1000 Genomes with molecular effect matching** — generally healthy individuals, so candidate variants in recessive disease genes are mostly **carriers**, not patients. This tests whether the framework identifies variants with real molecular consequences **at scale**, with no circularity from knowing the answer.
2. **GREGoR solved and unsolved rare-disease cases** — solved cases provide **positive controls** where the causal variant is known, so one can check the method recovers it; unsolved cases are the actual target, where a new candidate is the result of interest.

⚖️ **The asymmetry between the two case types matters.** Recovering known causal variants in solved cases is necessary but easy to over-interpret, since those variants were solvable by existing methods **by definition**, so recovery demonstrates the method is not broken rather than that it adds anything. **The claim that matters is new candidates in unsolved cases**, and that claim is hard to validate — an unsolved case has no ground truth, so a prioritised candidate is a hypothesis requiring functional follow-up and family segregation before it becomes a diagnosis. **The right reporting is the number of unsolved cases given a candidate, together with how many were subsequently confirmed**, and the second number is the one that takes years to accumulate.

---

## Limitations

- **Outlier detection needs the relevant tissue**, which is usually unavailable; blood and fibroblasts are proxies that miss tissue-specific effects entirely.
- **The outlier reference population's diversity** bounds the ancestry benefit.
- **Non-independence of the two sources** complicates integration, since prediction and observation are correlated through shared biology.
- **Solved-case recovery is weak evidence**, since those cases were solvable by definition.
- **Unsolved-case candidates lack ground truth** and require functional validation and segregation.
- **S2O models carry their own biases**, which propagate into the integrated score.
- **Not peer reviewed** at the time of writing.

---

## Understanding questions

**Q1.** Why is neither prediction nor outlier evidence sufficient alone?

<details>
<summary>Show answer & key points</summary>

**Answer.** Prediction has mechanism without observation, and observation has evidence without attribution, which is the compact way to state it. A sequence-to-omics prediction is available for every variant including ones never previously seen, it is mechanistic in that it says how the variant should act, and it is cheap enough to apply exhaustively; but it is a model's opinion, it describes what should happen in a reference context rather than what did happen in this person, and it is least well calibrated precisely for rare large-effect variants because those are under-represented in training data dominated by common variation. A molecular outlier is a real measurement in the actual individual, it captures consequences of mechanisms nobody modelled, and it is agnostic to variant class; but outliers are common, since everyone has many and most are technical or environmental rather than caused by a rare variant, it carries no attribution because an aberrant expression level says something is wrong near a gene rather than identifying which variant caused it, and it requires the disease-relevant tissue, which for most conditions is inaccessible. The weaknesses are therefore complementary in a precise sense rather than merely different: prediction supplies the attribution that observation lacks, and observation supplies the in-person evidence that prediction lacks. A variant predicted to abolish splicing in a gene where this individual shows an aberrant splice junction is supported in a way neither achieves alone, because the prediction attributes the outlier to a specific variant and the outlier confirms the predicted consequence actually occurred in this person.

**Key points:** mechanism without observation versus evidence without attribution; prediction is universal, mechanistic and cheap but is a model's opinion in a reference context, worst calibrated for the rare large-effect tail; outliers are real measurements capturing unmodelled mechanisms but are common, mostly non-causal, unattributed, and tissue-dependent; the weaknesses are precisely complementary; the splicing example showing mutual support.

</details>

**Q2.** Why does prioritisation fail at scale without an orthogonal filter?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because it is a precision problem under extreme class imbalance. A genome carries millions of variants, of which tens of thousands are rare, and at most one or a few are causal for the condition being investigated, so even an excellent predictor with a small false-positive rate produces a long candidate list, since a small rate applied to a very large denominator yields many false positives that swamp the true one. Improving the predictor helps slowly, because the gains needed to shrink a list from hundreds to a handful are large, whereas adding an orthogonal source of evidence helps quickly, since the probability that an uninformative variant passes two independent filters is the product of two small probabilities rather than one. That is the structural reason the integration is worth doing rather than simply building a better predictor. Three further problems compound the volume issue. Calibration is worst exactly where diagnosis happens, since variant-effect models are trained predominantly on common variation and on functional genomics from reference individuals, so rare large-effect variants are the under-represented tail. Predictions describe a reference context while the patient's genetic background, modifiers and tissue state differ. And for recessive disease the state of the second allele determines whether a predicted effect is realised at all, so evaluating one variant in isolation can misrepresent the person's actual molecular state. All three point the same way: prediction needs to be anchored by something measured in the individual.

**Key points:** extreme class imbalance means a small false-positive rate yields many false positives against one true; improving the predictor gains slowly while an orthogonal filter multiplies small probabilities; calibration is worst for the rare large-effect tail that diagnosis concerns; predictions describe a reference context, not the patient's background and tissue state; recessive disease depends on the second allele, so isolated evaluation misrepresents the molecular state.

</details>

**Q3.** What is a molecular outlier and why are most not causal?

<details>
<summary>Show answer & key points</summary>

**Answer.** A molecular outlier is a measurement in an individual that is extreme relative to a reference population, such as a gene expressed far below everyone else's level, an aberrant splice junction that others do not show, or an absent or greatly reduced protein. Most are not caused by rare variants for several reasons. Statistically, defining outliers by a tail threshold guarantees that a fixed fraction of measurements qualify in every individual regardless of whether anything is wrong, so a typical healthy person carries many outliers by construction. Technically, sample handling, RNA quality, batch, sequencing depth and cell-composition differences in the sampled tissue all generate extreme values, and composition is a particularly common cause since a blood sample with an unusual cell-type mixture will show many genes as outliers without any cell behaving unusually. Biologically, environment, infection, medication, time of day and diet shift expression substantially. And the reference population matters, because an individual whose ancestry is under-represented in the reference may appear extreme through normal population variation rather than pathology. The consequence is that an outlier on its own has very low positive predictive value for a rare causal variant, which is why it must be combined with evidence that attributes it, and also why the outlier reference must be diverse and well matched for tissue and composition. The practical controls are to adjust for cell composition and known technical covariates before calling outliers, to use a reference matched on ancestry where possible, and to require that the outlier's direction and type match what the candidate variant is predicted to cause.

**Key points:** defines outliers as individual measurements extreme against a reference, with expression, splicing and protein examples; a tail threshold guarantees many per person by construction; technical causes including handling, quality, batch, depth and especially cell composition; biological causes including environment, infection, medication and timing; reference mismatch makes under-represented ancestry appear extreme; low positive predictive value alone, requiring attribution, diverse matched references, composition adjustment and direction matching.

</details>

**Q4.** Why does integration beat a simple intersection?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because an intersection treats both sources as equally reliable binary filters, whereas integration can weight them according to how informative each is in a given situation and can let one compensate for weakness in the other. Under intersection, a variant must pass a prediction threshold and lie in an outlier gene, so a weak prediction accompanied by a very strong molecular signal is discarded even though it may be more credible than a strong prediction with no molecular support at all, and the thresholds themselves become arbitrary decisions that drive the result. Integration can learn the relative reliability of each source, can use the magnitude of each rather than only whether it crossed a threshold, and can condition on context such as variant class, since prediction is more trustworthy for canonical splice variants than for deep intronic ones while outlier evidence is more trustworthy where the tissue is relevant. The statistical difficulty, which should be stated rather than glossed, is that the two sources are not independent: a prediction and an outlier for the same gene are correlated through the underlying biology, because if a variant truly disrupts the gene then both sources respond to the same cause, and treating them as independent evidence would overstate the combined confidence by multiplying probabilities that are not multiplicable. Correct combination therefore requires modelling that dependence, for instance by learning the joint distribution of prediction and outlier status under causal and non-causal scenarios, which is substantially harder than intersecting two lists and is the real technical content of such a method.

**Key points:** intersection treats both as equally reliable binary filters with arbitrary thresholds; integration weights by informativeness, uses magnitudes rather than thresholds, and conditions on context such as variant class and tissue relevance; a weak prediction with strong molecular support may beat the reverse, which intersection discards; the sources are non-independent through shared biology, so naive multiplication overstates confidence; correct combination requires modelling the joint distribution under causal and non-causal scenarios.

</details>

**Q5.** Explain the ancestry argument and its qualification.

<details>
<summary>Show answer & key points</summary>

**Answer.** Clinical variant databases are heavily skewed toward individuals of European ancestry, so a variant that is present in an under-represented population may be absent from the database entirely or present and misclassified, with the consequence that interpretation pipelines depending on such databases perform worse for those patients. This is a documented equity failure in clinical genomics rather than a hypothetical concern. The approach helps because both of its evidence sources are database-independent in the relevant sense: a sequence-to-omics prediction is computed from sequence, so a variant absent from every database still receives one, and a molecular outlier is measured in the individual, so being the first person ever studied carrying a variant does not prevent observing that person's own aberrant expression. Applying the framework to individuals from a diverse population cohort, including non-coding regions and ancestry groups under-represented in clinical databases, is the right demonstration because it tests the claim where the existing pipeline is weakest rather than where it already works. The qualification that must accompany the claim is that database-independent is not bias-free. Outlier detection requires a reference population to define what counts as extreme, and if that reference is itself ancestry-skewed then an individual from an under-represented group may appear as an outlier because of normal population variation rather than pathology, producing false positives precisely among the patients the method is meant to help. The ancestry benefit is therefore real but conditional on the outlier reference being appropriately diverse, which is the thing to check, and the prediction model's own training representation carries a separate and similar caveat.

**Key points:** databases skew European, so variants from under-represented populations are absent or misclassified, a documented equity failure; predictions are computed from sequence so undocumented variants still get scored; outliers are measured in the individual so novelty does not prevent observation; testing on a diverse cohort including non-coding regions targets the pipeline's weakest point; the qualification that the outlier reference must be diverse or normal variation produces false positives among exactly those patients; the prediction model has its own representation caveat.

</details>

**Q6.** Why is recovering variants in solved cases weak evidence?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because a solved case is by definition one that existing methods already solved, so the causal variant is the kind of variant current pipelines detect, and recovering it demonstrates that the new method is not broken rather than that it adds anything. Solved cases are enriched for coding and canonical splice-site variants in well-characterised genes with clear inheritance patterns, which are the easy cases, and a method could recover all of them while contributing nothing on the hard ones. The evidence is nonetheless necessary rather than worthless, because a method that failed to recover known causal variants would be disqualified immediately, so it functions as a sanity check and a calibration opportunity rather than as support for the method's distinctive claim. The claim that matters is new candidates in unsolved cases, and that claim is correspondingly hard to validate, since an unsolved case has no ground truth by construction, so a prioritised candidate is a hypothesis rather than a diagnosis and becomes one only through functional follow-up demonstrating the predicted molecular consequence and through segregation analysis in the family showing the variant tracks with disease. The appropriate reporting is therefore two numbers: how many previously unsolved cases received a candidate, which is available immediately, and how many of those candidates were subsequently confirmed, which accumulates over years and is the number that establishes clinical value. A third useful number is the false-positive burden, meaning how many candidates per case a clinical team must review, since a method generating ten plausible candidates per patient imposes work that may exceed its benefit.

**Key points:** solved cases were solvable by existing methods by definition, so recovery shows the method is not broken, not that it adds value; they are enriched for easy coding and canonical splice variants in well-characterised genes; the evidence is still necessary as a sanity check and disqualifier; the real claim is unsolved-case candidates, which lack ground truth and require functional follow-up and segregation; report candidates generated and candidates subsequently confirmed, the latter accumulating over years; plus false-positive review burden per case.

</details>

**Q7.** Tissue availability is the practical bottleneck. Why?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because outlier detection requires measuring molecular state in the tissue where the disease acts, and for most conditions that tissue cannot be sampled from a living patient. Neurological, cardiac and many developmental disorders affect tissues that are inaccessible, so practice falls back on blood and cultured fibroblasts, which are obtainable but are proxies. The consequence is a systematic rather than random loss: a gene expressed only in the affected tissue cannot show an outlier in blood because it is not expressed there at all, so the entire class of tissue-specific regulatory variants, which is exactly the class that non-coding variant interpretation exists to address, is invisible to the observational arm. Variants with tissue-shared effects remain detectable, so the method retains value, but its coverage is biased toward ubiquitously expressed genes and away from the tissue-restricted ones that often cause Mendelian disease. Several partial mitigations exist and are worth naming. Splicing outliers transfer better across tissues than expression outliers, because splice-site disruption often affects any tissue where the gene is transcribed at all, so even low expression in an accessible tissue may suffice. Induced pluripotent stem cell derivation can generate a relevant cell type from a patient's accessible cells, at considerable cost and time. And the prediction arm is unaffected by tissue availability, so for tissue-restricted genes the method degrades to prediction alone rather than failing outright, which should be reported as such rather than hidden in an aggregate. The honest framing is that the integration is strongest for genes expressed in accessible tissues and weakest precisely where the diagnostic need is greatest.

**Key points:** outliers require the disease-relevant tissue, which is inaccessible for neurological, cardiac and developmental disease, forcing blood and fibroblast proxies; the loss is systematic, since genes unexpressed in the proxy cannot show outliers, hiding exactly the tissue-specific regulatory variants of interest; coverage is biased toward ubiquitously expressed genes; mitigations include splicing outliers transferring better, iPSC derivation at cost, and graceful degradation to prediction alone; strongest where access is easy and weakest where need is greatest.

</details>

**Q8.** How does this relate to the AlphaGenome Atlas?

<details>
<summary>Show answer & key points</summary>

**Answer.** They occupy adjacent positions in the same pipeline and are complementary rather than competing. The atlas is an exhaustive precomputation of one model's predicted impact for every variant in the genome, which turns a scoring function into a dataset and therefore enables genome-wide analyses such as enrichment, burden weighting and motif mapping that would be infeasible one query at a time. It is pure prediction: no observation of any individual enters it, which is what makes it legitimate as a weighting scheme in population analysis, since the weights are independent of any phenotype. This framework takes predictions of that kind and anchors them to measurement in a specific person, adding the observational evidence that prediction structurally lacks. So one scales prediction up and the other grounds it down, and the natural architecture uses both: the precomputed table supplies the prediction arm cheaply for every variant in a patient's genome without running a model, and the personal multi-omic data supplies the outlier arm that narrows the resulting list to variants whose predicted consequence is actually visible in that individual. The shared caution is that both inherit the biases of the underlying prediction models, including context limits, training representation and the restriction to modelled mechanisms, so a variant acting through a mechanism the model does not predict is invisible to the prediction arm in both settings, though the observational arm can still catch it, which is one of the clearest arguments for integration: the outlier evidence is the only component that can detect a mechanism nobody modelled.

**Key points:** adjacent and complementary, the atlas scaling prediction up and this grounding it in an individual; the atlas is pure prediction with no personal observation, which is what legitimises it as phenotype-independent weighting; the natural combined architecture, precomputed predictions supplying the prediction arm and personal multi-omics narrowing the list; both inherit prediction-model biases including context, representation and modelled mechanisms; the outlier arm is uniquely able to detect unmodelled mechanisms, which is a core argument for integration.

</details>

**Q9.** Design the study that would establish clinical value.

<details>
<summary>Show answer & key points</summary>

**Answer.** A prospective study on a cohort of unsolved rare-disease cases, with a protocol fixed before analysis, comparing the integrated approach against the existing clinical pipeline on the same patients. The primary endpoint should be additional diagnostic yield, meaning the number of cases solved that the standard pipeline did not solve, with solution defined by the laboratory's own criteria including functional confirmation of the predicted molecular consequence and segregation within the family rather than by the method's own score. Secondary endpoints should include the review burden, reported as candidates generated per case, since a method producing many plausible candidates imposes expert time that may exceed its benefit, and the false-positive rate among candidates taken forward. The comparison must isolate the contribution of each arm, so prediction alone, outliers alone and the integrated score should be run on the identical cohort, because the central claim is about integration and an aggregate result cannot distinguish it from either component working well. Stratification is essential: by ancestry, since the equity claim is central and requires showing performance is maintained in groups under-represented in clinical databases; by variant class, separating coding, canonical splice, near-regulatory and deep intronic, since the value is claimed for classes existing pipelines miss; and by tissue availability, since cases where the disease tissue is accessible and cases relying on blood proxies will behave differently. The outlier reference population's composition should be reported and its diversity assessed, since an ancestry-skewed reference would undermine the equity claim by generating false positives in exactly the groups being served. Finally, time to diagnosis and cost per additional diagnosis would make the result actionable for laboratories deciding whether to adopt.

**Key points:** prospective unsolved-case cohort with a pre-fixed protocol against the existing pipeline; primary endpoint of additional yield with laboratory-defined solution requiring functional confirmation and segregation, not the method's own score; secondary endpoints of review burden per case and false-positive rate; arm-isolating comparison of prediction alone, outliers alone and integrated; stratify by ancestry for the equity claim, by variant class where value is claimed, and by tissue availability; report and assess outlier reference diversity; time and cost per additional diagnosis for adoption decisions.

</details>

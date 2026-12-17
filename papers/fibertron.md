# FiberTron: A 12 M-Parameter Single-Sample Sequence-to-Function Model

**Paper:** "FiberTron enables regulatory variant effect prediction and testing from multi-omic long reads of a single sample", bioRxiv 2026.11.13.762587. Not yet peer reviewed.
**Lecture link:** L4–L6, sequence-to-function. The comparison that matters is against [Enformer](papers/enformer.md), [Borzoi](papers/borzoi.md), [AlphaGenome](papers/alphagenome.md) and [AlphaGenome Atlas](papers/alphagenome-atlas.md); also [Sei](papers/sei.md), [Puget](papers/puget.md), [Watershed-DL](papers/watershed-dl.md).
**Keywords:** Fiber-seq, long reads, single-sample model, personal genome, CpG methylation, chromatin accessibility, strand-specific transcript coverage, base-pair resolution, convolutional-transformer, 524 kb, compendium-trained, ClinVar, CADD, explainable AI, patient-derived model, MM001 melanoma, HG002

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Input** | **524 kb** of reference DNA sequence |
> | **Architecture** | **Convolutional–transformer**, **12 million parameters** — roughly two orders of magnitude smaller than compendium-trained models |
> | **Outputs** | Three modalities at **base-pair resolution**: **CpG methylation**, **chromatin accessibility**, and **strand-specific transcript coverage** |
> | **Training data** | **Multi-omic long reads from a single sample** — Fiber-seq (accessibility and methylation on the same molecule) plus direct RNA-seq |
> | **Accuracy** | Median Pearson **r = 0.85–0.97** on held-out chromosomes |
> | **Headline claim** | Though trained on **one sample**, predictive performance is **on par with substantially larger compendium-trained foundation models** across variant-effect tasks |
> | **Clinical arm** | Model instances trained on the patient-derived melanoma line **MM001**; ClinVar benign-versus-pathogenic discrimination, **auROC 0.726 including CADD** |

> **TL;DR.** The sequence-to-function field has pursued scale: more data, more cell types, more parameters, longer context. FiberTron is the counterexample. It is trained on **one sample's** long-read multi-omic data, has **12 million parameters**, sees **524 kb**, and reportedly matches far larger compendium-trained models on variant-effect prediction. If that holds, the implication is substantial: **the binding constraint was never model scale but data type** — Fiber-seq puts accessibility and methylation **on the same single molecule**, which is information no compendium of separate bulk assays contains, however large.

> **🧭 HOW TO USE THIS.** The page for **data quality versus data quantity**, and the counterweight to every scale argument on the site. Be ready to (i) explain what Fiber-seq measures that conventional assays cannot, (ii) say why a single sample is both the method's strength and its limit, (iii) state what "on par with larger models" would and would not establish, and (iv) explain why patient-specific model instances are a genuinely new capability.

---

## 0. What Fiber-seq measures, and why it matters here

🧮 **The conventional situation.** Chromatin accessibility and DNA methylation are usually measured by **separate assays on separate aliquots of cells**. So for a given genomic region you learn the *population average* accessibility and, separately, the *population average* methylation. **What you never learn is whether, in any individual molecule, the region was simultaneously accessible and unmethylated** — because the two measurements came from different cells.

🧮 **What Fiber-seq changes.** It marks accessible DNA on **intact long molecules** and sequences them, so a single read reports **accessibility and methylation along the same physical fibre**, over kilobases. Three consequences:

| Gained | Why it cannot be recovered from separate bulk assays |
|---|---|
| **Co-occurrence on one molecule** | Bulk averages cannot distinguish "half the cells have both marks" from "half have one and half the other" |
| **Phasing along a fibre** | Whether two nearby elements are co-accessible *in the same cell* is a single-molecule question |
| **Allele resolution** | Long reads carry heterozygous variants, so the two alleles' regulatory states can be compared **within one sample** |

⚖️ **The last is the quiet killer argument for this design.** A heterozygous site provides a **matched internal control**: the two alleles sit in the same nucleus, the same cell type, the same individual, the same experiment, differing only in sequence. **That is as close to a controlled experiment as observational genomics gets**, and it is what lets one sample substitute for a compendium — the model learns the sequence-to-function mapping from within-sample allelic contrasts rather than from across-sample variation.

---

## 1. The architecture and its proportions

🧮 **12 million parameters, 524 kb context, three outputs at base resolution.** Each number is worth placing:

| | FiberTron | Compendium models |
|---|---|---|
| Parameters | **~12 M** | hundreds of millions to billions |
| Context | **524 kb** (~2¹⁹) | ~200 kb (Enformer) to ~1 Mb (AlphaGenome) |
| Outputs | 3 modalities, base resolution | thousands of tracks across many cell types |
| Training data | **one sample**, multi-omic long reads | large compendia across many samples and assays |
| Cell-type coverage | **one** | many |

⚖️ **Notice that the context is not small — it is comparable to Borzoi's.** So this is not a short-context model; the economy is in parameters and in output breadth, not in range. **The reason it can be small is that it is not trying to be many models at once**: a compendium model must represent thousands of tracks across many cell types, and most of its capacity goes to that multiplicity. FiberTron predicts three modalities in one cellular context, which is a far smaller function to learn. **This is the cleanest available illustration that parameter counts across models are not comparable unless output breadth is matched.**

---

## 2. The claim and how to test it

🧮 **The claim:** trained on a single sample, performance is on par with substantially larger compendium-trained models across various variant-effect tasks.

⚖️ **What would follow if true, and what would not.**

| Would follow | Would not follow |
|---|---|
| For **variant effect in the profiled sample's cell type**, a single well-chosen multi-omic sample suffices — scale was not the constraint | That compendium models are unnecessary. They predict across cell types; FiberTron predicts in one |
| **Data type beats data volume**: single-molecule, allele-resolved measurement carries information no quantity of separate bulk assays supplies | That the comparison is like-for-like — the tasks must be ones both can do |
| **Personal models become feasible**, since one sample is enough | That it generalises to a cell type not profiled, which it structurally cannot |

🧮 **The comparison must be restricted to tasks both models can perform**, which means variant effects in the cell type FiberTron was trained on. **On any task requiring prediction in an unprofiled cell type, FiberTron cannot compete at all** — not because it is worse but because it has no mechanism. Reporting the comparison on the restricted task set is correct; reading it as a general statement about model scale would not be.

⚖️ **The ClinVar number deserves a careful read.** An auROC of **0.726 including CADD scores** is reported, with the paper noting that adding CADD helps, **likely because CADD brings protein-altering variant knowledge that complements FiberTron's regulatory insights**. That is an honest framing and the right one: 0.726 is a modest discrimination, and part of it comes from a different tool covering a different mechanism. **The correct conclusion is complementarity, not supremacy** — a regulatory model and a coding-focused score see different variant classes, and combining them beats either.

---

## 3. The patient-derived arm, which is the most novel part

🧮 **What was done:** model instances were trained on matched Fiber-seq and direct RNA-seq from the **patient-derived melanoma line MM001**, in addition to the reference sample HG002.

⚖️ **Why this is a genuinely new capability rather than another benchmark.** Every compendium model predicts what a variant does **in a reference context** assembled from other people's cells. A model trained on *this patient's* chromatin can in principle predict what a variant does **in this patient's actual regulatory landscape**, which differs — cancer cells have reorganised chromatin, altered methylation and somatic variants that change the regulatory context entirely. **A reference-trained model cannot represent that by construction.**

**The caveats are equally specific:**
- **One sample means no replication**, so distinguishing the patient's biology from that sample's technical idiosyncrasies is hard, and a model trained on a single library inherits its artefacts as if they were biology.
- **Overfitting to the individual** is the central risk: the model may learn that *particular* genome's peculiarities rather than a sequence-to-function mapping, which held-out chromosomes partially but not fully control, since chromosomes within an individual share that individual's trans environment.
- **Cell lines are not patients.** MM001 is patient-derived but cultured, with the aneuploidy and culture adaptation that implies.

🧮 **Coupling with explainable-AI approaches** is reported, to delineate *cis*-regulatory consequences of non-coding variants in both physiological and disease-associated states. **The attribution caution applies in full** (see [AlphaGenome Atlas](papers/alphagenome-atlas.md)): these are model-generated hypotheses about mechanism, not established mechanisms, and overlapping regulatory elements are exactly where attribution is least reliable.

---

## Limitations

- **One cell type per model instance**, structurally — there is no mechanism for an unprofiled context.
- **Single sample, no replication**, so technical idiosyncrasy and biology are hard to separate.
- **Held-out chromosomes are a weaker control within one individual** than across individuals, since all chromosomes share the same trans environment and the same library preparation.
- **0.726 auROC on ClinVar is modest**, and includes contribution from CADD.
- **Fiber-seq is specialised**, so the data type that makes this work is not routinely available, which limits applicability more than any modelling choice does.
- **ClinVar is ascertainment-biased**, so discrimination there overstates performance on unflagged variants.
- **Attribution-based mechanistic claims** are hypotheses.
- **Not peer reviewed** at the time of writing.

---

## Understanding questions

**Q1.** What does Fiber-seq measure that separate bulk assays cannot?

<details>
<summary>Show answer & key points</summary>

**Answer.** It measures accessibility and methylation along the same intact DNA molecule, over kilobases, by marking accessible DNA on long molecules and sequencing them. Conventional practice measures chromatin accessibility and DNA methylation in separate assays on separate aliquots of cells, which yields the population-average accessibility of a region and, separately, its population-average methylation, but never tells you whether any individual molecule was simultaneously accessible and unmethylated, because the two numbers came from different cells. Three things follow that no quantity of separate bulk measurement recovers. Co-occurrence on a single molecule becomes observable, so a region where half the cells carry both marks can be distinguished from one where half carry one mark and half the other, which are indistinguishable in bulk averages yet mean completely different things. Phasing along a fibre becomes observable, so whether two nearby regulatory elements are accessible in the same cell rather than in different cells is directly measured, which is the question that matters for whether they can act together. And allele resolution becomes available, because long reads span heterozygous variants, so the regulatory states of the two alleles can be compared within a single sample. That last point is the decisive one for this model, because a heterozygous site provides a matched internal control: the two alleles sit in the same nucleus, the same cell type, the same individual and the same experiment, differing only in sequence, which is as close to a controlled experiment as observational genomics allows, and it is what permits one sample to substitute for a compendium, since the sequence-to-function mapping is learned from within-sample allelic contrasts rather than from across-sample variation.

**Key points:** accessibility and methylation on the same long molecule versus separate aliquots giving separate population averages; co-occurrence distinguishable where bulk averages are not, with the half-and-half illustration; phasing determines whether elements are co-accessible in the same cell; allele resolution from long reads spanning heterozygous sites; heterozygous sites as matched internal controls in the same nucleus, cell type and experiment, differing only in sequence; this is what lets one sample substitute for a compendium.

</details>

**Q2.** Why can a 12 M-parameter model compete with far larger ones?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because it is learning a much smaller function, and because its training data carries information the larger models' data does not. On the function side, a compendium-trained model must predict thousands of tracks across many cell types from one trunk, so a large fraction of its capacity is devoted to representing that multiplicity, including how the same sequence produces different outputs in different cellular contexts. FiberTron predicts three modalities in a single cellular context, which is a far smaller mapping, so parameter counts across the two are not comparable unless output breadth is matched, and the apparent efficiency is partly an artefact of comparing unlike things. Notably its context window of five hundred and twenty-four kilobases is not small and is comparable to contemporary long-context models, so the economy is in parameters and output breadth rather than in range. On the data side, single-molecule multi-omic long reads provide matched allelic contrasts within one sample, where two alleles differ only in sequence while sharing nucleus, cell type, individual and experiment, which is a far cleaner signal for learning sequence-to-function than across-sample variation confounded by donor, batch and protocol. The implication, if the comparison holds on tasks both models can perform, is that the binding constraint in this problem was data type rather than model scale, which runs against the prevailing direction of the field and is why the result is interesting. The honest qualification is that the comparison is valid only on variant-effect tasks in the profiled cell type, since on any task requiring an unprofiled context the small model has no mechanism at all.

**Key points:** compendium models spend capacity representing many tracks and cell types, so parameter counts are incomparable without matching output breadth; context is not small, comparable to long-context models, so economy is in parameters and breadth not range; allelic contrasts within one sample give cleaner signal than donor- and batch-confounded across-sample variation; the implication that data type rather than scale was binding; valid only on tasks in the profiled cell type.

</details>

**Q3.** What would and would not follow if "on par with larger models" holds?

<details>
<summary>Show answer & key points</summary>

**Answer.** Three things would follow. For variant-effect prediction within the profiled sample's cell type, a single well-chosen multi-omic sample suffices, so scale was not the limiting factor for that task. Data type beats data volume, in the specific sense that single-molecule, allele-resolved measurement supplies information that no quantity of separate bulk assays provides, because co-occurrence and phasing are destroyed by averaging regardless of how many averages one collects. And personal or sample-specific models become feasible, since the data requirement is one sample rather than a consortium. Three things would not follow. It would not follow that compendium models are unnecessary, because they predict across cell types while this model predicts in one, so they answer a question it cannot pose; the two are complementary rather than competing. It would not follow that the comparison is like-for-like in general, since it is valid only on the restricted set of tasks both can perform, meaning variant effects in the trained cell type, and on anything requiring an unprofiled context the small model cannot compete at all, not because it is worse but because it has no mechanism. And it would not follow that the model generalises beyond its sample, since nothing in its training gives it a route to a cell type it never saw. The correct framing is therefore narrow and still substantial: for the specific task of variant interpretation in a context you can profile, the field's assumption that large compendia are required may be wrong, and the right response is to profile the context rather than to build a bigger model.

**Key points:** would follow, one sample suffices for in-context variant effects so scale was not binding; data type beats volume since averaging destroys co-occurrence and phasing irrecoverably; personal models become feasible; would not follow, compendium models remain necessary for cross-cell-type prediction; the comparison is valid only on tasks both can do; no generalisation to unprofiled contexts since there is no mechanism; the narrow but substantial correct framing.

</details>

**Q4.** Read the ClinVar result critically.

<details>
<summary>Show answer & key points</summary>

**Answer.** An area under the curve of zero point seven two six for discriminating benign from pathogenic variants, obtained with CADD scores included, is a modest result and should be described as such rather than as strong discrimination. The paper's own framing is the right one and is creditable: adding CADD improves performance likely because it contributes protein-altering variant knowledge that complements the regulatory insights the sequence model provides. That points to complementarity rather than supremacy, since a regulatory model and a coding-focused score address different variant classes, and combining them beats either alone, which is informative about how such tools should be deployed. Two further cautions apply. ClinVar is ascertainment-biased, because its variants were identified and classified through processes that favour what existing methods and clinical reasoning already catch, which means the set is enriched for coding and canonical-splice-site variants and depleted of the deep intronic and distal regulatory variants that a regulatory model exists to find, so discrimination measured there understates the model's value where it should be strongest while overstating its readiness as a general classifier. And a single pooled area under the curve conceals the breakdown that matters, so performance should be reported separately for coding, canonical splice, near-regulatory and distal non-coding variants, since the clinically useful claim concerns the classes existing tools miss. The constructive reading is that this number establishes the model carries real signal on clinical variants while leaving open whether it helps on the variants that motivate regulatory modelling in the first place, which unbiased assays rather than clinical databases would settle.

**Key points:** 0.726 is modest and includes CADD's contribution; the paper's complementarity framing is correct, since regulatory and coding tools cover different variant classes; ClinVar is ascertainment-biased toward coding and canonical splice variants and depleted of distal regulatory ones; a pooled AUC conceals the class breakdown that matters; the constructive reading is real signal, with the motivating question unresolved and needing unbiased assays.

</details>

**Q5.** Why are held-out chromosomes a weaker control within one individual?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because chromosomes from the same individual share everything except their sequence, so holding one out controls for sequence memorisation but not for anything else the model might have learned about this particular sample. All chromosomes in one nucleus experience the same trans environment, meaning the same complement and concentration of transcription factors, the same chromatin modifiers and the same signalling state, so a model can learn regularities specific to that trans environment and apply them successfully to a held-out chromosome, which would inflate apparent generalisation. They also share the same library preparation, the same sequencing run and the same batch, so any technical artefact of that experiment is present in both training and test, and a model that has partly learned the artefact will be rewarded rather than penalised. And they share the individual's genetic background, so epistatic or background-dependent effects transfer across the split. The consequence is that a high correlation on held-out chromosomes demonstrates the model has learned a sequence-to-function mapping valid in this sample, which is genuinely what the method claims, but it does not demonstrate transferability to another sample, another individual or another experiment, and those are separate questions requiring separate evidence. The stronger controls are to hold out an entire second individual, which tests whether the mapping is personal or general, to hold out a different library from the same individual, which separates biology from technical artefact, and to evaluate against independently measured allelic effects at heterozygous sites not used in training, which tests the within-sample contrast directly.

**Key points:** chromosomes share the trans environment, so sample-specific regularities transfer and inflate apparent generalisation; they share library, run and batch, so technical artefacts are present in both splits and rewarded; they share genetic background, so background-dependent effects transfer; high held-out correlation shows a valid in-sample mapping, not transferability; stronger controls are a held-out second individual, a held-out library from the same individual, and independent allelic effects at unused heterozygous sites.

</details>

**Q6.** Why are patient-specific model instances a new capability?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because every compendium-trained model predicts what a variant does in a reference regulatory context assembled from other people's cells, whereas a model trained on a particular patient's chromatin can in principle predict what a variant does in that patient's actual regulatory landscape. The distinction matters most where the landscape differs most, which is precisely the disease setting: cancer cells have reorganised chromatin, altered methylation patterns and somatic variants that change the regulatory context wholesale, so a reference-trained model is answering a question about a context that does not exist in the patient. A reference model cannot represent this by construction, since it has no input through which the patient's chromatin state could enter. The caveats are equally specific and should be given alongside. A single sample means no replication, so separating that patient's biology from that particular library's technical idiosyncrasies is difficult and the model will inherit artefacts as though they were biology. Overfitting to the individual is the central risk, since the model may learn that genome's peculiarities rather than a sequence-to-function mapping, and held-out chromosomes only partially control for this because chromosomes within an individual share the trans environment, the batch and the genetic background. And a patient-derived cell line is not the patient, since culture introduces aneuploidy and adaptation, so even a model trained on patient-derived material is modelling a cultured derivative. The honest claim is therefore that sample-specific modelling becomes feasible and is conceptually the right target, with validation requirements that are more demanding rather than less, precisely because the usual cross-sample controls are unavailable.

**Key points:** compendium models predict in a reference context from other people's cells, while a patient-trained model targets the patient's actual landscape; the difference matters most in disease, where cancer chromatin, methylation and somatic variants change the context wholesale; reference models cannot represent this since there is no input for it; caveats of no replication and inherited artefacts, overfitting to the individual with held-out chromosomes only partially controlling, and cell lines not being patients; feasible and conceptually right, with more demanding validation.

</details>

**Q7.** Is this an argument against scale?

<details>
<summary>Show answer & key points</summary>

**Answer.** It is an argument against scale as the only axis of progress, not against scale as such, and the distinction should be drawn carefully. The result, if it holds, says that for variant-effect prediction within a profiled cellular context, a small model trained on one sample's single-molecule multi-omic data matches much larger compendium-trained models, which identifies data type rather than parameter count as the binding constraint for that task. It does not say that larger models are useless, because they do something this model structurally cannot, namely predict in cell types never profiled, which is the capability most users actually need since they cannot run Fiber-seq on their tissue of interest. Nor does it say scale would not help further if combined with this data type, since nobody has trained a large model on many samples' single-molecule multi-omic data, and the natural conclusion is that the two should be combined rather than opposed. The general lesson, which recurs across the course, is that reported scale benefits should always be checked against whether a cheaper configuration with better data achieves the same, because the field's default is to attribute improvement to size when the corpus also changed; the disciplined comparison varies one at a time. The complementary observation is that parameter counts are only comparable when output breadth is matched, and this model predicts three modalities in one context against thousands of tracks across many contexts, so part of the apparent efficiency reflects solving a smaller problem rather than solving the same problem better.

**Key points:** against scale as the sole axis, not against scale itself; identifies data type as binding for in-context variant effects; large models retain the capability users need, prediction in unprofiled cell types, which Fiber-seq-trained models cannot offer since the assay is not routine; scale plus this data type is untested and the natural next step; the general lesson to check scale claims against better-data configurations, varying one factor at a time; parameter counts need matched output breadth, so part of the efficiency is a smaller problem.

</details>

**Q8.** Fiber-seq is specialised. What does that imply for adoption?

<details>
<summary>Show answer & key points</summary>

**Answer.** That the limiting factor on using this approach is the assay rather than the model, which inverts the usual situation. A released model with public weights can be applied by anyone to any sequence, which is why compendium-trained sequence models spread quickly; this approach instead requires a user to generate single-molecule multi-omic long-read data on their own sample, which needs long-read sequencing, the specific marking chemistry, sufficient high-molecular-weight input material and the expertise to run and process it. That is a substantial barrier, and it means the method will be adopted first by laboratories already doing long-read work rather than by the clinical and population genetics communities who would benefit most from patient-specific variant interpretation. Three consequences follow. The practical value of the released artefact is different from that of a general model, since what transfers is the method and the code rather than a model others can apply directly, and sharing trained instances is less useful because each is specific to its sample. The comparison with compendium models is therefore not only about accuracy but about reach, and a slightly less accurate model that anyone can run may deliver more total scientific value than a more accurate one requiring a specialised assay. And the route to broad impact is for the assay to become routine, which is a technology-diffusion question rather than a modelling one, so the paper's importance may depend on developments outside its own field. The constructive framing is that this establishes what becomes possible when such data exists, which is a reason to generate more of it.

**Key points:** the assay, not the model, is limiting, inverting the usual situation where public weights spread quickly; the barrier includes long-read sequencing, marking chemistry, high-molecular-weight input and expertise; adoption will start with long-read laboratories rather than the clinical and population communities who benefit most; what transfers is method and code rather than applicable weights, since instances are sample-specific; reach matters alongside accuracy, so a broadly runnable model may deliver more value; impact depends on assay diffusion, a technology question; it establishes what becomes possible, motivating data generation.

</details>

**Q9.** Design the study that would establish the single-sample claim.

<details>
<summary>Show answer & key points</summary>

**Answer.** The central question is whether a single sample's single-molecule data substitutes for a compendium, so the design must vary sample count and data type independently while holding the task fixed. I would train the same architecture on one, a few and many samples' multi-omic long-read data and plot performance against sample count, since the claim implies a curve that saturates early and a flat curve would be the strongest possible support. In parallel I would train on conventional bulk assays from the same samples, matched on total data volume, which isolates data type from data quantity and is the comparison that supports the paper's real thesis. All comparisons should be restricted to tasks both model classes can perform, meaning variant effects in profiled cell types, with the cross-cell-type tasks reported separately and acknowledged as outside the small model's scope. For validation I would use unbiased experimental measurement rather than clinical databases, correlating predicted effects against massively parallel reporter assay and saturation mutagenesis data across whole windows including deep intronic positions, and separately against measured allelic effects at heterozygous sites held out from training, which tests the within-sample contrast that the method's logic rests on. Generalisation requires a held-out individual, not merely held-out chromosomes, and a held-out library from the same individual to separate biology from batch. Clinical variant performance should be stratified by variant class and reported without and with CADD so the complementarity is visible. Finally, cost and reach should be reported, since a method requiring a specialised assay should be compared on value delivered rather than accuracy alone.

**Key points:** vary sample count with a performance curve, where early saturation supports the claim; match data volume against conventional bulk assays from the same samples to isolate data type from quantity; restrict comparisons to tasks both can do, reporting cross-cell-type separately as out of scope; validate against MPRA and saturation mutagenesis plus held-out heterozygous allelic effects testing the within-sample contrast; held-out individual and held-out library rather than only chromosomes; ClinVar stratified by class and reported with and without CADD; report cost and reach.

</details>

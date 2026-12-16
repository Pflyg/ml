# EPCOT: Pretrain on the Epigenome, Fine-Tune for Everything Else

**Paper:** Zhang, Z., Feng, F., Qiu, Y. & Liu, J. "A generalizable framework to comprehensively predict epigenome, chromatin organization, and transcriptome." *Nucleic Acids Research* (2023). *(Check volume and pages on the journal site.)*
**Lecture link:** L4–L5. Baseline in [UniversalEPI](papers/universalepi.md). Compare [C.Origami](papers/corigami.md) (also needs CTCF ChIP-seq) and [Akita](papers/akita.md) (sequence only).
**Keywords:** pretraining, transfer learning, DNA sequence plus chromatin accessibility, DNase-seq, ATAC-seq, epigenomic features, TF binding, histone marks, CAGE, gene expression, Hi-C, Micro-C, ChIA-PET, enhancer activity, STARR-seq, cross-cell-type generalisation, multi-task

**Recent (2025–26):** [GET](papers/get.md) — the accessibility-based foundation model.


> **TL;DR.** EPCOT takes only **DNA sequence plus one cheap cell-type-specific measurement, chromatin accessibility**. It is **pretrained** to predict a large panel of epigenomic profiles (TF binding and histone marks) across many cell types, and the pretrained encoder is then **fine-tuned** for four downstream families: **gene expression**, **3D contact maps**, **chromatin loops** and **enhancer activity**. Because accessibility differs between cell types, the same trained model can be applied to a **new cell type** by supplying that cell type's ATAC or DNase track.

> **🧭 EXAM USE.** EPCOT is the **pretext-task** paper: pretrain on the epigenome, fine-tune for expression, 3D contacts, loops and enhancer activity. Know why *(sequence, accessibility) → occupancy* is the right shared substrate, and why accessibility alone is the cheapest route to cell-type generalisation.

---

## 1. Problem and context

Two families of models existed:

| Family | Inputs | Problem |
|---|---|---|
| Sequence-only (DeepSEA, Akita, Orca) | DNA | Identical prediction for every cell type; no generalisation |
| Multimodal (C.Origami) | DNA + CTCF ChIP + ATAC | Generalises, but CTCF ChIP-seq is expensive and often unavailable |

Each downstream question (expression, loops, enhancer activity) was also addressed by a **separate** model with its own architecture and training data, so nothing was shared between them.

EPCOT's proposal: use the **cheapest cell-type-specific assay that exists in bulk for hundreds of samples** (DNase or ATAC), pretrain once on the epigenome, and reuse that representation.

## 2. Inputs → outputs

| Stage | Input | Output |
|---|---|---|
| Pretraining | One-hot DNA window + accessibility signal (DNase/ATAC) for a cell type | Multi-label prediction of many epigenomic features: TF binding and histone marks in that cell type |
| Fine-tuning head A | Pretrained representation | **Gene expression** (CAGE at TSS / RNA-seq) |
| Fine-tuning head B | Pretrained representation over a window | **Contact maps** (Hi-C / Micro-C) |
| Fine-tuning head C | Pretrained representation at anchor pairs | **Chromatin loops** (ChIA-PET) |
| Fine-tuning head D | Pretrained representation | **Enhancer activity** (reporter-assay readout, e.g. STARR-seq) |

## 3. Why pretraining on the epigenome is the right pretext task

The pretraining objective forces the encoder to learn the function *(sequence, accessibility) → which proteins are bound and which marks are present*. That mapping is exactly the shared substrate of all the downstream tasks: expression depends on which activators and marks are at the promoter and enhancers; 3D structure depends on CTCF and cohesin occupancy; loops depend on anchor occupancy; enhancer activity depends on bound activators.

⚖️ **Trade-off.** This is a *supervised* pretext task, so it needs large labelled compendia (ENCODE-scale) and inherits their cell-type biases, unlike self-supervised DNA language models. In exchange, the learned representation is directly about regulatory state rather than about sequence statistics, which is why a small fine-tuning set suffices downstream.

## 4. Why accessibility is the key input

| Property | Consequence |
|---|---|
| Accessibility is **cell-type-specific** | The model's prediction changes when you change cell type, so new cell types are possible |
| Accessibility is **cheap and abundant** | ATAC exists for thousands of samples; CTCF ChIP-seq does not |
| Accessibility marks **active regulatory elements** | It tells the model where to look, which sequence alone cannot |

**Limits of this choice.** Information not reflected in accessibility is unavailable: repressive chromatin states, which TF occupies an already-open site, and quantitative differences between two equally accessible enhancers. Errors, batch effects or depth differences in the accessibility input propagate directly into every downstream prediction.

## 5. Evaluation and results

EPCOT is evaluated per task against the specialised models in each area, including across **held-out cell types** for which only accessibility is supplied. The reported pattern is that one pretrained encoder plus a light head is competitive with task-specific models while covering far more tasks, with accuracy strongest where accessibility is highly informative (expression, loop anchors) and weaker where it is not.

## 6. Limitations

- Needs an accessibility track for every cell type of interest; quality and depth of that track bound performance.
- Supervised pretraining restricts the pretraining data to cell types with many measured epigenomic features.
- Predictions are of assay read-outs, not of function; a predicted mark is not a measured regulatory effect.
- Fine-tuning per task means per-task labelled data are still required, even if less of it.
- Comparisons across four task families are hard to make rigorously fair, since each family has its own established baselines, metrics and splits.

## 7. Exam-style questions

**Q1 (2 pts).** Why does using accessibility as an input allow generalisation to unseen cell types, and what information can it not supply?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** DNA sequence is identical in every cell of an organism, so a model whose only input is sequence produces the same prediction regardless of cell type and cannot generalise to a new one without retraining. Chromatin accessibility, by contrast, differs between cell types and marks which regulatory elements are currently available for binding, so supplying a new cell type's DNase or ATAC track changes the model's input and therefore its predictions, which is what lets one trained model be applied to cell types it never saw. What accessibility cannot supply is anything that is not reflected in the openness of chromatin: it does not distinguish which of several transcription factors occupies an already-open site, it carries little information about repressive states such as Polycomb or heterochromatin, and it cannot separate two equally accessible enhancers of very different strength, so predictions for those quantities are weak and any noise or depth difference in the accessibility track propagates into every downstream task.

**Grading keywords:** sequence constant, accessibility cell-specific (0.75); marks active elements, enables new cell types (0.5); cannot resolve which TF, repressive states, enhancer strength; input noise propagates (0.75).

</details>

**Q2 (1.5 pts).** Explain why predicting the epigenome is a sensible pretext task for predicting expression, loops and enhancer activity.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** All four downstream quantities are consequences of which proteins are bound to which regulatory elements and which histone marks are present: transcription depends on activators and marks at promoters and enhancers, chromatin contacts and loops depend on CTCF and cohesin occupancy at anchors, and reporter-measured enhancer activity depends on the activators bound within the tested fragment. A model pretrained to map sequence and accessibility to that occupancy therefore has to build an internal representation of regulatory state, which is precisely the information the downstream heads need, so each head can be small and can be trained on comparatively little task-specific data. The cost is that this pretext task is supervised and so requires large labelled epigenomic compendia, whose cell-type composition biases the representation.

**Grading keywords:** occupancy and marks are the shared causal substrate of all tasks (1); small heads and little task data needed (0.25); supervised pretraining needs compendia and inherits bias (0.25).

</details>

**Q3.** Compare EPCOT's input requirement with C.Origami's and Akita's.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Akita takes DNA sequence alone, which means it needs no experiment for a new cell type but also cannot represent one, since the sequence is identical in every cell, so its cell-type coverage is fixed by its output heads at training time. C.Origami takes DNA together with two cell-type-specific tracks, CTCF ChIP-seq and ATAC-seq, which does permit prediction in an unseen cell type but requires both experiments for every such cell type, and CTCF ChIP-seq in particular is expensive, needs substantial material and is unavailable for most samples; it also introduces a circularity concern, because CTCF-anchored loops dominate the Hi-C target that CTCF occupancy is being used to predict. EPCOT takes DNA together with accessibility alone, which is the cheapest cell-type-specific assay and exists in bulk for hundreds of samples, so it occupies the practical middle ground: it generalises to new cell types like C.Origami but with one commonly available experiment rather than two, at the cost that accessibility carries less information than direct occupancy measurement, so predictions for anything accessibility does not reveal, such as which of several factors occupies an open site, are correspondingly weaker. UniversalEPI takes the same position on inputs and resolves it by predicting occupancy explicitly in a first stage.

**Grading keywords:** Akita, sequence only, no experiment but no cell-type representation beyond its heads (0.5); C.Origami, DNA plus CTCF and ATAC, generalises but needs two assays, CTCF expensive, with the circularity point (0.75); EPCOT, DNA plus accessibility only, cheapest route to generalisation (0.75); the cost is less information than direct occupancy; UniversalEPI shares the position (0.5).

</details>

**Q4.** What distinguishes EPCOT's supervised pretraining from a self-supervised foundation model?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A self-supervised foundation model, as in the single-cell models or DNA language models, constructs its pretraining objective from the data itself, typically by masking and reconstruction, so it needs no labels and can consume essentially unlimited sequence, but what the resulting representation encodes is whatever happens to help reconstruction and need not align with the downstream task, which is precisely the criticism levelled at single-cell foundation models in the zero-shot evaluation. EPCOT instead pretrains supervised, on measured epigenomic profiles, so its representation is explicitly shaped to encode which factors are bound and which marks are present, a quantity chosen because it is the shared causal substrate of expression, contacts, loops and enhancer activity; the alignment between representation and downstream task is therefore by design rather than by hope. The price is that pretraining is limited to cell types for which many epigenomic assays exist, so the pretraining corpus is small and biased toward heavily characterised cell lines, whereas a self-supervised model could have used any sequence. In short, the trade is between an abundant but unaligned objective and a scarce but well-aligned one.

**Grading keywords:** self-supervised objectives need no labels and scale, but the representation need not align with the task, as the zero-shot critique argues (0.75); EPCOT's supervised pretext explicitly encodes occupancy, the shared substrate, so alignment is by design (0.75); the cost is a small corpus limited to heavily assayed cell types, with bias (0.5); the trade stated as abundant-unaligned versus scarce-aligned (0.25).

</details>

**Q5.** Why is it hard to compare a multi-task framework fairly across four task families?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Each task family has its own established baselines, metrics, data splits and conventions, so a single table comparing EPCOT with specialists in four areas is really four comparisons, each of which can be made easier or harder by choices the authors control. Contact-map prediction, for instance, is conventionally scored by distance-stratified correlation because a whole-matrix correlation is dominated by near-diagonal entries, while expression prediction is scored across genes where between-gene correlates can carry performance, and enhancer-activity prediction is scored on reporter measurements whose dynamic range and noise differ again; a method can look strong in aggregate by being evaluated on the easier variant of each. There is also an asymmetry of effort, since the framework is tuned by its authors on all four tasks while each specialist is typically run with defaults, and an asymmetry of inputs, since the baselines differ in what cell-type data they receive. A fair comparison would use each field's standard split and metric unchanged, report the specialists at the same tuning budget and with input differences stated, include the trivial baselines appropriate to each task, and report per-task rather than aggregate conclusions, acknowledging that a framework can be a useful unification without being state of the art in any single family.

**Grading keywords:** four families with their own baselines, metrics, splits and conventions, so it is four comparisons (0.75); metric choices differ in difficulty, with concrete examples such as distance stratification (0.75); asymmetries of tuning effort and of inputs (0.5); fair practice, standard splits and metrics, equal budgets, trivial baselines, per-task reporting (0.5).

</details>

**Q6.** What cannot be predicted from accessibility, and what follows for each downstream task?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Accessibility reports that a region is open, not what is bound there, so it cannot distinguish which of several factors with overlapping motifs occupies a site, cannot report the strength of binding, carries little information about repressive states such as Polycomb or constitutive heterochromatin, which are characterised by marks rather than by openness, and cannot separate two equally accessible enhancers of very different activity. The consequences differ by task. For transcription-factor and histone-mark prediction, the model must infer occupancy from sequence given openness, so it will do well for factors with distinctive motifs and poorly for members of large families and for marks that are not accessibility-correlated, repressive marks in particular. For contact and loop prediction the key quantity is CTCF occupancy and orientation, which sequence plus accessibility predicts reasonably because CTCF sites are motif-driven and usually accessible, which is why this approach works at all in the 3D tasks. For expression, accessibility indicates which elements are available but not how strongly they act, so quantitative expression level is harder than binary activity. For enhancer activity the same limitation applies directly, since activity is exactly the quantity accessibility does not grade. In every case the quality and depth of the accessibility track bound performance, so a shallow or poorly performing ATAC experiment degrades all four tasks simultaneously.

**Grading keywords:** accessibility shows openness not identity, strength, repressive state or enhancer potency (0.75); TF and mark prediction weak for families and repressive marks (0.5); 3D tasks work because CTCF is motif-driven and accessible (0.5); expression and enhancer activity limited because potency is not graded; input quality bounds all tasks (0.75).

</details>

**Q7.** How would you test whether pretraining actually helped?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The comparison must vary only whether the encoder was pretrained. I would take the identical architecture and identical fine-tuning procedure for each downstream task and run two arms, one initialised from the pretrained encoder and one from random initialisation, giving both the same number of epochs, the same hyperparameter search budget, the same splits and several random seeds, so that any difference can be judged against run-to-run variation. To separate the value of the pretraining data from the mere fact of having been pretrained, I would add an arm pretrained on a corrupted target of the same size, for instance with the epigenomic labels permuted across regions, and arms pretrained on progressively smaller compendia, which yields a data-scale curve rather than a single point. The most informative axis is the amount of downstream labelled data, since the claim for pretraining is that it reduces the task-specific data requirement, so I would plot performance against the size of the fine-tuning set for both arms: a genuine benefit appears as a gap that is largest in the low-data regime and narrows as task data grow. Evaluation should use each field's standard split, be reported per task rather than aggregated, and use data verifiably absent from the pretraining compendium, which requires that compendium to be documented at the level of individual experiments.

**Grading keywords:** identical architecture and fine-tuning, pretrained versus random, matched budget, splits and seeds (0.75); permuted-label and smaller-corpus arms to separate data from procedure (0.5); performance against fine-tuning set size, with the gap expected largest in low data (0.75); per-task standard evaluation on data absent from the documented pretraining corpus (0.5).

</details>

**Q8.** Why is "a predicted mark is not a measured regulatory effect" worth stating?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The entire pipeline predicts assay read-outs, and assay read-outs are correlates of regulatory activity rather than activity itself, a point already established for the ENCODE registry where elements are called candidates precisely because accessibility and histone marks indicate that something is happening without showing that any gene is affected. A predicted H3K27ac signal is therefore a prediction about a measurement that is itself a proxy, so two inferential steps separate the model's output from the claim a user is usually interested in, namely that a sequence regulates a gene in a cell type. The practical consequences are that a predicted gain or loss of a mark at a variant should be reported as a predicted change in a chromatin signal and not as a predicted change in expression; that evaluation against functional read-outs such as reporter assays, CRISPR interference screens or measured expression is more informative than evaluation against more assay predictions; and that model errors can be label errors, since the training targets are thresholded, pipeline-dependent quantities. Stating it also guards against a specific failure of reasoning that recurs in this field, in which agreement between a model and an annotation derived from the same kind of data is presented as validation when it may only show that the model has learned the annotation pipeline.

**Grading keywords:** assays are correlates, as with cCREs being candidates (0.75); two inferential steps between a predicted proxy and a regulatory claim (0.5); report as predicted signal, evaluate against functional read-outs, and recognise label error (0.75); guards against circular validation against same-source annotation (0.5).

</details>

**Q9.** Design the evaluation you would want before using EPCOT on a new tissue.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The first question is whether the accessibility input is adequate, since it bounds everything: I would check the depth, the fraction of reads in peaks and other standard quality measures of the new tissue's ATAC or DNase experiment, compare them with those of the data the model was trained on, and establish empirically how performance degrades under downsampling of a well-characterised sample, so that the new sample's expected reliability can be read off that curve. The second question is whether the tissue resembles anything in the pretraining compendium, which requires that compendium to be documented; if the new tissue is unlike its contents I would expect degradation and would want it quantified rather than assumed, by holding out whole cell types from training and measuring performance as a function of similarity to the training set. Third, I would obtain a small amount of independent ground truth in the new tissue itself, for instance ChIP-seq for one or two factors and one histone mark, and evaluate the predictions against it directly, since nothing else establishes that the model works there; that evaluation should be stratified by signal strength and by region class rather than reported as a single correlation. Fourth, for whichever downstream task is intended, I would require the task-appropriate baselines and trivial controls on the same data, such as a distance baseline for contacts or a promoter-only baseline for expression, since a respectable correlation means nothing without the floor. Finally I would state explicitly which quantities accessibility cannot inform, such as repressive states and enhancer potency, and avoid interpreting predictions in those categories, and I would describe all outputs as predicted assay signals rather than as regulatory conclusions.

**Grading keywords:** check input quality against training data and calibrate with a downsampling degradation curve (0.75); assess similarity to the documented pretraining compendium, quantified by held-out cell types (0.75); obtain independent ground truth in the new tissue, stratified evaluation (0.75); task-appropriate baselines and trivial floors (0.5); state what accessibility cannot inform and report outputs as predicted signals (0.25).

</details>

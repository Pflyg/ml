# EPCOT: Pretrain on the Epigenome, Fine-Tune for Everything Else

**Paper:** Zhang, Z., Feng, F., Qiu, Y. & Liu, J. "A generalizable framework to comprehensively predict epigenome, chromatin organization, and transcriptome." *Nucleic Acids Research* (2023). *(Check volume and pages on the journal site.)*
**Lecture link:** L4–L5. Baseline in [UniversalEPI](papers/universalepi.md). Compare [C.Origami](papers/corigami.md) (also needs CTCF ChIP-seq) and [Akita](papers/akita.md) (sequence only).
**Keywords:** pretraining, transfer learning, DNA sequence plus chromatin accessibility, DNase-seq, ATAC-seq, epigenomic features, TF binding, histone marks, CAGE, gene expression, Hi-C, Micro-C, ChIA-PET, enhancer activity, STARR-seq, cross-cell-type generalisation, multi-task

> **TL;DR.** EPCOT takes only **DNA sequence plus one cheap cell-type-specific measurement, chromatin accessibility**. It is **pretrained** to predict a large panel of epigenomic profiles (TF binding and histone marks) across many cell types, and the pretrained encoder is then **fine-tuned** for four downstream families: **gene expression**, **3D contact maps**, **chromatin loops** and **enhancer activity**. Because accessibility differs between cell types, the same trained model can be applied to a **new cell type** by supplying that cell type's ATAC or DNase track.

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

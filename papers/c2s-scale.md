# C2S-Scale: Scaling Language Models for Single-Cell Analysis

**Paper:** "Scaling large language models for next-generation single-cell analysis" (C2S-Scale / Cell2Sentence-Scale), bioRxiv 2026 — check the preprint for the exact parameter counts, the cell-sentence construction rule and the benchmark list before quoting numbers.
**Lecture link:** L10–L12 (single-cell foundation models). The natural comparisons are [scGPT / scFoundation](papers/scfoundation.md), [Geneformer](papers/geneformer.md), [scPRINT](papers/scprint.md) and [Nicheformer](papers/nicheformer.md) — all of which build a *bespoke* architecture for single-cell data, whereas this paper deliberately does not.
**Keywords:** cell sentence, Cell2Sentence, large language model, rank-ordered gene names, text as a universal interface, scaling laws, emergent behaviour, instruction following, natural-language queries, in-context perturbation, interpretability by construction, tokenisation, vocabulary reuse, 27 billion parameters, Gemma backbone, biological reasoning

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Input** | A **"cell sentence"** — the cell's expressed genes written out as **gene symbols in rank order of expression**, as plain text, optionally wrapped in a natural-language instruction |
> | **Backbone** | A general **large language model** (Gemma-family), not a bespoke single-cell architecture |
> | **Scale** | A family trained across sizes up to tens of billions of parameters, so **scaling behaviour** can be measured rather than assumed |
> | **Output** | **Text**: a predicted cell type, a generated cell sentence under a stated condition, an answer to a question about the cell, a summary of a dataset |
> | **Key claim** | Capabilities **appear with scale** that are absent at small scale, including biological reasoning the model was not explicitly trained to perform |

> **TL;DR.** Every other single-cell foundation model designs a new architecture because expression data is not text. C2S-Scale takes the opposite bet: **turn the cell into text** by writing its genes out in rank order, then use an ordinary language model unchanged. That buys three things no bespoke model has — a **natural-language interface** (ask the model a question instead of training a head), a **shared representation with the biological literature** the backbone already read, and the ability to inherit the whole language-model toolkit. The paper's central empirical claim is that **scale matters**: behaviours absent in small models appear in large ones.

> **🧭 EXAM USE.** This is the cleanest available example of **representation choice as the central design decision**. Be ready to (i) say exactly what a cell sentence is and what it discards, (ii) argue both sides of text-versus-bespoke-architecture, (iii) explain why a language interface changes what questions can be asked, and (iv) attack the evaluation — a model that has read the literature may recover an answer from memory rather than from the cell.

---

## 0. The problem, in plain terms

🧮 **The question every single-cell foundation model must answer first is: what *is* a cell, as far as the model is concerned?** A cell is measured as a vector of counts over roughly twenty thousand genes, and that object differs from text in four ways that break a language model: genes have **no natural order**, so a cell is a *set* rather than a sequence; the vector is **high-dimensional and sparse**; the values are **continuous counts**, not discrete symbols; and total counts vary by orders of magnitude between cells for purely technical reasons.

**The field's standard response is to build a new architecture** that accepts a set of (gene, value) pairs — which is what scGPT, Geneformer and scFoundation all do, differing mainly in how they encode the value (bins, ranks, or continuous values with a read-depth token).

⚖️ **C2S-Scale's response is to change the data instead of the model.** Write the cell's top genes out as a sentence of gene symbols in descending expression order. This makes four trades at once:

| What it gains | What it gives up |
|---|---|
| An **unmodified** language model, so every advance in language modelling transfers for free | **Quantitative** expression values — rank order survives, magnitudes do not |
| A **natural-language interface**: tasks are posed as instructions, not as trained heads | Genes beyond the sentence length cut-off — a long tail is truncated |
| **Shared representation with the literature**: the backbone has read about these genes, so gene symbols are not arbitrary tokens | Clean separation between what the model knows *about* a gene and what it reads *in this cell* — the basis of the central evaluation worry (§5) |
| **Interpretability by construction**: the input is human-readable, so what the model was given can be inspected directly | Efficiency: a cell sentence is a long token sequence, and attention is quadratic |

🧮 **Why rank order is a defensible choice and not just a convenience.** Ranking is precisely the transformation [Geneformer](papers/geneformer.md) adopted, for a reason worth stating: **ranks are invariant to sequencing depth**. If a cell is sequenced twice as deeply, every count roughly doubles but the ordering is preserved, so a rank-based representation needs no depth normalisation at all. This is one of three solutions the field has to the depth problem — binning (scBERT, scGPT), ranking (Geneformer, C2S-Scale), and explicit conditioning on depth (scFoundation's read-depth tokens) — and each pays differently. Ranking is the most robust and the most lossy: a gene expressed at 100 counts and one at 10,000 may be adjacent in rank.

---

## 1. Cell sentences (Methods)

The construction is deliberately simple: take the cell's expression vector, sort genes by expression, keep the top $k$, and emit their symbols as a space-separated string. Nothing else is added — no values, no bins, no special tokens for expression level.

🧮 **The information content of a cell sentence.** With $k$ genes out of $\sim$20,000, what survives is the identity of which genes are in the top $k$ and their relative order. The paper's own validation of this choice is **reconstruction**: a cell sentence can be converted back to an approximate expression vector, because rank and expression are related by an empirically fitted curve, and the reconstruction is good enough that downstream clustering largely agrees with the original data. **That reconstruction result is doing a lot of load-bearing work** — it is what licenses treating the sentence as a near-lossless encoding — and is the first thing to interrogate.

⚖️ **Trade-off on $k$.** Small $k$ loses biology but keeps sequences short and cheap. Large $k$ captures the tail, where much cell-type-specific signal lives, but pushes against the context window and spends most tokens on genes near the noise floor. The right $k$ is an empirical question, and the honest statement is that it bounds what the model can possibly know about a cell.

---

## 2. Why a language backbone is more than a convenience

🧮 **The three capabilities that do not exist in a bespoke model.**

1. **Instruction following.** A bespoke model needs a trained head per task: a classifier head for cell type, a regression head for perturbation response. A language model takes the task as text, so a new task is a new prompt, not new parameters. This is the same **conditioning-as-input versus indexing-in-output** distinction that separates [AlphaGenome 2](papers/alphagenome2.md) from [Decima](papers/decima.md) and [C.Origami](papers/corigami.md) from [Akita](papers/akita.md) — and here it is pushed to its limit, because the condition is *free text*.
2. **Shared representation with text.** The backbone has read papers about these genes. A gene symbol is therefore not an arbitrary index but a token with accumulated associations, which is why the model can answer questions about a cell that no single-cell training set contains.
3. **Transfer of the whole language-model toolkit** — instruction tuning, preference optimisation, chain-of-thought prompting, retrieval. None of these have single-cell analogues that had to be invented.

⚖️ **And the cost of each.** Capability 2 is also the paper's largest methodological problem, because the model's knowledge about a gene and its reading of this cell become inseparable. If the model is asked to classify a cell whose top genes include canonical markers, it may answer correctly from the literature alone, without using the cell in any informative sense. **That is not wrong — a human expert does the same — but it means a benchmark score does not measure what the benchmark claims to measure** (§5).

---

## 3. Scaling (Results)

The paper's framing claim is that single-cell modelling has a **scaling story** like language modelling: performance improves predictably with parameters and data, and some capabilities appear only beyond a size threshold rather than improving smoothly.

🧮 **Why this matters more than it sounds.** The single-cell foundation-model literature has been troubled by the finding that **scale often does not help** — several benchmarks have found large models matched or beaten by simple baselines, and [the scFM GRN benchmark](papers/scfm-grn-benchmark.md) and [harmonised FM benchmarks](papers/scfm-grn-benchmark.md) have made this concrete. A credible demonstration that capability does grow with scale, in at least one formulation, is therefore a substantive claim about the field and not a routine engineering report.

⚖️ **How to read it sceptically.** Three questions decide whether the scaling claim holds. Were the baselines at each scale tuned as carefully as the largest model, or does the curve partly reflect effort? Are the emergent capabilities measured on metrics with **thresholds** — since apparent emergence is often an artefact of a discontinuous metric applied to a smoothly improving model? And how much of the gain at large scale comes from the backbone's **pretraining on text** rather than from single-cell data, which would make the curve a statement about language-model scale and not about single-cell scale at all. **The clean experiment is a randomly-initialised backbone at each size**; whether the paper reports it is the thing to check.

---

## 4. What it is used for (Results)

| Task | How it is posed | What to watch |
|---|---|---|
| **Cell-type annotation** | "What cell type is this?" plus the cell sentence | Marker-gene leakage from the literature (§5) |
| **Conditional generation** | Generate a cell sentence given a tissue, condition or perturbation | Generated cells are *plausible*, which is not the same as *correct*; a generative model that produces realistic cells can still get the direction of a perturbation wrong |
| **Perturbation response** | Describe or generate the post-perturbation state | The predict-the-mean degeneracy applies here as everywhere — compare against a baseline that predicts the average perturbed profile |
| **Dataset summarisation / question answering** | Natural-language questions over cells or collections | The capability with no bespoke analogue, and the hardest to benchmark |

---

## 5. Limitations

- **Literature leakage is structural, not accidental.** The backbone has read descriptions of the very marker genes the benchmarks test. Separating "knows the answer" from "read it off the cell" requires deliberate design: held-out cell types absent from the literature, renamed or scrambled gene symbols, or a control prompt containing the question without the cell sentence. **Reporting that control is what would make the annotation results interpretable.**
- **Quantitative information is discarded.** Rank order survives, magnitudes do not, so questions that depend on the size of a change rather than its direction are handled only indirectly.
- **Truncation.** Genes outside the top $k$ are absent, and tail genes carry disproportionate cell-type specificity.
- **Cost.** A long cell sentence per cell makes inference far more expensive than a bespoke encoder, which matters when the use case is an atlas of millions of cells.
- **Emergence claims are fragile.** Apparent thresholds often reflect metric discontinuities rather than genuine phase changes in capability.
- **Generated cells need a realism-versus-accuracy check.** Fluent output is the failure mode of language models generally, and a fluent cell sentence can be biologically wrong in ways that are hard to see.

---

## Exam-style questions

**Q1.** What is a cell sentence, and what does it discard?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A cell sentence is the cell's expression profile written as plain text: the genes are sorted by expression level, the top k are kept, and their gene symbols are emitted as a space-separated string with no values attached. What survives is the identity of which genes fall in the top k and their relative order; what is discarded is the quantitative expression level, since a gene at one hundred counts and one at ten thousand counts may end up adjacent in rank, and all genes outside the top k, which is a long tail that carries disproportionate cell-type-specific signal. Rank ordering is not merely a convenience, because ranks are invariant to sequencing depth: if a cell is sequenced twice as deeply every count roughly doubles but the ordering is preserved, so no depth normalisation is needed at all. That is the same reasoning Geneformer used, and it is one of three solutions the field has to the depth problem, alongside binning as in scBERT and scGPT and explicit conditioning on depth as in scFoundation's read-depth tokens. Ranking is the most robust of the three and also the most lossy. The paper defends the choice by reconstruction, showing that a cell sentence can be converted back to an approximate expression vector using an empirically fitted rank-to-expression relationship well enough that downstream clustering largely agrees with the original data; that reconstruction result is load-bearing, since it is what licenses treating the sentence as a near-lossless encoding.

**Grading keywords:** genes sorted by expression, top k emitted as symbols with no values (0.75); discards magnitudes, so widely different levels can be adjacent in rank, and discards the truncated tail (0.75); ranks are depth-invariant, so no normalisation is needed (0.5); situates it against binning and explicit depth conditioning as the three solutions (0.5); the reconstruction result as the load-bearing defence (0.5).

</details>

**Q2.** Why does the field build bespoke architectures, and what does this paper do instead?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Bespoke architectures exist because expression data differs from text in four ways that break a standard language model. Genes have no natural order, so a cell is a set rather than a sequence and positional encodings have no meaning. The input is high-dimensional and sparse across roughly twenty thousand genes. The values are continuous counts rather than discrete symbols, so there is no vocabulary to look up. And total counts vary by orders of magnitude between cells for purely technical reasons, so the same biological state appears at different magnitudes. The standard response is to design a model that accepts a set of gene-and-value pairs directly, which is what scGPT, Geneformer and scFoundation all do, differing mainly in how the value is encoded. C2S-Scale instead changes the data so that the model need not change: writing the cell as text makes it a sequence of ordinary tokens, and an unmodified language model can consume it. The gains are that every advance in language modelling transfers for free, that tasks can be posed as natural-language instructions rather than as trained heads, that gene symbols carry associations from the literature the backbone has already read rather than being arbitrary indices, and that the input is human-readable so what the model was given can be inspected. The costs are the loss of quantitative values, truncation of the gene tail, the inseparability of literature knowledge from cell reading, and inefficiency, since a cell sentence is a long token sequence and attention is quadratic in its length.

**Grading keywords:** names the four mismatches, no gene order, sparsity and dimension, continuous values, depth variation (0.75); the standard response is an architecture consuming gene-value pairs, with scGPT/Geneformer/scFoundation differing in value encoding (0.5); C2S-Scale changes the data instead of the model (0.5); the four gains, free transfer, instruction interface, literature-shared tokens, inspectable input (0.75); the four costs, magnitudes, truncation, leakage, cost (0.5).

</details>

**Q3.** What can a language interface do that a trained head cannot?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A trained head fixes the task at training time: a classifier head enumerates cell types, a regression head enumerates outputs, and a new task requires new parameters and new labelled data. A language interface takes the task as free text, so a new task is a new prompt. That is the same conditioning-as-input versus indexing-in-output distinction that runs through the course, separating AlphaGenome 2, which supplies the cellular condition as a joint input, from Decima, which indexes contexts in its output layer, and separating C.Origami, which takes cell type as measured input tracks, from Akita, which has one output head per cell type. C2S-Scale pushes that distinction to its limit, because the condition is arbitrary text rather than a vector from a fixed set. Three concrete consequences follow. Questions can be asked that no benchmark anticipated, including comparative and explanatory ones, because the answer space is language rather than a label set. The model can combine single-cell input with knowledge from the literature in one response, since both live in the same representation. And the entire language-model toolkit becomes available, including instruction tuning, preference optimisation, chain-of-thought prompting and retrieval, none of which had single-cell analogues that needed inventing. The cost is that a free-text answer is far harder to evaluate than a label, so the capability that is most distinctive is also the one with the weakest benchmarks, and fluent output is the characteristic failure mode of language models, meaning a confident, well-formed answer may be wrong in ways that are not visible from its form.

**Grading keywords:** heads fix the task and need parameters and labels; prompts do not (0.5); explicitly links to conditioning-as-input versus output-indexing with AlphaGenome 2/Decima or C.Origami/Akita (0.75); unanticipated questions become askable since answers are language (0.5); combines cell input with literature knowledge in one representation (0.5); the toolkit transfers (0.25); free text is hard to evaluate and fluency masks error (0.5).

</details>

**Q4.** Why is literature leakage a structural problem here rather than an accident?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because the mechanism that gives the approach its distinctive advantage is the same one that invalidates its most-cited benchmark. The advantage is that gene symbols are not arbitrary tokens but words the backbone has encountered in the literature, carrying accumulated associations, which is why the model can answer questions no single-cell training set covers. But the standard annotation benchmarks test exactly those associations: a cell whose top genes include canonical markers can be labelled correctly from the literature alone, with the cell sentence contributing nothing informative beyond naming the markers. The model is then not predicting from data, it is recalling a definition, and the benchmark number does not measure what it claims. This is not wrong in itself, since a human expert annotates the same way, but it means the score cannot be compared with that of a bespoke model that has read nothing. Separating the two requires deliberate controls, and which ones the paper reports is the thing to check. A control prompt containing the question and the cell type's context but no cell sentence establishes how much can be answered without the cell at all. Scrambling or anonymising gene symbols removes the literature channel while preserving the data channel. Held-out cell types poorly described in the literature test whether performance depends on prior description. Evaluation on a property with no canonical marker vocabulary, such as a continuous state or a subtle activation gradient, avoids the issue by construction. Without at least one such control, annotation accuracy is uninterpretable for this model class specifically.

**Grading keywords:** the advantage and the problem share one mechanism, literature-laden gene tokens (0.75); annotation benchmarks test exactly those associations, so the answer can come from recall not data (0.75); not wrong per se, but makes comparison with text-naive models invalid (0.5); names concrete controls, no-cell prompt, scrambled symbols, under-described cell types, non-marker targets (0.75).

</details>

**Q5.** How would you test the scaling and emergence claims?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Three distinct challenges have to be addressed. First, effort confounding: a scaling curve partly reflects how carefully each point was tuned, so the small models must receive the same hyperparameter search budget as the largest, and the comparison should report that budget. Second, metric discontinuity: apparent emergence is frequently an artefact of a thresholded metric applied to a model improving smoothly, since accuracy on a task requiring several correct steps jumps once per-step accuracy crosses a threshold even though per-step accuracy rose continuously. The test is to re-measure the same capability with a continuous metric such as log-likelihood of the correct answer or per-step accuracy, and to see whether the discontinuity survives; if it does not, the capability was improving all along. Third, and most important for this paper specifically, the backbone is pretrained on text, so a curve over model size conflates language-model scale with single-cell scale. The clean experiment is to train randomly initialised backbones at each size on single-cell data alone and compare the two curves: if the gain at scale persists without text pretraining, the claim is about single-cell modelling, and if it does not, the claim is that larger language models are better at everything, which is already known. The reason this matters beyond the paper is that the single-cell foundation-model literature has repeatedly found that scale does not help, with several benchmarks reporting large models matched or beaten by simple baselines, so a credible demonstration that capability grows with scale in at least one formulation is a substantive claim about the field and must be held to a correspondingly high standard.

**Grading keywords:** equal tuning budget across scales to rule out effort confounding (0.5); metric discontinuity as the standard explanation of emergence, retested with a continuous metric (0.75); the text-pretraining confound and the randomly-initialised-backbone control as the decisive experiment (0.75); context that scale has often failed to help in scFM benchmarks, raising the evidential bar (0.5).

</details>

**Q6.** What is the cost of the text representation at atlas scale?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Each cell becomes a token sequence whose length is the number of genes kept, so a cell that a bespoke encoder represents as one pooled vector becomes hundreds or thousands of tokens, and attention cost grows quadratically in that length. For a single cell this is irrelevant; for an atlas of millions of cells it dominates, because the per-cell cost multiplies by the number of cells and there is no obvious way to amortise it, whereas a bespoke encoder produces an embedding once and reuses it. This has three practical consequences. Any analysis requiring every cell to be embedded, such as clustering or integration of a full atlas, is far more expensive than with a conventional model, so the approach is better suited to querying and reasoning over selected cells than to bulk embedding. The gene-count cut-off k becomes a cost parameter as well as an information parameter, so the trade between capturing the tail and staying affordable is forced rather than optional. And the natural deployment pattern shifts: rather than embedding everything, one would use a cheap model for bulk representation and reserve the language model for the questions only it can answer, which is a retrieval-style division of labour rather than a replacement. The broader point worth stating is that the comparison with bespoke models is not like-for-like on any single axis, since the approaches differ in what they can be asked as well as in what they cost, so claiming one is better requires naming the task.

**Grading keywords:** per-cell token sequences with quadratic attention, versus one pooled vector (0.75); the cost multiplies across millions of cells with no amortisation (0.5); full-atlas embedding becomes impractical, favouring selective querying (0.5); k is a cost parameter as well as an information one (0.5); the division-of-labour deployment and the non-like-for-like comparison (0.5).

</details>

**Q7.** A generated cell sentence looks realistic. What does that establish?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Very little on its own, and this is the characteristic trap of generative models in biology. Realism means the generated profile resembles the distribution of real profiles, which a model can achieve by reproducing the average cell of the requested type while getting the specific biology wrong, since the average cell is by construction highly realistic. The test that matters for a conditional generation is not whether the output looks like a cell but whether the difference between the generated cell and the appropriate control matches the measured difference, because the condition's effect lives in that difference and not in the output's overall plausibility. This is the same predict-the-mean degeneracy that dominates perturbation prediction, where a model predicting the mean perturbed profile scores well on correlation while being useless for ranking perturbations, and the same remedy applies: evaluate on the delta, compare against an explicit mean-predictor baseline, and report whether the model ranks conditions correctly rather than only whether its outputs are plausible. Two further checks are specific to the text formulation. Because the output is a ranked gene list rather than a quantitative profile, the direction of change for a given gene can be read off but its magnitude cannot, so claims about effect size need separate support. And because the model has read the literature, a generated response to a well-documented perturbation may be recalled rather than predicted, so the informative evaluations are perturbations and conditions absent from the literature, which is the same control the annotation results require.

**Grading keywords:** realism is achievable by reproducing the mean cell, so it establishes little (0.75); the right test is the delta against control, not output plausibility (0.75); names predict-the-mean degeneracy and the mean-predictor baseline and ranking metrics (0.5); the ranked-list output gives direction not magnitude (0.5); literature recall means undocumented conditions are the informative test (0.5).

</details>

**Q8.** Compare this with scFoundation, Geneformer and scPRINT on the representation axis.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** All four must decide how a gene's expression enters the model, and they choose four different points on the same axis. Geneformer ranks genes within a cell and feeds the ranking, which makes the representation depth-invariant at the cost of discarding magnitude entirely. scGPT and scBERT discretise expression into bins, which keeps a coarse magnitude but makes the bin boundaries a modelling choice that interacts with depth. scFoundation keeps continuous values and handles depth by a separate route, using read-depth tokens that tell the model the total count explicitly, which is what makes continuous values affordable; without that, continuous values would conflate biological expression with sequencing depth. scPRINT adds a different ingredient, using the gene's identity as a learned embedding informed by external knowledge so that the model has a prior over what a gene is rather than treating it as an index. C2S-Scale sits at the extreme of Geneformer's choice: it ranks, discards magnitude, and additionally converts the ranking into text, which brings the gene's literature associations into the representation for free. The organising insight is that binning and ranking are both workarounds for sequencing depth, so a model that solves depth by another route, as scFoundation does, can afford a richer value representation; conversely a model that wants the robustness and simplicity of ranks must accept that questions about effect magnitude are answered only indirectly. Which is right depends on the task, since direction-of-change questions tolerate ranks and dose-response questions do not.

**Grading keywords:** places all four on one axis, ranks, bins, continuous with depth tokens, knowledge-informed gene embeddings (0.75); binning and ranking are both depth workarounds, so solving depth separately buys a richer value representation (0.75); C2S-Scale is the extreme of ranking plus text, gaining literature associations (0.5); the task decides, with direction versus magnitude questions as the discriminator (0.5).

</details>

**Q9.** Design the study that would convince you text is the right representation for single-cell data.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** I would isolate each claimed advantage and test it against a bespoke model matched on everything else. First, the representation itself: train the same backbone architecture at the same size on cell sentences and on gene-value pairs, from random initialisation in both cases, and compare on identical tasks; this answers whether text as a format helps, separately from whether a pretrained language model helps. Second, the literature channel: repeat the comparison with gene symbols anonymised to arbitrary identifiers, which removes the backbone's prior knowledge while preserving the data, and report the gap, since that gap quantifies how much of the performance is recall rather than inference. Third, the interface claim: assemble tasks that cannot be posed as a fixed head, such as comparative or explanatory questions over cells, and evaluate with human expert grading, because this is the capability with no bespoke analogue and it needs a benchmark of its own rather than a borrowed one. Fourth, the scaling claim: train at several sizes with equal tuning budgets, report continuous metrics alongside thresholded ones, and include the randomly-initialised control at each size. Fifth, generalisation that actually matters: hold out an entire tissue or an entire species and test zero-shot, since within-dataset performance is the easy case. Sixth, cost: report wall-clock and compute per cell embedded at each scale, so the comparison is on performance per unit cost rather than performance alone. The result that would convince me is a text model beating a matched bespoke model with anonymised gene symbols, on a held-out tissue, at comparable cost, since that would show the format itself helps rather than the prior knowledge or the compute.

**Grading keywords:** matched-backbone comparison of sentences versus gene-value pairs from random init (0.75); anonymised gene symbols to quantify the literature channel (0.75); a purpose-built benchmark for the interface capability with expert grading (0.5); scaling with equal budgets, continuous metrics and random-init controls (0.5); held-out tissue or species, and cost-normalised comparison (0.5); states the specific result that would convince (0.25).

</details>

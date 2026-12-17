# Sei: A Sequence-Based Global Map of Regulatory Activity

**Paper:** Chen, K. M., Wong, A. K., Troyanskaya, O. G. & Zhou, J. "A sequence-based global map of regulatory activity for deciphering human genetics." *Nature Genetics* 54, 940–949 (2022). [doi:10.1038/s41588-022-01102-2](https://doi.org/10.1038/s41588-022-01102-2) — check the Methods before quoting exact architecture details or hyperparameters.
**Lecture link:** L4 (chromatin). The successor of **DeepSEA** (2015), which the lecture covers as the first CNN for chromatin profiles. Compare [DeepSEA](papers/deepsea.md), [ExPecto](papers/expecto.md) (same lab, two-stage), [Enformer](papers/enformer.md) (long context), [ENCODE cCREs](papers/encode-ccres.md) (the annotation this competes with).
**Keywords:** DeepSEA, multi-task CNN, 21,907 chromatin profiles, 4 kb input, sequence classes, Louvain clustering, regulatory vocabulary, variant effect, sequence class score, projection, GWAS heritability enrichment, stratified LD score regression, pathogenic variants, ENCODE, Roadmap, Cistrome, promoter, enhancer, CTCF-cohesin, Polycomb, heterochromatin, tissue-specific enhancer classes

**2026:** [HERMES](papers/hermes.md), [MPRabc](papers/mprabc.md) — both build on sequence classes.


> **TL;DR.** Sei is a large multi-task CNN that predicts **21,907 chromatin profiles** (TF binding, histone marks and accessibility across many cell types) from **4 kb of DNA**. Twenty-two thousand outputs are impossible to interpret for a single variant, so the authors tile roughly **30 million sequences across the genome**, predict all profiles for each, and **cluster the prediction vectors into 40 "sequence classes"** such as promoter, several enhancer types, CTCF-cohesin, Polycomb and heterochromatin. A variant is then summarised by **how much it shifts the sequence-class scores**, which connects non-coding variants and GWAS heritability to named regulatory programmes.

> **🧭 EXAM USE.** Sei's examinable contribution is the **sequence-class layer**: 21,907 outputs are uninterpretable for a single variant, so predictions over ~30 M tiled sequences are clustered into 40 named programmes and a variant is scored by its **projection onto class directions**. Be ready to argue why projection beats per-track maxima, and why 40 classes are not biological ground truth.

---

## 0. The paper section by section

| Paper section | What it does |
|---|---|
| **Abstract / Introduction** | Argues that the bottleneck in non-coding variant interpretation is no longer prediction but **interpretation**: models predict thousands of correlated chromatin signals, and there is no systematic vocabulary for saying *what kind of regulatory activity* a sequence has or a variant changes |
| **Results 1 — the Sei model** | Trains the multi-task CNN on 21,907 profiles from 4 kb windows and benchmarks profile prediction |
| **Results 2 — sequence classes** | Tiles ~30 M genomic sequences, predicts all profiles for each, clusters the prediction vectors into **40 sequence classes**, and shows they form a global map of regulatory activity that covers the genome |
| **Results 3 — sequence-class-level variant effects** | Defines the **projection-based** variant score and shows it is more interpretable and more stable than per-track scores |
| **Results 4 — GWAS and heritability** | Partitions trait heritability across sequence classes, linking traits to named programmes and tissues |
| **Results 5 — disease and pathogenic variants** | Shows that pathogenic non-coding variants have characteristic sequence-class signatures, i.e. the score explains *how* a variant acts |
| **Discussion** | Positions sequence classes as a sequence-intrinsic complement to measurement-based annotations such as chromatin states and cCREs |
| **Methods** | Architecture, training data and splits, the tiling and clustering procedure, the projection score, the heritability analysis |

---

## 0b. The problem, in plain terms

🧮 **Start with the clinical question, because the architecture follows from it.** A genome-wide association study points at a locus; the lead variant is almost always non-coding. You want to know what it *does*. "It is in an enhancer" is not an answer — it does not say in which cells, in which direction, or how much.

🧮 **The first generation's answer, and why it was not enough.** DeepSEA's move was to predict, from sequence, a large panel of measured chromatin profiles, and then score a variant by the **difference between the prediction for the reference allele and for the alternative allele**. That gives a vector of changes, one per track. The trouble is what to do with thousands of numbers:

| Problem with the raw difference vector | Consequence |
|---|---|
| **Thousands of correlated entries** | Tracks are heavily redundant — many profiles of the same mark in related biosamples — so a count of "how many tracks changed" measures assay redundancy, not biology |
| **No direction of meaning** | A change in an H3K27ac track could mean enhancer gain or loss; the sign per track does not aggregate into a statement |
| **Taking the maximum is fragile** | One noisy track drives the score |
| **Not comparable across variants** | Two variants affecting different tissues produce incomparable vectors |

⚖️ **Sei's answer is a change of coordinates.** Instead of reporting the difference in the 21,907-dimensional track space, define a **small set of interpretable directions** in that space — the **40 sequence classes**, learned by clustering sequences by their predicted chromatin profiles — and report the variant's effect as its **projection onto each class**. A variant then gets an answer of the form *"this shifts the sequence away from an enhancer-like class toward a quiescent one"*, which is a sentence a biologist can act on.

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Input** | **4,096 bp** (~4 kb) of one-hot DNA sequence, centred on the position of interest |
> | **Intermediate output** | Predictions for **~21,907 chromatin profiles** — transcription-factor binding, histone marks and accessibility across many biosamples |
> | **Derived representation** | **40 sequence classes**, obtained by clustering genomic sequences in the predicted-profile space, each with a human-readable label (enhancer-like, promoter-like, CTCF-associated, heterochromatin, quiescent, …) |
> | **Variant score** | Run the model on reference and alternative alleles, take the difference vector in profile space, and **project it onto each sequence-class direction** → 40 interpretable numbers |
> | **Downstream use** | Prioritising non-coding variants; partitioning GWAS heritability by sequence class |
> | **Hard limit** | Everything is computed within **4 kb**, so distal regulation is outside the model entirely |

## 0c. The lineage: six steps in non-coding variant interpretation

| Model | Input window | Output | What it added | What it still could not do |
|---|---|---|---|---|
| **DeepSEA** (2015) | ~1 kb | 919 chromatin profiles | Established the whole paradigm: sequence → chromatin, and **variant effect as a difference between two forward passes** | Interpretation of the difference vector; no long-range context |
| **Basset / Beluga** | ~0.6–2 kb | Accessibility / ~2,002 profiles | More tracks, better architectures | Same two problems |
| **Sei** (2022) | **4 kb** | 21,907 profiles **→ 40 sequence classes** | **Interpretability**: a change of coordinates turning a difference vector into a statement about regulatory category | Still local; classes are a clustering, not ground truth |
| **[Enformer](papers/enformer.md)** (2021) | **~200 kb** | CAGE / chromatin tracks | **Range**: attention lets distal enhancers reach a promoter, so expression becomes predictable | No interpretable class layer; cell types indexed in output heads |
| **[Borzoi](papers/borzoi.md)** | ~500 kb | RNA coverage | **RNA-level output**, so splicing and polyadenylation come within reach | Same indexing limitation |
| **[AlphaGenome](papers/alphagenome.md) / [2](papers/alphagenome2.md)** | ~1 Mb | Many modalities, base resolution; condition as **input** in AG2 | **Range + resolution + modality breadth**, and finally cell state as a condition rather than an output index | Interpretability of the prediction is still unsolved |

🧮 **The argument the table makes, and it is the examinable point.** The field moved along **two axes that are largely independent**: *range* (how far from the variant the model can look) and *interpretability* (what the output means). **Enformer and its successors pushed range hard and left interpretability where DeepSEA had it; Sei pushed interpretability and left range where DeepSEA had it.** Neither line solved the other's problem, and there is no model that has both a megabase of context and a 40-class readout.

⚖️ **So the practical answer to "which should I use" is not that one supersedes the other.** Use an Enformer-class model when the question is *which gene does this variant affect*, because that requires range. Use Sei when the question is *what kind of regulatory element is being disturbed*, because that requires an interpretable coordinate system. **Reaching for Sei on a variant 100 kb from its target gene, or for Enformer to get a regulatory-category label, is using each for the thing it was explicitly not built to do.**

---

## 1. Problem and context (Introduction)

**DeepSEA (2015)** showed that a CNN could predict hundreds of chromatin features from a 1 kb window of sequence and could score a variant by the predicted difference between its two alleles. That established *predictability*. Two problems remained.

**Problem 1 — coverage.** A few hundred profiles capture only a fraction of regulatory diversity: a few cell lines, a handful of marks, a small set of transcription factors. A variant acting through a factor or a cell type outside that panel is invisible.

**Problem 2 — interpretability at scale, which is the harder one.** Scaling the output set does not solve the first problem cleanly, because it creates a second: if a model outputs thousands of correlated tracks, then the difference between the two alleles of a single variant is itself a **thousands-dimensional vector**. Summarising it by "the maximum change in any track" is arbitrary (which track?), noisy (the maximum of many noisy coordinates is biased upward and is usually attained by a noisy one), and uninformative (knowing that H3K4me1 in one particular cell line changed does not say what *kind* of element was affected).

🧮 **The scale of the problem.** With 21,907 outputs and a single variant, there are 21,907 signed numbers to read. If 2,000 of them move, there is no principled way to say whether that constitutes "this variant weakens a distal enhancer" or "this variant strengthens a promoter" — yet that is the only form in which the answer is usable.

Sei addresses the first problem by scaling to 21,907 profiles, and the second by inserting an intermediate, **human-readable layer** between the raw predictions and the interpretation. That layer is the paper's actual contribution.

---

## 2. Inputs → outputs

| | Content |
|---|---|
| **Input** | One-hot DNA, **4,096 bp** × 4 |
| **Direct output** | Predicted probability for each of **21,907 chromatin profiles** (multi-label classification) |
| **Derived layer** | **40 sequence classes**, each with a characteristic direction in profile space, and a per-sequence score for each class |
| **Variant score** | The change in each sequence-class score between the alternative and the reference allele — a short, signed, named vector |
| **Training data** | **ENCODE**, **Roadmap Epigenomics** and **Cistrome**: TF ChIP-seq, histone ChIP-seq, DNase and ATAC across many biosamples |
| **Splits** | Held-out chromosomes, so no test sequence overlaps a training sequence |

⚖️ **Why 4 kb.** Four kilobases is enough to contain a regulatory element together with its immediate context, which is what determines the *character* of that element, and it is small enough to make 21,907 outputs and 30 million tiled predictions affordable. It is far too small to contain an element and the gene it regulates, so Sei deliberately does not attempt the target-gene question — that is Enformer's and AlphaGenome's territory, bought at the cost of resolution, output breadth or compute.

---

## 3. Results 1 — the network

A deep convolutional network with residual connections and dilated layers maps the 4 kb window to the full set of profile probabilities; the loss is a sum of binary cross-entropies over all labels. (The published architecture also includes a spatial-aggregation module; check the Methods before quoting its details.)

**Why multi-task training is essential here, not merely convenient.** An individual chromatin profile is sparse, noisy and often shallow: a single TF ChIP-seq experiment in a single cell line provides few positive examples relative to the genome. Training 21,907 separate models would mean 21,907 under-powered models. Sharing a trunk across all of them means every profile's gradient contributes to the same representation of "what regulatory activity this sequence has", so each individual task is learned from far more effective data than it contributes. The shared representation is also what makes the sequence-class construction possible at all, since the prediction vectors are comparable across profiles only because they come from one model.

🧮 **Worked intuition for why correlated outputs help rather than hurt.** H3K27ac in liver, H3K27ac in heart and DNase in liver are highly correlated across the genome. Predicting all three forces the trunk to represent the common factor (this is an active regulatory element) *and* the differences (it is active in liver, not heart). A single-task model for any one of them would have no pressure to separate the two, which is exactly the structure the sequence classes later exploit.

---

## 4. Results 2 — constructing the sequence classes

This is the step to be able to write out in full.

1. **Tile the genome** into windows — on the order of **30 million sequences**. Note that this samples the whole genome, not only annotated elements, so classes can describe regions no annotation covers.
2. **Predict** the full 21,907-dimensional profile vector for each window. Each genomic position is now represented by the regulatory activity the model attributes to it.
3. **Build a similarity graph** over those prediction vectors and run **Louvain community detection**, which partitions the sequences into communities of similar predicted activity.
4. **Name each community** by inspecting which assays and cell types dominate its members' predictions and where in the genome those members lie. This yields **40 sequence classes** — a vocabulary of regulatory programmes: promoter-like classes, multiple **tissue-specific enhancer** classes, CTCF-cohesin, transcription, Polycomb repression, heterochromatin, and low-signal classes.
5. Each class acquires a **characteristic direction** in the 21,907-dimensional profile space, which is what the variant score later projects onto.

⚖️ **Why cluster predictions rather than data.** Clustering measured data (which is what ChromHMM does) gives classes defined only where measurements exist, and in the cell types measured. Clustering *predictions* gives classes defined **everywhere in the genome**, computable for any sequence including a mutated or personal one, and consistent across the genome rather than depending on which assays happened to be performed where. The price, which is the paper's main caveat, is that the classes describe what the sequence *looks like it should be*, not what is observed.

---

## 5. Results 3 — scoring a variant

Predict the profile vector for the reference sequence and for the alternative sequence, take the difference, and **project that difference onto each sequence class's direction**. The output is a 40-dimensional signed vector: this variant *increases* promoter-like activity and *decreases* a particular tissue-specific enhancer class, for example.

🧮 **Why projection rather than per-track maxima.** The 21,907 coordinates are highly correlated and each carries independent noise. The maximum single-track change selects whichever coordinate happened to be largest, which is disproportionately a noisy one, so the statistic is high-variance and its identity conveys little — a different noise realisation picks a different track. A projection onto a class direction is a **weighted average over the many correlated tracks defining that class**, so the independent noise averages down while the shared signal is preserved; and the result is nameable. It is simultaneously a better estimator and a more useful statement.

---

## 6. Results 4 — GWAS heritability

**Heritability partitioning** asks what fraction of a trait's heritability is attributable to a category of the genome, usually by stratified LD score regression, in which the expected association statistic of each variant is modelled as a function of the LD-weighted annotation it carries; an annotation enriched for a trait's heritability shows a larger coefficient than its genomic share implies.

Conventionally the annotations are *measured* features — accessibility in a tissue, a chromatin state. Sei supplies **sequence classes** instead, with three consequences: the annotation exists genome-wide, including where nothing was measured in the relevant tissue; it is defined consistently rather than depending on assay coverage; and because the classes are named, an enrichment translates directly into "this trait acts through this kind of regulatory programme".

⚖️ The caveats are that the classes inherit the training compendium's cell-type bias, so a trait acting through a programme the compendium does not resolve cannot be assigned to it, and that enrichment is a statement about a category, not evidence about any individual variant.

## 7. Results 5 — disease variants

Pathogenic non-coding variants show characteristic sequence-class shifts, so the class decomposition explains **how** a variant acts rather than only that it is predicted to act — the difference between "this variant has a high score" and "this variant weakens a distal enhancer of the type active in this tissue". That mechanistic framing is what the whole sequence-class layer was built to deliver.

## 8. Discussion — where this sits

The sequence classes constitute a genome annotation comparable in form to ChromHMM-style chromatin states or the ENCODE cCRE registry, but derived purely from sequence. The honest framing, which the Discussion adopts, is that it is **complementary**: a state model is the measurement, the sequence classes are the sequence-intrinsic expectation, and disagreement between them is itself informative, flagging positions where chromatin state is not explained by local sequence.

---

## 9. Limitations

- Sequence classes are produced by **unsupervised clustering of model predictions**, not by experiment, so their number and boundaries depend on the clustering resolution; a different resolution gives a different vocabulary with different names.
- Classes inherit the biases of the training compendium: cell types and assays over-represented in ENCODE, Roadmap and Cistrome dominate which programmes are resolved as separate classes, and poorly sampled tissues may be merged or absent.
- The **4 kb window is local**, so distal regulation and the target-gene question are outside the model; a Sei score says the local regulatory character changes, not that a named gene's expression changes.
- Predicting chromatin profiles is still a **proxy for function**: a predicted change in accessibility is not a measured change in expression, and the training labels are themselves thresholded, pipeline-dependent quantities.
- Trained on the reference genome, so predictions for personal genomes extrapolate, and linkage disequilibrium is not resolved — a high-scoring variant may be in LD with the causal one.
- The clustering is of predictions, so a systematic model error becomes a systematic feature of the vocabulary.

---

## 6. Exam-style questions

**Q1 (2 pts).** What problem do sequence classes solve, and how is a variant scored with them?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A model that predicts almost twenty-two thousand chromatin profiles produces, for a single variant, a difference vector of the same dimension, which is both impossible to read and dominated by whichever individual tracks are noisiest, so summarising it by the largest single-track change is arbitrary. Sei therefore tiles about thirty million sequences across the genome, predicts the full profile vector for each, and clusters these vectors with Louvain community detection into forty sequence classes, each of which corresponds to a recognisable regulatory programme such as a promoter, a tissue-specific enhancer type, CTCF-cohesin binding, Polycomb repression or heterochromatin. A variant is scored by predicting the profiles of the reference and alternative sequences, taking the difference, and projecting that difference onto each sequence-class direction, which averages over the many correlated tracks defining the class and yields a short, signed and interpretable summary of which regulatory programmes the variant strengthens or weakens.

**Grading keywords:** thousands of correlated outputs are uninterpretable and noisy (0.75); clustering of predictions over tiled genome into 40 named classes (0.75); alt − ref difference projected onto class directions (0.5).

</details>

**Q2 (1.5 pts).** Give one reason to be cautious about treating the 40 sequence classes as biological ground truth.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The classes are not measured entities but clusters of the model's own predictions, so their number and their boundaries are a consequence of the clustering algorithm and its resolution parameter rather than of biology, and running the procedure with a different resolution would yield a different vocabulary with different names. They also inherit the composition of the training compendium, so cell types and assays that are heavily represented in ENCODE and Roadmap shape which programmes are resolved as separate classes, while poorly sampled tissues may be merged into broader classes or missing altogether. A sound use of them is as an interpretable coordinate system for comparing variants, not as a claim that the genome contains exactly forty regulatory programmes.

**Grading keywords:** clusters of predictions, resolution-dependent (0.75); training-compendium bias (0.5); appropriate interpretation (0.25).

</details>

**Q3.** How does Sei differ from DeepSEA, and what did each contribute?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** DeepSEA, published in 2015, established the paradigm: a convolutional network taking a one-kilobase window of one-hot DNA and predicting several hundred chromatin features as a multi-label classification, with variants scored by the predicted difference between the reference and alternative alleles. Its contribution was to show that chromatin state is predictable from local sequence at all and that the prediction can be used to prioritise non-coding variants. Sei scales the same idea in two directions. Quantitatively it increases the output set to twenty-one thousand nine hundred and seven profiles drawn from ENCODE, Roadmap and Cistrome and widens the window to about four kilobases, which covers far more of the diversity of regulatory assays and cell types. Qualitatively, and more importantly, it addresses the interpretability problem that scaling creates, since a difference vector of twenty-two thousand correlated dimensions cannot be read by a human and is dominated by whichever tracks are noisiest; the forty sequence classes provide an intermediate, named layer between raw predictions and interpretation. The lesson generalises: scaling the number of outputs creates an interpretation problem that must itself be solved, and simply reporting the largest single-track change is not a solution.

**Grading keywords:** DeepSEA, 1 kb window, hundreds of features, multi-label, allele-difference scoring, established predictability (0.75); Sei scales to 21,907 profiles over 4 kb from three compendia (0.5); the real contribution is the interpretability layer created by that scaling (0.75); the generalisable lesson (0.25).

</details>

**Q4.** Why project the difference vector onto class directions rather than take the maximum per-track change?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The twenty-two thousand predicted profiles are highly correlated, because many of them are the same assay in related cell types or different assays reporting the same underlying state, so the difference vector between two alleles contains a great deal of redundancy together with independent noise in each coordinate. Taking the maximum single-track change selects whichever coordinate happens to have the largest value, which is disproportionately likely to be a noisy one, so the statistic is both high-variance and arbitrary: a different noise realisation picks a different track and the chosen track's identity conveys little. Projecting the difference onto the characteristic direction of a sequence class instead forms a weighted average over the many correlated tracks that define that class, which averages the independent noise down while preserving the shared signal, and simultaneously returns something nameable, namely the amount by which the variant shifts a recognisable regulatory programme. The output is therefore short, signed and interpretable, for example stating that a variant increases promoter-like activity while decreasing a particular tissue-specific enhancer class, which is both a statistically better estimator and a biologically more useful statement than a maximum over noisy coordinates.

**Grading keywords:** outputs are highly correlated with independent per-coordinate noise (0.5); the maximum selects a noisy coordinate, so it is high-variance and arbitrary (0.75); projection averages correlated tracks, reducing noise while preserving signal (0.75); the result is short, signed and nameable, with an example (0.5).

</details>

**Q5.** How are the sequence classes constructed, step by step?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** First the genome is tiled into windows, on the order of thirty million sequences, giving a sample of sequence contexts spanning the whole genome rather than only annotated elements. Second the trained network predicts the full twenty-one thousand nine hundred and seven dimensional profile vector for each of those sequences, so each genomic window is represented by the regulatory activity the model attributes to it. Third a similarity graph is built over those prediction vectors and Louvain community detection is run on it, which partitions the sequences into communities of similar predicted activity. Fourth each community is designated a sequence class and named by inspecting which assays and cell types dominate its members' predictions and where in the genome those members lie, which yields the forty named programmes such as promoter-like, several tissue-specific enhancer classes, CTCF-cohesin, transcription, Polycomb repression and heterochromatin. Each class also acquires a characteristic direction in profile space, which is what makes the projection step possible. It is worth noting that the clustering is of the model's predictions and not of measured data, which is the source of the main caveat about the classes.

**Grading keywords:** tile the genome into ~30 M windows (0.5); predict the full profile vector for each (0.5); similarity graph plus Louvain community detection (0.5); name the communities by dominant assays, cell types and genomic location, giving 40 classes with characteristic directions (0.75); the clustering is of predictions, not data (0.25).

</details>

**Q6.** What is GWAS heritability partitioning and what does Sei add to it?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Heritability partitioning asks what fraction of a trait's heritability is attributable to variants lying in a given category of the genome, typically by a stratified linkage-disequilibrium score regression in which the expected association statistic of each variant is modelled as a function of how much linkage-disequilibrium-weighted annotation it carries, so that an annotation enriched for a trait's heritability shows a larger coefficient than its genomic share would imply. Conventionally the annotations are measured features such as accessibility in a particular tissue or a chromatin state from a state model. Sei's addition is that the annotation can be a sequence class, that is a programme defined purely from predicted activity, which has three consequences: the annotation is available genome-wide including for regions with no measurement in the relevant tissue, it is defined consistently across the genome rather than depending on which assays happened to be performed where, and because each class is named, an enrichment translates directly into a statement that the trait acts through a particular kind of regulatory programme. The caveats are that the classes inherit the training compendium's cell-type bias, so enrichment can only be detected for programmes the compendium resolves, and that an enrichment is a statistical statement about a category rather than evidence about any individual variant.

**Grading keywords:** definition of partitioning via stratified LD score regression and what enrichment means (0.75); conventionally measured annotations, Sei supplies predicted sequence classes instead (0.5); consequences, genome-wide availability, consistency, and nameable programmes (0.75); caveats, compendium bias and category-level inference (0.5).

</details>

**Q7.** Why is a 4 kb window a serious restriction, and what cannot be answered within it?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Four kilobases is enough to contain a promoter with its immediate context, or an enhancer with its flanks, so the model can characterise what kind of element a sequence is and how a variant changes that element's predicted activity, which is exactly what the sequence-class scoring exploits. It is far too small, however, to contain an element together with the gene it regulates, since enhancers commonly act over tens to hundreds of kilobases, so the model cannot answer which gene a variant affects, cannot represent the insulation that determines whether an enhancer and a promoter are in the same domain, and cannot capture any effect that depends on the arrangement of several elements across a locus. In consequence a Sei variant score says that the local regulatory character of a position changes, not that any particular gene's expression changes, and interpreting it requires an external enhancer-gene link, with all the caveats attached to those. The design is nevertheless a deliberate trade: a small window makes it affordable to predict twenty-two thousand profiles and to tile thirty million sequences, which is what the sequence-class construction requires, and a model with megabase context such as Enformer or AlphaGenome buys the distal question at the cost of resolution, breadth of outputs or compute.

**Grading keywords:** 4 kb contains an element with context, which suffices for local character and variant effect on that element (0.5); too small to contain the regulated gene, insulation or multi-element arrangement, so target-gene questions are outside it (0.75); the score is about local regulatory character, needing external gene links (0.5); the trade is what makes 22,000 outputs and 30 M tiles affordable (0.5).

</details>

**Q8.** How does the sequence-class annotation compare with ChromHMM states?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Both produce a segmentation of the genome into a modest number of named regulatory categories, and the categories resemble each other, covering promoters, enhancers, transcription, Polycomb repression and heterochromatin, but they are derived from different objects. ChromHMM fits a hidden Markov model to measured histone-mark data in a particular biosample, so its states are defined by combinations of observed marks and its annotation is specific to the sample measured, which means it requires those measurements and cannot be produced where they are absent; its state at a position is evidence about that position in that cell type. Sei's classes are clusters of predicted activity from sequence, so they are available everywhere in the genome without any measurement, are defined consistently across the genome, and can be computed for a mutated or personal sequence, which a state model cannot; but they describe what the sequence looks like it should be rather than what is observed, so they will be wrong wherever actual chromatin state departs from the sequence's typical behaviour, which includes imprinted and epigenetically silenced regions and, more generally, any cell-type-specific deviation. The two are therefore complementary, with the state model being the measurement and the sequence classes being the sequence-intrinsic expectation, and disagreement between them is itself informative, flagging positions where chromatin state is not explained by local sequence.

**Grading keywords:** both give named segmentations with similar category names (0.5); ChromHMM fits measured marks per biosample, needs data, is sample-specific evidence (0.75); Sei's classes come from predictions, need no data, work on mutated sequence, but describe expectation not observation (0.75); complementary, and disagreement flags sequence-unexplained state (0.5).

</details>

**Q9.** Design a test of whether the sequence classes are robust rather than artefacts of the clustering.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The concern is that the number and boundaries of the classes follow from the clustering procedure rather than from biology, so the test must vary the procedure and see what survives. I would rerun the community detection across a range of resolution parameters and with alternative algorithms and graph constructions, including different numbers of neighbours and similarity measures, and quantify which classes are recovered consistently, for instance by the overlap of their member sequences across runs, reporting a stability score per class; classes that persist across procedures are worth naming, while those that appear only at one resolution should be treated as subdivisions of convenience. I would repeat the construction on subsamples of the tiled sequences and with models trained under different random seeds, since a class that depends on one particular fit of the network is a property of that fit. External validation matters more than internal stability, so I would ask whether each class corresponds to something independently defined, for instance whether its members are enriched for the corresponding ChromHMM states, for ENCODE cCRE classes, for measured activity in reporter assays, or for conservation, since agreement with an annotation derived from measurement rather than from the model is evidence the class is real. I would then test whether the classes do work that a cruder vocabulary cannot, by comparing variant scoring and heritability partitioning under the forty classes against a deliberately coarser and a deliberately finer vocabulary, since the justification for forty is that it is useful. Finally, since the classes inherit the compendium, I would check which classes depend on heavily represented cell types by reconstructing them after down-weighting those assays, and report that dependence explicitly.

**Grading keywords:** sweep resolution, algorithms and graph construction, scoring per-class stability by member overlap (0.75); repeat across subsamples and model seeds (0.5); external validation against ChromHMM, cCREs, reporter activity or conservation, as measurement-derived evidence (0.75); compare utility against coarser and finer vocabularies, since usefulness is the justification (0.5); test dependence on over-represented assays and report it (0.25).

</details>

**Q10.** What problem is Sei actually solving, and why was DeepSEA's output not enough?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The underlying task is non-coding variant interpretation: a genome-wide association study points at a locus whose lead variant is almost always non-coding, and one wants to know what that variant does, to which saying it falls in an enhancer is not an answer because it specifies neither the cell type, nor the direction of the effect, nor its magnitude. DeepSEA established the paradigm that solves half of this, predicting a large panel of measured chromatin profiles from sequence and scoring a variant by the difference between the prediction for the reference allele and for the alternative allele, which is two forward passes and a subtraction. What it left unsolved is what to do with the resulting vector of thousands of numbers. The entries are heavily correlated, because the track panel contains many profiles of the same mark across related biosamples, so counting how many tracks changed measures assay redundancy rather than biology. The entries carry no aggregate direction of meaning, since a change in an acetylation track could reflect enhancer gain or loss depending on context and the per-track signs do not combine into a statement. Taking the maximum across tracks is fragile because a single noisy track determines the score. And the vectors are not comparable between variants acting in different tissues. Sei's contribution is a change of coordinates: rather than reporting the difference in the roughly twenty-two-thousand-dimensional track space, it defines forty interpretable directions, the sequence classes, obtained by clustering genomic sequences in predicted-profile space, and reports the variant's effect as a projection onto each. The output is then a sentence a biologist can act on, such as that the variant shifts the sequence away from an enhancer-like class toward a quiescent one.

**Grading keywords:** the task is non-coding variant interpretation, and "it is in an enhancer" specifies neither cell type, direction nor magnitude (0.75); DeepSEA's paradigm, two forward passes and a difference across predicted profiles (0.75); the four problems with the raw vector, correlation and redundancy, no aggregate direction, fragile maximum, incomparability (0.75); Sei's answer is a change of coordinates into 40 class directions obtained by clustering (0.75); the output becomes an actionable statement about regulatory category (0.5).

</details>

**Q11.** Place Sei against Enformer, Borzoi and AlphaGenome.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The field advanced along two largely independent axes, range and interpretability, and these models sit at opposite corners. DeepSEA started with roughly a kilobase of context and an uninterpretable difference vector. Enformer pushed range to around two hundred kilobases using attention so that distal enhancers can reach a promoter, which made expression prediction feasible, but its output remains a set of indexed tracks with no interpretable class layer. Borzoi extended the output to RNA coverage over roughly half a megabase, bringing splicing and polyadenylation within reach, while keeping the same output-indexing design. AlphaGenome extended range to about a megabase with base-pair resolution across many modalities, and AlphaGenome 2 additionally supplies the cellular condition as a joint input rather than indexing contexts in the output, which is the key conceptual step, but interpretability of what a prediction means is still unsolved in that line. Sei went the other way: it kept the local four-kilobase window that DeepSEA-class models had and invested in interpretability, defining forty sequence classes as directions in profile space so that a variant's effect becomes a statement about regulatory category. The examinable conclusion is that neither line solved the other's problem and no model has both a megabase of context and a forty-class readout, so the choice is task-dependent rather than a matter of one superseding the other. If the question is which gene a variant affects, range is required and an Enformer-class model is appropriate, since the target may be far away. If the question is what kind of regulatory element is being disturbed, an interpretable coordinate system is required and Sei is appropriate. Using Sei on a variant a hundred kilobases from its target, or Enformer to obtain a category label, is using each for what it was explicitly not built to do.

**Grading keywords:** identifies the two independent axes, range and interpretability (0.75); Enformer's ~200 kb attention range with no class layer; Borzoi's RNA-level output; AlphaGenome's megabase and base resolution with AG2's condition-as-input (0.75); Sei kept DeepSEA-era range and invested in interpretability via 40 class directions (0.75); no model has both, so the choice is task-dependent (0.5); gives the which-gene versus which-element decision rule (0.5).

</details>

**Q12.** How would you validate a Sei variant prediction experimentally, and what is the ascertainment trap?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The prediction is that a specific allele change shifts a sequence's regulatory character, so the validation must measure regulatory activity for both alleles, and the appropriate assay is a massively parallel reporter assay in which the reference and alternative sequences are synthesised, cloned upstream of a reporter and assayed in the relevant cell type, giving a quantitative, allele-resolved activity difference. Saturation mutagenesis of the element extends this to every possible variant in the window, which is far more informative because it yields a complete map against which the model's predictions can be correlated across the whole sequence rather than at one position. The ascertainment trap is that variant sets assembled from the literature or from clinical databases consist of variants that were noticed, and they were noticed by rules or tools that resemble what is now being evaluated, typically proximity to a known regulatory element or a prior computational score. Evaluating on such a set therefore measures agreement with the procedure that selected it, inflates apparent performance because the easy cases dominate, and estimates performance on the interesting cases, those nobody flagged, from very few examples. There is a second confound in such sets: known regulatory variants cluster in well-studied genes and loci, so gene-level or locus-level features correlate with the label and a model can score well by recognising the locus rather than the variant's effect. The remedy in both cases is unbiased experimental measurement, since a reporter assay measures every variant in a window whether or not anyone suspected it. A further caution specific to reporter assays is that they test a sequence out of its genomic context, so a sequence active in a plasmid may be inert in chromatin, which is why the strongest validation combines a reporter result with an endogenous perturbation such as CRISPR interference at the element.

**Grading keywords:** MPRA with both alleles in the relevant cell type as the direct test, and saturation mutagenesis for a complete map (0.75); ascertainment means variants were selected by rules resembling the model, so evaluation measures agreement with selection (0.75); easy cases dominate and hard-class estimates rest on few examples (0.5); locus-level confounding from well-studied genes (0.5); unbiased assays as the remedy, with the out-of-context caveat and endogenous CRISPRi as the complement (0.75).

</details>

**Q13.** Forty classes instead of ~21,907 tracks: what is lost, what is gained, and when is each right?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** What is gained is interpretability and comparability. Forty labelled directions give an answer in words rather than a vector, make two variants comparable even when they act in different tissues because both are expressed in the same coordinate system, and reduce the influence of any single noisy track since a projection averages over the many tracks that define a class. The reduction also provides a natural unit for aggregate analyses such as partitioning heritability by regulatory category, which would be unwieldy over thousands of correlated tracks. What is lost is resolution in exactly the dimension that biology often cares about: a class is defined by a characteristic combination of marks across biosamples, so a variant whose effect is confined to one cell type is projected onto a class shared by many, and its tissue specificity is diluted or erased. Effects that are real but do not align with any class direction appear as small projections on several classes and may be missed, and the class set is fixed, so a regulatory category not represented in the clustering has no direction to be projected onto, which is the closed-vocabulary problem that recurs across the course. The decision rule follows. Use the class representation when the question is categorical and comparative, for instance which regulatory category a variant disturbs, whether a set of GWAS variants is enriched in a category, or when comparing variants across studies. Use the raw track predictions when the question is specific, for instance whether this variant affects accessibility in this particular cell type, because that is precisely the information the projection discards. In practice both should be reported, since a projection with no supporting track-level detail cannot be checked and a track vector with no projection cannot be interpreted.

**Grading keywords:** gains, interpretability in words, cross-variant comparability in one coordinate system, noise averaging, a unit for heritability partitioning (0.75); loses tissue specificity, since classes span biosamples and dilute cell-type-confined effects (0.75); effects off the class directions are missed, and the fixed class set is a closed vocabulary (0.75); the decision rule, categorical and comparative questions versus specific cell-type questions (0.5); report both, since each is uncheckable or uninterpretable alone (0.25).

</details>

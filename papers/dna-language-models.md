# DNA Language Models: HyenaDNA, Nucleotide Transformer, Caduceus, Evo 2

**Papers:** Ji *et al.*, **DNABERT** (2021) and Zhou *et al.*, **DNABERT-2** (2023) · Dalla-Torre *et al.*, **Nucleotide Transformer** (2023; v2, v3) · Nguyen *et al.*, **HyenaDNA** (2023) · Schiff *et al.*, **Caduceus: bi-directional equivariant long-range DNA sequence modeling** ([arXiv:2403.03234](https://arxiv.org/abs/2403.03234), 2024) · Brixi *et al.*, **"Genome modelling and design across all domains of life with Evo 2"**, *Nature* (2026) [doi:10.1038/s41586-026-10176-5](https://doi.org/10.1038/s41586-026-10176-5) · also GROVER, GPN. **Benchmarks:** "Benchmarking DNA foundation models for genomic and genetic tasks" (*Nature Communications*-family, 2025) and "Benchmarking DNA foundation models for zero-shot variant effect prediction shows the importance of context, training, and architecture" (*Genome Biology*, 2026).
**Lecture link:** L4 / L7–L8 — the **self-supervised** branch of sequence modelling, the alternative to the supervised line on [the lineage page](papers/seq2func-lineage.md). Compare [AlphaGenome](papers/alphagenome.md) (supervised, multi-modal), [Cerberus](papers/cerberus.md) (also uses Mamba-2, but supervised), [Geneformer](papers/geneformer.md) / [scGPT](papers/scgpt.md) (the single-cell analogue), [scFM zero-shot evaluation](papers/scfm-zeroshot.md) (the same critique, one domain over).
**Keywords:** genomic language model, self-supervised, masked language modelling, next-token prediction, likelihood, zero-shot variant effect, DNABERT-2, Nucleotide Transformer, NTv3, HyenaDNA, Hyena operator, Caduceus, Mamba, reverse-complement equivariance, Evo 2, StripedHyena, multi-species training, context length, embeddings as features, fine-tuning, benchmark fairness

**Full page:** [Evo 2](papers/evo2.md) — the largest model of this family, covered in detail.


**Recent (2025–26):** [Decima](papers/decima.md), [GET](papers/get.md).


> **TL;DR.** The supervised line (Basenji → AlphaGenome) learns from **measured assays**, so it needs labels and is confined to the assays and cell types someone measured. DNA language models learn from **sequence alone** by masked or next-token prediction, so they can consume essentially unlimited DNA across species and produce (a) **embeddings** to use as features and (b) **likelihoods**, from which a variant can be scored zero-shot as the change in likelihood when the allele is substituted. The architectures diverge on how they escape attention's quadratic cost — **Hyena** operators (HyenaDNA, Evo), **Mamba/SSM** (Caduceus), or staying with transformers at modest context (DNABERT, Nucleotide Transformer). The honest summary from independent benchmarks is that **multi-species, masked-objective models with real context do best on variant effects, while human-only or next-token models — DNABERT, HyenaDNA, Evo 2 — show limited contextual awareness**; and that for regulatory read-outs, supervised seq2func models still win.

> **🧭 EXAM USE.** Three things. (1) **Why self-supervision is attractive and what it costs**: no labels needed, but the objective is a likelihood rather than a measurement, so nothing forces the representation to encode what you want — the same critique as the [single-cell foundation models](papers/scfm-zeroshot.md). (2) **The three architectural answers to quadratic attention** and which model uses which. (3) **Why masked beats next-token for variant effects** — an exam-grade mechanistic argument.

---

## 1. The idea, and why it is not obviously a good one

A supervised sequence-to-function model is trained to predict an **experiment**: this window of DNA produces this much ATAC signal in this cell type. That is a strong training signal, but it requires the experiment to have been done, which caps what the model can cover and makes labelled data the bottleneck.

A **DNA language model** instead trains on sequence only, by one of two objectives:

| Objective | Mechanism | Models |
|---|---|---|
| **Masked language modelling** | Mask some tokens, predict them from both sides | DNABERT, DNABERT-2, Nucleotide Transformer, Caduceus-Ph, GROVER |
| **Next-token prediction** | Predict each token from its predecessors | HyenaDNA, Evo, Evo 2 |

Either way, no labels are needed, so training can use whole genomes across many species. The outputs used downstream are **embeddings** (fed to a classifier or regressor) and **likelihoods** (used directly).

🧮 **Zero-shot variant scoring from a likelihood.** Compute the model's likelihood of the reference sequence and of the alternative sequence and take the difference. The reasoning is evolutionary: a model trained on many genomes assigns high likelihood to sequence patterns that recur across evolution, so a substitution that sharply lowers the likelihood is one evolution appears to have avoided, which is a proxy for being deleterious. **No functional measurement is involved at any point** — which is the method's great attraction and its central weakness.

⚖️ **Why the attraction is real.** It needs no assay, so it covers the entire genome and any species; it gives a single score comparable across variant classes, coding and non-coding; and because it is a likelihood it has a principled interpretation rather than being an arbitrary network output. <cite index="121-1">Evo 2 is reported as an effective zero-shot predictor across diverse types of functional human variants, scoring both coding and non-coding variants by the change in likelihood after introducing single- or multi-nucleotide mutations.</cite>

⚖️ **Why it is not obviously enough.** <cite index="121-1">Genomic language models had previously struggled with eukaryotic variant effect prediction, lagging considerably behind species-specific models that use multiple sequence alignments.</cite> The deeper problem is the one the single-cell foundation-model critique makes: the pretraining objective is a likelihood, not a measurement, so **nothing forces the representation to encode regulatory function**. A model can predict masked nucleotides excellently by learning repeat structure, GC content and codon usage while knowing little about enhancers.

---

## 2. The three architectural answers to quadratic cost

The same constraint that shapes the supervised line shapes this one: self-attention costs $O(N^2)$, and at single-nucleotide resolution $N$ is the whole window.

| Family | Mechanism | Context | Trade-off |
|---|---|---|---|
| **Transformer** (DNABERT, DNABERT-2, Nucleotide Transformer) | Standard attention, often on **k-mer or BPE tokens** rather than single bases | <cite index="119-1">Restricted by quadratic scaling, with maximum context sizes of roughly 12,000 bp</cite> | Mature and well understood; tokenisation beyond single bases loses nucleotide resolution, and context is short |
| **Hyena** (HyenaDNA, Evo, Evo 2) | Long implicit convolutions replacing attention; <cite index="122-1">trained with next-token prediction, processing long sequences at single-nucleotide resolution</cite> | <cite index="122-1">HyenaDNA pretrained on the human genome with context up to a million tokens; Evo uses StripedHyena, hybridising attention and Hyena operators, at 131k tokens</cite> | Enormous context at single-base resolution; but a next-token objective is directional |
| **State space / Mamba** (Caduceus) | <cite index="124-1">Based on the Mamba operator</cite>, bidirectional and **reverse-complement equivariant** | 131k | <cite index="124-1">Surpassed Nucleotide Transformer v2 on non-coding variant effect prediction using 7.7 M parameters against NT's 500 M</cite> |

🧮 **Caduceus is the one to understand, because it makes two *principled* choices rather than just a scaling choice.**

**(a) Bidirectional.** A recurrence or a causal convolution is directional, which suits language because the task is to predict the next word. DNA regulation has no reading direction — an element upstream and one downstream act alike — so a unidirectional model cannot use the sequence on one side of each position. This is exactly the argument [Cerberus](papers/cerberus.md) makes for Hydra, and it is why next-token models are structurally handicapped for variant effects.

**(b) Reverse-complement equivariant.** A binding site is a property of double-stranded DNA, and which strand the reference records is arbitrary, so the model's output should be equivariant under reverse-complementation. Building this in rather than learning it halves the data required per motif and guarantees that a sequence and its reverse complement give consistent answers. **The 7.7 M versus 500 M parameter comparison is the payoff**: correct inductive biases substitute for scale, which is the same lesson as [ASAP](papers/asap.md)'s input stem and Akita's output symmetrisation.

---

## 3. What the independent benchmarks found

A 2026 *Genome Biology* benchmark of zero-shot variant effect prediction reaches a conclusion that is the most quotable result in this area:

> <cite index="123-1">Models exhibit superior discriminative power across variant categories, especially when aggregating zero-shot scores over multiple surrounding tokens. Conversely, models trained solely on human sequences or relying on a next-token prediction objective, such as DNABERT, HyenaDNA, and Evo 2, exhibit limited contextual awareness and a reduced ability to differentiate variant effects.</cite>

🧮 **Why that result is mechanistically unsurprising, and how to argue it.**

| Factor | Why it matters |
|---|---|
| **Multi-species training** | The signal a likelihood model exploits *is* evolutionary constraint, and constraint is only visible across species. A human-only model sees one genome, so it learns what human sequence looks like rather than what is conserved — it has no comparative information to encode |
| **Masked versus next-token** | A masked objective predicts a position from context on **both sides**, which is what a variant's effect depends on; a next-token objective only ever sees the left context, so the representation at a position is blind to everything downstream |
| **Aggregating over surrounding tokens** | A variant changes not only the likelihood of the mutated base but of its neighbours, since it alters their context; summing over a window therefore captures the perturbation's footprint rather than a single point estimate, and recovers signal a per-base score throws away |

⚖️ **The benchmark-comparability problem is itself a theme.** A 2026 paper titled <cite index="125-1">"GENEB: Why Genomic Models Are Hard to Compare"</cite> exists for a reason: models differ in tokenisation, context length, training corpus, species coverage, objective and how zero-shot scores are aggregated, so any ranking partly measures those choices rather than the models. A fair comparison must fix the score-aggregation scheme, the evaluation variants and the negative-selection procedure across all arms — the same demand [Cerberus](papers/cerberus.md)'s matched negatives and [ASAP](papers/asap.md)'s fixed stem make.

---

## 4. How this branch relates to the supervised one

| | Supervised seq2func (AlphaGenome, Borzoi) | DNA language model |
|---|---|---|
| **Trained on** | Measured assays | Sequence alone |
| **Needs labels** | Yes — caps coverage | No |
| **Output** | Predicted assay tracks per cell type | Embeddings and likelihoods |
| **Cell-type specificity** | Yes, for trained cell types | **None** — a likelihood has no cell type |
| **Variant scoring** | Difference in predicted function | Difference in likelihood |
| **Best at** | Regulatory read-outs in known cell types | Conservation-like, cell-type-agnostic pathogenicity; coding variants |

⚖️ **The decisive structural difference.** A likelihood model cannot be cell-type-specific, because sequence likelihood is a property of the sequence and nothing in it names a cell. So the two branches are not competitors on the same task: ask "does this variant disrupt something evolution protects?" and a language model answers; ask "does this variant reduce this gene's expression in hepatocytes?" and only a supervised model can. AlphaGenome's own architecture-options table makes exactly this point, noting that such models are <cite index="122-1">trained on likelihoods rather than assays</cite>, so their zero-shot regulatory variant effects are weaker than supervised predictions.

🧮 **The obvious synthesis, and why it is the research direction.** Use the language model as a **pretrained representation** and fine-tune it on assays — which is what [Chiron3D](papers/chiron3d.md) does with DNA foundation-model embeddings, and what NTv3 does by post-training on functional genomic tracks. That combines unlimited unlabelled sequence with the supervision that ties a representation to function, and it is the same pattern as [Scooby-2](papers/scooby2.md) fine-tuning a decoder on a frozen AlphaGenome backbone.

---

## 5. Limitations

- **No cell-type specificity** by construction (§4).
- **Likelihood is a proxy for constraint, not for function**: a variant may lower likelihood because it is in a repeat or an unusual composition context rather than because it is deleterious; and a functionally important but recently evolved element has no conservation signal.
- **Human-only and next-token models underperform** on variant effects (§3).
- **Tokenisation choices** (k-mers, BPE) in the transformer family discard nucleotide resolution, which matters because a variant is a single base.
- **Benchmarks are hard to compare**: tokenisation, context, corpus, objective and score aggregation all vary, and rankings partly reflect those.
- **Evaluation leakage** is a live risk, since pretraining corpora are large, often undocumented at study level, and may overlap evaluation regions — precisely the issue the [zero-shot scFM evaluation](papers/scfm-zeroshot.md) exposed for single-cell models.
- **Enormous compute** for the largest models, with the usual consequence that controlled ablations separating scale from objective are rarely run.
- The **long-context claim** needs the same scepticism [Karollus](papers/karollus-enhancers.md) applied to Enformer: a million-token context is nominal, and whether the model uses it requires a distance-resolved test.

---

## 6. Exam-style questions

**Q1.** What do DNA language models learn from, and how is a variant scored zero-shot?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** They learn from sequence alone, with no labels, by one of two self-supervised objectives: masked language modelling, in which some tokens are hidden and predicted from the surrounding context on both sides, as in DNABERT, DNABERT-2, the Nucleotide Transformer and Caduceus-Ph; or next-token prediction, in which each token is predicted from its predecessors, as in HyenaDNA, Evo and Evo 2. Because no experiment is required they can be trained on whole genomes across many species. A variant is scored zero-shot by computing the model's likelihood for the reference sequence and for the sequence carrying the alternative allele and taking the difference, the reasoning being evolutionary: a model trained on many genomes assigns high likelihood to patterns that recur across evolution, so a substitution that sharply lowers the likelihood is one evolution appears to have avoided, which serves as a proxy for deleteriousness. The crucial feature of this procedure, which is both its attraction and its weakness, is that no functional measurement enters at any point.

**Grading keywords:** sequence only, no labels, with masked versus next-token objectives and which models use each (0.75); unlimited multi-species training follows (0.25); likelihood difference between reference and alternative (0.5); the evolutionary-constraint rationale (0.5); no functional measurement is involved (0.25).

</details>

**Q2.** Name the three architectural answers to attention's quadratic cost in this branch.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The first is to keep standard attention but limit the context and often to tokenise beyond single bases, using k-mers or byte-pair encoding, which is what DNABERT, DNABERT-2 and the Nucleotide Transformer do; these models are restricted by quadratic scaling to maximum contexts of roughly twelve thousand base pairs, and their tokenisation sacrifices nucleotide resolution, which matters because a variant is a single base. The second is to replace attention with long implicit convolutions, the Hyena operator, which HyenaDNA uses with a next-token objective at single-nucleotide resolution and a context of up to a million tokens, and which Evo extends through StripedHyena, a hybrid of attention and Hyena operators at one hundred and thirty-one thousand tokens. The third is to use a state-space model, which Caduceus does with the Mamba operator, also at one hundred and thirty-one thousand tokens; this is the same family of solution that Cerberus applies on the supervised side with its bidirectional Hydra blocks, and in both cases the attraction is linear rather than quadratic scaling in sequence length.

**Grading keywords:** transformers with limited context and coarse tokenisation, ~12 kb maximum, losing nucleotide resolution (0.75); Hyena long implicit convolutions, HyenaDNA to a million tokens, Evo's StripedHyena hybrid at 131k (0.75); Mamba state-space in Caduceus at 131k, with the Cerberus parallel (0.5).

</details>

**Q3.** Explain Caduceus's two principled design choices and why the parameter comparison matters.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The first is bidirectionality. A causal convolution or a recurrence is inherently directional, which suits natural language because the task is to predict the next word from its predecessors, but DNA regulation has no reading direction, since an element upstream of a gene and one downstream act in the same way; a unidirectional model therefore cannot use the sequence on one side of each position, which is a structural handicap for variant effect prediction and is exactly the argument Cerberus makes for its bidirectional Hydra blocks. The second is reverse-complement equivariance. A binding site is a property of the double-stranded molecule and which strand the reference genome records is arbitrary, so the model's output ought to be equivariant under reverse-complementation; building that in rather than learning it halves the data needed per motif and guarantees that a sequence and its reverse complement receive consistent predictions, whereas a model without the constraint must learn every motif twice and will still only approximate the symmetry. The parameter comparison is the payoff and the reason to teach the paper: Caduceus surpassed Nucleotide Transformer version two on non-coding variant effect prediction with seven point seven million parameters against five hundred million, which demonstrates that correct inductive biases substitute for scale, the same lesson as ASAP's input stem and Akita's output symmetrisation.

**Grading keywords:** bidirectionality, because regulation has no reading direction and a directional model loses one side, as in Cerberus (0.75); reverse-complement equivariance, because the recorded strand is arbitrary, halving data per motif and guaranteeing consistency (0.75); 7.7 M beating 500 M shows inductive bias substituting for scale, with the ASAP and Akita parallels (0.75).

</details>

**Q4.** Why do multi-species, masked-objective models outperform human-only, next-token models on variant effects?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** There are two independent reasons and they compound. First, the signal that a likelihood-based variant score exploits is evolutionary constraint, and constraint is only visible by comparison across species: a model trained on the human genome alone sees a single sequence and therefore learns what human DNA looks like rather than what is conserved, so it has no comparative information to encode and its likelihood reflects composition and repeat structure more than functional importance. Second, a masked objective predicts a position from context on both sides, which is what a variant's effect actually depends on, whereas a next-token objective only ever conditions on the left context, so the model's representation at any position is blind to everything downstream of it. The benchmark finding follows directly, namely that models trained solely on human sequences or using next-token prediction, such as DNABERT, HyenaDNA and Evo 2, show limited contextual awareness and reduced ability to differentiate variant effects. A third, more practical finding worth adding is that aggregating zero-shot scores over several surrounding tokens improves discrimination, because a variant changes the likelihood of its neighbours as well as its own by altering their context, so summing over a window captures the perturbation's footprint rather than a single point estimate.

**Grading keywords:** constraint is only visible across species, so a human-only model learns composition rather than conservation (0.75); masked objectives see both sides while next-token sees only the left context (0.75); states the benchmark conclusion naming the models (0.5); aggregation over surrounding tokens captures the footprint (0.5).

</details>

**Q5.** Why can a DNA language model never be cell-type-specific?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because what it computes is the likelihood of a sequence, and a sequence likelihood is a property of the sequence itself: nothing in the input names a cell type and nothing in the objective distinguishes one. The genome is essentially identical in every cell of an organism, so a function of sequence alone can only produce one value per locus, and a self-supervised objective provides no mechanism for conditioning that value on a cellular context, unlike a supervised model which at least has per-cell-type output heads or, in AlphaGenome 2's case, an explicit cell-state input. The consequence is that the two branches answer different questions rather than competing on the same one: a language model can answer whether a variant disrupts something evolution appears to protect, which is a cell-type-agnostic, conservation-like statement, whereas only a supervised model can answer whether a variant reduces a particular gene's expression in a particular cell type. This is also why the natural synthesis is to use the language model as a pretrained representation and fine-tune it on measured assays, which is what Chiron3D does with DNA foundation-model embeddings and what NTv3 does by post-training on functional genomic tracks, since that combines unlimited unlabelled sequence with the supervision that ties a representation to function.

**Grading keywords:** a likelihood is a property of the sequence, which is identical across cells, and nothing names a cell type (0.75); no conditioning mechanism, unlike heads or AlphaGenome 2's state input (0.5); the two branches answer different questions, with examples of each (0.75); the synthesis via fine-tuning, citing Chiron3D and NTv3 (0.5).

</details>

**Q6.** What is the parallel with the single-cell foundation-model critique?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The structure of the concern is identical. In both cases a model is pretrained with a self-supervised objective on a very large corpus, and the hope is that the resulting representation will be generally useful; but because the objective is reconstruction or likelihood rather than the downstream task, nothing guarantees that the representation encodes what the task needs. For single-cell models, Kedzierska and colleagues showed that frozen scGPT and Geneformer embeddings were often beaten by simply selecting two thousand highly variable genes, that scVI and Harmony beat them on batch metrics for several datasets, and that scaling the corpus did not help, with scGPT-human slightly underperforming scGPT-blood. For DNA language models the corresponding finding is that genomic language models previously lagged behind species-specific alignment-based methods on eukaryotic variant effect prediction, and that human-only or next-token models show limited contextual awareness. The same three remedies apply in both domains: document pretraining corpora at study level and verify that evaluation data are absent from them, always include cheap baselines such as conservation scores or highly variable gene selection alongside method baselines, and run the ablation that compares pretrained against randomly initialised weights under identical fine-tuning, since otherwise the contribution of pretraining itself is unestablished.

**Grading keywords:** identical structure, self-supervised objective with no guarantee the representation encodes the task (0.75); the scFM findings, HVG beating frozen embeddings, scVI and Harmony on batch, no gain from scaling (0.75); the DNA-LM counterpart, lagging alignment-based methods and limited contextual awareness (0.5); shared remedies, corpus documentation, cheap baselines, pretrained-versus-random ablation (0.5).

</details>

**Q7.** Why are these models hard to compare, and what would a fair benchmark fix?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** They differ along at least six axes simultaneously: tokenisation, which may be single bases, k-mers or byte-pair encodings; context length, which ranges from about twelve thousand base pairs to a million tokens; training corpus and species coverage, which determines whether conservation is learnable at all; pretraining objective, masked or next-token; parameter count; and, critically, the procedure used to turn a likelihood into a variant score, which can be a single-base difference, a cosine or L2 distance between embeddings, or an aggregate over surrounding tokens. Any ranking therefore partly measures those choices rather than the models, which is why a 2026 paper is titled "Why Genomic Models Are Hard to Compare". A fair benchmark would fix the scoring and aggregation scheme identically across all arms, since the same model can move substantially depending on it; fix the evaluation variant set and, importantly, the procedure for choosing negatives, matching them on allele frequency, nearby expression and position so that a model cannot score well by exploiting those properties, as Cerberus's evaluation did; report parameter count and compute, with parameter-matched comparisons so that inductive bias is separated from scale, which matters given Caduceus's result; document pretraining corpora at study level and verify that evaluation regions are absent; and report variability across seeds and stratified by variant class and by distance to the transcription start site rather than as a single aggregate.

**Grading keywords:** names at least five differing axes including the scoring and aggregation procedure (0.75); rankings therefore measure choices, hence GENEB's title (0.5); fix scoring, variant set and matched negatives, as in Cerberus (0.75); parameter and compute reporting with matched comparisons, given Caduceus (0.5); corpus documentation, seeds and stratified reporting (0.5).

</details>

**Q8.** When would you use a DNA language model rather than AlphaGenome?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** When the question is cell-type-agnostic and about constraint rather than about a specific regulatory read-out. Concretely: for coding variants, where likelihood-based models and alignment-based methods have always been strongest and where no cell-type-specific assay is informative; for triaging very large variant sets genome-wide, where a single cheap score per variant is wanted and no assay covers the relevant tissue; for species or tissues with no functional genomics data at all, since a multi-species language model has at least seen related sequence whereas a supervised model has no output head; and when one wants a pretrained representation to fine-tune for a new task, which is how Chiron3D uses DNA foundation-model embeddings. I would use AlphaGenome or AlphaGenome 2 instead whenever the question names a regulatory consequence in a cell type — whether a variant reduces a gene's expression in hepatocytes, whether it disrupts a splice site, whether it alters accessibility — because a likelihood has no cell type and cannot answer that, and because supervised models are trained on exactly those read-outs. In practice the two are complementary and a sensible pipeline uses the language model to triage broadly and the supervised model to characterise the mechanism of the survivors, which also keeps each model in the regime its training objective actually rewards.

**Grading keywords:** cell-type-agnostic constraint questions, coding variants, genome-wide triage, data-free species or tissues, and as a representation to fine-tune (0.75); AlphaGenome whenever a cell-type-specific regulatory read-out is named, since a likelihood has no cell type (0.75); complementary pipeline, triage then characterise (0.5).

</details>

**Q9.** Design the benchmark that would settle whether self-supervised pretraining on DNA is worth it.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The claim to test is that pretraining on unlabelled sequence produces a representation more useful than the alternatives, so the design must hold the consumer fixed and vary only what produced the representation. I would define a set of downstream tasks spanning the real uses — zero-shot pathogenicity for coding and non-coding variants, supervised prediction of regulatory assays after fine-tuning, and a regulatory task with interventional ground truth such as CRISPR interference enhancer screens — and evaluate every representation through the same fixed probe, primarily a linear one, since a simple probe isolates the representation from the capacity of the consumer. The decisive arms are not other language models but cheap baselines: a conservation score such as phyloP or GERP, which is what a likelihood model is ultimately approximating and which costs nothing; one-hot sequence with a small supervised model; and a randomly initialised network of identical architecture, which establishes how much of the performance is pretraining rather than architecture. To separate scale from objective and corpus I would train matched models varying one factor at a time — masked versus next-token at fixed corpus, human-only versus multi-species at fixed objective, and a corpus-size series — reporting performance against parameter count rather than at a single point. All variant sets would use negatives matched on allele frequency, nearby expression and position, all scores would use one aggregation scheme fixed in advance, pretraining corpora would be documented at study level with evaluation regions verified absent, and results would be reported stratified by variant class and by distance to the transcription start site, with variability across seeds. The criterion stated in advance is whether a pretrained model beats the conservation baseline and the randomly initialised control by more than seed variability, on data verifiably unseen.

**Grading keywords:** fix the probe, primarily linear, across tasks spanning zero-shot, fine-tuned and interventional evaluation (0.75); conservation score, one-hot supervised and random-initialisation baselines as the decisive arms (0.75); one-factor-at-a-time variation of objective, species coverage and corpus size with performance-versus-parameters curves (0.75); matched negatives, fixed aggregation, documented corpora with verified-unseen data (0.5); stratified reporting, seeds and a pre-stated decision criterion (0.5).

</details>

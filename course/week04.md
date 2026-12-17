# Week 4 — Working with Chromatin: Accessibility and Genome Annotation

**Course week:** ML4Genomics, ETH Zürich — Week 4.
**Source:** structure from [julencw/ml4genomics-eth](https://github.com/julencw/ml4genomics-eth) (Autumn 2024 course notes); the week's statistical-annotation section is truncated in that source and is reconstructed here.
**Related pages:** [Basset](papers/basset.md), [DeepSEA](papers/deepsea.md), [ExPecto](papers/expecto.md), [Basenji](papers/basenji.md), [Sei](papers/sei.md), [ChromHMM](papers/chromhmm.md), [EpiMap](papers/epimap.md), [ENCODE cCREs](papers/encode-ccres.md), [Sequence-to-function lineage](papers/seq2func-lineage.md).
**Keywords:** chromatin accessibility, DNase-seq prediction, histone modifications, chromatin states, genome annotation, Hidden Markov Model, ChromHMM, Latent Dirichlet Allocation, topic model, Basset, DeepSEA, ExPecto, Basenji, filter interpretation, vitiligo, unsupervised segmentation

> **🔑 WHAT → WHY → HOW**
>
> | | |
> |---|---|
> | **What** | Predict chromatin accessibility from sequence; and **decode the latent annotation of the genome** |
> | **Why** | To understand the outcome of genetic variation — a variant matters if it changes accessibility in the relevant cell type |
> | **How** | CNNs for the prediction; **HMMs and LDA** for the unsupervised annotation |

> **TL;DR.** Two separate problems share this week. The **supervised** one predicts a measured signal (DNase-seq, histone marks) from sequence, and its lineage runs Basset → DeepSEA → ExPecto → Basenji → everything later on this site. The **unsupervised** one asks what the latent functional categories of the genome *are*, given only histone-mark data, and answers it with an HMM (ChromHMM) or a topic model (LDA).

> **🧭 HOW TO USE THIS.** The bridge between the motif pages and the sequence-to-function pages. The conceptually distinctive part is the unsupervised half: be ready to say what a chromatin state is, why an HMM is the natural model for it, and how LDA differs.

---

## 1. The biological intuition, stated as a chain

🧮 **Variants affect TF binding → binding affects histone marks → marks affect accessibility → accessibility affects expression.**

This is why accessibility is the course's chosen prediction target: it sits at the point in the chain where the signal is both **measurable genome-wide** and **close enough to the sequence** that a sequence model can plausibly reach it.

🧮 **Recap of why marks matter.** Histone modifications associate with active transcription or with repression, so marks and open chromatin at promoters **correlate with transcription level** — which makes them a usable proxy target and, later, a usable input.

---

## 2. The supervised lineage

| Model | Year | What it did |
|---|---|---|
| **[Basset](papers/basset.md)** | 2016 | Deep CNN predicting **DNase-seq signal** from sequence across many cell types. Its learned filters were read out as motifs, which **identified motifs implicated in vitiligo**, later validated with ChIP-seq |
| **[DeepSEA](papers/deepsea.md)** | 2015 | Deep CNN predicting accessibility *and* TF binding *and* histone marks. Could discriminate between TFs that merely open chromatin and TFs that **recruit acetyltransferases to activate** enhancers and promoters |
| **[ExPecto](papers/expecto.md)** | 2017 | Used the predicted regulatory signal to predict the **effect of non-coding variants on gene expression** |
| **[Basenji](papers/basenji.md)** | 2018 | Hybrid CNN–RNN with **dilated** convolutions, reaching long-range interactions and predicting expression |

⚖️ **The pattern in the lineage.** Each step either widens the receptive field or moves the output further down the causal chain of §1. Basset predicts accessibility; ExPecto predicts expression; Basenji does both at a larger scale. Everything on this site from [Enformer](papers/enformer.md) to [AlphaGenome](papers/alphagenome.md) continues the same two trends. The [lineage page](papers/seq2func-lineage.md) lays out the genealogy in full.

⚖️ **Filter read-out is where the interpretability claim lives — and where it is weakest.** Basset's vitiligo result is the field's standard example of a model producing a validated biological discovery. But reading first-layer filters as motifs works precisely because that layer is a bank of PWMs ([Week 2](course/week02.md)); it says nothing about what the *deeper* layers compute, and attribution over a trained network is not the same as the network's function — the argument made at length on the [C.Origami](papers/corigami.md) and [attribution](papers/ml-pitfalls.md) pages.

---

## 3. The unsupervised half: annotating the genome

🧮 **What a chromatin state is.** Biologists call the **latent structure of the genome** its chromatin states: categories such as active promoter, strong enhancer, weak enhancer, insulator, transcribed, repressed, heterochromatin. They are **not directly observable**. What *is* observable is a vector of histone-mark signals in each genomic bin, and the state is inferred from it. The goal is to recover these categories **without prior knowledge of the functional elements** — unsupervised.

### 3a. Hidden Markov Models

🧮 **Why an HMM is the natural model.** Divide the genome into fixed bins; each bin has a hidden state and an observed vector of mark presences. An HMM models exactly this: a hidden state sequence with **transition probabilities** between adjacent states, and **emission probabilities** giving the mark pattern expected in each state. Fit by Baum–Welch (EM); decode the most likely state path with Viterbi.

⚖️ **What the Markov structure buys.** Chromatin domains are *contiguous* — an enhancer is a run of bins, not an isolated one. The transition matrix encodes that adjacency directly, so the segmentation comes out spatially coherent instead of speckled, which is what a per-bin classifier would produce. This is [ChromHMM](papers/chromhmm.md).

### 3b. Latent Dirichlet Allocation

🧮 **The topic-model analogy.** In text, LDA treats a document as a mixture of topics and each topic as a distribution over words. Transposed to the genome: a **genomic region is the document**, the **marks or assays are the words**, and the **chromatin states are the topics**. Each region gets a *mixture* over states, and each state a distribution over marks, with Dirichlet priors on both.

| | HMM (ChromHMM) | LDA |
|---|---|---|
| **State per region** | **One** hard hidden state | A **mixture** over states |
| **Spatial structure** | Modelled by the transition matrix | **Not modelled** — bins are exchangeable |
| **Natural fit** | Contiguous domains along a chromosome | Regions that are genuinely a blend, or cell populations that are a mixture |

⚖️ **When the mixture is the honest representation.** A bulk assay over a heterogeneous population measures an *average* over cells that may be in different states, so a region that looks like "half enhancer, half repressed" may genuinely be two subpopulations rather than one intermediate state. LDA's mixture represents that; a hard-assignment HMM cannot. The converse cost is that LDA throws away the contiguity that makes ChromHMM's output clean.

⚖️ **The limitation both share, which is the one that matters.** The number of states k is chosen by the analyst, and the states come out **unlabelled** — they are then named "enhancer" or "promoter" by looking at which known elements they overlap. That naming step is where biological interpretation enters, and it is not part of the model. Two state sets fit with different k are not comparable, and a state's name is a human claim about it, not a result.

---

## Understanding questions

**Q1.** Why is predicting chromatin openness from sequence alone both hard and biologically important?

<details>
<summary>Show answer & key points</summary>

**Answer.** It is important because accessibility sits at the point in the regulatory chain where a genetic variant's consequence becomes visible and measurable: variants may alter transcription factor binding, binding affects the deposition of histone modifications, modifications affect how tightly the DNA is packaged, and packaging determines which regions are accessible and hence which genes can be transcribed. A model that predicts accessibility from sequence can therefore be queried with a mutated sequence to ask whether the variant closes or opens a region in a given cell type, which is the central question for the non-coding variation that makes up most of human genetic variation and most disease association. It is hard for several related reasons. Accessibility is cell-type-specific while the sequence is not, so the same sequence must map to different accessibility in different cells, which means a pure-sequence model either predicts a cell-type-specific output head per cell type or cannot represent the distinction at all. The determinants are also distributed and combinatorial, since accessibility at an element depends on the presence of several factors, on their concentrations in that cell, and on the surrounding chromatin rather than on a single motif, so there is no local code to read. The assays themselves are noisy and carry their own biases, including sequence-dependent enzyme cleavage or transposase insertion preference, so a model may learn assay artefact in place of biology. And accessible regions are a small fraction of the genome, so the task is heavily imbalanced and requires precision-recall rather than receiver-operating-characteristic evaluation together with whole-chromosome held-out splits, since neighbouring windows are near-duplicates.

**Key points:** important because accessibility is the measurable point in the chain from variant to TF binding to histone marks to packaging to transcription, so a sequence model can be queried with mutated sequence to score non-coding variants, which dominate human variation and disease association; hard because accessibility is cell-type-specific while sequence is not, forcing per-cell-type heads; determinants are distributed and combinatorial, depending on several factors, their concentrations and surrounding chromatin rather than one motif; assays are noisy with sequence-dependent cleavage or insertion bias that a model may learn instead of biology; accessible regions are rare, requiring AUC-PR and whole-chromosome splits against near-duplicate neighbouring windows.

</details>

**Q2.** What is a chromatin state, and why is an HMM a natural model for inferring one?

<details>
<summary>Show answer & key points</summary>

**Answer.** A chromatin state is a latent functional category of a genomic region, such as active promoter, strong or weak enhancer, insulator, transcribed region, repressed region or heterochromatin. It is not directly observed; what is observed is, in each genomic bin, a vector recording the presence or absence of each profiled histone modification and related signal, and the state is the hidden variable from which that pattern is taken to arise. The aim of state inference is to recover these categories without supplying prior knowledge of what the functional elements are, that is, unsupervised. A hidden Markov model fits this situation almost exactly. The genome is divided into fixed-width bins forming a linear sequence; each bin carries a hidden state and an observed mark vector; emission probabilities specify the mark combination characteristic of each state, so that fitting them is what gives the states their empirical content; and transition probabilities specify how likely each state is to follow each other state along the chromosome. The model is fitted by expectation maximisation, in the Baum–Welch form, and the most probable state path is recovered by the Viterbi algorithm. The decisive advantage is the transition structure, because chromatin domains are contiguous: an enhancer spans a run of consecutive bins rather than appearing as an isolated one, and a promoter sits adjacent to transcribed sequence in a characteristic order. The transition matrix encodes exactly that adjacency, so the resulting segmentation is spatially coherent, whereas an independent per-bin classifier on the same data would produce a speckled annotation, flipping between states where the signal is merely noisy. This is the model realised by ChromHMM.

**Key points:** a chromatin state is a latent functional category such as promoter, enhancer, insulator, transcribed, repressed or heterochromatin, inferred from the observed per-bin vector of histone marks without prior knowledge of elements; an HMM matches because the genome is a linear sequence of bins each with a hidden state and observed marks, with emission probabilities giving each state's characteristic mark combination and transition probabilities giving state adjacency; fitted by Baum-Welch expectation maximisation and decoded by Viterbi; the transition matrix is the key advantage because domains are contiguous, enhancers spanning runs of bins and promoters adjacent to transcribed sequence, so the segmentation is spatially coherent where a per-bin classifier would be speckled; realised by ChromHMM.

</details>

**Q3.** How does LDA differ from an HMM for this task, and when is each preferable?

<details>
<summary>Show answer & key points</summary>

**Answer.** Latent Dirichlet allocation is a topic model, and its application here is a transposition of the text analogy: a genomic region plays the role of a document, the marks or assays play the role of words, and the chromatin states play the role of topics, with Dirichlet priors placed on the region-to-state and state-to-mark distributions. The two consequential differences from a hidden Markov model are the assignment and the spatial structure. Under the Markov model each bin receives a single hard hidden state, whereas under the topic model each region receives a mixture over states, so a region can be described as a blend rather than forced into one category. Conversely, the topic model treats regions as exchangeable and so models no spatial relationship between them at all, whereas the Markov model's transition matrix encodes adjacency and yields contiguous domains. The preference therefore follows the question. The Markov model suits annotation along a chromosome, where contiguity is real and a clean segmentation into domains is the deliverable. The topic model suits situations where the mixture is the honest representation, which arises in two ways: a region may genuinely carry blended character, and more importantly a bulk assay measures an average over a heterogeneous population of cells that may occupy different states, so an apparent intermediate pattern may reflect two subpopulations rather than one intermediate state, a distinction the mixture can represent and hard assignment cannot. Both share the limitation that matters most in practice, namely that the number of states is chosen by the analyst and the recovered states emerge unlabelled, being named promoter or enhancer afterwards by checking which known elements they overlap, so the biological interpretation enters outside the model, state sets fitted with different numbers are not comparable, and a state's name is a human claim rather than a result.

**Key points:** LDA transposes the topic model with regions as documents, marks as words and states as topics, with Dirichlet priors; the differences are mixture versus hard assignment, and no spatial structure versus a transition matrix encoding adjacency; the HMM suits chromosome-wise annotation where contiguity is real and clean domains are wanted; LDA suits genuine blends and, importantly, bulk assays averaging over heterogeneous cells where an intermediate pattern may be two subpopulations rather than one intermediate state; both share the limitation that the state number is chosen by the analyst and states emerge unlabelled, named afterwards by overlap with known elements, so interpretation is external, different state numbers are incomparable and a name is a claim not a result.

</details>

**Q4.** Basset's vitiligo motifs are the field's standard interpretability success. How much does it actually establish?

<details>
<summary>Show answer & key points</summary>

**Answer.** It establishes something real but narrower than it is usually taken to establish. What happened is that a convolutional network was trained to predict DNase-seq signal across many cell types, its first-layer filters were read out as sequence motifs, motifs relevant to vitiligo were identified among them, and those were subsequently validated experimentally with chromatin immunoprecipitation data. That the read-out works at all is not surprising and in fact follows from the architecture, because a first-layer filter scanning a one-hot encoded sequence computes exactly the position-weight sum that a position weight matrix computes, so the first layer is a bank of learnable matrices and reading it as motifs is reading it as what it is. The genuine achievement is the external validation: a prediction derived from the model was tested by an independent experiment and held, which is the standard the field should hold itself to and rarely does. The limits are three. First, the result characterises only the first layer, and says nothing about what the deeper layers compute, so it does not show that the model as a whole is interpretable; a motif being present in layer one does not establish how it is used downstream. Second, attribution and filter inspection describe correlations in a trained network rather than its function, and a feature can be attributed importance without the network relying on it in the way the attribution suggests, which is the recurring argument made on the method pages of this site. Third, the finding is a hypothesis generated rather than a mechanism demonstrated, and its value rests on the subsequent experiment rather than on the model, so citing it as evidence that these models are interpretable inverts the logic: it is evidence that model output can seed a testable hypothesis, which is a claim about workflow rather than about interpretability.

**Key points:** a CNN predicting DNase-seq had first-layer filters read as motifs, vitiligo-relevant ones identified and then validated by ChIP; the read-out working follows from architecture since a first-layer filter computes a position-weight sum, so that layer is a bank of learnable PWMs; the real achievement is external experimental validation, the standard the field rarely meets; limits are that it characterises only layer one and not what deeper layers compute, that attribution and filter inspection describe correlations in a trained network rather than its function, and that the finding is a generated hypothesis whose value rests on the follow-up experiment, so citing it as proof of interpretability inverts the logic and is really a claim about workflow.

</details>

# Week 1 — Introduction to Genomics

**Course week:** ML4Genomics, ETH Zürich — Week 1.
**Source:** structure and self-check questions from [julencw/ml4genomics-eth](https://github.com/julencw/ml4genomics-eth) (Autumn 2024 course notes), expanded here.
**Related pages:** [Glossary](glossary.md) for every term below; [Playbook](playbook.md) for how to read the method papers that follow.
**Keywords:** central dogma, DNA, RNA, protein, transcription, translation, gene, genome, chromosome, promoter, enhancer, splicing, chromatin, genomics versus genetics, course foundations

> **🔑 WHAT → WHY → HOW**
>
> | | |
> |---|---|
> | **What** | The molecular vocabulary the rest of the course assumes: DNA, gene, genome, transcription, translation, regulation |
> | **Why** | Every ML method in this course predicts a **biological quantity**; you cannot judge a model whose output you cannot interpret |
> | **How** | No ML yet — definitions, the central dogma, and the layers at which regulation happens |

> **TL;DR.** The genome is ~3.2 × 10⁹ base pairs, almost all of it non-coding, and the interesting question is not what the protein-coding ~2 % says but **when and where each gene is switched on**. Everything later in the course — sequence-to-function models, chromatin accessibility, 3D folding — is an attempt to predict that regulation from the sequence and its measured state.

> **🧭 HOW TO USE THIS.** The orientation page. If a term on a paper page is unfamiliar, it is defined here or in the [glossary](glossary.md). The one conceptual point worth carrying forward is the **direction of the causal chain** in the box below, because nearly every model in the course predicts one arrow of it.

---

## 1. The chain the whole course models

🧮 **The causal chain, as the course frames it:**

> DNA sequence → TF binding → histone marks / chromatin state → chromatin accessibility → 3D contacts → transcription → protein

| Arrow | Which weeks model it |
|---|---|
| sequence → TF binding | Weeks 2–3 ([DeepBind](papers/deepbind.md), [BPNet](papers/bpnet.md)) |
| sequence → accessibility / marks | Week 4 ([Basset](papers/basset.md), [DeepSEA](papers/deepsea.md), [Sei](papers/sei.md)) |
| sequence → 3D contacts | Week 5 ([Akita](papers/akita.md), [C.Origami](papers/corigami.md), [Orca](papers/orca.md)) |
| sequence → expression | Week 4 onward ([Enformer](papers/enformer.md), [Borzoi](papers/borzoi.md), [AlphaGenome](papers/alphagenome.md)) |

⚖️ **Why the chain matters for judging models.** A model that predicts a *downstream* quantity from sequence has implicitly modelled everything upstream of it. So **a model predicting expression from sequence is making a much larger claim than one predicting TF binding**, and should be held to a correspondingly higher standard of evidence. It also explains why models given measured chromatin state as *input* (like [C.Origami](papers/corigami.md)) perform better than pure-sequence models: they are handed the middle of the chain.

---

## 2. Terms that are routinely confused

| Pair | The distinction |
|---|---|
| **DNA vs gene** | DNA is the molecule; a gene is a segment of it coding for a protein or set of proteins |
| **Genome vs DNA** | The genome is *all* of an organism's DNA, coding and non-coding |
| **Genomics vs genetics** | Genetics studies genes, heredity and variation; genomics studies whole genomes — structure, function, evolution, mapping, editing |
| **Promoter vs enhancer** | A promoter sits at the transcription start site where RNA polymerase binds; an enhancer can sit far away and raises transcription of a target gene, usually by looping to the promoter |
| **Chromatin vs DNA** | Chromatin is DNA plus the proteins (mostly histones) that package it; its state determines what is accessible |

🧮 **Numbers worth remembering.** The human genome is ≈ 3.2 × 10⁹ bp; humans have 23 chromosome pairs; about 1 nucleotide in 1,000 differs between two people, so two individuals share ≈ 99.9 % of their sequence.

⚖️ **Direction matters.** DNA has 5′ and 3′ ends and is always read 5′ → 3′, which is why **reading the reverse complement is equivalent to reading the sequence backwards**. This is not a pedantic point: it is the reason sequence models either use Siamese/reverse-complement-equivariant architectures or augment with the reverse complement during training, and why a model that ignores it wastes half its capacity learning each motif twice.

---

## Understanding questions

**Q1.** State the causal chain the course models, and explain why it matters for judging a model's claim.

<details>
<summary>Show answer & key points</summary>

**Answer.** The chain runs from DNA sequence to transcription factor binding, from binding to the deposition of histone modifications and the establishment of chromatin states, from chromatin state to accessibility, from accessibility and architectural protein binding to three-dimensional contacts between regulatory elements, and from those contacts to transcription and ultimately protein abundance. It matters for judging claims because a model that predicts a quantity far down the chain from sequence alone has implicitly claimed to have modelled every intermediate step. Predicting transcription factor binding from sequence is a local claim about recognition of a short motif in context; predicting expression from sequence asserts that the model has captured binding, chromatin state, accessibility and looping well enough that their joint consequence emerges correctly, which is a far larger claim and should require correspondingly stronger evidence, particularly out-of-distribution and on variants. The chain also explains a pattern seen repeatedly across the course, namely that models given measured chromatin state as input outperform pure-sequence models at the same task: they are handed the middle of the chain rather than having to infer it, which is a legitimate engineering choice but changes what the model demonstrates, since such a model cannot be applied to a cell type whose chromatin has not been measured and cannot claim to have learned the sequence determinants of the state it was given.

**Key points:** the chain of sequence to TF binding to histone marks and chromatin state to accessibility to 3D contacts to transcription to protein; a model predicting a downstream quantity implicitly claims the upstream steps; binding prediction is a local claim while expression prediction asserts the whole chain and needs stronger evidence; models given measured chromatin state are handed the middle of the chain, which improves performance but restricts applicability to profiled cell types and removes the claim to have learned sequence determinants of that state.

</details>

**Q2.** Why is reading the reverse complement equivalent to reading the sequence backwards, and what are the modelling consequences?

<details>
<summary>Show answer & key points</summary>

**Answer.** DNA is double-stranded with the two strands antiparallel, so one runs 5′ to 3′ in the direction the other runs 3′ to 5′, and the bases pair complementarily with adenine opposite thymine and cytosine opposite guanine. Since the convention is always to read a strand from its 5′ to its 3′ end, reading the opposite strand of a given stretch means traversing the same positions in the reverse order while substituting each base for its complement, which is exactly the reverse complement operation. The biological consequence is that a transcription factor binding site is present on the double-stranded molecule regardless of which strand it is written on, so a motif and its reverse complement are the same physical site. The modelling consequences follow directly. A convolutional filter learned on one strand's representation will not fire on the reverse complement unless something makes it do so, which means a naive model must learn each motif twice and effectively halves its capacity. The usual remedies are to augment training data with reverse complements, to scan both strands at inference and take the maximum score as classical position weight matrix scanning does, or to build reverse-complement equivariance into the architecture through weight sharing between a filter and its reverse complement, which is the Siamese approach the course highlights. Failing to handle it also corrupts evaluation, because a model can appear to miss sites that are genuinely present simply because they are written on the other strand.

**Key points:** the strands are antiparallel and complementary and the convention is to read 5′ to 3′, so reading the other strand reverses the order and complements each base; a motif and its reverse complement are the same physical site on the duplex; a naive model learns each motif twice and wastes half its capacity; remedies are reverse-complement augmentation, scanning both strands and taking the maximum as PWM scanning does, or architectural equivariance through weight sharing; mishandling it also corrupts evaluation by appearing to miss sites written on the other strand.

</details>

**Q3.** The protein-coding fraction of the genome is about 2 %. Why does that make the course's subject matter hard?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because it means the overwhelming majority of the genome, and of the genetic variation found in it, lies outside the sequences whose effect can be read off directly. For a coding variant one can apply the genetic code and determine whether the amino acid sequence changes and how, which gives a mechanistic prediction without any machine learning. For a non-coding variant there is no comparable code: the variant may alter a transcription factor binding site, an insulator, a splice signal, or nothing at all, and which of these it does depends on the surrounding sequence context and on the cell type, since a regulatory element active in one tissue may be closed in another. This is why the course exists, and why its methods are predominantly about predicting regulatory consequences from sequence and measured chromatin state. It also explains a difficulty that recurs in the evaluation sections of nearly every later page, namely that ground truth is scarce and indirect: association studies link variants to traits without mechanism, expression quantitative trait locus studies link them to expression changes but at limited resolution and confounded by linkage disequilibrium, and direct perturbation experiments are expensive and cover a tiny fraction of the genome. The hardness is therefore twofold, in that the signal to be predicted is context- and cell-type-dependent, and that the labels against which predictions are checked are themselves noisy, sparse and often correlational.

**Key points:** most of the genome and most variation lies outside coding sequence, where no direct code exists; a coding variant's effect follows from the genetic code without machine learning, while a non-coding variant may affect a binding site, insulator or splice signal or nothing, depending on context and cell type; this motivates the course's focus on predicting regulatory consequence from sequence and chromatin state; ground truth is scarce and indirect, with GWAS giving association without mechanism, eQTLs confounded by linkage disequilibrium, and perturbation experiments expensive and sparse; the difficulty is both in the context-dependence of the signal and in the noise and correlational nature of the labels.

</details>

# Improving TF-Binding Prediction: DanQ, DeepD2V, TBiNet, FactorNet, DeepGRN

**Papers:**
- **DanQ** — Quang, D. & Xie, X. "DanQ: a hybrid convolutional and recurrent deep neural network for quantifying the function of DNA sequences." *Nucleic Acids Research* 44(11), e107 (2016). [doi:10.1093/nar/gkw226](https://doi.org/10.1093/nar/gkw226)
- **DeepD2V** — Deng, L. *et al.* "DeepD2V: a novel deep learning-based framework for predicting transcription factor binding sites from combined DNA sequence." (2021). [PMID 34073774](https://pubmed.ncbi.nlm.nih.gov/34073774/)
- **TBiNet** — Park, S. *et al.* "Enhancing the interpretability of transcription factor binding site prediction using attention mechanism." *Scientific Reports* 10, 13413 (2020). [doi:10.1038/s41598-020-70218-4](https://doi.org/10.1038/s41598-020-70218-4)
- **FactorNet** — Quang, D. & Xie, X. "FactorNet: a deep learning framework for predicting cell type specific transcription factor binding from nucleotide-resolution sequential data." *Methods* 166, 40–47 (2019). [doi:10.1016/j.ymeth.2019.03.020](https://doi.org/10.1016/j.ymeth.2019.03.020)
- **DeepGRN** — Chen, C. *et al.* "DeepGRN: prediction of transcription factor binding site across cell-types using attention-based deep neural networks." *BMC Bioinformatics* 22, 38 (2021). [doi:10.1186/s12859-020-03952-1](https://doi.org/10.1186/s12859-020-03952-1)
- Background: **CENTIPEDE** (Pique-Regi *et al.*, *Genome Research* 2011), **Arvey k-mer SVM** (Arvey *et al.*, *Genome Research* 2012), and the architecture comparison of **Trabelsi *et al.*, *Bioinformatics* 35, i269 (2019)**.

**Lecture link:** **L3 (working with DNA, part 2) — the case study on "how do we improve TF-binding prediction?"** Follows [DeepBind](papers/deepbind.md) and [DeepSEA](papers/deepsea.md) from L2; the attention thread continues into [Enformer](papers/enformer.md) and the chromatin-input thread into [EPCOT](papers/epcot.md) and [GET](papers/get.md). Base-resolution modelling of the same problem is [BPNet](papers/bpnet.md) / [ChromBPNet](papers/chrombpnet.md).
**Keywords:** transcription factor binding, TFBS, ChIP-seq, DanQ, DeepD2V, TBiNet, FactorNet, DeepGRN, CENTIPEDE, k-mer SVM, gkm-SVM, k-mer encoding, word2vec, CBOW, stride, BiLSTM, regulatory grammar, motif syntax, attention, key vector, multi-task learning, DNase-seq, mappability, siamese network, reverse complement, ENCODE-DREAM challenge, AUROC, AUPR, ablation study

> **TL;DR.** L3 is organised as a single question — *given that a CNN can predict TF binding from sequence, how do you make it better?* — and the answer is a menu with two halves. **Machine-learning ideas:** change the encoding (k-mers + word2vec instead of one-hot), optimise the CNN, add a recurrent layer, add attention. **Biological ideas:** add chromatin accessibility, add conservation, and train multi-task across TFs and cell lines. Each paper on this page picks one or two items from that menu. The recurring methodological lesson, which the lecture states bluntly for TBiNet and FactorNet, is that **without an ablation you cannot tell which item did the work**.

> **🧭 EXAM USE.** (1) The **DanQ argument** — why a recurrent layer on top of convolutions, in terms of *regulatory grammar*; (2) **k-mer/word2vec encoding** and the dimension arithmetic; (3) **TBiNet's attention** and why the lecture says it is "not really self-attention"; (4) **FactorNet's extra inputs** and the siamese reverse-complement trick; (5) the **critique pattern**: no ablation, no comparison, rank-based challenge scores.

---

## 1. The starting point

From L2: a CNN predicts whether a TF binds a sequence, with the first convolutional layer acting as a bank of learned PWMs. The lecture shows the distribution of AUCs across **83 ChIP-seq datasets** for four architecture families (Trabelsi *et al.* 2019): a multi-layer CNN, a multi-layer CNN with **k-mer embedding**, a **dilated** multi-layer CNN, and an **LSTM-based** model. The distributions overlap heavily — which is itself the point, and worth remembering when a paper claims a decisive architectural win.

The menu that follows:

| | Idea |
|---|---|
| **ML** | different sequence encoding (k-mers, word2vec) |
| **ML** | optimise the CNN structure (filter number, width, pooling — see [CNN architecture optimisation](papers/cnn-architecture-optimization.md)) |
| **ML** | recurrent layers (LSTM, BiLSTM) |
| **ML** | attention |
| **Bio** | add open chromatin (DNase-seq / ATAC-seq) and other chromatin marks |
| **Bio** | add evolutionary conservation |
| **Bio** | multi-task across TFs and cell lines |

---

## 2. Encoding: k-mers and word2vec

**One-hot:** a 200 bp sequence becomes a $200 \times 4$ matrix.

**k-mer encoding:** slide a window of size $k$ with stride $s$. For `AGCCT` with $k=3$: stride 1 gives {AGC, GCC, CCT}; stride 2 gives {AGC, CCT}. A sequence of length $l$ yields $n = (l-k)/s + 1$ k-mers. Typical $k$ is 2–5; the lecture notes that for a random forest $k=4$ (256 features) worked best. **Include the k-mers of the complementary strand.**

**word2vec:** treat the sequence as a *sentence* and the k-mers as *words*, then train word2vec (2013) in its **CBOW** form — predicting the current word from a window of surrounding context words — to embed each distinct k-mer as, say, a 100-dimensional vector. Words sharing contexts end up close together, so chemically or functionally interchangeable k-mers acquire similar vectors.

**Why this might beat one-hot:** one-hot gives the network no prior notion that two k-mers are similar; it must learn that from scratch, from the labelled data. A word2vec embedding is learned from the *unlabelled genome*, so it imports a similarity structure for free — self-supervised pretraining before the term was fashionable, and the direct ancestor of today's [DNA language models](papers/dna-language-models.md).

**Why it might not:** the embedding is trained for a context-prediction objective, not for binding, so there is no guarantee that the geometry it learns is the geometry the task needs; and a CNN on one-hot input can represent any k-mer function anyway, given enough filters.

**DeepD2V** combines word2vec k-mer encoding with a **CNN + BiLSTM**. The lecture's worked dimensions: a 200 bp sequence gives $(2\times200-4)$ k-mer positions across the sequence and its complement, i.e. **798 k-mers**, each embedded in **100 dimensions**. The lecture also flags a design oddity: the original paper uses *four* sequences including the inverse and the complementary ones separately, which does not obviously make biological sense. DeepD2V is compared against DeepBind and DanQ on 50 ChIP-seq datasets, with separate panels for the effect of word2vec encoding and the effect of the architecture — i.e. it does have an ablation, which is to its credit.

---

## 3. DanQ: convolutions for motifs, BiLSTM for grammar

**Input:** 1,000 bp. **Architecture:** a *single* convolutional layer — 320 filters, randomly initialised, or 1,024 filters of which 512 are initialised from known **JASPAR** PWMs — then max pooling, then an **LSTM** layer, then dense output over the same 919 binary targets as [DeepSEA](papers/deepsea.md).

**The argument.** The convolution layer captures regulatory **motifs**; the LSTM layer captures **long-term dependencies between the motifs**, learning a regulatory *grammar*. The biological justification is that motifs are not independent: physical constraints dictate the *in vivo* spatial arrangements and frequencies of motif combinations — spacing between a pair of sites, their order, their relative orientation, the concentration of sites in a cluster. The lecture illustrates this with GATA1: the concentration of binding sites in a region influences the frequency of binding. A CNN with max pooling records that a motif is present and largely discards where; a recurrent layer reads the pooled motif activations as an ordered sequence and can therefore represent "motif A, then a gap, then motif B".

**Details worth knowing:** reverse complements are included, doubling each dataset; at test time the prediction is the **average over the forward and reverse-complement pair**; dropout is applied at the max-pooling layer.

**Result:** DanQ outperforms DeepSEA for **97.6% of targets by PR AUC** across the 919 binary targets. Note that the comparator is a method the same group is directly extending, and that PR AUC is the right choice here given how rare positives are.

---

## 4. TBiNet: CNN + attention + BiLSTM + multi-task

**Input:** 1,000 bp. **Output:** a **690-dimensional** vector — one entry per cell-line × TF combination, covering **172 TFs across 92 cell lines**. **Loss:** binary cross-entropy. This is the *multi-task* idea from the menu, in its strongest form.

**Architecture:** $h = 320$ filters of width $l = 26$, ReLU, max pooling over windows of size 13 leaving $t = 75$ positions, so the activation map handed to the attention layer is $320 \times 75$. The attention layer uses a **randomly initialised vector $p$** as the key; the attention vector $a$ it produces scores *positions*, and the activation map is rescaled by $a$ before the BiLSTM.

**Why the lecture says it is "not really self-attention".** In self-attention, queries and keys are both computed *from the input*, so the weights depend on the content at every pair of positions. Here the key vector $p$ is a **free parameter of the model**, learned once and shared across all inputs. What it learns is a fixed notion of which *motifs* (filters) are important; the resulting attention vector then marks the positions where those important motifs fired. It is a learned saliency over filters, not a content-dependent interaction between positions. Expect a question on this distinction.

**Interpretability claim and evidence.** Averaged attention scores are higher over true binding sites than over sequences where no TF binds, and the model recovers correct motifs for NRSF. The lecture's verdict is the one to reproduce: **since no ablation study was done, it is not clear whether the gain comes from the attention layer or simply from a better architecture choice** — the number and size of the filters, for instance. An interpretability demonstration is not evidence that the component contributed to accuracy.

---

## 5. Adding open chromatin

Binding depends on more than sequence: the same motif is bound in one cell type and not another because the chromatin is closed. So feed the model accessibility.

**The pre-deep-learning baselines, both of which make the same point:**

- **CENTIPEDE** (Pique-Regi 2011): inputs are PWM scores, sequence conservation, DNase-seq and optionally histone marks; the model is a **Bayesian mixture model**. Adding DNase accessibility to a PWM model makes it more predictive of *in vivo* binding than PWM alone. Evaluated on only 6 TFs.
- **Arvey** (2012): features are **k-mers with mismatches** in a dinucleotide alphabet ($k=8$, $m=2$) plus DNase-seq, classified by an **SVM**. Same conclusion. Crucially, the evaluation distinguishes **same cell type** from **different cell type** predictions — the cross-cell-type setting is the hard one and the one that matters.

**FactorNet** (2019) is the deep-learning version: **one-hot DNA + DNase-seq + 35 bp mappability uniqueness**, in a hybrid convolutional–recurrent architecture, essentially *DanQ plus open chromatin*. 32 filters of width 26. Optional extra inputs: gene expression as the top 8 PCs per cell line, and binary annotation features (coding sequence, intron, 5′ UTR, 3′ UTR, promoter defined as −300/+100 bp from the TSS, CpG islands, evolutionary conservation). Multi-task training is supported — in the lecture's example, 2 cell lines and 23 TFs.

**The siamese trick:** FactorNet runs the forward sequence and its reverse complement through **the same network with shared weights** and combines the outputs. Compared with DanQ's averaging at test time, this builds the symmetry into the architecture rather than applying it afterwards, so the model cannot waste capacity learning the same motif twice in two orientations.

**Why mappability is an input, and not merely a nuisance:** regions where 35 bp reads cannot be placed uniquely have artificially low ChIP-seq and DNase-seq signal, so the *labels themselves* are degraded there. Telling the model where this happens lets it discount those regions instead of learning the artefact. This is a neat example of modelling a known label-generation defect as a feature.

**The lecture's critique is severe and quotable:** the paper **does not compare to any other method and shows no ablation study**. Its evidence is its placement in the **ENCODE-DREAM challenge**, where the score for each task is $\text{rank}/(N+1)$ with $N \approx 40$ — a rank-normalised score, which tells you a method placed well relative to the entrants but nothing about the size of the difference, and nothing about which of the many inputs mattered.

**DeepGRN** (2021) takes the same inputs — one-hot DNA + DNase-seq + 35 bp mappability — and adds **attention modules** plus **ensembling**. Two kinds of attention: a **single attention** module representing the importance of different regions along the sequential input, and a **pairwise attention** module attending to the importance of each *pair* of positions — this one genuinely is self-attention, and it uses sinusoidal positional encodings (wave frequencies) to represent position. The authors explain the gain by saying attention helps in regions of low DNase signal, on the argument that the top-density region of DNase is informative even when its density is low; the lecture quotes this with a visible question mark, which is a fair attitude to a post-hoc mechanistic story. DeepGRN compares favourably to the ENCODE-DREAM winners on unified rank-based scores (lower is better).

---

## 6. Reading these papers critically

The L3 case study doubles as a tutorial in what to object to, and the objections transfer to almost any paper on this site:

1. **No ablation → no attribution.** TBiNet adds attention *and* changes the filter bank; FactorNet adds DNase *and* mappability *and* annotations *and* a siamese architecture. Without removing one component at a time, "our model with attention is better" is not evidence that attention is why.
2. **No comparison.** FactorNet reports no head-to-head against another method.
3. **Rank-based challenge scores** compress effect sizes into a position in a leaderboard. A method can rank first by a margin smaller than the seed-to-seed variation.
4. **Overlapping AUC distributions.** The L3 opening slide already shows that across 83 datasets the architecture families overlap substantially. Any claim of superiority must be read against that spread, and ideally reported per dataset with variability rather than as a mean.
5. **AUROC with rare positives.** Binding sites are a tiny fraction of the genome, so AUROC looks excellent for a model producing mostly false positives; **AUPR** is the metric to insist on, and how the negatives were sampled matters enormously — random genomic background, GC-matched background and accessible-but-unbound regions are three different and increasingly difficult tasks.
6. **Same-cell-type versus cross-cell-type evaluation.** Arvey's figure separates the two, and the gap is large. A model given DNase-seq from the target cell type is solving a far easier problem than one that must generalise to an unseen cell type, and the two must not be quoted interchangeably.
7. **Attention as interpretation.** High attention over true binding sites shows the model attends there; it does not show that attention caused the performance, nor that the attended positions are causal for binding. ISM or an attribution method, validated against known motifs, is the stronger evidence.

---

## 7. Cheat sheet

| Method | Input | Architecture | Idea from the menu | The catch |
|---|---|---|---|---|
| **DanQ** (2016) | 1 kb one-hot | 1 conv layer (320 filters, or 1,024 with 512 JASPAR-initialised) → max pool → LSTM → dense, 919 targets | recurrent layer for **motif grammar** | compared only against DeepSEA, its own predecessor |
| **DeepD2V** (2021) | 200 bp → 798 k-mers × 100-dim word2vec (CBOW) | CNN → BiLSTM | **k-mer / word2vec encoding** | does ablate encoding vs architecture; odd use of 4 sequence variants |
| **TBiNet** (2020) | 1 kb one-hot | 320 filters × 26 → ReLU → max pool 13 (t = 75) → attention with learned key $p$ → BiLSTM → 690 outputs (172 TFs × 92 cell lines), BCE | **attention + multi-task** | **no ablation**; attention is a learned saliency over filters, not self-attention |
| **FactorNet** (2019) | one-hot + DNase-seq + 35 bp mappability (+ optional expression PCs, annotations, conservation) | DanQ-like conv + recurrent, **siamese** over reverse complement, multi-task | **open chromatin** | **no comparison, no ablation**; evidence is a DREAM rank score |
| **DeepGRN** (2021) | one-hot + DNase-seq + mappability | conv + recurrent + **single and pairwise attention** (sinusoidal positional encoding) + ensembling | **attention on top of chromatin** | post-hoc explanation of where attention helps; rank-based scores |
| **CENTIPEDE** (2011) | PWM score + conservation + DNase (+ histones) | Bayesian mixture model | pre-DL: chromatin helps | only 6 TFs |
| **Arvey** (2012) | k-mers with mismatches ($k=8$, $m=2$) + DNase | SVM | pre-DL: chromatin helps | separates same- vs cross-cell-type — note the gap |

---

## 8. Exam-style questions

**Q1. DanQ's design (3 pts).** (a) Describe DanQ's architecture and its input and output. (1 pt) (b) What biological argument justifies putting a recurrent layer after the convolutions, and what exactly can it represent that the convolutional layer with max pooling cannot? (2 pts)

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** DanQ takes a one-thousand base pair DNA sequence in one-hot encoding and passes it through a single convolutional layer of three hundred and twenty filters, randomly initialised, or in a variant one thousand and twenty-four filters of which five hundred and twelve are initialised from known position weight matrices taken from JASPAR; this is followed by max pooling, then a long short-term memory layer, then dense layers producing the same nine hundred and nineteen binary chromatin-feature targets that DeepSEA predicts, including transcription factor ChIP-seq peaks. The biological argument is that regulatory elements have a grammar. Motifs do not act independently: the physical constraints of protein–DNA and protein–protein interaction dictate the spatial arrangements and frequencies of combinations of motifs that occur in vivo, so the spacing between two sites, their order along the sequence, their relative orientation, and the density of sites in a cluster all carry information about whether binding actually happens, as the lecture illustrates with GATA1, where the concentration of binding sites in a region influences the frequency of binding. What the convolutional layer with max pooling can represent is which motifs are present and roughly how strongly, because pooling takes the maximum activation over a window and therefore deliberately discards positional detail in exchange for translation invariance; what it cannot represent is a relationship between two motifs at different positions, since after pooling the information that motif A occurred thirty base pairs before motif B has been destroyed. The recurrent layer reads the pooled activation map as an ordered sequence and maintains a hidden state as it moves along it, so it can carry the fact that one motif has been seen and combine it with a motif encountered later, which is exactly what is needed to represent spacing, order and co-occurrence. In the convolutional stack the same thing could only be achieved by stacking enough layers to span the distance, which costs parameters and depth, or by widening the filters, which destroys the motif interpretation of the first layer.

**Grading keywords:** 1 kb one-hot input, single conv layer with 320 or 1,024 filters with JASPAR initialisation, max pool, LSTM, 919 targets (1.0); regulatory grammar, physical constraints on spatial arrangements and frequencies of motif combinations, GATA1 site concentration example (0.75); max pooling keeps presence and discards position, so inter-motif relationships are destroyed (0.75); the recurrent layer carries state along the sequence, representing spacing, order and co-occurrence, which a shallow CNN cannot without excessive depth or filter width (0.5).

</details>

**Q2. Sequence encoding (3 pts).** (a) Describe k-mer encoding with word2vec and give the dimensions for a 200 bp sequence as used in DeepD2V. (1.5 pts) (b) Give one reason this could outperform one-hot encoding and one reason it might not. (1.5 pts)

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** In k-mer encoding the sequence is split into overlapping subsequences of length $k$ taken with a stride $s$, so a sequence of length $l$ yields $n=(l-k)/s+1$ of them; for example AGCCT with $k=3$ and stride one gives AGC, GCC and CCT, while with stride two it gives AGC and CCT. The sequence is then treated as a sentence whose words are the k-mers, and word2vec is trained on genomic sequence in its continuous-bag-of-words form, in which the model predicts the current word from a window of surrounding context words, producing for each distinct k-mer a dense vector of, for instance, one hundred dimensions, positioned so that k-mers appearing in similar contexts lie close together. The k-mers of the complementary strand must be included as well. For DeepD2V with a two hundred base pair sequence, taking the sequence together with its complement gives $2\times 200 - 4$, that is seven hundred and ninety-eight k-mer positions, each embedded in one hundred dimensions, so the input to the network is a 798 by 100 matrix; the corresponding one-hot encoding of the same sequence would be only 200 by 4. This could outperform one-hot because the embedding is learned from unlabelled genomic sequence and therefore imports a similarity structure between k-mers that the network would otherwise have to learn from the labelled training data alone: one-hot encoding gives the model no prior reason to treat two similar k-mers as related, whereas word2vec places functionally interchangeable k-mers near one another, which amounts to self-supervised pretraining and is the direct ancestor of modern DNA language models. It might not help because the embedding is optimised for predicting context, not for predicting binding, so there is no guarantee that the geometry it learns is the geometry the task requires, and because a convolutional layer on one-hot input can in principle represent any function of k-mers given enough filters, so the embedding may simply be re-parameterising something the network could learn anyway while adding hyperparameters and a large input matrix.

**Grading keywords:** k-mers with stride, $n=(l-k)/s+1$, worked example, complementary strand included (0.5); word2vec CBOW predicts the current word from surrounding context, dense vectors, similar contexts map close together (0.5); dimensions 798 × 100 versus 200 × 4 (0.5); advantage: similarity structure learned from unlabelled sequence, self-supervised pretraining (0.75); disadvantage: objective mismatch, and a CNN on one-hot can already represent k-mer functions (0.75).

</details>

**Q3. Attention in TBiNet (3 pts).** (a) Describe TBiNet's architecture, including the output dimension and what it corresponds to. (1 pt) (b) Why does the lecture say this is "not really self-attention"? (1 pt) (c) What evidence do the authors give that attention helps, and why is the lecture unconvinced? (1 pt)

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** TBiNet takes a one thousand base pair sequence and applies three hundred and twenty convolutional filters of width twenty-six followed by a rectified linear activation, then max pooling over windows of size thirteen, which leaves seventy-five positions, so the activation map passed on is three hundred and twenty by seventy-five. An attention layer then uses a randomly initialised vector $p$ as a key to produce an attention vector $a$ that rescales the activation map, and the rescaled map is passed to a bidirectional long short-term memory layer and finally to a dense output of six hundred and ninety dimensions, each entry corresponding to one cell-line and transcription-factor combination, covering one hundred and seventy-two transcription factors across ninety-two cell lines, trained with a binary cross-entropy loss; the output is therefore a multi-task prediction over all of those combinations at once. It is not really self-attention because in self-attention both the queries and the keys are computed from the input itself, so the attention weight for a pair of positions depends on the content at those positions and therefore changes from one input sequence to another. Here the key vector $p$ is a free parameter of the model, learned once during training and then shared across every input, so what the layer learns is a fixed ranking of which filters, that is which motifs, are important, and the attention vector simply marks the positions at which those important motifs happened to fire. It is a learned saliency over filters rather than a content-dependent interaction between positions. The evidence offered is interpretability: the averaged attention scores are higher over sequences containing true binding sites than over sequences where no transcription factor binds, and the model recovers the correct motif for NRSF. The lecture is unconvinced because no ablation study was performed, so it is impossible to say whether the improvement in accuracy comes from the attention layer or simply from other architectural choices made at the same time, such as the number and the width of the filters. Showing that an attention map looks sensible demonstrates that the model attends where one would expect, not that the attention mechanism is responsible for the performance; establishing that would require training the same network with the attention layer removed and everything else held fixed.

**Grading keywords:** 1 kb input, 320 filters of width 26, pooling 13 giving t = 75, attention with key $p$, BiLSTM, 690 outputs = 172 TFs × 92 cell lines, BCE (1.0); self-attention computes queries and keys from the input so weights are content and pair dependent, whereas $p$ is a learned global parameter giving a fixed saliency over filters (1.0); evidence is attention maps and NRSF motif recovery; no ablation, so the gain cannot be attributed, and interpretability is not evidence of contribution (1.0).

</details>

**Q4. Adding chromatin (3.5 pts).** (a) Why does adding DNase-seq improve TF-binding prediction? (1 pt) (b) List FactorNet's inputs and explain why mappability is one of them. (1.5 pts) (c) What is the siamese architecture for, and how does it differ from DanQ's handling of the same issue? (1 pt)

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Adding DNase-seq helps because sequence alone cannot explain binding. A transcription factor's motif occurs at a very large number of positions in the genome, but the factor binds only a small subset of them, and which subset depends on the cell type: in regions where chromatin is condensed the DNA is wrapped around nucleosomes and is simply not accessible, so a perfectly good motif goes unbound. Accessibility measured by DNase-seq or ATAC-seq is therefore the variable that converts a sequence-only model, which can only predict where a factor could bind, into a model that predicts where it does bind in a particular cell type, and this was established before deep learning: CENTIPEDE combined position weight matrix scores, conservation and DNase in a Bayesian mixture model and found the combination more predictive than the motif alone, and Arvey reached the same conclusion with k-mers allowing mismatches plus DNase in a support vector machine. FactorNet's inputs are the one-hot encoded DNA sequence, a DNase-seq track, and a thirty-five base pair mappability uniqueness track, with optional additional inputs comprising gene expression summarised as the top eight principal components per cell line and binary annotations such as coding sequence, intron, five prime and three prime untranslated regions, promoter defined as minus three hundred to plus one hundred base pairs around the transcription start site, CpG islands and evolutionary conservation. Mappability is included because it describes a defect in the labels rather than a property of the biology: in repetitive regions a thirty-five base pair read cannot be assigned uniquely, so both the ChIP-seq signal used to define the binding labels and the DNase signal used as input are artificially depressed there. Without this information the model would learn the artefact, treating low signal in repeats as evidence of absence of binding; given the track it can discount those regions instead. The siamese architecture addresses the fact that a transcription factor can bind a motif on either strand, so a model should give the same answer for a sequence and for its reverse complement. FactorNet passes both through the same network with shared weights and combines the outputs, which builds the symmetry into the architecture itself, so the model cannot waste capacity learning the same motif twice in two orientations and the equivariance holds during training as well as at inference. DanQ handles the same issue differently and more weakly: it includes reverse complements in the training data, effectively doubling the dataset, and at test time averages the predictions for the forward and reverse-complement pair, which imposes the symmetry only on the final output and leaves the network free to learn redundant filters internally.

**Grading keywords:** motif occurs far more often than it is bound, accessibility is cell-type specific and gates binding, sequence alone predicts potential not actual binding, with CENTIPEDE and Arvey as precedents (1.0); inputs listed including DNase and 35 bp mappability plus the optional ones (0.75); mappability models a label-generation defect: repeats depress both ChIP and DNase signal, so the model would otherwise learn the artefact (0.75); siamese = shared weights over forward and reverse complement, builds equivariance into the architecture, versus DanQ's data augmentation plus test-time averaging which only constrains the output (1.0).

</details>

**Q5. Critique (3 pts).** The lecture is openly critical of several of these papers. Name three methodological weaknesses it points out, and for each propose the experiment that would fix it.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The first weakness is the absence of ablation studies. TBiNet introduces an attention layer while simultaneously choosing a different filter bank, and FactorNet adds a DNase track, a mappability track, optional annotation features and a siamese architecture all at once, so in neither case can the reported improvement be attributed to any particular component; the lecture says of TBiNet explicitly that without an ablation it is unclear whether the gain comes from the attention layer or from a more sensible architecture. The fix is a systematic ablation in which each component is removed in turn with everything else held fixed, run over all the datasets rather than one, and repeated across random seeds so that the effect of each component can be compared against the seed-to-seed variation. The second weakness is the absence of comparison: FactorNet does not compare against any other method, and its evidence is its placement in the ENCODE-DREAM challenge where each task is scored as the rank divided by the number of entrants plus one. A rank-normalised score says a method placed well among roughly forty entrants but says nothing about the magnitude of the difference, so first place and a negligible margin are indistinguishable. The fix is to report the underlying metric values per task with a measure of spread, and to run at least the strongest two or three competitors under identical inputs and preprocessing. The third weakness is the choice and reporting of metrics. Binding sites occupy a tiny fraction of the genome, so AUROC is flattering: a model can achieve an excellent AUROC while the large majority of its positive calls are wrong. Area under the precision-recall curve should be reported instead, with the prevalence stated so the baseline is visible, and the sampling of negatives must be specified, since random genomic background, GC-matched background and accessible-but-unbound regions constitute three increasingly difficult tasks that are not comparable. A fourth point, visible on the lecture's opening slide, is that across eighty-three ChIP-seq datasets the AUC distributions of the different architecture families overlap substantially, so any claim of architectural superiority should be made per dataset with the variability shown rather than as a difference in means, and a related fifth point is that evaluation within a cell type and evaluation across cell types are different problems, as Arvey's figure makes clear, so the two must never be quoted interchangeably.

**Grading keywords:** no ablation with the TBiNet and FactorNet examples, fixed by component-wise ablation across datasets and seeds (1.0); no comparison and rank-based DREAM scoring hiding effect sizes, fixed by reporting raw metrics with spread and running competitors on identical inputs (1.0); AUROC under class imbalance, fixed by AUPR with stated prevalence and a specified negative-sampling scheme (0.75); overlapping AUC distributions across 83 datasets, or the same-cell-type versus cross-cell-type distinction (0.25).

</details>

---

## Sources

- The five papers listed at the top, plus Pique-Regi *et al.* (2011), Arvey *et al.* (2012) and Trabelsi *et al.* (2019) for the architecture comparison across 83 ChIP-seq datasets.
- ML4G lecture 3 (working with DNA, part 2): the improvement menu, k-mer and word2vec encoding with the DeepD2V dimensions, DanQ, TBiNet, CENTIPEDE, Arvey, FactorNet and DeepGRN, and the critical remarks about ablations and comparisons quoted above.

# Week 3 — Working with DNA II: Better Encodings, Recurrence and Attention

**Course week:** ML4Genomics, ETH Zürich — Week 3.
**Source:** structure and self-check questions from [julencw/ml4genomics-eth](https://github.com/julencw/ml4genomics-eth) (Autumn 2024 course notes), expanded here.
**Related pages:** [TF binding architectures](papers/tf-binding-architectures.md), [DeepBind](papers/deepbind.md), [Enformer](papers/enformer.md) (attention at scale), [Cerberus](papers/cerberus.md) (state-space alternative), [DNA language models](papers/dna-language-models.md), [Week 2](course/week02.md).
**Keywords:** k-mer encoding, Word2Vec embeddings, RNN, bidirectional RNN, LSTM, cell state, gating, vanishing gradient, DanQ, self-attention, Transformer, TBiNet, DNase-seq, ATAC-seq, FAIRE-seq, CENTIPEDE, DeepGRN, mappability, Siamese networks, multi-task learning, chromosome-held-out evaluation

> **🔑 WHAT → WHY → HOW**
>
> | | |
> |---|---|
> | **What** | Improving on the plain CNN for TFBS prediction |
> | **Why** | The CNN's two inductive biases — translation invariance and a local receptive field — are not always what the biology wants |
> | **How** | Four independent levers: **input encoding**, **CNN structure**, **recurrence (RNN/LSTM)**, **attention** — plus adding accessibility data |

> **TL;DR.** Four ways to improve: change how the sequence is encoded (k-mers, learned embeddings), tune the convolution (depth, width, dilation), add recurrence for long-range dependence, or add attention. **A fifth lever is usually worth more than any of them: give the model open-chromatin data.** The week's real takeaway is the design principle — match the architecture to the biology of the signal, and evaluate by holding out whole chromosomes.

> **🧭 HOW TO USE THIS.** The architecture-choice reference. Be ready to (i) name at least three improvements over DeepBind and justify each, (ii) explain why recurrence or attention should beat a plain CNN, (iii) give the non-random filter initialisation, and (iv) name the open-chromatin assays and what each one actually does to the DNA.

---

## 1. Lever one: input encoding

| Encoding | What it is | Trade-off |
|---|---|---|
| **One-hot** | 4 channels, A/C/G/T | The default; no information lost, no information added |
| **k-mer counts** | Count all length-k subsequences as features | Captures composition and short dependencies without a conv layer; **loses position entirely** and the feature space grows as 4^k |
| **Word2Vec / learned embeddings** | Treat k-mers as words, learn a dense vector per k-mer from co-occurrence | Similar k-mers get similar vectors, so the model generalises across related motifs; costs a pre-training step and the embedding may not suit the task |

⚖️ **The honest assessment.** k-mer counts discard position, which is the thing a motif model most needs, so they are a baseline rather than an improvement. Learned embeddings are the genomics analogue of word embeddings, and their modern descendants are the **DNA language models** in [that page](papers/dna-language-models.md) — the idea is the same, scaled up.

## 2. Lever two: CNN structure

🧮 Depth, filter count, kernel width — and **dilated convolutions**, which expand the receptive field exponentially with depth rather than linearly, letting a convolutional stack reach tens of kilobases without a proportional parameter cost. This is the mechanism [DeepC](course/week05.md) uses and that [Basenji](papers/basenji.md) made standard.

## 3. Lever three: recurrence

🧮 **RNN.** A hidden state updated at each position; the state plus the next input produce the next state and an output, so information propagates along the sequence. Can be **unidirectional** (past → future) or **bidirectional** (both directions, which for DNA is the sensible choice since there is no causal direction along a chromosome).

| | |
|---|---|
| **Advantage over CNN** | Captures long-range dependencies; **is not invariant to order**, so position and arrangement are retained rather than pooled away |
| **Disadvantage** | **Vanishing and exploding gradients**, which make the long-range dependencies it is supposed to capture hard to actually learn |

🧮 **LSTM.** Adds a **cell state** that acts as a conveyor belt carrying information along the sequence with minimal transformation, plus **input, forget and output gates** that control what is written to, erased from and read out of it. The gates give a path along which gradients flow without repeated multiplication, which is what fixes the vanishing-gradient problem. GRUs are a lighter variant; stacks and combinations of all of these are used.

🧮 **DanQ** is the canonical hybrid: a CNN layer to detect motifs, then a **bidirectional LSTM** over the motif activations to model their arrangement and long-range relationships. The division of labour is the point — convolution for *what*, recurrence for *how they are arranged*.

## 4. Lever four: attention

⚖️ **The two CNN problems attention addresses.** First, convolution imposes **translation invariance**, which "might not always be desirable" — a motif's distance from the transcription start site matters, and pooling throws that away. Second, a convolutional receptive field is local, so long-range dependence needs many layers or dilation. Recurrence solves the second but struggles on long sequences and is computationally expensive because it cannot be parallelised along the sequence.

🧮 **Self-attention** weights every position by its relevance to every other, so a dependency between two positions is one hop regardless of distance. The Transformer builds this from **scaled dot-product attention**. **TBiNet** combines CNN, LSTM and attention, trained multi-task to produce binding profiles for several TFs at once.

⚖️ **Cost.** Attention is quadratic in sequence length, which is why genomic models either restrict context ([Enformer](papers/enformer.md) at 200 kb), use hierarchical or dilated schemes ([Orca](papers/orca.md)), or replace attention with state-space blocks ([Cerberus](papers/cerberus.md)).

## 5. The fifth lever: open chromatin as input

TF binding correlates with open chromatin, because a TF cannot reach DNA wrapped in a nucleosome.

| Assay | Mechanism |
|---|---|
| **DNase-seq** | DNase I enzyme digests accessible DNA; sequence the fragments to find open regions. Protein binding protects its footprint from digestion |
| **ATAC-seq** | A hyperactive **Tn5 transposase** inserts sequencing adapters directly into accessible chromatin — fewer cells and fewer steps, now the default |
| **FAIRE-seq** | Formaldehyde cross-links proteins to DNA, the DNA is sheared, and the **protein-free** (nucleosome-depleted) fraction is isolated and sequenced |

🧮 **Two methods that use it.** **CENTIPEDE** takes a Bayesian approach combining PWM scores with DNase-seq signal, so prior sequence preference is updated by observed accessibility and footprint shape. **DeepGRN** combines one-hot sequence, DNase-seq, **35 bp mappability uniqueness** and a hybrid CNN–LSTM with attention-module ensembling.

⚖️ **Mappability** measures how uniquely a sequence maps to the genome. Low-mappability regions give ambiguous alignments and are usually excluded — which means **repeats and segmental duplications are systematically absent from both training and evaluation**, a blind spot shared by essentially every model on this site.

---

## 6. The course's three take-away messages

1. **Design the architecture from the biology.** CNNs for local patterns, bi-LSTMs for long-range dependence, **Siamese networks for reverse complements**, multi-task learning to share features across related outputs.
2. **Use additional information when available** — DNase-seq, mappability, TSS locations, histone marks.
3. **Train and evaluate wisely** — cross-validation, **hold entire chromosomes out for testing**, appropriate metrics (AUC-ROC *and* AUC-PR, F1), comparison against state of the art, ablations.

⚖️ **Why whole-chromosome hold-out, specifically.** Neighbouring genomic windows are near-duplicates: they share repeats, local composition and often the same regulatory elements. A random window split therefore puts near-copies of test examples in training and inflates every metric. Holding out chromosomes is the genomic analogue of grouped cross-validation, and it is the single most common methodological failure in this literature — see [ML pitfalls](papers/ml-pitfalls.md).

⚖️ **And why AUC-PR alongside AUC-ROC.** Binding sites are a tiny fraction of the genome, so the negative class dominates; AUC-ROC is insensitive to this imbalance and can look excellent while precision is poor. AUC-PR reflects the imbalance and is the more honest headline number.

---

## Understanding questions

**Q1.** You wish to improve over a classic CNN (e.g. DeepBind) for TFBS prediction. Name at least three features you might implement, and justify each.

<details>
<summary>Show answer & key points</summary>

**Answer.** First, change the input encoding: instead of one-hot encoding, use k-mer representations or learned k-mer embeddings in the style of Word2Vec, so that related subsequences receive related representations and the model can generalise across variants of a motif rather than treating each as unrelated, though k-mer counts alone discard position and are better seen as a baseline than an improvement. Second, tune the convolutional structure itself, adjusting depth, the number of filters and kernel width, and in particular introducing dilated convolutions, which expand the receptive field exponentially with depth instead of linearly and so let a convolutional stack reach distant context without a proportional increase in parameters. Third, add recurrence, using bidirectional long short-term memory layers over the convolutional activations so that the arrangement and long-range relationships of detected motifs are modelled rather than pooled away, which is precisely the division of labour in DanQ where convolution finds motifs and recurrence models their syntax. Fourth, add attention, which weights every position by its relevance to every other and so represents a dependency between distant positions in a single hop, as TBiNet does by combining convolution, recurrence and attention while training multi-task across several factors. Two further features deserve mention because they often matter more than the architecture. Supplying open-chromatin data such as DNase-seq or ATAC-seq as an additional input channel typically gives a larger gain than any architectural change, since binding requires accessibility; and using reverse-complement-equivariant or Siamese architectures, together with whole-chromosome held-out evaluation, prevents the model from wasting capacity and prevents the metrics from being inflated by near-duplicate neighbouring windows.

**Key points:** k-mer or learned embedding encodings so related subsequences share representations, with the caveat that raw k-mer counts discard position; convolutional restructuring including depth, filter count, width and especially dilation for exponential receptive-field growth; bidirectional LSTM layers over convolutional activations to model motif arrangement, as in DanQ; attention for single-hop long-range dependencies, as in TBiNet with multi-task training; additional inputs such as DNase-seq or ATAC-seq, often a larger gain than architecture; reverse-complement equivariance or Siamese design, and whole-chromosome held-out evaluation.

</details>

**Q2.** Why would RNN-based or attention-based models be expected to beat a classic CNN here?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because both remove a limitation that convolution imposes by construction. A convolutional layer has a local receptive field, so a dependency between two positions far apart can only be represented by stacking enough layers, or by dilating them, to bring both within one filter's view, and pooling then discards much of the positional detail along the way. Recurrent networks maintain a hidden state updated at each position, so information from earlier positions is carried forward and, in bidirectional form, from later positions as well, meaning long-range dependencies are representable in principle without a deep stack. Just as importantly, recurrence is not invariant to order, so the arrangement of motifs and their positions relative to one another and to the transcription start site are retained, whereas convolution followed by pooling is deliberately translation-invariant and throws exactly that information away. Attention goes further by weighting every position against every other, making any dependency a single hop irrespective of distance, and by learning which parts of the sequence matter for the prediction rather than assuming that relevance is a function of proximity. Biologically this matters because regulatory grammar involves motif spacing, orientation and combination, and because enhancers act at distances far beyond a convolutional receptive field. Two caveats belong in the answer. Recurrent models suffer from vanishing and exploding gradients, which is why gated variants such as LSTMs exist and why plain recurrence often fails to realise its theoretical advantage, and they cannot be parallelised along the sequence, making them slow on long inputs. Attention is quadratic in sequence length, which is why genomic models restrict their context, use hierarchical or dilated schemes, or substitute state-space blocks.

**Key points:** convolution has a local receptive field so distant dependencies need depth or dilation, and pooling discards positional detail; recurrence carries state along the sequence, representing long-range dependence and, being non-invariant to order, retaining motif arrangement and position relative to the TSS; attention makes any dependency one hop and learns relevance rather than assuming proximity implies it; biologically, regulatory grammar depends on spacing, orientation and combination, and enhancers act beyond convolutional reach; caveats are vanishing and exploding gradients plus non-parallelisability for recurrence, and quadratic cost for attention, motivating restricted context, hierarchy or state-space alternatives.

</details>

**Q3.** What is an alternative to random initialisation for the first-layer CNN filters?

<details>
<summary>Show answer & key points</summary>

**Answer.** Initialise them from known position weight matrices, taken from a motif database such as JASPAR or HOCOMOCO. The justification is structural rather than merely heuristic: a convolutional filter sliding over a one-hot encoded sequence computes a sum of per-position weights, which is exactly the operation a position weight matrix performs when scoring a candidate site, so the first convolutional layer is literally a bank of learnable position weight matrices. Known matrices are therefore not an arbitrary starting point but an approximate solution to the very function the layer must learn, and starting from them places optimisation near a good optimum instead of in a random region of weight space. The practical benefits are faster convergence, better performance when training data are limited, which is common when only one factor's binding is being modelled, and improved interpretability, since filters initialised as recognisable motifs tend to remain recognisable and can be read back and compared against the database after training. Implementation details worth knowing are that the matrices must be converted to log-odds against background and scaled sensibly relative to the layer's expected activation magnitude, that filter width should match or slightly exceed the matrix width with surplus positions initialised near zero, and that it is usual to initialise only a fraction of the filters from known matrices and leave the rest random so the network can still discover motifs absent from the database, including composite or partner-dependent sites. A related alternative in the same spirit is to pre-train the lower layers on a large multi-task dataset and fine-tune on the factor of interest, which is transfer learning rather than initialisation from prior knowledge but serves the same purpose of not starting from scratch.

**Key points:** initialise from known PWMs from a motif database such as JASPAR or HOCOMOCO; justified because a filter over one-hot sequence computes a position-weight sum, so the first layer is a bank of learnable PWMs and known matrices approximate the target function; benefits are faster convergence, better performance with limited data as in single-factor tasks, and interpretability since filters stay readable and comparable to the database; details are log-odds conversion against background, sensible scaling, filter width matching or slightly exceeding the matrix with surplus positions near zero, and initialising only some filters so novel and composite motifs can still be learned; a related alternative is multi-task pre-training followed by fine-tuning.

</details>

**Q4.** Name the three open-chromatin assays and say what each physically does.

<details>
<summary>Show answer & key points</summary>

**Answer.** DNase-seq uses the enzyme DNase I to cut DNA that is accessible, leaving nucleosome-wrapped and protein-bound DNA relatively protected, and the resulting fragments are sequenced so that accessible regions appear as regions of high cut density; because a bound protein shields its own binding site from cleavage, the cut profile within an accessible region contains a footprint whose shape carries information about occupancy, which is what footprint-based methods exploit. ATAC-seq uses a hyperactive Tn5 transposase that simultaneously fragments accessible DNA and inserts sequencing adapters into it in a single reaction, so accessible regions are preferentially tagged and sequenced; it requires far fewer cells and far fewer handling steps than DNase-seq, which is why it has become the default assay and why it is the one amenable to single-cell adaptation. FAIRE-seq works by the opposite logic: formaldehyde cross-links proteins to the DNA they contact, the chromatin is sheared, and a phenol-chloroform extraction separates protein-bound DNA from protein-free DNA, with the protein-free, nucleosome-depleted fraction retained and sequenced, so accessibility is read out as the absence of cross-linked protein rather than as susceptibility to an enzyme. The three therefore measure overlapping but not identical quantities, since enzymatic accessibility, transposase insertion preference and nucleosome depletion are related but distinct physical properties, and each carries its own biases, including sequence-dependent cleavage or insertion preference for the enzymatic assays, which matters when such data are used either as model input or as a training target, since a model can learn the assay's bias rather than the biology.

**Key points:** DNase-seq digests accessible DNA with DNase I and sequences the fragments, with protein binding protecting a footprint whose cut-profile shape informs occupancy; ATAC-seq uses hyperactive Tn5 transposase to fragment accessible DNA and insert adapters in one step, needing fewer cells and steps and so becoming the default and the single-cell-capable assay; FAIRE-seq cross-links proteins with formaldehyde, shears, and retains the protein-free nucleosome-depleted fraction, reading accessibility as absence of bound protein; the three measure related but distinct properties, namely enzymatic accessibility, transposase insertion preference and nucleosome depletion, and each carries bias, notably sequence-dependent cleavage or insertion, which a model may learn instead of the biology.

</details>

**Q5.** Why hold out entire chromosomes rather than random windows, and why report AUC-PR alongside AUC-ROC?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because neighbouring genomic windows are near-duplicates of one another. Adjacent regions share local sequence composition, the same repeat families, and frequently the same regulatory elements, and because training windows typically overlap or sit close together, a random split places near-copies of test examples into the training set. The model can then succeed on the test set by having effectively memorised its neighbours, and every metric is inflated without any genuine generalisation having been demonstrated. Holding out whole chromosomes is the genomic analogue of grouped cross-validation, where the group is the chromosome and the aim is to ensure that no information from a test region is present in training; it is the standard in this literature precisely because random splits were shown to be badly optimistic, and failure to apply it is among the most common methodological errors in the field. The metric question is a separate but equally practical one. Binding sites occupy a tiny fraction of the genome, so any sensible evaluation set is heavily imbalanced towards negatives. The area under the receiver operating characteristic curve is computed from true-positive and false-positive rates, both normalised within their own class, and is therefore insensitive to class imbalance: a model can achieve a figure above nine tenths while, at any usable threshold, the majority of its positive calls are false, because a small false-positive rate applied to an enormous negative class still produces a large absolute number of false positives. Precision-recall analysis reflects this directly, since precision has the number of false positives in its denominator, so the area under the precision-recall curve falls when the negative class swamps the positives and is therefore the more honest headline number for a rare-event task, with the baseline being the positive class prevalence rather than one half.

**Key points:** neighbouring windows are near-duplicates sharing composition, repeats and often the same elements, so random splits leak near-copies into training and inflate metrics without demonstrating generalisation; whole-chromosome hold-out is grouped cross-validation with the chromosome as group and is standard because random splits proved badly optimistic; separately, binding sites are rare so evaluation sets are imbalanced; AUC-ROC uses within-class normalised rates and is insensitive to imbalance, so it can exceed 0.9 while most positive calls are false, since a small false-positive rate over a huge negative class yields many false positives; AUC-PR includes false positives in precision's denominator, falls under imbalance, and has prevalence rather than one half as its baseline.

</details>

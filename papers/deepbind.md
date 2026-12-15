# DeepBind: Sequence Specificities of DNA- and RNA-Binding Proteins

**Paper:** Alipanahi, B., Delong, A., Weirauch, M. T. & Frey, B. J. "Predicting the sequence specificities of DNA- and RNA-binding proteins by deep learning." *Nature Biotechnology* 33, 831–838 (2015). [doi:10.1038/nbt.3300](https://doi.org/10.1038/nbt.3300)
**Lecture link:** L2 ("Example of TF prediction with CNN: DeepBind, 2015"). The self-check question "how would you improve a classic CNN like DeepBind?" is answered on the [CNN architecture optimisation](papers/cnn-architecture-optimization.md) page. Successors: [Basset](papers/basset.md), [DeepSEA](papers/deepsea.md), [BPNet](papers/bpnet.md).
**Keywords:** convolutional neural network, motif, position weight matrix, PWM, convolution as motif scan, rectification, max pooling, protein binding microarray, PBM, ChIP-seq, RNAcompete, CLIP-seq, HT-SELEX, mutation map, in silico mutagenesis, disease variant, AUC, calibration, dropout

> **TL;DR.** DeepBind was the paper that made convolutional networks standard in regulatory genomics. Its key insight is that **a convolution filter is a learnable position weight matrix**, and that the classic PWM scan (score every window, take the maximum) is exactly **convolution → rectification → max-pooling**. Trained separately per protein on whatever assay is available (PBM, ChIP-seq, RNAcompete, CLIP, HT-SELEX), it beat 26 earlier methods, and its **mutation maps** (in silico mutagenesis visualised per base) let it score disease variants.

---

## 1. Background: from PWMs to convolutions

A transcription factor recognises a short (6–20 bp) degenerate motif. The classical representation is a **position weight matrix**: a $4 \times k$ matrix whose entry $(b, i)$ is the log-odds of base $b$ at motif position $i$. To decide whether a 100 bp sequence is bound you slide the PWM along it, score every window, and take the best score.

DeepBind's observation: write the one-hot sequence as $X \in \{0,1\}^{L\times 4}$ and the PWM as a filter $M \in \mathbb{R}^{k\times 4}$. Then the score at position $i$ is
$$
s_i \;=\; \sum_{j=1}^{k}\sum_{b=1}^{4} X_{i+j-1,\,b}\, M_{j,b}
$$
which is a **1D convolution**. Thresholding at zero is **ReLU rectification**, and taking the best window is **global max-pooling**. A classical motif scan is therefore a one-filter, one-layer CNN with fixed weights. Making the filter *learnable*, using *many* filters, and adding a small neural network on top of the pooled scores gives DeepBind, which can represent degenerate motifs, multiple motifs per protein and non-linear combinations of them.

## 2. Inputs → outputs

| | Content |
|---|---|
| Input | One-hot DNA or RNA sequence, typically a few tens to a few hundred bases (assay-dependent), padded |
| Architecture | Convolution (≈16 filters of width ≈ motif length) → ReLU → max-pool → one hidden dense layer → single output |
| Output | A **binding score** per sequence: real-valued intensity for array assays, or a probability of binding for ChIP/CLIP data |
| Models | **One model per protein per experiment**, not a single multi-task network (contrast [DeepSEA](papers/deepsea.md)) |

## 3. Training data: the paper's reach is in its data, not its depth

| Assay | Measures | Data type |
|---|---|---|
| **Protein binding microarray (PBM)** | In vitro binding to all 10-mers on an array | Continuous intensities |
| **ChIP-seq** | In vivo binding in a cell type | Bound peaks vs background |
| **RNAcompete** | In vitro RNA-binding-protein specificity | Continuous intensities |
| **CLIP-seq / RIP-seq** | In vivo RNA binding | Bound regions |
| **HT-SELEX** | In vitro enrichment over rounds | Enriched sequences |

Negatives for sequence-classification tasks are **dinucleotide-shuffled** versions of the positives, which preserves GC and dinucleotide composition and forces the model to learn motifs rather than base composition. Training used **dropout** and a random hyperparameter search per model, which was an early demonstration that architecture search matters more than architecture ingenuity for this task.

## 4. Interpretation: mutation maps

For a given sequence, substitute **every base with each of the three alternatives**, re-score, and plot the change. The result is a **mutation map**: a $4 \times L$ heat map in which the colour of each cell is the predicted effect of that substitution. Two uses:

1. **Motif recovery.** Averaging mutation maps over many bound sequences reconstructs a motif logo directly from the model's behaviour, rather than from the first-layer filters. (This is the ancestor of the DeepLIFT + TF-MoDISco pipeline in [BPNet](papers/bpnet.md).)
2. **Variant scoring.** The difference between the reference and alternative allele's score is a **predicted effect of a SNV on binding**, which the authors applied to disease-associated variants (for example in the *SP1* site of the HBB promoter in β-thalassaemia and a *GATA1* site), recovering known mechanisms.

## 5. Evaluation

- **In vitro held-out:** train on half the PBM probes, test on the other half; compared against 26 existing methods in the DREAM5 TF-DNA motif recognition challenge framework and beat them.
- **In vitro → in vivo transfer:** models trained on PBM data were used to predict ChIP-seq peaks, which tests whether in vitro specificity explains in vivo binding (it partly does; chromatin context explains the rest).
- **Metrics:** AUROC for classification tasks, Pearson/Spearman for intensity tasks.
- **Variant analyses:** enrichment of high mutation-map scores among known regulatory disease variants and among eQTL-associated SNVs.

## 6. Limitations

- **One model per protein per experiment**, so no sharing of statistical strength between proteins; multi-task training ([DeepSEA](papers/deepsea.md), [Basset](papers/basset.md)) came next.
- Short input windows: no distal context, no chromatin state, no cooperativity beyond the window.
- Binary or scalar output: no **base-resolution profile** (added by BPNet) and no assay-bias correction (added by [ChromBPNet](papers/chrombpnet.md)).
- Dinucleotide-shuffled negatives are an artificial background; performance against genomic background is harder.
- Mutation maps show what the **model** uses, which is evidence about the model, not proof about the cell.
- Not reverse-complement equivariant by construction in the original formulation, so the same motif on the two strands must be learned twice.

## 7. Exam-style questions

**Q1.** State precisely in what sense a convolution filter generalises a position weight matrix.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A position weight matrix is a four-by-k matrix of per-position log-odds scores, and scoring a sequence with it means sliding it along the sequence, computing at each offset the sum of the matrix entries selected by the bases present, and keeping the best score. Writing the sequence in one-hot form makes that sliding dot product exactly a one-dimensional convolution with the matrix as the kernel, thresholding the scores is a rectification, and keeping the best window is a max-pooling operation. A convolutional layer therefore contains the classical motif scan as a special case, with the differences that its filters are learned from data rather than estimated from aligned binding sites, that many filters are learned at once, and that a subsequent neural network can combine their pooled scores non-linearly rather than treating a single best match as the answer.

**Grading keywords:** one-hot plus sliding dot product equals convolution (0.5); ReLU as thresholding and max-pool as best window (0.5); learned, many filters, non-linear combination (0.5).

</details>

**Q2.** Why were negative sequences generated by dinucleotide shuffling rather than drawn at random from the genome?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Bound regions differ from random genomic sequence in composition as well as in motif content: they tend to be GC-rich and CpG-rich, so a classifier given random genomic negatives can achieve a high score by learning base composition alone and never learn the binding motif. Dinucleotide shuffling permutes each positive sequence while preserving its single- and dinucleotide frequencies, so composition is matched between the two classes by construction and the only systematic difference left is the arrangement of bases, that is the motif. The cost is that such negatives are artificial, so the reported discrimination is optimistic relative to the real task of finding bound sites in the genome.

**Grading keywords:** composition confound, GC/CpG (0.5); shuffling matches composition so motif is the only signal (0.5); artificial background, optimistic (0.5).

</details>

**Q3.** What is a mutation map and how is it computed?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A mutation map is a visualisation of a trained model's sensitivity to every possible single-base change in a given sequence. It is computed by in silico mutagenesis: for each position in the sequence, each of the three alternative bases is substituted in turn, the model is re-run on the mutated sequence, and the change in predicted binding score relative to the original is recorded. The resulting four-by-length matrix is displayed as a heat map, in which strongly negative entries mark bases whose mutation abolishes predicted binding and therefore identify the motif the model relies on, while near-zero entries mark bases the model ignores.

**Grading keywords:** substitute every base with all alternatives (0.5); re-score and take the difference (0.5); interpretation as sensitivity / motif (0.5).

</details>

**Q4.** DeepBind trains a separate model for every protein and experiment. Give one advantage and two disadvantages relative to a multi-task model such as DeepSEA.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The advantage is modularity and fairness of attribution: each model is fitted and tuned to the assay and protein it describes, so its hyperparameters, input length and output type can match that experiment, and its performance cannot be inflated or degraded by unrelated tasks. The first disadvantage is statistical: many experiments have few positive examples, and a single-task model cannot borrow strength from the thousands of related datasets, whereas a multi-task network shares a trunk and therefore learns general motif detectors from all tasks jointly. The second disadvantage is practical: scoring a variant requires running hundreds of separate models and then combining their outputs in an ad hoc way, whereas a multi-task model produces a single coherent vector of predicted feature changes that can be summarised consistently.

**Grading keywords:** per-assay tuning and clean attribution (0.5); no sharing of statistical strength for small datasets (0.75); awkward aggregation across models for variant scoring (0.75).

</details>

**Q5.** A DeepBind model trained on in vitro PBM data predicts in vivo ChIP-seq peaks only moderately well. Give two biological and one technical reason.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Biologically, in vivo binding is restricted by chromatin: a high-affinity motif inside closed chromatin or nucleosome-occupied sequence is not bound, so sequence affinity alone over-predicts binding, and conversely cooperative binding with partner factors and tethering through protein–protein interactions produce in vivo peaks at sites with weak or absent motifs, which sequence affinity under-predicts. Technically, the two assays measure different quantities on different sequence libraries: the microarray measures equilibrium binding of purified protein to short synthetic probes at fixed concentration, whereas ChIP-seq measures crosslinked occupancy in cells with a particular antibody, so differences in sensitivity, fragment length and peak calling alone shift which regions count as positives.

**Grading keywords:** chromatin accessibility / nucleosomes (0.5); cooperativity or tethering explains motif-free peaks (0.5); assay differences in measurand and processing (0.5).

</details>

**Q6.** Explain why DeepBind's architecture is not reverse-complement equivariant and what that costs.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A convolution filter is applied to the given strand only, so a filter that detects a motif written five prime to three prime on the forward strand produces no response to the same motif present on the reverse strand, which in one-hot encoding appears as the reversed sequence with complemented bases. Because most transcription factors bind double-stranded DNA and the strand on which the motif is written is arbitrary, the network must devote separate filters to the two orientations and must learn each from roughly half of the available examples, which wastes capacity and effectively halves the training data per motif. The standard fixes are to tie each filter to its reverse complement by construction, or to score both strands and combine the two outputs by taking the maximum or the mean.

**Grading keywords:** filters act on one strand, motif appears as reverse complement on the other (0.75); doubled parameters and halved effective data (0.5); parameter tying or two-strand scoring as fixes (0.25).

</details>

**Q7.** You want to use DeepBind-style mutation maps to claim that a non-coding disease variant acts by destroying a transcription-factor binding site. What evidence would make that claim sound, and what would a sceptic demand?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A sound claim needs several independent strands of evidence: the mutation map should show a large, specific loss of predicted binding at the variant position for a factor whose motif is recognisable in the logo recovered by the model, the affected site should lie in chromatin that is accessible and marked as regulatory in a cell type where that factor is expressed, and the variant should be associated with reduced expression of a plausible target gene in that tissue, ideally with allele-specific binding or allele-specific expression data from heterozygous individuals. A sceptic would demand direct perturbation rather than correlation, namely a reporter assay comparing the two alleles, a measurement of binding by ChIP or an allele-specific binding assay, and ideally a CRISPR edit of the single base in the native context with a measurement of target-gene expression; the sceptic would also point out that the predicted effect is a property of a model trained largely on in vitro data and that linkage disequilibrium means the associated variant may not be the causal one.

**Grading keywords:** specific predicted loss plus recognisable motif (0.5); cell-type context: accessibility, factor expression, allele-specific data (0.5); demand for reporter, ChIP and CRISPR evidence plus the LD caveat (0.75).

</details>

**Q8.** DeepBind uses a random hyperparameter search per model. Explain the risk this creates for the reported performance and how to control it.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Searching over hyperparameters and selecting the configuration that performs best introduces a selection bias: the best validation score among many trials is an optimistically biased estimate of true performance, and the bias grows with the number of configurations tried. In genomics the bias is amplified because sequences in validation and training sets are often related, through overlapping windows, repeats or paralogous regions, so the effective validation sample is smaller than it appears. The control is a strict three-way split in which the search uses only training and validation data, the single selected model is evaluated once on a test set that was never touched during the search, and the split is made by chromosome or by sequence-similarity cluster so that related sequences cannot straddle it; comparing against baselines tuned with the same budget is also necessary for the comparison to be fair.

**Grading keywords:** selection bias from best-of-many validation scores (0.75); dependent sequences shrink effective validation size (0.5); untouched test set, grouped splits, equal tuning budget for baselines (0.75).

</details>

**Q9.** Trace the line of descent from DeepBind to ChromBPNet, naming at each step the limitation that motivated the next model.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** DeepBind established that learned convolutional filters outperform fixed position weight matrices, but it trained one small model per experiment with a single scalar output. DeepSEA and Basset addressed the lack of sharing by training one multi-task convolutional network to predict hundreds of chromatin features at once from a kilobase or less of sequence, which improved motif learning and made variant scoring coherent across features, but their outputs were still binarised peak calls per window, so they could not represent where within a region the signal lay. BPNet addressed that by predicting base-resolution profiles with a separate multinomial shape term and log-count term, which exposed footprints and, through in silico motif insertion, cooperative motif syntax; it did not, however, separate the enzyme's own sequence preference from the biological signal. ChromBPNet addressed that by first fitting a frozen bias model on non-peak background regions, which captures the Tn5 or DNase cleavage preference, and then training the main model on the residual, so that the resulting contribution scores and variant effects reflect transcription-factor biology rather than assay artefact.

**Grading keywords:** DeepBind single-task scalar → multi-task DeepSEA/Basset (0.5); binned peak output → BPNet base-resolution profile plus count head and syntax (0.75); uncorrected enzyme bias → ChromBPNet bias factorisation (0.75).

</details>

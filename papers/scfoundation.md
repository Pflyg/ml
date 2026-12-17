# scFoundation: Large-Scale Foundation Model on Single-Cell Transcriptomics

**Paper:** Hao, M., Gong, J., Zeng, X. *et al.* "Large-scale foundation model on single-cell transcriptomics." *Nature Methods* 21, 1481–1491 (2024). [doi:10.1038/s41592-024-02305-7](https://doi.org/10.1038/s41592-024-02305-7)
**Lecture link:** L7, after-lecture paper (graded). Compare scGPT (L8), the zero-shot scFM evaluation (L8) and perturbation baselines (L9).
**Keywords:** foundation model, xTrimoGene, asymmetric encoder–decoder, read-depth-aware pretraining, RDA, masked regression, T and S tokens, total counts, continuous value embedding, scBERT binning, Geneformer rank, 50 million cells, 19,264 genes, 100M parameters, read-depth enhancement, drug response, perturbation

**Recent (2025–26):** [TranscriptFormer](papers/transcriptformer.md), [State](papers/state.md).


> **TL;DR.** scFoundation is a ~100M-parameter transformer pretrained on **>50M human cells** over **19,264 genes**. It uses the **xTrimoGene** asymmetric design: the encoder processes only non-zero (and unmasked) genes, and a lighter decoder covers all genes. Its **read-depth-aware (RDA)** objective feeds a cell's downsampled profile plus two total-count tokens and asks the model to recover the full-depth profile. Genes are embedded from **continuous** values, not bins or ranks.

> **🧭 EXAM USE.** scFoundation is the **continuous-value, read-depth-aware** foundation model. The three-way comparison of expression representations — Geneformer's **ranks**, scGPT's **bins**, scFoundation's **continuous values** — is the single most examinable table in the foundation-model block. Know RDA and the asymmetric encoder-decoder too.

## 0. The problem, in plain terms

🧮 **What a single-cell foundation model is trying to be.** In language modelling, one pretrained model is fine-tuned for translation, summarisation and question answering, and this works because the pretraining task — predict missing text — forces the model to learn something general about language. The single-cell ambition is the same: pretrain once on tens of millions of cells, then reuse that representation for annotation, integration, perturbation prediction and drug response, instead of training a bespoke model per task on a few thousand cells.

🧮 **Why the transfer from language is not straightforward, which is the right place to start.** Four differences, each forcing a design decision:

| Difference from text | Consequence |
|---|---|
| **Genes have no natural order** | A cell is a **set**, not a sequence. Positional encodings are meaningless; the "position" is gene identity itself |
| **Inputs are huge and sparse** | ~20,000 genes, the great majority zero in any one cell. Running a transformer over all of them is wasteful, which is what the asymmetric encoder addresses |
| **Read depth varies enormously** | The same cell sequenced twice as deeply gives roughly twice the counts, so raw values are not comparable across experiments — a technical nuisance with no analogue in text |
| **Values are continuous, not discrete tokens** | There is no vocabulary to predict from; the obvious moves (binning, ranking) throw information away |

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Input** | A cell's expression over **19,264 genes**, downsampled to source depth $S$, with some genes masked, **plus two scalar tokens** $T$ (target total counts) and $S$ (source total counts) |
> | **Output (pretraining)** | The masked genes' expression **at the target depth $T$** — a regression, not a classification |
> | **Output (use)** | A cell embedding (pooled encoder output) and gene embeddings, for downstream heads |
> | **Scale** | >50 million human cells; ~100 M parameters |
> | **Not an input** | Cell type, tissue, batch or any label — pretraining is fully self-supervised |

⚖️ **The one-sentence summary of what makes it different.** Geneformer throws away magnitude and keeps order; scGPT and scBERT throw away precision and keep bins; **scFoundation keeps the continuous value and additionally makes depth an explicit, controllable input** — so instead of normalising depth away as preprocessing, the model is told what depth it is reading and what depth to answer at.

## 0b. The lineage: four ways to represent a gene's expression

🧮 **This is the single most examinable table in the block, so it is worth getting exactly right.**

| Model | Representation | What survives | What is lost | Why it was chosen |
|---|---|---|---|---|
| **scBERT** (2022) | Expression **binned** into discrete levels | Coarse magnitude | Within-bin differences; and two values either side of a boundary map far apart while distant values can share a bin | Makes a vocabulary, so a BERT-style masked-token objective works unchanged |
| **[Geneformer](papers/geneformer.md)** (2023) | Genes **ranked** by normalised expression; the order *is* the representation | Relative ordering | All magnitudes and the gaps between genes; sensitive to ties and to the large number of zeros | **Depth invariance for free** — a cell sequenced twice as deeply has the same ranking |
| **[scGPT](papers/scgpt.md)** (2024) | Binned values with a generative objective | Coarse magnitude | Within-bin precision | Allows generative pretraining and flexible conditioning |
| **scFoundation** (2024) | **Continuous** value → a learnable weighted combination of embedding vectors (a soft lookup) | Full magnitude | Minimal | Avoids discretisation entirely; depth handled by the objective instead |

⚖️ **The deep point, which an exam answer should make.** Binning and ranking are both **ways of coping with depth variation** — ranking removes it entirely, binning blunts it — so the representation choice and the depth problem are not independent. scFoundation's contribution is to **separate them**: keep the value continuous, and handle depth explicitly through the read-depth-aware objective. That is why RDA and continuous embedding belong together in an answer rather than being two unrelated features; **you cannot keep continuous values unless you have some other way to deal with depth, and RDA is that way.**

🧮 **Where this sits in the broader line.** [Nicheformer](papers/nicheformer.md) later inherits rank-based tokenisation for a specific reason — joining dissociated and image-based spatial assays whose count scales differ wildly, where a value-based encoding would separate the modalities by magnitude before any biology entered. [TranscriptFormer](papers/transcriptformer.md) goes generative over the joint distribution of genes and values across 12 species. [scPRINT](papers/scprint.md) adds denoising, bottleneck reconstruction and label classification as three complementary objectives. **The pattern across the line is that each model's representation choice follows from the specific nuisance it is trying to neutralise**, and naming the nuisance is the way to remember the choice.

## 1. Motivation

- Goal: one pretrained model whose cell and gene embeddings **generalise across tissues, tasks and sequencing depths**.
- Challenges absent in text LLMs: (1) **no natural order** of genes (a cell is a set, not a sequence); (2) **huge, sparse inputs** (~20k genes, mostly zeros); (3) **technical noise from read depth** that varies across labs; (4) continuous values, not discrete tokens.

## 2. RDA pretraining objective

- From a cell with total counts $T$, generate an input by **hierarchical Bayesian downsampling** to source depth $S\le T$ (or keep $S=T$).
- **Input:** masked, downsampled expression vector + two indicator tokens: **T** (target total counts) and **S** (source total counts).
- **Output:** predict the masked genes' expression at the **target depth $T$**. Loss = MSE (regression) on masked positions.
- **Difference from MLM:** MLM recovers masked *discrete tokens* of the *same* input. RDA regresses *continuous values* and asks the model to **translate across depths** (S → T). This teaches depth invariance and enables "read-depth enhancement" at inference (set T > S).

## 3. Value embedding: three approaches

| Model | Expression representation | Information lost |
|---|---|---|
| **scFoundation** | Continuous value → learnable weighted combination of embedding vectors (soft lookup); no discretisation | Minimal |
| **scBERT** | Values **binned** into discrete levels (rounding) | Within-bin differences (1.99 vs 2.01 can map apart; distant values can share a bin) |
| **Geneformer** | **Rank** of genes by normalised expression; the sequence order is the representation | Absolute magnitudes and gaps between genes (only order kept); sensitive to ties/zeros |

## 4. Architecture

- **Embedding:** gene-identity embedding + value embedding.
- **Encoder (large transformer):** only on non-zero, unmasked genes (≈10% of genes), which saves compute.
- **Decoder (Performer-style, efficient attention):** all 19,264 genes, with zero/masked tokens re-inserted.
- Cell embedding: pooled encoder output (with T/S tokens).

## 5. Downstream tasks (claimed SOTA)

Read-depth enhancement, cell type annotation, **drug response prediction** (bulk + single cell; e.g. DeepCDR / SCAD pipelines with scFoundation embeddings), **perturbation prediction** (as GEARS input), gene module / GRN inference.

## 6. Critique (connect to other papers)

- **Ahlmann-Eltze 2025:** scFoundation-based perturbation predictions don't beat additive/linear baselines; atlas pretraining adds little over random embeddings.
- Most evaluations use **fine-tuning or embeddings plugged into task models**. Zero-shot quality is unclear (see Kedzierska 2025 for scGPT/Geneformer).
- Pretraining data may overlap with evaluation datasets (leakage).
- Huge compute; limited ablations separating "scale" from "objective".

## 7. Exam-style questions

**Q1.** Specify the inputs and outputs of RDA and the difference from masked language modelling.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Read-depth-aware pretraining starts from a cell with total counts T and generates an input by hierarchical Bayesian downsampling to a source depth S less than or equal to T, or keeps S equal to T. The model receives the masked, downsampled expression vector together with two indicator tokens, T for the target total counts and S for the source total counts, and must predict the masked genes' expression at the target depth T, trained with a mean squared error regression loss on the masked positions only. The difference from masked language modelling has two parts and both matter. Masked language modelling recovers masked discrete tokens of the same input, so the task is reconstruction within a single fixed representation and the model learns only what context implies about a hidden token. Read-depth-aware pretraining regresses continuous values and additionally requires a translation across depths, from the source S to the target T, so the model must learn not only what a gene's value should be given the rest of the cell but how values transform under a change of sequencing depth. The consequence is that depth becomes an explicit, controllable input rather than something removed by normalisation before the model sees the data, and the practical payoff is read-depth enhancement at inference, obtained by setting T greater than the observed S, which asks what the cell would have looked like had it been sequenced more deeply.

**Grading keywords:** downsampling from T to S with both tokens supplied as inputs (0.75); predicts masked genes at the target depth T under an MSE regression loss (0.5); MLM reconstructs discrete tokens within one representation whereas RDA regresses continuous values and translates across depths (0.75); depth becomes a controllable input, enabling read-depth enhancement by setting T above S (0.5).

</details>

**Q2.** What do scBERT's and Geneformer's representations lose relative to scFoundation's?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** scBERT bins expression values into discrete levels, which discards all within-bin magnitude differences, and the loss has a specific pathology worth naming: two values lying either side of a bin boundary are mapped to distant representations while two substantially different values inside the same bin are mapped identically, so the representation's geometry does not respect the underlying quantity. Geneformer ranks genes by normalised expression and uses the ordering itself as the representation, which discards absolute expression levels entirely and also the sizes of the gaps between genes, retaining only their order; it is additionally sensitive to ties, which are abundant because so many genes are zero or near-zero in any cell, so the ordering among low-expressed genes is substantially arbitrary. scFoundation instead maps the continuous value through a learnable weighted combination of embedding vectors, a soft lookup, so essentially no magnitude information is discarded. The analytical point to add, and the one that converts a list into an argument, is that these are not independent design choices: binning blunts depth variation and ranking removes it altogether, since a cell sequenced twice as deeply has an unchanged ranking, so both representations were partly chosen as ways of coping with depth. scFoundation can afford to retain continuous values only because its read-depth-aware objective handles depth by a different route, which is why the continuous embedding and the RDA objective belong together in any answer rather than being treated as two separate features.

**Grading keywords:** scBERT binning discards within-bin differences, with the boundary pathology stated (0.75); Geneformer ranking discards magnitudes and gap sizes and is sensitive to abundant ties (0.75); scFoundation keeps continuous values via a learnable weighted embedding combination (0.5); the argument that binning and ranking are depth workarounds, so continuous values are affordable only because RDA handles depth (0.75).

</details>

**Q3.** Why is the encoder-decoder asymmetric, and what does that buy?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A cell's expression vector covers about nineteen thousand genes of which the great majority are zero, and self-attention costs grow quadratically with the number of tokens, so attending over all genes would be prohibitively expensive and would spend most of that cost on tokens carrying no information. The xTrimoGene design therefore applies the large transformer encoder only to the non-zero, unmasked genes, roughly a tenth of the total, where the informative content is, and uses a lighter decoder with efficient Performer-style attention over all genes, reinserting the zero and masked positions so that predictions can be made for every gene including those the encoder never saw. What this buys is that the expensive computation scales with the number of detected genes rather than with the size of the genome, which makes a model of this scale trainable on fifty million cells, while still producing outputs over the full gene set; it also means the encoder's representation is built only from observed measurements rather than from a vector dominated by zeros whose meaning is ambiguous. The cost is an architectural asymmetry that complicates the model and makes the quality of the decoder, which must reconstruct values for genes the encoder did not process, a potential weak point.

**Grading keywords:** ~19,000 genes mostly zero and quadratic attention cost, so full attention is prohibitive and mostly uninformative (0.75); large encoder on non-zero unmasked genes, ~10 per cent, light Performer decoder over all genes with zeros reinserted (0.75); cost scales with detected genes while outputs cover all genes, enabling 50 M cells; representation built from observations not ambiguous zeros (0.5); cost, asymmetry and reliance on the decoder (0.25).

</details>

**Q4.** Compare the three expression representations and their losses.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Geneformer represents a cell by the rank order of its genes after normalisation, so the sequence order itself is the representation; this gives complete invariance to sequencing depth and to any monotone rescaling, but it discards absolute magnitudes and the sizes of the gaps between genes, so two cells differing greatly in the expression level of a gene are identical if its rank is the same, and it is sensitive to ties and to how zeros are ordered. scGPT divides each cell's non-zero values into quantile bins computed within that cell and embeds the bin index, which is a middle position: it retains a coarse notion of magnitude relative to the cell while remaining invariant to depth, but it loses all within-bin resolution and introduces boundary artefacts, since two nearly equal values can fall into different bins. scFoundation embeds the continuous value directly, as a learnable weighted combination of embedding vectors, so no discretisation occurs and magnitude information is preserved essentially in full; the price is that depth invariance is not obtained for free and must instead be learned, which is precisely what the read-depth-aware objective is designed to teach by asking the model to translate from a downsampled to a full-depth profile. The three therefore trade information against built-in invariance, and the sparse-autoencoder analysis of these models shows each choice surfacing as a different kind of internal feature.

**Grading keywords:** Geneformer ranks, full depth invariance but loses magnitude and gaps, sensitive to ties and zeros (0.75); scGPT within-cell quantile bins, coarse magnitude with invariance but within-bin and boundary losses (0.75); scFoundation continuous embedding, magnitude preserved but invariance must be learned, which RDA supplies (0.75); the common trade of information against built-in invariance (0.25).

</details>

**Q5.** Why does RDA teach depth invariance, and what does read-depth enhancement mean at inference?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The objective constructs each training example by taking a cell with total counts T and downsampling it hierarchically to a smaller source depth S, then supplying the downsampled and partially masked profile together with two tokens recording S and T, and asking the model to predict the masked genes' values at the target depth T. The model is therefore not merely reconstructing what it was shown but translating between depths, so to reduce its loss it must learn how a profile at one depth relates to the same cell's profile at another, which is exactly depth invariance expressed as a learned mapping rather than imposed by discretisation. At inference the same mechanism can be used deliberately: supplying a cell's actual profile with S set to its true depth and T set higher asks the model for that cell's profile as it would appear if sequenced more deeply, which is what the authors call read-depth enhancement. The interpretation requires care, since what is produced is the model's expectation of a deeper measurement given what it has learned from fifty million cells, so it is an imputation shaped by the training population and not a measurement; it will regress atypical cells toward typical ones, and like any imputation it must not be used for statistical testing that assumes independent observations.

**Grading keywords:** downsample T to S, supply both as tokens, predict masked values at T, so the task is translation between depths (0.75); that forces a learned depth-invariant mapping rather than an imposed one (0.5); setting T above the true depth at inference gives read-depth enhancement (0.75); it is a population-shaped imputation, regressing atypical cells, and invalid for inference assuming independence (0.5).

</details>

**Q6.** How do the three critiques of foundation models apply to scFoundation specifically?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The perturbation critique applies directly: Ahlmann-Eltze and colleagues found that perturbation predictions built on scFoundation embeddings do not beat an additive baseline or a linear model, and that a linear predictor given those embeddings matches the deep decoder, so whatever the embeddings contain is linearly accessible and the pretraining adds little over random embeddings for this task. The zero-shot critique applies by extension rather than directly, since Kedzierska and colleagues evaluated scGPT and Geneformer rather than scFoundation, but the same question is open here because almost all of scFoundation's reported results come from fine-tuning or from plugging embeddings into task-specific models, so the quality of the frozen representation is not established. The leakage concern applies because the pretraining corpus of over fifty million human cells is large and its overlap with the evaluation datasets is not documented at study level, so wins on public atlases cannot be distinguished from recall. A fourth concern is that the paper does not cleanly separate the contribution of scale from that of the read-depth-aware objective, since both changed at once; the ablation that would settle it is the same one the critiques keep demanding, namely pretrained against randomly initialised weights under identical fine-tuning, with a corpus-size curve, on data verifiably absent from pretraining.

**Grading keywords:** perturbation critique applies directly, no gain over additive or linear baselines and linear probe matches the decoder (0.75); zero-shot critique applies by extension since results come from fine-tuning, leaving the frozen representation untested (0.75); leakage, large undocumented corpus overlapping public atlases (0.5); scale versus objective not separated; the pretrained-versus-random ablation with a corpus curve on unseen data (0.5).

</details>

**Q7.** What does it mean that a cell is a set rather than a sequence?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** In language the tokens have an order that carries meaning, so a model can be trained to predict the next token given the preceding ones and positional encodings are essential. A cell's measurement has no such order: the genes could be listed in any arrangement and the biological content would be unchanged, so there is no next token to predict and a positional encoding over gene index would encode an artefact of the annotation rather than information. Three consequences follow for model design. Positional information must either be omitted or replaced by something meaningful, which is why these models use gene-identity embeddings instead of positions. The pretraining objective cannot be autoregressive in the ordinary sense, which is why masked prediction is used, with scGPT going further by splitting genes into known and unknown subsets and masking the attention so that unknown tokens cannot see one another, thereby reproducing the information structure of autoregressive generation over an unordered set. And the architecture should ideally be permutation-equivariant, which self-attention without positional encoding naturally is, so that relabelling the gene order does not change the output. scFoundation's read-depth-aware objective fits this pattern, being a masked-regression rather than a next-token objective.

**Grading keywords:** order carries meaning in language but gene order is arbitrary, so positional encoding would encode an annotation artefact (0.75); hence gene-identity embeddings replace positions (0.5); objectives must be masked rather than autoregressive, with scGPT's attention-masked known/unknown split as the refinement (0.75); permutation equivariance of attention without positions; RDA as masked regression (0.5).

</details>

**Q8.** Why does the lack of ablations separating scale from objective matter?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The paper introduces two things simultaneously, an unusually large pretraining run over fifty million cells with around a hundred million parameters, and a novel objective that translates between sequencing depths with continuous value embeddings, so any improvement over previous models cannot be attributed to either. That matters practically because the two imply completely different conclusions for anyone building on the work: if the gains come from scale, the lesson is to collect more cells and more compute, whereas if they come from the objective, the lesson is that depth-aware training is worth adopting at any scale, which is far cheaper to act on. It matters scientifically because scaling claims in this field are contested, with the zero-shot evaluation finding that scGPT trained on the full human corpus slightly underperformed a blood-only model, so the presumption that more pretraining data helps cannot be assumed and must be shown with a curve rather than a point. The ablations required are a corpus-size series at fixed objective, an objective comparison at fixed corpus size, including masked prediction without the depth tokens and with binned or ranked values in place of continuous ones, and a randomly initialised control under identical fine-tuning, all evaluated on data verifiably absent from pretraining and reported with variability across seeds.

**Grading keywords:** two changes at once, scale and objective, so improvements are unattributable (0.75); the two imply different practical lessons, collect data versus adopt the objective (0.75); scaling is contested, with scGPT-human underperforming scGPT-blood, so a curve is needed (0.5); the required ablations, corpus-size series, objective swaps and a random-initialisation control on unseen data (0.5).

</details>

**Q9.** Design the evaluation that would establish scFoundation's value.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** I would first document the pretraining corpus at the level of individual studies and construct evaluation sets verified to be absent from it, reporting any overlapping datasets separately so that recall and generalisation are not aggregated. I would then evaluate the frozen representation zero-shot on clustering and batch integration, against the cheap highly variable gene plus principal component baseline and against scVI and Harmony at an equal tuning budget, reporting biological-conservation and batch-mixing metrics together since either is trivially maximised alone, because the central claim is that the representation is reusable and that is what zero-shot measures. For each fine-tuned task I would run the pretrained and a randomly initialised model of identical architecture under identical fine-tuning, budget, splits and several seeds, and plot performance against the amount of task-specific labelled data, since the benefit of pretraining should be largest in the low-data regime. For perturbation prediction specifically I would include the mean, additive and linear-probe baselines, score on delta metrics per perturbation rather than on expression, and report calibration as well as direction, since that is where the published critique found no advantage. To isolate the contributions I would ablate the objective and the corpus size as described, and to test read-depth enhancement I would downsample deeply sequenced cells, enhance them, and compare with the withheld true profile, including a permutation control to quantify how much apparent recovery the procedure manufactures. Throughout I would report variability rather than point estimates and release predictions so that others can rescore them.

**Grading keywords:** document the corpus at study level and build verified-unseen evaluation sets with separate reporting (0.75); zero-shot evaluation of the frozen representation against HVG, scVI and Harmony with both metric families (0.75); pretrained versus random under identical fine-tuning, with a task-data-size curve (0.75); perturbation evaluated on delta metrics per perturbation against mean, additive and linear-probe baselines (0.5); objective and corpus ablations, downsampling test of depth enhancement with a permutation control; variability and released predictions (0.5).

</details>

**Q10.** Why does transferring the language-model recipe to single-cell data require design changes? Name four.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Four differences from text each force a decision. First, genes have no natural order, so a cell is a set rather than a sequence and positional encodings are meaningless; the only meaningful identity of a position is the gene itself, which is why these models embed gene identity explicitly rather than position. Second, inputs are huge and sparse, with roughly twenty thousand genes of which the great majority are zero in any single cell, so running a full transformer over all of them wastes most of the computation on zeros; this is what scFoundation's asymmetric design addresses by letting the large encoder process only the non-zero unmasked genes, about ten per cent, while a lighter Performer-style decoder covers all nineteen thousand two hundred and sixty-four. Third, read depth varies enormously between experiments and laboratories, so the same cell sequenced twice as deeply yields roughly twice the counts and raw values are not comparable across datasets; this is a technical nuisance with no analogue in text, where no equivalent of sequencing depth distorts the tokens. Fourth, expression values are continuous rather than discrete tokens, so there is no vocabulary to predict from and the obvious workarounds, namely binning and ranking, both discard information. The important observation tying these together is that the third and fourth are not independent: binning blunts depth variation and ranking removes it entirely, so the representation choice has historically been a way of coping with depth, and scFoundation's contribution is to separate the two concerns by keeping values continuous while handling depth explicitly through its read-depth-aware objective.

**Grading keywords:** no gene order, so a cell is a set and gene identity replaces position (0.5); huge and sparse inputs, motivating the asymmetric encoder over ~10% of genes with a decoder over all 19,264 (0.75); depth varies so raw values are incomparable, with no text analogue (0.5); continuous values with no vocabulary, so binning and ranking both lose information (0.5); the tying observation that representation choice has been a depth workaround, which RDA separates (0.75).

</details>

**Q11.** Where does scFoundation sit in the lineage, and what did later models change?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It sits at the point where the field stopped discretising expression. scBERT in 2022 binned values so that a BERT-style masked-token objective would transfer unchanged; Geneformer in 2023 ranked genes and used the ordering as the representation, buying depth invariance at the cost of all magnitude information; scGPT in 2024 used binned values with a generative objective to permit flexible conditioning; and scFoundation in the same year kept values continuous and handled depth explicitly through read-depth-aware pretraining, with an asymmetric encoder–decoder making the sparsity affordable. What came afterwards changed the axis of innovation rather than the representation. Nicheformer deliberately returned to rank tokenisation, not as a regression but because it had to join dissociated and image-based spatial assays whose count scales differ so greatly that a value-based encoding would have separated the modalities by magnitude before any biology entered, and it added modality, organism and assay tokens so that the measurement context is conditioned upon rather than normalised away. TranscriptFormer went generative over the joint distribution of genes and their expression levels across twelve species spanning one point five three billion years, which makes cross-species conservation the inductive bias and yields a likelihood rather than an embedding. scPRINT changed the objective instead, combining denoising, bottleneck reconstruction and cell-label classification so that each objective's shortcut is closed by another, and read its output as a gene network from attention. The pattern worth stating is that each model's representation or objective choice follows from the specific nuisance it is trying to neutralise, so naming the nuisance is the reliable way to remember the choice.

**Grading keywords:** places scFoundation as the point where discretisation stopped, with scBERT, Geneformer and scGPT correctly characterised (0.75); Nicheformer's return to ranks for a specific cross-modality reason plus its conditioning tokens (0.75); TranscriptFormer's cross-species generative turn with the evolutionary inductive bias (0.5); scPRINT's three complementary objectives and attention-as-network (0.5); the pattern that choices follow from the nuisance being neutralised (0.25).

</details>

**Q12.** scFoundation claims drug-response prediction. What would validate that claim?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The claim is that scFoundation's embeddings improve drug-response prediction when substituted into pipelines such as DeepCDR for bulk data or SCAD for single-cell data, so validation must isolate the embedding's contribution and must use an evaluation that cannot be satisfied by memorising the training distribution. Isolating the contribution requires holding the downstream pipeline, the splits and the metric fixed while varying only the representation, with mandatory cheap baselines: highly variable gene selection with the same head, since the zero-shot evaluation literature found frozen scGPT and Geneformer embeddings frequently beaten by selecting two thousand highly variable genes; principal components of the expression matrix; and the same architecture randomly initialised and fine-tuned identically, which separates pretraining from architecture. The evaluation design matters more than the baselines, however, because drug-response data are dominated by compound-series structure and by cell-line identity. Splits must therefore be stratified and reported separately for unseen drugs, unseen cell lines, and both unseen, since these differ enormously in difficulty and a pooled figure is dominated by the easiest; and a retrieval baseline that simply returns the measured response of the most similar drug or most similar cell line must be included, because the perturbation literature has repeatedly shown such baselines to be competitive and because a model that merely recognises a chemotype would appear to succeed. Metrics should avoid the predict-the-mean degeneracy, so a mean-response predictor must be reported and performance expressed relative to it, with correlation computed per drug rather than pooled across drugs, since pooling across drugs rewards predicting which drugs are generally potent rather than which cell lines respond. Finally, since the application is prioritisation, calibrated per-prediction reliability matters as much as aggregate accuracy.

**Grading keywords:** hold pipeline, splits and metric fixed and vary only the representation (0.5); mandatory baselines, HVG with the same head citing the zero-shot findings, PCA, and random initialisation (0.75); stratified splits for unseen drugs, unseen cell lines and both, reported separately (0.75); a retrieval baseline over similar drugs or cell lines, given its demonstrated competitiveness (0.5); mean-predictor baseline with per-drug rather than pooled correlation (0.5); calibrated reliability for a prioritisation use (0.25).

</details>

**Q13.** Is read-depth enhancement a good idea?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It is a legitimate capability with a specific and serious hazard. The capability follows directly from the objective: because the model was trained to translate a profile observed at source depth S into the profile that would have been observed at target depth T, setting T greater than the observed S at inference asks what the cell would have looked like had it been sequenced more deeply, and this is a coherent question that the training task genuinely prepares the model to answer, unlike most imputation schemes which have no explicit notion of depth at all. The hazard is that an enhanced profile is a prediction wearing the appearance of a measurement. Three consequences follow. First, the values are not independent observations, since each enhanced value is a function of the other genes in that cell and of the model's parameters, so the independence assumptions underlying standard differential expression tests are violated and p-values computed on enhanced profiles are not valid; this is exactly the warning attached to MAGIC and to imputation generally, where smoothing manufactures apparent structure and inflates correlations between genes. Second, the enhancement is bounded by what the model learned, so a cell type or state unlike those in pretraining will be enhanced toward the training distribution rather than toward its own true deeper profile, which is a systematic rather than random error and is invisible in the output. Third, nothing in the output distinguishes a confidently enhanced value from a guess. The defensible uses are therefore visualisation, and as an input to a downstream model that is itself evaluated end-to-end on held-out measured data; the indefensible use is treating enhanced values as data for statistical inference. The appropriate validation is to compare enhanced shallow profiles against genuinely deeply sequenced profiles of the same cells, and to verify that a downstream conclusion drawn from enhanced data matches the conclusion drawn from deep data.

**Grading keywords:** the capability follows from the S-to-T translation objective, unlike depth-agnostic imputation (0.75); hazard one, non-independent values invalidating DE tests, with the MAGIC parallel about manufactured structure (0.75); hazard two, enhancement toward the training distribution for unfamiliar states, systematic and invisible (0.75); hazard three, no confidence signal (0.25); defensible uses, visualisation and end-to-end-evaluated input; validation against genuinely deep sequencing of the same cells (0.5).

</details>

# scFoundation: Large-Scale Foundation Model on Single-Cell Transcriptomics

**Paper:** Hao, M., Gong, J., Zeng, X. *et al.* "Large-scale foundation model on single-cell transcriptomics." *Nature Methods* 21, 1481–1491 (2024). [doi:10.1038/s41592-024-02305-7](https://doi.org/10.1038/s41592-024-02305-7)
**Lecture link:** L7, after-lecture paper (graded). Compare scGPT (L8), the zero-shot scFM evaluation (L8) and perturbation baselines (L9).
**Keywords:** foundation model, xTrimoGene, asymmetric encoder–decoder, read-depth-aware pretraining, RDA, masked regression, T and S tokens, total counts, continuous value embedding, scBERT binning, Geneformer rank, 50 million cells, 19,264 genes, 100M parameters, read-depth enhancement, drug response, perturbation

**Recent (2025–26):** [TranscriptFormer](papers/transcriptformer.md), [State](papers/state.md).


> **TL;DR.** scFoundation is a ~100M-parameter transformer pretrained on **>50M human cells** over **19,264 genes**. It uses the **xTrimoGene** asymmetric design: the encoder processes only non-zero (and unmasked) genes, and a lighter decoder covers all genes. Its **read-depth-aware (RDA)** objective feeds a cell's downsampled profile plus two total-count tokens and asks the model to recover the full-depth profile. Genes are embedded from **continuous** values, not bins or ranks.

> **🧭 EXAM USE.** scFoundation is the **continuous-value, read-depth-aware** foundation model. The three-way comparison of expression representations — Geneformer's **ranks**, scGPT's **bins**, scFoundation's **continuous values** — is the single most examinable table in the foundation-model block. Know RDA and the asymmetric encoder-decoder too.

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

**Q1 (2 pts).** Specify the inputs and outputs of RDA and the difference from MLM.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Input: a masked expression vector downsampled to depth S, plus tokens S (source total count) and T (target total count). Output: expression of masked genes at depth T, trained with MSE. MLM predicts masked discrete tokens of the same sample; RDA regresses continuous values and links different depths. **Keywords:** downsampling + S/T tokens (1), predict at T / MSE (0.5), contrast with MLM (0.5).

</details>

**Q2 (1.5 pts).** What do scBERT's and Geneformer's representations lose relative to scFoundation?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** scBERT: binning discards within-bin magnitude differences (resolution loss). Geneformer: rank encoding discards absolute expression levels and the size of differences between genes, keeping only order. **Keywords:** 0.75 each.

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

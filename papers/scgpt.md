# scGPT: A Generative Foundation Model for Single-Cell Multi-omics

**Paper:** Cui, H., Wang, C., Maan, H., Pang, K., Luo, F., Duan, N. & Wang, B. "scGPT: toward building a foundation model for single-cell multi-omics using generative AI." *Nature Methods* 21, 1470–1480 (2024). [doi:10.1038/s41592-024-02201-0](https://doi.org/10.1038/s41592-024-02201-0)
**Lecture link:** L8, paper presentation. Critiqued by the [zero-shot evaluation](papers/scfm-zeroshot.md), by the [perturbation baselines](papers/perturbation-baselines.md), and dissected by [SAEs for scFMs](papers/sae-scfms.md). Compare [Geneformer](papers/geneformer.md) (ranks) and [scFoundation](papers/scfoundation.md) (continuous values).
**Keywords:** foundation model, transformer, generative pretraining, attention mask, known and unknown genes, gene tokens, value binning, condition tokens, CLS token, CELLxGENE, 33 million cells, GEP, GEPC, ECS, DAR, gradient reversal, DSBN, fine-tuning, cell type annotation, batch integration, multi-omic integration, perturbation prediction, GEARS, gene regulatory network inference, AvgBIO

**Recent (2025–26):** [TranscriptFormer](papers/transcriptformer.md), [scPRINT](papers/scprint.md), [Nicheformer](papers/nicheformer.md).


**See also:** [GEARS](papers/gears.md) — the perturbation-prediction task and its baseline problem.


> **🧭 EXAM USE.** The archetypal single-cell foundation model. Know the three-part input embedding, why generative pretraining needs a special attention mask on unordered data, the five fine-tuning objectives by acronym, and the three published critiques.

---

## 1. Background: what "foundation model" is supposed to mean

The claim is that one model, pretrained once on an enormous unlabelled corpus, provides a representation reusable across many downstream tasks with little task-specific data — the pattern that worked for language. Transferring it to single-cell data requires solving four problems that text does not have:

| Problem | Text | Single cell |
|---|---|---|
| **Order** | Words have a sequence; "the cat sat" ≠ "sat cat the" | A cell is an unordered **set** of genes, so there is no left-to-right direction to predict along |
| **Values** | Tokens are discrete | Expression is continuous, with a huge dynamic range |
| **Scale of input** | A sentence is tens of tokens | A cell is ~20,000 genes, mostly zero |
| **Technical noise** | Minimal | Sequencing depth, batch and protocol dominate raw values |

scGPT's answers are, respectively: a **custom attention mask**, **per-cell value binning**, **gene tokens with a vocabulary**, and **condition tokens plus explicit batch objectives**.

## 2. Inputs → outputs

Each gene in a cell becomes a token whose embedding is the **sum of three parts**:

$$
h_j \;=\; \underbrace{\mathrm{emb}_g(g_j)}_{\text{which gene}} \;+\; \underbrace{\mathrm{emb}_x(x_j)}_{\text{how much}} \;+\; \underbrace{\mathrm{emb}_c(c_j)}_{\text{what condition}}
$$

| Component | Content |
|---|---|
| **Gene token** $g_j$ | A learned embedding per gene identity, from a vocabulary of tens of thousands of genes |
| **Value** $x_j$ | **Per-cell value binning**: within each cell, the non-zero log-expression values are divided into quantile bins (on the order of 51), and the bin index gets an embedding |
| **Condition tokens** $c_j$ | Batch, modality (RNA / ATAC / protein), perturbation flags |
| **`<cls>` token** | A special token whose output serves as the **cell embedding** |
| Outputs | Cell embedding, contextual gene embeddings, predicted expression, task heads |
| Pretraining corpus | **>33 million human cells** from CELLxGENE |

🧮 **Why bin within each cell rather than across the dataset?** Absolute counts depend on sequencing depth and batch, so a value of 5 means different things in a shallow and a deep cell. Ranking the cell's own non-zero values and splitting them into quantile bins makes the representation **relative to that cell**, so a gene in the top bin is in the top bin regardless of depth. The cost is resolution: within a bin all values are identical to the model, and two nearly equal values straddling a boundary land in different bins. This is the middle position between Geneformer's pure ranking (no magnitude at all) and scFoundation's continuous embedding (full magnitude, no built-in invariance).

## 3. Generative pretraining on unordered data

An autoregressive language model predicts token $n{+}1$ from tokens $1..n$, which presupposes an order. Genes have none. scGPT's solution:

1. **Split** each cell's genes randomly into a **known** set and an **unknown** set.
2. **Mask the attention** so that unknown tokens may attend to the known tokens and to themselves, but **not to other unknown tokens**. Known tokens attend among themselves freely.
3. **Predict** the expression values of the unknown genes; the loss is the mean squared error on those positions.
4. At inference the process can be **iterative**: the most confidently predicted unknown genes are moved into the known set and the procedure repeats, which mimics autoregressive generation over a set.

⚖️ This is the paper's cleanest conceptual contribution: it reproduces the *information structure* of autoregressive generation — predict the unseen from the seen, never from other unseen — without imposing a fictitious order.

## 4. Fine-tuning objectives (know these acronyms)

| Acronym | Name | What it does |
|---|---|---|
| **GEP** | Gene expression prediction | The masked-value objective carried into fine-tuning, so the model retains its expression modelling |
| **GEPC** | Gene expression prediction from cell embedding | Predict a gene's value from the `<cls>` cell embedding, forcing that single vector to summarise the whole profile |
| **ECS** | Elastic cell similarity | Pulls together pairs of cells whose embedding similarity already exceeds a threshold and pushes apart those below it, sharpening cluster structure |
| **DAR** | Domain adaptation by reverse back-propagation | A batch classifier is attached to the embedding and its gradient is **reversed** during back-propagation, so the encoder is trained to make batch unpredictable — adversarial batch removal |
| **DSBN** | Domain-specific batch normalisation | Separate batch-normalisation statistics per batch, so batch-specific scaling does not have to be absorbed by the shared weights |

Plus task-specific supervised heads: a classifier for cell-type annotation, a perturbation head for Perturb-seq prediction.

## 5. Evaluation

| Task | Datasets | Metrics | Baselines |
|---|---|---|---|
| Batch integration | PBMC 10k, perirhinal cortex, COVID-19 | scIB suite: **AvgBIO** = mean of ARI, NMI and cell-type ASW; plus batch ASW and graph connectivity | scVI, Seurat, Harmony |
| Cell-type annotation | Multiple sclerosis, pancreas, myeloid | Accuracy, macro-F1 | scBERT, TOSICA |
| Multi-omic integration | 10x Multiome PBMC, BMMC, ASAP-PBMC | scIB suite | scGLUE, Seurat v4, scMoMat |
| Perturbation | Norman, Adamson, Replogle | Pearson delta on top differentially expressed genes | GEARS, linear baselines |
| GRN inference | — | Recovery of known pathways from attention and gene embeddings | — |

## 6. The three critiques (essential for the exam)

1. **Zero-shot performance is weak.** Kedzierska *et al.* (2025) froze the model and evaluated the embeddings directly: scGPT beat highly variable gene selection on AvgBIO for only one of five datasets (PBMC 12k), and scVI and Harmony beat it on batch metrics for pancreas and PBMC. It won batch mixing only on Tabula Sapiens and the immune atlas — **both of which are in its pretraining corpus**. More pretraining data did not help: scGPT-human slightly underperformed scGPT-blood.
2. **Perturbation prediction does not beat trivial baselines.** Ahlmann-Eltze *et al.* (2025) found no advantage over an additive baseline or a linear model with gene embeddings, and that plugging scGPT's embeddings into a plain linear model matched the model's own decoder.
3. **Batch is encoded internally and increases with fine-tuning.** The sparse-autoencoder analysis found explicit batch-associated features inside scGPT, more numerous after fine-tuning, and showed that clamping them improves batch integration — direct mechanistic evidence for why the zero-shot embeddings integrate poorly.

**Further fairness issues:** scGPT is fine-tuned per task while baselines are typically run with defaults; and the gain from pretraining versus a randomly initialised model of identical architecture, fine-tuned identically, is not always ablated.

## 7. Limitations

- Value binning discards within-bin magnitude.
- Pretraining-corpus overlap with evaluation atlases.
- Heavy compute for pretraining and non-trivial compute for fine-tuning.
- Attention-derived gene networks are suggestive, not validated against perturbation data.
- Human-only corpus; composition biased toward well-studied tissues.

## 8. Exam-style questions

**Q1.** What are the three components of scGPT's input embedding?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Each gene in a cell is represented by a token whose embedding is the sum of three learned components. The first is a gene identity embedding, drawn from a vocabulary covering tens of thousands of genes, which encodes which gene the token refers to. The second is a value embedding, obtained by dividing the cell's non-zero log-expression values into quantile bins within that cell and embedding the bin index, which encodes how highly expressed the gene is relative to the rest of that cell. The third is a condition embedding, which encodes metadata such as the batch the cell came from, the modality of the measurement and any perturbation applied. A special classification token is appended whose output representation serves as the embedding of the whole cell.

**Grading keywords:** gene identity embedding from a vocabulary (0.5); binned value embedding, bins computed within the cell (0.5); condition tokens for batch, modality and perturbation (0.5); CLS token as cell embedding (0.25).

</details>

**Q2.** Why does scGPT bin expression values within each cell?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Absolute expression values depend on how deeply the cell was sequenced and on batch-specific technical factors, so the same count means different things in different cells and a model trained on raw values would have to learn to undo that variation. Dividing each cell's own non-zero values into quantile bins makes the representation relative to that cell, so a gene in the highest bin is in the highest bin regardless of the cell's depth, which gives invariance to depth and scaling by construction rather than requiring the model to learn it. The cost is a loss of resolution: all values within a bin are indistinguishable to the model, and two nearly identical values that happen to fall on opposite sides of a bin boundary are assigned to different bins, so fine quantitative differences are discarded.

**Grading keywords:** absolute values confounded by depth and batch (0.75); within-cell quantile bins give relative, depth-invariant representation (0.5); loss of within-bin resolution and boundary artefacts (0.5).

</details>

**Q3.** Name the five fine-tuning objectives and state what each is for.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Gene expression prediction carries the masked-value objective into fine-tuning so that the model does not lose its ability to model expression while adapting to a task. Gene expression prediction from the cell embedding requires a gene's value to be predicted from the single classification-token representation, which forces that vector to summarise the whole profile rather than acting as an arbitrary pooling. Elastic cell similarity pulls together pairs of cells whose embeddings are already similar beyond a threshold and pushes apart those that are not, sharpening cluster structure in the embedding. Domain adaptation by reverse back-propagation attaches a batch classifier to the embedding and reverses its gradient during back-propagation, so the encoder is trained to make the batch unpredictable, which is adversarial batch removal. Domain-specific batch normalisation maintains separate normalisation statistics for each batch, so batch-specific scaling does not have to be absorbed into the shared weights.

**Grading keywords:** all five named with correct expansions (0.75); correct purpose for each (0.75); gradient reversal explained rather than just named (0.25).

</details>

**Q4.** How does scGPT achieve generative pretraining on data that has no natural order?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** An autoregressive model predicts each token from the tokens before it, which presupposes a sequence, but the genes in a cell form an unordered set with no left-to-right direction. scGPT instead splits the genes of each cell at random into a known subset and an unknown subset and imposes an attention mask under which unknown tokens may attend to the known tokens and to themselves but not to one another, while known tokens attend among themselves freely; the model is then trained to predict the expression values of the unknown genes, with a mean squared error loss on those positions. At inference the procedure can be applied iteratively, moving the most confidently predicted unknown genes into the known set and repeating, which reproduces the information structure of autoregressive generation, namely predicting the unseen only from the seen, without imposing an artificial ordering on the genes.

**Grading keywords:** genes are an unordered set so no causal order exists (0.5); known/unknown split with an attention mask preventing unknown-to-unknown attention (0.75); MSE on unknown values, iterative refinement at inference (0.5); reproduces autoregressive information structure without an order (0.25).

</details>

**Q5.** Define AvgBIO and say why batch metrics must be reported alongside it.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** AvgBIO is the average of three biological-conservation metrics computed on an embedding against known cell-type labels: the adjusted Rand index and the normalised mutual information between clusters obtained from the embedding and the true labels, and the silhouette width with respect to cell type. It therefore measures how well cell types are separated and recovered, and it increases when the embedding preserves biology. It must be reported together with batch metrics, such as the batch silhouette, graph connectivity or the integration local inverse Simpson index, because the two objectives conflict: an embedding that makes no attempt to integrate will conserve biology perfectly while leaving batches completely separate, and an embedding that collapses all structure will mix batches perfectly while destroying biology. Only the pair of numbers describes where a method sits on that trade-off, which is why the single-cell integration benchmarking literature always reports both and often a weighted combination of them.

**Grading keywords:** mean of ARI, NMI and cell-type ASW against labels (0.75); conservation and mixing conflict, each trivially maximised alone (0.75).

</details>

**Q6.** scGPT beats baselines on batch mixing only for Tabula Sapiens and the immune atlas. Why is that suspicious?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Both of those datasets are part of the CELLxGENE corpus on which scGPT was pretrained, so the model has already seen those cells and may have memorised their structure, including the particular batch structure that integration is being asked to remove; good performance there therefore does not demonstrate generalisation and is not comparable with the baselines, which saw only the target dataset. The pattern is additionally suspicious because it is exactly the pattern leakage would produce: strong performance confined to the seen datasets and weaker performance on the unseen ones, where highly variable gene selection, scVI and Harmony win. A sound evaluation requires pretraining corpora to be documented at study level, benchmarks to be constructed from datasets verifiably absent from them, and results to be reported separately for seen and unseen data so that any memorisation effect is visible rather than aggregated away.

**Grading keywords:** both datasets are in the pretraining corpus, so memorisation is possible (0.75); the pattern of strong-only-on-seen is what leakage predicts (0.5); documented corpora, verified-unseen benchmarks, seen-versus-unseen reporting (0.5).

</details>

**Q7.** The sparse-autoencoder analysis found batch features inside scGPT that increase after fine-tuning. Explain the mechanism and why it matters.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Fine-tuning optimises a loss computed on data that contains batch effects, so representing which batch a cell came from genuinely helps the model to reduce that loss, for instance by predicting the batch-specific expression level of a gene; the model therefore allocates internal directions to batch identity and does so more as fine-tuning proceeds. The sparse autoencoder makes this visible by decomposing the residual stream into sparse features, among which features whose activation aligns with batch labels can be identified and ranked by adjusted mutual information. It matters first because it explains mechanistically why the zero-shot embeddings integrate poorly, since batch information is explicitly present rather than merely residual, and second because it provides a handle: clamping the top batch features to a negative value improves integration metrics for fine-tuned models without large losses in biological conservation, although the total score peaks at an intermediate number of clamped features because beyond that point the features being removed also carry cell-type information.

**Grading keywords:** representing batch reduces the fine-tuning loss, so capacity is allocated to it (0.75); SAE decomposition identifies and ranks batch features by AMI (0.5); explains poor zero-shot integration and provides a steering handle, with the peak at intermediate clamping (0.75).

</details>

**Q8.** How would you design the ablation that isolates the benefit of pretraining?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The comparison must change only whether the weights came from pretraining. I would take the identical architecture, tokenisation and fine-tuning procedure, and train one copy from the pretrained checkpoint and another from random initialisation, giving both the same number of fine-tuning epochs, the same hyperparameter search budget and the same data splits, and repeating each over several seeds so that the difference can be compared with run-to-run variability. To separate the contribution of the pretraining data from that of merely having been pretrained on something, I would add a third arm pretrained on a corpus of matched size whose structure has been destroyed, for instance with gene labels permuted within cells, and a fourth pretrained on a much smaller corpus, which gives a data-scale curve rather than a single point. Evaluation should use datasets verifiably absent from every pretraining corpus, and should report zero-shot and fine-tuned performance separately, since the paper's claims concern fine-tuning while much of the criticism concerns the frozen representation. The decisive outcome is whether the pretrained arm exceeds the randomly initialised arm by more than the seed variability on unseen data.

**Grading keywords:** identical architecture and fine-tuning, pretrained versus random initialisation, matched budget and seeds (0.75); permuted-corpus and smaller-corpus arms to separate data from procedure (0.5); verified-unseen evaluation data (0.5); zero-shot and fine-tuned reported separately, with an explicit decision criterion (0.5).

</details>

**Q9.** A reviewer says scGPT's advantages come from fine-tuning rather than from being a foundation model. Argue both sides.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** In support of the reviewer: the independent zero-shot evaluation shows that the frozen embeddings are often beaten by selecting two thousand highly variable genes, and are beaten by scVI and Harmony on batch metrics for several datasets, which is the opposite of what a general-purpose representation should deliver; the advantages the paper reports arise after task-specific fine-tuning with several auxiliary objectives, including explicitly adversarial batch removal, so they may reflect a well-engineered supervised pipeline rather than transferred knowledge; scaling the pretraining corpus from blood to the full human atlas did not improve results; and on perturbation prediction the model fails to beat an additive baseline, while a linear model given its embeddings performs as well as its own decoder. Against the reviewer: the paper's claim was always about transfer through fine-tuning, which is also how pretrained language models are used in practice, and the relevant question is whether pretraining provides a better starting point than random initialisation under equal fine-tuning, which is a different comparison from the zero-shot one; there is also evidence that the representation contains real structure, since the sparse-autoencoder analysis recovers interpretable cell-type and marker features and since clamping identified features steers the model in predictable ways. The resolution is empirical and requires the ablation the reviewer's objection implies, namely pretrained against randomly initialised weights under identical fine-tuning on data absent from the pretraining corpus, with several seeds; absent that, the honest statement is that scGPT is a strong fine-tuned model whose zero-shot representation is not yet competitive.

**Grading keywords:** for: zero-shot losing to HVG and to scVI/Harmony, gains follow task-specific fine-tuning with adversarial objectives, no gain from more data, perturbation failure (0.75); against: the claim concerns transfer via fine-tuning as in language models, and SAE evidence shows real interpretable structure (0.75); resolution: the pretrained-versus-random ablation on unseen data, with the interim honest verdict (0.5).

</details>

# Geneformer: Transfer Learning from a Human Single-Cell Corpus

**Paper:** Theodoris, C. V., Xiao, L., Chopra, A., Chaffin, M. D., Al Sayed, Z. R., Hill, M. C., Mantineo, H., Brydon, E. M., Zeng, Z., Liu, X. S. & Ellinor, P. T. "Transfer learning enables predictions in network biology." *Nature* 618, 616–624 (2023). [doi:10.1038/s41586-023-06139-9](https://doi.org/10.1038/s41586-023-06139-9)
**Lecture link:** L8 (foundation models). The model benchmarked in the [zero-shot scFM evaluation](papers/scfm-zeroshot.md), in [perturbation baselines](papers/perturbation-baselines.md) and dissected in [SAEs for scFMs](papers/sae-scfms.md). Compare [scGPT](papers/scgpt.md) (value binning) and [scFoundation](papers/scfoundation.md) (continuous values).
**Keywords:** rank value encoding, Genecorpus-30M, masked language modelling, BERT, transformer, attention, context-aware embeddings, gene embeddings, cell embeddings, fine-tuning, zero-shot, in silico deletion, in silico perturbation, network biology, dosage-sensitive genes, chromatin dynamics, network hierarchy, cardiomyopathy, limited data settings

**2026:** [representation geometry](papers/representation-geometry.md).


**Recent (2025–26):** [TranscriptFormer](papers/transcriptformer.md), [scPRINT](papers/scprint.md), [Nicheformer](papers/nicheformer.md).


> **TL;DR.** Geneformer is a BERT-style transformer pretrained on **Genecorpus-30M**, about 30 million human single cells, using **masked language modelling**. Its distinguishing choice is the input representation: each cell becomes a **rank-ordered list of genes**, sorted by expression normalised by each gene's median across the corpus, so the model sees *which genes are relatively more active in this cell* rather than absolute values. The paper's claim is **transfer learning for network biology**: fine-tuning on small datasets predicts dosage-sensitive genes, chromatin-dynamics regulators and network hierarchy, and **in silico deletion** of genes from a cell's rank list identifies therapeutic targets, demonstrated in cardiomyopathy.

---

## 1. Background: the limited-data problem

Most interesting biological questions have few labelled examples: a disease cohort has tens of patients, a perturbation screen covers a few hundred genes. Network-biology questions in particular — which genes are dosage-sensitive, which regulators shift chromatin state — are asked about systems with very little labelled data.

The paper's thesis is that a model pretrained on a very large unlabelled corpus can transfer a general representation of gene networks to these small tasks, in the way that pretrained language models transfer to small text tasks.

## 2. Inputs → outputs: rank value encoding

| | Content |
|---|---|
| Input | A cell, represented as an **ordered sequence of gene tokens**: genes sorted in decreasing order of expression after dividing each gene's expression by its **median expression across the corpus**, then truncated to a fixed context length (2,048 genes in the original model) |
| Pretraining objective | **Masked language modelling**: a fraction of the gene tokens is masked and the model predicts the identity of the masked genes from the remaining context |
| Outputs | Contextual **gene embeddings** (one per gene token in that cell), a **cell embedding** (pooled), and fine-tuned task heads |
| Corpus | **Genecorpus-30M**, about 30 million human single cells spanning many tissues, excluding cells with high mutational burden |

🧮 **Why normalise by the corpus median before ranking?** Without normalisation the rank list of nearly every cell would be dominated by ubiquitously high-expressed genes such as ribosomal and mitochondrial genes, which carry little information about cell identity. Dividing by each gene's median across the corpus converts the value into "how high is this gene *for this gene*", so a moderately expressed but cell-type-restricted transcription factor can outrank a highly expressed housekeeping gene.

⚖️ **What rank encoding buys and costs.**

| Buys | Costs |
|---|---|
| **Invariance to sequencing depth and scaling**: doubling all counts leaves the ranking unchanged, so no explicit normalisation or batch scaling is needed | **Discards magnitude entirely**: only order survives, so the model cannot distinguish a twofold from a tenfold difference, and cannot represent absolute expression level |
| Robust to the multiplicative technical noise typical of scRNA-seq | **Ties and zeros** are handled arbitrarily; the vast majority of genes are zero in a given cell and are simply absent from the list |
| Turns a continuous vector into a token sequence, so standard transformer machinery applies directly | Truncation to a context length drops low-ranked genes entirely |

The SAE analysis of Geneformer makes this concrete: its features were found to track **token position**, which is precisely what one expects when position in the list *is* the expression signal.

## 3. Method and training

A BERT-style encoder with masked-token prediction, trained with the usual recipe. Attention weights and embeddings are then used in two ways: **fine-tuning**, where a task head is added and the whole model is updated on a small labelled dataset, and **in silico perturbation**, where a gene is deleted from (or inserted into) a cell's rank list and the shift in the resulting cell embedding is measured.

🧮 **In silico deletion, concretely.** Remove gene $g$ from the cell's token sequence, re-embed, and measure the distance the cell embedding moves, optionally in the direction of a reference state (for example from diseased toward healthy). Genes whose deletion moves cells toward the healthy state are nominated as therapeutic targets. Note that deletion here means *removal from the rank list*, which is a model-space operation, not a simulated knockout with downstream consequences.

## 4. Results as the paper presents them

- **Fine-tuning on small datasets** outperforms task-specific models trained from scratch, across tasks including dosage-sensitive gene prediction, chromatin-dynamics regulator prediction and network-hierarchy prediction, with the margin largest when labelled data are scarcest, which is the central claim.
- **Context awareness:** the same gene receives different embeddings in different cell contexts, which the authors use to argue the model has learned context-dependent network membership rather than a static gene dictionary.
- **Cardiomyopathy application:** in silico deletion in cardiomyocytes from patients nominates candidate targets, and selected candidates were validated experimentally in a cardiomyocyte model, which is the paper's strongest evidence because it goes beyond held-out prediction.

## 5. Limitations and the critical literature

This is the part worth knowing for an exam, because Geneformer is the most heavily re-evaluated single-cell foundation model.

- **Zero-shot embeddings are weak.** Kedzierska and colleagues found that without fine-tuning, Geneformer's cell embeddings lose to simply selecting 2,000 highly variable genes on clustering metrics, and that Geneformer ranked **last** on batch mixing among the methods compared. Its reported median rank correlation for gene-expression reconstruction was 0.56.
- **Perturbation prediction does not beat trivial baselines.** Ahlmann-Eltze and colleagues found that Geneformer, given a linear decoder, did not beat additive or no-change baselines, and that it predicted far **more synergistic interactions** than other models, most of which were wrong — a useful illustration that predicting more interactions inflates recall without precision.
- **Pretraining overlap.** Part of the Pancreas evaluation data was in Geneformer's pretraining corpus, so apparent generalisation must be interpreted carefully.
- **Rank encoding loses magnitude**, as above, which the scFoundation authors make a central criticism.
- **In silico deletion is a model-space operation**, so a nominated target is a hypothesis about the model's representation, not a simulated biological knockout; the cardiomyopathy validation is what makes the claim credible, and it covers only a few genes.
- The pretraining corpus inherits the composition biases of public single-cell data.

## 6. Exam-style questions

**Q1.** Describe Geneformer's rank value encoding.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Each cell is converted into an ordered sequence of gene tokens rather than a vector of expression values. The expression of every gene in the cell is first divided by that gene's median expression across the whole pretraining corpus, and the genes are then sorted in decreasing order of this normalised value and truncated to the model's context length. The position of a gene in the resulting list is therefore the only expression information the model receives: genes that are unusually high for themselves in this particular cell appear near the front, while ubiquitously expressed genes are demoted because their median is also high, and genes that are zero in the cell are simply absent.

**Grading keywords:** divide by corpus-wide median per gene (0.5); sort in decreasing order and truncate to context length (0.5); position encodes expression, housekeeping genes demoted, zeros absent (0.5).

</details>

**Q2.** What is the pretraining objective and what corpus was used?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The objective is masked language modelling in the style of BERT: a fraction of the gene tokens in a cell's rank-ordered sequence is masked, and the model is trained to predict the identity of those masked genes from the remaining context, so it must learn which genes co-occur at similar relative expression in similar cellular contexts. The corpus is Genecorpus-30M, approximately thirty million human single cells drawn from many tissues from public data, with cells carrying high mutational burden excluded.

**Grading keywords:** masked token prediction over gene tokens, BERT-style (0.75); Genecorpus-30M, about 30 million human cells across tissues (0.75).

</details>

**Q3.** Why divide by each gene's corpus median before ranking?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Without that normalisation, the top of nearly every cell's rank list would be occupied by the same genes, namely ribosomal, mitochondrial and other ubiquitously high-expressed transcripts, because they are highly expressed in essentially all cells; the ranking would therefore carry very little information about what distinguishes one cell from another. Dividing each gene's expression by its median across the corpus re-expresses it as how high that gene is relative to its own typical level, so a transcription factor that is only moderately expressed in absolute terms but restricted to one lineage rises to the front of the list in cells of that lineage, and the ranking becomes informative about cell identity rather than about overall transcriptional output.

**Grading keywords:** otherwise housekeeping genes dominate every list (0.75); normalisation gives relative-to-own-median, revealing cell-type-restricted genes (0.75).

</details>

**Q4.** Compare Geneformer's expression representation with scGPT's and scFoundation's, and state what each loses.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Geneformer represents expression purely by the rank of a gene within a cell, so it loses magnitude entirely: the model cannot distinguish a twofold from a tenfold difference, nor know the absolute level of any gene, and genes absent from the truncated list carry no representation at all. scGPT discretises expression into quantile bins computed within each cell and adds a bin embedding to each gene token, so it retains a coarse notion of magnitude but loses resolution within a bin, and values near a bin boundary can be assigned to different bins despite being nearly identical. scFoundation embeds the continuous value directly through a learned weighted combination of embedding vectors and additionally supplies total-count tokens, so it loses the least information about magnitude and sequencing depth, at the cost of a more complex representation that must itself learn to be robust to technical variation rather than being invariant by construction.

**Grading keywords:** rank loses magnitude and absolute level (0.5); binning retains coarse magnitude, loses within-bin resolution and has boundary artefacts (0.5); continuous value embedding with depth tokens loses least but is not invariant by construction (0.5).

</details>

**Q5.** Explain in silico deletion in Geneformer and state precisely what it does and does not simulate.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** In silico deletion removes a chosen gene's token from a cell's rank-ordered input sequence, re-runs the model, and measures how far the resulting cell embedding moves, often projected onto the direction from a diseased toward a healthy reference state so that genes whose removal shifts cells toward health can be nominated as therapeutic targets. What this simulates is the effect on the model's internal representation of no longer observing that gene in the cell's expression ranking. What it does not simulate is a biological knockout: the expression of all other genes is left exactly as measured, so none of the downstream transcriptional consequences that a real knockout would produce are modelled, and the operation does not distinguish a gene whose loss causes a cascade from a gene that is merely a marker of the state. The nominated targets are therefore hypotheses about the model's representation, which is why the experimental validation in the cardiomyopathy model is the part of the claim that carries weight.

**Grading keywords:** remove token, re-embed, measure embedding shift toward a reference state (0.75); simulates absence from the observation, not a knockout with downstream effects (0.75); cannot separate causal gene from marker, hence need for validation (0.5).

</details>

**Q6.** Geneformer ranked last on batch mixing in the zero-shot evaluation. Reconcile this with its reported fine-tuning success.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The two assessments measure different things. The paper's claims concern fine-tuning, where a task head is added and the model's weights are updated on a labelled dataset, so the representation is reshaped for the task and is additionally exposed to that dataset's own structure; its central claim is that this works better than training from scratch when labels are scarce, which is a claim about transfer during adaptation. The zero-shot evaluation freezes the model and uses its embeddings directly, asking whether pretraining alone yields a representation in which cell types separate and batches mix, and there Geneformer performed worst on batch mixing and was beaten by highly variable gene selection. Both can be true: pretraining can provide a useful initialisation that fine-tuning exploits while still producing embeddings that, untouched, encode dataset and batch structure prominently, which the sparse-autoencoder analysis makes concrete by identifying explicit batch-associated features inside such models.

**Grading keywords:** fine-tuning reshapes the representation and sees the target data, zero-shot does not (0.75); both can hold, initialisation useful yet raw embeddings batch-dominated (0.75); SAE evidence of explicit batch features (0.25).

</details>

**Q7.** In the perturbation benchmark Geneformer predicted far more synergistic interactions than other models, most of them wrong. What general lesson does this illustrate?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It illustrates that the number of positive predictions a method makes is itself a parameter, and that a method which predicts more events will appear more sensitive on any recall-based summary while being less precise, so comparisons must be made at matched precision or across the full trade-off curve rather than by counting discoveries. In that benchmark most true genetic interactions were buffering, so a model that liberally predicts synergy is making many claims in the direction that is rarely correct, and reporting only how many interactions it detected would flatter it. The practical consequence is that interaction-detection results should be reported as true-positive rate against false-discovery proportion, as the authors did, and that an apparent advantage in the number of detected effects should always prompt the question of what the corresponding precision is.

**Grading keywords:** number of predictions is a free parameter, recall rises as precision falls (0.75); class imbalance toward buffering makes liberal synergy predictions mostly wrong (0.5); report TPR against false-discovery proportion rather than counts (0.5).

</details>

**Q8.** Part of the Pancreas evaluation data was inside Genecorpus-30M. Explain the problem and how you would fix the evaluation.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** If cells from the evaluation dataset were part of the pretraining corpus, the model may have memorised the structure of that specific dataset, so good performance on it does not demonstrate generalisation to new data, and the comparison against baselines trained only on the target dataset is biased in the model's favour. The problem is particularly awkward for zero-shot claims, because the whole point of a zero-shot evaluation is that the model has not seen the data. To fix it I would construct benchmark datasets that are verifiably absent from every compared model's pretraining corpus, which requires the corpora to be documented at the level of individual studies, and would report results separately for seen and unseen datasets so that any memorisation effect is visible; where new data cannot be obtained, holding out entire donors or studies rather than random cells at least prevents the easiest form of leakage.

**Grading keywords:** memorisation means performance is not generalisation, baselines disadvantaged (0.75); contradicts the premise of zero-shot evaluation (0.25); documented corpora, verified-unseen benchmarks, seen-versus-unseen reporting, study-level holdout (0.75).

</details>

**Q9.** A clinician asks whether Geneformer can nominate a drug target from a small patient cohort of a rare disease. Give a complete, honest answer.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** In principle this is the setting the paper was designed for, since its central claim is that pretraining on thirty million cells lets a model be fine-tuned usefully on very small labelled datasets, and the cardiomyopathy work is a concrete precedent in which in silico deletion nominated candidates that were then validated in a cardiomyocyte model. In practice I would set expectations carefully. The in silico deletion is a model-space operation that removes a gene from the cell's expression ranking without simulating any downstream consequence, so it cannot distinguish a causal driver from a marker of the diseased state, and independent re-evaluations have shown that this family of models does not beat simple additive or linear baselines at predicting perturbation outcomes and that their untouched embeddings can be dominated by batch and dataset structure. I would therefore treat any nomination as a ranked hypothesis list rather than a prediction, insist on comparing it against a straightforward differential-expression and network-centrality baseline on the same cohort to show that the model adds anything, check that the result is stable across donors and embedding choices, and plan direct experimental perturbation in a relevant cell model as the actual test, since that is what carried the original claim.

**Grading keywords:** correct statement of the intended use case and the cardiomyopathy precedent (0.5); in silico deletion does not simulate knockout, cannot separate driver from marker (0.75); cite the perturbation-baseline and zero-shot critiques (0.5); demand simple baselines, stability checks and experimental validation (0.5).

</details>

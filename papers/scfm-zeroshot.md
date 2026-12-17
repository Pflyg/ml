# Zero-Shot Evaluation of Single-Cell Foundation Models

**Paper:** Kedzierska, K. Z., Crawford, L., Amini, A. P. & Lu, A. X. "Zero-shot evaluation reveals limitations of single-cell foundation models." *Genome Biology* 26, 101 (2025). [doi:10.1186/s13059-025-03574-x](https://doi.org/10.1186/s13059-025-03574-x) (preprint 2023).
**Lecture link:** L8 (foundation models — the critique). Evaluates [scGPT](papers/scgpt.md) and [Geneformer](papers/geneformer.md); read alongside [perturbation baselines](papers/perturbation-baselines.md) and [SAEs for scFMs](papers/sae-scfms.md).
**Keywords:** zero-shot, frozen embeddings, highly variable genes, HVG baseline, scVI, Harmony, AvgBIO, ARI, NMI, ASW, batch ASW, graph connectivity, clustering, batch integration, denoising, pretraining data leakage, Tabula Sapiens, immune atlas, pancreas, PBMC, scGPT-human versus scGPT-blood, scaling, fine-tuning confound

**2026:** [representation geometry](papers/representation-geometry.md) — were we reading the wrong layer? · [the scFM GRN benchmark](papers/scfm-grn-benchmark.md).


**Recent (2025–26):** [scPRINT](papers/scprint.md), [TranscriptFormer](papers/transcriptformer.md), [pathology foundation models](papers/pathology-foundation-models.md).


> **🧭 EXAM USE.** This is the paper that asks the only fair question about foundation models: **without fine-tuning, is the representation any good?** Know the baselines, the headline numbers, and the leakage argument.

---

## 1. The logic of the evaluation

A foundation model's selling point is a **reusable representation**: pretrain once, then use the embedding for many tasks. If that claim is true, the **frozen** embedding should be good on its own. But published evaluations almost always fine-tune the model per task, which confounds two things:

| What fine-tuning adds | What pretraining was supposed to add |
|---|---|
| Task-specific supervision, auxiliary losses (including explicit adversarial batch removal), hyperparameter search on the target data | A general-purpose representation of cell state |

A fine-tuned model that outperforms Harmony might simply be a well-engineered supervised pipeline. **The zero-shot setting isolates the pretraining contribution** by freezing the weights and using the embeddings directly.

## 2. Setup

| | |
|---|---|
| **Models** | scGPT (variants including scGPT-human and scGPT-blood), Geneformer |
| **Tasks** | Cell-type clustering, batch integration, denoising |
| **Datasets** | Five, including pancreas, PBMC 12k, Tabula Sapiens, an immune atlas, and a lung dataset — chosen to span tissues and batch structures |
| **Baselines** | **Highly variable gene selection** (pick ~2,000 HVGs, scale, PCA — a few lines of code), **scVI**, **Harmony** |
| **Metrics** | **AvgBIO** = mean(ARI, NMI, cell-type ASW) for biological conservation; batch ASW, graph connectivity and related scIB batch metrics for mixing |

⚖️ **Why HVG is the right baseline.** It is what every practitioner does by default, it requires no training, and it takes seconds. A foundation model trained on 33 million cells that does not beat it has not demonstrated value. Including scVI and Harmony then tests against actual methods rather than only against a floor.

## 3. Results

1. **Clustering.** scGPT beat the HVG baseline on AvgBIO for only **one of five** datasets (PBMC 12k). Geneformer was similarly unimpressive. For the rest, selecting two thousand variable genes and running PCA was as good or better.
2. **Batch integration.** scVI and Harmony beat scGPT on batch metrics for pancreas and PBMC. scGPT won batch mixing only on **Tabula Sapiens** and the **immune atlas**.
3. **The leakage observation.** Those two datasets are **in scGPT's CELLxGENE pretraining corpus**. The pattern — wins confined to seen data, losses on unseen data — is exactly what memorisation predicts, so the wins cannot be read as generalisation.
4. **Scaling did not help.** **scGPT-human**, pretrained on the full human corpus, slightly *underperformed* **scGPT-blood**, pretrained on far less data, on blood-related tasks. More pretraining data did not produce a better representation.
5. **Denoising** showed no consistent advantage either.
6. **Instability.** Performance varied with preprocessing choices and across datasets in ways that make a single reported number unreliable.

## 4. Why the zero-shot setting can be attacked — and the reply

**The objection:** language models are not used zero-shot either; the claim was always about transfer *through* fine-tuning, so judging the frozen embedding is judging the wrong thing.

**The reply:** (i) the papers themselves advertise general-purpose cell representations, and representation quality is exactly what zero-shot measures; (ii) if all the value appears only after task-specific fine-tuning with adversarial batch objectives, then the honest comparison is pretrained-versus-randomly-initialised weights under identical fine-tuning, an ablation that is frequently missing; (iii) many practical uses — querying an atlas, transferring labels, embedding a new dataset for exploration — *are* zero-shot uses.

## 5. What a fair benchmark would require

1. **Document pretraining corpora at study level**, so overlap can be checked.
2. **Build evaluation sets from data verifiably absent** from every model's corpus; report seen and unseen results separately.
3. **Always include cheap baselines** (HVG, PCA) alongside method baselines (scVI, Harmony).
4. **Equalise tuning budget** between the model and the baselines.
5. **Report the pretrained-versus-random-initialisation ablation** under identical fine-tuning, over several seeds.
6. **Report both conservation and mixing metrics**, since each is trivially maximised alone.
7. **Report variability** across seeds and preprocessing, not a single number.

## 6. Limitations of this paper

- Two models and five datasets — a snapshot of a fast-moving field; newer models may behave differently.
- Zero-shot is one regime; the paper does not resolve what happens under matched-budget fine-tuning, which is the ablation it calls for.
- scIB metrics have their own biases, and AvgBIO depends on the quality of the cell-type labels used as truth.
- Leakage is inferred from corpus membership rather than demonstrated by a memorisation test such as reconstruction of held-out cells.

## 7. Exam-style questions

**Q1.** What is the zero-shot setting and why does it isolate the pretraining contribution?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** In the zero-shot setting the pretrained model's weights are frozen and its embeddings are extracted and used directly for the downstream task, with no gradient updates and no task-specific supervision of any kind. It isolates the contribution of pretraining because anything the model achieves must come from what pretraining put into the representation, whereas in the usual fine-tuned evaluation the model additionally receives labelled data from the target task, auxiliary objectives that in scGPT's case include explicitly adversarial batch removal, and a hyperparameter search conducted on the target data, so a good result cannot be attributed to pretraining rather than to that task-specific engineering. Since the central claim of a foundation model is that one pretraining run yields a reusable general-purpose representation, the frozen embedding is precisely the object the claim is about.

**Grading keywords:** weights frozen, embeddings used directly, no task supervision (0.5); fine-tuning confounds supervision, auxiliary adversarial objectives and tuning with pretraining (0.75); the claim being tested is about a reusable representation (0.5).

</details>

**Q2.** What is the HVG baseline and why is it the right comparison?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The highly variable gene baseline consists of normalising the counts, selecting roughly two thousand genes with the greatest variance beyond what their mean expression implies, scaling them and taking principal components, which is the standard first step of nearly every single-cell analysis and requires no training at all, running in seconds on a laptop. It is the right comparison because it represents what a practitioner would do in the absence of the model, so it establishes the threshold a new method must exceed to be worth adopting; a model pretrained on tens of millions of cells that does not beat a few lines of standard preprocessing has not demonstrated that the pretraining added anything usable. Comparing additionally against scVI and Harmony is necessary so that the model is tested against real methods rather than only against a floor, but the cheap baseline is the more informative of the two because it is the one that is free.

**Grading keywords:** normalise, select ~2000 HVGs, scale, PCA, no training (0.5); it is the practitioner's default and therefore the adoption threshold (0.75); scVI and Harmony added as method baselines, but the cheap baseline is decisive (0.5).

</details>

**Q3.** State the paper's main quantitative findings.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** On cell-type clustering, scGPT exceeded the highly variable gene baseline on the AvgBIO score for only one of the five datasets evaluated, namely PBMC twelve thousand, and Geneformer performed comparably poorly, so standard preprocessing was as good or better in the great majority of cases. On batch integration, scVI and Harmony outperformed scGPT on batch metrics for the pancreas and PBMC datasets, and scGPT achieved better batch mixing only on Tabula Sapiens and the immune atlas. Scaling the pretraining corpus did not help: scGPT-human, pretrained on the full human corpus, slightly underperformed scGPT-blood, pretrained on far less data, on blood tasks. Denoising showed no consistent advantage, and performance varied appreciably with preprocessing choices and across datasets, so single reported numbers are not reliable.

**Grading keywords:** beats HVG on only 1 of 5 for clustering, PBMC 12k (0.5); scVI and Harmony win on pancreas and PBMC batch metrics, scGPT wins only on Tabula Sapiens and the immune atlas (0.5); scGPT-human slightly worse than scGPT-blood (0.5); no consistent denoising gain, high variability (0.25).

</details>

**Q4.** Explain the leakage argument in full.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The two datasets on which scGPT achieved better batch mixing than the baselines, Tabula Sapiens and the immune atlas, are both part of the CELLxGENE collection on which the model was pretrained, so the model had already seen those cells during pretraining. It may therefore have memorised their structure, including the particular batch structure that integration is being asked to remove, which means its performance there measures recall rather than generalisation and is not comparable with baselines that saw only the target dataset. The argument is strengthened by the shape of the result: wins are confined to the datasets in the corpus and losses occur on those outside it, which is exactly the pattern memorisation predicts and is hard to explain if the representation were genuinely general. Establishing this properly would require pretraining corpora to be documented at the level of individual studies, evaluation data to be verified as absent from them, and seen and unseen results to be reported separately rather than aggregated; the paper's inference rests on corpus membership rather than on a direct memorisation test, which is a fair caveat but does not remove the concern.

**Grading keywords:** both winning datasets are in the CELLxGENE pretraining corpus (0.5); memorisation including of batch structure makes the comparison unfair (0.75); the win-on-seen, lose-on-unseen pattern is what leakage predicts (0.5); remedy by documented corpora, verified-unseen data, separate reporting; caveat that leakage is inferred (0.5).

</details>

**Q5.** Why is it significant that scGPT-human underperformed scGPT-blood?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The justification for pretraining on tens of millions of cells rests on a scaling expectation imported from language modelling, namely that more data produces a better and more general representation, and that expectation is the main argument for the expense of building these models. Finding that the model trained on the full human corpus is slightly worse on blood tasks than the one trained on a much smaller blood-specific corpus directly contradicts it, and suggests either that the additional data mostly adds heterogeneity the model cannot exploit, that the architecture or tokenisation saturates well below the corpus size, or that domain-specific pretraining is simply more valuable than scale for a given application. The practical implication is important: if scale is not buying generality, then the sensible strategy is smaller, domain-matched pretraining rather than ever-larger atlases, and claims about scaling in this field require their own empirical scaling curves rather than analogy to language.

**Grading keywords:** scaling is the core justification for the expense (0.5); the result contradicts it, more data gave slightly worse blood performance (0.75); possible explanations: unexploited heterogeneity, architectural saturation, domain match beating scale (0.5); implication that scaling claims need their own curves (0.5).

</details>

**Q6.** Someone objects that zero-shot is the wrong test. Give the objection and the reply.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The objection is that pretrained language models are not deployed with frozen weights either, since the entire paradigm is pretrain-then-adapt, so judging a model by its frozen embedding tests a regime nobody uses and sets up a strawman; on this view the relevant claim was always that pretraining provides a better starting point for fine-tuning, and the zero-shot numbers are therefore beside the point. The reply has three parts. First, the papers themselves advertise general-purpose cell representations and interpretable embeddings, and representation quality is exactly what the zero-shot setting measures, so the test matches the claim as made. Second, if the value appears only after fine-tuning with task supervision and adversarial batch objectives, then the comparison that establishes the value of pretraining is pretrained against randomly initialised weights under identical fine-tuning and an equal tuning budget, which is an ablation these papers often omit, so the objection relocates the burden of proof rather than discharging it. Third, several of the most common practical uses, such as embedding a new dataset for exploration, querying an atlas for similar cells, or transferring labels from a reference, genuinely are zero-shot uses, so the regime is not hypothetical.

**Grading keywords:** objection stated fairly as pretrain-then-adapt being the paradigm (0.5); reply 1, the papers claim general-purpose representations, which zero-shot measures (0.5); reply 2, the burden shifts to the pretrained-versus-random ablation, usually missing (0.75); reply 3, atlas querying, label transfer and exploration are real zero-shot uses (0.5).

</details>

**Q7.** Why must conservation and mixing metrics always be reported together?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The two families measure opposing properties and each can be maximised trivially at the expense of the other, so either alone is uninformative. A biological-conservation score such as AvgBIO, the mean of the adjusted Rand index, the normalised mutual information and the cell-type silhouette, is maximised by an embedding that separates cell types perfectly and makes no attempt whatever to integrate, which is exactly what no correction at all produces when batches are strongly separated; a mixing score such as the batch silhouette, graph connectivity or the integration local inverse Simpson index is maximised by an embedding that collapses everything into a single cloud, which destroys all biology. A method can therefore be made to look excellent on either axis by choosing where to sit on the trade-off, and only the pair of numbers describes that position. This is also why the single-cell integration benchmarking literature reports both and often a weighted combination, and why a paper quoting one of them alone should be read with suspicion.

**Grading keywords:** the two measure opposing properties (0.5); conservation maximised by no integration (0.5); mixing maximised by collapsing everything (0.5); only the pair locates the method on the trade-off, hence scIB practice (0.5).

</details>

**Q8.** Design the definitive experiment to settle whether pretraining helps.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The experiment must vary only the origin of the weights. I would take the identical architecture, tokenisation, preprocessing and fine-tuning procedure and train one arm from the pretrained checkpoint and another from random initialisation, giving both the same number of epochs, the same hyperparameter search budget and the same data splits, and repeating each over several seeds so that any difference can be judged against run-to-run variability. To separate the contribution of the pretraining data from the mere fact of having been pretrained, I would add an arm pretrained on a corpus of matched size whose structure has been destroyed, for instance by permuting gene labels within cells, and further arms pretrained on progressively smaller corpora so that the result is a data-scale curve rather than a single point. Evaluation would use datasets verified to be absent from every pretraining corpus, with the corpora documented at study level, and would report zero-shot and fine-tuned performance separately, both conservation and mixing metrics, and the cheap highly variable gene baseline alongside scVI and Harmony. The decision criterion stated in advance would be whether the pretrained arm exceeds the randomly initialised arm by more than the seed-to-seed variability on verifiably unseen data, in both regimes.

**Grading keywords:** identical architecture and fine-tuning, pretrained versus random, matched budget and multiple seeds (0.75); permuted-corpus arm and a data-scale curve (0.5); verified-unseen evaluation data with documented corpora (0.5); both regimes and both metric families with cheap and method baselines (0.5); pre-stated decision criterion against seed variability (0.25).

</details>

**Q9.** Write the paragraph you would add to a foundation-model paper's limitations section in light of this work.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** I would state that the reported gains are obtained after task-specific fine-tuning, which includes auxiliary objectives such as adversarial batch removal and a hyperparameter search conducted on the target data, so they should not be attributed to pretraining in the absence of an ablation against identically fine-tuned randomly initialised weights, which we do or do not provide. I would then disclose the pretraining corpus at study level and state explicitly which evaluation datasets overlap with it, reporting results separately for overlapping and non-overlapping data, since performance confined to seen datasets cannot be interpreted as generalisation. I would report zero-shot performance of the frozen embedding alongside the fine-tuned numbers, compared not only with other models but with the standard highly variable gene and principal component pipeline and with scVI and Harmony at an equal tuning budget, and I would report both biological-conservation and batch-mixing metrics together, since either is trivially maximised alone. I would give the variability across seeds and across reasonable preprocessing choices rather than a single number, and I would state what, if anything, we have shown about scaling, noting that larger pretraining corpora have not consistently improved representations in this domain. Finally I would be explicit that attention-derived or embedding-derived regulatory relationships are correlational hypotheses that have not been tested by perturbation.

**Grading keywords:** gains follow fine-tuning; the pretrained-versus-random ablation is the relevant comparison (0.5); corpus disclosed at study level with overlap reported separately (0.75); zero-shot reported alongside fine-tuned, against HVG, scVI and Harmony at equal budget (0.5); both metric families, and variability rather than a point estimate (0.5); honest statement on scaling and on correlational regulatory claims (0.25).

</details>

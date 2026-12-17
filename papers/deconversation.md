# DECONVersation: Foundation-Model Embeddings for Bulk Deconvolution

**Paper:** "DECONVersation: Single Cell Foundation Model-Derived Embeddings for Robust Cell Type Deconvolution of Bulk RNA-seq", bioRxiv 2026.10.02.756356 (October 2026). Not yet peer reviewed.
**Lecture link:** Deconvolution × single-cell foundation models — the page where the two blocks meet. Compare [DeOPUS](papers/deopus.md), [CIBERSORTx](papers/cibersortx.md), [BayesPrism](papers/bayesprism.md), [StateScope](papers/statescope.md); and on the embedding side [Geneformer](papers/geneformer.md), [C2S-Scale](papers/c2s-scale.md), [scGPT](papers/scgpt.md), [the scFM GRN benchmark](papers/scfm-grn-benchmark.md).
**Keywords:** deconvolution, single-cell foundation model, embeddings, Geneformer, Cell2Sentence, non-negative least squares, marker gene selection, batch effects, subject-level variation, MuSiC, DWLS, BayesPrism, pretrained versus fine-tuned, representation transfer

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Input 1** | **Bulk RNA-seq** profiles |
> | **Input 2** | A **single-cell reference** |
> | **Representation** | Both are embedded with a **pretrained or fine-tuned single-cell foundation model** — **Geneformer** or **Cell2Sentence-2B** in the reported results |
> | **Estimator** | **Non-negative least squares** in embedding space |
> | **What it removes** | The need for **explicit marker-gene selection** |
> | **What it claims to reduce** | **Batch effects** between reference and bulk |
> | **Evaluation** | **Six bulk datasets with ground truth**, against **MuSiC**, **DWLS** and **BayesPrism** — reported as **competitive** |

> **TL;DR.** Classical deconvolution lives or dies by **which genes you use**. Marker selection is brittle, data-dependent and the main source of disagreement between methods; and because reference and bulk come from different platforms, gene-level comparison also carries a batch effect. DECONVersation's move is to stop comparing in **gene space** and start comparing in the **embedding space of a single-cell foundation model** — which is already trained to place biologically similar cells near one another and dissimilar ones apart, and which was built, in part, to be robust to exactly the technical variation that plagues deconvolution. The estimator itself stays simple: **non-negative least squares**, just in a different space.

> **🧭 HOW TO USE THIS.** The page for **when a foundation-model embedding earns its place**. Be ready to (i) explain why marker selection is the weak point, (ii) say what changes and what does not when you move the least-squares problem into embedding space, (iii) state the linearity assumption this requires and why it is not obviously satisfied, and (iv) weigh it against the benchmark evidence that scFM embeddings often fail to beat simple baselines.

---

## 0. The problem, in plain terms

🧮 **The classical pipeline and where its fragility sits.** Reference-based deconvolution solves for proportions $p$ in $b \approx Sp$, where $b$ is the bulk profile and $S$ the reference signature matrix. **The hard part is not the solve; it is constructing $S$.** That requires choosing which genes go into it, and that choice drives everything:

| Problem with marker selection | Consequence |
|---|---|
| **It is a decision, not a measurement** | Different criteria — fold change, specificity score, differential expression $p$-value — give different gene sets and different answers |
| **It is dataset-dependent** | Markers derived from one reference may not transfer, so the method's behaviour depends on which atlas you used |
| **Few genes, high variance** | Signatures often use a few hundred genes, so a handful of poorly behaved ones can dominate |
| **It interacts with collinearity** | Similar cell types need *discriminating* markers, which are precisely the ones hardest to select reliably |
| **Platform mismatch is gene-specific** | A single-cell reference and bulk measurement disagree differently for different genes, and marker genes get no protection |

⚖️ **So two distinct problems are tangled together**: *which features to compare on*, and *how to compare across platforms*. Classical methods address them separately — marker selection for the first, normalisation or weighting for the second. **DECONVersation's claim is that a learned embedding addresses both at once**, because a foundation model trained across many datasets and protocols has already learned a representation in which technical variation is suppressed and biological identity is preserved.

🧮 **Compare the sibling solution.** [DeOPUS](papers/deopus.md) attacks the *same* two problems by **transforming the gene space** — variance stabilisation plus quantile normalisation — rather than by replacing it. **The two papers are therefore a natural controlled comparison**: same mixing model, same estimator family, two different answers to "in what space should the residual be measured?" One answer is a hand-designed statistical transform; the other is a learned representation.

---

## 1. The method in full

🧮 **Step by step.**

1. **Embed the reference.** Each single cell (or each cell-type pseudobulk) is passed through the foundation model to obtain an embedding. Cell-type reference vectors are formed in embedding space.
2. **Embed the bulk.** The bulk profile is passed through the same model.
3. **Solve.** Non-negative least squares for proportions, with the residual measured **in embedding space**.
4. **Optionally fine-tune** the foundation model first, rather than using it purely pretrained — both configurations are reported.

**Backbones reported:** **Geneformer**, which represents a cell as a **rank-ordered list of genes**, and **Cell2Sentence-2B**, which represents a cell as **text**, a sentence of gene symbols in rank order (see [C2S-Scale](papers/c2s-scale.md)).

⚖️ **The assumption this requires, which is the single most important thing on this page.** Least squares in embedding space is only coherent if **mixing is approximately linear in that space**: that is, if the embedding of a mixture is approximately the proportion-weighted sum of the embeddings of its components,

$$f\!\left(\sum_k p_k x_k\right) \;\approx\; \sum_k p_k \, f(x_k).$$

**But $f$ is a deep non-linear network, so there is no reason this should hold.** Mixing is linear in *expression* space — that is a fact about how RNA from different cells pools — and embedding is a non-linear map, so linearity in the embedded space is an empirical hope rather than a consequence of anything.

🧮 **Why it might nevertheless hold well enough, and this is the interesting part.** Three arguments, each partial:

- Foundation-model embeddings are often **locally approximately linear**, and cell-type proportions in a tissue typically produce mixtures that lie in a restricted region of the space rather than at arbitrary points.
- For **Geneformer** specifically, the representation is built on **gene ranks**, and the rank ordering of a mixture is a monotone function of the component ranks weighted by proportion — so the input representation degrades gracefully with mixing rather than becoming nonsense.
- If the model was **fine-tuned on mixtures**, linearity can be *induced* rather than assumed, which is likely why fine-tuning is offered as an option and is the configuration most likely to work.

**The experiment that settles it is simple and should be demanded: construct pseudobulk at known proportions, embed it, and measure directly how far the embedding deviates from the proportion-weighted sum of component embeddings, as a function of the number of cell types and their similarity.** If deviation is small, the method is well founded; if it is large, good results are coming from somewhere other than the stated mechanism.

---

## 2. What it fixes, honestly assessed

| Claim | Assessment |
|---|---|
| **No explicit marker selection** | **Genuine.** The embedding uses whatever the model attends to, so the arbitrary gene-set decision disappears — though it is replaced by the choice of *which foundation model*, which is also a decision, just a less visible one |
| **Reduced batch effects** | **Plausible but needs evidence.** Foundation models are trained across many datasets and often with explicit batch-robustness objectives, so suppressing technical variation is exactly what they are built for. The test is performance as a function of reference–bulk platform mismatch, not an aggregate number |
| **Handles subject-level variation** | **Plausible**, for the same reason, and testable the same way: hold out donors and report against donor mismatch |
| **Competitive with MuSiC, DWLS, BayesPrism** | **Competitive, not superior** — the authors' own word. That is the honest framing and should be read as such |

⚖️ **"Competitive" is the word to dwell on.** It means the embedding approach does not beat well-established classical methods on these six datasets. **That is a perfectly respectable result for a first demonstration of a new idea, and it is also exactly what the single-cell foundation-model benchmarking literature would have predicted**, since several independent benchmarks have found scFM embeddings matched by simple baselines on downstream tasks. **The interesting question is therefore not whether it wins on average but whether it wins in the regime it was designed for** — large platform mismatch, donor heterogeneity, no good marker set — and a stratified analysis would be far more informative than the aggregate.

---

## 3. Limitations

- **Linearity in embedding space is assumed, not established**, and it is the method's load-bearing assumption.
- **Six datasets** is a small benchmark, and ground-truth bulk datasets are heterogeneous, so aggregate conclusions are weak.
- **"Competitive" means not better**, on this evidence.
- **Marker selection is replaced by model selection** — the arbitrary choice moves rather than disappearing, and performance differs between Geneformer and Cell2Sentence-2B, which is itself a free parameter.
- **Cost**: embedding every cell and every bulk sample through a multi-billion-parameter model is vastly more expensive than solving a linear system on a few hundred genes, which matters because classical deconvolution is nearly free.
- **Interpretability is lost.** A classical signature matrix can be inspected gene by gene; an embedding cannot, so a wrong answer is harder to diagnose.
- **The scFM literature's own benchmarks** repeatedly find embeddings matched by linear probes, which is the prior this work has to overcome.
- **Not peer reviewed** at the time of writing.

---

## Understanding questions

**Q1.** Why is marker-gene selection the weak point of classical deconvolution?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because it is a decision rather than a measurement, and it determines the answer. Reference-based deconvolution solves for proportions such that the reference signature matrix times the proportions reconstructs the bulk, and the difficult part is not the solve but constructing that matrix, which requires choosing which genes it contains. Different selection criteria, whether fold change, a specificity score or a differential-expression p-value threshold, produce different gene sets and therefore different proportion estimates, and much of the disagreement between published methods traces to this rather than to their estimators. The choice is also dataset-dependent, so markers derived from one reference atlas may not transfer to another, which makes a method's behaviour contingent on which atlas a user happens to have. Signatures typically contain a few hundred genes, so the estimate has high variance and a handful of poorly behaved genes can dominate. Selection interacts badly with collinearity, because distinguishing similar cell types requires markers that discriminate between them, and those are precisely the genes that are hardest to select reliably since the types are similar by assumption. And platform mismatch between a single-cell-derived reference and a bulk measurement is gene-specific, so the chosen marker genes receive no particular protection from it. The result is that two distinct problems are tangled together, namely which features to compare on and how to compare across platforms, and classical methods address them with separate machinery, marker selection for the first and normalisation or weighting for the second.

**Key points:** selection is a decision, not a measurement, and different criteria give different answers, explaining much inter-method disagreement; it is dataset-dependent so transfer is uncertain; few genes means high variance; it interacts with collinearity since discriminating markers for similar types are hardest to select; platform mismatch is gene-specific and markers are unprotected; two tangled problems, feature choice and cross-platform comparison.

</details>

**Q2.** What changes and what stays the same when the problem moves into embedding space?

<details>
<summary>Show answer & key points</summary>

**Answer.** What stays the same is the model of mixing and the estimator. The assumption is still that bulk is a proportion-weighted combination of cell-type contributions, the proportions are still constrained to be non-negative, and the solver is still non-negative least squares. What changes is the space in which the residual between observed and reconstructed is measured: instead of comparing gene-expression vectors, both the bulk profile and the reference are passed through a pretrained or fine-tuned single-cell foundation model and compared as embeddings. That change is intended to address two problems at once. It removes explicit marker-gene selection, because the embedding uses whatever the model represents rather than a hand-chosen gene set, and it is claimed to reduce batch effects between reference and bulk, because foundation models trained across many datasets and protocols learn representations in which technical variation is suppressed while biological identity is preserved. The structural parallel worth drawing is with a method that transforms gene space instead of replacing it, applying variance stabilisation and quantile normalisation before an otherwise identical constrained least-squares fit; the two approaches share a mixing model and an estimator and differ only in whether the comparison space is hand-designed by statistics or learned from data, which makes them an unusually clean controlled comparison of those two philosophies. What is also introduced, and must be stated, is a new assumption: least squares in embedding space is coherent only if mixing is approximately linear there, which is not implied by mixing being linear in expression space.

**Key points:** unchanged are the linear mixing model, the non-negativity constraint and the NNLS estimator; changed is the space in which residuals are measured, via a pretrained or fine-tuned scFM; this targets marker selection and batch effects simultaneously; the parallel with statistical transformation of gene space makes a clean hand-designed versus learned comparison; a new linearity-in-embedding-space assumption is introduced.

</details>

**Q3.** State the linearity assumption and say why it is not guaranteed.

<details>
<summary>Show answer & key points</summary>

**Answer.** The assumption is that the embedding of a mixture approximately equals the proportion-weighted sum of the embeddings of its components, so that if the encoder is applied to a mixture of cell-type profiles the result is close to the same weighted combination of the encoded profiles. It is required because the estimator minimises a squared residual between the embedded bulk and a proportion-weighted combination of embedded reference vectors, and that objective only corresponds to the underlying mixing problem if combination commutes with embedding. It is not guaranteed because the encoder is a deep non-linear network. Mixing is linear in expression space, which is a physical fact about RNA from different cells pooling in a tube, but a non-linear map does not preserve linear combinations, so linearity in the embedded space is an empirical hope rather than a consequence of anything. Three partial reasons it might hold well enough are worth giving. Learned embeddings are frequently locally approximately linear, and realistic tissue compositions occupy a restricted region of the space rather than arbitrary points. For a rank-based representation such as Geneformer's, the rank ordering of a mixture is a monotone function of the component orderings weighted by their proportions, so the input representation degrades gracefully rather than becoming nonsense as cells are mixed. And if the model is fine-tuned on mixtures then approximate linearity can be induced rather than assumed, which is likely why fine-tuning is offered and is the configuration most likely to work. The decisive experiment is direct: build pseudobulk at known proportions, embed it, and measure deviation from the weighted sum of component embeddings as a function of cell-type number and similarity.

**Key points:** states the commuting condition between mixing and embedding and why the objective requires it; mixing is linear in expression space as a physical fact, but a deep non-linear map need not preserve it; three partial defences, local linearity with restricted occupancy, graceful degradation of rank representations, and induced linearity under fine-tuning; the decisive experiment of measuring deviation on known-proportion pseudobulk against cell-type count and similarity.

</details>

**Q4.** "Competitive" rather than "superior". How should that be read?

<details>
<summary>Show answer & key points</summary>

**Answer.** As an honest description of a first demonstration that does not beat well-established classical methods on the six ground-truth datasets used, and as exactly the outcome the broader literature would have predicted. Several independent benchmarks of single-cell foundation models have found their embeddings matched or beaten by simple baselines on downstream tasks, including linear probes on highly variable genes and, for network inference, far simpler approaches, so a prior expectation of no improvement is well supported and this result is consistent with it rather than anomalous. That does not make the work uninteresting, because the value of a new mechanism is not settled by an aggregate number on six datasets, but it does determine what can be claimed: the embedding approach is viable, not established as better. The informative question is whether it wins in the regime it was designed for rather than on average, since the stated motivation is robustness to batch effects, subject-level variation and marker-selection fragility, and those conditions vary across the six datasets. A stratified analysis reporting performance against the degree of platform mismatch between reference and bulk, against donor heterogeneity, and against the quality of available markers would therefore be far more informative than the aggregate, and would convert an inconclusive comparison into a statement about when to use which method. The cost side must also enter: embedding every cell and bulk sample through a multi-billion-parameter model is vastly more expensive than solving a small linear system, and when a cheaper method is competitive the expensive one needs an advantage somewhere specific to justify itself.

**Key points:** an honest first-demonstration result that does not beat established methods on six datasets; consistent with repeated benchmark findings that scFM embeddings are matched by simple baselines, so it is the predicted outcome; viable rather than better is what can be claimed; the informative question is performance in the designed-for regime, with stratification by platform mismatch, donor heterogeneity and marker quality; cost asymmetry means the expensive method needs a specific advantage.

</details>

**Q5.** Does marker selection really disappear?

<details>
<summary>Show answer & key points</summary>

**Answer.** The explicit choice disappears and an implicit one replaces it, so the arbitrariness moves rather than vanishing. In the classical pipeline a user picks a criterion and a threshold and obtains a gene set that can be inspected, criticised and varied in a sensitivity analysis. In the embedding pipeline the user instead picks a foundation model, and that choice determines which aspects of expression the representation emphasises, which is the same kind of decision made less visibly. The reported results use two very different backbones, one representing a cell as a rank-ordered gene list and the other as a sentence of gene symbols processed by a language model, and performance differs between them, which demonstrates directly that the choice matters and is therefore a free parameter of the method. Three further considerations follow. The model's training corpus becomes part of the method, so a gene poorly represented in pretraining is implicitly down-weighted in a way the user cannot see or correct. Diagnosis becomes harder, since a classical signature matrix can be examined gene by gene when an answer looks wrong, whereas an embedding offers no comparable inspection, which matters because deconvolution outputs are frequently wrong in ways only domain knowledge catches. And a text-based backbone introduces an additional pathway, since a language model has read descriptions of which genes mark which cell types, so part of its apparent performance may be recall of published marker knowledge rather than inference from the data, which is a form of leakage worth testing by anonymising gene symbols.

**Key points:** the explicit, inspectable gene-set choice is replaced by a less visible model choice; two backbones give different performance, proving it is a free parameter; the pretraining corpus becomes part of the method, implicitly down-weighting under-represented genes invisibly; diagnosis is harder without an inspectable signature; text backbones add a marker-knowledge recall pathway testable by anonymising symbols.

</details>

**Q6.** How would you test the batch-robustness claim?

<details>
<summary>Show answer & key points</summary>

**Answer.** By making mismatch the independent variable rather than averaging over it. The claim is that embeddings suppress technical variation between reference and bulk, so performance should be reported as a function of how mismatched the two are, and the prediction is a flatter degradation curve than classical methods show. Concretely I would assemble reference and bulk pairs spanning a range of mismatch, including same-protocol pairs as the easy end and deliberately mismatched ones at the hard end, for instance a droplet-based single-cell reference against poly-A-selected bulk, a single-nucleus reference against whole-cell bulk, and references and bulks from different laboratories and different years. For each configuration I would report every method's accuracy, and the informative output is the slope of degradation rather than any single point, since a method can be worse on average while degrading more gracefully, which would make it the right choice under mismatch even though an aggregate ranking hides this. Donor-level variation should be treated the same way, holding out donors entirely and reporting against donor mismatch, since reference and target never come from the same person in practice. Two controls complete it. A direct measurement of whether embeddings actually suppress the technical signal, by testing how well the source protocol can be predicted from the embedding compared with from gene expression, since a representation that genuinely removes batch structure should make protocol harder to predict. And a check that biological signal survives the same suppression, since a representation can achieve batch invariance by discarding information, and the useful property is suppressing technical variation while preserving compositional distinctions.

**Key points:** make mismatch the independent variable and report degradation curves rather than averages, with the predicted flatter slope; assemble pairs spanning protocol, preparation, laboratory and time mismatch; slope matters more than any point, since graceful degradation can justify a worse average; treat donor mismatch identically with held-out donors; control by predicting protocol from the embedding versus from expression; verify biological signal survives, since invariance can be achieved by discarding information.

</details>

**Q7.** Compare this with DeOPUS as two answers to the same question.

<details>
<summary>Show answer & key points</summary>

**Answer.** They share a mixing model and an estimator and differ only in how the comparison space is obtained, which makes them an unusually clean contrast between hand-designed statistics and learned representation. Both assume bulk is a proportion-weighted linear mixture of cell-type profiles and both solve a non-negative least-squares problem, so neither innovates on the forward model or the optimiser. DeOPUS constructs its space explicitly, applying depth normalisation, a variance-stabilising power transform with a global shrinkage factor, rank-based quantile normalisation, and a blending and log-scaling step, each addressing a named defect of raw gene space, namely library size, the mean-variance relationship, platform distribution mismatch and outliers. DECONVersation obtains its space by learning, passing both sides through a single-cell foundation model trained across many datasets. The trade-offs are instructive. The hand-designed transform is interpretable, cheap, has no training-distribution bias and preserves the linearity of mixing because it is applied to both sides of a comparison in a space where mixing remains meaningful; its limit is that it can only correct the defects its designers anticipated. The learned representation can in principle capture structure nobody specified, and inherits robustness properties from large-scale pretraining; its costs are expense, loss of interpretability, dependence on a pretraining corpus, and the unguaranteed assumption that mixing remains approximately linear after a non-linear map. On the current evidence the hand-designed route reports clear gains over baselines while the learned route reports competitiveness, which is a provisional point to the statistics, and the decisive comparison, running both on identical data, has not been published.

**Key points:** identical mixing model and estimator, differing only in how the comparison space arises; DeOPUS's four explicit steps each target a named defect, library size, mean-variance, platform distribution and outliers; the learned route inherits pretraining robustness and can capture unspecified structure; hand-designed is interpretable, cheap, bias-free and preserves mixing linearity but corrects only anticipated defects; learned is expensive, opaque, corpus-dependent and assumes unguaranteed embedded linearity; current evidence provisionally favours statistics, and the head-to-head is unpublished.

</details>

**Q8.** When would you expect an embedding approach to genuinely win?

<details>
<summary>Show answer & key points</summary>

**Answer.** In precisely the conditions where gene-level comparison breaks down and a learned representation has information a transform cannot supply. The clearest case is severe platform or assay mismatch, for instance a single-nucleus reference against whole-cell bulk, where the discrepancy is not a smooth monotone distortion that quantile normalisation can absorb but a structured biological difference, since nuclear and cytoplasmic transcript populations differ systematically by gene class; a model that has seen both kinds of data may represent a cell type consistently across them, whereas a transform operating on marginal distributions cannot. A second is when no good marker set exists, which happens for cell types that differ by subtle, distributed expression changes rather than by on-off markers, such as activation states or exhaustion gradients, because a distributed signal is exactly what a few hundred selected genes fail to capture and what a learned representation should capture well. A third is cross-species or cross-tissue transfer, where gene identity itself is an unreliable anchor and an embedding aligned across species could bridge the gap. A fourth is when the reference is incomplete, since an embedding might place an unmodelled cell type somewhere interpretable rather than forcing its signal onto the nearest available type, though this would need explicit testing. In each case the prediction is specific and falsifiable, which is what makes it useful: the embedding approach should win where distributed or cross-modal information matters and lose where a clean marker set exists and platforms match, since there the classical pipeline is already near the information limit and the embedding only adds cost and opacity.

**Key points:** severe assay mismatch such as single-nucleus versus whole-cell, where the difference is structured by gene class rather than a monotone distortion a transform can absorb; absent marker sets for distributed differences like activation or exhaustion gradients; cross-species or cross-tissue transfer where gene identity is an unreliable anchor; incomplete references, where an embedding may place unmodelled types interpretably, needing testing; falsifiable predictions, winning on distributed and cross-modal information and losing where markers are clean and platforms match.

</details>

**Q9.** What would make this convincing?

<details>
<summary>Show answer & key points</summary>

**Answer.** Four things, of which the first is specific to this method and the rest are general. A direct measurement of the linearity assumption: construct pseudobulk at known proportions, embed it, and quantify how far the embedding departs from the proportion-weighted sum of component embeddings, reported as a function of the number of cell types and their similarity, since that assumption is load-bearing and currently untested. A stratified rather than aggregate evaluation, reporting performance against platform mismatch, donor mismatch and marker-set quality, with degradation slopes rather than single points, because the method's stated motivation concerns robustness and robustness is a property of a curve. A head-to-head against the statistical-transform approach on identical data with identical references, since the two are the same estimator in different spaces and that comparison isolates learned versus hand-designed representation cleanly, which neither paper currently provides. And the standard requirements for anything built on foundation models: a linear-probe or simple-baseline comparison on the same task, given the repeated finding that embeddings fail to beat such baselines; an ablation separating pretrained from fine-tuned configurations, since fine-tuning on mixtures may be inducing the linearity that makes the method work, which would be a different and clearer story; a gene-symbol anonymisation control for the text-based backbone to rule out recall of published marker knowledge; and a cost accounting, since a competitive result at orders of magnitude more compute is a scientific observation rather than a recommendation. The result that would convince me is a win under heavy assay mismatch, with measured embedding linearity, against a tuned classical method on the same data.

**Key points:** measure the linearity assumption directly on known-proportion pseudobulk against cell-type count and similarity; stratified evaluation with degradation slopes against platform mismatch, donor mismatch and marker quality; head-to-head against the statistical transform on identical data to isolate learned versus hand-designed; simple-baseline comparison given prior scFM findings; pretrained versus fine-tuned ablation, since fine-tuning may induce the linearity; symbol anonymisation for the text backbone; cost accounting; the specific convincing outcome.

</details>

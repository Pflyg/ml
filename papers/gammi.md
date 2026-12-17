# GAMMI: Graph-Guided Adversarial Mosaic Multi-Omics Integration

**Paper:** "GAMMI: graph-guided contrastive and adversarial integration of single-cell and spatial multi-omics data", *Briefings in Bioinformatics* 27(3):bbag218 (2026).
**Lecture link:** Integration, GNNs. Read with [the GNN primer](papers/gnn-primer.md); compare [GLUE](papers/glue.md), [Harmony](papers/harmony.md), [Seurat WNN](papers/seurat-wnn.md), [SpatialGlue](papers/spatialglue.md), [Garfield](papers/garfield.md), [scVI](papers/scvi.md), and on adversarial batch removal [HistoPrism](papers/histoprism.md).
**Keywords:** mosaic integration, heterogeneous modalities, graph learning, contrastive learning, adversarial training, batch correction, biological conservation, spatial constraints, missing modalities, partially overlapping data, domain adversarial, over-correction

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Input** | **Heterogeneous** single-cell and spatial multi-omics — different datasets measuring **different, partially overlapping** modality sets |
> | **The setting** | **Mosaic integration**: not every dataset has every modality, so the data forms a patchwork rather than a complete matrix |
> | **Method** | A unified **graph learning** framework combining **contrastive** and **adversarial** objectives |
> | **Spatial data's role** | Incorporated as **structurally informative constraints** during learning, rather than as another modality to be aligned |
> | **Reported gains** | Biological **conservation**, **batch correction**, and **spatial** metrics simultaneously |

> **TL;DR.** Real integration problems are **mosaics**: study A has RNA and ATAC, study B has RNA and protein, study C has RNA with spatial coordinates. There is no modality common to all pairs and no complete overlap to anchor on. GAMMI handles this with two objectives doing opposite jobs — **contrastive** pulling corresponding things together, **adversarial** pushing batch information out — and uses spatial coordinates as a **constraint on the embedding** rather than as data to be aligned. The tension between those two objectives is the whole story: **over-correct and you destroy biology; under-correct and batches stay separate.**

> **🧭 HOW TO USE THIS.** The page for **adversarial batch removal and the over-correction trade-off**. Be ready to (i) define mosaic integration and why it is harder than paired, (ii) explain what adversarial training does and its characteristic failure, (iii) say why conservation and correction metrics must be reported together, and (iv) explain what "spatial as a constraint" means.

---

## 0. Mosaic integration

🧮 **The setting, concretely.** Suppose:

| Dataset | RNA | ATAC | Protein | Spatial coords |
|---|---|---|---|---|
| A | ✅ | ✅ | — | — |
| B | ✅ | — | ✅ | — |
| C | ✅ | — | — | ✅ |
| D | — | ✅ | ✅ | — |

**No modality is shared by all; D shares nothing with C.** Integration must still place a cell from D near a biologically equivalent cell from C, with the link running **transitively** through A and B.

⚖️ **Why this is strictly harder than the usual cases.**

| Case | Difficulty |
|---|---|
| **Paired** (same cells, multiple modalities) | Correspondence is **given** — [Seurat WNN](papers/seurat-wnn.md)'s setting |
| **Unpaired, shared feature space** | Correspondence must be inferred, but a common measurement anchors it |
| **Unpaired, disjoint features** | Needs an external link between feature spaces — [GLUE](papers/glue.md)'s knowledge graph |
| **Mosaic** | **All of the above at once**, with the additional problem that some dataset pairs share nothing and must be linked transitively through others |

🧮 **Transitive linkage is the distinctive risk.** Errors **compound along the chain**: if A–B alignment is slightly wrong and B–C slightly wrong, the implied A–C alignment is wronger still, and nothing in the objective measures A–C directly. **Reporting alignment quality for dataset pairs that share no modality is therefore the diagnostic that matters**, and it is rarely done.

---

## 1. Two objectives pulling opposite ways

🧮 **Contrastive**: pull together what should correspond, push apart what should not — the mechanism described on [Garfield](papers/garfield.md).

🧮 **Adversarial**: train a **discriminator** to predict which batch or dataset a cell came from, and train the encoder to **defeat it**. At the optimum the discriminator cannot tell, which means **batch information has been removed from the embedding**.

⚖️ **The characteristic failure, which is the key point.** Suppose dataset A is mostly tumour and dataset B mostly normal tissue — a common situation, since studies are designed around conditions. Then **batch and biology are confounded**, and an adversarial objective that perfectly removes batch information **must also remove the tumour-versus-normal distinction**, because they are the same direction in the data. **The objective cannot distinguish "technical" from "biological" variation; it only knows "predicts dataset identity".**

| Over-correction | Under-correction |
|---|---|
| Batches mix perfectly; real biological differences between them are erased | Batches stay separate; apparent biological structure is technical |
| Looks excellent on **batch-mixing** metrics | Looks excellent on **conservation** metrics |

🧮 **Hence the metric requirement.** Batch-mixing metrics (iLISI, kBET, graph connectivity) and biological-conservation metrics (cell-type ASW, ARI, NMI against known labels) must be reported **together**, because **each is trivially maximised by failing at the other**. A method reporting only mixing has not shown it preserved anything; a method reporting only conservation has not shown it integrated anything. **The metrics glossary in the [playbook](playbook.md) lists these and the conditions under which each misleads** — notably that high iLISI is also achieved by over-correction.

⚖️ **So the honest claim for any integration method is a point on a trade-off curve, not a win.** Reporting the curve — performance across a range of adversarial strength — is far more informative than a single operating point, and its absence is the most common gap in integration papers.

---

## 2. Spatial data as a constraint

🧮 **The design choice.** Spatial information enters as a **structurally informative constraint during learning**, not as another modality to be aligned.

⚖️ **Why that framing is right.** Spatial coordinates are not comparable across datasets in the way molecular features are: there is no sense in which position (100, 250) in one tissue section corresponds to the same position in another. **What transfers is not coordinates but relational structure** — which cells are near which. Treating coordinates as a modality to align would be a category error; treating adjacency as a constraint on the embedding is coherent.

🧮 **What the constraint says**: cells that were spatial neighbours should remain related in the embedding. **This is the same role the graph decoder plays in [NicheCompass](papers/nichecompass.md)** — a term that forces spatial information to be retained rather than discarded in favour of the easier molecular objective.

⚖️ **And the homophily caveat recurs.** Constraining spatial neighbours to be close imposes similarity on cells that may genuinely differ, which damages interfaces. **The same caution applies here as in [Garfield](papers/garfield.md) and the [primer](papers/gnn-primer.md)**: a weighted or type-aware constraint is preferable to a uniform one, and interface-stratified evaluation is required.

---

## 3. Limitations

- **Over-correction risk is intrinsic** to adversarial objectives when batch and biology are confounded, which is the normal case in designed studies.
- **Transitive alignment errors compound**, and the dataset pairs that share nothing are rarely evaluated directly.
- **A single operating point is reported** where a trade-off curve is needed.
- **Homophily assumption** in the spatial constraint damages interfaces.
- **Graph construction** parameters set the result and need sensitivity analysis.
- **Mosaic benchmarks are constructed** by deliberately holding out modalities from complete data, which may not reflect real mosaics where missingness is systematic rather than random.

---

## Understanding questions

**Q1.** Define mosaic integration and say why it is harder than the alternatives.

<details>
<summary>Show answer & key points</summary>

**Answer.** Mosaic integration is the setting in which different datasets measure different, partially overlapping sets of modalities, so the data forms a patchwork rather than a complete matrix: one study might have RNA and chromatin accessibility, another RNA and protein, a third RNA with spatial coordinates, and a fourth accessibility and protein with no RNA at all. No modality is necessarily shared by every dataset, and some pairs of datasets share nothing. It is harder than the alternatives because it combines their difficulties and adds one. When modalities are measured on the same cells, correspondence is given rather than inferred, which makes the problem comparatively easy and is the setting of weighted nearest-neighbour methods. When data are unpaired but share a feature space, correspondence must be inferred but a common measurement anchors the inference. When data are unpaired with disjoint features, an external link between feature spaces is needed, which is what a knowledge graph relating genes to regulatory regions supplies. Mosaic integration requires all of these simultaneously, and adds the distinctive problem that some dataset pairs share nothing and must be linked transitively through intermediate datasets. That transitivity is the characteristic risk, because errors compound along the chain: if one link is slightly misaligned and the next also slightly misaligned, the implied alignment between the endpoints is worse than either, and nothing in the training objective measures that endpoint alignment directly. Reporting alignment quality specifically for dataset pairs that share no modality is therefore the diagnostic that matters most, and it is rarely done.

**Key points:** defines mosaic as partially overlapping modality sets forming a patchwork, with a concrete example and some pairs sharing nothing; paired data gives correspondence; unpaired with shared features must infer it but has an anchor; disjoint features need an external feature-level link such as a knowledge graph; mosaic requires all simultaneously plus transitive linkage; errors compound along chains and endpoint alignment is unmeasured by the objective; the diagnostic is reporting alignment for pairs sharing no modality.

</details>

**Q2.** What does adversarial training do here, and what is its characteristic failure?

<details>
<summary>Show answer & key points</summary>

**Answer.** A discriminator is trained to predict which batch or dataset a cell came from using its embedding, and the encoder is trained to defeat that discriminator, so at the optimum the discriminator cannot tell datasets apart, which means batch information has been removed from the embedding. The characteristic failure is over-correction, and it arises because the objective has no way to distinguish technical variation from biological variation; it knows only whether a direction predicts dataset identity. Consider the common situation in which one dataset is mostly tumour tissue and another mostly normal tissue, which is the norm rather than the exception since studies are designed around conditions. Batch and biology are then confounded, meaning the tumour-versus-normal distinction and the dataset distinction are the same direction in the data, so an adversarial objective that perfectly removes dataset information must also remove the tumour-versus-normal difference. The result is an embedding in which batches mix beautifully and the biological difference of interest has been erased, which will score excellently on batch-mixing metrics while having destroyed the finding. The opposite failure, under-correction, leaves batches separate so that apparent biological structure is technical in origin, and scores excellently on conservation metrics. Because each failure maximises one family of metrics, the two families must be reported together, and the honest claim for any integration method is a position on a trade-off curve rather than a win; reporting performance across a range of adversarial strength is far more informative than a single operating point.

**Key points:** a discriminator predicts dataset from the embedding while the encoder defeats it, removing batch information at the optimum; the failure is over-correction, since the objective cannot distinguish technical from biological, only what predicts dataset identity; with tumour-heavy and normal-heavy datasets, batch and biology coincide so removing one removes the other, erasing the finding while scoring well on mixing; under-correction is the mirror failure scoring well on conservation; both families must be reported together and the honest claim is a trade-off curve, not a win.

</details>

**Q3.** Why must conservation and correction metrics be reported together?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because each family is trivially maximised by failing completely at the other, so either alone is uninformative. Batch-mixing metrics such as the inverse Simpson index over batches in local neighbourhoods, a chi-squared test that local batch proportions match global ones, and graph connectivity all measure whether datasets are interspersed, and they are perfectly satisfied by an embedding that has destroyed all biological structure, since random placement mixes batches ideally. Biological conservation metrics such as silhouette width over cell-type labels and the adjusted Rand or normalised mutual information against known labels measure whether known biology is preserved, and they are perfectly satisfied by an embedding that has done no integration at all, since each dataset retains its own structure intact. A method reporting only mixing has therefore not shown it preserved anything, and a method reporting only conservation has not shown it integrated anything. There is a further subtlety specific to the mixing metrics, which is that high values are also achieved by over-correction that merges genuinely distinct cell types, so a high mixing score is consistent both with successful integration and with destroying real differences, and only the conservation metrics distinguish those cases. Conversely conservation metrics depend on having trustworthy cell-type labels, which in practice come from annotations that may themselves be dataset-specific. The appropriate presentation is a trade-off curve across adversarial strength with both families plotted, which shows where a method can operate rather than asserting a single point, and its absence is the commonest gap in integration papers.

**Key points:** each family is maximised by failing at the other, so neither alone informs; mixing metrics are satisfied by random placement destroying structure; conservation metrics are satisfied by no integration at all; mixing-only shows no preservation and conservation-only shows no integration; high mixing is additionally consistent with over-correction merging distinct types, distinguished only by conservation; conservation depends on trustworthy and possibly dataset-specific labels; the remedy is a trade-off curve across adversarial strength with both families plotted.

</details>

**Q4.** Why is spatial information a constraint rather than a modality?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because spatial coordinates are not comparable across datasets in the way molecular features are. A gene's expression means the same thing in two tissue sections, so the two can be aligned feature by feature, whereas a position in one section has no counterpart in another: there is no sense in which a particular coordinate pair in one tissue corresponds to the same coordinate pair in a different tissue, and treating coordinates as a modality to be aligned would therefore be a category error. What does transfer between datasets is not the coordinates themselves but the relational structure they define, namely which cells were near which, and that is coherent across sections because adjacency means the same thing everywhere. Incorporating spatial information as a constraint on the embedding, requiring that cells which were spatial neighbours remain related in the learned space, uses exactly the part that transfers and discards the part that does not. The role is the same as that played by an adjacency-reconstruction term in a graph autoencoder, namely forcing the representation to retain spatial information rather than satisfying its other objectives using molecular content alone, which a model will otherwise do because molecular content suffices to reconstruct molecular content. The caveat that accompanies this is the homophily problem: constraining spatial neighbours to be close imposes similarity on cells that may genuinely differ, which is appropriate within homogeneous regions and damaging at interfaces, so a weighted or cell-type-aware constraint is preferable to a uniform one and evaluation should be stratified into interface and interior regions.

**Key points:** coordinates are not comparable across sections, unlike genes, so aligning them is a category error since no position corresponds to another; what transfers is relational structure, adjacency, which means the same thing everywhere; constraining neighbours to remain related uses the transferable part; the role matches an adjacency-reconstruction term forcing spatial retention, since molecular content alone would otherwise satisfy the objectives; the homophily caveat that uniform constraints damage interfaces, favouring weighted or type-aware constraints and stratified evaluation.

</details>

**Q5.** Why do transitive alignment errors matter, and how would you detect them?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because in a mosaic some dataset pairs share no modality at all, so their alignment is never optimised directly and exists only as a consequence of the chain of alignments connecting them through intermediate datasets. If one link in that chain is slightly misaligned and the next is also slightly misaligned, the induced alignment between the endpoints combines both errors and is worse than either, and the training objective contains no term that would notice, because it only ever evaluates pairs that share something. The practical consequence is that a method can report excellent integration metrics computed over the pairs it optimised while the pairs a user actually cares about, which are often precisely the ones sharing nothing since those are the datasets hardest to combine by other means, are poorly aligned. Detecting this requires evaluating alignment specifically for non-adjacent pairs in the modality-sharing graph, stratified by path length, with the prediction that quality degrades as the number of intermediate links grows; reporting that degradation curve would turn an unexamined risk into a measured property. A complementary diagnostic is to withhold an intermediate dataset and check how much endpoint alignment deteriorates, which measures how load-bearing each bridge is and identifies single points of failure in the mosaic. A third is to construct the mosaic in more than one way from the same underlying data, since if endpoint alignments differ between constructions then the result is a property of the chain rather than of the biology.

**Key points:** pairs sharing no modality are never optimised directly and exist only through chains, so errors in successive links compound; the objective has no term for them since it evaluates only sharing pairs; a method can score well on optimised pairs while failing on the pairs users care about, which are often the hardest to combine otherwise; detect by evaluating non-adjacent pairs stratified by path length and reporting the degradation curve; withhold intermediate datasets to measure bridge load-bearing; construct the mosaic multiple ways and compare endpoint alignments.

</details>

**Q6.** How are mosaic benchmarks usually constructed, and what does that miss?

<details>
<summary>Show answer & key points</summary>

**Answer.** Usually by taking complete multi-modal data and deliberately holding out modalities from some datasets to simulate a mosaic, which is convenient because it provides ground truth: the held-out modality is known, so reconstruction and alignment can be checked directly against it. What that construction misses is that the missingness is random by design, whereas real missingness is systematic. In practice a study lacks a modality for a reason, such as cost, tissue availability, the biological question being asked, or the technology available at that institution at that time, and those reasons correlate with what the study contains: a group studying immune infiltration may have measured protein markers precisely because its samples are immune-rich, so the presence of a modality is informative about the biology of the dataset. A method evaluated under random holdout is therefore tested on an easier and differently structured problem than it will face, and may rely implicitly on the assumption that modality availability is independent of content. A second issue is that simulated mosaics inherit the technical characteristics of a single source dataset, so the batch effects a method must overcome are those within one study rather than those between studies and institutions, which are typically far larger. The constructive response is to evaluate on genuinely separate studies with their natural modality patterns, using whatever partial ground truth exists such as shared cell-type annotations, and to report performance separately for held-out modalities that are missing at random versus missing systematically, since the gap between them measures the dependence on the convenient assumption.

**Key points:** benchmarks hold out modalities from complete data for convenient ground truth; real missingness is systematic, driven by cost, tissue, question and available technology, which correlate with dataset content, as with immune-rich samples and protein panels; random holdout tests an easier differently structured problem and may rely on availability being independent of content; simulated mosaics also carry only within-study batch effects, smaller than between-study ones; evaluate on genuinely separate studies with natural patterns and report random versus systematic missingness separately.

</details>

**Q7.** Contrastive and adversarial objectives pull opposite ways. Is combining them coherent?

<details>
<summary>Show answer & key points</summary>

**Answer.** Yes, provided they act on different axes, and the coherence of any such method depends entirely on whether they do. The contrastive term pulls together things that should correspond and pushes apart things that should not, which shapes the biological structure of the embedding. The adversarial term removes information that predicts dataset identity, which is intended to act on the technical axis. If batch and biology were orthogonal the two would be complementary, with one building structure and the other removing nuisance, and combining them would be straightforward. The difficulty is that they are generally not orthogonal, since studies are designed around conditions so dataset identity correlates with biological state, and in that regime the two objectives are in direct opposition: the contrastive term tries to preserve a distinction that the adversarial term tries to remove, because that distinction predicts dataset identity. What results is a balance determined by the relative weighting of the terms, which is therefore not a tuning detail but the parameter that decides what the method does, and it should be presented as such with a trade-off curve rather than a single chosen value. The design question worth asking of any such method is whether anything prevents the adversarial term from removing genuine biology, for example conditioning the discriminator on cell type so that it must predict dataset identity within a type rather than across types, which targets the technical axis more precisely. Without such a mechanism the combination is coherent only to the extent that batch and biology happen to be separable in the data at hand.

**Key points:** coherent if the objectives act on different axes, which depends on batch-biology orthogonality; contrastive shapes biological structure while adversarial removes dataset-predictive information; studies designed around conditions make these correlated, putting the objectives in direct opposition over the same distinction; the relative weighting therefore decides what the method does and belongs on a trade-off curve, not a single value; ask whether anything prevents removal of genuine biology, such as conditioning the discriminator on cell type to target the technical axis within types.

</details>

**Q8.** How does adversarial batch removal here compare with the site's other adversarial uses?

<details>
<summary>Show answer & key points</summary>

**Answer.** The mechanism is identical and the trade-off is identical, which is why recognising it once transfers. In computational pathology, domain-adversarial training is proposed to remove submitting-site signature from slide representations, since site is predictable from scanner and staining and is correlated with outcome, and the stated risk there is exactly the one that arises in integration: because institutions differ in patient population as well as in equipment, removing all site-predictive directions removes genuine prognostic biology along with the artefact, so the correction can be conservative in a way that is hard to quantify. The same structure appears here, where removing all dataset-predictive directions removes the biological differences that motivated the separate studies. In both cases the objective is blind to the distinction it is being asked to respect, knowing only what predicts the nuisance label, and in both cases the remedy is partial: conditioning the discriminator so that it must predict the nuisance within strata of the biological variable targets the technical axis more precisely, and reporting a trade-off curve across adversarial strength is more honest than a single operating point. The general lesson worth carrying is that adversarial removal is appropriate when the nuisance is genuinely independent of the signal, such as scanner optics, and dangerous when it is confounded with it, such as institution or study, and that the degree of confounding is an empirical property of the dataset which should be measured and reported rather than assumed.

**Key points:** the mechanism and trade-off are identical to domain-adversarial removal of site signature in pathology; there the risk is removing prognostic biology because institutions differ in population as well as equipment; here it is removing the biological differences motivating separate studies; in both the objective knows only what predicts the nuisance label; shared partial remedies of stratified discriminators and trade-off curves; the general lesson that adversarial removal suits independent nuisances like optics and is dangerous for confounded ones like institution, with confounding measurable and reportable.

</details>

**Q9.** What should an integration paper report?

<details>
<summary>Show answer & key points</summary>

**Answer.** Both metric families together, a trade-off curve rather than a point, stratified results, and the baselines that establish whether the machinery was needed. Both families means batch-mixing metrics and biological-conservation metrics side by side on every comparison, since each is maximised by failing at the other and neither alone is interpretable; the conservation labels used should be stated, since they are often dataset-specific annotations rather than independent truth. The trade-off curve means performance across a range of correction strength, which shows where the method can operate and makes the comparison between methods a comparison of curves rather than of arbitrarily chosen operating points, and it is the single most informative addition most integration papers could make. Stratified results means reporting for dataset pairs that share no modality separately from those that do, stratified by path length through the modality-sharing graph, and reporting interface versus interior regions separately for spatially constrained methods, since homophily assumptions fail at boundaries. Baselines means a method that ignores the graph entirely, since the premise is that structure contributes; a simpler established integration method, since those are strong; and a no-integration control, since conservation metrics are maximised by doing nothing and the reader needs to see that number. Two further disclosures matter: sensitivity to graph construction parameters, which define the neighbourhoods the method rests on, and whether the mosaic was simulated by random holdout or arises from genuinely separate studies, since the former is an easier and differently structured problem.

**Key points:** both metric families together on every comparison with conservation labels stated, since each is maximised by failing at the other; a trade-off curve across correction strength making comparisons curve-to-curve rather than point-to-point; stratification by modality-sharing path length and by interface versus interior; baselines of graph-free, established-method and no-integration controls, the last because conservation is maximised by inaction; disclosure of graph-construction sensitivity and of whether the mosaic is simulated by random holdout or genuinely separate studies.

</details>

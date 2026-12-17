# Week 11 — Multi-Omics Integration

**Course week:** ML4Genomics, ETH Zürich — Week 11.
**Source:** structure and self-check questions from [julencw/ml4genomics-eth](https://github.com/julencw/ml4genomics-eth) (Autumn 2024 course notes); the week's body is largely truncated in that source and is reconstructed here from its self-check questions.
**Related pages:** [Seurat WNN](papers/seurat-wnn.md), [GLUE](papers/glue.md), [SpatialGlue](papers/spatialglue.md), [GAMMI](papers/gammi.md), [Garfield](papers/garfield.md), [MrVI](papers/mrvi.md), [scVI](papers/scvi.md).
**Keywords:** multi-omics integration, matched versus unmatched data, paired data, diagonal integration, early integration, middle integration, late integration, Seurat, anchors, shared latent space, modality weighting, WNN, cross-modality translation, autoencoders, multi-view learning, data fusion

> **🔑 WHAT → WHY → HOW**
>
> | | |
> |---|---|
> | **What** | Combining measurements of different molecular layers — transcriptome, chromatin, proteome |
> | **Why** | The layers interact to regulate cellular processes; integration reveals cross-layer relationships and regulatory mechanism |
> | **How** | Multi-view learning, data fusion, autoencoders |

> **TL;DR.** Two questions decide everything: **are the modalities measured in the same cells** (matched vs unmatched), and **at what stage are they combined** (early, middle or late)? **Middle integration** — each modality encoded separately into a shared latent space — is the standard answer, because it captures shared structure while keeping modality-specific information, which the other two do not.

> **🧭 HOW TO USE THIS.** The integration reference. Be ready to (i) say why integrate at all, (ii) distinguish matched from unmatched, (iii) argue for middle integration, (iv) say what Seurat builds, (v) explain its modality weighting and (vi) its anchors, and (vii–viii) explain latent alignment and cross-modality translation.

---

## 1. Matched vs unmatched

| | Matched (paired) | Unmatched (unpaired / diagonal) |
|---|---|---|
| **Definition** | All modalities measured **in the same cells** | Modalities measured in **different cells**, possibly from different samples |
| **Correspondence** | Given by the experiment — cell *i* is the same cell in both | Must be **inferred computationally** |
| **Difficulty** | Integration reduces to learning a joint representation | Requires matching distributions, as in [optimal transport](course/week10.md) |

⚖️ **Why unmatched is the common case.** Most assays are destructive, and most archives contain separate experiments on separate aliquots. Matched multi-modal protocols exist (CITE-seq for RNA + protein, 10x Multiome for RNA + ATAC) but cover few modality combinations, so the general problem is the unmatched one.

---

## 2. Early, middle and late integration

| Stage | What is combined | Weakness |
|---|---|---|
| **Early** | **Raw features** concatenated into one matrix, then analysed as a single dataset | The modality with more features or larger variance **dominates**; scales, noise models and sparsity differ between modalities and concatenation ignores all of it |
| **Middle** | Each modality encoded separately, then combined at the **feature / latent level** | — |
| **Late** | Each modality analysed **separately to a result**, and the **results** combined | Cross-modality relationships are never modelled; a pattern visible only in the combination cannot be found |

⚖️ **Why middle wins.** It encodes each modality with a model suited to *its* statistics — counts for RNA, binary accessibility for ATAC — and only then maps them into a shared space, so shared structure is captured while modality-specific information survives in the encoders. Early integration cannot respect the different noise models; late integration cannot see cross-layer structure at all. Middle integration is the structure of essentially every method on this site's integration pages.

---

## 3. Seurat

🧮 **What it builds:** a **shared latent space** aligning the modalities, in which clustering, visualisation, and identification of shared and modality-specific features can all be done jointly.

🧮 **Anchors.** Anchors are pairs of cells (or features) in different datasets identified as corresponding — typically mutual nearest neighbours in a shared subspace. They serve as **reference points**: the correction or alignment transformation is estimated from the anchor pairs and then applied to all cells, so a relatively small set of confident correspondences determines the global alignment. Anchors are scored and filtered so that unreliable pairs do not drive the transformation.

🧮 **Modality weighting (WNN).** Seurat weights modalities by how much **relevant, shared information** each contributes to the integrated structure, so a dominant modality does not overshadow one with a weaker but biologically important signal. In **Weighted Nearest Neighbour** analysis the weight is computed **per cell**, by asking for each cell how well each modality's neighbours predict its profile — so a cell whose identity is better resolved by protein than by RNA is weighted accordingly.

⚖️ **Per-cell weighting is the conceptual advance**, because the informative modality differs between cell types: T-cell subsets separate on surface protein but barely on RNA, while other distinctions are the reverse. A single global weight cannot represent that; a per-cell weight can.

---

## 4. Translating between modalities

🧮 **Aligning the latent spaces** (the framework by Yang et al. in the course): shared loss terms and regularisation push corresponding cells or features to similar points in the shared space, so the modalities' representations become comparable rather than merely co-located.

🧮 **Translation** then follows by composition: **encode in one modality, decode in the other**. Because both encoders map into one space, a cell measured only by RNA can be pushed through the RNA encoder and out through the protein decoder, predicting the unmeasured modality — which is also how missing modalities are imputed.

⚖️ **The familiar caveat.** A translated modality is predicted from correlation with the measured one, so it is accurate for features strongly coupled to the input and unreliable for features that are independent of it — which are exactly the features worth measuring. This is the same structure as virtual staining in [VirTues](papers/virtues.md) and spatial reconstruction in [GraphPathology](papers/graphpathology.md): **reliable where least needed**.

---

## Understanding questions

**Q1.** Why integrate multiple omics layers?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because the layers are not independent descriptions of a cell but interacting levels of one regulatory system, so combining them gives a more complete account of a cellular process than any one supplies and, more importantly, makes cross-layer relationships visible. Chromatin accessibility indicates which regulatory elements are available, transcript abundance indicates which genes are being expressed, and protein abundance indicates what is actually present and active, and the relationships between them are both informative and imperfect: transcript and protein abundance correlate only moderately because translation and degradation are regulated, and accessibility can be established before transcription in a primed state, so each layer carries information the others do not. Integration therefore supports questions that no single assay answers, such as which accessible element plausibly drives which transcript, whether a change in expression follows a change in chromatin or precedes it, and whether a cell population that looks uniform in one layer is heterogeneous in another, which is common since surface protein can separate subsets that transcriptome data cannot. There are also two practical motivations. Combining layers improves the resolution of cell identity and state, since different modalities resolve different distinctions and jointly define populations better than either alone. And integration lets information be transferred, so that a modality measured in one dataset can be imputed in another, which both extends the reach of expensive assays and provides a check on them. The counterweight to state is that integration always imposes a relationship between layers, and where the relationship assumed is wrong, or where a batch or technical factor is confounded with the biological difference, integration removes real signal along with the technical variation it targets.

**Key points:** the layers are interacting levels of one regulatory system rather than independent descriptions, so integration completes the account and exposes cross-layer relationships; accessibility shows available elements, transcripts show expression and protein shows what is present and active, with imperfect correlations since translation and degradation are regulated and accessibility can precede transcription in a primed state, so each layer carries unique information; it enables questions about which element drives which transcript, whether expression change follows or precedes chromatin change, and whether a population uniform in one layer is heterogeneous in another, as surface protein often separates subsets transcriptomes cannot; practically it sharpens cell identity and state by combining complementary distinctions, and enables transfer and imputation across datasets, extending expensive assays and checking them; the counterweight is that integration imposes an assumed relationship and removes real signal where that assumption is wrong or where batch is confounded with biology.

</details>

**Q2.** What is the difference between matched and unmatched data?

<details>
<summary>Show answer & key points</summary>

**Answer.** Matched data, also called paired, means that all modalities were measured in the same individual cells, so that the correspondence between a cell's measurements in each modality is given directly by the experiment and cell number one in the transcriptome is the same physical cell as cell number one in the chromatin or protein data. Unmatched data, also called unpaired or diagonal, means that the modalities were measured in different cells, possibly from different aliquots of the same sample or from different samples altogether, so no correspondence is known and it must be inferred computationally. The distinction is decisive for method design. With matched data the integration problem reduces to learning a joint representation of quantities already known to belong together, so the modalities supply mutually constraining views of the same object and alignment can be supervised by the pairing itself. With unmatched data there is nothing to pair, and the only recourse is to relate the two distributions, by finding a shared space in which their overall structure corresponds, by identifying confident partial correspondences such as mutual nearest neighbours to serve as anchors, or by solving a transport problem that couples the two distributions subject to constraints conserving abundance. The unmatched case is also the common one, since most assays are destructive so a cell measured one way cannot be measured another, and since archived data generally consists of separate experiments; matched protocols exist, such as those combining transcriptome with surface protein or with accessibility, but they cover only a few modality combinations. The validation consequence worth adding is that matched data provides ground truth for unmatched methods, since pairing can be hidden and the method's recovery of it scored.

**Key points:** matched or paired means all modalities measured in the same cells so correspondence is given by the experiment; unmatched, unpaired or diagonal means different cells, possibly different aliquots or samples, so correspondence must be inferred; with matched data integration reduces to a joint representation of known-corresponding quantities with alignment supervised by the pairing, while unmatched data requires relating distributions through a shared space, confident partial correspondences such as mutual nearest neighbours as anchors, or transport coupling under abundance-conserving constraints; unmatched is the common case since destructive assays prevent re-measuring a cell and archives hold separate experiments, with matched protocols existing for only a few combinations; matched data supplies ground truth for unmatched methods by hiding the pairing and scoring its recovery.

</details>

**Q3.** What advantages does middle integration have over early and late integration?

<details>
<summary>Show answer & key points</summary>

**Answer.** Middle integration combines the modalities at the level of learned features rather than at the level of raw measurements or of final results, encoding each modality separately and mapping the encodings into a shared representation, and this placement is what gives it the advantages of both alternatives without their principal defects. Against early integration, which concatenates raw features into a single matrix and analyses it as one dataset, the advantage is that each modality can be modelled with statistics appropriate to it: transcript counts are overdispersed and call for a count model, chromatin accessibility is near-binary and extremely sparse, and protein measurements have a different scale and noise structure again, so concatenation forces a single treatment on quantities that require different ones and lets whichever modality has more features or greater variance dominate the combined analysis regardless of its informativeness. Against late integration, which analyses each modality independently to a result and combines the results, the advantage is that relationships between the modalities are modelled rather than lost: a pattern that appears only in the joint structure, such as a population distinguished by a particular combination of accessibility and expression that neither resolves alone, is invisible to a procedure that never compares the modalities before reaching conclusions. The combination of the two advantages is that shared structure is captured, because the encodings are mapped into one space, while modality-specific information is preserved, because each encoder retains what is particular to its input, and both alignment and interpretability improve as a consequence. This is why essentially every modern integration method has this shape, with modality-specific encoders feeding a shared latent space, and it is also why the choice of how strongly to align the encodings becomes the central tuning decision.

**Key points:** middle integration combines at the learned-feature level, encoding each modality separately into a shared representation, gaining both alternatives' benefits without their defects; against early integration's raw concatenation, it lets each modality use appropriate statistics, since counts are overdispersed, accessibility near-binary and extremely sparse, and protein differently scaled and noised, whereas concatenation forces one treatment and lets the modality with more features or greater variance dominate regardless of informativeness; against late integration's combination of separate results, it models inter-modality relationships rather than losing them, so populations defined only by a joint accessibility-expression combination remain findable; together it captures shared structure while preserving modality-specific information, improving alignment and interpretability; hence the universal modality-specific-encoder plus shared-latent-space design, and hence alignment strength as the central tuning decision.

</details>

**Q4.** What representation does Seurat build?

<details>
<summary>Show answer & key points</summary>

**Answer.** A shared latent space in which the modalities are aligned, so that cells from different modalities, or the different measurements of the same cells, occupy one common coordinate system. Having a single representation is what makes the downstream analyses joint rather than parallel: clustering is performed once on the integrated space and so yields populations defined by all modalities together rather than one set of clusters per modality that then have to be reconciled; visualisation likewise embeds all cells in one plot so they can be compared directly; and features can be identified as shared, meaning informative in several modalities, or modality-specific, meaning informative in one, which is itself a biological result since it says which layer distinguishes a given population. The construction proceeds by finding correspondences between datasets, called anchors, typically as mutual nearest neighbours in a reduced shared subspace, scoring and filtering them so that unreliable pairs are discarded, and then estimating from the surviving anchors a transformation that is applied to all cells, so a modest set of confident correspondences determines the global alignment. For matched data, where modalities are measured in the same cells, weighted nearest neighbour analysis instead constructs a graph in which each cell's neighbourhood is determined by a per-cell weighted combination of the modalities, which is a graph-level rather than a coordinate-level integration but serves the same purpose of supplying one structure on which joint clustering and visualisation are run. The caveat worth attaching is that the alignment is an imposed correspondence rather than an observed one, so the degree of alignment is a parameter, and over-alignment merges populations that genuinely differ between datasets while under-alignment leaves the modalities separated.

**Key points:** a shared latent space aligning the modalities into one coordinate system; this makes analyses joint rather than parallel, with clustering performed once to give populations defined by all modalities instead of per-modality clusterings needing reconciliation, visualisation embedding all cells together for direct comparison, and features identifiable as shared or modality-specific, which is itself a result naming the distinguishing layer; built by finding anchors as mutual nearest neighbours in a reduced shared subspace, scoring and filtering them, and estimating a transformation applied to all cells so few confident correspondences set the global alignment; for matched data, weighted nearest neighbour analysis builds a graph from a per-cell weighted combination of modalities, integrating at graph rather than coordinate level for the same purpose; the caveat is that alignment is imposed not observed, making its degree a parameter that over-merges genuinely different populations or under-aligns the modalities.

</details>

**Q5.** What is the intuition behind how Seurat determines the importance of modalities?

<details>
<summary>Show answer & key points</summary>

**Answer.** That a modality should count in proportion to how much relevant information it actually contributes to resolving the cells in question, rather than in proportion to how many features it has or how much variance it carries, so that a dominant modality does not overshadow one whose signal is weaker but biologically important. The mechanism in weighted nearest neighbour analysis implements this by asking, for each cell separately, how informative each modality is about that cell: the cell's neighbours are identified using each modality in turn, and each set of neighbours is used to predict the cell's own profile, with the modality whose neighbours predict better judged more informative for that cell and weighted accordingly. The intuition is that if a modality places a cell among neighbours that genuinely resemble it, that modality is capturing the cell's identity, whereas if its neighbours are a poor guide, the modality is contributing mostly noise for that cell. The decisive design choice is that the weight is computed per cell rather than globally, and the reason is that which modality is informative varies by cell type: subsets of T cells separate clearly on surface protein while being nearly indistinguishable transcriptionally, whereas other distinctions are the reverse, so any single global weighting must compromise between cell types and will misrepresent some of them. A per-cell weight lets the integrated neighbourhood graph be built from protein where protein resolves identity and from transcriptome where the transcriptome does, which is why the method recovers populations that neither modality alone defines. The limitation is that the criterion rewards modalities that predict the measured profile, which is self-referential, so a modality that is internally consistent but biologically uninformative can still be weighted highly.

**Key points:** weight each modality by the relevant information it contributes to resolving cells, not by feature count or variance, so dominant modalities do not overshadow weaker but important ones; the mechanism identifies each cell's neighbours using each modality in turn and tests how well each neighbour set predicts the cell's own profile, weighting the better predictor higher, on the intuition that a modality placing a cell among genuinely similar neighbours is capturing its identity while a poor guide contributes noise; the weight is per cell rather than global because informativeness varies by cell type, with T-cell subsets separating on surface protein but not transcriptionally and other distinctions the reverse, so a global weight must compromise and misrepresent some types; per-cell weighting builds the graph from whichever modality resolves each cell, recovering populations neither defines alone; the limitation is that the self-referential criterion can reward internally consistent but biologically uninformative modalities.

</details>

**Q6.** What are the roles of anchors in Seurat?

<details>
<summary>Show answer & key points</summary>

**Answer.** Anchors are pairs of cells, or in some applications of features, in different datasets or modalities that have been identified as corresponding to one another, and they serve as the reference points from which the alignment is built. They are found by projecting the datasets into a shared reduced subspace and taking mutual nearest neighbours, meaning pairs in which each member is among the other's nearest neighbours when searching across datasets, a criterion chosen because mutuality is a much stronger indication of genuine correspondence than one-sided proximity, which any cell can achieve by being near the edge of the other dataset's distribution. Their role is to convert a problem with no known correspondence into one with a set of hypothesised correspondences, from which a transformation aligning the datasets can be estimated and then applied to every cell, so a modest number of confident pairs determines the global alignment and individual cells without a counterpart are carried along by the transformation rather than needing one. Because the whole alignment rests on them, anchors are scored for reliability, using the consistency of each pair with its neighbourhood, and low-scoring anchors are filtered out, which is essential since a spurious pair linking two genuinely different populations would otherwise pull them together and merge them. Anchors also support label and data transfer, since once pairs are established the annotations or measurements of one dataset can be propagated to the other through them, which is how reference-based annotation and modality imputation are implemented in the same framework. The limitation to state is that anchors presuppose shared populations: when one dataset contains a population absent from the other, there are no correct anchors for it, and the risk is that it is anchored incorrectly to the nearest available population and thereby erased.

**Key points:** anchors are corresponding pairs of cells or features across datasets or modalities, serving as reference points for alignment; found as mutual nearest neighbours in a shared reduced subspace, with mutuality a far stronger correspondence criterion than one-sided proximity, which edge-of-distribution cells achieve trivially; their role is to turn an unknown correspondence into hypothesised ones, from which a transformation is estimated and applied to all cells, so few confident pairs set the global alignment and counterpart-free cells are carried along; they are scored by neighbourhood consistency and filtered, since a spurious pair linking different populations would merge them; they also enable label and data transfer, implementing reference-based annotation and modality imputation in the same framework; the limitation is that anchors presuppose shared populations, so a population present in only one dataset has no correct anchors and risks being anchored to the nearest available population and erased.

</details>

**Q7.** How does the framework by Yang et al. ensure the latent representations of different modalities are aligned?

<details>
<summary>Show answer & key points</summary>

**Answer.** Through shared loss terms and regularisation that explicitly penalise disagreement between the modalities' representations, so that corresponding cells or features are driven to similar points in the shared space rather than merely being placed in the same space. The underlying architecture is the middle-integration shape, with a separate encoder per modality mapping into one latent space and a decoder per modality mapping back, and the point to appreciate is that nothing in a reconstruction objective alone produces alignment: each encoder could occupy a disjoint region of the latent space and reconstruct its own modality perfectly, which would satisfy the reconstruction losses while leaving the representations unrelated. The alignment terms supply the missing constraint. Where pairing is known, a term directly penalises the distance between the two encodings of the same cell, which is the strongest available form of supervision. Where it is not, alignment is enforced at the level of distributions, by penalising discrepancy between the distributions of latent codes from each modality using a measure such as maximum mean discrepancy, or by adversarial training in which a discriminator attempts to identify which modality a code came from and the encoders are trained to defeat it, so that success means the codes are indistinguishable by modality. Cycle-consistency terms, requiring that encoding in one modality and decoding in the other and back returns the original, add a further constraint that the correspondence be invertible. The trade-off to state is that these terms pull against reconstruction: strong alignment can force the representations together at the cost of discarding modality-specific information, and if the modality difference is confounded with a biological difference, alignment removes the biology along with the modality effect.

**Key points:** shared loss terms and regularisation penalising disagreement so corresponding cells or features map to similar points, not merely the same space; the architecture is per-modality encoders into one latent space with per-modality decoders, and reconstruction alone does not align, since disjoint latent regions reconstruct perfectly while leaving representations unrelated; with known pairing a term penalises the distance between the two encodings of one cell, the strongest supervision; without pairing, alignment is enforced distributionally by a discrepancy measure such as maximum mean discrepancy or adversarially by a modality discriminator the encoders must defeat so codes become modality-indistinguishable; cycle-consistency additionally requires the correspondence be invertible; the trade-off is that alignment pulls against reconstruction, discarding modality-specific information when strong, and removes biology where the modality difference is confounded with a biological one.

</details>

**Q8.** How can one translate from one modality to another in that framework?

<details>
<summary>Show answer & key points</summary>

**Answer.** By composing the encoder of the source modality with the decoder of the target one. Because every modality's encoder maps into the same latent space and every modality's decoder maps out of it, a cell measured in only one modality can be encoded into the shared representation and then decoded through a different modality's decoder, producing a prediction of what that cell's measurement in the unmeasured modality would have been. Training makes this composition meaningful: the reconstruction losses ensure each decoder can produce valid output in its own modality, while the alignment terms ensure that a given cell's codes from different modalities land in the same region, so that a code arriving from the source encoder is one the target decoder interprets correctly rather than one it has never seen. Where paired data are available the composition can be supervised directly by penalising the difference between the translated output and the true measurement, and cycle-consistency terms requiring that a round trip through both modalities returns the original provide a further constraint when pairing is absent. The same mechanism serves imputation of a missing modality, which is translation applied to cells for which that modality was never measured, and it is the basis for using one expensive assay to annotate many cheap ones. The caveat belongs with the mechanism and is the recurring one across this site: a translated measurement is predicted from its correlation with the measured modality, so it is accurate for features strongly coupled to the input and unreliable for features largely independent of it, which are precisely the features that would have justified measuring the second modality. Translated values should therefore be treated as hypotheses, and any conclusion that depends on a specific predicted feature should be confirmed by measuring it.

**Key points:** compose the source modality's encoder with the target modality's decoder, since all encoders map into and all decoders out of one shared latent space, so a cell measured in one modality is encoded and decoded as another; training makes this valid, with reconstruction losses ensuring each decoder produces proper output and alignment terms ensuring a cell's codes from different modalities coincide so the arriving code is interpretable; paired data allow direct supervision against the true measurement, and cycle-consistency constrains round trips when pairing is absent; the same mechanism imputes missing modalities and lets one expensive assay annotate many cheap ones; the caveat is that translation predicts from correlation with the input, so it is accurate for strongly coupled features and unreliable for independent ones, which are exactly those justifying the second measurement, making translated values hypotheses needing confirmation.

</details>

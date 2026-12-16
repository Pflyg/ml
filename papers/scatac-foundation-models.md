# Single-Cell Epigenome Foundation Models: ChromFound and EpiAgent

**Papers:** **ChromFound**, "Towards a universal foundation model for single-cell chromatin accessibility data" ([arXiv:2505.12638](https://arxiv.org/abs/2505.12638), 2025) · **EpiAgent**, "Foundation model for single-cell epigenomic data" ([bioRxiv 2024.12.19.629312](https://doi.org/10.1101/2024.12.19.629312)) · related: [GET](papers/get.md) (pseudobulk accessibility → expression), scBasset, CellSpace. **These are recent preprints — verify architecture details and any published version before quoting.**
**Lecture link:** L5/L7–L8 — the **epigenome** branch of single-cell foundation models, filling the gap left by the transcriptome-only models. Compare [scGPT](papers/scgpt.md), [Geneformer](papers/geneformer.md), [scPRINT](papers/scprint.md) (all RNA), [GET](papers/get.md) (accessibility, but pseudobulk and supervised), [ChromBPNet](papers/chrombpnet.md), [ChromHMM](papers/chromhmm.md), [the zero-shot critique](papers/scfm-zeroshot.md).
**Keywords:** scATAC-seq, single-cell epigenomics, foundation model, ChromFound, EpiAgent, cCRE vocabulary, genome-aware tokenization, sparsity, binarised counts, peak set, hybrid architecture, cell representation, cross-dataset peaks, feature space mismatch, zero-shot

> **🔑 INPUT → OUTPUT**
>
> | | ChromFound | EpiAgent |
> |---|---|---|
> | **Input** | (cite index="65-1">Single-cell scATAC-seq profiles, representing open chromatin regions using genome-aware tokenization</cite> | Single-cell epigenomic profiles over a **cCRE vocabulary** — (cite index="68-1">approximately 1.4 billion parameters, including a cCRE</cite> component |
> | **Architecture** | (cite index="65-1">A hybrid architecture to capture genome-wide regulatory context from sparse chromatin accessibility profiles</cite> | Transformer |
> | **Scale** | (cite index="69-1">Trained on 1.97 million single-cell profiles</cite> | ~1.4 B parameters |
> | **Output** | A cell representation, then task heads (annotation, integration, imputation) | Same family of outputs |
> | **Claim** | (cite index="69-1">"To the best of our knowledge, the first foundation model specifically for scATAC-seq data"</cite> | (cite index="68-1">A pressing need for a foundation model and innovative pretraining strategies tailored to the unique characteristics of scATAC-seq data</cite> |

> **TL;DR.** Every foundation model on this site so far reads **RNA**. But (cite index="68-1">chromatin accessibility data contain more fundamental regulatory context that governs transcription</cite>, and the single-cell foundation-model literature had largely skipped it. The reason is technical and specific: scATAC data are **far sparser than scRNA** (a diploid locus yields at most two reads per cell, so a cell's profile is essentially binary and mostly zero) and, worse, **there is no fixed feature vocabulary** — peaks are called per dataset, so two experiments do not share columns. ChromFound and EpiAgent are two answers: **genome-aware tokenization** of open regions, and a **fixed cCRE vocabulary**.

> **🧭 EXAM USE.** Three things, and they are conceptual rather than numeric. (1) **Why scATAC is harder than scRNA for a foundation model** — the sparsity and vocabulary arguments, which are the whole motivation. (2) **Fixed vocabulary versus genome-aware tokenization** as two solutions to the same problem, with different trade-offs. (3) **Why the standard scFM critique applies here with extra force**, because the baselines in this field are strong.

---

## 1. Why the epigenome was skipped, and why it shouldn't have been

(cite index="68-1">Within single-cell sequencing, foundation models have primarily been employed to simultaneously resolve cell representations and capture gene co-expression patterns in transcriptomic data. In contrast, chromatin accessibility data contain more fundamental regulatory context that governs transcription, while developing a transformer-based foundation model to harness these data faces two major obstacles.</cite>

🧮 **Obstacle one: sparsity is categorically worse than in RNA.** This is the argument to be able to give precisely. A gene can be transcribed into hundreds of mRNA molecules, so scRNA-seq counts carry graded quantitative information even when shallow. A genomic locus exists in **two copies** in a diploid cell, so the maximum possible count at a peak is two, and in practice capture efficiency means most accessible regions yield **zero** reads in any given cell. Consequences:
- A cell's accessibility profile is effectively **binary and ~99% zero**.
- A zero is uninformative: it cannot be distinguished between "closed" and "open but not captured" — a far more severe version of scRNA dropout, because there is no count magnitude to help.
- Therefore **ranking tokens by expression, which is how Geneformer and [Nicheformer](papers/nicheformer.md) tokenize, is unavailable**: you cannot rank what is almost all ties at zero and one. The tokenization scheme must be rethought, which is exactly what both papers do.

🧮 **Obstacle two: no fixed vocabulary — the deeper problem.** In scRNA-seq the feature space is **genes**, which are the same in every experiment: an scGPT trained on one dataset applies to another because both have a `CD3E` column. In scATAC the features are **peaks**, called by running a peak-caller on that dataset, so peak boundaries differ between experiments, peak counts differ, and two datasets literally do not share columns. **A model trained on one peak set cannot ingest another dataset at all** without re-mapping. This is why the transcriptome models could not simply be ported, and it is a structural problem rather than an engineering inconvenience.

| Solution | How | Trade-off |
|---|---|---|
| **Fixed cCRE vocabulary** (EpiAgent) | Adopt a reference set of candidate cis-regulatory elements as the universal feature space; every dataset is projected onto it | Gives a stable vocabulary like genes, so the scRNA playbook transfers. But the reference is fixed, so **accessibility outside annotated cCREs is discarded**, and cCRE catalogues are biased toward what consortia profiled — the same closed-vocabulary limitation as [ENCODE cCREs](papers/encode-ccres.md) themselves |
| **Genome-aware tokenization** (ChromFound) | (cite index="65-1">Represent open chromatin regions using genome-aware tokenization</cite> — encode regions by genomic position rather than by membership in a fixed list | No catalogue dependence, and novel regions are representable. But positions must be made comparable across datasets with different peak boundaries, and the model must learn what a reference would otherwise have supplied |

⚖️ **This is the same fixed-vocabulary-versus-open-representation tension as elsewhere in the course** — [Decima](papers/decima.md)'s fixed output index of cellular contexts versus [AlphaGenome 2](papers/alphagenome2.md)'s condition-as-input, and [TranscriptFormer](papers/transcriptformer.md)'s orthologue vocabulary. **A fixed vocabulary buys transfer and costs coverage; an open representation buys coverage and costs the free alignment a vocabulary provides.** Being able to state that generally, and instantiate it in three places, is worth more than remembering either model's parameter count.

---

## 2. Scale, and what it does and does not mean

(cite index="69-1">ChromFound is trained on 1.97 million single-cell profiles.</cite> EpiAgent has (cite index="68-1">approximately 1.4 billion parameters.</cite>

⚠️ **Note the mismatch in what is being reported.** One paper quotes a **data** figure and the other a **parameter** figure, and they are not comparable. More importantly, 1.97 million cells is **one to two orders of magnitude smaller** than the transcriptomic corpora — [scPRINT](papers/scprint.md) uses over 50 million, [Nicheformer](papers/nicheformer.md) over 110 million, [TranscriptFormer](papers/transcriptformer.md) up to 112 million. That is not a criticism of the papers but a fact about the field: far less scATAC exists, and the vocabulary problem means not all of it can be pooled easily. **So the central premise of foundation models — that scale produces transferable representations — is being tested here at much smaller scale**, while a 1.4-billion-parameter model on under two million sparse, binary profiles is a notably high parameter-to-data ratio.

---

## 3. Why the standard critique applies with extra force here

[The zero-shot evaluation of single-cell foundation models](papers/scfm-zeroshot.md) found frozen scGPT and Geneformer embeddings frequently beaten by selecting 2,000 highly variable genes, with scVI and Harmony leading on batch metrics. **In the scATAC setting the corresponding baselines are, if anything, stronger**, and any new model must beat them:

| Baseline | Why it is strong |
|---|---|
| **LSI / TF-IDF then SVD** | The standard scATAC pipeline. On binary, sparse, high-dimensional data, TF-IDF followed by truncated SVD is remarkably effective and extremely cheap — the direct analogue of highly variable gene selection, and the one to demand |
| **Gene activity scores** | Aggregate accessibility near each gene to produce a pseudo-expression matrix, then use any mature scRNA method. Crude, but it imports the entire RNA toolkit |
| **cisTopic / topic models** | Latent Dirichlet allocation suits sparse binary count data well and was designed for this problem |
| **PeakVI / scVI-family** | A VAE with an appropriate likelihood for binarised accessibility, giving a posterior rather than a point embedding |

🧮 **Why sparsity makes simple baselines competitive, which is the deeper reason to demand them.** With an essentially binary matrix, much of the information is in **which** regions are open rather than in any magnitude, and linear dimensionality reduction on a binary matrix captures co-occurrence structure efficiently. A transformer's advantages — modelling higher-order interactions between features, and context-dependent reweighting — have less to bite on when each feature carries one bit. So the gap a foundation model must demonstrate is narrower here than in RNA, and the burden of proof correspondingly higher. **Any evaluation lacking an LSI baseline on the same cells and the same peaks should not be accepted.**

---

## 4. What these models are actually for

The realistic uses, which are also where they would be judged:
- **Cell-type annotation** in scATAC, which is genuinely hard because marker-based assignment does not transfer directly from RNA.
- **Integration** across datasets with different peak sets — this is the task where the vocabulary solution pays off, and where no simple baseline works well, so it is the most defensible claim.
- **Imputation / denoising** of the sparse accessibility matrix, with the same caution as [MAGIC](papers/magic.md): imputed values look like data and cannot support inference that assumes independent observations.
- **Cross-modality transfer** to RNA, where [GLUE](papers/glue.md) and [Seurat WNN](papers/seurat-wnn.md) are the incumbents.

⚖️ **The integration claim is the one to take seriously.** Cell-type annotation can be done reasonably by LSI plus a classifier, and imputation is of dubious value. But integrating scATAC datasets with incompatible peak sets is a real, unsolved, widely encountered problem that the fixed-vocabulary or genome-aware-tokenization approaches address **by construction**, not by learned performance. **A good answer on this topic distinguishes claims supported by architecture from claims supported by benchmark numbers** — the first survive scrutiny better.

---

## 5. Limitations

- **Extreme sparsity and binarity**: a zero cannot be distinguished between closed and uncaptured, with no count magnitude to help (§1).
- **Corpora are 1–2 orders of magnitude smaller** than transcriptomic ones (§2), so the scaling premise is weakly tested, and the parameter-to-data ratio is high.
- **Fixed cCRE vocabularies inherit catalogue bias** and discard accessibility outside annotated elements (§1).
- **Genome-aware tokenization must solve cross-dataset peak alignment** that a fixed vocabulary gets for free (§1).
- **Strong simple baselines** — LSI/TF-IDF, cisTopic, PeakVI, gene activity scores — and sparsity narrows the gap a transformer can open (§3).
- **These are preprints**; architectures and numbers may change, and the "first foundation model for scATAC" claim is contested by concurrent work.
- **Accessibility is not function**: an open region is not necessarily active, which is the standing gap between accessibility and [CRISPRi-validated](papers/abc-crispri.md) regulatory effect.
- **No variant interpretation**, for the same reason as [GET](papers/get.md): the input is regions, not nucleotides.

---

## 6. Exam-style questions

**Q1.** Why is scATAC harder than scRNA for a foundation model? Give both obstacles.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The first obstacle is that sparsity is categorically worse rather than merely greater in degree. A gene can be transcribed into hundreds of messenger RNA molecules, so single-cell RNA counts retain graded quantitative information even at shallow depth, whereas a genomic locus exists in only two copies in a diploid cell, so the maximum possible count at any peak is two and in practice capture efficiency means most accessible regions yield zero reads in a given cell. A cell's accessibility profile is therefore effectively binary and roughly ninety-nine per cent zero, and a zero is uninformative because it cannot be distinguished between the region being closed and the region being open but uncaptured, which is a far more severe version of RNA dropout since there is no count magnitude to help disambiguate. A direct consequence is that ranking features by expression, which is how Geneformer and Nicheformer tokenize cells, is simply unavailable, because one cannot rank values that are almost all ties at zero and one, so the tokenization scheme must be redesigned. The second and deeper obstacle is that there is no fixed feature vocabulary. In RNA the features are genes, which are the same across every experiment, so a model trained on one dataset applies to another because both have the same gene columns; in ATAC the features are peaks called by running a peak-caller on each dataset, so boundaries and counts differ between experiments and two datasets do not literally share columns, meaning a model trained on one peak set cannot ingest another dataset at all without remapping. This is a structural problem rather than an engineering inconvenience, and it is the reason the transcriptome models could not simply be ported to accessibility data.

**Grading keywords:** two gene copies cap counts at two, so profiles are binary and ~99% zero, unlike graded RNA counts (0.75); a zero conflates closed with uncaptured, with no magnitude to disambiguate (0.5); rank-based tokenization is therefore unavailable, unlike Geneformer and Nicheformer (0.5); no fixed vocabulary, since peaks are called per dataset so columns differ, unlike genes (0.75); this is structural, which is why RNA models could not be ported (0.25).

</details>

**Q2.** Compare a fixed cCRE vocabulary with genome-aware tokenization.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Both solve the vocabulary problem and they trade off in opposite directions. A fixed vocabulary of candidate cis-regulatory elements, as used by EpiAgent, adopts a reference catalogue as the universal feature space and projects every dataset onto it, which yields a stable vocabulary functioning much as genes do in RNA, so the entire transcriptome foundation-model playbook transfers directly and cross-dataset integration becomes trivial because all datasets share columns by construction. Its cost is that the reference is fixed, so accessibility falling outside annotated cis-regulatory elements is discarded, and catalogues are biased toward whatever consortia profiled, which is the same closed-vocabulary limitation that attaches to the ENCODE candidate element set itself; a regulatory region active only in an unprofiled cell type may be absent from the catalogue and therefore invisible. Genome-aware tokenization, as used by ChromFound, instead encodes open regions by their genomic position rather than by membership in a fixed list, so there is no catalogue dependence and novel regions remain representable. Its cost is that positions must be made comparable across datasets whose peak boundaries differ, so the model must learn the alignment that a reference vocabulary would have supplied for free, which is additional work for the model and an additional source of failure. The general pattern is one that recurs through the course: a fixed vocabulary buys transfer and costs coverage, while an open representation buys coverage and costs the free alignment a vocabulary provides. The same tension appears in Decima's fixed output index of cellular contexts against AlphaGenome 2's condition-as-input design, and in TranscriptFormer's orthologue vocabulary across species.

**Grading keywords:** fixed cCRE catalogue gives a stable gene-like vocabulary so the RNA playbook transfers and integration is trivial by construction (0.75); its cost is discarding non-catalogue accessibility and inheriting consortium bias, as with ENCODE cCREs (0.5); genome-aware tokenization avoids catalogue dependence and represents novel regions (0.5); its cost is learning cross-dataset position alignment that a vocabulary supplies free (0.5); states the general trade-off and instantiates it elsewhere, Decima versus AlphaGenome 2, TranscriptFormer orthologues (0.75).

</details>

**Q3.** Which baselines must an scATAC foundation model beat, and why are they strong?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Four, and the first is non-negotiable. Latent semantic indexing, that is term-frequency inverse-document-frequency weighting followed by truncated singular value decomposition, is the standard scATAC pipeline and is remarkably effective on binary, sparse, high-dimensional data while being extremely cheap; it is the direct analogue of highly variable gene selection in the RNA setting and is the baseline to demand on the same cells and the same peaks. Gene activity scores, which aggregate accessibility near each gene to produce a pseudo-expression matrix, are crude but import the entire mature RNA toolkit. Topic models such as cisTopic apply latent Dirichlet allocation, which suits sparse binary count data well and was designed for precisely this problem. PeakVI and related variational autoencoders use a likelihood appropriate to binarised accessibility and return a posterior rather than a point embedding, which additionally supports uncertainty-aware downstream use. The reason these are strong is the same sparsity that motivates the foundation models: with an essentially binary matrix, most of the information lies in which regions are open rather than in any magnitude, and linear dimensionality reduction captures co-occurrence structure in such a matrix very efficiently, whereas a transformer's distinctive advantages, namely modelling higher-order interactions among features and context-dependent reweighting, have much less to work with when each feature carries only one bit. The gap a foundation model must open is therefore narrower here than in RNA and the burden of proof correspondingly higher, which is why any evaluation lacking a latent semantic indexing baseline on identical data should not be accepted, and why the zero-shot critique of transcriptomic foundation models applies here with extra force.

**Grading keywords:** LSI with TF-IDF and SVD as the mandatory baseline, analogous to HVG selection (0.75); gene activity scores importing the RNA toolkit; cisTopic topic models suited to sparse binary data; PeakVI with an appropriate likelihood and a posterior (0.75); sparsity means information is in which regions are open, so linear methods capture co-occurrence efficiently while transformers have less to exploit per feature (0.75); hence a narrower gap and a higher burden of proof (0.25).

</details>

**Q4.** Comment on the scale figures reported for these models.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The first observation is that the two papers report different kinds of figure and these are not comparable: ChromFound is described by its training data, one point nine seven million single-cell profiles, while EpiAgent is described by its parameter count, approximately one point four billion. The more substantive observation concerns magnitude. A corpus of under two million cells is one to two orders of magnitude smaller than the transcriptomic corpora used by comparable models, since scPRINT uses more than fifty million cells, Nicheformer over one hundred and ten million and TranscriptFormer up to one hundred and twelve million. This is not a criticism of the papers but a fact about the field, since far less single-cell ATAC data exists and the vocabulary problem means that what exists cannot all be pooled easily. The consequence matters for interpretation, however, because the central premise of the foundation-model approach is that scale produces transferable representations, and that premise is therefore being tested here at a scale at which it has not been demonstrated even in the transcriptomic setting, where the zero-shot evaluation work found that scaling the corpus did not reliably improve downstream performance. The combination of roughly one and a half billion parameters with under two million sparse and effectively binary profiles is also a notably high parameter-to-data ratio, so questions about overfitting and about what the parameters are encoding are reasonable; a useful diagnostic would be a scaling curve showing downstream performance against corpus size and against parameter count, which would establish whether more data would help and whether the parameter count is doing work.

**Grading keywords:** the two figures are of different kinds and not comparable (0.5); ~2 M cells is one to two orders smaller than scPRINT, Nicheformer and TranscriptFormer corpora, with figures (0.75); this reflects data availability and the vocabulary problem, not author choice (0.5); the scaling premise is tested at a scale where it was not demonstrated even for RNA, where scaling did not reliably help (0.75); high parameter-to-data ratio, with a scaling curve as the diagnostic (0.5).

</details>

**Q5.** Which of these models' claimed uses is most defensible, and why?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Integration across datasets with incompatible peak sets. The reason is that this claim is supported by architecture rather than by benchmark performance: a fixed candidate cis-regulatory element vocabulary makes all datasets share columns by construction, and genome-aware tokenization provides a dataset-independent encoding of regions, so in either case the integration capability follows from the design and does not depend on a learned advantage that a benchmark might later fail to reproduce. It is also a real, frequently encountered and genuinely unsolved problem for which no simple baseline works well, since latent semantic indexing operates within a fixed peak set and cannot be applied across incompatible ones without remapping, which is exactly the step that loses information. By contrast, cell-type annotation can be done reasonably by latent semantic indexing followed by a classifier, so the headroom is limited and any claim there must beat that baseline on identical data. Imputation or denoising of the sparse accessibility matrix is of dubious value and carries the MAGIC warning, namely that imputed values look like data while violating the independence assumptions of downstream tests, so smoothing can manufacture apparent structure. Cross-modality transfer to RNA has strong incumbents in GLUE and Seurat weighted nearest neighbours, which are mature and well benchmarked. The general lesson worth stating is to distinguish claims supported by architecture from claims supported by benchmark numbers, because the former survive scrutiny better: a capability that follows from how the input is represented cannot be eroded by a reviewer finding a stronger baseline, whereas a performance margin can be and frequently is.

**Grading keywords:** integration across incompatible peak sets, supported by architecture rather than performance (0.75); no simple baseline works, since LSI operates within a fixed peak set (0.5); annotation has limited headroom given LSI plus a classifier (0.5); imputation carries the MAGIC warning about values that look like data (0.5); cross-modality has strong incumbents in GLUE and WNN (0.25); the general lesson distinguishing architectural from benchmark claims (0.5).

</details>

**Q6.** Why can these models not be used for variant interpretation?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** For the same structural reason as GET: the input representation contains regions, not nucleotides. A cell's profile is a vector over peaks or candidate regulatory elements indicating which are accessible, and a single-base substitution does not change which regions are open in any way the representation can express, so there is no principled operation corresponding to asking what a variant would do. Changing one base leaves the input matrix identical, and therefore the prediction identical, which means the model is silent on the question rather than wrong about it. This contrasts with sequence models such as Borzoi, Decima or AlphaGenome, whose input is one-hot encoded DNA, so a variant corresponds to flipping entries in the input and the effect is read off as the difference between two predictions. The implication is that the accessibility-based and sequence-based families answer different questions and are complementary rather than competing: the accessibility models take the regulatory landscape as measured and reason about cells, while the sequence models infer the landscape from sequence and can therefore reason about genetic change. A further and related limitation worth adding is that accessibility is not function, since an open region is not necessarily an active regulatory element, so even for the questions these models can address there remains a gap between what they predict and what a CRISPR interference experiment would measure, which is the same gap that separates correlative from interventional evidence throughout this part of the course.

**Grading keywords:** the input is regions not nucleotides, so a base change leaves the input and prediction identical, making the model silent rather than wrong (0.75); contrast with one-hot sequence models where a variant flips input entries and the effect is a difference of predictions (0.75); the two families are complementary, measured landscape versus inferred landscape (0.5); accessibility is not function, leaving the correlative-versus-interventional gap (0.5).

</details>

**Q7.** Why does binarity specifically undermine rank-based tokenization?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Rank-based tokenization, as used by Geneformer and inherited by Nicheformer, works by ordering a cell's features by expression and feeding the ordered feature identities as a token sequence, so that the model receives information about which features are most prominent in this cell. Its appeal is that it discards absolute magnitude and so becomes invariant to sequencing depth and to any monotone normalisation. The scheme requires, however, that the values being ranked be meaningfully distinguishable, and in accessibility data they are not: because a locus exists in two copies and capture is inefficient, nearly every value is zero and the remainder are almost all one, so a ranking is a list that is overwhelmingly ties. Any ordering imposed on those ties is arbitrary, which means the token sequence would be substantially determined by whatever tie-breaking rule was used rather than by the biology, and the model would be learning from an artefact of that rule. There is a second and subtler problem: even if ties were broken sensibly, the ranking conveys little, because with binary data the informative content is which features are non-zero rather than how they are ordered among themselves, so the ordering adds no information beyond the set membership. That is why both ChromFound and EpiAgent must redesign tokenization rather than port the existing scheme, using genome-aware encoding of regions and a fixed candidate element vocabulary respectively, and it is a clean example of a representational choice being dictated by the measurement's statistics rather than by modelling preference.

**Grading keywords:** rank tokenization orders features by expression for depth invariance, requiring distinguishable values (0.5); accessibility values are almost all zero with the rest almost all one, so a ranking is overwhelmingly ties (0.75); tie-breaking would then determine the sequence, so the model learns an artefact (0.75); even broken sensibly, ordering adds nothing beyond set membership for binary data (0.5); hence both models redesign tokenization, dictated by measurement statistics (0.25).

</details>

**Q8.** Design the evaluation that would establish one of these models is worth using.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** I would organise it around the one claim supported by architecture and the ones that need performance evidence, and treat them differently. For cross-dataset integration, which follows from the representation, the question is not whether it works but how well it preserves biology, so I would evaluate on datasets with incompatible peak sets and independently known cell-type labels, reporting both batch-mixing and biological-conservation metrics rather than mixing alone, since a representation that mixes datasets perfectly by destroying cell-type structure scores well on mixing and is useless; the comparator is a remapping-plus-latent-semantic-indexing pipeline, which is what people currently do. For annotation and representation quality, the mandatory baselines are latent semantic indexing with term-frequency inverse-document-frequency on the same cells and the same peaks, cisTopic, PeakVI and gene activity scores, all evaluated with an identical and preferably linear probe so that the head cannot compensate for a weak representation; and the decisive ablation is the same architecture randomly initialised and fine-tuned identically, which isolates pretraining from architecture. Because the scaling premise is weakly tested at this corpus size, I would require a scaling curve of downstream performance against both corpus size and parameter count, which would show whether more data would help and whether a one-point-four-billion-parameter model is justified on under two million sparse profiles. For imputation I would avoid evaluating on reconstruction of held-out entries, which rewards smoothing, and instead ask whether a downstream inference performed on imputed data reaches the same conclusion as the same inference on deeply sequenced data, since that is the use and since imputed values violate the independence assumptions of standard tests. Finally, because accessibility is not function, I would include at least one interventional anchor, asking whether regions the model treats as important are enriched among CRISPR interference hits, which connects the representation to causal regulatory effect rather than to correlation.

**Grading keywords:** separates architecturally supported from performance-dependent claims (0.5); integration evaluated with both mixing and biological conservation, against a remap-plus-LSI comparator, noting mixing alone is gameable (0.75); mandatory baselines LSI, cisTopic, PeakVI, gene activity, with an identical linear probe, plus random-initialisation ablation (0.75); scaling curves against corpus size and parameter count given the weakly tested premise (0.5); imputation judged by downstream inference agreement rather than held-out reconstruction (0.5); an interventional anchor against CRISPRi (0.25).

</details>

**Q9.** Where do these sit relative to GET, and do they compete?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** They do not compete, because they differ on two axes simultaneously. GET operates on pseudobulk chromatin accessibility aggregated across cells of a type, and is supervised in the sense that its fine-tuning target is measured gene expression, with its input being a region-by-motif-score matrix over a locus of more than two megabases; its purpose is to predict transcription and to expose transcription factor interactions, so accessibility is an input to a question about expression. ChromFound and EpiAgent operate on individual cells and are self-supervised, taking a single cell's sparse accessibility profile and producing a cell representation; their purpose is to characterise cells, so accessibility is the object of study rather than an input to a different question. The unit of analysis therefore differs, single cells against pseudobulk cell types, as does the direction of inference, from accessibility to cell identity against from accessibility to expression. They are complementary in an obvious way: a single-cell model can define and annotate the cell populations whose pseudobulk accessibility GET then consumes, and in practice that is the pipeline, since GET's pretraining itself uses pseudobulk profiles derived from single-cell ATAC data across two hundred and thirteen cell types. What they share is the standing limitation of the whole accessibility-based family, namely that an assay is required at inference time and that variant effects cannot be scored because the input contains regions rather than nucleotides; and they share the gap between accessibility and function, since an open region is not necessarily active, which only interventional evidence closes.

**Grading keywords:** GET is pseudobulk and supervised to expression, with a region-by-motif input over >2 Mb; the others are single-cell and self-supervised producing cell representations (0.75); the unit of analysis and direction of inference both differ (0.5); complementary, with single-cell models defining the populations GET's pseudobulk consumes, as GET's own pretraining does across 213 cell types (0.75); shared limitations, assay required at inference, no variant scoring, accessibility is not function (0.5).

</details>

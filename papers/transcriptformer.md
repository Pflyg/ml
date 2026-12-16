# TranscriptFormer: A Cross-Species Generative Cell Atlas

**Paper:** Pearce, J. D. *et al.* (Chan Zuckerberg Initiative). "A cross-species generative cell atlas across 1.5 billion years of evolution: the TranscriptFormer single-cell model." *Science* (2025); preprint [bioRxiv 2025.04.25.650731](https://doi.org/10.1101/2025.04.25.650731). **Check the final author list and page numbers before quoting.**
**Lecture link:** L7–L8 (gene representations / foundation models) — the **cross-species, generative** branch. Compare [scGPT](papers/scgpt.md) and [Geneformer](papers/geneformer.md) (human, discriminative), [scFoundation](papers/scfoundation.md), [Nicheformer](papers/nicheformer.md) (two species, spatial), [the zero-shot critique](papers/scfm-zeroshot.md), [the gene-embedding hub](papers/gene-embedding-hub.md).
**Keywords:** TranscriptFormer, cross-species, generative model, autoregressive, joint distribution over genes and expression, 12 species, 1.53 billion years, 112 million cells, orthologue, species transfer, zero-shot cell type classification, disease state prediction, in silico perturbation, gene-gene interaction, transcription factor prompting

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Input** | A cell's gene expression, as a set of (gene, expression level) pairs, together with its species. (cite index="56-1">The model is a generative autoregressive model capturing the joint probability over genes and their expression levels per cell across species.</cite> |
> | **Output** | A **likelihood over cells** — the joint distribution of genes and expression. From it: a cell embedding, a per-cell likelihood (hence zero-shot classification by scoring), and **generated** expression. (cite index="56-1">As a generative model, TranscriptFormer can be prompted to predict cell type-specific transcription factors and gene–gene interactions that align with independent experimental observations.</cite> |
> | **Training data** | (cite index="55-1">Up to 112 million cells spanning 1.53 billion years of evolution across 12 species.</cite> |
> | **Key distinction** | It is **generative over expression**, not an encoder producing an embedding. The embedding is a by-product; the likelihood is the object. |

> **TL;DR.** scGPT and Geneformer are **human** models that produce **embeddings**. TranscriptFormer differs on both axes. It is trained across **12 species spanning 1.53 billion years** — a range including organisms whose last common ancestor predates animals with nervous systems — which forces the representation onto features that are conserved rather than human-specific. And it is **generative and autoregressive** over the joint distribution of genes and expression levels, so it yields a *likelihood* for any cell, which makes zero-shot classification a matter of scoring rather than of training a head, and makes the model promptable: condition on part of a cell and ask what the rest should be.

> **🧭 EXAM USE.** Four things. (1) **Why cross-species pretraining is a claim about inductive bias**, not just more data — the same argument as multi-species training for [DNA language models](papers/dna-language-models.md). (2) **Generative versus discriminative**, and what a likelihood buys. (3) **The orthologue problem** at 1.5 billion years, which is far harder than Nicheformer's human–mouse case. (4) The standing question for every model of this class: **does pretraining beat highly variable genes?**

---

## 1. Two departures from the scGPT line

**(a) Cross-species.** (cite index="55-1">Up to 112 million cells spanning 1.53 billion years of evolution across 12 species.</cite>

🧮 **Why span evolution, which is the interesting design question.** Adding a second species adds data, but that is not the argument. The argument is about what the model is *forced* to learn. A model trained on human cells alone can satisfy its objective using features that are human-specific — particular gene names, particular paralogue usage, human-specific regulatory arrangements — and nothing distinguishes those from features reflecting how cells work in general. Train the same objective across species separated by over a billion years and the only structure available to explain all of them is structure that is **conserved**: the gene programmes that define a cell as secretory, or proliferating, or stressed, which are far older than any one lineage. Cross-species pretraining is therefore an **inductive bias dressed as a dataset**, and it is exactly the argument that the [DNA language model benchmarks](papers/dna-language-models.md) vindicated from the other direction, where (cite index="123-1">models trained solely on human sequences exhibited limited contextual awareness and a reduced ability to differentiate variant effects.</cite> **Two literatures, same conclusion: single-species pretraining learns the species, not the biology.**

⚖️ **And the cost, which must be stated.** Conserved features are by definition the ones shared, so a representation pushed toward them may lose precisely the lineage-specific biology one often cares about — human immune subsets, for instance, have no clean counterpart in a distant invertebrate. There is a real trade-off between a representation that transfers across species and one that resolves fine distinctions within a species, and a paper of this kind must show that the second was not sacrificed for the first.

**(b) Generative and autoregressive.** (cite index="56-1">TranscriptFormer is a generative autoregressive model capturing the joint probability over genes and their expression levels per cell.</cite>

🧮 **What a likelihood buys over an embedding — three things.**

| | Embedding model (scGPT, Geneformer) | Generative model (TranscriptFormer) |
|---|---|---|
| **Output** | A vector per cell | A probability for any cell |
| **Classification** | Train a head on labelled data | **Score** a cell under each class-conditioned model; no head needed |
| **Novelty detection** | No principled mechanism | A low likelihood flags a cell unlike anything in training |
| **Generation / prompting** | Not available | Condition on part of a cell, sample the rest |

The third is what the paper exploits: (cite index="56-1">it can be prompted to predict cell type-specific transcription factors and gene–gene interactions that align with independent experimental observations.</cite> Given a cell type's context, ask the model which transcription factors should be expressed; given one gene, ask what co-occurs. **This is in-context inference from a distribution rather than a separately trained predictor**, and it is the same capability [GeneICL](papers/geneicl.md) exploits.

⚠️ **The caution.** "Aligns with independent experimental observations" is agreement with existing knowledge, and existing knowledge is also what was in the training corpus, since cell-type annotations encode what is known about which factors mark which types. **So agreement is partly expected and partly circular** — the same annotation circularity as [GEARS](papers/gears.md)'s Gene Ontology graph and the [gene-embedding hub](papers/gene-embedding-hub.md)'s consensus validation. The informative test is prospective: a prediction that is *not* in the annotation, validated afterwards.

---

## 2. The orthologue problem

To model 12 species jointly, genes must be placed in a common vocabulary. Across 1.53 billion years this is genuinely hard, and much harder than [Nicheformer](papers/nicheformer.md)'s human–mouse mapping.

🧮 **Why distance makes it hard, concretely.** Over that span, gene families **duplicate, diverge and are lost**, so one-to-one orthology frequently does not exist: a human gene may map to five genes in one species and none in another, and the five may have partitioned the ancestral function between them. Any fixed vocabulary must therefore choose between collapsing a family to one token, which discards the functional division among paralogues, and keeping them separate, which means the "same" biological role appears under different tokens in different species and the model must learn the correspondence it was supposed to be given. **This is precisely the problem [TACTiCS](papers/tactics.md) addresses for cross-species cell-type matching**, and TACTiCS's finding that its gain concentrates in duplicated families, with 94% agreement on one-to-one orthologues, is the relevant warning: wherever orthology is clean the problem is easy, and the hard cases are where methods differ. **An exam answer should flag that the orthologue mapping, not the transformer, is where cross-species models succeed or fail.**

---

## 3. What it is evaluated on

(cite index="59-1">Downstream tasks include cell type classification, disease state prediction and species transfer.</cite> (cite index="59-1">Several single-cell foundation models trained on human data, such as scMulan and scPRINT, or on multispecies datasets, such as UCE, have demonstrated transfer</cite>, so TranscriptFormer sits in an established comparison set.

⚖️ **The evaluation to demand, which is the same for every model in this class.** [The zero-shot evaluation of single-cell foundation models](papers/scfm-zeroshot.md) found frozen scGPT and Geneformer embeddings frequently beaten by selecting 2,000 highly variable genes, and that scaling the corpus did not help, with scGPT-human slightly underperforming scGPT-blood. Any new model of this family must therefore report, on identical splits: **highly variable genes with the same head**, **scVI and Harmony** for integration metrics, and **the same architecture randomly initialised** to separate pretraining from architecture. For the *cross-species* claim specifically there is one further decisive arm: **a model trained on one species only, evaluated on the same cross-species tasks**. Without it, the central claim — that evolutionary breadth produces a better representation — is untested, because more data and more species change together.

🧮 **The species-transfer task is the one that could not be faked.** Classifying cell types within a species is a task where highly variable genes do well, so a strong result there says little. Transferring a label from one species to another at this evolutionary distance cannot be done by memorising gene identity, because the gene vocabulary barely overlaps; it requires the representation to encode something about what a cell *is*. **That is where a cross-species model should be judged**, and where a human-only baseline must fail if the premise is right.

---

## 4. Limitations

- **Orthology is the weak joint** (§2), and the hard cases are duplicated families.
- **Conserved-versus-specific trade-off** (§1): a representation pushed toward conserved features may lose within-species resolution.
- **Prompted TF and interaction predictions are validated against existing knowledge**, which was also in the training annotations (§1) — circularity that only a prospective test removes.
- **The standing scFM question applies**: without HVG, scVI/Harmony and random-initialisation baselines, and without a single-species control, the value of pretraining and of evolutionary breadth is unestablished (§3).
- **Species coverage is uneven**: 12 species is broad in time but sparse in sampling, and cell atlases differ enormously in depth and annotation quality between model organisms and the rest, so "112 million cells" is dominated by a few well-studied species.
- **Annotation heterogeneity across species** — cell-type labels are defined independently in each organism's literature, so a cross-species label-transfer evaluation partly measures agreement between annotation schemes.
- **Generative quality is not evaluated as generation**: a likelihood model should be assessed with held-out likelihood and calibration, not only by downstream task accuracy.

---

## 5. Exam-style questions

**Q1.** State TranscriptFormer's input and output, and say how it differs from scGPT's.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The input is a cell's gene expression, represented as a set of genes with their expression levels, together with the species the cell comes from. The output is a probability distribution, since TranscriptFormer is a generative autoregressive model capturing the joint probability over genes and their expression levels per cell across species; from that distribution one obtains a per-cell likelihood, a cell embedding as a by-product, and the ability to generate or complete expression profiles. It was trained on up to one hundred and twelve million cells spanning one point five three billion years of evolution across twelve species. The differences from scGPT are two and they are independent. First, scGPT is trained on human data whereas TranscriptFormer spans twelve species across more than a billion years of divergence, which changes what the model is forced to represent and not merely how much data it sees. Second, and more fundamental architecturally, scGPT is used as an encoder that produces an embedding to which a task head is attached, whereas TranscriptFormer is generative, so the likelihood rather than the embedding is the primary object; the embedding is incidental. That second difference is what allows zero-shot classification by scoring a cell under class-conditioned models rather than by training a head, novelty detection by flagging cells of low likelihood, and prompting, in which part of a cell is conditioned upon and the remainder is inferred.

**Grading keywords:** input is gene–expression pairs plus species (0.5); output is a joint distribution over genes and expression, giving a likelihood, with the embedding a by-product (0.75); 112 M cells, 12 species, 1.53 billion years (0.25); two independent differences from scGPT, cross-species and generative-versus-encoder (0.5); the three consequences of a likelihood, scoring-based classification, novelty detection, prompting (0.5).

</details>

**Q2.** Why is cross-species pretraining a claim about inductive bias rather than about data volume?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because what matters is not how many cells the model sees but which explanations of those cells remain available to it. A model trained on human cells alone can satisfy its training objective using features that are specific to humans, such as particular gene identities, particular paralogue usage, or human-specific regulatory arrangements, and nothing in the objective distinguishes those from features that reflect how cells work in general; the model has no reason to prefer the general explanation because the specific one fits the data equally well. When the same objective must account for cells from species separated by more than a billion years, the only structure capable of explaining all of them simultaneously is structure that is conserved, namely the gene programmes that make a cell secretory, proliferating or stressed, which long predate any individual lineage. Cross-species pretraining therefore functions as an inductive bias delivered in the form of a dataset, which is a much stronger claim than simply having more training examples, and it predicts that a cross-species model should transfer better even at equal data volume. The same argument has been independently vindicated from the other direction in the DNA language model literature, where benchmarks found that models trained solely on human sequences exhibited limited contextual awareness and a reduced ability to differentiate variant effects, since evolutionary constraint is only visible by comparison across species. Two literatures have thus converged on the conclusion that single-species pretraining tends to learn the species rather than the biology. The corresponding cost is that conserved features are by definition the shared ones, so a representation pushed toward them may lose exactly the lineage-specific biology one often cares about, such as human immune subsets with no counterpart in a distant invertebrate.

**Grading keywords:** the issue is which explanations remain available, not data volume (0.5); a human-only model can satisfy its objective with human-specific features, indistinguishable from general ones (0.75); across a billion years only conserved programmes explain all species, so the dataset acts as an inductive bias and predicts better transfer at equal volume (0.75); the DNA language model convergence on single-species limitation (0.5); the cost, loss of within-species resolution (0.25).

</details>

**Q3.** What does a likelihood buy that an embedding does not?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Three things, each of which is unavailable in principle rather than merely inconvenient for an encoder-plus-head design. First, classification without a trained head: given class-conditioned models or an appropriate conditioning, a cell can be assigned by scoring its likelihood under each candidate class and taking the highest, so no labelled data are needed to fit a classifier and the procedure is genuinely zero-shot, whereas an embedding model must train a head on labels for every new task. Second, novelty detection: a likelihood provides a principled notion of how unlike the training distribution a cell is, so a cell of very low likelihood can be flagged as novel or as an artefact, whereas an embedding model places every input somewhere in its space with no indication that the placement is meaningless, which is the same failure mode as a deconvolution method reporting a little of every cell type everywhere. Third, generation and prompting: because the model defines a joint distribution, part of a cell can be conditioned upon and the remainder inferred, which is what the paper exploits when it is prompted to predict cell-type-specific transcription factors and gene–gene interactions, and this is in-context inference from a distribution rather than a separately trained predictor. The important caution attaches to that third use: agreement with independent experimental observations is agreement with existing knowledge, and existing knowledge is also embedded in the training corpus through its cell-type annotations, so the agreement is partly expected and partly circular, exactly as with GEARS's Gene Ontology graph. The informative test is prospective, namely a prediction absent from current annotation that is subsequently validated.

**Grading keywords:** classification by scoring without a trained head, hence genuinely zero-shot (0.75); novelty detection via low likelihood, contrasted with an embedding placing everything somewhere (0.75); generation and prompting for TFs and interactions as in-context inference (0.5); the circularity caution, validation against knowledge already in the annotations, with the GEARS parallel and the prospective remedy (0.5).

</details>

**Q4.** Why is the orthologue problem harder here than for a human–mouse model?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because over one and a half billion years gene families duplicate, diverge and are lost, so one-to-one orthology frequently does not exist at all. A human gene may correspond to five genes in one species and to none in another, and where it corresponds to several, those paralogues may have partitioned the ancestral function between them, so no single one of them is the counterpart. Any fixed common vocabulary must therefore choose between two unattractive options: collapsing a family to one token, which discards the functional division among paralogues and can merge genes with opposite roles, or keeping them separate, in which case the same biological role appears under different tokens in different species and the model must learn the correspondence that the vocabulary was supposed to supply. Human and mouse, by contrast, diverged recently enough that one-to-one orthology holds for the large majority of genes, so Nicheformer's mapping is comparatively routine and its residual difficulty concerns a minority of genes, which is why it can retain species-specific genes alongside an orthologous vocabulary without the vocabulary becoming unmanageable. The relevant warning comes from TACTiCS, which addresses cross-species cell-type matching directly and found roughly ninety-four per cent agreement with other methods on one-to-one orthologues, with its advantage concentrated in duplicated families: wherever orthology is clean the problem is easy and all methods agree, so the hard cases, and hence the cases that determine whether a cross-species model works, are precisely the duplicated families. The conclusion worth stating is that the orthologue mapping rather than the transformer is where a cross-species model succeeds or fails.

**Grading keywords:** duplication, divergence and loss mean one-to-one orthology often fails, with one-to-many and one-to-none cases and subfunctionalisation (0.75); the vocabulary dilemma, collapse and lose paralogue distinctions, or separate and lose the correspondence (0.75); human–mouse is mostly one-to-one so the problem is routine, which is why Nicheformer can retain species-specific genes (0.5); the TACTiCS evidence that gains concentrate in duplicated families, so mapping decides success (0.5).

</details>

**Q5.** Which evaluation would establish the cross-species claim, and which would not?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Cell type classification within a single species would not establish it, because highly variable gene selection performs well on that task and the zero-shot evaluation literature showed frozen foundation-model embeddings frequently being beaten by selecting two thousand highly variable genes, so a strong within-species result is compatible with the pretraining having contributed nothing. The task that cannot be faked is species transfer, meaning transferring a cell-type label from one species to another at substantial evolutionary distance: this cannot be accomplished by memorising gene identity, because the gene vocabularies barely overlap across such distances, so success requires that the representation encode something about what a cell is rather than which genes it names. That is where a cross-species model should be judged. The decisive comparison, however, is not against other foundation models but against a control that isolates the claim: the same architecture trained on a single species only, evaluated on the identical cross-species tasks, since otherwise the number of species and the quantity of data change together and the contribution of evolutionary breadth is unidentified. Alongside it I would require the baselines that this whole model class must now report, namely highly variable genes with the same head on the same splits, scVI and Harmony for any integration metrics, and the same architecture randomly initialised and fine-tuned identically to separate pretraining from architecture. For a generative model specifically there is an additional obligation that downstream accuracy does not discharge: held-out likelihood and calibration should be reported, because a model whose primary output is a distribution should be assessed as a distribution. Finally, cross-species label transfer partly measures agreement between annotation schemes defined independently in each organism's literature, so the evaluation should report how those schemes were reconciled.

**Grading keywords:** within-species classification proves little because HVG does well, per the zero-shot findings (0.75); species transfer is the task that cannot be faked since vocabularies barely overlap (0.75); the decisive control is a single-species model on the same cross-species tasks (0.75); the standard baselines, HVG, scVI/Harmony, random initialisation (0.5); held-out likelihood and calibration for a generative model; annotation-scheme reconciliation (0.5).

</details>

**Q6.** What is circular about validating prompted predictions against known biology?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The circularity is that the knowledge used to validate the predictions has already entered the model through its training data. TranscriptFormer is prompted to predict cell-type-specific transcription factors and gene–gene interactions, and these are reported to align with independent experimental observations; but the training corpus consists of annotated single-cell atlases, and those annotations encode precisely what is already known about which factors mark which cell types, since that is how the cell types were labelled in the first place. A model that has learned to associate a cell-type label with the expression pattern used to define it will necessarily reproduce the marker relationships embedded in that definition, so agreement with the literature is partly a measure of how well the model absorbed its annotations rather than of biological discovery. The same structure of problem appears elsewhere in the course: GEARS's Gene Ontology graph is curated from published experiments, so predicting known pathway relationships from it is partly tautological, and the gene-embedding hub's cross-embedding consensus validation has the blind spot that embeddings derived from the same literature agree with each other for reasons unrelated to correctness. None of this makes the predictions worthless, since reproducing known biology is a necessary condition and a model failing it would be disqualified; it means the result cannot distinguish a model that has learned regulatory logic from one that has memorised annotation. The informative test is prospective: take predictions that are absent from current annotation, ideally in cell types or species that are poorly characterised, commit to them, and validate experimentally, reporting the hit rate against a sensible control such as predictions matched for expression level.

**Grading keywords:** the validating knowledge is in the training annotations, which define the cell types by their markers (0.75); so agreement measures absorption of annotation, not discovery (0.5); the GEARS GO and gene-embedding-hub consensus parallels (0.5); reproducing known biology is necessary but not discriminating (0.25); the prospective remedy with a matched control (0.5).

</details>

**Q7.** Explain the conserved-versus-specific trade-off and how you would test whether it bit.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Training one model to account for cells from species separated by over a billion years pushes the representation toward features that are shared, because only shared structure can explain all the species at once; that is the mechanism by which cross-species pretraining acts as an inductive bias and is the source of its claimed advantage. The cost is the mirror image: features that are not shared are, by that same pressure, discouraged, and much biology of interest is lineage-specific. Human immune cell subsets are the clearest example, since their fine distinctions have no clean counterpart in a distant invertebrate, and the same applies to recently evolved regulatory arrangements and to paralogues that acquired new roles in one lineage. So there is a genuine tension between a representation that transfers across species and one that resolves fine distinctions within a species, and a cross-species model could buy the first at the price of the second without that being visible in cross-species evaluations. Testing whether it bit requires evaluating resolution within a species against a within-species control. Concretely I would take fine-grained annotation in a single well-characterised species, such as human immune subsets distinguished only by a handful of genes, and compare TranscriptFormer's representation against a model of identical architecture trained on that species alone, and against highly variable gene selection, using an identical linear probe so that the head cannot compensate; if the cross-species model is worse at fine within-species distinctions while better at species transfer, the trade-off is real and quantified rather than merely argued. I would also stratify by how conserved each cell type is, since the prediction is that the loss should be concentrated in lineage-specific types and absent in ancient ones, and that stratification makes the hypothesis falsifiable rather than a general caveat.

**Grading keywords:** only shared structure explains all species, so specific features are discouraged, with human immune subsets and lineage-specific paralogues as examples (0.75); the tension between transfer and within-species resolution, invisible in cross-species evaluation (0.5); the test, fine within-species annotation against a single-species model and HVG with an identical linear probe (0.75); stratify by cell-type conservation so the loss is predicted to concentrate in lineage-specific types, making it falsifiable (0.5).

</details>

**Q8.** "112 million cells across 12 species." What should you ask about that figure?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** How it is distributed, because an aggregate across species almost certainly is not uniform. Single-cell atlases differ by orders of magnitude in depth between human and mouse on the one hand and most other organisms on the other, so a corpus of one hundred and twelve million cells spanning twelve species is likely dominated by a small number of well-studied species, and the effective evolutionary breadth of the training signal is correspondingly smaller than the span of one point five three billion years suggests. If, say, ninety per cent of cells are human and mouse, then the model is largely a human–mouse model with a small amount of additional species data, and the inductive-bias argument for cross-species training is weakened in proportion, since the pressure toward conserved features depends on the distant species carrying enough weight in the objective to matter. The second question is annotation quality and comparability: cell types are defined independently in each organism's literature with different granularity and different conventions, so a label in a sparsely studied species may be coarse where the human label is fine, and a cross-species transfer evaluation then partly measures agreement between annotation schemes rather than representational quality. Third, whether any reweighting or balanced sampling was applied during training, because without it the loss is dominated by the abundant species regardless of how many species are nominally present. These are the same questions to ask of any aggregate training figure, and they are a specific instance of the general rule that a reported corpus size should always be disaggregated along the axis the paper's central claim depends on.

**Grading keywords:** asks for the distribution across species, since atlases differ by orders of magnitude (0.75); if dominated by human and mouse, the inductive-bias argument weakens in proportion because distant species must carry weight in the objective (0.75); annotation granularity differs by organism, so transfer partly measures scheme agreement (0.5); whether balanced sampling or reweighting was used (0.5); the general rule about disaggregating along the claim's axis (0.25).

</details>

**Q9.** Where does TranscriptFormer sit among single-cell foundation models, and what is still unresolved?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It occupies a specific corner defined by two choices. On the species axis it is multispecies, alongside models such as UCE, rather than human-only like scGPT, Geneformer, scMulan and scPRINT. On the objective axis it is generative and autoregressive over the joint distribution of genes and expression, rather than an encoder producing embeddings for a downstream head, which is the dominant design. The combination is what distinguishes it, and each choice brings a distinct claimed benefit: cross-species training acts as an inductive bias toward conserved biology, and the generative objective yields a likelihood, enabling classification by scoring, novelty detection and prompting. What remains unresolved is the question that has dogged this entire model class since the zero-shot evaluation work, namely whether the pretraining contributes anything beyond the expression data themselves, given that frozen scGPT and Geneformer embeddings were frequently beaten by selecting two thousand highly variable genes and that scaling the corpus did not reliably help. Until a model of this family reports, on identical splits, highly variable genes with the same head, scVI and Harmony for integration, and the same architecture randomly initialised, that question is open for TranscriptFormer too. Specific to its own claims, two further things are unresolved: whether evolutionary breadth rather than data volume produces the benefit, which requires a single-species control on the same cross-species tasks; and whether the prompted transcription factor and interaction predictions constitute discovery rather than recall of training annotations, which requires a prospective validation of predictions absent from current annotation. The pattern across the field is that formulations keep improving while the demonstration that large-scale pretraining helps keeps not arriving, which is the same conclusion reached independently for perturbation prediction.

**Grading keywords:** positions it on both axes, multispecies like UCE versus human-only models, and generative versus encoder (0.75); the claimed benefit of each choice (0.5); the open scFM question, HVG beating frozen embeddings and scaling not helping, with the three required baselines (0.75); two claim-specific gaps, a single-species control and prospective validation of prompted predictions (0.75); the field-level pattern, better formulations without a demonstration that pretraining helps (0.25).

</details>

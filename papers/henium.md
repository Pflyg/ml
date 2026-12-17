# H&Enium: An Aligned Latent Space for Pathology and Spatial Transcriptomics

**Paper:** "H&Enium: Applying Foundation Models to Computational Pathology and Spatial Transcriptomics to Learn an Aligned Latent Space." *bioRxiv* 2025.07.22.665986 (Boeva lab). [doi:10.1101/2025.07.22.665986](https://doi.org/10.1101/2025.07.22.665986)
**Lecture link:** Spatial omics and multimodal integration (L11-adjacent).
**Keywords:** contrastive learning, CLIP, BLEEP, soft alignment target, projection heads, frozen foundation models, UNI2, CONCH, CellPLM, scGPT, Xenium, single-cell H&E, cell type classification, PanNuke, gene expression prediction, PCC, RVD

**2026:** [PAST](papers/past.md), [DeepSpot-M](papers/deepspot-m.md), [SQUALL](papers/squall.md).


**Recent (2025–26):** [pathology foundation models](papers/pathology-foundation-models.md).


> **TL;DR.** Xenium gives gene expression **and** an H&E image for the **same segmented single cells**, but spatial transcriptomics is expensive and low-throughput. H&Enium freezes a **pathology foundation model** (UNI2) and a **transcriptomics foundation model** (CellPLM) and trains only two small **projection heads** with a **contrastive loss**, so image and expression embeddings of the same cell land close together. The aligned image embeddings then classify cell types from H&E alone better than unaligned embeddings, which would let existing large H&E archives be analysed spatially.

> **🧭 EXAM USE.** H&Enium is the **contrastive alignment** paper. Its examinable idea is the **soft alignment target computed from frozen pre-projection embeddings** (BLEEP_input), which fixes CLIP's false-negative problem without the circularity of computing the target in the space being learned. Also know the modality gap: F1 ≈ 0.64 from images versus 0.90 from expression.

## 0. The problem, in plain terms

🧮 **Start from the economics, because that is what motivates the whole area.** An H&E-stained slide is produced for essentially every tumour resection and biopsy in the world — it is the cheapest, most universally available tissue data that exists, and hospital archives hold decades of them with linked clinical outcomes. Spatial transcriptomics, by contrast, is expensive, recent, and available for a few thousand sections in total.

**So the prize is obvious:** if molecular information could be read off an H&E slide, then every archived slide becomes a molecular dataset retrospectively, and every future biopsy yields molecular information at no extra cost. That is what this entire line of work — H&Enium, BLEEP, and the 2026 successors — is chasing.

🧮 **Why it is not hopeless, and why it is not easy.** It is not hopeless because morphology is a *downstream physical consequence* of molecular state: nuclear size and shape, chromatin texture, cytoplasmic volume and tissue architecture all reflect what the cells are doing. Pathologists have relied on this correspondence for a century. It is not easy because the correspondence is **many-to-one and partial** — molecular states with no morphological consequence are invisible in principle, and visually similar cells can differ molecularly.

⚖️ **And the specific technical problem H&Enium addresses.** Suppose you have paired data: images of cells and their expression profiles. The obvious approach is **contrastive alignment** — the CLIP recipe — in which a model learns to place an image and its matching expression profile close together in a shared space, and everything else far apart. But "everything else far apart" is where this breaks: in CLIP, a photo of a dog and a caption about a cat really are unrelated, whereas **two T cells in the same tissue are genuinely similar**, and pushing them apart teaches the model something false. That is the problem the paper's **soft alignment target** exists to solve (§2).

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Inputs** | A cell's **image crop** from an H&E slide, and that cell's **expression profile** — paired, at single-cell level |
> | **Encoders** | Two **frozen** foundation models, one for the image and one for the expression; only small **projection heads** are trained |
> | **Training target** | Not one-hot identity, but a **soft** similarity target over the batch (§2) |
> | **Output** | A shared embedding space in which image and expression representations of the same cell are close |
> | **Use at inference** | Cell-type prediction from **image alone**, by projecting the image and reading off its position |
> | **Headline result** | Average F1 of **0.64 from images** versus **0.90 from expression** over four coarse classes |

## 0b. The lineage: where H&Enium sits

| | Approach | What it changed |
|---|---|---|
| **Bulk expression from WSI** (2020–) | Predict tumour-level RNA-seq from a whole slide | Established that morphology carries molecular signal at all, but at the coarsest possible granularity |
| **BLEEP** | Contrastive image–expression alignment with a **one-hot** target | Brought the CLIP recipe to this problem; the target treats every non-matching pair as equally negative, which the paper argues is **circular** when the negatives are defined using the expression data itself |
| **H&Enium** | Same contrastive frame, but a **soft alignment target** derived from expression similarity, with **frozen** encoders and trained projection heads only | Removes the false "all negatives are equal" assumption, and makes the method cheap enough to be practical |
| **[PAST](papers/past.md)** (*Cell Systems* 2026) | ~20 M paired cell image–transcriptome instances; a trained **morpho-molecular foundation model** rather than an alignment layer | Scale and molecular grounding of the encoder itself, enabling virtual IHC |
| **[DeepSpot-M](papers/deepspot-m.md)** (2026) | Tile → **any queried gene**, via gene embeddings from DNA, RNA, protein, single-cell and text models | Opens the gene vocabulary, aiming at transcriptome-wide prediction |
| **[SQUALL](papers/squall.md)** (2026) | Slide → spatial molecular **programmes**, 898 patients | Programme-level targets and patient-scale outcome evaluation |

⚖️ **How to read H&Enium's place honestly.** It is a **method paper about the alignment objective**, not a scale paper, and its contribution should be judged on that axis: it identifies a real defect in the standard contrastive target and proposes a principled fix, while deliberately freezing the encoders so the comparison isolates the objective. The 2026 successors change what is encoded and at what scale, which is a different and larger kind of contribution — but **none of them would be improvements if the alignment objective were wrong**, so the question H&Enium asks sits logically upstream of theirs. The honest limitation is the one its own numbers expose: 0.64 against 0.90 on four coarse classes means a large amount of molecular information is simply not in the image, and no objective fixes that (§3).

## 1. Inputs → outputs

| | Content |
|---|---|
| Inputs | Per cell: a 224-pixel H&E patch $I$ and its gene expression vector $G$ (Xenium) |
| Encoders | Frozen UNI2 (image; CONCH compared) and frozen CellPLM (expression; scGPT compared) |
| Trainable | Two MLP projection heads $P_I$, $P_G$ |
| Output | Aligned embeddings; downstream: cell-type classification (L2-penalised logistic regression) and prediction of the top 50 variable genes from the image (PCA + ridge) |

## 2. The loss and the "soft alignment target"

Embeddings are L2-normalised and compared by cosine similarity; a soft cross-entropy is applied in both directions (image→expression and expression→image), weighted by λ. Three targets are compared:

| Target | Definition | Problem it addresses |
|---|---|---|
| **CLIP** | One-hot diagonal: only the exact paired cell is positive | Biologically wrong: two different cells of the same type are treated as negatives |
| **BLEEP** | Soft target computed from similarities in the **aligned** space | Target depends on the space being learned (can collapse or drift) |
| **BLEEP_input** (new) | Soft target computed from the **pre-projection** (frozen) embeddings | Stable target from untouched foundation-model geometry; similar cells are partial positives |

⚖️ This is the key conceptual point: in cell-level alignment, the "negatives" include many cells that are biologically identical, so a hard one-hot contrastive target fights the biology. A soft target derived from the frozen input embeddings fixes this without a circular dependence on the learned space.

## 3. Evaluation and results

- **Data:** three public 10x Xenium tumour slides (BreastIDC, BreastILC, Pancreas), over one million cells, with four PanNuke-style classes (connective, inflammatory, neoplastic, epithelial) labelled from expression. Out-of-sample evaluation on the much smaller **PanNuke** H&E set labelled by pathologists.
- **Baselines:** majority-class classifier, morphological features from Xenium segmentation, and unaligned foundation-model embeddings.
- **Numbers:** UNI2 F1 0.52 (BreastILC) to 0.74 (BreastIDC); average pathology-embedding F1 0.6401 vs **0.9041** for gene-expression embeddings (the modality gap); alignment improved F1 by about 7% (BreastILC), 2% (Pancreas) and under 1% (BreastIDC); on PanNuke, BLEEP_input gave over **16% relative F1 gain**; gene-expression prediction PCC improved by more than 10% relative.

## 4. Limitations

BLEEP as a target did not beat the baseline; the PanNuke test set is small; Xenium labels are derived from expression rather than pathologist review, so they are not independent of one modality; only four coarse classes; patch-level comparisons and scaling across tumour types are left for future work.

## 5. Exam-style questions

**Q1 (2 pts).** Why is a standard CLIP-style one-hot contrastive target problematic for single-cell image–expression alignment, and what do the authors do instead?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** CLIP treats only the exactly paired image and expression profile as a positive and every other sample in the batch as a negative. At the level of single cells, a batch contains many other cells of the same type whose morphology and expression are genuinely similar, so the model is explicitly trained to push apart representations that should be close, which wastes capacity and can distort the latent geometry. The authors therefore use a soft alignment target in which similarity to other cells is graded rather than binary, and they compute this target from the frozen pre-projection foundation-model embeddings, so that the target is biologically meaningful and does not depend circularly on the space currently being learned.

**Grading keywords:** false negatives among same-type cells (1); soft target (0.5); computed from frozen input embeddings, avoiding circularity (0.5).

</details>

**Q2 (1.5 pts).** The average F1 is 0.64 from images and 0.90 from expression. What does this gap mean for the paper's claim?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The gap shows that gene expression carries substantially more information about cell identity than H&E morphology does, so classifying cell types from images alone remains considerably harder, and alignment narrows but does not close this gap. The paper's claim should therefore be read as showing that alignment improves what can be extracted from images, not that H&E can replace spatial transcriptomics. It also means that the practical value depends on the application: for large retrospective H&E cohorts, a moderate improvement in cell-type prediction may still be useful even though accuracy is well below the transcriptomic ceiling.

**Grading keywords:** modality gap, expression more informative (0.75); claim is improvement, not replacement (0.75).

</details>

**Q3.** Why freeze both foundation models and train only projection heads?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The dataset consists of cells from three Xenium slides, which is large in cells but very small in the number of independent samples and tumour types, so fine-tuning two large foundation models on it would risk overfitting to those slides and would discard the general representations that were learned from far larger corpora of pathology images and single-cell transcriptomes. Freezing the encoders and training only two small multilayer perceptron projection heads reduces the number of trainable parameters by orders of magnitude, which matches the amount of genuinely independent data available, makes the training cheap enough to compare several alignment targets, and keeps the frozen embedding geometry intact, which matters here for a second reason: the soft alignment target is computed from the pre-projection embeddings, so those must remain fixed or the target would drift as training proceeded. The limitation is that the achievable alignment is bounded by what the frozen encoders already represent, so if the pathology model simply does not encode a feature that distinguishes two cell types, no projection can recover it, which is one plausible contributor to the persistent gap between image-derived and expression-derived performance.

**Grading keywords:** few independent slides despite many cells, so fine-tuning would overfit and discard generally learned representations (0.75); small heads match the available independent data and make the training cheap (0.5); frozen geometry is required because the soft target is computed pre-projection and would otherwise drift (0.75); the ceiling is what the frozen encoders encode, contributing to the modality gap (0.25).

</details>

**Q4.** Why is BLEEP's target circular and BLEEP_input's not?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A soft contrastive target specifies, for each cell, how much each other cell in the batch should count as a positive, and that has to be computed from some notion of similarity. BLEEP computes it from similarities in the aligned space, which is the space currently being learned, so the target is a function of the model's own current state: if the model begins to collapse the embeddings, everything looks similar, the target becomes uniform, and the collapse is reinforced rather than penalised, and more generally the objective can drift because the criterion it is being judged against moves with it. BLEEP_input instead computes the target from the pre-projection embeddings produced by the frozen foundation models, which never change during training, so the target is a fixed external criterion derived from representations learned on far larger corpora, and it encodes the biologically meaningful fact that cells of the same type are partially positive without any dependence on the space being optimised. This is why the authors report that BLEEP as a target did not beat the baseline while BLEEP_input gave the largest gains, including over sixteen per cent relative F1 on the out-of-sample PanNuke set, and it is a general lesson about self-referential objectives.

**Grading keywords:** a soft target needs a similarity notion, and BLEEP takes it from the space being learned (0.75); so the target moves with the model, and collapse is reinforced rather than penalised (0.75); BLEEP_input uses frozen pre-projection embeddings, a fixed external criterion from larger corpora, encoding partial positives (0.75); matches the empirical result, BLEEP failing and BLEEP_input gaining over 16 per cent relative F1 on PanNuke (0.25).

</details>

**Q5.** Why does the PanNuke evaluation matter more than the Xenium one?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The Xenium cell-type labels were derived from the gene expression of the same cells, so they are a function of one of the two modalities being aligned; evaluating expression-derived predictions against expression-derived labels is partly circular, and even the image-side evaluation is being scored against a label that the paired expression, which the alignment used, determines. PanNuke is an independent hematoxylin and eosin dataset whose labels were assigned by pathologists from morphology, so neither the labels nor the images have any dependence on the transcriptomic modality or on the Xenium slides, which makes it a genuine out-of-sample test both of the representation and of the labelling. It is also the setting the method is ultimately for, namely applying the aligned image encoder to large existing H and E archives where no transcriptomics exists, so performance there is the quantity of practical interest. The countervailing consideration, which the authors acknowledge, is that PanNuke is small, so the over sixteen per cent relative gain reported there needs confidence intervals and ideally a second external cohort before it is relied upon; small test sets produce large relative differences in both directions.

**Grading keywords:** Xenium labels derive from expression, so the evaluation is partly circular (0.75); PanNuke labels come from pathologist morphology, independent of the transcriptomic modality and the training slides (0.75); it is also the intended application, H and E archives without transcriptomics (0.5); but it is small, so the gain needs intervals and a second cohort (0.5).

</details>

**Q6.** What is the modality gap and what does alignment actually achieve?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The modality gap here is the difference in how much the two measurements reveal about cell identity: classifying the four coarse classes from gene-expression embeddings reaches an average F1 of about zero point nine, whereas classifying them from pathology embeddings reaches about zero point six four, so morphology is substantially less informative than transcription about what a cell is, which is unsurprising since many cell types are not morphologically distinctive at this resolution. Alignment does not close that gap and cannot, because it adds no information to the image; what it does is reorganise the image embedding so that the directions correlated with transcriptional identity are more accessible to a simple downstream classifier, which the paper quantifies as gains of roughly seven per cent on one slide, two per cent on another, under one per cent on a third, and over sixteen per cent relative on the external set. The claim must therefore be read as improving what can be extracted from images rather than as showing that H and E can substitute for spatial transcriptomics, and whether that improvement is useful depends on the application: for large retrospective archives where no transcriptomics will ever exist, a moderate gain over unaligned embeddings may be worth having even though accuracy remains well below the transcriptomic ceiling.

**Grading keywords:** quantifies the gap, ~0.64 from images versus ~0.90 from expression, with the reason that morphology is less distinctive (0.75); alignment adds no information and cannot close the gap, it reorganises the image embedding for downstream accessibility (0.75); cites the per-slide and external gains (0.5); the claim is improvement not replacement, with application-dependent value (0.5).

</details>

**Q7.** Why are four coarse classes a limitation?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Connective, inflammatory, neoplastic and epithelial are broad categories that are to a considerable extent distinguishable by morphology alone, since nuclear size, shape and chromatin texture already separate a lymphocyte from a fibroblast from a tumour cell, so the task understates the difficulty of the thing the method is proposed for, which is reading transcriptional identity from morphology. The clinically interesting distinctions are finer, for instance between a cytotoxic and a regulatory T cell, between macrophage polarisation states, or between malignant cells in different transcriptional programmes, and these are precisely the cases where morphology is expected to be least informative and where alignment with expression would be most valuable if it worked; nothing in the paper establishes that it does. The coarse labelling also makes the headline numbers easier than they appear, since a four-class problem with an unbalanced prior is partly solved by the majority baseline the authors include, and it makes the modality gap look smaller than it would be at finer resolution. Demonstrating the method's premise therefore requires repeating the analysis with finer annotations, reporting per-class rather than averaged F1 so that failure on rare and subtle classes is visible, and showing that alignment helps most where morphology alone is weakest.

**Grading keywords:** the four classes are substantially separable by morphology alone, so the task understates the difficulty (0.75); the interesting distinctions are finer, naming examples, and are where morphology is weakest and alignment most needed (0.75); coarse labels and class imbalance make the numbers easier and the gap look smaller (0.5); repeat with finer annotations, per-class F1, and show gains where morphology is weakest (0.5).

</details>

**Q8.** How does this relate to GLUE's and OmicsTweezer's alignment problems?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** All three align representations across modalities or domains, but they differ in what correspondence they have. H&Enium has the easiest version of the problem because Xenium provides the image and the expression of the very same segmented cell, so the pairing is known exactly and the task reduces to learning projections under a contrastive objective; its difficulty lies not in finding the correspondence but in handling the fact that many unpaired cells are nevertheless biologically identical, which is the false-negative problem the soft target addresses. GLUE faces the hardest version, diagonal integration, in which neither cells nor features are shared, so the correspondence does not exist in the data at all and must be supplied as prior knowledge through the guidance graph, with an adversarial term forcing the modalities to overlap. OmicsTweezer sits between them, aligning the latent distributions of simulated and real bulk data where the correspondence is distributional rather than per-sample, using an entropic Wasserstein penalty as a regulariser. The shared hazard, which appears in all three, is that forcing distributions together can erase genuine differences: GLUE's adversary can absorb a population present in only one modality, OmicsTweezer's penalty can remove real compositional differences, and a contrastive objective with hard negatives can push apart cells that belong together, which is exactly what the soft target is there to prevent.

**Grading keywords:** H&Enium has exact per-cell pairing, so the difficulty is false negatives among identical cells rather than finding the correspondence (0.75); GLUE has no shared cells or features, requiring the guidance graph plus an adversary (0.75); OmicsTweezer aligns distributions with an entropic Wasserstein regulariser (0.5); the shared hazard of erasing genuine differences, instanced in each (0.5).

</details>

**Q9.** Design the study that would establish this approach is ready for H&E archives.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The intended use is to apply the aligned image encoder to archives for which no transcriptomics will ever exist, so the study must demonstrate transfer to that setting rather than performance on the training slides. I would train on a substantially broader set of paired slides spanning several tumour types, tissues and staining protocols, since three slides from two tumour types cannot support a claim about archives, and I would hold out whole slides, whole tumour types and whole centres rather than cells, reporting performance as a function of similarity to the training set so that the degradation on genuinely new material is quantified. Labels for evaluation must be independent of the transcriptomic modality, so I would use pathologist annotations on external cohorts, with several annotators and an inter-annotator agreement estimate to establish the ceiling, and I would use a finer label set than four classes, reporting per-class F1 so that failure on rare and morphologically subtle classes is visible. Baselines must include the majority class, morphological features, unaligned foundation-model embeddings and a model fine-tuned directly on the pathologist labels where any exist, since the question is whether alignment adds anything to what supervised pathology already provides. I would quantify robustness to the staining and scanner variation that real archives contain, by evaluating across sites and by stain-augmentation experiments, and I would report confidence intervals throughout given the small external sets. Finally I would validate downstream rather than only at cell level, by asking whether niche or composition estimates derived from aligned H and E reproduce those derived from spatial transcriptomics on matched sections, and by testing whether a clinical association found in a transcriptomic cohort is recovered in an H and E cohort.

**Grading keywords:** broader paired training across tumour types, tissues and protocols, with slide, tumour-type and centre held out and degradation versus similarity reported (0.75); evaluation labels independent of transcriptomics, multiple annotators with an agreement ceiling, finer classes with per-class F1 (0.75); baselines including majority, morphology, unaligned embeddings and direct supervision on pathologist labels (0.5); robustness to staining and scanner variation across sites, with confidence intervals (0.5); downstream validation, niche and composition agreement on matched sections and recovery of a clinical association (0.5).

</details>

**Q10.** Why would anyone want to read molecular information off an H&E slide?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because of an extreme asymmetry in data availability. A haematoxylin and eosin stained slide is produced for essentially every tumour resection and biopsy performed anywhere, making it the cheapest and most universally available tissue data that exists, and hospital archives hold decades of such slides with linked clinical outcomes already recorded. Spatial transcriptomics by contrast is expensive, recent, and available for only a few thousand sections in total. If molecular information could be read from morphology, then every archived slide becomes a molecular dataset retrospectively, with outcome data attached, and every future biopsy yields molecular information at no marginal cost; that is the prize this whole line of work pursues. The enterprise is not hopeless because morphology is a downstream physical consequence of molecular state, since nuclear size and shape, chromatin texture, cytoplasmic volume and tissue architecture all reflect what cells are doing, which is why pathologists have relied on the correspondence for a century. It is not easy because the correspondence is many-to-one and partial: molecular states that leave no morphological trace are invisible in principle, so no model however large can recover them, and visually similar cells can differ molecularly. The clinically legible version of the payoff is virtual immunohistochemistry, since each real stain costs tissue, time and money and a small biopsy may not support every stain a clinician would want; predicting a stain from an image taken anyway therefore conserves tissue, though the defensible use is deciding which stains to order rather than replacing them.

**Grading keywords:** the availability asymmetry, H&E universal with archives and linked outcomes versus a few thousand spatial sections (0.75); retrospective molecular datasets and zero marginal cost prospectively (0.5); not hopeless because morphology is a physical consequence of molecular state, with named features and the century of pathology (0.75); not easy because the mapping is many-to-one and partial, so states without morphological trace are unrecoverable (0.5); virtual IHC as the legible payoff, with tissue conservation and the triage-not-replacement framing (0.25).

</details>

**Q11.** Explain the CLIP recipe and why its negatives are wrong here.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The contrastive recipe trains two encoders, one per modality, so that a matched pair is placed close together in a shared embedding space while every unmatched pair in the batch is pushed apart, typically using a softmax over similarities within the batch with the diagonal treated as the positive and all off-diagonal entries as negatives, scaled by a temperature. The implicit assumption is that the off-diagonal pairs are genuinely unrelated, which holds reasonably in the original image–text setting because a photograph of a dog and a caption about a cat really are unrelated. It fails badly for single cells. Two T cells sampled from the same tissue section are genuinely similar both morphologically and transcriptionally, so treating the image of one and the expression of the other as a negative asks the model to separate representations that ought to be close, which teaches it something false and actively degrades the structure of the space. The problem is worse than ordinary label noise because it is systematic: the most abundant cell types will co-occur in batches most often, so the most common biology is precisely what gets pushed apart hardest. H&Enium's response is to replace the one-hot target with a soft alignment target derived from expression similarity, so a pair of cells with similar profiles receives a correspondingly high target similarity rather than zero, and the objective no longer asserts that all non-matching pairs are equally unrelated. The design decision interacts with batch size, since the negatives available are exactly the other cells in the batch, meaning the severity of the false-negative problem scales with how many similar cells a batch is likely to contain.

**Grading keywords:** describes the contrastive objective, matched pairs together and batch off-diagonals apart, with softmax and temperature (0.75); the implicit assumption that negatives are unrelated, valid for image–text (0.5); it fails because two T cells are genuinely similar, so the objective teaches something false (0.75); the error is systematic rather than random, hitting abundant cell types hardest (0.5); the soft target derived from expression similarity as the fix, with the batch-composition interaction (0.5).

</details>

**Q12.** Compare H&Enium with the three 2026 histology–molecular models.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** H&Enium is a method paper about the alignment objective, whereas the 2026 models change what is encoded and at what scale. H&Enium keeps both foundation-model encoders frozen and trains only small projection heads, deliberately isolating the contribution of the objective, and its contribution is identifying that the standard one-hot contrastive target is wrong for this problem and replacing it with a soft target derived from expression similarity. PAST instead trains a morpho-molecular foundation model from scratch on about twenty million exactly paired cell image and transcriptome instances from forty-nine sections, so the encoder itself acquires molecular grounding rather than being frozen, which enables per-cell expression prediction and virtual immunohistochemistry; its costs are dependence on segmentation quality and a patient-level sample size of only forty. DeepSpot-M changes the molecular side, representing genes through embeddings drawn from DNA, RNA, protein, single-cell and biomedical-text foundation models so that a gene is a query rather than an output index, which opens the gene vocabulary toward transcriptome-wide prediction at the cost of extrapolating in gene space and of a circularity introduced by text embeddings that already encode where genes are expressed. SQUALL aligns whole slides to spatial molecular programmes rather than to individual genes, on the reasoning that programmes are denoised and are what actually changes tissue appearance, and evaluates on eight hundred and ninety-eight patients, which makes its prognostic claim far better powered. The logical relation worth stating is that H&Enium's question sits upstream of theirs: none of the later models would be improvements if the alignment objective were mis-specified, so the objective question is prior, even though the later contributions are larger in scale.

**Grading keywords:** H&Enium freezes encoders to isolate the objective, its contribution being the soft target (0.75); PAST trains the encoder on ~20 M exact pairs for molecular grounding, enabling virtual IHC, limited by segmentation and n = 40 (0.75); DeepSpot-M makes the gene a query via multi-modal embeddings, with extrapolation and text circularity costs (0.75); SQUALL aligns to programmes at 898 patients, better powered for prognosis (0.5); H&Enium's question is logically upstream (0.25).

</details>

**Q13.** The gap is 0.64 from images against 0.90 from expression. What is the ceiling, and can any method close it?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The expression figure of zero point nine is the ceiling for this task as posed, because it measures how well the classes can be predicted from the modality that defines them, so it bounds what any image-based method could achieve; an image can at best recover what the expression profile would have told you, and the expression profile itself only reaches zero point nine on these four coarse classes. The remaining gap between zero point six four and zero point nine therefore has two components that must be distinguished. Part of it is a modelling gap, meaning information present in the image that the current method fails to extract, and that part is addressable, which is what the 2026 successors attack by training the encoder on paired data rather than freezing it, as PAST does with roughly twenty million paired instances, or by changing the target, as SQUALL does by aligning to programmes rather than to classes. Part of it is irreducible, consisting of molecular distinctions that leave no morphological trace whatever, and no objective, architecture or quantity of data can recover those, since the information is simply absent from the input. The two cannot be separated by the numbers reported here, and separating them is the scientifically interesting question: the way to do it is to measure, systematically, which cell types and which molecular programmes are predictable from morphology and which are not, since the unpredictable set is the informative result and would quantify the true ceiling. A practical consequence for anyone reading such a result is that a reported image-based figure should always be accompanied by the same-task figure from the defining modality, because without it the reader cannot tell whether zero point six four is close to the achievable limit or far from it, which is the same fraction-of-achievable argument that split-half reproducibility supplies in perturbation prediction.

**Grading keywords:** 0.90 is the ceiling since it predicts the classes from the modality defining them (0.75); the gap splits into an addressable modelling component and an irreducible one (0.75); the addressable part is what PAST and SQUALL attack, by training the encoder or changing the target (0.5); the irreducible part cannot be recovered since the information is absent (0.5); separating them requires mapping which programmes are predictable, and results need the defining-modality figure, as with split-half reproducibility (0.5).

</details>

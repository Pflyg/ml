# SPInfer: Fixing the Segmentation Bottleneck in Brain Tissue

**Paper:** "Overcoming segmentation bottlenecks in brain tissue for spatial proteomic inference at population scale" (SPInfer), bioRxiv 2026.10.22.761199. Not yet peer reviewed.
**Lecture link:** Segmentation, spatial proteomics. Compare [the segmentation challenge](papers/cell-segmentation.md), [VirTues](papers/virtues.md), [spora](papers/spora.md), [Laminar](papers/laminar.md) (which avoids segmentation entirely), [cell2location](papers/cell2location.md) and [BayesPrism](papers/bayesprism.md) (composition without segmentation).
**Keywords:** cell segmentation, Cellpose-SAM, Segment Anything, foundation model fine-tuning, domain adaptation, human prefrontal cortex, immunofluorescence, expert annotation, F1 score, cell composition, snRNA-seq concordance, nuclear stain, population-scale inference, brain morphology

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Problem** | Tissue imaging depends on **cell segmentation**, whose errors propagate into every downstream analysis. In human brain, pretrained models struggle with complex cell bodies, and **segmentation accuracy has rarely been evaluated** |
> | **Ground truth built** | **Thousands of expert-annotated cell bodies** from **120 immunofluorescence images** of **human prefrontal cortex** |
> | **Benchmark** | **Eight** methods spanning classical image processing, convolutional and foundation models |
> | **Intervention** | **Fine-tuned the best-performing foundation model** — **Cellpose-SAM** — on the annotated data |
> | **Result** | Cell segmentation **F1 from 0.37 to 0.84**, more than doubling accuracy |
> | **Validation** | Resulting **cell compositions agreed with matched snRNA-seq and spatial transcriptomics** |
> | **Bonus finding** | Fine-tuned masks enabled **cell typing from the nuclear stain alone**, and detected **genes associated with cell morphology** |

> **TL;DR.** Everyone downstream of an image assumes segmentation worked. In human brain it does not: off-the-shelf models reach **F1 0.37**, which means most cells are wrong, and almost nobody had measured this because building ground truth is laborious and unglamorous. SPInfer does the unglamorous thing — thousands of expert annotations — benchmarks eight methods, fine-tunes the best, and **more than doubles accuracy to 0.84**. The validation is the part worth imitating: the corrected compositions **agree with an independent modality**, which is how you show a segmentation improvement is biological rather than cosmetic.

> **🧭 HOW TO USE THIS.** The page for **error propagation through a pipeline** and for **domain adaptation of foundation models**. Be ready to (i) say why brain is the hard case and what F1 0.37 means downstream, (ii) explain why orthogonal validation is the right proof, (iii) explain why fine-tuning beats both zero-shot and from-scratch, and (iv) relate it to segmentation-free approaches.

---

## 0. Why segmentation is the bottleneck

🧮 **The structure of the problem.** Every tissue-imaging pipeline has the same shape:

$$\text{image} \;\to\; \textbf{segmentation} \;\to\; \text{per-cell measurements} \;\to\; \text{cell types} \;\to\; \text{composition / niches} \;\to\; \text{biological claim}$$

**Segmentation is the first step, so its errors are in everything after it**, and nothing downstream can detect them because the downstream stages receive only the segmented output, never the pixels.

🧮 **What F1 0.37 actually means, because the number deserves unpacking.** F1 combines precision and recall over matched cell instances. At 0.37 the great majority of detected cells are either spurious, missed, or so badly bounded that they do not match a true cell. The downstream consequences are not graceful degradation:

| Error | Downstream consequence |
|---|---|
| **Merged cells** (two cells in one mask) | A chimeric expression profile that may be annotated as a **novel cell type** that does not exist |
| **Split cells** (one cell in two masks) | Inflated cell counts and two partial profiles, each looking like a low-expressing cell |
| **Missed cells** | **Composition bias**: if misses are not uniform across types — and they are not, since morphologically complex types are missed most — then estimated composition is systematically wrong |
| **Boundary error** | Signal spillover between neighbours, which makes adjacent cell types look more similar and **manufactures apparent interaction** |

⚖️ **The composition bias is the one that matters most for the stated application**, population-scale spatial proteomic inference, because that application is precisely about comparing cell-type proportions across many individuals. **A segmentation that misses neurons more often than glia produces a systematic, reproducible, entirely artefactual difference in composition** — and because it is reproducible, it will survive replication and look like biology.

🧮 **Why brain is the hard case specifically.** Segmentation models are typically trained on cultured cells and on tissue with compact, roughly convex cells. Neurons have **large, irregular cell bodies with processes extending far from the soma**, glia are morphologically diverse, cells are densely packed, and the neuropil between them is full of membrane that belongs to cells whose somata are elsewhere. **A model that assumes a cell is a blob around a nucleus is wrong in brain in a way it is not in epithelium**, which is why the zero-shot number is so poor.

---

## 1. The method, and why each step was necessary

🧮 **Step 1 — build ground truth.** Thousands of expert-annotated cell bodies across 120 immunofluorescence images of prefrontal cortex. **This is the step that makes the rest possible and is the actual contribution**, because without annotations you can neither measure the problem nor fix it.

🧮 **Step 2 — benchmark eight methods**, spanning classical image processing, convolutional approaches and foundation models including **SAM**-derived ones. **The benchmark is what justifies the choice of what to fine-tune**: picking a model to adapt without first measuring which is best is how fine-tuning efforts waste months.

🧮 **Step 3 — fine-tune the best.** **Cellpose-SAM** was adapted on the annotated data, raising F1 from **0.37 to 0.84**.

⚖️ **Why fine-tuning is the right intervention here**, as opposed to the two alternatives:

| Approach | Why not |
|---|---|
| **Zero-shot foundation model** | Measured at 0.37 — the domain is too far from pretraining |
| **Train from scratch** | Thousands of annotated cells is a lot by annotation standards and very little by training standards; a from-scratch model would overfit |
| **Fine-tune a foundation model** ✅ | Inherits general notions of object boundary and instance separation from large-scale pretraining, and needs only enough domain data to **re-specify what counts as a cell here** |

**This is the clearest illustration on the site of what foundation models are actually good for**: not zero-shot performance in a specialised domain, but as a starting point that makes a small annotated dataset sufficient.

---

## 2. The validation, which is the exemplary part

🧮 **The problem with validating a segmentation improvement.** F1 against your own annotations shows you match your annotators — but the annotations might themselves be systematically wrong, and in any case matching them is the training objective, so a high held-out F1 is necessary and not sufficient.

🧮 **The right answer: check against an orthogonal modality.** The corrected cell compositions **agree with matched single-nucleus RNA-seq and spatial transcriptomics** from the same tissue. **That is a genuinely independent check**, because snRNA-seq composition is derived from dissociated nuclei and sequencing, sharing no failure mode with image segmentation. If the segmentation were producing artefactual compositions, there is no reason the artefact would match an independent measurement.

⚖️ **The caveat that keeps this honest.** snRNA-seq composition has its own biases — nuclei from different cell types survive dissociation at different rates, which is a well-known distortion, so agreement between the two is agreement between two biased estimates. **It is nonetheless strong evidence, because the two biases are unrelated**: there is no mechanism by which an image-segmentation error would mimic a dissociation bias. **Concordance between methods with independent failure modes is the strongest validation available short of ground truth**, and is the pattern to look for generally.

🧮 **The two further findings are consequences worth noting.** Cell typing **from the nuclear stain alone** becomes possible once masks are accurate — which is practically valuable because a nuclear stain is always acquired. And **genes associated with cell morphology** were detected, which is only possible when morphology is measured accurately; with F1 0.37 the morphological measurements would be noise and no such association could be found. **Both are evidence that the improvement is real**, since they are capabilities that simply do not exist at the lower accuracy.

---

## 3. Limitations

- **One tissue, one region**: human prefrontal cortex. Transfer to other brain regions, species or stains is untested, and the whole point of the paper is that transfer is where off-the-shelf models failed.
- **Annotation is the ceiling.** The model is fine-tuned to match expert annotations, so systematic annotator conventions — where a cell body ends — become the model's definition of a cell.
- **Immunofluorescence specifically**, not multiplexed panels with their own characteristics.
- **The composition validation is against biased references**, though with unrelated biases.
- **F1 0.84 is much better, not solved**: roughly a sixth of cells are still wrong, so downstream composition estimates retain some bias.
- **Not peer reviewed** at the time of writing.

---

## Understanding questions

**Q1.** Why does segmentation error propagate, and what does F1 0.37 mean downstream?

<details>
<summary>Show answer & key points</summary>

**Answer.** It propagates because segmentation is the first step of a pipeline in which every later stage consumes only the previous stage's output, never the original pixels: the image produces masks, masks produce per-cell measurements, measurements produce cell types, types produce compositions and niches, and those produce the biological claim. No downstream stage can detect a segmentation error because the information needed to detect it has already been discarded. At an F1 of zero point three seven the majority of detected cells are spurious, missed, or so badly bounded that they fail to match a true cell, and the failures are not graceful. Merged cells, where two cells share one mask, produce chimeric expression profiles that may be annotated as novel cell types that do not exist. Split cells inflate counts and yield two partial profiles, each resembling a low-expressing cell. Missed cells bias composition, and crucially the misses are not uniform across cell types, since morphologically complex types are missed most, so estimated proportions are systematically wrong rather than noisily wrong. Boundary errors cause signal spillover between neighbours, making adjacent cell types look more similar and manufacturing apparent interaction between them. The composition bias matters most for the stated application of population-scale inference, because that application compares cell-type proportions across individuals: a segmentation that misses neurons more often than glia produces a systematic, reproducible and entirely artefactual compositional difference, and because it is reproducible it will survive replication and be mistaken for biology.

**Key points:** each stage consumes only the previous stage's output, so errors are undetectable downstream once pixels are discarded; names the four failure modes, merges producing chimeric profiles mistaken for novel types, splits inflating counts, non-uniform misses biasing composition, and boundary spillover manufacturing apparent interaction; misses are type-dependent since complex morphologies fail most; the reproducibility of the bias means it survives replication and looks like biology.

</details>

**Q2.** Why is brain the hard case?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because the implicit model of a cell that segmentation methods carry does not hold there. Most segmentation models are trained on cultured cells and on tissues whose cells are compact and roughly convex, so they effectively assume a cell is a blob surrounding a nucleus, with a boundary at a fairly predictable distance. Brain violates this in several ways at once. Neurons have large, irregular cell bodies with processes extending far from the soma, so there is no characteristic radius and the cell's extent is genuinely ambiguous even to an expert. Glia are morphologically diverse, so a single shape prior cannot cover them. Cells are densely packed, which makes boundaries between neighbours hard to place and spillover likely. And the neuropil between cell bodies is full of membrane and processes belonging to cells whose somata lie elsewhere, so a region of signal may not belong to any nearby nucleus, which breaks the assumption that signal near a nucleus belongs to that nucleus. A model assuming a blob around a nucleus is therefore wrong in brain in a way it is not in epithelium, which explains why the zero-shot foundation-model performance is so poor at zero point three seven rather than merely imperfect. The broader point is that segmentation accuracy is domain-specific and had rarely been evaluated in this tissue, so pipelines were running on the assumption that a step was working when nobody had measured whether it was, which is the gap the paper fills by building ground truth.

**Key points:** methods implicitly assume a cell is a compact blob around a nucleus with a predictable boundary, from training on cultured and epithelial-like cells; neurons have large irregular somata with distant processes so no characteristic radius exists and extent is ambiguous even to experts; glial diversity defeats a single shape prior; dense packing makes boundaries and spillover hard; neuropil contains membrane from cells whose somata are elsewhere, breaking the proximity assumption; hence 0.37 rather than mild imperfection, and the gap that accuracy had rarely been measured.

</details>

**Q3.** Why fine-tune rather than use zero-shot or train from scratch?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because each alternative fails for a different and measurable reason, and fine-tuning sits between them. Zero-shot use of a pretrained foundation model was measured directly and reached an F1 of zero point three seven, which establishes empirically that the domain is too far from the pretraining distribution for the model's general notion of a cell to apply; this is not an assumption but a benchmarked result, which is why benchmarking eight methods first was necessary rather than optional, since choosing what to adapt without measuring which is best is how adaptation efforts are wasted. Training from scratch fails from the other direction: thousands of expert-annotated cell bodies is a great deal by annotation standards, representing substantial expert time across a hundred and twenty images, but very little by the standards of training a segmentation network, so a from-scratch model would overfit and would have to learn basic notions of object boundary and instance separation from a dataset far too small to support them. Fine-tuning inherits those general notions from large-scale pretraining and uses the domain data only to re-specify what counts as a cell in this tissue, which is a much smaller thing to learn and therefore learnable from the data available; the result is more than a doubling of accuracy, from zero point three seven to zero point eight four. This is the clearest demonstration of what foundation models are actually useful for in specialised scientific domains, which is not zero-shot performance but serving as a starting point that makes a small annotated dataset sufficient, and it argues that annotation effort remains necessary rather than being obviated by pretraining.

**Key points:** zero-shot measured at 0.37, establishing empirically that the domain is too far from pretraining, which is why benchmarking first was necessary; from-scratch overfits because thousands of annotations is large for annotation and tiny for training, and basic boundary notions cannot be learned from it; fine-tuning inherits general object and instance notions and re-specifies only what a cell is here, a smaller learnable thing; the 0.37 to 0.84 result; the general lesson that FMs serve as starting points making small annotated sets sufficient, so annotation remains necessary.

</details>

**Q4.** Why is agreement with snRNA-seq the right validation?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because it is an orthogonal check with unrelated failure modes, which is the strongest validation available short of true ground truth. Validating a segmentation improvement by F1 against one's own annotations is necessary but insufficient, since matching the annotations is the training objective, so a high held-out score shows the model reproduces the annotators and leaves open whether the annotators were systematically wrong. Checking that the resulting cell compositions agree with matched single-nucleus RNA sequencing and spatial transcriptomics from the same tissue is different in kind, because those compositions are derived from dissociated nuclei and sequencing and share no failure mode with image segmentation: there is no mechanism by which a segmentation error of the kind described, merging, splitting, missing or mis-bounding cells in an image, would produce a matching distortion in a sequencing-based composition estimate. The honest caveat is that the reference is itself biased, since nuclei from different cell types survive dissociation at different rates, which is a well-documented distortion, so what is demonstrated is agreement between two biased estimates rather than agreement with truth. That is nonetheless strong evidence precisely because the biases are unrelated, and concordance between methods whose errors are independent is the general pattern to look for when ground truth is unavailable. The two additional findings support the same conclusion from a different direction: cell typing from the nuclear stain alone and detection of genes associated with cell morphology are both capabilities that simply do not exist at the lower accuracy, since morphological measurements would be noise.

**Key points:** F1 against own annotations is the training objective, so it shows annotator agreement, not correctness; snRNA-seq composition comes from dissociation and sequencing, sharing no failure mode with image segmentation; no mechanism makes segmentation errors mimic sequencing distortions; the caveat that dissociation survival biases the reference, so it is agreement between two biased estimates; strong because the biases are independent, the general concordance pattern; the two emergent capabilities as further evidence since they do not exist at low accuracy.

</details>

**Q5.** Why is annotation the ceiling?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because the model is trained to reproduce expert annotations, so whatever convention those experts applied becomes the model's operational definition of a cell, including its systematic components. In brain this is not a pedantic concern, since where a neuronal cell body ends is genuinely ambiguous: processes extend from the soma continuously, and any boundary drawn is a convention rather than an observation. If annotators consistently drew boundaries tightly around the soma, the model learns tight boundaries and will systematically under-measure signal for cells whose relevant protein is distributed into proximal processes; if they drew generously, it will over-include neighbouring signal. Either convention produces internally consistent and reproducible results that will validate well against the same annotators, so the error is invisible to the evaluation. The consequences are measurable rather than merely philosophical: a tight convention biases per-cell intensity downward for large cells specifically, which is cell-type dependent and therefore biases comparisons between types, and it biases composition if small cells are more completely captured than large ones. Three mitigations are worth naming. Reporting inter-annotator agreement establishes how much of the convention is shared versus idiosyncratic and sets a realistic ceiling for F1, since a model cannot exceed the consistency of its training signal. Reporting results under at least two deliberately different conventions shows which conclusions are convention-dependent. And validating against an orthogonal modality, as done here, partially escapes the problem because the independent measurement does not share the convention, which is an additional reason that check matters.

**Key points:** training to reproduce annotations makes annotator convention the operational definition of a cell, including systematic components; in brain the boundary is genuinely conventional since processes extend continuously; tight versus generous conventions bias intensity and composition in cell-type-dependent ways; the error is invisible because it validates against the same annotators; mitigations of reporting inter-annotator agreement as a realistic ceiling, testing two conventions, and orthogonal validation which does not share the convention.

</details>

**Q6.** How does this relate to segmentation-free approaches?

<details>
<summary>Show answer & key points</summary>

**Answer.** They are two responses to the same problem and they are complementary rather than competing. The segmentation-free response, exemplified by representations that embed individual transcripts and let any region be formed by pooling, removes the error at source by never assigning signal to cells at all, which eliminates merging, splitting and spillover by construction, and additionally frees the unit of analysis so that scale becomes a query rather than a training commitment. Its limitation is that questions genuinely about cells, including counting cells of a type and producing per-cell annotations that a biologist can act on, still require boundaries, so the requirement is relocated to the query rather than removed, and most biological discourse is phrased in cells. The fix-the-segmentation response, taken here, accepts cells as the unit and improves the step, which keeps the entire downstream ecosystem of cell-based tools and references usable and directly serves applications that are inherently cellular, such as comparing cell-type proportions across a population. Its limitation is that it cannot eliminate the error, only reduce it, and an F1 of zero point eight four still leaves roughly a sixth of cells wrong, so compositional bias persists at a smaller scale. The practical synthesis is to choose by question: region, niche and architecture questions are better served by segmentation-free representations, especially in dense tissue where segmentation is least reliable, while cell-level questions need accurate segmentation and therefore need work of this kind. It is also worth noting that segmentation-free methods still need validation against accurate cell-level ground truth to be trusted, so annotation effort benefits both approaches.

**Key points:** segmentation-free removes the error at source by never assigning signal to cells, eliminating merges, splits and spillover and freeing the unit of analysis; its limit is that cell-level questions still need boundaries, relocating rather than removing the need, and biology is phrased in cells; fixing segmentation keeps the cell-based ecosystem and serves inherently cellular applications like population composition; its limit is reduction not elimination, with a sixth still wrong at 0.84; choose by question, with dense tissue favouring segmentation-free; annotation benefits both since segmentation-free also needs cell-level validation.

</details>

**Q7.** One tissue, one region. How much does that limit the result?

<details>
<summary>Show answer & key points</summary>

**Answer.** It limits the trained model considerably and the methodology very little, and separating those is the right reading. The fine-tuned model is specific to human prefrontal cortex imaged by immunofluorescence, and since the paper's own central finding is that pretrained models transfer poorly to this domain, there is no basis for assuming this fine-tuned model transfers to another brain region with different cytoarchitecture, to another species, to a different stain, or to a multiplexed panel with different channel characteristics. Indeed the result argues the opposite: if a foundation model trained on vast and varied data fell to zero point three seven here, a model fine-tuned on one cortical region should be expected to degrade elsewhere, and anyone applying it should measure rather than assume. The methodology, by contrast, generalises directly and is the transferable contribution: build expert ground truth in your domain, benchmark the available methods rather than assuming which is best, fine-tune the winner, and validate against an orthogonal modality. That recipe applies to any tissue where segmentation accuracy is unmeasured, which is most of them. The practical recommendation for the field follows: segmentation accuracy should be reported as a routine quality-control statistic for any spatial study, in the way sequencing depth and alignment rate are, because at present papers depend on a step whose accuracy is unknown. A modest extension of this work, annotating a few hundred cells per new tissue to measure rather than to train, would let any group establish where they stand cheaply, even if full fine-tuning is out of reach.

**Key points:** the fine-tuned model is specific to human prefrontal cortex immunofluorescence, and the paper's own transfer finding argues against assuming it generalises to other regions, species, stains or panels; the methodology generalises, namely build ground truth, benchmark rather than assume, fine-tune the winner, validate orthogonally; the recipe applies to most tissues since segmentation accuracy is generally unmeasured; segmentation accuracy should be routine quality control like depth and alignment rate; a cheap extension is annotating a few hundred cells to measure rather than train.

</details>

**Q8.** Why are the two bonus findings evidence that the improvement is real?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because they are capabilities that do not exist at the lower accuracy, so their appearance is a qualitative rather than merely quantitative change. Cell typing from the nuclear stain alone requires that masks accurately delineate cell bodies, since the inference depends on the relationship between nuclear appearance and the cell's identity; with masks that merge, split or mis-bound the majority of cells, the nuclear-to-identity relationship would be corrupted by mismatched pairings and no reliable mapping could be learned. Its emergence after fine-tuning therefore indicates that the masks now correspond to real cells, and it is practically valuable because a nuclear stain is always acquired, so cell typing becomes available even where a full marker panel is not. The detection of genes associated with cell morphology is a stronger argument of the same kind: it requires morphology to be measured accurately, because an association is between a gene's expression and a morphological measurement, and at an F1 of zero point three seven the morphological measurements would be dominated by segmentation artefact rather than by the cells' actual shapes, so any association would be noise and nothing would be detected. Finding real associations therefore implies that the shape measurements now carry biological signal. Both findings are more persuasive than an improved F1 alone, because F1 measures agreement with the annotations the model was trained on, whereas these are downstream capabilities that no amount of agreement with annotators would produce if the annotations themselves did not correspond to real cells.

**Key points:** both are capabilities absent at low accuracy, so their emergence is qualitative rather than incremental; nuclear-only typing needs masks corresponding to real cells, since corrupted pairings would destroy the nuclear-to-identity relationship, and it is valuable because nuclear stains are always acquired; morphology-associated genes require accurate shape measurement, which at 0.37 would be segmentation artefact yielding nothing detectable; both are more persuasive than F1, which only measures agreement with the training annotations.

</details>

**Q9.** Design the study that would make segmentation accuracy a routine reported statistic.

<details>
<summary>Show answer & key points</summary>

**Answer.** The goal is to make measurement cheap enough that nobody has an excuse, so the design should separate the expensive part, annotation for training, from the cheap part, annotation for measurement. I would establish a small standard protocol in which a group annotates a few hundred cells sampled randomly across their images, which is a few hours of expert time rather than weeks, and reports F1 of their chosen segmentation method against it, together with inter-annotator agreement on a subset so readers know the ceiling. Alongside the headline number I would require the error breakdown, reporting merge, split, miss and boundary-error rates separately, because they have different downstream consequences and a single F1 conceals which is occurring; and stratification by cell type or morphological class, since non-uniform misses are what bias composition and a uniform-looking F1 can hide a severe type-specific failure. For studies making compositional claims across individuals, I would additionally require a concordance check against an orthogonal modality where available, since that is what distinguishes real composition from artefact. To support this, the community needs shared annotated reference sets per tissue, which is a coordination problem rather than a research one, and an agreed annotation convention per tissue, since convention determines what is being measured. Finally the statistic should be reported in the methods of every spatial paper in the way sequencing depth and alignment rate are, so that readers can calibrate claims, and journals could reasonably require it. The outcome would be that a reader of any spatial study knows whether its first step worked, which at present they generally do not.

**Key points:** separate cheap measurement annotation from expensive training annotation, with a few hundred randomly sampled cells and reported inter-annotator agreement as the ceiling; require the error breakdown into merge, split, miss and boundary rates since consequences differ; stratify by cell type since non-uniform misses bias composition and a uniform F1 hides type-specific failure; orthogonal concordance for compositional claims; shared per-tissue reference sets and agreed conventions as coordination problems; report routinely like depth and alignment rate, with journals able to require it.

</details>

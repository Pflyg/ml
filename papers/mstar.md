# mSTAR: Multimodal Knowledge-Enhanced Whole-Slide Pathology Foundation Model

**Paper:** mSTAR (arXiv 2604.03635, 2026) — a whole-slide pathology foundation model pretrained with **multimodal supervision**: slides paired with transcriptomics and pathology reports, rather than images alone. Check the preprint for the exact cohort sizes, alignment objective and downstream task list before quoting figures.
**Lecture link:** Histology block. Compare [pathology foundation models](papers/pathology-foundation-models.md) (image-only), [HistoPrism](papers/histoprism.md) (what they encode), [GRASS-MIL](papers/grass-mil.md) (slide-level aggregation), [H&Enium](papers/henium.md), [PAST](papers/past.md), [SQUALL](papers/squall.md).
**Keywords:** whole-slide image, multiple instance learning, multimodal pretraining, transcriptomic supervision, pathology report, molecular grounding, slide-level representation, tile aggregation, contrastive alignment, weak supervision, gigapixel images, expert knowledge injection, survival prediction

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Pretraining inputs** | Whole-slide images **paired with** bulk transcriptomic profiles and free-text pathology reports for the same case |
> | **Objective** | Align the slide representation with the molecular profile and the report, so the image encoder is **supervised by biology and by expert language**, not only by image statistics |
> | **Unit** | **Slide level** (gigapixel), not tile level — tiles are embedded then aggregated |
> | **Output** | A slide representation transferable to diagnosis, subtyping, biomarker and survival tasks |
> | **Claim** | Molecular and textual supervision gives a representation that encodes **function** rather than only appearance, improving transfer |

> **TL;DR.** Image-only pathology foundation models are trained to predict image statistics, so nothing pushes them to represent *biology* rather than *appearance* — which is precisely the gap [HistoPrism](papers/histoprism.md) exploits when it shows how much of such embeddings is scanner and site. mSTAR's answer is to supervise with things that are biological: the case's **transcriptome** and its **pathology report**. The attraction is molecular grounding; the catch is that both supervising modalities carry their own confounding — bulk expression is dominated by tumour purity, and reports contain the diagnosis the model is later tested on.

> **🧭 EXAM USE.** Use this for **what supervises a representation** and for **supervision leakage**. Be ready to (i) explain why image-only self-supervision has no pressure toward biology, (ii) say what bulk transcriptomics adds and what it confounds, (iii) identify the report-leakage problem precisely, and (iv) handle the gigapixel/MIL aggregation issue.

---

## 0. The problem, in plain terms

🧮 **Start with the size problem, because it shapes every design.** A whole-slide image is of the order of $10^5 \times 10^5$ pixels — tens of gigapixels — and cannot be fed to a network. The universal solution is **multiple instance learning**: cut the slide into thousands of small tiles, embed each, and **aggregate** the tile embeddings into one slide representation, with the aggregator learned under a slide-level label.

🧮 **Why that creates a supervision problem.** Slide-level labels are scarce and weak: one label per patient, where a slide contains thousands of tiles most of which are irrelevant (stroma, fat, blood, blank glass). Self-supervised pretraining on tiles solves the scarcity, but **what it optimises is image reconstruction or image-to-image similarity**, which has no reason to privilege biologically meaningful structure over acquisition artefacts. Nothing in the objective says "represent what the tumour is doing" rather than "represent what this slide looks like."

⚖️ **mSTAR's answer, and its two supervising modalities.**

| Supervision | What it adds | What it confounds |
|---|---|---|
| **Bulk transcriptome** of the same case | A **molecular** target the image must predict, so the representation is pushed toward features with molecular consequence | Bulk expression is dominated by **composition** — tumour purity, immune and stromal fraction — so aligning to it may teach the model to estimate purity, which is visible morphologically and prognostic |
| **Pathology report** text | **Expert knowledge**: a pathologist's reading, including features and reasoning no label captures | The report **contains the diagnosis, grade and stage** that downstream tasks test, so alignment can inject the test label into pretraining |

🧮 **Why molecular supervision is nevertheless a good idea.** Morphology is a physical consequence of molecular state, so there is a real mapping to learn, and supervising with the molecular side selects image features that are *on that mapping* rather than features that merely vary. **This is the same reasoning behind [PAST](papers/past.md)** (paired cell images and transcriptomes) and [H&Enium](papers/henium.md) (contrastive alignment) — mSTAR differs in being slide-level and in adding text.

---

## 1. The purity confound

🧮 **Why this deserves its own section.** Bulk expression of a tumour sample is a mixture: tumour cells, immune infiltrate, stroma, normal tissue. Its dominant axis of variation across samples is typically **tumour purity**, not tumour biology. Meanwhile purity is **directly visible** on the slide — a pathologist estimates it by eye — and it is **prognostic**, since high stromal or immune content associates with outcome.

⚖️ **So aligning a slide representation to bulk expression may be teaching it to estimate purity**, which would look like success on molecular alignment *and* on survival prediction while encoding one compositional number rather than tumour biology. The controls that address this are specific:

- **Report alignment performance after adjusting for purity** (estimated computationally or pathologist-scored).
- Test whether the representation predicts **cell-type-intrinsic** expression — for instance signatures known to be tumour-cell-specific — as opposed to composition signatures.
- Evaluate on tasks where purity is **not** informative, such as distinguishing molecular subtypes within a fixed purity stratum.

**This is the same deconvolution logic as [BayesPrism](papers/bayesprism.md) and [cell2location](papers/cell2location.md)**: a bulk profile is composition times cell-type expression, and any claim about expression must say which factor it concerns.

---

## 2. Report leakage

🧮 **The precise problem.** A pathology report states the diagnosis, often the grade, the stage, and sometimes biomarker results. If the pretraining objective aligns the slide embedding with the report embedding, then the diagnosis has been injected into the representation **as a training signal**, and a downstream diagnosis task is then partly a test of information supplied during pretraining.

⚖️ **This is not automatically disqualifying, and the nuance matters.** Using reports is legitimate — they are available at scale and encode real expertise — and a model that learns diagnosis from reports and applies it to new slides is doing something useful. But:

| Claim | Still supportable? |
|---|---|
| "Our representation transfers to diagnosis better than image-only models" | **Only with care** — the comparison is not like-for-like, since one model received diagnostic labels during pretraining and the other did not |
| "Our representation encodes molecular biology" | Yes, if demonstrated on tasks absent from reports |
| "Self-supervised" | **No** — report alignment is supervision, and calling it self-supervised is a category error |

**The clean evaluations are tasks the reports do not contain**: outcome beyond what the report states, response to a therapy administered after the report, or molecular features not assayed clinically at the time. **Naming which downstream tasks appear in the pretraining reports is the single most important disclosure such a paper can make.**

---

## 3. Aggregation (Methods)

🧮 **The MIL question.** Thousands of tile embeddings must become one slide vector. Options: mean pooling (robust, dilutes a small tumour focus among thousands of stromal tiles), max pooling (sensitive to a single tile, hence to artefacts), attention-based pooling (learns which tiles matter — the standard), and graph- or transformer-based aggregation that models **spatial relations** between tiles, which is what [GRASS-MIL](papers/grass-mil.md) pursues.

⚖️ **Trade-off.** Attention pooling's learned weights are often presented as interpretable "the model looked here" evidence, and this should be treated carefully: attention weights indicate what the aggregator used under this objective, not what is causally responsible, which is the same **attribution-is-not-function** caution that applies to sequence-model attribution maps throughout the course. Showing that high-attention tiles contain tumour is consistent with the model using tumour morphology, and also with it using a correlate.

---

## Limitations

- **Purity confounding** is the central scientific risk and needs explicit adjustment.
- **Report leakage** makes the headline comparison non-like-for-like unless the overlap is disclosed.
- **Paired data is the binding constraint**: slides with both transcriptomics and reports exist mainly in a few consortia, so the pretraining corpus is small and site-structured relative to image-only corpora of millions of slides, which is a real trade — **more supervision from fewer, more confounded cases.**
- **Site confounding persists** and everything in HistoPrism applies, so site-stratified and external validation remain mandatory.
- **Bulk-to-slide alignment is spatially blind**: one expression profile for a whole slide cannot supervise *where* in the slide anything is, which is exactly the gap spatial methods fill.
- **Attention maps are not explanations.**

---

## Exam-style questions

**Q1.** Why does image-only self-supervision have no pressure toward biology?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because its objective is defined entirely in terms of the images. Whether the model reconstructs masked patches, matches augmented views of the same tile, or predicts one part of an image from another, the quantity being optimised is agreement with image statistics, and nothing in that objective distinguishes variation caused by biology from variation caused by acquisition. Since acquisition variation is large and systematic across a corpus assembled from many institutions, representing it well is a good way to reduce the loss, so a better image model is in part a better model of scanners and staining protocols. There is no term in the objective that says to represent what the tumour is doing rather than what the slide looks like, and consequently no reason for the representation to privilege biologically meaningful structure. That is precisely the gap the decomposition analyses exploit when they show that a substantial share of such embeddings encodes submitting site and scanner identity. Supervising with a biological modality changes the objective rather than the capacity: aligning the slide representation to the case's transcriptome requires the image features used to be ones with molecular consequence, which selects features lying on the real morphology-to-molecule mapping rather than features that merely vary across the corpus. The justification for believing such a mapping exists is that morphology is a downstream physical consequence of molecular state, since nuclear size and shape, chromatin texture and tissue architecture all reflect cellular activity, which is why pathologists have read molecular state from morphology for a century.

**Grading keywords:** the objective is image agreement, with no term distinguishing biological from acquisition variation (0.75); acquisition variation is large and systematic, so modelling it reduces loss (0.75); connects to decomposition findings that embeddings encode site and scanner (0.5); molecular supervision changes the objective, selecting features with molecular consequence (0.75); morphology is a physical consequence of molecular state, justifying the mapping (0.5).

</details>

**Q2.** State the tumour-purity confound precisely.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Bulk expression from a tumour sample is a mixture of tumour cells, immune infiltrate, stroma and adjacent normal tissue, and across samples its dominant axis of variation is typically tumour purity, that is the proportion of malignant cells, rather than any property of the tumour cells themselves. Purity is simultaneously visible on the slide, since a pathologist estimates it by eye from the relative areas of tumour and stroma, and prognostic, since high stromal or immune content is associated with outcome in many cancers. The consequence is that aligning a slide representation to bulk expression may teach the model to estimate purity, which would produce apparently strong molecular alignment and apparently strong survival prediction while encoding one compositional scalar rather than tumour biology. Three controls address it. Alignment performance should be reported after adjusting for purity, estimated either computationally from the expression data or from pathologist scoring, so the residual alignment is attributable to something else. The representation should be tested on cell-type-intrinsic expression, using signatures known to be specific to malignant cells, as opposed to composition signatures such as immune or stromal markers. And evaluation should include tasks where purity is uninformative, such as distinguishing molecular subtypes within a fixed purity stratum. The general structure is the deconvolution problem that recurs throughout the course, since a bulk profile is composition multiplied by cell-type-specific expression, so any claim about expression must specify which of the two factors it concerns, exactly as reference-based deconvolution methods make explicit.

**Grading keywords:** bulk is a mixture whose dominant axis is purity, not tumour-cell biology (0.75); purity is morphologically visible and prognostic (0.75); so alignment may teach purity estimation, looking successful on both alignment and survival (0.75); the three controls, purity adjustment, intrinsic signatures, fixed-purity tasks (0.75); frames it as the composition-times-expression deconvolution problem (0.5).

</details>

**Q3.** Explain report leakage and what claims survive it.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A pathology report states the diagnosis, usually the grade, often the stage and sometimes biomarker results. If pretraining aligns the slide embedding with the report embedding, then that diagnostic information has been injected into the representation as a training signal, so a downstream diagnosis or grading task is partly a test of information supplied during pretraining rather than of anything inferred from morphology. The effect is not subtle, since diagnosis is exactly what such benchmarks measure. Three distinctions determine which claims survive. A claim that the representation transfers to diagnosis better than an image-only model's is not like-for-like, because one model received diagnostic labels during pretraining and the other did not, so the comparison measures access to labels rather than representation quality; it can be rescued only by disclosing the overlap and ideally by comparing against an image-only model fine-tuned with the same number of diagnostic labels. A claim that the representation encodes molecular biology survives if demonstrated on properties not stated in reports, such as expression-derived subtypes not assayed clinically at the time. And describing the approach as self-supervised does not survive at all, since alignment to expert-written reports is supervision by expert annotation, and calling it self-supervised is a category error that obscures exactly the issue. The clean evaluations are tasks the reports cannot contain: outcome beyond what the report records, response to a therapy administered after the report was written, or molecular measurements made subsequently. The single most valuable disclosure such a paper can make is a statement of which downstream task labels appear in its pretraining reports.

**Grading keywords:** reports state diagnosis, grade, stage and biomarkers, so alignment injects them as training signal (0.75); the transfer-to-diagnosis comparison is not like-for-like and needs label-matched controls (0.75); molecular-encoding claims survive if tested on properties absent from reports (0.5); self-supervised is a category error (0.5); names clean evaluations and the overlap disclosure as the key requirement (0.75).

</details>

**Q4.** Describe MIL aggregation options and their trade-offs.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A whole-slide image is of the order of a hundred thousand pixels on a side, tens of gigapixels in total, and cannot be processed directly, so it is cut into thousands of tiles, each is embedded, and the tile embeddings are aggregated into a single slide vector under a slide-level label. Mean pooling is robust to outlier tiles and requires no learning, but it dilutes signal: a small tumour focus occupying a handful of tiles is averaged against thousands of stroma, fat, blood and blank-glass tiles, so a genuinely diagnostic region contributes almost nothing. Max pooling is at the opposite extreme, taking the most extreme tile, which recovers small foci but is highly sensitive to artefacts such as a folded section, an air bubble or a pen mark, since one anomalous tile determines the slide representation. Attention-based pooling learns weights over tiles and is the standard compromise, concentrating on tiles that help the objective while retaining contributions from many. Graph- and transformer-based aggregation goes further by modelling spatial relations between tiles, which matters because architecture and the arrangement of tumour relative to stroma and immune cells carry information that any permutation-invariant pooling discards, and that is what spatially aware MIL methods pursue. The trade-off to state is interpretive rather than only statistical: attention weights are frequently presented as showing where the model looked, but they indicate which tiles the aggregator used under this objective, not which are causally responsible, so showing that high-attention tiles contain tumour is consistent both with the model using tumour morphology and with its using a correlate. That is the same attribution-is-not-function caution that applies to sequence-attribution maps elsewhere in the course.

**Grading keywords:** gigapixel size forces tiling, embedding and aggregation under a slide label (0.5); mean pooling dilutes small foci among thousands of irrelevant tiles (0.75); max pooling recovers foci but is artefact-sensitive (0.5); attention pooling as the learned compromise; spatial graph or transformer aggregation captures architecture that permutation-invariant pooling discards (0.75); attention is not causal explanation, linking to attribution-is-not-function (0.5).

</details>

**Q5.** What is the cost of requiring paired data?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It shrinks and skews the pretraining corpus, which is a real trade rather than a technicality. Slides with matched bulk transcriptomics and free-text reports for the same case exist mainly in a few research consortia, whereas image-only pretraining can draw on millions of slides from routine clinical archives. So the multimodal model trades a far larger corpus for richer supervision on a far smaller and more structured one. Three consequences follow. The corpus is site-structured, since consortium cases come from a limited set of contributing institutions with their own protocols, which means site confounding is if anything more concentrated than in a broad clinical corpus, and all the site-stratification and external-validation requirements apply with full force. The corpus is selection-biased, since cases enrolled in molecular-profiling studies are not representative of routine practice: they tend to be larger resections with sufficient tissue, from patients who consented, at academic centres. And the diversity available is limited in exactly the dimension that has repeatedly predicted transfer, so a model with better supervision on fewer cases may generalise worse than one with weaker supervision on many, which is an empirical question the paper should address directly by comparing against image-only models matched on downstream protocol. The constructive response is a two-stage design, pretraining broadly on image-only data to acquire general visual representation and then applying multimodal alignment on the paired subset to inject biological grounding, which gets both the breadth and the supervision; whether the paper does this is worth checking, since it is the design the trade-off implies.

**Grading keywords:** paired slides with transcriptomics and reports exist mainly in consortia, versus millions of image-only slides (0.75); site structure is concentrated, so stratification and external validation apply fully (0.75); selection bias toward large resections, consenting patients and academic centres (0.5); diversity limitation versus supervision richness as an empirical trade requiring matched comparison (0.75); the two-stage broad-then-aligned design as the implied remedy (0.5).

</details>

**Q6.** Why is bulk supervision spatially blind, and what fills the gap?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** A bulk transcriptome is one profile for the whole slide, so it says what molecules are present in aggregate but nothing about where, and an alignment objective between the slide representation and that single profile therefore supplies no signal about which region of the slide corresponds to which molecular feature. The model can satisfy the objective by representing the slide's overall composition, and there is no gradient pushing any particular tile toward any particular molecular content, which means the resulting representation is unlikely to support spatially resolved claims even if it supports slide-level ones. Spatial methods fill the gap at different granularities, and distinguishing them is worth marks. Spatial transcriptomics supervises at spot level, pairing a region of the slide with the expression measured in that region, which gives the model local targets; approaches that predict expression per spot or per tile depend on exactly this. Single-cell paired approaches go finer, matching individual cell images to individual transcriptomes, which is what PAST does at the scale of tens of millions of paired instances and what H&Enium's contrastive alignment addresses at the level of the objective. Programme-level approaches sit between, aligning slides with spatial molecular programmes rather than with individual genes on the reasoning that programmes are denoised and are what actually changes tissue appearance. The practical implication is that the supervision granularity should match the claim: a slide-level claim such as subtype or outcome can be supported by bulk supervision, whereas a claim about virtual staining or regional molecular state requires spatially resolved supervision, and bulk-supervised models should not be used to make the latter.

**Grading keywords:** one profile per slide gives no positional signal, so the objective is satisfiable by overall composition (0.75); no gradient pushes any tile toward any molecular content, so spatial claims are unsupported (0.5); spatial transcriptomics supervises at spot level, giving local targets (0.5); single-cell pairing as the finest granularity, with PAST's scale and H&Enium's objective (0.75); programme-level alignment as an intermediate; match supervision granularity to the claim (0.5).

</details>

**Q7.** How do mSTAR, PAST, H&Enium and SQUALL differ?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** All four connect histology to molecular information and differ in granularity, in what supervises what, and in the scale of their evaluation. mSTAR works at slide level with bulk transcriptomics and pathology reports as supervision, so its granularity is coarsest, its supervision is richest in modality count, and its distinctive risk is that both supervising modalities are confounded, bulk by tumour purity and reports by containing the downstream labels. PAST works at single-cell level with exactly paired cell images and transcriptomes at a scale of tens of millions of instances, training the encoder itself rather than an alignment layer, which gives it genuine molecular grounding and enables per-cell prediction and virtual immunohistochemistry, at the cost of dependence on segmentation quality and a small patient-level sample size. H&Enium is a method paper rather than a scale paper: it keeps both encoders frozen and trains only projection heads so as to isolate the alignment objective, and its contribution is identifying that the standard one-hot contrastive target is wrong when negatives are genuinely similar cells, replacing it with a soft target derived from expression similarity. SQUALL works at slide level like mSTAR but aligns to spatial molecular programmes rather than to genes or reports, on the reasoning that programmes are denoised and are what changes tissue appearance, and it evaluates on nearly nine hundred patients, which makes its prognostic claims far better powered than the others'. The organising comparison is that H&Enium asks whether the objective is right, PAST and SQUALL ask what should be aligned to and at what granularity, and mSTAR asks what supervision is available at scale; the four are complementary rather than competing, and none has been tested against the others under a shared protocol.

**Grading keywords:** mSTAR is slide-level with bulk plus reports, both confounded, by purity and by label leakage (0.75); PAST is single-cell with ~20 M exact pairs training the encoder, enabling virtual IHC, limited by segmentation and n (0.75); H&Enium isolates the objective with frozen encoders and the soft contrastive target (0.75); SQUALL aligns to spatial programmes at ~898 patients with better-powered prognosis (0.5); the organising axes, objective versus target granularity versus available supervision (0.5).

</details>

**Q8.** Design the evaluation that isolates mSTAR's contribution.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The comparisons must separate three ingredients that the paper bundles: the multimodal supervision, the specific modalities used, and the diagnostic information the reports contain. First, an ablation grid, pretraining the identical architecture on the identical paired corpus with image-only objectives, with transcriptome alignment alone, with report alignment alone, and with both, so each modality's contribution is isolated and any interaction is visible. Second, a label-matched control for the leakage problem: compare against an image-only model fine-tuned with as many diagnostic labels as the reports effectively supply, since otherwise the comparison measures access to labels rather than representation quality. Third, clean downstream tasks that the reports cannot contain, such as response to a therapy administered after the report was written, outcome beyond what the report records, or molecular measurements made subsequently, with an explicit statement of which task labels do appear in pretraining reports. Fourth, purity controls on every molecular claim, reporting alignment after adjustment for purity, performance on tumour-cell-intrinsic signatures, and results within fixed purity strata. Fifth, site-stratified and external validation throughout, since the paired corpus is consortium-based and therefore more site-structured than a clinical one, with both random-split and site-held-out numbers reported so the gap is visible. Sixth, a comparison against image-only models pretrained on far larger corpora, because the trade the paper makes is richer supervision on fewer cases, and the question of whether that trade pays can only be answered against the alternative it forgoes. The result that would establish the contribution is a win on a report-independent, purity-adjusted task under held-out-site evaluation against both the label-matched image-only control and a large-corpus image-only model.

**Grading keywords:** ablation grid over image-only, transcriptome-only, report-only and both on the same corpus (0.75); label-matched image-only control addressing leakage (0.75); report-independent downstream tasks plus disclosure of label overlap (0.75); purity adjustment, intrinsic signatures and fixed-purity strata (0.5); site-stratified and external validation with dual reporting (0.5); comparison against large-corpus image-only models and a stated convincing outcome (0.5).

</details>

**Q9.** Does molecular supervision solve the problem HistoPrism identified?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It addresses the mechanism but does not remove the confounder, and the distinction matters. The problem identified is that image-only objectives contain no term favouring biology over acquisition artefacts, so a substantial share of the resulting embedding encodes submitting site and scanner, which inflates benchmarks because site is correlated with outcome. Molecular supervision changes the objective so that image features must predict a biological quantity, which genuinely reduces the incentive to represent acquisition artefacts, since scanner colour profile does not help predict a transcriptome. To that extent it is the right kind of fix rather than a mitigation. But three things prevent it from solving the problem. The supervising modality is itself site-structured, because transcriptomes in a consortium cohort are generated in batches that correlate with contributing institution, so aligning to expression can align to expression batch, which reintroduces site through the back door. The paired corpus is drawn from fewer institutions than an image-only corpus, so site structure is more concentrated rather than less. And the confounding that matters for clinical claims operates at the level of patient population rather than of image appearance, since institutions differ in stage at presentation and treatment, and no change of pretraining objective affects that. The conclusion is therefore that molecular supervision is a genuine improvement in what the representation is pushed to encode, while site-stratified evaluation and external validation remain mandatory for any claim built on it, because the confounder lives in the cohort rather than in the objective.

**Grading keywords:** identifies the original mechanism, no term favouring biology, hence site-encoding embeddings inflating benchmarks (0.75); molecular supervision removes the incentive since scanner profile does not predict expression, so it is the right kind of fix (0.75); expression batches correlate with site, reintroducing it (0.75); the paired corpus concentrates site structure (0.5); population-level confounding is untouched by any objective, so stratification and external validation remain mandatory (0.75).

</details>

# PAST: Single-Cell Morpho-Molecular Foundation Modelling from Histopathology

**Paper:** Yang, C. *et al.* "Single-cell morpho-molecular foundation modeling from histopathology with PAST." *Cell Systems* (2 December 2026), 101786. [PubMed 43126126](https://pubmed.ncbi.nlm.nih.gov/43126126/) · preprint [arXiv:2507.06418](https://arxiv.org/abs/2507.06418).
**Lecture link:** L13 — the 2026 move that gives pathology foundation models **single-cell molecular grounding**. Read with [pathology foundation models](papers/pathology-foundation-models.md) (UNI, Virchow, CONCH, the benchmark), [GRASS-MIL](papers/grass-mil.md), [H&Enium](papers/henium.md), [DeepSpot-M](papers/deepspot-m.md) and [SQUALL](papers/squall.md) (the same year, different granularity), [cell2location](papers/cell2location.md).
**Keywords:** PAST, morpho-molecular, single-cell, paired cell image–transcriptome, cross-modal representation, virtual immunohistochemistry, survival analysis, H&E, Xenium, cell segmentation, multimodal, 20 million paired instances, 49 tissue sections, molecular grounding

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Training data** | (cite index="165-1">About 20 million paired cell image–transcriptome instances from 49 tissue sections (42 human sections from 40 patients and 7 mouse sections) spanning 15 tumor and tissue contexts.</cite> |
> | **Unit** | A **single cell** — its image crop and its transcriptome, paired |
> | **Objective** | (cite index="165-1">Jointly encoding cellular morphology and gene expression, PAST learns unified cross-modal representations.</cite> |
> | **Inference input** | (cite index="165-1">Routine H&E slides</cite> — no molecular assay needed at inference |
> | **Outputs** | (cite index="165-1">Single-cell gene-expression prediction, virtual immunohistochemistry, and multimodal survival analysis.</cite> |
> | **Gap addressed** | (cite index="165-1">Pathology foundation models have transformed cancer image analysis but lack single-cell molecular grounding.</cite> |

> **TL;DR.** [Pathology foundation models](papers/pathology-foundation-models.md) — UNI, Virchow, Prov-GigaPath, CONCH — encode **image tiles**, learned self-supervised from pixels alone. They have no idea what molecules are in the cells they are looking at. PAST's move is to train on **paired single-cell images and transcriptomes** at scale: segment cells, crop each one, pair it with its measured expression, and learn a joint representation of ~20 M such pairs. The payoff is that **molecular information becomes predictable from an ordinary H&E slide** — expression per cell, virtual immunohistochemistry, and survival models that combine both modalities. It is the pathology analogue of grounding a language model in something other than text.

> **🧭 EXAM USE.** Four things. (1) **Why a tile encoder lacks molecular grounding** and what pairing fixes. (2) **The single-cell unit** — why it is harder and better than spot- or tile-level pairing. (3) **Virtual IHC** — what it is, what it can and cannot replace. (4) **Where the paired data come from**, and the bias that follows.

---

## 1. What "molecular grounding" means

🧮 **The problem with a purely visual objective.** A pathology foundation model trained with DINOv2 or similar learns to make a tile's representation invariant to augmentations and discriminative between tiles. Nothing in that objective says **which visual distinctions correspond to molecular differences** — tissue texture varies in countless ways, and a self-supervised visual objective has no basis for prioritising the ways that reflect what the cells are doing. As [the pathology FM page](papers/pathology-foundation-models.md) §3 notes, this is exactly why **CONCH, a vision–language model, beat larger vision-only models**: text supervision supplies a curriculum of what matters.

**PAST supplies a stronger curriculum.** Instead of text written by a pathologist — which encodes what a human chose to describe — it uses the **measured transcriptome of the same cell**. That is a direct, quantitative, unbiased-by-vocabulary statement of molecular state, available for millions of cells. So the representation is forced to encode the morphological features that actually predict molecular identity, rather than those a report happened to mention.

⚖️ **Why this is the right axis of improvement and what it costs.** It is right because the gap between morphology and molecular state is exactly what pathology AI exists to bridge: the clinical questions — which subtype, which mutation, which therapy — are molecular, while the cheap, universally available data are morphological. The cost is that paired data are **vastly scarcer** than unpaired images: ~20 M paired cells from 49 sections, against the millions of *slides* used to train Virchow2 or Prov-GigaPath. **So PAST trades corpus size for supervision quality**, which is the same trade CONCH makes and which the pathology benchmark's finding that (cite index="94-1">data diversity outweighs data volume</cite> makes plausible.

---

## 2. Why single cells rather than tiles or spots

🧮 **The granularity argument, which is what distinguishes PAST from its 2026 siblings.** Most histology–molecular work pairs an image region with a *mixed* measurement:

| Pairing | Molecular side | Problem |
|---|---|---|
| **Tile ↔ bulk RNA** | Whole-slide or whole-tumour expression | Thousands of cells of many types averaged; the morphology of one tile is being paired with a measurement it barely influenced |
| **Spot ↔ Visium** | ~1–10 cells per spot | Better, but still a mixture — and recovering the per-type contribution is the [deconvolution problem](papers/cell2location.md) |
| **Cell ↔ cell** (PAST) | One cell's transcriptome | The pairing is exact |

**Why exactness matters so much here.** If a tile's image is paired with a mixture, the learning signal is systematically diluted: the model is asked to predict from one cell's appearance a quantity determined mostly by other cells. That caps what any amount of data can teach. Pairing at the cell level removes the dilution entirely, so each of the 20 M training instances is a clean supervised example. **This is the same argument as [MrVI](papers/mrvi.md)'s refusal to compare different cells and [the brain caQTL study](papers/brain-caqtl.md)'s preference for allele-specific over cross-individual evidence: make the comparison within the unit, and the confound disappears by construction rather than by correction.**

⚠️ **The cost is segmentation.** Cell-level pairing requires segmenting cells in the image and assigning transcripts to them, and **segmentation error propagates into every training pair**: a mis-segmented boundary pairs one cell's morphology with another's transcripts, or with a mixture. In dense tumour tissue, segmentation is genuinely hard. So PAST's advantage over spot-level methods is real but conditional on segmentation quality, and **the honest evaluation would report sensitivity of the results to the segmentation method** — the analogue of the deconvolution error that spot-level methods carry instead.

---

## 3. Virtual immunohistochemistry

(cite index="165-1">Virtual immunohistochemistry</cite> — predicting, from an H&E image, what an antibody stain for a given protein would show.

🧮 **Why this is the most clinically legible output.** Immunohistochemistry is the routine way a pathologist checks for a specific protein — hormone receptor status in breast cancer, PD-L1 for immunotherapy eligibility, lineage markers for diagnosis. Each stain costs tissue, time and money, and tissue is finite: a small biopsy may not support every stain a clinician would like. A model predicting the stain from the H&E that was taken anyway is therefore **directly useful**, and unlike an abstract embedding it produces an output pathologists already know how to read and audit.

⚖️ **What it cannot do, and this is the part an exam answer needs.** Virtual IHC is a **prediction of what a stain would show**, which is not the same as the stain. Three consequences:
- **It cannot discover what is not predictable from morphology.** If a protein's expression leaves no morphological trace, no model can recover it, and a confident-looking virtual stain in that case is confabulation.
- **It inherits the training distribution.** A tumour type or a staining protocol unlike those in training will produce an unreliable prediction with no signal that it is unreliable — so calibration and out-of-distribution detection matter more here than aggregate accuracy, the same argument as [cell2location](papers/cell2location.md)'s 5% quantile and [the low-rank bottleneck](papers/low-rank-bottleneck.md)'s distance-based reliability.
- **It is not a regulatory-grade substitute.** A therapy decision made on a predicted receptor status, where the real stain is standard of care, is a different proposition from using the prediction to triage which stains to order. **The defensible use is prioritisation and tissue conservation, not replacement** — exactly the framing applied to [pathology FMs](papers/pathology-foundation-models.md) §6 generally.

---

## 4. The training corpus and its bias

(cite index="165-1">49 tissue sections (42 human sections from 40 patients and 7 mouse sections) spanning 15 tumor and tissue contexts.</cite>

🧮 **Note the two very different numbers, because this is the key quantitative observation.** 20 million paired cells sounds enormous; **40 patients** does not. The effective sample size for anything patient-level — survival, subtype, treatment response — is **40**, not 20 million, because cells within a patient are not independent observations of the quantity of interest. This is the same arithmetic as [pathology FMs](papers/pathology-foundation-models.md) §1, where 6,818 patients is the real n despite millions of tiles, and it is the standard error in this field.

⚖️ **What follows.**
- **Cell-level tasks** (expression prediction, virtual IHC) genuinely benefit from 20 M examples, because the unit of prediction is the cell and the cells are many and varied.
- **Patient-level tasks** (the survival analysis) rest on 40 patients and must be evaluated with patient-level cross-validation, ideally on an external cohort. A survival result from 40 patients is a pilot.
- **15 contexts across 49 sections** means roughly 3 sections per context, so context-specific conclusions are fragile, and generalisation to an unseen tumour type is untested.
- **7 mouse sections** raise the question of whether mouse and human data were pooled; if so, cross-species transfer is doing work that should be reported separately, since the [orthologue problem](papers/transcriptformer.md) applies to the molecular side.

---

## 5. Limitations

- **Patient-level n is 40**, so patient-level claims including survival are pilot-scale (§4).
- **Segmentation error propagates into every training pair**, and sensitivity to the segmentation method should be reported (§2).
- **Paired data are scarce** relative to unpaired images, so the corpus is orders of magnitude smaller than that of vision-only pathology models (§1).
- **Virtual IHC is a prediction, not a stain**, with no mechanism to flag out-of-distribution cases (§3).
- **The targeted gene panel** of image-based spatial platforms limits the molecular side to a few hundred genes, so "transcriptome" means panel, not whole transcriptome — unlike [DeepSpot-M](papers/deepspot-m.md), which targets transcriptome-wide prediction.
- **15 tumour and tissue contexts**, with ~3 sections each, so context-specific generalisation is untested (§4).
- **Morphology is a correlate, not a mechanism**: a predicted expression value is an association between appearance and molecular state, and says nothing about why.
- **H&E appearance depends on fixation, staining and scanner**, so site-level technical variation is a live confound; whether external-site validation was performed is the thing to check.

---

## 6. Exam-style questions

**Q1.** What does "molecular grounding" mean, and why do pathology foundation models lack it?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Pathology foundation models such as UNI, Virchow and Prov-GigaPath are trained self-supervised on image tiles, typically with DINOv2-style objectives that make a tile's representation invariant to augmentations and discriminative between tiles. Nothing in that objective indicates which visual distinctions correspond to molecular differences: tissue texture varies in a great many ways and a purely visual objective has no basis for prioritising those that reflect what the cells are actually doing. That is precisely why CONCH, a vision–language model trained on image–text pairs, achieved the highest average area under the curve in the large 2025 benchmark despite being trained on fewer slides than the vision-only models, since the text supplies a curriculum of which distinctions matter. PAST supplies a stronger curriculum still: instead of text written by a pathologist, which encodes what a human chose to describe and inherits report vocabulary and conventions, it uses the measured transcriptome of the same cell, which is a direct, quantitative statement of molecular state that is not limited by what anyone thought worth writing down and is available for millions of cells. The representation is therefore forced to encode the morphological features that genuinely predict molecular identity. This is the right axis of improvement because the gap between morphology and molecular state is exactly what pathology artificial intelligence exists to bridge, since the clinically consequential questions about subtype, mutation and therapy are molecular while the cheap and universally available data are morphological. The cost is that paired data are far scarcer than unpaired images, roughly twenty million paired cells from forty-nine sections against the millions of slides used for Virchow2, so PAST trades corpus size for supervision quality.

**Grading keywords:** vision-only objectives give invariance and discrimination but no basis for prioritising molecularly meaningful distinctions (0.75); the CONCH precedent, text as curriculum beating larger vision-only models (0.5); transcriptomes are a stronger curriculum than reports, being quantitative and unlimited by vocabulary (0.75); the right axis since clinical questions are molecular and available data morphological (0.5); the cost, corpus size traded for supervision quality (0.25).

</details>

**Q2.** Why pair at the single-cell level rather than at tile or spot level?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because pairing an image region with a mixed molecular measurement systematically dilutes the learning signal. If a tile's image is paired with bulk RNA, then thousands of cells of many types have been averaged and the model is being asked to predict from one region's appearance a quantity that region barely influenced, which caps what any amount of data can teach. Pairing with a Visium spot is better but still a mixture of roughly one to ten cells, and recovering the per-cell-type contribution from such a spot is precisely the deconvolution problem that methods like cell2location exist to solve, so the supervision is indirect. Pairing a single cell's image crop with that same cell's transcriptome removes the dilution entirely, so each of the roughly twenty million training instances is a clean supervised example rather than a noisy one. The structural principle is one that recurs across the course: make the comparison within the unit and the confound disappears by construction rather than requiring correction, which is why MrVI holds a cell's latent state fixed rather than comparing different cells and why allele-specific accessibility is stronger evidence than a cross-individual quantitative trait locus. The cost is segmentation, since cell-level pairing requires segmenting cells in the image and assigning transcripts to them, and segmentation error propagates into every training pair by pairing one cell's morphology with another's transcripts or with a mixture; in dense tumour tissue segmentation is genuinely difficult. PAST's advantage over spot-level approaches is therefore real but conditional on segmentation quality, and an honest evaluation should report sensitivity of the results to the segmentation method, which is the analogue of the deconvolution error that spot-level methods carry instead.

**Grading keywords:** bulk pairing asks one region to predict what it barely influenced, capping learnable signal (0.75); spot pairing leaves a mixture requiring deconvolution, so supervision is indirect (0.5); cell-level pairing is exact, making each of ~20 M instances clean (0.5); the within-unit principle with the MrVI and ASCA parallels (0.75); segmentation error propagates into every pair, so sensitivity must be reported (0.5).

</details>

**Q3.** What is virtual IHC good for, and what must it not be used for?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Virtual immunohistochemistry predicts from a haematoxylin and eosin image what an antibody stain for a given protein would show. It is the most clinically legible output of such a model because immunohistochemistry is the routine means by which a pathologist checks for a specific protein, including hormone receptor status in breast cancer, PD-L1 for immunotherapy eligibility and lineage markers for diagnosis, and each stain costs tissue, time and money while tissue is finite, since a small biopsy may not support every stain a clinician would want. A model predicting the stain from an image that was taken anyway is therefore directly useful, and unlike an abstract embedding it produces an output that pathologists already know how to read and audit. What it must not be used for is replacement of a stain in a decision where the stain is standard of care. Three reasons. It cannot recover what is not predictable from morphology, so if a protein's expression leaves no morphological trace then no model can recover it and a confident-looking virtual stain in that situation is confabulation. It inherits its training distribution, so a tumour type or staining protocol unlike those seen in training yields an unreliable prediction with no signal that it is unreliable, which makes calibration and out-of-distribution detection more important here than aggregate accuracy, the same argument that motivates cell2location's conservative fifth-percentile summary and the distance-based reliability score derived from the low-rank decoder analysis. And a therapy decision taken on a predicted receptor status is a categorically different proposition from using the prediction to decide which stains to order. The defensible use is therefore prioritisation and tissue conservation rather than replacement, which is the same framing that applies to pathology foundation models generally given their moderate absolute accuracy.

**Grading keywords:** defines virtual IHC and why IHC matters clinically, with named examples and the tissue-finiteness argument (0.75); legible and auditable output unlike an embedding (0.25); cannot recover what morphology does not encode, so confident output can be confabulation (0.5); inherits training distribution with no unreliability signal, hence calibration over accuracy, with the cell2location and bottleneck parallels (0.75); prioritisation and tissue conservation, not replacement (0.5).

</details>

**Q4.** PAST trains on 20 million cells from 40 patients. Which number matters?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Both, but for different claims, and conflating them is the standard error in this field. Twenty million paired cells is the relevant number for cell-level tasks such as single-cell expression prediction and virtual immunohistochemistry, because there the unit of prediction is the cell, the cells are numerous and varied, and each pairing is an independent-ish supervised example, so the corpus genuinely supports learning a rich morphology-to-molecule mapping. Forty patients is the relevant number for any patient-level claim, including the multimodal survival analysis, because cells within a patient are not independent observations of patient-level quantities: they share that patient's genotype, treatment, disease stage, fixation and scanning, so the effective sample size for survival is forty and not twenty million. A survival result on forty patients is a pilot, and it must be evaluated with patient-level cross-validation at minimum and ideally on an external cohort, since within-cohort cross-validation cannot detect site-level confounding. The same arithmetic applies to the pathology foundation model benchmark, where six thousand eight hundred and eighteen patients is the true sample size despite millions of tiles, and treating tiles as independent samples is the classic error that inflates apparent performance enormously. Two further consequences follow from the corpus composition: fifteen tumour and tissue contexts across forty-nine sections is roughly three sections per context, so context-specific conclusions are fragile and generalisation to an unseen tumour type is untested; and seven mouse sections raise the question of whether mouse and human data were pooled, in which case cross-species transfer is doing work that ought to be reported separately, since the orthologue problem applies to the molecular side of the pairing.

**Grading keywords:** 20 M cells supports cell-level tasks where the cell is the prediction unit (0.5); 40 patients is the effective n for patient-level claims since cells within a patient share everything, so survival is pilot-scale (0.75); requires patient-level cross-validation and ideally an external cohort (0.5); the same arithmetic as the pathology benchmark's 6,818 patients, with tile-independence as the classic error (0.5); ~3 sections per context and the mouse-pooling question with the orthologue issue (0.5).

</details>

**Q5.** How does PAST relate to CONCH, and are they competing?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** They are instances of the same idea at different levels of supervision quality and granularity, rather than competitors. CONCH is a vision–language pathology foundation model trained on image–text pairs, and it achieved the highest average area under the receiver operating characteristic curve across tasks in the large 2025 benchmark, ahead of Virchow2 and Prov-GigaPath despite those being vision-only models trained on more slides; the explanation is that language supervision tells the model which visual distinctions are clinically meaningful, acting as a curriculum that a purely visual objective cannot supply. PAST applies the same logic with a different supervisory signal and a finer unit: instead of reports describing a region, it uses measured transcriptomes of individual cells, which is quantitative, is not limited by what a pathologist chose to write, and is paired exactly rather than approximately. One would therefore expect them to be complementary, since reports encode clinical judgement including context a transcriptome does not contain, such as the significance of an architectural pattern, while transcriptomes encode molecular state that no report captures at cell resolution. That expectation is supported by the benchmark's finding that an ensemble combining CONCH and Virchow2 outperformed individual models in fifty-five per cent of tasks, which shows that models with different objectives capture complementary information and that no single encoder suffices. The practical difference is in corpus scale and in what can be asked: CONCH-style models are trained on far more slides and are general-purpose tile encoders, while PAST is trained on far fewer sections but can answer cell-resolved molecular questions that a tile encoder cannot formulate, including virtual immunohistochemistry and per-cell expression.

**Grading keywords:** both supply a supervisory curriculum beyond pixels; CONCH via text, PAST via transcriptomes (0.75); CONCH led the 2025 benchmark over larger vision-only models, explaining why curricula help (0.5); complementary because reports carry clinical judgement and transcriptomes carry molecular state at cell resolution (0.75); the ensemble result showing complementarity in 55% of tasks (0.5); differing corpus scale and answerable question types (0.25).

</details>

**Q6.** What does segmentation error do, and how would you quantify it?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Cell-level pairing requires both segmenting cells in the image and assigning measured transcripts to those segmented cells, so an error in either step corrupts the training pair directly: a boundary drawn incorrectly pairs one cell's morphology with another cell's transcripts, or with a mixture of several, which reintroduces exactly the dilution that cell-level pairing was intended to eliminate. The problem is worst in dense tumour tissue, where nuclei are crowded and overlapping and where segmentation is genuinely difficult, and it is systematic rather than random, since segmentation tends to fail in particular morphologies, so the corrupted pairs are concentrated in specific tissue types and the resulting bias is structured rather than averaging out. To quantify it I would do four things. Re-run the entire pipeline with at least two different segmentation methods and report how much the downstream results change, since a conclusion that moves materially under a defensible alternative segmentation is not robust. Report performance stratified by a segmentation confidence measure or by local cell density, with the prediction being that accuracy should degrade in dense regions if segmentation is the limiting factor, which makes the hypothesis falsifiable. Use a deliberately perturbed segmentation, for instance by dilating or shifting boundaries by a controlled amount, to measure the sensitivity of the learned representation to pairing error and establish how much error the method tolerates. And where an orthogonal ground truth exists, such as a nuclear stain or a manually annotated subset, report segmentation accuracy directly so that readers can judge the input quality rather than inferring it. The broader point is that PAST's advantage over spot-level methods is real but conditional, and that it has exchanged the deconvolution error carried by spot-level approaches for a segmentation error, so the comparison between the two paradigms depends on which error is larger in a given tissue.

**Grading keywords:** errors in segmentation or transcript assignment corrupt pairs, reintroducing the dilution cell-level pairing avoids (0.75); worst in dense tumour tissue and systematic rather than random, so bias is structured (0.5); the four quantifications, alternative segmenters, stratification by density with a falsifiable prediction, controlled perturbation, and direct accuracy against orthogonal truth (0.75); the paradigm trade, segmentation error replaces deconvolution error (0.5).

</details>

**Q7.** Morphology predicts molecular state. What does that tell us biologically?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** That molecular state leaves a visible imprint, which is a substantive and non-obvious finding even though pathologists have implicitly relied on it for a century. A cell's appearance under haematoxylin and eosin reflects nuclear size and shape, chromatin texture, nucleolar prominence, cytoplasmic volume and staining intensity, and these are downstream physical consequences of molecular processes: proliferation changes nuclear morphology and chromatin condensation, secretory activity changes cytoplasmic volume, and differentiation state changes overall architecture. So a model predicting expression from morphology is exploiting a genuine causal chain running from molecular programme to physical appearance, which is why the task is possible at all. What it does not tell us is mechanism, and this is the limitation to state clearly. A predicted expression value is an association between appearance and molecular state learned from paired data, and it identifies neither which molecular process produced the appearance nor whether intervening on the gene would change the morphology; the direction of the inference is from effect back to cause, which is reliable only to the extent that the mapping is one-to-one. It is also bounded, since any molecular state with no morphological consequence is unpredictable in principle, and crucially the model cannot indicate which proteins fall into that category, so a uniformly confident-looking output conceals a sharp distinction between predictable and unpredictable targets. The scientifically interesting use therefore runs in the other direction: systematically measuring which genes and programmes are predictable from morphology and which are not would map the extent of the morphology-to-molecule correspondence, and the unpredictable set would be the biologically informative result, since those are the programmes that operate without visible consequence.

**Grading keywords:** morphology reflects physical consequences of molecular processes, naming concrete features and their drivers (0.75); the causal chain from programme to appearance is why the task is possible (0.5); no mechanism, since inference runs from effect to cause and reliability depends on one-to-one mapping (0.75); states with no morphological consequence are unpredictable in principle and unflagged (0.5); the interesting use is mapping what is and is not predictable, with the unpredictable set as the finding (0.5).

</details>

**Q8.** Design the validation you would require before clinical deployment.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** I would require external validation first, on slides from institutions absent from training, scanned on different scanners with different staining protocols, because haematoxylin and eosin appearance depends heavily on fixation, staining and scanning, and a model trained on forty-nine sections from a limited number of sites is at serious risk of having learned site signatures; within-cohort cross-validation cannot detect this. Second, I would require patient-level rather than cell-level evaluation for any patient-level claim, with the survival analysis in particular re-run on an independent cohort, since the effective sample size for survival is forty patients and a result at that scale is a pilot. Third, I would require clinically meaningful metrics rather than aggregate discrimination: for virtual immunohistochemistry, agreement with the real stain reported as positive and negative predictive value at the clinical decision threshold in the local prevalence, together with calibration curves, since an area under the curve is invariant to monotone transformation and so says nothing about whether predicted probabilities are usable. Fourth, I would require explicit out-of-distribution behaviour, testing on tumour types and stains absent from the fifteen training contexts and verifying that the model's confidence falls rather than remaining high, because the dangerous failure is a confident prediction on an unfamiliar case. Fifth, I would require subgroup reporting across demographic groups and sites, since demographic bias in misdiagnosis by computational pathology models is a documented problem. Finally I would define the deployment role as prioritisation rather than replacement, for instance deciding which stains to order on limited tissue, with every prediction acted upon remaining auditable by a pathologist against the underlying image, and I would measure the clinical endpoint that matters, namely whether tissue was conserved and turnaround improved without diagnostic accuracy falling, in a prospective study rather than retrospectively.

**Grading keywords:** external multi-site validation with different scanners and protocols, since within-cohort CV cannot detect site signatures (0.75); patient-level evaluation on an independent cohort given n = 40 (0.75); PPV/NPV at the decision threshold with local prevalence plus calibration, noting AUROC's invariance (0.75); out-of-distribution testing requiring confidence to fall on unfamiliar cases (0.5); subgroup reporting given documented demographic bias (0.5); prospective evaluation of a prioritisation role with auditability and a real clinical endpoint (0.5).

</details>

**Q9.** How do PAST, DeepSpot-M and SQUALL differ?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** All three are 2026 multimodal models connecting histology to molecular information, and they differ in granularity, in what they predict and in how they represent the molecular side. PAST operates at single-cell resolution, training on about twenty million paired cell image and transcriptome instances from forty-nine sections, and its outputs are per-cell expression prediction, virtual immunohistochemistry and multimodal survival analysis from routine haematoxylin and eosin slides; its distinctive feature is exact pairing at the level of the individual cell, which removes the mixture dilution that spot-level pairing suffers, at the cost of depending on segmentation quality. DeepSpot-M predicts transcriptome-wide spatial expression from histology, and its distinctive feature is on the molecular side rather than the image side: it represents genes using embeddings drawn from foundation models spanning DNA, RNA, proteins, single cells and biomedical text, so that genes are queried through biological embeddings, which is what allows it to reach beyond a fixed measured panel toward transcriptome-wide prediction. SQUALL operates at the slide level, integrating histological morphology with spatial gene-expression programmes, and was applied to whole-slide images from eight hundred and ninety-eight patients, reporting improved outcome prediction over existing pathology foundation models together with interpretable risk stratification; its distinctive feature is patient-scale evaluation, which given the arithmetic that patient-level claims rest on patient-level sample sizes makes its outcome results far better powered than PAST's forty-patient survival analysis. They are complementary rather than competing, since the appropriate granularity depends on the question: cell resolution for molecular grounding and virtual staining, gene-embedding-based querying for transcriptome breadth, and slide-level programmes for prognosis.

**Grading keywords:** PAST is single-cell with exact pairing, ~20 M instances, per-cell expression, virtual IHC and survival, limited by segmentation (0.75); DeepSpot-M's distinctive feature is gene representation via multi-modality foundation-model embeddings enabling transcriptome-wide prediction (0.75); SQUALL is slide-level on 898 patients with outcome prediction and interpretable stratification, hence far better powered for prognosis (0.75); complementary, with granularity chosen by question (0.25).

</details>

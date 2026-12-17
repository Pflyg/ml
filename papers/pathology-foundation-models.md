# Pathology Foundation Models: UNI, Virchow, Prov-GigaPath, CONCH, TITAN

**Benchmark paper:** Neidlinger, P., El Nahhas, O. S. M., Muti, H. S., Lenz, T., Hoffmeister, M., Brenner, H., van Treeck, M., Langer, R., Dislich, B., Behrens, H. M., Kather, J. N. *et al.* "Benchmarking foundation models as feature extractors for weakly supervised computational pathology." *Nature Biomedical Engineering* (1 October 2025). [doi:10.1038/s41551-025-01516-3](https://doi.org/10.1038/s41551-025-01516-3) · preprint [arXiv:2408.15823](https://arxiv.org/abs/2408.15823)
**Models:** **UNI** / **UNI2-h** (Mahmood Lab) · **Virchow** / **Virchow2** (Paige) · **Prov-GigaPath** (Microsoft/Providence) · **CONCH** (vision–language) · **TITAN** (slide-level) · H-optimus-0/1, Phikon, CTransPath, Hibou, Kaiko
**Lecture link:** L13 (histopathology / multiple-instance learning) — the **feature extractor** that sits underneath every MIL pipeline. Read directly with [GRASS-MIL](papers/grass-mil.md) and [H&Enium](papers/henium.md), which consume these features. Compare the single-cell foundation models ([scGPT](papers/scgpt.md), [scFM zero-shot critique](papers/scfm-zeroshot.md)) — the same questions recur.
**Keywords:** computational pathology, whole-slide image, patch encoder, DINOv2, self-supervised, UNI, Virchow2, Prov-GigaPath, CONCH, TITAN, vision-language, multiple instance learning, weakly supervised, AUROC, ensemble, data diversity versus volume, proprietary pretraining data, slide-level model

**2026:** [PAST](papers/past.md), [DeepSpot-M](papers/deepspot-m.md), [SQUALL](papers/squall.md) — the 2026 multimodal turn.


> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Patch model input** | One image **tile** from a whole-slide image, typically 224×224 px at ~20× magnification |
> | **Patch model output** | A feature vector per tile. Dimensionality varies: (cite index="98-1">UNI 1024, Prov-GigaPath 1536, Virchow 2560, Virchow2 3584</cite> |
> | **Slide-level pipeline** | A slide yields **thousands to tens of thousands** of tiles → a bag of feature vectors → an MIL aggregator ([GRASS-MIL](papers/grass-mil.md)) → one slide-level or patient-level prediction |
> | **The label** | **One label per slide or patient**, not per tile — hence *weakly supervised* |
> | **TITAN** | (cite index="98-1">A slide-level foundation model, with CONCH1.5 as its patch encoder</cite> — aggregation moved inside the foundation model |
> | **Pretraining** | Self-supervised, mostly DINOv2. (cite index="98-1">UNI: 100K slides / 100M patches, ViT-L. Virchow: 1.5M slides, ViT-H, 632 M params. Prov-GigaPath: 170K slides / 1.4B patches. Virchow2: 3.1M slides / 2B patches, ViT-H with 4 registers. UNI2-h: 350K slides / 200M patches.</cite> Mostly **proprietary** data. |

> **TL;DR.** A whole-slide image is ~100,000 × 100,000 pixels with **one label**, so it cannot be fed to a network directly: the standard pipeline tiles it, encodes each tile with a pretrained **patch encoder**, and aggregates the bag with multiple-instance learning. Pathology foundation models are that encoder, and they are the component everything downstream inherits. The benchmark to know: (cite index="95-1">19 histopathology foundation models on 13 patient cohorts with 6,818 patients and 9,528 slides from lung, colorectal, gastric and breast cancers, evaluated on weakly supervised tasks related to biomarkers, morphological properties and prognostic outcomes.</cite> Result: (cite index="94-1">CONCH achieves the highest average AUROC across all tasks, followed by Virchow2, Prov-GigaPath and DinoSSLPath</cite>, and — the finding to memorise — (cite index="94-1">data diversity outweighs data volume for foundation models.</cite>

> **🧭 EXAM USE.** Four things. (1) **Why weak supervision is forced**, not chosen — the pixel-to-label arithmetic. (2) **Diversity beats volume**, which contradicts the naive scaling story and is the most quotable result here. (3) **CONCH's vision–language pretraining winning over larger vision-only models** — and what that implies about the objective. (4) **The absolute numbers**: AUROCs around 0.71, which is the context in which all rankings must be read.

---

## 1. Why weak supervision is forced

🧮 **The arithmetic that defines the field.** A whole-slide image at 20× is on the order of 10⁵ × 10⁵ pixels — roughly 10¹⁰ pixels, tens of gigabytes uncompressed. No network ingests that. And the annotation available is typically **one label per patient** — this patient's tumour is microsatellite-unstable, this patient survived three years — not a per-pixel or per-region annotation, because producing those requires pathologist time at a scale nobody has.

So the pipeline is forced:

$$
\text{slide} \;\to\; \underbrace{\{\text{tile}_1,\dots,\text{tile}_N\}}_{N \sim 10^3-10^4} \;\to\; \underbrace{\{\mathbf{z}_1,\dots,\mathbf{z}_N\}}_{\text{patch encoder}} \;\to\; \underbrace{\text{MIL}}_{\text{aggregator}} \;\to\; \hat{y}
$$

**Three consequences follow, and they are the examinable ones.**

**(i) The encoder is frozen and therefore decisive.** Fine-tuning an encoder on 10⁴ tiles per slide with one label per slide would overfit instantly, so in practice the encoder is frozen and only the aggregator is trained. **Everything the aggregator can possibly learn must already be present in the features** — which is why benchmarking encoders is the right question and why this benchmark exists.

**(ii) Most tiles are irrelevant.** A biomarker may be evident in a small fraction of the tissue; the rest is stroma, fat, normal epithelium, background. The aggregator must find the signal, which is exactly the multiple-instance assumption ([GRASS-MIL](papers/grass-mil.md)).

**(iii) The label is at patient level, so n is small.** 6,818 patients across 13 cohorts sounds large but is the *effective* sample size for the supervised step — not the 9,528 slides and certainly not the millions of tiles. **This is why pathology AUROCs are modest and why cohort-level cross-validation is essential**; treating tiles as independent samples is the classic error and inflates apparent performance enormously.

---

## 2. The benchmark

(cite index="95-1">Nineteen histopathology foundation models on 13 patient cohorts with 6,818 patients and 9,528 slides from lung, colorectal, gastric and breast cancers, on weakly supervised tasks related to biomarkers, morphological properties and prognostic outcomes</cite>, with (cite index="94-1">all experiments analysed using AUROCs, supplemented by AUPRC, Pearson's correlation coefficient, DeLong's test, balanced accuracy and F1 score.</cite>

⚖️ **Why this design is good, and worth being able to praise specifically.**
- **Multiple cancer types and multiple cohorts**, so a model cannot win by suiting one tissue; and cohort-level splits prevent site-specific staining and scanner signatures from leaking.
- **Three task families** — biomarkers (a molecular property predicted from morphology), morphological properties (what pathologists already see), and prognosis (survival). These have different difficulty and different ceilings, and a model can lead on one while failing another.
- **DeLong's test** for comparing AUROCs, which accounts for the correlation between two models evaluated on the same patients — the right test, and its absence is a common flaw.
- **Multiple metrics**, since AUROC is insensitive to calibration and to class imbalance in ways that matter clinically.

---

## 3. The results, and the two findings that matter

(cite index="94-1">CONCH achieves the highest average AUROC across all tasks, followed by Virchow2, Prov-GigaPath and DinoSSLPath.</cite> (cite index="94-1">An ensemble combining CONCH and Virchow2 predictions outperformed individual models in 55% of tasks, leveraging their complementary strengths in classification scenarios.</cite> (cite index="95-1">Combining Virchow2 and Prov-GigaPath, the top-performing vision-only models, resulted in a 2,816-dimensional vector with an AUROC of 71.6.</cite>

⚠️ **Anchor on the absolute number first.** The best figures here are AUROCs around **0.71**. (cite index="96-1">In the preprint version, the leading model had the highest AUROC of 0.71, followed by UNI, H-optimus-0 and Prov-GigaPath.</cite> An AUROC of 0.71 is a modest discriminator — useful for enrichment and triage, not for standalone clinical decisions. **Every ranking on this page is a ranking among moderately performing models**, and an answer that quotes "CONCH is best" without that context has missed the point.

🧮 **Finding 1: diversity beats volume.** (cite index="94-1">Our findings suggest that data diversity outweighs data volume for foundation models.</cite>

This contradicts the naive scaling story, and the mechanism is worth stating. A patch encoder's job is to produce features that transfer to new cohorts, which differ in scanner, staining protocol, fixation, laboratory and patient population. Those are **nuisance variations**, and the only way to learn invariance to a nuisance is to see it vary. Adding ten million more tiles from the *same* hospital adds almost no new nuisance variation — the model has already seen that scanner and that stain — so the marginal value of volume collapses, whereas adding tiles from a new site introduces a genuinely new axis. **Volume buys resolution within the observed distribution; diversity buys generalisation beyond it.** Note how this parallels [TranscriptFormer](papers/transcriptformer.md)'s cross-species argument and the [DNA language model](papers/dna-language-models.md) finding that multi-species training beats human-only: **three independent domains, one conclusion — breadth of distribution matters more than count.**

🧮 **Finding 2: a vision–language model beats larger vision-only models.** CONCH is trained with image–text pairs (pathology images with their report or caption text); Virchow2 and Prov-GigaPath are vision-only and trained on more slides. CONCH wins on average.

**Why language supervision helps, which is the deeper point.** A self-supervised vision objective such as DINOv2 makes a model invariant to augmentations and discriminative between images, but nothing tells it *which* visual distinctions are clinically meaningful — tissue texture varies in a thousand ways and the objective has no basis for prioritising the ones a pathologist would name. Pairing images with text supervises exactly that: the caption mentions "poorly differentiated adenocarcinoma with lymphovascular invasion", so the representation is pushed to encode the distinctions language makes. **Language acts as a curriculum of what matters**, which is a much stronger inductive bias than more unlabelled images. The cost is that the model inherits the vocabulary and the biases of the reports — distinctions pathologists do not routinely write down are not supervised.

⚖️ **And why ensembling works in 55% of tasks.** Complementary strengths means the models fail on different cases, which happens when they were trained on different data with different objectives; (cite index="95-1">concatenating Virchow2 and Prov-GigaPath features gives a 2,816-dimensional vector</cite>, so the "ensemble" is partly just a richer feature space. **This is evidence that no single encoder captures everything, and a caution against reading a leaderboard as settling the question.**

---

## 4. TITAN and the slide-level turn

(cite index="98-1">CONCH1.5 was released as the patch encoder for TITAN, which is a slide-level foundation model; it is also the patch encoder of THREADS.</cite> (cite index="102-1">TITAN's vision component is trained using iBOT and contrastive captioning, integrating vision–language alignment while supporting vision-only representations.</cite>

🧮 **Why move aggregation inside the foundation model.** In the standard pipeline the aggregator is trained per task on a small patient-level sample — that is where the data bottleneck bites. A slide-level foundation model pretrains the aggregation step self-supervised, so the downstream task needs only a light head. **It moves the data-hungry part of the pipeline from the supervised stage, where n is a few thousand patients, to the self-supervised stage, where n is hundreds of thousands of slides.** That is the correct place for it, and it is the same logic as pretraining the patch encoder in the first place, applied one level up.

⚖️ **But it concedes flexibility.** A task-specific MIL aggregator can learn which tiles matter *for that task*, and attention over tiles is a major source of interpretability in pathology — the attention heatmap showing which regions drove the prediction is often what makes a result credible to a pathologist. A pretrained slide-level representation fixes the aggregation before the task is known, so task-specific tile selection and its interpretability are reduced.

---

## 5. Limitations

- **Absolute performance is modest** — AUROC ≈ 0.71 for the best models (§3).
- **Pretraining data are overwhelmingly proprietary**: (cite index="98-1">Mass-100K, MSKCC, Providence and other proprietary corpora</cite>, and (cite index="102-1">while models vary in their use of proprietary and public datasets, most rely on extensive internal datasets.</cite> So the key variable — data diversity — is unauditable, the ranking cannot be reproduced, and the diversity-beats-volume conclusion cannot be verified independently.
- **Evaluation leakage risk**: with proprietary pretraining corpora spanning many sites, nobody can verify that benchmark cohorts (often TCGA) are absent from pretraining — the same unauditable-corpus problem as in [the scFM zero-shot critique](papers/scfm-zeroshot.md).
- **Frozen encoders**, so any deficiency propagates to every downstream task (§1).
- **Patient-level n is the real sample size**, and tile-level counts must never be mistaken for it (§1).
- **Four cancer types** in the benchmark (lung, colorectal, gastric, breast); rarer tumours and non-neoplastic pathology are untested.
- **Prognosis tasks have a low ceiling** regardless of the model, since survival depends on treatment, comorbidity and chance as well as morphology — so a weak AUROC there is not necessarily a weak encoder.
- **Vision–language models inherit report vocabulary and bias** (§3).
- **No causal or mechanistic content**: the features are morphological correlates of molecular state, so a biomarker prediction is an association and nothing in it explains why.

---

## 6. Exam-style questions

**Q1.** Why is computational pathology necessarily weakly supervised? Give the arithmetic.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because of a mismatch between the size of the input and the granularity of the available label. A whole-slide image scanned at twenty times magnification is on the order of one hundred thousand by one hundred thousand pixels, which is roughly ten to the ten pixels and tens of gigabytes uncompressed, so no network can ingest it directly. Meanwhile the annotation that exists is typically one label per patient, such as whether that patient's tumour is microsatellite-unstable or how long they survived, rather than a per-pixel or per-region annotation, because producing region-level annotations requires pathologist time at a scale that is not available. The pipeline is therefore forced rather than chosen: the slide is tiled into between roughly one thousand and ten thousand patches, each patch is encoded into a feature vector by a pretrained patch encoder, the resulting bag of vectors is aggregated by a multiple-instance learning model, and a single slide-level or patient-level prediction is produced. Three consequences follow. The encoder is frozen, because fine-tuning it on ten thousand tiles that share one label would overfit immediately, so everything the aggregator can learn must already be present in the features, which is why benchmarking encoders is the right question. Most tiles are irrelevant to any given label, since a biomarker may be visible in only a small fraction of the tissue, which is precisely the multiple-instance assumption. And the effective supervised sample size is the number of patients, not the number of tiles, which is why performance is modest and why treating tiles as independent samples is the classic error that inflates apparent performance.

**Grading keywords:** ~10⁵ × 10⁵ pixels, ~10¹⁰ pixels, tens of GB, so direct ingestion is impossible (0.75); one label per patient because region annotation needs unavailable pathologist time (0.5); the forced pipeline, tile, encode, MIL aggregate, predict, with 10³–10⁴ tiles (0.5); three consequences, frozen decisive encoder, irrelevant tiles as the MIL assumption, patient-level n with tile-independence as the classic error (0.75).

</details>

**Q2.** Explain "data diversity outweighs data volume" and why it generalises.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The benchmark concludes that data diversity outweighs data volume for pathology foundation models, which contradicts the naive scaling expectation that more training data is straightforwardly better. The mechanism is that a patch encoder's purpose is to produce features that transfer to new cohorts, and cohorts differ in scanner, staining protocol, fixation, laboratory practice and patient population; these are nuisance variations, and the only way a model can learn invariance to a nuisance is to observe that nuisance varying. Adding ten million more tiles from the same hospital therefore adds almost no new nuisance variation, because the model has already seen that scanner and that stain, so the marginal value of additional volume collapses, whereas adding tiles from a new site introduces a genuinely new axis of variation and so continues to buy generalisation. Put compactly, volume buys resolution within the observed distribution while diversity buys generalisation beyond it, and since the downstream use is always on a new cohort it is the latter that matters. The conclusion generalises because the same finding has emerged independently in two other domains in this course: TranscriptFormer's argument for cross-species pretraining is that only structure conserved across species can explain all of them, so evolutionary breadth acts as an inductive bias rather than merely as more data; and the DNA language model benchmarks found that models trained solely on human sequences showed limited contextual awareness and reduced ability to differentiate variant effects, because evolutionary constraint is visible only by comparison across species. Three independent domains have thus converged on the conclusion that breadth of distribution matters more than count, which is a far more useful thing to carry away than any individual leaderboard position.

**Grading keywords:** states the finding and that it contradicts naive scaling (0.5); the mechanism, invariance to a nuisance requires seeing it vary, so same-site volume adds nothing while a new site adds an axis (0.75); volume buys within-distribution resolution, diversity buys generalisation, and deployment is always on a new cohort (0.5); generalises to TranscriptFormer's cross-species argument and the DNA language model human-only finding, three domains converging (0.75).

</details>

**Q3.** Why does CONCH, a vision–language model, beat larger vision-only models?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because language supervision tells the model which visual distinctions matter, and a purely visual self-supervised objective cannot. A vision-only objective such as DINOv2 makes the model invariant to augmentations and discriminative between images, but nothing in it indicates which of the many ways tissue texture varies are clinically meaningful; the objective has no basis for prioritising the distinctions a pathologist would name over the thousand other distinctions it could encode. Pairing images with their report or caption text supervises exactly that, because a caption mentioning poorly differentiated adenocarcinoma with lymphovascular invasion pushes the representation to encode the distinctions that language makes, so the text functions as a curriculum of what is worth representing. That is a substantially stronger inductive bias than additional unlabelled images, which is why CONCH achieves the highest average AUROC across all tasks despite Virchow2 and Prov-GigaPath being vision-only models trained on more slides, Virchow2 on three point one million slides and two billion patches against CONCH's smaller corpus. The cost, which should be stated, is that the model inherits the vocabulary and the biases of pathology reports: distinctions that pathologists do not routinely write down are not supervised and may be under-represented, and any systematic bias in how reports are written, including institutional conventions, enters the representation. It is also worth noting that ensembling CONCH with Virchow2 outperformed individual models in fifty-five per cent of tasks, which shows the two capture complementary information and that neither objective alone is sufficient.

**Grading keywords:** a vision-only objective gives invariance and discrimination but no basis for prioritising clinically meaningful distinctions (0.75); text supervises which distinctions matter, acting as a curriculum, a stronger bias than more images (0.75); CONCH leads despite smaller corpora than Virchow2's 3.1 M slides and 2 B patches (0.5); the cost, inheriting report vocabulary and bias (0.5); the ensemble result shows complementarity (0.25).

</details>

**Q4.** What is the single most important piece of context for reading these rankings?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** That the absolute performance of every model being ranked is modest: the best average area under the receiver operating characteristic curve reported is about zero point seven one, and the combination of the two leading vision-only models, Virchow2 and Prov-GigaPath, concatenated into a two thousand eight hundred and sixteen dimensional feature vector, reaches an AUROC of seventy-one point six. An AUROC of around zero point seven is a moderate discriminator, useful for enrichment and triage — for instance narrowing which patients should receive a confirmatory molecular test — but not adequate for a standalone clinical decision. Every ranking on this topic is therefore a ranking among moderately performing models, and differences between them of a few points of AUROC should be interpreted with that scale in mind, particularly since the benchmark applies DeLong's test precisely because differences between models evaluated on the same patients are correlated and not all apparent gaps are significant. A second piece of context belongs alongside it: the three task families differ in their intrinsic ceiling, and prognostic tasks in particular have a low one regardless of the model, because survival depends on treatment, comorbidity and chance as well as on morphology, so a weak AUROC on prognosis is not necessarily evidence of a weak encoder. Quoting that a particular model is best without either of these contexts misrepresents the state of the field, which is that pathology foundation models are a useful and improving component of a pipeline rather than a solved problem.

**Grading keywords:** the best AUROC is ~0.71, with the 71.6 concatenation figure (0.75); ~0.7 is moderate, useful for triage and enrichment but not standalone decisions (0.75); differences of a few points need DeLong's test because same-patient evaluations are correlated (0.5); prognosis has a low intrinsic ceiling due to treatment, comorbidity and chance (0.5).

</details>

**Q5.** Why is the frozen encoder the decisive component?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because the supervised stage has too little data to correct it. Fine-tuning a patch encoder requires gradients from labelled examples, but the available labels are at patient level, of which there are at most a few thousand, while each slide contributes thousands of tiles that all share that single label; fine-tuning under those conditions would overfit almost immediately and would in practice learn site-specific artefacts such as staining and scanner signatures rather than biology. The encoder is therefore frozen in standard practice and only the aggregator is trained. The consequence is that whatever information is absent from the feature vectors cannot be recovered by any aggregator, however sophisticated: the aggregator can weight, select and combine tile features, but it cannot extract a visual distinction that the encoder discarded. Everything the pipeline can possibly learn is already present in the features, which is exactly why benchmarking encoders as feature extractors is the right framing and why a benchmark of nineteen encoders across thirteen cohorts is a more consequential contribution than another aggregator architecture. It also explains why ensembling helps in more than half of tasks, since concatenating features from two encoders trained differently enlarges the information available to the aggregator in a way that no change to the aggregator could, and why the field has moved toward slide-level foundation models such as TITAN, which pretrain the aggregation step itself and thereby move the data-hungry part of the pipeline out of the supervised stage altogether.

**Grading keywords:** labels are patient-level and few while tiles are many and share a label, so fine-tuning overfits and learns site artefacts (0.75); hence frozen encoder, trained aggregator only (0.25); information absent from features cannot be recovered by any aggregator, so everything learnable is already in the features (0.75); this justifies benchmarking encoders, explains why ensembling helps, and motivates slide-level models such as TITAN (0.75).

</details>

**Q6.** What does TITAN change, and what does it give up?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** TITAN is a slide-level foundation model that uses CONCH1.5 as its patch encoder and is trained with iBOT together with contrastive captioning, integrating vision–language alignment while still supporting vision-only representations. What it changes is where the aggregation step is learned. In the standard pipeline the aggregator is trained for each task on a patient-level sample of at most a few thousand, which is exactly where the data bottleneck lies; a slide-level foundation model pretrains the aggregation self-supervised, so the downstream task requires only a light head on top of an already-aggregated slide representation. This moves the data-hungry part of the pipeline from the supervised stage, where the sample size is a few thousand patients, to the self-supervised stage, where it is hundreds of thousands of slides, which is the correct place for it and is the same logic that justified pretraining the patch encoder in the first place, applied one level higher. What it gives up is task-specific flexibility and a substantial part of the interpretability. A task-specific multiple-instance learning aggregator learns which tiles matter for that particular task, and the resulting attention over tiles is one of the principal sources of interpretability in computational pathology, since an attention heat map showing which regions drove a prediction is frequently what makes the result credible to a pathologist reviewing it. A pretrained slide-level representation fixes the aggregation before the downstream task is known, so both the task-specific tile weighting and the heat map it produces are diminished, which is a real cost in a clinical setting where explanation matters as much as accuracy.

**Grading keywords:** TITAN is slide-level with CONCH1.5 as patch encoder, trained with iBOT and contrastive captioning (0.5); it moves aggregation learning from the supervised stage with ~10³ patients to the self-supervised stage with ~10⁵ slides, the same logic one level up (0.75); gives up task-specific tile weighting (0.5); gives up attention heat maps, which are a principal source of clinical interpretability and credibility (0.75).

</details>

**Q7.** Why does proprietary pretraining data undermine the benchmark's main conclusion?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because the conclusion is specifically about the training data, and the training data cannot be inspected. The benchmark's headline finding is that data diversity outweighs data volume, which is a claim about a property of each model's pretraining corpus; but most of these models were trained on proprietary internal datasets — Mass-100K for UNI, Memorial Sloan Kettering material for Virchow, Providence data for Prov-GigaPath — and while models vary in their use of proprietary and public data, most rely on extensive internal datasets. Diversity therefore cannot be measured, so the central variable in the explanation is unauditable: one cannot verify how many sites, scanners, staining protocols or patient populations each corpus spans, which means the diversity-beats-volume conclusion rests on an inference about quantities nobody outside the model developers can check, and it cannot be independently reproduced or falsified. A second and related problem is evaluation leakage. With proprietary corpora spanning many sites and hundreds of thousands of slides, nobody can verify that the benchmark cohorts, which commonly include publicly available collections such as TCGA, were absent from pretraining; if a benchmark cohort appeared in a model's pretraining data, its evaluation is not held out and its ranking is inflated. This is precisely the unauditable-corpus problem that the zero-shot evaluation of single-cell foundation models identified, where the recommended remedy was to document pretraining corpora at study level and verify that evaluation data are absent. The constructive conclusion is that the field needs pretraining corpus manifests at site level, and that until they exist both the ranking and the diversity conclusion should be treated as provisional.

**Grading keywords:** the conclusion concerns a property of the corpora, which are proprietary and so unmeasurable, naming examples (0.75); diversity cannot be quantified, so the central variable is unauditable and the claim is unfalsifiable and irreproducible (0.75); leakage risk, since benchmark cohorts such as TCGA cannot be verified absent from pretraining, inflating rankings (0.75); the parallel with the scFM critique and the remedy of site-level corpus documentation (0.5).

</details>

**Q8.** A clinician proposes deploying the best model from this benchmark. What do you say?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** That the benchmark does not support deployment and was not designed to, and I would give three reasons before discussing how it might be used. First, the absolute performance is modest: an average AUROC of about zero point seven one discriminates usefully but is not adequate for a standalone clinical decision, and what matters clinically is not AUROC but positive and negative predictive value at a chosen threshold in the prevalence of the deploying institution's population, which the benchmark does not report and which can be far worse than the AUROC suggests when prevalence is low. Second, calibration is not established: AUROC is invariant to any monotone transformation of the scores, so a model can rank patients well while producing probabilities that are systematically wrong, and a clinical workflow that acts on a probability needs calibration assessed and, if necessary, recalibrated locally. Third, the benchmark covers four cancer types in thirteen cohorts, so performance on a different tumour type, on non-neoplastic pathology, or on this institution's scanners and staining is unestablished, and since pretraining corpora are proprietary one cannot even check whether the institution's own site resembles anything in training. What I would propose instead is a prospective local validation on this institution's slides with its own scanners and protocols, reporting predictive values at the operating threshold with the local prevalence, calibration curves, and performance stratified by subgroup; a defined role as triage or enrichment rather than decision, for example prioritising which patients receive a confirmatory molecular test, where a moderate discriminator has genuine value; and retention of the attention heat maps so that a pathologist can inspect which regions drove each prediction, since that is what makes a result reviewable and is also what slide-level models such as TITAN partly sacrifice.

**Grading keywords:** AUROC ~0.71 is modest, and PPV/NPV at threshold and prevalence are what matter clinically, not AUROC (0.75); AUROC is invariant to monotone transformation so calibration is unestablished and needs local assessment (0.75); only four cancer types and unverifiable site overlap given proprietary corpora (0.5); proposes prospective local validation with predictive values, calibration and subgroup stratification (0.5); a triage or enrichment role, and retaining attention heat maps for reviewability (0.5).

</details>

**Q9.** Compare the questions facing pathology and single-cell foundation models.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** They are substantially the same questions, which is why the two literatures are worth reading together. Both pretrain a large model self-supervised on a corpus far larger than any labelled set, then freeze it and attach a light head, so in both the central question is whether the pretrained representation contributes beyond cheaper alternatives, and in both the answer depends on which baselines are reported. In single-cell work the zero-shot evaluation found frozen scGPT and Geneformer embeddings frequently beaten by selecting two thousand highly variable genes, with scVI and Harmony leading on batch metrics and corpus scaling failing to help; the pathology equivalent of that cheap baseline is an ImageNet-pretrained or simple self-supervised encoder, and a benchmark should include one, which is part of why DinoSSLPath appearing among the leaders is informative. Both face unauditable pretraining corpora and therefore unverifiable evaluation leakage, pathology because corpora are proprietary and single-cell because they are large and poorly documented, and both are answered by the same remedy of corpus manifests at study or site level. Both have found that scaling volume disappoints while something else matters more, diversity of sites in pathology and breadth of species or conditions in the single-cell and DNA cases. The instructive difference is that pathology has a clearer notion of what the representation is for, since the downstream tasks are clinically defined and the evaluation uses patient outcomes, whereas single-cell downstream tasks such as cell-type annotation are partly circular, being defined by the same expression data; and pathology has an interpretability mechanism in tile attention that the single-cell models lack an equivalent of. The shared conclusion is that these models are useful components whose marginal contribution over simple baselines remains the open question in both fields.

**Grading keywords:** same structure, self-supervised pretraining then frozen representation with a light head, so the question is marginal value over cheap baselines (0.75); the scFM findings and the pathology analogue of a cheap encoder baseline, with DinoSSLPath as informative (0.75); shared unauditable corpora and leakage, with the same manifest remedy (0.5); both find volume disappoints while diversity or breadth matters (0.5); differences, clearer task definition and outcome-based evaluation in pathology, plus tile attention as interpretability (0.5).

</details>

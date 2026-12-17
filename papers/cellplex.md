# CellPlex: Benchmarking Single-Cell Spatial Proteomics Prediction from H&E

**Paper:** "CellPlex: Benchmarking Single-Cell Spatial Proteomics Prediction from H&E", arXiv 2611.02506 (2026).
**Lecture link:** Histology → molecular, at single-cell resolution. Compare [DeepSpot-M](papers/deepspot-m.md), [PAST](papers/past.md), [H&Enium](papers/henium.md), [mSTAR](papers/mstar.md), [SQUALL](papers/squall.md); and on the proteomics side [VirTues](papers/virtues.md), [spora](papers/spora.md), [SPInfer](papers/spinfer.md).
**Keywords:** virtual staining, H&E to protein, single-cell resolution, benchmark, marker-level evaluation, morphology-molecular mapping, per-marker performance, segmentation dependence, predictability ceiling, rotary position embedding, cohort generalisation

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Task benchmarked** | Predict **single-cell spatial proteomics** — per-cell protein marker levels — **from an H&E image** |
> | **Granularity** | **Single cell**, not spot or slide — so segmentation is in the loop |
> | **Why it exists** | The histology-to-molecular literature reports mostly **aggregate** performance; this asks the question **per marker and per cell** |
> | **Context** | [spora](papers/spora.md) independently found **near-zero correlations for most markers** in H&E→multiplex virtual staining |
> | **The real output** | Not a model but a **map of what is and is not predictable from morphology** |

> **TL;DR.** The promise of histology-to-molecular prediction is enormous — H&E is collected for every patient — and the literature reports encouraging averages. CellPlex asks the harder question: **which markers, in which cells, at what accuracy?** The answer matters more than any model, because an average over markers conceals the likely reality that **a handful are predicted well and most are not**, and knowing *which* is what determines whether the technology is clinically usable.

> **🧭 HOW TO USE THIS.** The page for **per-target evaluation** and for the limits of morphology. Be ready to (i) say why an average over markers is misleading, (ii) predict which markers should be predictable and why, (iii) explain how segmentation error contaminates this specific benchmark, and (iv) state what a ceiling means here.

---

## 0. Why per-marker evaluation changes the conclusion

🧮 **The arithmetic of a misleading average.** Suppose 40 markers are predicted, 5 of them at correlation 0.7 and 35 at 0.05. The mean is about 0.13 — but reported as "mean correlation across markers", and compared against another method's 0.11, it suggests a modest difference in a uniformly hard task. **The truth is a bimodal distribution: some markers are strongly predictable and most are not at all**, and that is an entirely different scientific statement with entirely different practical consequences.

| What the average implies | What per-marker reporting reveals |
|---|---|
| The task is uniformly hard; incremental progress expected | The task is **two tasks**: an easy one and an impossible one |
| Better models will raise the mean | Better models may only raise the already-predictable markers |
| The method is not yet usable | The method **is usable, for a specific named marker list** |

⚖️ **The last row is the practically important one.** A clinician does not need all 40 markers; they need **one** — the one that decides treatment. **A method that predicts that marker at 0.7 is valuable even if it fails on 35 others**, and a method evaluated only on averages cannot tell you whether it does.

---

## 1. Which markers should be predictable, and why

🧮 **The mechanism that makes any of this work.** Morphology is a **downstream physical consequence** of molecular state: nuclear size and shape, chromatin texture, cytoplasmic volume and tissue architecture all reflect what cells are doing. So a protein is predictable from H&E **to the extent that it influences, or co-varies with, something visible.**

**That yields a testable ordering, which is the most useful thing to be able to state:**

| Marker class | Expected predictability | Why |
|---|---|---|
| **Lineage markers** of morphologically distinct cell types (e.g. immune vs epithelial vs stromal) | **High** | A pathologist can already identify these cell types by eye, so the information is demonstrably in the image |
| **Proliferation markers** | **Moderate–high** | Mitotic figures and nuclear changes are visible |
| **Structural / cytoskeletal** | **Moderate** | Directly shape the cell |
| **Signalling and activation state** (phospho-markers) | **Low** | Post-translational, no committed morphological correlate |
| **Therapeutic targets** whose expression is heterogeneous within a type | **Low — and this is the painful one** | Precisely the markers of clinical interest, and precisely the ones with no reason to be morphologically visible |

⚖️ **So the expected finding is that predictability is inversely related to clinical value**, because what we can predict is what a pathologist could already see, and what we want is what they cannot. **A per-marker benchmark either confirms this or refutes it, and either outcome is informative** — which is exactly why aggregate reporting has held the field back.

---

## 2. What contaminates this benchmark specifically

🧮 **Segmentation is in the loop, twice.** Evaluating at single-cell resolution requires cells in both modalities:

1. The **H&E** must be segmented to know which cell to predict for.
2. The **multiplex image** must be segmented to know the ground-truth marker level per cell.
3. The two segmentations must be **registered** to each other.

**Each step introduces error, and the errors interact.** A ground-truth marker value from a merged or spillover-contaminated mask is wrong ([the segmentation challenge](papers/cell-segmentation.md)), so a model can be penalised for predicting correctly, or rewarded for reproducing a segmentation artefact. **This means the measured ceiling is not the biological ceiling** — it is bounded by segmentation and registration quality, which in dense tissue can be poor ([SPInfer](papers/spinfer.md)).

⚖️ **The consequence for interpretation.** A reported per-marker correlation of 0.3 is consistent with **two very different worlds**: morphology genuinely predicts that marker weakly, or morphology predicts it well and the ground truth is noisy. **Distinguishing them requires a measured ceiling** — the agreement between replicate stains, or between two segmentations of the same image — and performance should be reported as a **fraction of that ceiling**, exactly as the perturbation-prediction literature now argues for split-half reproducibility ([Systema](papers/systema.md)).

---

## 3. What a good result would look like

| Reported | Why it matters |
|---|---|
| **Per-marker correlation**, ranked | The actual deliverable |
| **Per-marker ceiling** from replicate stains or duplicate segmentation | Makes each number interpretable |
| **Performance as a fraction of ceiling** | Separates model failure from measurement noise |
| **Stratified by cell type** | A marker may be predictable in epithelium and not in stroma |
| **Held-out cohort and technology** | Multiplex platforms differ; so do institutions |
| **A morphology-blind baseline** (predict the cell type's mean marker level) | **The critical control** — if predicting the type's average matches the model, the model has learned cell typing, not marker prediction |

🧮 **The morphology-blind baseline is the single most important control here**, and it is the exact analogue of the mean-predictor baseline in perturbation prediction and the expression-only baseline in spatial transcriptomics. **If a model's per-cell prediction is no better than "identify the cell type, output that type's mean level for this marker", then it has not predicted marker expression at all** — it has done cell typing from H&E, which is a solved and much easier problem. **The informative quantity is the within-cell-type variance explained.**

---

## Limitations

- **Segmentation and registration bound the measured ceiling** in both modalities.
- **Antibody artefacts** in the ground truth (specificity, fixation, batch) are inherited as label noise.
- **Panel dependence**: the marker list is whatever the cohorts measured, so the conclusion about predictability is restricted to those markers.
- **Cohort and institution confounding** applies as in all pathology work.
- **A benchmark cannot say what is possible**, only what current methods achieve on this data.
- **Not peer reviewed** at the time of writing.

---

## Understanding questions

**Q1.** Why is an average over markers misleading?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because it conceals a bimodal distribution and converts two different scientific claims into one uninformative number. Suppose forty markers are predicted, five at a correlation of about zero point seven and thirty-five at about zero point zero five; the mean is roughly zero point one three, which reported as mean correlation across markers suggests a uniformly difficult task on which incremental progress might be expected. The truth in that scenario is that the task is really two tasks, one easy and one essentially impossible, and the practical consequences differ entirely. Under the average reading, a method appears not yet usable and better models should raise the mean; under the per-marker reading, the method is already usable for a specific named list of markers, while better models may only improve the markers that were already predictable and never touch the rest. The last point is the practically decisive one, because a clinician does not need all forty markers, they need the one that determines treatment, so a method predicting that marker well is valuable even if it fails on everything else, and a method evaluated only on averages cannot tell them whether it does. The same argument explains why a benchmark finding near-zero correlations for most markers in histology-to-multiplex prediction is more informative than a modest positive average: it identifies the shape of the problem rather than its central tendency, and the shape is what determines whether and how the technology can be deployed.

**Key points:** averages hide bimodality, with the worked example of five strong and thirty-five near-zero markers giving a mean near 0.13; the average implies uniform difficulty and incremental progress, while per-marker reporting shows two distinct tasks; practical consequences differ, since usability is per marker and better models may only improve already-predictable ones; clinicians need one decisive marker, so per-marker reporting is what tells them if the method helps; shape rather than central tendency determines deployability.

</details>

**Q2.** Which markers should be predictable from H&E, and why?

<details>
<summary>Show answer & key points</summary>

**Answer.** Predictability should track how much a protein influences or co-varies with something visible, because morphology is a downstream physical consequence of molecular state: nuclear size and shape, chromatin texture, cytoplasmic volume and tissue architecture all reflect cellular activity. That yields a testable ordering. Lineage markers distinguishing morphologically distinct cell types, such as immune versus epithelial versus stromal, should be predicted best, because a pathologist already identifies those cell types by eye, which demonstrates that the information is present in the image. Proliferation markers should be moderately to highly predictable, since mitotic figures and associated nuclear changes are visible. Structural and cytoskeletal proteins should be moderately predictable because they directly shape the cell. Signalling and activation markers, particularly phospho-specific ones, should be poorly predictable, because phosphorylation is post-translational and has no committed morphological correlate, so two cells identical in appearance can differ in activation state. And therapeutic targets whose expression is heterogeneous within a cell type should be poorly predictable, which is the painful case because those are precisely the markers of clinical interest. The expected overall finding is therefore that predictability is inversely related to clinical value, since what can be predicted is largely what a pathologist could already see while what is wanted is what they cannot. A per-marker benchmark either confirms or refutes this ordering, and either outcome is informative, which is exactly why aggregate reporting has impeded the field.

**Key points:** the mechanism is that morphology is a physical consequence of molecular state, so predictability tracks visible influence or co-variation; gives the ordering with reasons, lineage markers highest since pathologists already see those types, proliferation via mitotic figures, structural proteins shaping the cell, phospho-markers lowest as post-translational with no morphological commitment, heterogeneous therapeutic targets also low; the expected inverse relation between predictability and clinical value; either confirmation or refutation is informative.

</details>

**Q3.** How does segmentation contaminate this benchmark?

<details>
<summary>Show answer & key points</summary>

**Answer.** It enters three times and the errors compound. Evaluating at single-cell resolution requires segmenting the histology image to know which cell a prediction is for, segmenting the multiplex image to obtain the ground-truth marker level for that cell, and registering the two segmentations so that predictions and labels refer to the same physical cell. Each step introduces error. A ground-truth marker value computed from a merged mask mixes two cells, from a split mask captures part of one, and from a spillover-contaminated mask includes signal from neighbours, so the label itself is wrong; a model can therefore be penalised for predicting the true value and rewarded for reproducing a segmentation artefact. Registration error adds a further mismatch in which a prediction for one cell is compared against the label of an adjacent one, which behaves like label noise concentrated at boundaries. The consequence for interpretation is that the measured ceiling is not the biological ceiling but is bounded by segmentation and registration quality, which in dense tissue can be poor, with measured segmentation performance in difficult tissue as low as a third before domain adaptation. A reported per-marker correlation of about zero point three is therefore consistent with two very different worlds: morphology genuinely predicts that marker weakly, or morphology predicts it well while the ground truth is noisy. Distinguishing them requires measuring the ceiling, by the agreement between replicate stains or between two independent segmentations of the same image, and reporting performance as a fraction of it.

**Key points:** three entry points, segmenting H&E, segmenting the multiplex for labels, and registering the two; merges, splits and spillover corrupt the label so models are penalised for correctness and rewarded for artefact; registration error acts as boundary-concentrated label noise; the measured ceiling is bounded by segmentation and registration, poor in dense tissue; a mid-range correlation is ambiguous between weak biology and noisy labels; resolve by measuring the ceiling from replicate stains or duplicate segmentations and reporting fractions of it.

</details>

**Q4.** What is the morphology-blind baseline and why is it the critical control?

<details>
<summary>Show answer & key points</summary>

**Answer.** It is a predictor that identifies the cell's type and outputs that type's mean level for the marker in question, using no morphological information about the individual cell beyond what is needed for typing. It is critical because it separates the two things a model might be doing. Marker levels vary enormously between cell types, so most of the variance in a per-cell marker measurement across a tissue is explained by which type the cell is; a model that learns to recognise cell types from histology and then emits typical levels will therefore achieve a respectable correlation while having predicted nothing about marker expression as such. Cell typing from H&E is a comparatively solved and much easier problem, so a result matching this baseline demonstrates only that the model does cell typing. The informative quantity is consequently the within-cell-type variance explained, meaning whether the model can tell a high-expressing from a low-expressing cell of the same type, which is what would be needed for the clinically interesting case of a heterogeneous therapeutic target. This control is the exact analogue of the mean-predictor baseline in perturbation prediction, where a model emitting the average perturbed profile scores well while carrying no perturbation-specific information, and of the expression-only baseline in spatial transcriptomics, where cell type mediates the apparent spatial signal. In all three the dominant axis of variation is captured trivially, and only the residual demonstrates the claimed capability, which is why reporting the baseline alongside every result is the single change that would make these literatures interpretable.

**Key points:** it types the cell and emits that type's mean marker level, using no individual morphology beyond typing; most per-cell marker variance is between types, so recognising types yields respectable correlations without predicting expression; H&E cell typing is comparatively solved and much easier; the informative quantity is within-type variance explained, needed for heterogeneous therapeutic targets; the exact analogue of mean-predictor and expression-only baselines, where dominant variation is captured trivially and only the residual demonstrates the claim.

</details>

**Q5.** What does a ceiling mean here and how would you measure it?

<details>
<summary>Show answer & key points</summary>

**Answer.** A ceiling is the best performance any model could achieve given how noisy the labels are, so it converts an uninterpretable absolute correlation into a fraction of the achievable. Here the labels are per-cell marker levels derived from a multiplex image, and they carry at least three sources of noise: antibody-related variation including specificity, fixation effects and batch, which differ between cohorts; segmentation error, which assigns the wrong pixels to a cell; and registration error between the two modalities. Each bounds how well any predictor could do. Two measurements estimate it. Replicate staining of the same tissue for the same marker gives the agreement between two independent measurements of the same quantity, which bounds the reproducibility of the label itself. Independently segmenting the same multiplex image twice, whether by two methods or two annotators, and computing the agreement between the resulting per-cell levels isolates the segmentation contribution specifically. Reporting both, per marker, would let a reader attribute a low correlation to weak biology, noisy antibodies or poor segmentation rather than leaving it ambiguous, and performance should then be presented as a fraction of the ceiling, exactly as the perturbation-prediction literature now argues using split-half reproducibility. The practical importance is that a marker with a low ceiling should be excluded from conclusions about predictability altogether, since nothing can be learned about it from this data, whereas a marker with a high ceiling and low performance is a genuine modelling failure and a target for improvement. Without ceilings the two are indistinguishable and the benchmark cannot direct effort.

**Key points:** a ceiling is the achievable maximum given label noise, converting absolutes into fractions; label noise sources are antibody specificity, fixation and batch, segmentation error, and registration error; estimate by replicate staining for label reproducibility and by duplicate independent segmentation to isolate the segmentation contribution; report both per marker so low correlations can be attributed; present performance as a fraction of ceiling as in split-half reproducibility; low-ceiling markers should be excluded while high-ceiling low-performance markers are genuine targets.

</details>

**Q6.** spora found near-zero H&E-to-multiplex correlations. How does CellPlex relate?

<details>
<summary>Show answer & key points</summary>

**Answer.** They address the same question from complementary directions and together are more informative than either alone. The spatial proteomics platform benchmark evaluated virtual staining from histology as one task among many and found near-zero correlations for most markers, which is a striking negative result but arrives without the per-marker detail needed to interpret it, since it does not say which markers failed or whether any succeeded. A benchmark dedicated to the task, operating at single-cell resolution and reporting per marker, supplies exactly that detail and therefore turns a negative aggregate into a map of what is and is not predictable. The combination matters because three readings of the negative result compete: that protein abundance is genuinely less morphologically determined than transcript abundance, which is plausible given translation and degradation; that the particular models evaluated were weak; or that the evaluation was harsher than those used in the histology-to-expression literature, where results are often reported on favourable subsets. Per-marker reporting with measured ceilings distinguishes these, because a bimodal distribution with high performance on lineage markers and near-zero on signalling markers supports the first reading, uniformly low performance against high ceilings supports the second, and performance that rises sharply when restricted to commonly reported markers supports the third. The shared conclusion the two papers point toward is that the histology-to-molecular field should report per-target performance against ceilings rather than averages, which is the same methodological correction that benchmarking has forced on perturbation prediction and multi-omics survival.

**Key points:** the platform benchmark gives a striking negative aggregate without per-marker detail; a dedicated single-cell per-marker benchmark supplies the detail, converting a negative into a map; three competing readings, genuinely weaker determination, weak models, or harsher evaluation than favourable-subset reporting; per-marker results with ceilings distinguish them via the specific patterns each predicts; the shared conclusion that per-target reporting against ceilings should replace averages, paralleling other benchmark corrections.

</details>

**Q7.** Why does single-cell resolution make this harder than spot-level prediction?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because averaging helps the predictor and single-cell resolution removes that help, while simultaneously introducing segmentation into the evaluation. At spot level a prediction covers several cells, so the target is an average over them, and averages are both less noisy and more strongly determined by composition, which morphology reveals well: a spot containing mostly stroma will have a stromal-looking profile, and predicting composition from the image is close to what a pathologist does. At single-cell resolution the target is one cell's marker level, which is noisier, since it derives from fewer molecules and is more affected by segmentation error, and it is no longer explicable by composition because there is only one cell. What remains to be predicted is therefore the harder, more interesting quantity, namely the cell-intrinsic level given its type. This is why the morphology-blind baseline matters so much at this resolution: the composition-driven signal that carries spot-level performance has been removed, so a model must demonstrate within-type discrimination to show anything. The additional cost is that both modalities must now be segmented and registered, which bounds the achievable ceiling and introduces label noise concentrated at cell boundaries. The honest framing is that single-cell evaluation is harder both because the task is genuinely harder and because the measurement of the task is noisier, and separating those two contributions requires the ceiling measurements described earlier; a drop in performance from spot to single-cell resolution should not be attributed to the task without first checking how much of it is label noise.

**Key points:** spot-level targets are averages over several cells, which are less noisy and strongly determined by composition that morphology reveals; single-cell targets are noisier, derived from fewer molecules and sensitive to segmentation, and composition no longer explains them; what remains is cell-intrinsic level given type, the harder quantity, which is why the morphology-blind baseline is decisive; segmentation and registration of both modalities bound the ceiling and add boundary-concentrated label noise; separate genuine difficulty from measurement noise before attributing the drop.

</details>

**Q8.** What would make virtual staining from H&E clinically usable?

<details>
<summary>Show answer & key points</summary>

**Answer.** A named, validated list of markers predicted above a stated accuracy threshold, with calibrated uncertainty, validated prospectively against real stains in the intended population. The deliverable is not a model that predicts all markers moderately but a method that predicts specific markers reliably enough to inform a specific decision, so the first requirement is per-marker performance against measured ceilings with explicit thresholds tied to clinical use, since the accuracy needed to triage which stains to order is far lower than that needed to replace a stain. The second is calibrated uncertainty per cell and per slide, because a clinician must know when the prediction is unreliable, and a model that is confidently wrong on the cases that differ from its training distribution is more dangerous than one that abstains. The third is validation that matches deployment, meaning prospective evaluation on an independent cohort from different institutions with site-stratified reporting, given that submitting site is both predictable from an H&E image and correlated with patient population. The fourth is a defined fallback, since the honest deployment is triage rather than replacement: predicting which stains to order conserves tissue and time without the method ever being the final word, which is the use that the expected accuracy profile actually supports. Finally, the comparison must be against current practice rather than against zero, reporting whether the method changes decisions and improves outcomes relative to what clinicians do now, since a prediction that merely recapitulates what a pathologist already infers from morphology adds no value regardless of its correlation.

**Key points:** a named validated marker list above stated thresholds tied to specific decisions, since triage and replacement need different accuracy; calibrated per-cell and per-slide uncertainty, as confident errors off-distribution are the danger; prospective multi-institution validation with site stratification given site predictability and outcome correlation; triage rather than replacement as the honest deployment matching the expected accuracy profile; comparison against current practice and decision impact, since recapitulating a pathologist's inference adds nothing.

</details>

**Q9.** Design the definitive version of this benchmark.

<details>
<summary>Show answer & key points</summary>

**Answer.** It would report structure rather than a ranking and would measure its own limits. Every result per marker, ranked, with a measured ceiling for each obtained from replicate stains and from duplicate independent segmentations, and performance expressed as a fraction of that ceiling so a low number can be attributed to weak biology, noisy antibodies or poor segmentation. A morphology-blind baseline on every marker, predicting the cell type's mean level, with the headline quantity being within-cell-type variance explained rather than overall correlation, since that is what distinguishes marker prediction from cell typing. Stratification by cell type, since a marker may be predictable in epithelium and not in stroma, and by tissue region, since dense regions have worse segmentation. Held-out cohorts, institutions and multiplex technologies, with site-stratified reporting and both random-split and held-out-site numbers, given the confounding structure that histology carries. Explicit reporting of the segmentation method and its accuracy in these tissues, since the evaluation inherits it, ideally with results recomputed under two segmentations so that sensitivity is visible. And a deliberate analysis of the predictability ordering against the hypothesis that morphologically consequential markers are predictable and post-translational ones are not, since confirming or refuting that ordering is the scientific question underneath the engineering one. The outcome I would want is not a leaderboard but a table of markers with ceilings, achieved fractions and within-type performance, because that table tells a clinician what is usable and tells a method developer where headroom actually exists.

**Key points:** per-marker ranked results with ceilings from replicate stains and duplicate segmentations, reported as fractions; morphology-blind baselines everywhere with within-type variance explained as the headline; stratify by cell type and tissue density; held-out cohorts, institutions and technologies with site-stratified dual reporting; disclose segmentation method and accuracy and recompute under two segmentations for sensitivity; test the predictability ordering against the morphological-consequence hypothesis; the deliverable is a marker table with ceilings and within-type performance, not a leaderboard.

</details>

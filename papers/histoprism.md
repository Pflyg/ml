# HistoPrism: Decomposing What a Pathology Foundation Model Encodes

**Paper:** HistoPrism (ICLR 2026, arXiv 2601.21560) — an analysis of what pathology foundation-model embeddings actually contain, decomposing them into biological signal and confounding technical/site structure. Check the paper for the exact decomposition method, model list and cohorts before quoting figures.
**Lecture link:** Histology block. Read with [pathology foundation models](papers/pathology-foundation-models.md), [mSTAR](papers/mstar.md), [GRASS-MIL](papers/grass-mil.md), [H&Enium](papers/henium.md), [PAST](papers/past.md) and [SQUALL](papers/squall.md).
**Keywords:** pathology foundation model, whole-slide image, embedding decomposition, batch effect, site signature, scanner effect, stain variation, confounding, shortcut learning, site-stratified evaluation, TCGA site leakage, linear probe, interpretability of representations, external validation

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Input** | Embeddings from existing **pathology foundation models** on tile or slide level, plus cohort metadata (submitting site, scanner, stain batch, diagnosis, outcome) |
> | **Method** | **Decompose** the embedding: how much variance is explained by biology versus by acquisition-site and technical factors |
> | **Output** | A quantitative account of the embedding's content, and site-stratified performance estimates that correct optimistic benchmarks |
> | **Headline finding** | A substantial share of what these embeddings encode is **site and scanner identity**, which is correlated with outcome in multi-site cohorts, so reported performance is partly site prediction |

> **TL;DR.** Pathology foundation models are evaluated on cohorts assembled from many hospitals. Each hospital has its own scanner, staining protocol, fixation practice and **patient population**, so site identity is predictable from the image *and* correlated with the clinical label. A model can therefore score well by recognising **which hospital the slide came from**. HistoPrism measures how much of the embedding is this, and shows that site-stratified evaluation changes the picture. **This is the pathology version of batch effect, and it is worse, because site is confounded with outcome rather than merely with technical noise.**

> **🧭 EXAM USE.** The canonical **confounding and shortcut-learning** page. Be ready to (i) explain why site identity is both predictable and prognostic, (ii) state exactly how site leakage inflates a benchmark, (iii) design a site-stratified evaluation, and (iv) generalise the argument to other modalities in the course.

---

## 0. The problem, in plain terms

🧮 **Why site identity is visible in the image.** Every step of slide production varies between institutions: fixation time, section thickness, haematoxylin and eosin lot and dilution, staining machine, coverslipping, and the scanner's optics and colour profile. The result is that slides from one hospital share a **colour and texture signature** so distinctive that a simple classifier can identify the source institution from a tile with high accuracy — a result established well before foundation models.

🧮 **Why site identity also predicts the label — and this is the part that makes it serious.** Hospitals differ in their patients: referral patterns, catchment demographics, stage at presentation, treatment protocols and follow-up. So the outcome distribution differs between sites. In a multi-site cohort, **site is correlated with both the input appearance and the clinical label**, which is the textbook structure of a confounder.

⚖️ **The consequence, stated precisely.**

| Situation | What a model can do | What a benchmark reports |
|---|---|---|
| Train and test both contain all sites | Learn site signature → predict site → predict site's base rate for the label | High accuracy, attributed to "learning tumour morphology" |
| Test is a **held-out site** | Site signature is useless or misleading | Much lower accuracy — the honest number |

**So the random split, which is standard, is the problem.** A random patient-level split keeps every site in both train and test, which is sufficient for site leakage even though no patient appears twice. **Patient-level splitting is not enough; site-level splitting is required**, and this is the single most important methodological point on the page.

---

## 1. What the decomposition shows

🧮 **The approach in principle.** Given embeddings and metadata, ask how much of the embedding's variance is predictable from each factor — site, scanner, stain batch, diagnosis, grade, outcome — and how much of the apparent biological signal survives once site is accounted for. The informative quantities are:

- **How accurately site can be predicted from the embedding** (high → strong signature).
- **How much label accuracy drops under site-stratified evaluation** (large drop → the benchmark was measuring site).
- **Whether the biological signal is still present after conditioning on site** — because a model can encode both, and the question is how much of each.

⚖️ **The nuance that separates a good answer from a crude one.** Site signature being present is **not itself a failure**. An embedding can encode site and biology simultaneously, and a downstream model can be trained to use only the biological part. The failure is **evaluating without controlling for it**, which makes the reported number uninterpretable. **The claim is about benchmarks, not about the models being useless** — a distinction worth making explicitly, because the crude reading ("foundation models just learn scanners") overstates the finding.

---

## 2. Why scale does not fix it

🧮 **The argument.** More data and more parameters help a model learn whatever predicts the training objective. If site signature predicts the objective in the training distribution, **a larger model learns it better**, not less. Shortcut learning is not a capacity problem; it is a specification problem, and scaling an under-specified objective increases shortcut reliance rather than reducing it.

⚖️ **What does help:**

| Intervention | Mechanism | Limitation |
|---|---|---|
| **Stain normalisation / augmentation** | Removes or randomises the colour signature | Texture and sharpness signatures survive colour normalisation |
| **Domain-adversarial training** | Explicitly penalises site-predictive directions | Can remove biology correlated with site; risks under-fitting real signal |
| **Site-stratified evaluation** | Does not remove the shortcut but **reveals** it | Diagnostic rather than remedy; costs statistical power |
| **External validation** | A different cohort entirely | The gold standard; expensive and often unavailable |
| **Multi-site training with many sites** | Makes site signature less useful as a shortcut, since it no longer maps to a single base rate | Requires genuinely many sites, not a few |

**The honest ordering: external validation on an independent cohort is the only thing that settles the question**; everything else is mitigation or diagnosis.

---

## 3. How this generalises across the course

The identical structure appears repeatedly, and recognising it is worth marks:

- **scRNA-seq batch effects** — donor and processing batch correlate with condition in case/control designs, so an "integration" that preserves condition may be preserving batch.
- **Perturbation screens** — plate, day and passage effects rival treatment effects ([Tahoe-x1](papers/tahoe-x1.md)).
- **Regulatory genomics** — [cCRE](papers/encode-ccres.md) biosample coverage bias propagates into every model using the registry as a vocabulary.
- **Survival models** — [SurvBoard](papers/survboard.md)-style benchmarks found simple clinical variables competitive with multi-omics, for structurally similar reasons: the easy signal is in the metadata, not the measurement.

⚖️ **The general principle to state in an exam.** **Whenever a technical variable is correlated with the label, performance measured without stratifying on it is uninterpretable** — and the fix is always the same shape: split on the confounder, or validate externally.

---

## Limitations

- **Decomposition depends on recorded metadata.** Unrecorded technical variation — a scanner replaced mid-cohort, a reagent lot change — cannot be quantified and will be misattributed.
- **Site and biology are not cleanly separable** when site genuinely determines patient population; removing all site-predictive directions may remove real prognostic biology.
- **Site-stratified evaluation reduces power**, since each fold tests on fewer, correlated patients, so wide confidence intervals can be misread as a null result.
- **The analysis is of embeddings, not of what a tuned downstream model would use**, so the practical impact depends on the downstream training protocol.
- **Cohort-specific.** TCGA's site structure is unusually well documented; other cohorts may be worse and less analysable.

---

## Exam-style questions

**Q1.** Why is site identity both predictable from the image and correlated with outcome?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It is predictable because every step of slide production varies between institutions: fixation time and reagent, section thickness, haematoxylin and eosin lot and dilution, the staining machine and its protocol, coverslipping, and the scanner's optics, illumination and colour profile. These combine into a colour and texture signature so distinctive that a simple classifier can identify the submitting institution from a single tile with high accuracy, a result established well before foundation models existed. It is correlated with outcome because hospitals differ in their patients rather than only in their equipment: referral patterns, catchment demographics, stage at presentation, treatment protocols and completeness of follow-up all differ between institutions, so the distribution of clinical labels differs between sites. The conjunction of these two facts is exactly the structure of a confounder, since site is associated with the input appearance and with the label while not being the biological mechanism of interest. The consequence is that a model can achieve high measured accuracy by learning the site signature, inferring the site, and predicting that site's base rate for the label, without encoding anything about tumour morphology, and a benchmark will attribute this to morphology because nothing in the evaluation distinguishes the two routes. The severity relative to ordinary batch effect is worth stating: a technical batch effect uncorrelated with the label merely adds noise and reduces measured performance, whereas a batch effect correlated with the label inflates it, so this is the worse of the two situations and is the one present here.

**Grading keywords:** names the production and scanning variables producing a site signature (0.75); notes tiles alone suffice for site identification, predating foundation models (0.5); hospitals differ in patients, referral, demographics, stage, treatment, follow-up (0.75); identifies the confounder structure, associated with both input and label (0.75); contrasts label-correlated with label-independent batch effect, inflation versus noise (0.5).

</details>

**Q2.** Why is a patient-level random split insufficient?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because it prevents one kind of leakage and not the one that matters here. A patient-level split ensures no patient's slides appear in both training and test, which blocks memorisation of individual patients, but it keeps every submitting site in both partitions. A model can therefore learn each site's signature from the training patients of that site and apply it to the test patients of the same site, inferring the site and predicting its base rate for the label. No patient is reused, yet the shortcut is fully available, so the split satisfies its stated purpose while leaving the actual confounder intact. The correct design is to split on site, holding out all patients from one or more institutions, so that at test time the site signature is either useless, because it was never seen, or actively misleading, because the held-out site's base rate differs from the training sites'. The difference between the two protocols is typically large, and the gap is itself the informative quantity, since it estimates how much of the reported performance was site prediction. Two refinements complete the answer. Reporting both numbers rather than only the stratified one lets readers see the magnitude of the effect rather than only the corrected value. And where site counts are small, leave-one-site-out cross-validation uses the available sites efficiently, though it reduces statistical power per fold because each test set is smaller and its patients are correlated through shared processing, which means wide confidence intervals must not be misread as evidence of no effect.

**Grading keywords:** patient-level splitting blocks patient memorisation but keeps sites in both partitions (0.75); the shortcut remains fully available without any patient reuse (0.75); site-level splitting makes the signature useless or misleading (0.5); the gap between protocols quantifies the site contribution and both should be reported (0.75); leave-one-site-out with the power caveat (0.5).

</details>

**Q3.** Why does scaling the model not fix shortcut learning?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because shortcut learning is a specification problem rather than a capacity problem. A model learns whatever predicts its training objective in its training distribution, and if the site signature predicts that objective then more parameters and more data let the model learn the signature better rather than discouraging it. Scaling an under-specified objective therefore increases reliance on the shortcut, since the shortcut becomes more reliably exploitable as the model's ability to detect it improves. There is a further reason specific to this setting: a larger model trained with self-supervision on slides will represent whatever varies systematically across the corpus, and acquisition site is among the largest and most systematic sources of variation, so a better representation of the data is in part a better representation of the sites. What does help is changing the specification or the evaluation rather than the capacity. Stain normalisation and colour augmentation remove or randomise the colour component of the signature, though texture and sharpness components survive them. Domain-adversarial training penalises site-predictive directions explicitly, at the risk of also removing prognostic biology that genuinely correlates with site. Training across genuinely many sites makes the signature less useful, because it no longer maps onto a single base rate. Site-stratified evaluation does not remove the shortcut but reveals it, making it a diagnostic rather than a remedy. And external validation on an independent cohort is the only measure that settles the question, since it tests the model where no training-site structure exists at all; everything else is mitigation or diagnosis.

**Grading keywords:** shortcut learning is specification not capacity, so scale improves shortcut exploitation (0.75); self-supervision represents systematic corpus variation, which includes site (0.5); normalisation and augmentation help on colour but not texture or sharpness (0.5); adversarial training risks removing correlated biology (0.5); many sites dilute the shortcut; stratified evaluation diagnoses; external validation settles (0.75).

</details>

**Q4.** Site signature is present in the embedding. Is that a failure?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Not in itself, and distinguishing this carefully is what separates a good answer from the crude reading that foundation models merely learn scanners. An embedding can encode site and biology simultaneously, since it is a high-dimensional representation with room for both, and a downstream model trained appropriately can use the biological directions while ignoring the site-predictive ones. The presence of site information therefore does not make the representation useless, and it may even be desirable to retain it, since a downstream user who knows the site can condition on it deliberately. The failure is evaluating without controlling for it: if a benchmark trains and tests across the same sites with a random split, the reported number conflates biology and site prediction and is uninterpretable regardless of which the model actually used. So the finding is about benchmarks rather than about model quality, and the correct response is to change the evaluation rather than to discard the models. Two consequences follow for practice. First, the useful summary of an embedding is not a single accuracy but a pair of numbers, performance under random and under site-stratified splits, whose gap quantifies the shortcut's contribution. Second, the quantity worth measuring about the representation itself is whether biological signal survives conditioning on site, because an embedding that predicts diagnosis well only through site is genuinely deficient, whereas one that predicts it within sites as well as across them is encoding biology. The crude claim overstates the finding; the precise claim is that uncontrolled evaluation on multi-site cohorts cannot support the conclusions drawn from it.

**Grading keywords:** site presence is not itself failure, since an embedding can carry both and downstream models can select (0.75); retaining site may even be desirable for deliberate conditioning (0.25); the failure is uncontrolled evaluation, which conflates the two routes (0.75); the finding concerns benchmarks not model quality, so fix the evaluation (0.5); the paired-number summary and within-site prediction as the representation-level test (0.75).

</details>

**Q5.** Design a site-stratified evaluation.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** I would hold out entire institutions rather than patients, using leave-one-site-out or leave-several-sites-out cross-validation so that every site serves as a test set once, and report performance per held-out site rather than only pooled, since variation across sites is informative and a pooled average can hide that the model fails badly on one institution. Alongside the stratified number I would report the conventional patient-level random-split number, because the gap between them is the estimate of how much performance was site prediction and is the single most useful statistic the analysis produces. I would additionally report how accurately the site itself can be predicted from the embedding, as a direct measure of signature strength, and the label accuracy achieved within single sites, which tests whether biological signal exists independently of between-site variation. Confidence intervals must accompany every number, because each held-out site provides fewer and mutually correlated patients, so the stratified estimates are noisier and a wide interval should not be read as evidence of no effect. Preprocessing must be fitted on training sites only, including any stain normalisation parameters, since fitting normalisation across all sites leaks test-site colour statistics into training. Finally, where possible, the design should culminate in external validation on a cohort from different institutions entirely, with its own labelling and follow-up conventions, since that is the only test in which no training-site structure can be exploited; the stratified cross-validation is the best available substitute when such a cohort does not exist, and the two should not be conflated, since held-out sites within one consortium still share protocols and labelling practice.

**Grading keywords:** hold out institutions with leave-one-site-out, reporting per-site as well as pooled (0.75); report the random-split number too, since the gap is the key statistic (0.75); site-prediction accuracy and within-site label accuracy as additional measures (0.5); confidence intervals, with correlated small test sets and the wide-interval caution (0.5); normalisation fitted on training sites only to avoid colour leakage, and external validation as the endpoint (0.75).

</details>

**Q6.** How does this argument generalise to other parts of the course?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The structure recurs wherever a technical variable correlates with the label. In single-cell RNA sequencing, donor and processing batch frequently correlate with condition in case-control designs, because cases and controls are often collected, processed or sequenced separately, so an integration method that preserves condition-associated variation may be preserving batch, and a classifier distinguishing disease from health may be distinguishing collection day. In perturbation screening, plate, day and passage effects can rival treatment effects in magnitude, so an embedding that appears to organise by treatment may partly organise by plate, which is why checking whether non-targeting control cells from different plates separate is a necessary diagnostic. In regulatory genomics the same logic appears as coverage bias rather than batch: the candidate regulatory element registry is biased toward easily obtained biosamples, so elements active only in hard-to-study cell types are absent, and that bias propagates into every model using the registry as a vocabulary, systematically hiding exactly the cell types where disease variants often act. In survival modelling, benchmarks have found simple clinical variables competitive with elaborate multi-omics models, which has the same shape: the easy signal lives in the metadata rather than in the measurement, and a model not forced to beat the metadata baseline appears to extract molecular signal it has not extracted. The general principle to state is that whenever a technical or administrative variable is correlated with the label, performance measured without stratifying on it is uninterpretable, and the remedy always has the same shape: split on the confounder, or validate on an external cohort where its structure does not hold.

**Grading keywords:** scRNA batch correlated with condition in case-control designs, so integration may preserve batch (0.75); plate, day and passage in screens, with the control-separation diagnostic (0.75); cCRE coverage bias propagating into vocabularies and hiding disease-relevant cell types (0.75); survival benchmarks where clinical baselines compete, signal in metadata (0.5); states the general principle and the two-shaped remedy (0.5).

</details>

**Q7.** What are the limits of the decomposition itself?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** It can only attribute variance to factors that were recorded. Unrecorded technical variation, such as a scanner replaced partway through a cohort, a reagent lot change, or a shift in staining protocol, is invisible to the analysis and its variance will be misattributed, either to biology if it happens to correlate with diagnosis or to residual noise, so the quantified site contribution is a lower bound on total technical contribution. A second limit is that site and biology are not cleanly separable when site genuinely determines patient population: if one institution treats more advanced disease, then the morphology of its slides differs for real biological reasons as well as technical ones, and any procedure that removes site-predictive directions will remove some genuine prognostic signal along with the artefact, so the corrected estimate may be conservative in a way that is hard to quantify. A third is statistical: site-stratified estimates are based on fewer and correlated patients per fold, so their confidence intervals are wide, and a reduced point estimate with a wide interval is weaker evidence than it appears. A fourth is that the analysis examines embeddings rather than the behaviour of a tuned downstream model, which may be trained in ways that reduce or increase reliance on the shortcut, so the practical impact depends on the downstream protocol and cannot be read directly off the decomposition. A fifth is cohort specificity: the cohorts with well-documented site metadata, which make this analysis possible at all, are not necessarily representative, and cohorts with worse documentation may be more confounded while being less analysable.

**Grading keywords:** only recorded factors can be attributed, so unrecorded variation is misattributed and the estimate is a lower bound (0.75); site and biology are genuinely entangled when site determines patient population, so correction may remove real signal (0.75); stratified estimates are low-powered with wide intervals (0.5); embeddings are not tuned downstream models, so impact is protocol-dependent (0.5); cohort specificity, well-documented cohorts may not be representative (0.5).

</details>

**Q8.** A model performs well on external validation. What is still unestablished?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** External validation rules out the specific shortcut of training-site signature but leaves several things open. First, the external cohort has its own site structure, so if it comprises several institutions and was evaluated with a random split, the same confounding can recur within it; external validation must itself be site-stratified or single-site to be clean. Second, it establishes association rather than mechanism: a model may predict outcome through a morphological correlate of stage or of treatment received rather than through tumour biology, and since treatment is frequently determined by features visible on the slide, the model may be predicting the clinician's decision, which is prognostic without being biological. Third, it does not establish clinical utility, which requires showing that the prediction changes a decision and improves an outcome relative to existing practice, and that the model adds information beyond readily available clinical variables such as stage, grade and age; a model that merely recapitulates the clinical baseline has been validated without being useful. Fourth, it does not establish fairness or subgroup validity, since performance pooled across an external cohort can conceal failure in a demographic subgroup, and subgroup-stratified results are needed. Fifth, it says nothing about stability over time, as staining and scanning practice drift and a model validated on historical slides may degrade on current ones. The honest summary is that external validation is necessary and is the strongest evidence available for generalisation, but the claims it supports are about transportability of a statistical association, not about mechanism, utility, equity or durability, each of which needs its own study.

**Grading keywords:** the external cohort has its own site structure, so it too must be stratified (0.75); association not mechanism, with treatment decisions as a prognostic non-biological route (0.75); clinical utility requires decision impact and increment over clinical baselines (0.75); subgroup validity hidden by pooled performance (0.5); temporal drift in staining and scanning practice (0.5).

</details>

**Q9.** What should the field adopt in response?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Four changes, ordered by how much they buy. First, site-stratified evaluation should be mandatory, with both the random-split and site-stratified numbers reported so the gap is visible, per-site results shown rather than only pooled, confidence intervals attached, and any stain normalisation fitted on training sites only. Second, the site-prediction accuracy of the embedding should be reported as a standard characteristic of any released model, in the way that parameter count and training corpus are, since it quantifies signature strength and lets downstream users judge the risk before building on it. Third, external validation on an independent cohort should be expected for any clinical claim, with that cohort itself stratified or single-site, and with reporting of the increment over a clinical-variable baseline such as stage, grade and age, since a model not beating that baseline has no demonstrated use whatever its correlation. Fourth, cohort construction should be improved at source: recording scanner identity, reagent lots and protocol changes makes technical variation analysable rather than invisible, and deliberately assembling cohorts in which site is not correlated with outcome would remove the confounder rather than merely diagnosing it, though this is rarely achievable retrospectively. A fifth, cultural change underlies the rest: a reported improvement on a multi-site benchmark with a random split should be treated as uninformative by default rather than as evidence requiring rebuttal, which shifts the burden onto the claimant and is the same shift the perturbation-prediction benchmarks have argued for in their own domain. The unifying observation is that these fields keep rediscovering the same lesson, that evaluation design rather than model design is where most apparent progress has come from.

**Grading keywords:** mandatory dual reporting of random and site-stratified results, per site, with intervals and training-only normalisation (0.75); site-prediction accuracy as a standard released characteristic (0.75); external validation with stratification and the clinical-baseline increment (0.75); better cohort construction, recording technical metadata and decorrelating site from outcome (0.5); the cultural shift of burden, paralleling perturbation benchmarking (0.5).

</details>

# Virtual Populations for Tumour Microenvironment Modelling

**Paper:** "Multimodal AI generates virtual population for tumor microenvironment modeling", *Cell* 189(2):386–400 (2026). Check the paper for exact cohort sizes and generative architecture before quoting figures.
**Lecture link:** Generative modelling, tumour microenvironment, in silico cohorts. Compare [PerturbDiff](papers/perturbdiff.md), [Chreode](papers/chreode.md) (generative/simulation), [VirTues](papers/virtues.md), [STORM](papers/storm.md), [mSTAR](papers/mstar.md) (multimodal tumour modelling), [Virtual Cell Challenge](papers/virtual-cell-challenge.md).
**Keywords:** virtual population, synthetic cohort, tumour microenvironment, multimodal generation, in silico trial, data augmentation, privacy, distribution matching, mode coverage, rare subgroup, validation of synthetic data, counterfactual, generative realism

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Input** | Real multimodal tumour data — imaging, molecular profiles and clinical variables for a patient cohort |
> | **Output** | A **virtual population**: synthetic patients with coherent multimodal profiles that were never measured |
> | **Purpose** | Model the **tumour microenvironment** at population scale — augment cohorts, explore variation, and in principle run **in silico experiments** on patients who do not exist |
> | **Core requirement** | The synthetic population must be **distributionally faithful** *and* **coherent across modalities** — a virtual patient's image and molecular profile must correspond to one another |

> **TL;DR.** The tumour microenvironment is studied with cohorts that are small, unevenly sampled and expensive, and the subgroups of interest are usually the rarest. A generative model trained on real multimodal data can emit **synthetic patients**, which is attractive for augmentation, for privacy-preserving sharing, and for exploring variation. **The question that decides whether any of this is science rather than decoration is what a synthetic patient can license you to conclude** — and the answer is narrower than the framing suggests, because **a generative model can only redistribute the information in its training data, never add any.**

> **🧭 HOW TO USE THIS.** The page for **what synthetic data can and cannot establish**. Be ready to (i) state the no-free-information principle precisely, (ii) distinguish the three legitimate uses from the illegitimate one, (iii) explain why rare subgroups are exactly where generation fails, and (iv) say how a virtual population should be validated.

---

## 0. The principle that governs everything here

🧮 **A generative model adds no information.** It is fitted to a dataset and samples from an estimate of that dataset's distribution. **Anything true of the synthetic population that was not true of the real one is an artefact of the model**, not a discovery. The synthetic data can be more *numerous*, more *convenient* and more *shareable* — but never more *informative*.

⚖️ **So the legitimate and illegitimate uses separate cleanly, and this is the core of it:**

| Use | Legitimate? | Why |
|---|---|---|
| **Augmentation** for training a downstream model | ✅ **Conditionally** | Synthetic examples can regularise a model and improve robustness, but cannot add information the real data lacked — so gains come from better use of existing information, not from new information |
| **Privacy-preserving sharing** | ✅ **If** the privacy claim is actually tested | Synthetic patients need not resemble any individual — but generative models can memorise, so this requires explicit membership-inference testing, not assumption |
| **Method development and benchmarking** | ✅ | A large synthetic cohort is useful for stress-testing pipelines where ground truth is known by construction |
| **Drawing biological conclusions** from the virtual population | ❌ **No** | Any pattern found is either in the real data, in which case study the real data, or is model artefact |
| **In silico trials** substituting for real ones | ❌ | A model fitted to observational data cannot establish a treatment effect, however many virtual patients it produces |

🧮 **The last two deserve emphasis because they are the uses the framing invites.** "Virtual population" suggests you could ask what happens to these patients under some intervention. **But the model learned correlations from observational data, so its answer to an interventional question reproduces the confounding in the training cohort** — the same reason correlative enhancer–gene links are not causal ([EpiMap](papers/epimap.md)) and that counterfactual claims need interventional data ([DeepSCENIC](papers/deepscenic.md)).

---

## 1. Multimodal coherence is the hard part

🧮 **What makes this harder than generating one modality.** A virtual patient needs an image, a molecular profile and clinical variables that **belong together**. Generating each independently would produce a patient whose imaging says one thing and whose transcriptome says another — physically impossible, and immediately useless for any analysis that relates the modalities, which is the entire point.

🧮 **So the model must capture the cross-modal dependence structure**, which is strictly harder than capturing each marginal:

| Level | What it requires | Failure looks like |
|---|---|---|
| **Marginals** | Each modality's distribution looks right on its own | Easy; achieved by independent generators |
| **Joint** | Modalities correspond for the same virtual patient | A tumour with high immune infiltrate in the image and no immune signature molecularly |
| **Conditional structure** | The *dependence* between modalities matches reality, including how it varies by subtype | Correct on average, wrong within subgroups |

⚖️ **The evaluation implication is specific**: checking that each modality's marginal distribution matches the real one is **necessary and nowhere near sufficient**, and it is the check most likely to be reported. **The informative test is whether cross-modal relationships hold** — fit a model predicting molecular features from imaging on real data, apply it to synthetic patients, and see whether the relationship is reproduced.

---

## 2. Rare subgroups: where it matters and where it fails

🧮 **The motivating use case is also the hardest case, and this tension is the heart of the page.** Virtual populations are attractive because real cohorts under-represent rare subgroups — unusual molecular subtypes, under-represented ancestries, uncommon treatment responses. **But a generative model learns rare modes worst**, for three compounding reasons:

1. **Few examples.** The model sees few instances of the rare subgroup, so its estimate of that part of the distribution is poor.
2. **Likelihood objectives are dominated by the bulk.** A model maximising likelihood gains little from fitting a 1% subgroup well and loses little from fitting it badly.
3. **Mode dropping is silent.** If a generative model simply omits a rare mode, nothing in a distributional distance metric computed over the whole population will reveal it, because the bulk dominates the metric.

⚖️ **So the population is most trustworthy where it is least needed and least trustworthy where it would be most valuable** — the identical structure to imputation bias in [EpiMap](papers/epimap.md) and virtual staining in [VirTues](papers/virtues.md). **Recognising that this is one recurring phenomenon rather than three separate caveats is the main transferable insight here.**

🧮 **The consequence for augmentation specifically.** Augmenting a training set with synthetic patients to improve performance on a rare subgroup **cannot work if the generator did not learn that subgroup** — it will generate more of the common cases, which is the opposite of what is needed. **Any claim that synthetic data improves rare-subgroup performance must be demonstrated on the rare subgroup, stratified, not on aggregate accuracy.**

---

## 3. How a virtual population should be validated

| Check | What it establishes |
|---|---|
| **Marginal distributions per modality** | Necessary baseline; easy to pass |
| **Cross-modal relationships preserved** | The joint structure — fit on real, test on synthetic |
| **Mode coverage**, especially rare subgroups | Whether anything was silently dropped; requires **explicitly seeded known rare populations** |
| **Downstream utility, stratified** | Does a model trained with synthetic data improve, **and specifically where?** |
| **Membership inference** | Whether the privacy claim holds — can one detect that a real patient was in training? |
| **Nearest-neighbour distance to real patients** | Whether "synthetic" patients are near-copies, which would defeat both the privacy and the novelty claims |
| **A real-data-only control** | The baseline: everything must be compared against simply using the real cohort |

⚖️ **The nearest-neighbour check is the one most often omitted and most revealing.** A generative model that has partly memorised produces synthetic patients very close to real ones. Such a population will pass every distributional test with flying colours — **because it is nearly the real data** — while providing neither privacy nor any genuine augmentation.

---

## Limitations

- **No new information**, so biological conclusions must be drawn from the real cohort.
- **Rare subgroups are learned worst**, which is where virtual populations are most wanted.
- **Mode dropping is invisible** to aggregate distributional metrics.
- **Privacy requires testing**, not assertion; generative models memorise.
- **Interventional questions are out of reach** for a model fitted to observational data.
- **Cross-modal coherence is the hard requirement** and the easy one to under-evaluate.
- **The training cohort's confounding is inherited**, including site and ancestry structure.

---

## Understanding questions

**Q1.** State the no-free-information principle and its consequences.

<details>
<summary>Show answer & key points</summary>

**Answer.** A generative model is fitted to a dataset and samples from an estimate of that dataset's distribution, so it cannot contain information the training data did not. Anything true of the synthetic population that was not true of the real one is therefore an artefact of the model rather than a discovery, and the synthetic data can be more numerous, more convenient and more shareable without ever being more informative. The consequences separate the legitimate uses from the illegitimate ones cleanly. Augmentation for training a downstream model is conditionally legitimate, since synthetic examples can regularise and improve robustness, but any gain comes from better use of information already present rather than from new information. Privacy-preserving sharing is legitimate if the privacy claim is actually tested, since synthetic patients need not resemble any individual, but generative models can memorise, so this requires explicit membership-inference testing rather than assumption. Method development and benchmarking are legitimate, because a large synthetic cohort is useful for stress-testing pipelines where ground truth is known by construction. Drawing biological conclusions from the virtual population is not legitimate, because any pattern found is either present in the real data, in which case one should study the real data directly, or is a model artefact. And substituting in silico trials for real ones is not legitimate, because a model fitted to observational data reproduces the confounding of its training cohort and cannot establish a treatment effect however many virtual patients it emits, which is the same reason correlative enhancer-gene links are not causal and counterfactual claims require interventional data.

**Key points:** the model samples from an estimate of the training distribution, so it adds no information and novel-looking patterns are artefacts; synthetic data can be more numerous, convenient and shareable but never more informative; augmentation is conditionally legitimate with gains from better use of existing information; privacy requires membership-inference testing since models memorise; benchmarking is legitimate given constructed ground truth; biological conclusions and in silico trials are illegitimate, the latter because observational confounding is reproduced, paralleling correlative links and interventional requirements.

</details>

**Q2.** Why is multimodal coherence harder than generating one modality?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because the requirement is not that each modality looks right but that the modalities correspond for the same virtual patient. Generating each modality independently would produce a patient whose imaging indicates one thing and whose molecular profile indicates another, for instance a tumour showing high immune infiltrate in the image while carrying no immune signature transcriptionally, which is physically impossible and useless for any analysis relating the modalities, which is the entire purpose of a multimodal virtual cohort. The model must therefore capture the cross-modal dependence structure, which is strictly harder than capturing each marginal distribution. Three levels can be distinguished. Matching marginals means each modality's distribution looks correct on its own, which is easy and achievable with independent generators. Matching the joint means modalities correspond within a patient. Matching the conditional structure means the dependence between modalities is right including how it varies across subtypes, so that the relationship between imaging and molecular features differs appropriately between, say, an immune-infiltrated and an immune-excluded tumour. The evaluation implication is specific and important: verifying that each modality's marginal matches the real data is necessary and nowhere near sufficient, yet it is the check most likely to be reported because it is easiest. The informative test is whether cross-modal relationships hold, which can be done by fitting a model that predicts molecular features from imaging on real data, applying it to synthetic patients, and checking whether the learned relationship is reproduced.

**Key points:** the requirement is correspondence within a patient, not plausibility per modality; independent generation gives contradictory patients, with the immune-infiltrate example, useless for modality-relating analysis which is the whole purpose; three levels, marginals which are easy, joint correspondence, and conditional structure varying by subtype; marginal checks are necessary, insufficient and most likely to be reported; the informative test is fitting a cross-modal predictor on real data and applying it to synthetic patients.

</details>

**Q3.** Why do rare subgroups fail, and why does that matter most?

<details>
<summary>Show answer & key points</summary>

**Answer.** They fail for three compounding reasons. The model sees few instances of a rare subgroup, so its estimate of that region of the distribution is poor simply from lack of data. Likelihood-based objectives are dominated by the bulk of the distribution, so a model gains little by fitting a one-per-cent subgroup well and loses little by fitting it badly, meaning the optimisation actively deprioritises exactly those regions. And mode dropping is silent, because if a generative model omits a rare mode entirely, no distributional distance computed over the whole population will reveal it, since the metric is dominated by the bulk that the model reproduces correctly. This matters most because rare subgroups are the motivating use case: virtual populations are attractive precisely because real cohorts under-represent unusual molecular subtypes, under-represented ancestries and uncommon treatment responses, so the population is most trustworthy where it is least needed and least trustworthy where it would be most valuable. That structure is identical to the bias in epigenomic imputation, which predicts that a biosample resembles its neighbours and so under-represents whatever is unique about a poorly profiled one, and to virtual staining, which predicts markers correlated with the measured panel and fails on independent ones; recognising this as one recurring phenomenon rather than three separate caveats is the transferable insight. The consequence for augmentation is direct: augmenting a training set to improve rare-subgroup performance cannot work if the generator did not learn that subgroup, since it will produce more common cases instead, so any such claim must be demonstrated stratified on the rare subgroup rather than on aggregate accuracy.

**Key points:** three compounding causes, few examples giving poor estimates, likelihood objectives dominated by the bulk so rare regions are deprioritised, and silent mode dropping invisible to bulk-dominated metrics; rare subgroups are the motivating use case, naming subtypes, ancestries and uncommon responses; trustworthy where least needed and unreliable where most valuable; the identical structure to imputation bias and virtual staining, as one recurring phenomenon; augmentation for rare subgroups cannot work if the mode was not learned, so claims must be stratified.

</details>

**Q4.** Why can't a virtual population support in silico trials?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because the model was fitted to observational data, so it has learned the associations present in the training cohort, including everything that confounds them, and an interventional question asks what would happen if a treatment were assigned rather than what was observed among those who received it. In a real cohort, patients who received a treatment differ systematically from those who did not, in disease severity, comorbidity, access to care and the clinical judgement that led to the decision, and those differences are precisely what observational data cannot separate from the treatment's effect. A generative model fitted to that data reproduces the association, so asking it what happens to virtual patients under treatment returns the confounded relationship, dressed in the appearance of an experiment because the patients are generated rather than observed. Generating more virtual patients does not help, since it reduces sampling variance around an estimate that is biased, and a tighter confidence interval around a wrong number is worse than a wide one because it invites more confidence. The same principle appears throughout the course: correlative enhancer-gene links derived from co-variation across biosamples are not causal because both sides are downstream of cell identity, and causal claims in network inference rest on predicting unseen interventions rather than on fitting observational correlations. What a virtual population can legitimately support is hypothesis generation, stress-testing of analysis pipelines where ground truth is constructed, and sample-size calculations, none of which require causal validity. Establishing a treatment effect requires interventional data, whether from a randomised trial or from a design with a credible identification strategy, and no amount of generation substitutes for it.

**Key points:** the model learns observational associations including their confounding, while an interventional question concerns assignment rather than observation; treated and untreated patients differ systematically in severity, comorbidity, access and clinical judgement, which observational data cannot separate; the generator reproduces the confounded relationship while looking experimental; more virtual patients tighten intervals around a biased estimate, which is worse; parallels correlative enhancer-gene links and prediction-of-unseen-interventions causality; legitimate uses are hypothesis generation, pipeline stress-testing and sample-size calculation.

</details>

**Q5.** Why is the nearest-neighbour check revealing?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because it detects the failure mode that every other test rewards. A generative model that has partly memorised its training data produces synthetic patients that lie very close to real ones, and such a population passes every distributional test exceptionally well, since it is nearly the real data; marginal distributions match, cross-modal relationships hold, and downstream models trained on it perform well. Yet it delivers neither of the two things the exercise was for. It provides no privacy, because a synthetic patient that is a near-copy of a real one discloses that individual's data, and the resemblance may be close enough to permit re-identification when combined with any external information. And it provides no genuine augmentation, because training on near-duplicates of the training set adds nothing beyond reweighting examples already present, so apparent gains are more likely to reflect regularisation effects than new coverage. Measuring the distance from each synthetic patient to its nearest real patient, and comparing that distribution against the distribution of distances between real patients themselves, distinguishes memorisation from genuine sampling: if synthetic-to-real distances are systematically smaller than real-to-real distances, the model is interpolating too close to its training points. This check is frequently omitted precisely because it is the one test a good-looking generative model can fail, and it should be paired with membership-inference testing, which asks directly whether one can determine that a particular real patient was in the training set, since that is the operational definition of the privacy claim rather than a proxy for it.

**Key points:** memorising models pass every distributional test because the output is nearly the real data; they deliver neither privacy, since near-copies disclose individuals and may permit re-identification with external information, nor augmentation, since near-duplicates only reweight existing examples; the test compares synthetic-to-real nearest-neighbour distances against real-to-real distances, with systematically smaller distances indicating memorisation; it is omitted because it is the test a good-looking model fails; pair with membership inference, which operationalises the privacy claim directly.

</details>

**Q6.** When is augmentation with synthetic data legitimate?

<details>
<summary>Show answer & key points</summary>

**Answer.** When the gain is understood as better use of information already present rather than as the addition of new information, and when it is demonstrated where it is claimed. Synthetic examples can help a downstream model in several principled ways: they can act as a regulariser by smoothing the training distribution, they can encode invariances if generated under controlled variation such as different imaging conditions for the same virtual patient, and they can rebalance class frequencies so that an optimiser is not dominated by the majority class. None of these requires the synthetic data to contain new information, and all are consistent with the no-free-information principle. What is not legitimate is to claim that augmentation improves performance on a subgroup the generator did not learn, since the model will produce more of what it learned well, which is the common cases, so augmentation aimed at rare subgroups can make the imbalance worse rather than better. The requirement follows directly: any claim about augmentation must be evaluated stratified, reporting performance specifically on the subgroup of interest rather than in aggregate, since an aggregate improvement driven by common cases is consistent with no improvement or a decline where it matters. Two further controls complete it. A real-data-only baseline must be reported, since the comparison is always against simply using the real cohort. And the amount of synthetic data should be varied, because the mechanism predicts diminishing or reversing returns as synthetic examples come to dominate the training set and the model begins fitting the generator rather than the biology.

**Key points:** legitimate when framed as better use of existing information, via regularisation, encoding invariances through controlled variation, or class rebalancing, all consistent with no-free-information; illegitimate to claim rare-subgroup gains the generator never learned, since it produces more common cases and can worsen imbalance; claims must be stratified on the subgroup, since aggregate gains driven by common cases hide declines; report a real-data-only baseline; vary the synthetic proportion, since the mechanism predicts diminishing or reversing returns as the model fits the generator.

</details>

**Q7.** What confounding does the virtual population inherit?

<details>
<summary>Show answer & key points</summary>

**Answer.** All of it, since the model reproduces the distribution it was fitted to, including the structure that distribution owes to how the cohort was assembled rather than to biology. Site structure is inherited, so if the training cohort came from a limited set of institutions whose imaging protocols, staining and patient populations differ, the generator will reproduce those differences as if they were biological variation, and a synthetic cohort will contain the same institution-correlated patterns that make site a confounder in real pathology data. Ancestry and demographic composition are inherited, so under-representation in the training cohort becomes under-representation in the virtual one, which is particularly damaging because improving representation is a motivation often given for generating virtual populations; a generator cannot manufacture a well-characterised rare ancestry group from a handful of examples. Treatment-assignment confounding is inherited, which is why interventional questions remain out of reach. Selection effects are inherited, so if the cohort over-represents large resections from academic centres with consenting patients, the virtual population does too. The practical consequences are that a virtual cohort should never be described as more representative than its source, that any analysis performed on it carries the source's biases without the reader being able to inspect the source directly, and that the composition of the training cohort should be reported alongside the virtual population as a matter of course. The deeper point is that generation launders the appearance of data without changing its content, which makes disclosing provenance more rather than less important.

**Key points:** all confounding is inherited since the generator reproduces its training distribution; site structure reproduces protocol and population differences as apparent biology; ancestry under-representation persists, which undercuts the representation motivation since rare groups cannot be manufactured from few examples; treatment-assignment confounding persists, keeping interventions out of reach; selection effects toward large academic specimens persist; a virtual cohort is never more representative than its source; generation launders appearance without changing content, so provenance disclosure matters more.

</details>

**Q8.** How does this relate to other generative models in the course?

<details>
<summary>Show answer & key points</summary>

**Answer.** It shares both the motivation and the characteristic failure modes. The motivation across generative models in biology is that the quantity of interest is a distribution rather than a point: perturbation responses are heterogeneous across cells so a regression predicting the conditional mean can describe a profile no cell has, contact maps predicted under pixel-wise losses are blurred for the same reason, and here a population is intrinsically a distribution over patients. The characteristic failure modes recur equally. Realism is not correctness, so a plausible-looking synthetic patient establishes no more than a sharp-looking contact map with loops in the wrong places; both are confident assertions whose confidence is unearned. Mode coverage is unverifiable in all of them, because dropping a rare response state or a rare patient subgroup leaves no trace in metrics dominated by the bulk, and the clinically interesting cases are typically the minority. And the degenerate solution has the same shape, namely producing the marginal distribution regardless of the condition requested, which distributional metrics do not catch and which is detected only by condition-swapping tests that ask whether output generated under one condition is distinguishable from output generated under another. The distinctive element here is that the output is a population rather than a conditional distribution, which removes the condition-swap diagnostic and makes mode coverage the dominant concern, so validation must lean harder on seeded rare populations, nearest-neighbour distance and stratified downstream utility than on distributional distance.

**Key points:** shared motivation that the quantity of interest is a distribution, naming heterogeneous perturbation responses, blurred contact maps and populations; shared failure modes, realism not being correctness with the sharp-wrong-map parallel; unverifiable mode coverage where minorities are the interesting cases; the marginal-output degeneracy detected only by condition swapping; the distinctive element that output is a population rather than a conditional distribution, removing condition-swap diagnostics and making coverage dominant, so validation leans on seeded rare populations, nearest-neighbour distance and stratified utility.

</details>

**Q9.** Design the validation that would make a virtual population trustworthy.

<details>
<summary>Show answer & key points</summary>

**Answer.** It would test coverage, coherence, privacy and utility separately, with a real-data-only control throughout. For coherence, verify marginal distributions per modality as a necessary baseline, then test the joint by fitting a predictor of molecular features from imaging on real data and applying it to synthetic patients, checking that the learned relationship is reproduced, and test conditional structure by repeating that within subtypes, since a relationship correct on average can be wrong within every subgroup. For coverage, seed known rare populations at known frequencies and check whether the generator reproduces them at the right rate, which converts the unverifiable question of mode dropping into a positive control, and report tail behaviour rather than only central distributional distances. For privacy, run membership inference asking whether one can determine that a particular real patient was in training, and report the distribution of nearest-neighbour distances from synthetic to real patients against the distribution of real-to-real distances, since systematically smaller distances indicate memorisation that would defeat both privacy and augmentation claims. For utility, report downstream performance stratified by subgroup rather than in aggregate, vary the proportion of synthetic data to expose diminishing or reversing returns, and always compare against training on the real cohort alone. Finally, report the training cohort's composition, including institutions, ancestry and selection criteria, since the virtual population inherits all of it and a reader cannot otherwise judge what the synthetic cohort represents. The result I would want is a statement of which regions of the population are faithfully reproduced and which are not.

**Key points:** test coherence, coverage, privacy and utility separately with a real-data-only control; coherence via marginals, then a cross-modal predictor fitted on real and applied to synthetic, then the same within subtypes; coverage via seeded known rare populations at known frequencies as a positive control, plus tail reporting; privacy via membership inference and synthetic-to-real versus real-to-real nearest-neighbour distances; utility stratified by subgroup with a synthetic-proportion sweep and a real-only baseline; disclose training cohort composition since all of it is inherited; the deliverable is a map of faithfully reproduced regions.

</details>

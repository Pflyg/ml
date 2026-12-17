# Missing Values in Single-Cell Proteomics

**Paper:** Vanderaa & Gatto, "Revisiting the thorny issue of missing values in single-cell proteomics" (arXiv / *J. Proteome Res.*); with Full-DIA ("Full-DIA enables complete single-cell proteomics from diaPASEF using deep learning", *Genome Biology* 27:183, 2026) and NMFBatch ("A unified framework for batch correction and missing data handling in large-scale and single-cell mass spectrometry proteomics", 2026).
**Lecture link:** L7–L8/L11 — the proteomic counterpart of [dropout imputation](course/week07.md). Compare [MAGIC](papers/magic.md), [scVI](papers/scvi.md), [GraphPathology](papers/graphpathology.md), [SeedProteo](papers/seedproteo.md), [week 11](course/week11.md).
**Keywords:** single-cell proteomics, mass spectrometry, missing values, censoring, limit of detection, missing not at random, TMT, diaPASEF, DIA, batch effects, imputation, Full-DIA, NMFBatch, PIMMS, false discovery rate, zero versus missing

> **🔑 THE CENTRAL DISTINCTION**
>
> | | scRNA-seq | MS-based single-cell proteomics |
> |---|---|---|
> | **Rate** | Sparse, but a zero is recorded for every gene | **50–90 % missing per cell is common**; bulk proteomics tops out around 50 % |
> | **Nature of the gap** | A zero — and in scRNA-seq **zeros are often biologically meaningful** | A **missing value**, frequently because the peptide fell **below the limit of detection** |
> | **Mechanism** | Sampling of molecules; dropout | **Censoring** at the detection limit, plus stochastic peptide fragmentation across TMT batches, plus acquisition-dependent selection |
> | **Consequence** | Imputation methods designed for counts | **Those methods are not appropriate here** |

> **TL;DR.** Both technologies produce sparse matrices and the superficial similarity invites reuse of single-cell RNA methods. That is a mistake: **a zero in transcriptomics is a count, while a gap in proteomics is an absence of measurement**, and much of it is **censoring** — the protein was there but below detection. Censored data has a known direction, which is information; treating it as a count throws that away, and imputing it as if missing at random introduces bias in a predictable direction.

> **🧭 HOW TO USE THIS.** The page that stops a reflex. Be ready to (i) state the difference between a zero and a missing value, (ii) explain censoring and why it is "missing not at random", (iii) say why 50–90 % changes the problem qualitatively, and (iv) explain why producing a complete matrix at the acquisition stage is preferable to imputing one.

---

## 1. Why the two are not the same problem

🧮 **In scRNA-seq**, every gene has an entry for every cell, and that entry is a count. A zero means no transcript of that gene was captured — which may be dropout or may be genuine absence, and **genuine absence is common and biologically meaningful**, since most genes are off in most cells.

🧮 **In MS-based proteomics**, a protein has a value only if a peptide mapping to it was identified and quantified in that run. If it was not, there is **no entry at all** — not a zero. The main reasons are:

| Reason | Character |
|---|---|
| **Below the limit of detection** | **Censoring**: the protein was present, at an abundance under the threshold. The value is known to be *low*, not unknown |
| **Stochastic fragmentation / selection** | Whether a peptide is selected for fragmentation varies between runs, especially across **TMT batches** |
| **Not identified** | The spectrum was acquired but not confidently assigned |

⚖️ **Censoring is the key word and the reason transcriptomic methods misfire.** A censored value carries **directional information**: it is below a known bound. A count-based imputer that fills it with a value borrowed from similar cells is discarding that bound and can impute a value above it, which is inconsistent with the observation that generated it. Methods designed for proteomics handle both **random and censored missingness in one model** — for example by exploiting correlations among peptides from the same protein — precisely because the two mechanisms need different treatment.

🧮 **The characterisation is subtler still.** Vanderaa and Gatto's work, and the literature around it, argue the data is "**neither random nor censored**" in the simple sense: the missingness mechanism is a mixture that depends on abundance, on run, on batch and on acquisition strategy. So the honest position is that **the mechanism is partly unknown**, which is an argument for not imputing rather than for imputing better.

---

## 2. Why the rate changes the problem qualitatively

🧮 **50–90 % of measurements missing per single cell** is routine; bulk proteomics rarely exceeds 50 %.

⚖️ **At that rate, imputation is not filling gaps — it is generating most of the dataset.** If three-quarters of a matrix is imputed, then three-quarters of what any downstream analysis sees was produced by a model rather than measured, and whatever structure that model assumes becomes the dominant structure in the data. Clustering such a matrix largely clusters the imputation. This is [the circularity argument](papers/graphpathology.md) at a rate where it stops being a caveat and becomes the main effect.

🧮 **Machine learning forces the issue.** Standard classifiers and clustering algorithms require complete matrices, which is why pipelines impute by default — often with simple k-nearest-neighbour imputation across similar samples. The requirement comes from the tooling, not from the science.

⚖️ **That is worth stating plainly**: a great deal of imputation in this field happens because scikit-learn will not accept `NaN`, not because anyone concluded that the missing values should be estimated. One reasonable response is to **filter on missingness proportion** before modelling, which is what some pipelines do; another is to use methods that accept incomplete data directly.

---

## 3. The better answer: do not create the gap

🧮 **Full-DIA** takes the acquisition-side route. Data-independent acquisition on a **diaPASEF** platform synchronises quadrupole isolation with trapped ion mobility separation, improving ion utilisation and sensitivity, and a deep-learning framework processes the resulting four-dimensional data to improve proteome coverage, quantitative accuracy and speed over DIA-NN. The reported outcome is **complete, missing-value-free protein matrices under stringent global FDR control**, and downstream pathway enrichment with **fewer off-target and more biologically relevant pathways**.

⚖️ **Why this is the structurally correct move.** A value recovered by better spectral interpretation is a **measurement**; a value supplied by an imputer is a **prediction**. They enter downstream analysis identically and are not remotely equivalent in evidential status. Improving identification converts missing values into data, whereas imputation converts them into model output, so **the two are not competing solutions to one problem — they are a solution and a workaround**. The qualifier that matters is "under stringent global FDR control": completeness obtained by relaxing identification thresholds would be imputation by another name, and the FDR claim is what distinguishes them.

🧮 **Batch effects travel with missingness**, since whether a peptide is quantified depends on the batch and the acquisition. **NMFBatch** models discrete batch effects, inter-laboratory differences and continuous **signal drift during acquisition** jointly with missing data, on the reasoning that correcting one while ignoring the other is incoherent when the same mechanism produces both.

⚖️ **That joint treatment is the right instinct** and mirrors [scVI](papers/scvi.md)'s argument in transcriptomics: a single model that represents the noise process handles normalisation, correction and uncertainty coherently, whereas a sequence of independent corrections compounds its errors and loses track of what is known.

---

## Limitations

- **The missingness mechanism is not fully characterised**, so any imputation model's assumption is unverifiable.
- **Acquisition-side completeness depends on the FDR control being sound**; a complete matrix is only as good as its false-discovery guarantee.
- **Deep learning for spectral interpretation inherits its training distribution**, which for low-input single-cell spectra is thin.
- **Protein inference** adds a layer: peptides are measured, proteins are inferred, and shared peptides make the mapping ambiguous.
- **Cell-size differences** cause large genuine variation in protein content, which interacts with normalisation choices.
- **Benchmarks are scarce** because ground-truth protein abundance per single cell is essentially unobtainable.

---

## Understanding questions

**Q1.** State the difference between a zero in scRNA-seq and a missing value in single-cell proteomics.

<details>
<summary>Show answer & key points</summary>

**Answer.** In single-cell RNA sequencing every gene has an entry for every cell and that entry is a count, so a zero is a recorded measurement meaning that no transcript of that gene was captured in that cell; it is ambiguous between technical dropout and genuine absence, but genuine absence is common and biologically meaningful because most genes are off in most cells, so a zero is informative data rather than a hole. In mass-spectrometry-based single-cell proteomics a protein receives a value only if a peptide mapping to it was identified and quantified in that run, and if it was not there is no entry at all rather than a zero. The reasons differ in kind: the peptide may have fallen below the instrument's limit of detection, which is censoring and means the protein was present at an abundance under a known bound; whether a peptide is selected for fragmentation varies stochastically between runs and especially between labelling batches; or a spectrum may have been acquired without being confidently assigned. The consequence is that the two sparsities are not the same object. A transcriptomic zero is a measurement whose value is zero, while a proteomic gap is the absence of a measurement, and much of it carries directional information, namely that the true value lies below a threshold. Imputation methods designed for transcriptomic counts are therefore inappropriate, both because they treat the gap as a quantity to be estimated without a bound and because they assume a dropout mechanism that does not describe peptide selection and detection. Recognising this is the first step in any proteomic pipeline, and conflating the two is the standard error.

**Key points:** in scRNA-seq every gene has an entry per cell and a zero is a recorded count meaning no transcript captured, ambiguous between dropout and genuine absence but informative since most genes are off in most cells; in MS proteomics a protein has a value only if a mapping peptide was identified and quantified, otherwise there is no entry rather than a zero; the reasons are falling below the limit of detection, which is censoring indicating presence below a known bound, stochastic variation in fragmentation selection between runs and labelling batches, and acquired but unassigned spectra; consequently a transcriptomic zero is a measurement whose value is zero while a proteomic gap is an absent measurement often carrying the directional information that the value is below a threshold; count-based imputers are therefore inappropriate, estimating without a bound and assuming a dropout mechanism that does not describe peptide selection and detection; conflating the two is the standard error.

</details>

**Q2.** Explain censoring and why it makes the data missing not at random.

<details>
<summary>Show answer & key points</summary>

**Answer.** Censoring occurs when a measurement is known only to lie beyond a bound rather than being unknown entirely. In proteomics the common case is left censoring at the limit of detection: a protein present at low abundance produces no detectable signal, so the value is absent from the matrix, but what is known about it is that it was below the detection threshold, which is a bound rather than an absence of information. That makes the missingness mechanism depend on the value itself, since a measurement is more likely to be missing precisely because it is small, and dependence of missingness on the unobserved value is the definition of missing not at random. The consequence is that the standard remedies for missing data do not apply: methods valid under missing at random, including most imputers that borrow from similar observations, assume that conditional on the observed data the probability of being missing does not depend on the missing value, and here it does. Imputing such values by similarity therefore biases them upward systematically, because the imputed value is drawn from observations that were large enough to be detected, and the resulting dataset understates the proportion of low-abundance observations and compresses the dynamic range. Two further points complete the picture. Proteomic missingness is not purely censored either, since peptide selection for fragmentation is stochastic and batch-dependent, so the mechanism is a mixture of value-dependent and value-independent components, which is why the literature characterises it as neither simply random nor simply censored. And because the mixture is partly uncharacterised, no imputation model's assumption about it can be verified, which is an argument for avoiding imputation rather than for choosing a better imputer.

**Key points:** censoring means a measurement is known to lie beyond a bound rather than being unknown, and in proteomics the common case is left censoring at the limit of detection where a low-abundance protein yields no detectable signal so the value is absent but known to be below threshold; the missingness therefore depends on the value itself, since smallness causes missingness, which is the definition of missing not at random; consequently remedies valid under missing at random, including similarity-borrowing imputers, fail because they assume missingness is conditionally independent of the missing value; imputing by similarity biases upward since donors were large enough to be detected, understating low-abundance observations and compressing dynamic range; proteomic missingness is also not purely censored, since fragmentation selection is stochastic and batch-dependent, making the mechanism a mixture described as neither simply random nor censored; and because the mixture is uncharacterised no imputation assumption is verifiable, arguing for avoiding imputation rather than improving it.

</details>

**Q3.** Why does a missingness rate of 50–90 % change the problem qualitatively rather than just quantitatively?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because at that rate imputation stops filling gaps in a dataset and starts generating most of the dataset. If three-quarters of a matrix is supplied by a model, then three-quarters of what every downstream analysis sees was produced by that model's assumptions rather than measured, so whatever structure the imputer imposes becomes the dominant structure in the data rather than a minor perturbation of it. Clustering such a matrix largely recovers the imputation's notion of similarity, since the imputer filled values by borrowing from similar cells and the clustering then discovers that those cells are similar; correlations between proteins are inflated for the same reason, because values filled from shared donors become correlated by construction; and differential abundance between groups is distorted in the direction the censoring bias runs. This is the circularity that attends imputation generally, but at low missingness it is a caveat to be noted while at these rates it is the principal effect. A second qualitative change concerns uncertainty: with modest missingness the imputed values can be treated as a source of additional variance to be propagated, whereas when most of the matrix is imputed there is no meaningful sense in which the dataset has uncertainty around a measured core. A third is practical, in that the rate is high enough that filtering to complete or near-complete features removes almost all proteins, so the usual escape of analysing only well-measured features is unavailable. The appropriate responses are therefore structural rather than procedural: improve acquisition so that values are measured, use methods that accept incomplete matrices directly, and report which conclusions survive without imputation.

**Key points:** at that rate imputation generates most of the dataset rather than filling gaps, so most of what downstream analysis sees comes from the imputer's assumptions and its imposed structure dominates rather than perturbs; clustering then recovers the imputer's similarity notion since values were borrowed from similar cells, protein correlations inflate because values from shared donors are correlated by construction, and differential abundance is distorted along the censoring bias; this circularity is a caveat at low missingness but the principal effect here; uncertainty also changes qualitatively, since modest missingness permits propagating extra variance around a measured core whereas a mostly imputed matrix has no such core; practically, filtering to complete features removes almost all proteins so the usual escape is unavailable; responses must be structural, improving acquisition to measure values, using methods accepting incomplete matrices, and reporting which conclusions survive without imputation.

</details>

**Q4.** Why is recovering values at the acquisition stage structurally different from imputing them?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because one produces measurements and the other produces predictions, and although they enter downstream analysis identically they have entirely different evidential status. Improving acquisition and spectral interpretation, as data-independent acquisition on an ion-mobility platform with deep-learning-based processing does, extracts information that was present in the sample and in the acquired spectra but was previously not recovered, so a value obtained that way is an observation of the protein in that cell and carries the usual properties of a measurement, including an error that reflects instrument noise rather than model assumptions. A value supplied by an imputer was never observed: it is the model's estimate given other cells or other peptides, so it carries the imputer's assumptions, it is correlated with whatever was used to produce it, and it cannot contain information the rest of the dataset did not already hold. The two are therefore not competing solutions to one problem but a solution and a workaround, and conflating them is how a modelled quantity acquires the authority of a measurement. The important qualifier is that completeness must be obtained without weakening the identification criteria: a complete matrix produced by relaxing thresholds so that uncertain assignments are accepted is imputation by another name, with the model's guesses relabelled as identifications, which is why stringent global false-discovery-rate control is the claim that distinguishes the two and why it should be the first thing checked. The downstream evidence supports the distinction, since enrichment analysis on acquisition-completed matrices is reported to yield fewer off-target and more biologically relevant pathways, which is what one expects if the added values are signal rather than smoothed estimates.

**Key points:** one yields measurements and the other predictions, which enter analysis identically but differ entirely in evidential status; improving acquisition and spectral interpretation extracts information present in the sample and spectra but previously unrecovered, so the value is an observation whose error reflects instrument noise rather than model assumptions; an imputed value was never observed, carries the imputer's assumptions, correlates with whatever produced it, and cannot add information the dataset did not hold; they are a solution and a workaround rather than competing solutions, and conflating them lets a modelled quantity acquire measurement authority; the qualifier is that completeness must not come from relaxed identification criteria, since accepting uncertain assignments is imputation relabelled, making stringent global FDR control the distinguishing claim to check first; downstream evidence supports this, with enrichment on acquisition-completed matrices giving fewer off-target and more relevant pathways as expected if the added values are signal.

</details>

**Q5.** Why should batch correction and missing-data handling be modelled jointly?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because the same mechanism produces both, so correcting one while conditioning on the other is incoherent. Whether a peptide is quantified in a given cell depends on which batch the sample was in, on the laboratory and instrument, on where in the acquisition run it fell given that signal drifts continuously during acquisition, and on the stochastic selection of peptides for fragmentation, all of which are precisely the factors that also distort the quantitative values when a peptide is detected. The pattern of missingness is therefore informative about the batch structure, and the batch structure predicts the pattern of missingness, so a procedure that first imputes under some assumption and then corrects batch effects on the completed matrix has used batch-dependent fabricated values as input to the batch correction, while one that corrects first has corrected values whose absence pattern encodes the very effect being removed. A unified model avoids this by representing discrete batch effects, inter-laboratory differences and continuous acquisition drift together with the missing-data mechanism, so that both are inferred from the same structure rather than sequentially. The argument is the same one made for count models in transcriptomics, where a single generative model of the noise process handles normalisation, batch conditioning, uncertainty at low counts and downstream testing coherently, whereas a chain of independent transformations compounds errors and loses track of what is known about each value. The practical consequence is that reported reductions in labelling- and acquisition-associated variation should be accompanied by evidence that biologically meaningful clustering is retained, since a joint model has as much scope to over-correct as any other and the test is whether genuine structure survives.

**Key points:** the same mechanism produces both, so handling one while conditioning on the other is incoherent, since whether a peptide is quantified depends on batch, laboratory, instrument, position in an acquisition run with continuous drift, and stochastic fragmentation selection, which are the same factors distorting detected values; missingness patterns are thus informative about batch structure and vice versa, so imputing first feeds batch-dependent fabricated values into batch correction while correcting first corrects values whose absence pattern encodes the effect being removed; a unified model represents discrete batch effects, inter-laboratory differences and acquisition drift together with the missingness mechanism so both are inferred from one structure; the argument matches count models in transcriptomics, where one generative noise model coherently handles normalisation, batch conditioning, low-count uncertainty and testing while independent transformations compound errors; practically, reported reductions in labelling- and acquisition-associated variation need evidence that biological clustering is retained, since joint models can over-correct too.

</details>

**Q6.** Much imputation here happens because tooling requires complete matrices. What should be done instead?

<details>
<summary>Show answer & key points</summary>

**Answer.** The honest observation is that a great deal of imputation in this field is driven by software rather than by inference: standard classifiers and clustering implementations do not accept missing entries, so pipelines fill them, frequently with simple nearest-neighbour imputation across similar samples, and the decision is taken by the library rather than by the analyst. Several better responses exist. The first is to filter on missingness, retaining only features measured in a sufficient proportion of cells, which some pipelines do explicitly and which converts an inference problem into a scope restriction with a stated criterion; the cost is losing low-abundance proteins, which must be acknowledged rather than concealed. The second is to use methods that accept incomplete data directly, including probabilistic models that marginalise over missing entries, matrix factorisation fitted only on observed values, and tree-based methods with native missing-value handling, so that absence is represented rather than replaced. The third is to model the censoring explicitly rather than imputing around it, treating a missing value as an observation that the abundance lies below a bound, which is what a censored likelihood does and what methods exploiting correlations among peptides of the same protein approach. The fourth, where imputation is unavoidable, is to treat the imputed values as what they are by propagating their uncertainty through the analysis, for example by multiple imputation, and by reporting which conclusions change when imputation is omitted. The general principle is that a methodological choice forced by tooling should be recognised as such and either justified on its own terms or avoided, since it is otherwise an unexamined assumption shaping every downstream result.

**Key points:** much imputation is driven by software rather than inference, since standard classifiers and clustering reject missing entries so pipelines fill them, often with simple nearest-neighbour imputation, with the library rather than the analyst deciding; better responses are filtering on missingness to retain sufficiently measured features, converting inference into a stated scope restriction at the acknowledged cost of losing low-abundance proteins; using methods that accept incomplete data, including probabilistic models marginalising over missing entries, factorisation fitted on observed values only, and tree methods with native handling, so absence is represented not replaced; modelling the censoring explicitly as an observation that abundance lies below a bound, which a censored likelihood does and same-protein peptide correlation methods approach; and, where imputation is unavoidable, propagating its uncertainty by multiple imputation and reporting which conclusions change without it; the principle is that tooling-forced choices must be recognised and either justified or avoided, being otherwise unexamined assumptions shaping every result.

</details>

**Q7.** Why are benchmarks unusually hard here?

<details>
<summary>Show answer & key points</summary>

**Answer.** Because ground-truth protein abundance in an individual cell is essentially unobtainable, so there is no reference against which an imputed or recovered value can be scored. In transcriptomics an imperfect but usable check exists, since averaging single-cell measurements over a population can be compared against a bulk measurement of the same tissue, and although that comparison tests calibration of the average rather than recovery of per-cell values it at least supplies an external quantity. The proteomic analogue is weaker, because bulk proteomics has its own missingness and its own quantification biases, so the reference is itself unreliable, and because protein abundance per cell depends strongly on cell size, which varies substantially and interacts with whatever normalisation is applied, so disagreement between a single-cell aggregate and a bulk measurement is uninterpretable. A further difficulty is that proteins are not measured but inferred from peptides, and peptides shared between proteins make that mapping ambiguous, so even the identity of the quantity being benchmarked is partly a modelling choice. The available substitutes each have limits: spike-in standards and designed mixtures of known cell types test recovery of expected ratios but only for the proteins and dynamic range they cover; withholding observed values and predicting them back tests imputation under missing at random while the real mechanism is partly censored, so it systematically flatters imputers; and internal consistency measures reward smoothing. The practical consequence is that method comparisons in this field rest on weaker evidence than elsewhere, which is an additional reason to prefer measurement over imputation, since a measured value does not need a benchmark to be trusted.

**Key points:** ground-truth per-cell protein abundance is essentially unobtainable so no reference exists for scoring imputed or recovered values; transcriptomics has an imperfect check in comparing bulkified single-cell averages against bulk measurement, which tests calibration of the average rather than per-cell recovery but supplies an external quantity; the proteomic analogue is weaker since bulk proteomics has its own missingness and quantification biases making the reference unreliable, and since per-cell protein content depends strongly on variable cell size interacting with normalisation, rendering aggregate-versus-bulk disagreement uninterpretable; proteins are inferred from peptides with shared peptides making the mapping ambiguous, so even the benchmarked quantity is partly a modelling choice; substitutes have limits, with spike-ins and designed mixtures covering limited proteins and dynamic range, withheld-value prediction testing missing-at-random while the real mechanism is partly censored and so flattering imputers, and internal consistency rewarding smoothing; consequently comparisons rest on weaker evidence, a further reason to prefer measurement, which needs no benchmark to be trusted.

</details>

# SQUALL: Histology Aligned to Spatial Molecular Programs

**Paper:** "Integrating Histology with Spatial Molecular Programs Using a Multimodal Foundation Model." bioRxiv [10.64898/2026.06.01.729028](https://doi.org/10.64898/2026.06.01.729028) (June 2026). Uses a corpus the authors call **histMol**. **A 2026 preprint — verify author list before quoting.**
**Lecture link:** L13/L11 — slide-level histology–molecular integration, evaluated at **patient scale**. Read with [pathology foundation models](papers/pathology-foundation-models.md) (which it compares against), [GRASS-MIL](papers/grass-mil.md), [PAST](papers/past.md) and [DeepSpot-M](papers/deepspot-m.md) (same year, other granularities), [H&Enium](papers/henium.md), [SurvBoard](papers/survboard.md).
**Keywords:** SQUALL, histMol, multimodal foundation model, spatial molecular programs, histology–molecular alignment, latent programs, whole-slide image, 898 patients, outcome prediction, interpretable risk stratification, pretraining ablation, slide-level, prognosis

> **🔑 INPUT → OUTPUT**
>
> | | Specification |
> |---|---|
> | **Pretraining data** | **histMol** — paired histology and spatially resolved molecular profiles |
> | **What is learned** | (cite index="164-1">A multimodal foundation model designed to integrate histological morphology with spatial gene-expression programs</cite>, by (cite index="164-1">directly learning the alignment between routine histology and spatially resolved molecular profiles</cite> |
> | **Rationale** | (cite index="164-1">So that latent gene expression-relevant programs embedded in tissue morphology become accessible</cite> |
> | **Inference input** | Whole-slide H&E images — no molecular assay required |
> | **Evaluation** | (cite index="164-1">Applied to whole-slide images from 898 patients, SQUALL outperforms existing pathology foundation models in outcome prediction while enabling interpretable risk stratification.</cite> |
> | **Reported ablation** | (cite index="164-1">SQUALL architecture, multimodal pretraining, and ablation analysis</cite> |

> **TL;DR.** The three 2026 histology–molecular models differ in **what they align to**. [PAST](papers/past.md) aligns a cell image to that cell's transcriptome; [DeepSpot-M](papers/deepspot-m.md) aligns a tile to an arbitrary queried gene. SQUALL aligns a slide to **spatial molecular *programs*** — not individual genes but coordinated multi-gene patterns — on the reasoning that morphology reflects programmes rather than single transcripts. Its distinguishing strength is **evaluation scale**: 898 patients, with outcome prediction compared directly against existing pathology foundation models, which makes its prognostic claim far better powered than PAST's 40-patient survival analysis.

> **🧭 EXAM USE.** Four things. (1) **Why align to programmes rather than genes** — the central design claim. (2) **Why 898 patients matters** given that patient-level n is the real sample size. (3) **"Outperforms existing pathology foundation models"** — what that comparison requires to be fair. (4) **Interpretable risk stratification**, and why interpretability is load-bearing in prognosis specifically.

---

## 1. Programmes, not genes

🧮 **The argument, which is the paper's reason to exist.** A single gene's expression in a cell is noisy, often lowly detected, and frequently has no distinct morphological consequence on its own. A **programme** — a coordinated set of genes reflecting proliferation, hypoxia, epithelial–mesenchymal transition, immune infiltration, interferon response — is different in three ways that all favour it as an alignment target:

- **Lower variance.** Averaging over the genes of a programme suppresses per-gene technical noise, especially dropout, so the target is more reliably estimated from the same data.
- **Morphologically consequential.** Programmes are exactly the things that change how tissue *looks*: proliferation alters nuclear morphology and mitotic figures, hypoxia produces necrosis, epithelial–mesenchymal transition changes architecture, immune infiltration is visible as lymphocytes. A single transcript usually is not visible; a programme usually is.
- **The right granularity for prognosis.** Outcome depends on tumour biology at the level of programmes, not on any one gene's abundance.

⚖️ **Compare the three alignment targets, because this is the examinable comparison.**

| Model | Aligns histology to | Advantage | Cost |
|---|---|---|---|
| [PAST](papers/past.md) | One cell's transcriptome | Exact pairing, cell resolution, virtual IHC | Segmentation error; panel-bounded; 40 patients |
| [DeepSpot-M](papers/deepspot-m.md) | An arbitrary queried gene | Open gene vocabulary, transcriptome-wide aim | Extrapolation in gene space; text circularity; tile resolution |
| **SQUALL** | **Spatial molecular programmes** | Denoised, morphologically visible, prognosis-relevant; 898 patients | **Programme definitions are a modelling choice**; no per-gene output |

🧮 **The cost in detail, and it is the right critique to make.** A programme is not an observed quantity — it is **defined**, by a gene-set database, by factorisation, or by clustering. So the alignment target is partly an artefact of that definition, and three questions follow: how were programmes defined, is the model's performance robust to defining them differently, and are "interpretable" programmes interpretable because they were constructed from curated gene sets (in which case the interpretation is inherited, not discovered)? **If programmes came from an unsupervised factorisation, the non-identifiability problem applies** — the factorisation is not unique, the rank is a user choice, and factors are interpreted post hoc, exactly as on [cell2location](papers/cell2location.md) §5.

---

## 2. Why 898 patients is the headline number

(cite index="164-1">Applied to whole-slide images from 898 patients.</cite>

🧮 **Because patient-level n is the real sample size for any outcome claim.** As [the pathology FM page](papers/pathology-foundation-models.md) §1 establishes, a slide yields thousands to tens of thousands of tiles but **one label per patient**, so for prognosis the effective sample size is the patient count and treating tiles as independent inflates apparent performance enormously. On that scale:

| Study | Patient-level n for outcome | Status |
|---|---|---|
| [PAST](papers/past.md) | 40 | Pilot |
| **SQUALL** | **898** | Adequately powered for a prognostic claim |
| [Pathology FM benchmark](papers/pathology-foundation-models.md) | 6,818 across 13 cohorts | The reference standard |

**So SQUALL's prognostic result is in a different evidential class from PAST's**, and an answer comparing the three 2026 papers should say so. 898 patients supports survival modelling with meaningful confidence intervals; 40 does not.

⚖️ **What 898 still does not settle.** Whether the cohorts are multi-centre, and whether evaluation used **cohort-level splits**. Pathology models readily learn site signatures from staining and scanner differences, so a model validated by random patient splits within one site can appear excellent and fail elsewhere; the pathology benchmark used 13 cohorts precisely to prevent this. **Check whether SQUALL's 898 patients span multiple institutions and whether splits were by cohort**, because a single-centre 898 is much weaker than a multi-centre 898.

---

## 3. "Outperforms existing pathology foundation models"

🧮 **What that comparison requires to be fair, which is the methodological heart of any such claim.** The incumbents — UNI, Virchow2, Prov-GigaPath, CONCH — are **tile encoders**, used by freezing them and training an aggregator. A comparison must therefore hold the downstream pipeline fixed and vary only the encoder, or the result confounds representation quality with aggregator quality. Specifically:
- **Same aggregator, same tiling, same magnification, same training protocol** for every encoder.
- **Each incumbent at its best configuration**, since the pathology benchmark shows rankings among them vary by task and that **ensembling CONCH with Virchow2 beat individual models in 55% of tasks** — so a single incumbent is a weak comparator and the ensemble is the real bar.
- **DeLong's test**, because the models are evaluated on the same patients so their scores are correlated and not all gaps are significant.
- **Absolute numbers in context**: the benchmark's best average AUROC is ≈0.71, so improvements must be read against that scale rather than as approaches to solving the task.

⚖️ **And the structural advantage SQUALL has, which should be acknowledged rather than treated as unfair.** The incumbents were pretrained on images alone; SQUALL was pretrained on paired histology and molecular data. So it has strictly more information at pretraining, and beating them is expected if the extra signal is useful. **The interesting question is not whether it wins but by how much, and whether the margin is worth the cost of requiring paired spatial data** — which is scarce, expensive and covers few tissue types, whereas unpaired slides are abundant. This is the same trade as [PAST](papers/past.md) §1: supervision quality against corpus size, where the pathology benchmark's finding that (cite index="94-1">data diversity outweighs data volume</cite> suggests the trade can be worthwhile.

⚠️ **The ablation is what settles it.** (cite index="164-1">The paper reports architecture, multimodal pretraining and ablation analysis.</cite> The decisive arm is **the same architecture pretrained without the molecular modality**, which isolates what the pairing contributes from what the architecture and the fine-tuning contribute. Without it, an improvement over UNI could be architecture rather than multimodality.

---

## 4. Interpretable risk stratification

(cite index="164-1">While enabling interpretable risk stratification.</cite>

🧮 **Why interpretability is load-bearing in prognosis specifically, more than in classification.** A biomarker classifier can in principle be validated purely by accuracy, because a molecular ground truth exists to check it against. A prognostic model cannot: outcome depends on treatment, comorbidity, and chance as well as tumour biology, so a model that stratifies risk well might be reading tumour biology, or might be reading something about **how the patient was treated** — and those have opposite implications for use. If a high-risk score reflects aggressive biology, it argues for intensified therapy; if it reflects having received less treatment, intensifying therapy on the basis of the score is circular.

**Programme-level interpretability addresses exactly this.** If the model's risk score is driven by identifiable programmes — proliferation, hypoxia, immune exclusion — then the stratification can be inspected and judged against known tumour biology, and a clinician can see whether it rests on something plausible. **That is why aligning to programmes rather than to genes pays off twice**: once in denoising the target, and once in making the output legible.

⚖️ **The caution.** "Interpretable" because the output is expressed in named programmes is weaker than "interpretable" because the programmes were shown to be causal. A programme label attached to a risk score is a description of what the model used, not evidence that the programme drives outcome — the same attribution-is-not-function point made on [Decima](papers/decima.md) §5, [scPRINT](papers/scprint.md) §3 and [the brain caQTL study](papers/brain-caqtl.md) §4. And if programmes came from curated gene sets, their interpretability was **inherited from the curation**, not discovered by the model.

---

## 5. Limitations

- **Programme definitions are a modelling choice**, so the alignment target is partly an artefact; robustness to alternative definitions should be reported, and unsupervised factorisations carry non-identifiability (§1).
- **No per-gene output**, unlike [PAST](papers/past.md) and [DeepSpot-M](papers/deepspot-m.md), so virtual IHC and gene-level queries are outside its scope.
- **Slide-level granularity**, so it cannot localise to cells.
- **Paired spatial molecular data are scarce** and cover few tissue types, which bounds the pretraining corpus relative to vision-only models (§3).
- **Whether the 898 patients are multi-centre, and whether splits were cohort-level**, is the critical unanswered question, since site signatures are readily learned (§2).
- **Absolute performance context**: pathology foundation models reach ≈0.71 average AUROC, so improvements sit within a moderate-performance regime (§3).
- **Interpretability is descriptive, not causal**, and may be inherited from curated gene sets (§4).
- **The decisive ablation** is pretraining without the molecular modality; check that it is present (§3).
- **A 2026 preprint.**

---

## 6. Exam-style questions

**Q1.** Why align histology to programmes rather than to individual genes?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because a programme is a better alignment target in three respects. A single gene's expression in a cell is noisy and often poorly detected, and frequently has no distinct morphological consequence on its own, whereas a programme, meaning a coordinated set of genes reflecting something like proliferation, hypoxia, epithelial–mesenchymal transition, immune infiltration or interferon response, differs favourably. First, variance: averaging over the genes of a programme suppresses per-gene technical noise, particularly dropout, so the target is estimated more reliably from the same data. Second, morphological consequence: programmes are precisely the things that change how tissue looks, since proliferation alters nuclear morphology and produces mitotic figures, hypoxia produces necrosis, epithelial–mesenchymal transition changes architecture, and immune infiltration is directly visible as lymphocytes, whereas a single transcript usually leaves no visible trace. Third, granularity for the downstream task: outcome depends on tumour biology at the level of programmes rather than on any individual gene's abundance, so aligning to programmes matches the resolution at which prognosis actually operates. The authors state the rationale in these terms, reasoning that directly learning the alignment between routine histology and spatially resolved molecular profiles allows latent gene-expression-relevant programmes embedded in tissue morphology to become accessible. The cost, which is the right critique to make, is that a programme is not an observed quantity but a defined one, whether from a gene-set database, a factorisation or a clustering, so the alignment target is partly an artefact of that definition; this raises three questions, namely how programmes were defined, whether performance is robust to defining them differently, and whether their interpretability was inherited from curated gene sets rather than discovered.

**Grading keywords:** lower variance through averaging, suppressing dropout and per-gene noise (0.5); morphologically consequential, with concrete programme-to-appearance examples, unlike single transcripts (0.75); the right granularity for prognosis (0.5); programmes are defined not observed, so the target is partly an artefact, with the three follow-up questions (0.75).

</details>

**Q2.** Why is 898 patients the headline number rather than the tile or slide count?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because for any outcome claim the patient count is the effective sample size. A whole-slide image yields thousands to tens of thousands of tiles but carries one label per patient, so cells and tiles within a patient are not independent observations of a patient-level quantity: they share that patient's genotype, treatment, disease stage, fixation and scanning. Treating tiles as independent samples is the classic error in this field and inflates apparent performance enormously, which is why the large pathology benchmark reports six thousand eight hundred and eighteen patients as its scale despite drawing on nine thousand five hundred and twenty-eight slides and millions of tiles. On that measure, eight hundred and ninety-eight patients supports survival modelling with meaningful confidence intervals and places SQUALL's prognostic claim in a genuinely different evidential class from PAST's survival analysis, which rests on forty patients and is a pilot. What eight hundred and ninety-eight patients still does not settle is whether the cohorts are multi-centre and whether evaluation used cohort-level rather than random patient splits. Pathology models readily learn site signatures arising from staining protocol and scanner differences, so a model validated by random patient splits within a single institution can appear excellent and fail elsewhere; the benchmark used thirteen cohorts precisely to prevent that. A single-centre cohort of eight hundred and ninety-eight is therefore considerably weaker evidence than a multi-centre cohort of the same size, and whether the splits were by cohort is the critical thing to check before accepting the comparison against existing pathology foundation models.

**Grading keywords:** one label per patient while tiles number in the thousands, so tiles are not independent and patient count is the effective n (0.75); tile-independence is the classic inflating error, with the benchmark's 6,818 patients as reference (0.5); 898 supports survival with confidence intervals, unlike PAST's 40 (0.5); multi-centre status and cohort-level splits remain unsettled, since site signatures are readily learned (0.75).

</details>

**Q3.** What would make the comparison against existing pathology foundation models fair?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The incumbents, namely UNI, Virchow2, Prov-GigaPath and CONCH, are tile encoders used by freezing them and training an aggregator on top, so a fair comparison must hold the downstream pipeline fixed and vary only the encoder, otherwise the result confounds representation quality with aggregator quality. Concretely that means the same aggregator, the same tiling, the same magnification and the same training protocol for every encoder. Each incumbent must be run at its best configuration, and importantly a single incumbent is a weak comparator, since the large benchmark showed that rankings among them vary by task and that an ensemble combining CONCH and Virchow2 outperformed individual models in fifty-five per cent of tasks, so the ensemble rather than any single model is the real bar. Statistical comparison requires DeLong's test, because all models are evaluated on the same patients and their scores are therefore correlated, so not every apparent gap is significant. And the absolute numbers must be stated, since the benchmark's best average area under the curve is about zero point seven one, which means any improvement sits within a moderate-performance regime rather than approaching a solved task. There is also a structural advantage that should be acknowledged rather than treated as unfair: the incumbents were pretrained on images alone whereas SQUALL was pretrained on paired histology and molecular data, so it has strictly more information at pretraining and beating them is expected if that signal is useful. The interesting question is therefore not whether it wins but by how much, and whether the margin justifies requiring paired spatial data, which are scarce and cover few tissue types, against the abundance of unpaired slides. The arm that settles this is the reported ablation in its decisive form, namely the same architecture pretrained without the molecular modality.

**Grading keywords:** hold the pipeline fixed and vary only the encoder, naming aggregator, tiling, magnification and protocol (0.75); each incumbent at its best, with the CONCH–Virchow2 ensemble as the real bar given the 55% result (0.75); DeLong's test for correlated same-patient evaluation; absolute AUROC ≈0.71 context (0.5); acknowledges the structural pretraining advantage and reframes the question as margin versus paired-data cost (0.75); the decisive ablation, pretraining without the molecular modality (0.5).

</details>

**Q4.** Why does interpretability matter more for prognosis than for biomarker classification?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Because a prognostic model cannot be validated by accuracy alone, whereas a biomarker classifier largely can. For a biomarker there is a molecular ground truth, so a prediction of receptor status or mutation can be checked directly against the assay and accuracy is a sufficient criterion. Outcome has no such ground truth in the relevant sense: survival depends on treatment, comorbidity and chance as well as on tumour biology, so a model that stratifies risk well might be reading tumour biology or might be reading something about how the patient was treated, and those possibilities have opposite implications for use. If a high-risk score reflects aggressive biology, it argues for intensifying therapy; if it reflects the patient having received less treatment, then intensifying therapy on the basis of that score is circular and potentially harmful, and no amount of discrimination distinguishes the two cases. Programme-level interpretability addresses this directly, because if the risk score is driven by identifiable programmes such as proliferation, hypoxia or immune exclusion, then the stratification can be inspected and judged against known tumour biology and a clinician can see whether it rests on something plausible. This is why aligning to programmes rather than to genes pays off twice, once in denoising the target and once in making the output legible. The caution is that interpretability in the sense that an output is expressed in named programmes is considerably weaker than interpretability in the sense that those programmes were shown to drive outcome: a programme label attached to a risk score describes what the model used, not what causes the outcome, which is the same attribution-is-not-function point that applies to Decima's motif recovery and to the brain caQTL stratification; and if programmes were taken from curated gene sets then their interpretability was inherited from the curation rather than discovered by the model.

**Grading keywords:** biomarkers have a molecular ground truth so accuracy suffices; outcome does not (0.75); risk may reflect biology or treatment, with opposite implications and a circularity if confused, undetectable by discrimination (0.75); programme-level attribution lets stratification be judged against known biology, so programmes pay off twice (0.5); interpretability is descriptive not causal, and may be inherited from curation (0.75).

</details>

**Q5.** Place SQUALL among the three 2026 histology–molecular models.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The three differ principally in what histology is aligned to, and each choice carries a distinct advantage and cost. PAST aligns a single cell's image to that same cell's transcriptome, training on about twenty million exactly paired instances from forty-nine sections, which gives cell resolution and supports per-cell expression prediction and virtual immunohistochemistry; its costs are dependence on segmentation quality, a molecular side bounded by the spatial platform's targeted panel, and a survival analysis resting on only forty patients. DeepSpot-M aligns a two-hundred-and-twenty-four-pixel tile to an arbitrary queried gene, representing genes through embeddings drawn from DNA, RNA, protein, single-cell and biomedical-text foundation models so that the gene is an input rather than an output index, which opens the gene vocabulary and makes transcriptome-wide prediction the aim; its costs are that such prediction is extrapolation in gene space whose validity depends on embedding-space smoothness, a circularity introduced by text embeddings that encode where genes are known to be expressed, and tile rather than cell resolution. SQUALL aligns a whole slide to spatial molecular programmes rather than to individual genes, on the reasoning that programmes are denoised relative to single genes, are the things that actually change how tissue looks, and are the right granularity for prognosis; its distinguishing strength is evaluation scale, with eight hundred and ninety-eight patients and a direct comparison against existing pathology foundation models, which places its prognostic claim in a different evidential class from PAST's. Its costs are that programme definitions are a modelling choice and therefore partly artefactual, that it produces no per-gene output, and that it has no cell-level localisation. They are complementary rather than competing, since the appropriate granularity and alignment target depend on the question being asked.

**Grading keywords:** PAST, cell-to-transcriptome exact pairing with its advantages and three costs (0.75); DeepSpot-M, tile-to-queried-gene via multi-modal embeddings with its advantages and three costs (0.75); SQUALL, slide-to-programmes with the denoising, visibility and prognosis rationale, and 898 patients as the distinguishing strength (0.75); SQUALL's costs, defined programmes, no per-gene output, no cell localisation; complementary not competing (0.5).

</details>

**Q6.** What is the decisive ablation, and why?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The same architecture pretrained without the molecular modality, that is on histology alone, and otherwise trained and evaluated identically. It is decisive because SQUALL's claim is specifically that learning the alignment between histology and spatially resolved molecular profiles makes latent gene-expression-relevant programmes accessible from morphology, and that claim is about the multimodal pretraining rather than about the architecture, the tiling, the aggregator or the fine-tuning protocol, any of which could independently explain an improvement over UNI or Virchow2. Without that arm, an observed gain over the incumbents is attributable to the whole system rather than to multimodality, and since the incumbents differ from SQUALL in architecture as well as in pretraining data, the comparison alone cannot separate the two. The design is the same controlled ablation that the low-rank decoder bottleneck paper performs when it pairs one decoder with several different encoders to localise a limitation, and that Cerberus performs by swapping only its sequence-mixing block while holding architecture and data fixed; it contrasts with Decima, which changes its output space, adds a gene mask, introduces a new loss and ensembles four models simultaneously and therefore cannot attribute its gain. The paper is reported to include architecture, multimodal pretraining and ablation analysis, so the right question when reading it is whether the ablation takes this specific form. Two supporting arms would strengthen it further: varying the programme definitions to test whether performance is robust to that modelling choice, and pretraining with the molecular modality but with programmes shuffled, which would establish that the model is learning a real alignment rather than benefiting from the extra pretraining signal in a content-independent way.

**Grading keywords:** the arm is the same architecture pretrained without the molecular modality, otherwise identical (0.75); decisive because the claim is about multimodal pretraining while architecture, aggregator and protocol could explain a gain, and the incumbents differ on both axes (0.75); the same logic as the encoder-swap localisation and Cerberus's single-block swap, contrasted with Decima (0.5); supporting arms, varied programme definitions and shuffled-programme pretraining (0.75).

</details>

**Q7.** Programmes are defined, not observed. What follows?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** That the alignment target is partly an artefact of the definition, with consequences for both the performance claim and the interpretability claim. Programmes can come from a curated gene-set database such as a hallmark collection, from an unsupervised factorisation of the spatial expression data, or from clustering, and these have different properties. If they came from curated sets, then their interpretability is inherited from the curation rather than discovered by the model, so calling the risk stratification interpretable is partly a restatement of the fact that the targets were named in advance; this is not worthless, since legible outputs matter clinically, but it should not be presented as the model having discovered interpretable structure. If they came from an unsupervised factorisation, the non-identifiability problem applies in full: the factorisation is not unique, since the product of the factors is unchanged by any invertible transformation preserving non-negativity, the rank is chosen by the user and determines how many programmes are found, and the factors are interpreted after the fact by inspecting which genes load on them, which is exactly the hazard flagged for cell2location's co-location factorisation. In either case the performance claim needs a robustness check, namely re-running with programmes defined differently, because a result that depends on one particular definition is a result about that definition. The further consequence is for comparison across papers: two studies aligning to programmes defined differently are not solving the same task, so their numbers are not comparable, which is the same preprocessing-determines-the-target problem seen in gene regulatory network benchmarking and in batch-matched controls for perturbation prediction.

**Grading keywords:** three possible sources, curated sets, factorisation, clustering, with different properties (0.5); curated sets make interpretability inherited rather than discovered, which is useful but should not be oversold (0.75); factorisation brings non-identifiability, user-chosen rank and post-hoc interpretation, as with cell2location (0.75); robustness to alternative definitions is required, and cross-paper numbers are incomparable, as with GRN protocols and control matching (0.75).

</details>

**Q8.** Paired spatial data are scarce. Is the trade worth it?

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** Probably yes, and the evidence for that comes from outside the paper. The trade is supervision quality against corpus size: vision-only pathology foundation models are pretrained on enormous numbers of unpaired slides, with Virchow2 using around three point one million slides and two billion patches, whereas paired histology and spatially resolved molecular data exist for comparatively few sections and few tissue types, so any multimodal model trains on orders of magnitude less data. The reason to expect the trade to pay is twofold. First, the large pathology benchmark concluded that data diversity outweighs data volume, which undercuts the assumption that more slides is straightforwardly better and makes a smaller but more informative corpus a reasonable bet. Second, and more directly, CONCH, a vision–language model, achieved the highest average area under the curve across tasks in that benchmark despite being trained on fewer slides than the vision-only models, which is direct evidence that a supervisory signal beyond pixels is worth more than additional unpaired images; SQUALL's molecular pairing is a stronger version of the same idea, since measured expression is quantitative and is not limited by what a pathologist chose to write in a report. Against this, two cautions. The narrow tissue coverage of paired data means the model may generalise poorly to tumour types absent from pretraining, and since diversity is what the benchmark found to matter, a corpus that is small and narrow is worse than one that is small and diverse. And the benefit must be demonstrated rather than assumed, which is what the ablation pretraining without the molecular modality establishes. The pragmatic answer is that the two approaches are complementary: pretrain broadly on unpaired slides, then align on paired data, which is the strategy continual-pretraining approaches such as scGPT-spatial adopt in the single-cell setting.

**Grading keywords:** states the trade with Virchow2's 3.1 M slides and 2 B patches against scarce paired data (0.75); the benchmark's diversity-over-volume conclusion undercuts the more-slides assumption (0.5); CONCH as direct evidence that non-pixel supervision beats extra unpaired images, with molecular pairing a stronger version (0.75); cautions, narrow tissue coverage given that diversity matters, and the need for the ablation (0.5); the complementary strategy, broad pretraining then paired alignment, as in scGPT-spatial (0.5).

</details>

**Q9.** Design the validation required before SQUALL's risk score could inform treatment.

<details>
<summary>Show Model Answer & Grading Scheme</summary>

**Model answer.** The central danger with a prognostic model is that the score reflects how patients were treated rather than tumour biology, so the design must separate those. First, external validation on cohorts from institutions absent from training, scanned and stained differently, with splits by cohort rather than by patient, because pathology models readily learn site signatures and within-site validation cannot detect them; the large benchmark used thirteen cohorts for exactly this reason. Second, the score must be shown to add information beyond established clinical prognostic factors, so it should be evaluated in a multivariable model alongside stage, grade, age and relevant molecular markers, reporting the incremental discrimination it provides rather than its performance alone, since a score that merely recapitulates stage is of no clinical use. Third, and addressing the treatment confound directly, performance should be reported stratified by treatment received, and ideally evaluated within a cohort receiving uniform treatment, because a score predicting outcome only in heterogeneously treated patients may be reading treatment allocation. Fourth, calibration must be reported, not only discrimination, since an area under the curve is invariant to monotone transformation and a decision threshold requires calibrated probabilities in the local population's prevalence. Fifth, subgroup performance across demographic groups must be reported, given documented demographic bias in computational pathology. Sixth, the interpretability claim should be tested rather than asserted, by checking whether the programmes driving high-risk scores correspond to programmes independently measured as elevated in those patients' tissue, which converts a description of what the model used into evidence about tumour biology. Finally, since the purpose is to inform treatment, the appropriate endpoint is prospective: whether using the score changes decisions and whether those decisions improve outcomes, which no retrospective analysis can establish.

**Grading keywords:** external multi-site validation with cohort-level splits, since site signatures evade within-site validation, citing the 13-cohort precedent (0.75); incremental value over stage, grade, age and molecular markers in a multivariable model (0.75); stratify by treatment or evaluate under uniform treatment to address the treatment confound (0.75); calibration not only discrimination, given AUROC's invariance; demographic subgroup reporting (0.5); test interpretability against independently measured programmes; prospective decision-impact endpoint (0.5).

</details>

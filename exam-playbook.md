# Exam Playbook: How ML4G Paper Questions Work

**Keywords:** exam format, grading scheme, open internet exam, closed book, past paper, SpatialGlue, question types, metrics glossary

> **Format (from the 2024 SpatialGlue past paper):** one paper; **6 questions, 21.5 points**; each question has 2–3 sub-parts worth 0.5–2 points. Answers are graded by **keywords**. The 2026 exam is **open internet, 180 min**. The old exam was closed book, but the question style carries over. The skill being tested is fast, precise reading.

## The six recurring question types

| # | Type | Typical wording | What earns the points | Where to look in the paper |
|---|---|---|---|---|
| 1 | **Technology / biology** | "Which molecular features does assay X profile? Are they related?" | Name both features; state the causal link (e.g. open chromatin → promoters/enhancers → expression) | Intro, first Results figure, Methods "Data" |
| 2 | **Metrics** | "Which (unsupervised) metrics are used? How are they computed? Do absolute values mean anything? Are they appropriate for tissue X?" | Name + 2–3-sentence computation + range/interpretation + a context where the metric misleads | Methods "Evaluation", figure captions, Supplement |
| 3 | **Data dimensionality / preprocessing** | "Why do dimensions differ across modalities? Why is that a problem? What did the authors do?" | Technology-driven feature counts; the model constraint; the authors' fix **and** their evidence (ablation, Discussion quote) | Methods preprocessing, Discussion, Supplementary ablations |
| 4 | **Benchmark design & fairness** | "Which methods were compared? Categorise them. How were parameters chosen? One reason it's fair, one not. Design a fairer experiment." | Full list in two groups; "default parameters"; fair (users use defaults) vs unfair (different inputs, no tuning); concrete improved experiment | Results benchmark paragraph, Methods "Baselines", Supplementary tables |
| 5 | **Model internals with math** | "What do the attention weights represent? Intuition, then formal definition. Trends? Confounders?" | Intuition first; equations (score → softmax → weighted sum); figure references; a confounder plus whether the authors addressed it | Methods equations, main figures, Extended Data |
| 6 | **Training & loss** | "What data is the model trained on? Which loss? Components mathematically and intuitively? Did they ablate them?" | Training set (often *the same dataset*, unsupervised); each loss term written out; role of each; the ablation figure, with a critique and a better ablation | Methods "Loss", Extended Data ablation |

## Model answers on this site

Every answer under **Show Model Answer & Grading Scheme** starts with `**Model answer.**` and is written in complete sentences, so it can be copied into an exam as it stands. The `**Grading keywords**` line below it lists the points a grader looks for, with their values.

## Answer template that maps to the grading keywords

1. **One-line direct answer** (the keyword the grader looks for).
2. **Mechanism / computation** in 2–3 sentences, or an equation.
3. **Evidence**: "Fig. 3e–i / Extended Data Fig. 5g–h / Methods eq. 11–17".
4. **Critique or nuance**: when it fails, a confounder, what's missing.
5. **Proposal** (if asked): a concrete experiment, what it controls for, and the metric you'd report.

## Open-internet workflow (180 min)

- **0–20 min:** Read the abstract, all figure titles, the Methods headings and the Discussion. Build a one-page map: *task → inputs → model → loss → data → baselines → metrics → claims → limitations.*
- **Per question:** use Ctrl+F in the PDF for the metric or method name, then read the Methods and Supplementary paragraphs. Copy exact names (all baselines, all datasets).
- **Use this site:** the site search (left sidebar) jumps to concepts across papers. The **Find on page** box at the top of each page highlights every hit; Enter jumps to the next one.
- **Never leave a sub-part blank.** Partial keywords score.

## Metrics glossary

| Metric | Computation | Range / reading | Misleads when |
|---|---|---|---|
| **Moran's I** | $I=\frac{N}{W}\frac{\sum_{ij}w_{ij}(x_i-\bar x)(x_j-\bar x)}{\sum_i (x_i-\bar x)^2}$ with spatial weights $w_{ij}$ | −1 (dispersed) … 0 (random) … 1 (compact domains) | Tissue is inherently disordered (tumour); rewards oversmoothing |
| **Jaccard (kNN overlap)** | $\lvert N_k^{\text{mod}}(i)\cap N_k^{\text{joint}}(i)\rvert / \lvert N_k^{\text{mod}}(i)\cup N_k^{\text{joint}}(i)\rvert$, averaged | 0–1; 1 = neighbourhoods fully preserved | A noisy modality's neighbours *should* not be preserved |
| **ARI** | Pair-counting agreement of two partitions, corrected for chance | ≈0 random, 1 perfect (can be <0) | Depends on number and size of clusters; favours balanced clusters |
| **NMI / AMI** | $\frac{I(U;V)}{\text{mean}(H(U),H(V))}$; AMI chance-corrected | 0–1 | NMI is inflated by many small clusters (use AMI) |
| **Homogeneity / completeness / V-measure** | Each cluster contains one class / each class lies in one cluster / their harmonic mean | 0–1 | Trivial solutions (one cluster per cell → homogeneity 1) |
| **ASW (silhouette)** | $s(i)=\frac{b(i)-a(i)}{\max(a,b)}$; cell-type ASW (high good), batch ASW (low/rescaled good) | −1…1 | Assumes convex, compact clusters; misleads for trajectories |
| **LISI (iLISI/cLISI)** | Inverse Simpson index of batch (or label) in a perplexity-weighted kNN neighbourhood | 1 … #batches | High iLISI is also reached by *over*-correction (mixing distinct types) |
| **kBET** | χ² test that local batch proportions equal global ones | Rejection rate 0–1 (low good) | Sensitive to unequal cell-type composition across batches |
| **Graph connectivity** | Per label, size of the largest connected component in the kNN graph / label size | 0–1 | Ignores within-label structure |
| **FOSCTTM** | Fraction of cells closer than the true match in the other modality (paired data) | 0 perfect, 0.5 random | Needs ground-truth pairs |
| **AUROC** | $P(s^+>s^-)$ | 0.5 random | Rare positives (looks great with mostly false hits) |
| **AUPRC / AP** | Area under precision–recall | Baseline = prevalence | Not comparable across datasets with different prevalence |
| **Pearson / Spearman** | Linear / rank correlation | −1…1 | Dominated by outliers (Pearson); ignores scale (both) |
| **RMSE / L2** | $\sqrt{\frac1n\sum(\hat y-y)^2}$ | ≥0 | "No change" baselines can be hard to beat when most genes don't move |
| **Pearson delta** | Correlation of predicted vs observed *change* from control | −1…1 | Inflated by systematic perturbed-vs-control shifts |
| **JSD (profile)** | Jensen–Shannon divergence of normalised base-level profiles | 0–1 (low good) | Noisy at low coverage |
| **Insulation score corr.** | Correlation of TAD-boundary strength tracks (Hi-C) | −1…1 | Ignores loops / long-range contacts |
| **GDT_TS / lDDT** | % residues under distance cut-offs (global / local, superposition-free for lDDT) | 0–100 | Multi-domain hinge motion penalises GDT |
| **ADS / reciprocal recall** | Mean diagonal of a cross-species match matrix / row- **and** column-max | 0–1 | No margin; excluded species-specific types |

## Generic fairness checklist (Q4-type answers)

- Same **inputs and preprocessing** for all methods? (HVGs, PCA dims, normalisation)
- **Default vs tuned** hyperparameters? Did only the new method get tuned?
- **Train/test leakage**? Unsupervised methods trained *on* the evaluation data; foundation models pretrained on evaluation atlases; overlapping genomic intervals.
- **Ground truth** produced by one of the compared pipelines (circularity)?
- **Metric choice** favours the method's inductive bias (e.g. spatial smoothing → Moran's I)?
- **Variance**: seeds, CIs, paired tests; datasets per tissue type.
- **Fix proposal**: tune the top-1/2 competitors; equalise inputs; held-out data never seen in (pre)training; add supervised metrics where labels exist; systematic ablation over *all* datasets.
